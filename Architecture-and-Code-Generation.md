# Architecture & Code Generation

Hexagonal / DDD, organized into **side-by-side sub-domains** under one bounded context, with all non-domain bootstrap isolated in `src/platform/`. The domain depends on **no** framework and **no** database type. This page covers the layering, the C4 model, dependency injection, the request flow, and the two code-generation pipelines that keep the contract and the schema authoritative.

## Hexagonal layering

The domain sits at the centre; adapters depend inward through **ports** (interfaces). Nothing in `domain/` imports Fastify, Kysely, or `pg`.

```mermaid
flowchart LR
    ext[EduGo Platform<br/>/ Operator] --> http["HTTP Adapter<br/>Fastify + mapper"]
    http --> hub["PaymentHub<br/>domain facade"]
    hub --> model["Domain model + ports<br/>Money · ledger"]
    hub --> store["Storage Adapter<br/>Kysely DAO"]
    store --> db[("Payments DB")]

    classDef focus fill:#1168bd,stroke:#0b4884,color:#fff;
    class http,hub,model,store focus
```

Each sub-domain has the same `domain/` + `adapter/` shape:

```
src/payments/
  ledger/                 # the shared kernel (framework-free core)
    domain/
      model/              Money, LedgerEntryType, OperatorEvent
      port/               PaymentRepository, UnitOfWork + RepositoryBundle,
                          OperatorEventRepository, PaymentOperator
      Errors.ts           the whole DomainError hierarchy
    adapter/
      storage/            PaymentDao, PaymentRepositoryDB, OperatorEventDao
      operator/           MockPayUOperator
      http/incoming/      PaymentApiImpl, PaymentMapper, OperatorEventApiImpl
  charges/                # charges sub-domain (depends on the ledger kernel)
    domain/ model|port    Charge, ChargeStatus, TaxBreakdown, ChargeCursor, ChargeRepository
    adapter/ storage|http ChargeDao, ChargeApiImpl, ChargeMapper
  application/            # the single orchestrator
    PaymentHub.ts, recordPayment.ts, InboxRelay.ts
  platform/               # non-domain bootstrap only
    config/env.ts, db/database.ts, http/server.ts,
    observability/telemetry.ts, container.ts
```

Sub-domains import each other through the `#payments/*` subpath alias, and generated code through `#generated/*`. Both aliases are kept in sync across `package.json` `imports`, `tsconfig.json` `paths`, and `vitest.config.ts` alias.

## C4 model

### Level 1 — System context

```mermaid
flowchart TB
    parent([Parent])
    admin([Admin / Back-office])
    platform[EduGo Platform]
    payments{{EduGo Payments Service}}
    idp[EduGo IdP]
    operator[Payment Operator<br/>PayU]
    acct[Accounting<br/>SALDEO → KSeF]

    parent --> platform
    admin --> platform
    platform -->|REST service-to-service + poll status| payments
    payments -->|validate user JWT| idp
    payments -->|charge / refund| operator
    operator -->|webhooks + settlements| payments
    payments -->|invoice handoff| acct

    classDef focus fill:#1168bd,stroke:#0b4884,color:#fff;
    class payments focus
```

### Level 2 — Containers (all on GKE `europe-central2`, private VPC)

```mermaid
flowchart TB
    platform[EduGo Platform]
    operator[Payment Operator]
    idp[EduGo IdP]

    subgraph pay[EduGo Payments Service · GKE]
        api["Payments API<br/>Fastify · ≥2 pods"]
        jobs["CronJobs<br/>billing · dunning · reconciliation"]
        relay["Inbox Relay<br/>CronJob"]
        db[("Payments DB<br/>Cloud SQL · dedicated schema")]
    end

    platform -->|REST + poll status| api
    operator -->|webhook: HMAC + IP allowlist| api
    api -->|charge / refund| operator
    api -->|validate JWT| idp
    api --> db
    jobs --> db
    jobs -->|merchant-initiated charges + settlements| operator
    relay --> db

    classDef focus fill:#1168bd,stroke:#0b4884,color:#fff;
    class api,jobs,relay,db focus
```

- **Payments API** — REST `/api/v1`, webhook ingest (fast ACK), status-polling endpoint.
- **Inbox Relay** — drains `operator_events`, applies each in one transaction → exactly-once (INV-2/3).
- **CronJobs** — single-runner via a Postgres advisory lock.

*(The full C4 write-up is [`docs/architecture-c4.md`](../blob/main/docs/architecture-c4.md).)*

## Dependency injection

**Awilix in PROXY mode** resolves constructor deps by name. Every class takes a single `deps` object, e.g. `constructor(private readonly deps: { unitOfWork: UnitOfWork })`. The `Cradle` interface in `container.ts` is the registry; adding a wired class means registering it there. No decorators — so the domain stays framework-free.

What's registered today (`src/platform/container.ts`):

| Registration | Binds to | Lifetime |
| --- | --- | --- |
| `db` | the Kysely instance | value |
| `operatorWebhookSecret` | HMAC secret | value |
| `logger` | pluggable logger (no-op default) | value |
| `unitOfWork` | `PaymentRepositoryDB` | singleton |
| `paymentHub` | `PaymentHub` | singleton |
| `mockPayUOperator` | `MockPayUOperator` | singleton |
| `paymentOperators` | `Map(['payu', mockPayUOperator])` | function |
| `inboxRelay` | `InboxRelay` | singleton |

## Request flow (one transaction, one unit of work)

`POST /api/v1/charges` →
`fastify-openapi-glue` matches `operationId: createCharge` →
`ChargeApiImpl.createCharge` → `ChargeMapper` → `PaymentHub.createCharge` →
`UnitOfWork.withTransaction` opens **one Kysely transaction** and hands the callback a transaction-bound **repository bundle `{ payments, charges, operatorEvents }`** (a `PaymentDao` + `ChargeDao` + `OperatorEventDao` on the *same* trx).

Inside that one transaction the charge is inserted **and** the `CHARGE` ledger entry + balance update happen together — so `balance == Σ ledger` (INV-1) can never be violated. `recordPayment` follows the same shape via `PaymentApiImpl`.

### Error mapping (a subtle ordering rule)

Error mapping is centralized in `setErrorHandler` (`src/platform/http/server.ts`): `AccountNotFoundError` / `EnrollmentNotFoundError` / `ChargeNotFoundError` → **404**, `InvalidCursorError` → **400**, other `DomainError` → **422**, ajv validation → **400**, else **500** — all as `application/problem+json`.

The handler is registered **before** `app.register(openapiGlue, …)`. Glue mounts routes in a child encapsulation context that snapshots the parent error handler at creation, so a handler set *afterward* is not inherited and routes would fall back to Fastify's default 500.

---

## The two code-generation pipelines

The entire `.generated/` tree is **gitignored and machine-generated** — never hand-edited. A fresh clone will not typecheck or test until `pnpm codegen` has run. It has **two independent sources**:

```mermaid
flowchart LR
    spec["openapi/openapi.yaml<br/>(hand-written contract)"] -->|codegen:openapi<br/>openapi-typescript| dto[".generated/…/openapi.ts<br/>DTO types"]
    mig["db/migrations/*.sql<br/>(hand-written)"] -->|db:migrate| pg[("live Postgres<br/>$DATABASE_URL")]
    pg -->|codegen:db<br/>kysely-codegen| schema[".generated/platform/db/schema.ts<br/>DB types"]

    classDef focus fill:#1168bd,stroke:#0b4884,color:#fff;
    class spec,mig focus
```

| Pipeline | Command | From → To |
| --- | --- | --- |
| **Contract → types** | `pnpm codegen:openapi` | `openapi/openapi.yaml` → `.generated/payments/adapter/http/incoming/openapi.ts` (DTO types). |
| **Migrations → types** | `pnpm codegen:db` | introspects the **live migrated Postgres** on `$DATABASE_URL` via `kysely-codegen` → `.generated/platform/db/schema.ts`. |

`pnpm codegen` runs both. Key consequence: **`codegen:db` requires a running database that has had `pnpm db:migrate` applied** — regenerate it after any migration change. Generated code is imported through the `#generated/*` subpath.

Why this shape: the contract and the migrations are the two sources of truth. To change the API you edit the OpenAPI file; to change the schema you add a migration. Then you re-run codegen — the types can never silently disagree with what actually ships.

---

*Next: [Payment Processes & Diagrams](Payment-Processes-and-Diagrams) →*
