# Tech Stack

The stack is not a collection of defaults — every choice serves one of the **four architecture principles**, and the two most common TypeScript defaults (NestJS, Prisma/TypeORM) were deliberately rejected because they fight those principles. The full rationale lives in [`docs/adr/0001-backend-stack.md`](../blob/main/docs/adr/0001-backend-stack.md).

## The four principles that drive every choice

1. **API-first** — a hand-written OpenAPI file is *the* contract; DTO types and route bindings are generated from it, never the other way round.
2. **Migration-first** — the database schema is defined by hand-written SQL migrations.
3. **Persistence generated from migrations** — DB types/DAOs are introspected from the *live migrated* schema, so persistence code can never drift from the database.
4. **Dependency Injection** and **5. Domain-Driven Design** as the architectural spine — the domain stays framework- and database-free.

These rule out NestJS (code-first Swagger, heavy framework coupling — against principles 1 and 5) and Prisma/TypeORM (schema-first or decorator-entity ORMs that own your model — against principles 2 and 3).

## The stack

| Concern | Choice | Why |
| --- | --- | --- |
| **Runtime** | Node 22 LTS, **TypeScript** (strict), **pnpm**, ESM-only (`"type": "module"`) | Only hard language requirement is TypeScript; strict + ESM is the modern baseline. |
| **HTTP** | **Fastify v5** (bundles `pino` logging) | A thin, fast edge; the domain does not depend on it. |
| **API-first** | `openapi-typescript` (DTO types) + `fastify-openapi-glue` (routes by `operationId`) + Fastify **ajv** (validation from the spec) | The spec generates types and wires routes; validation is derived, not duplicated. |
| **Migrations** | `node-pg-migrate` (raw SQL up/down) | Hand-written SQL keeps the schema authoritative and reviewable. |
| **Persistence** | **Kysely** (type-safe SQL) + `kysely-codegen` (types introspected from the migrated DB) | Type-safe SQL without an ORM; types come *from* the schema. |
| **Dependency Injection** | **Awilix** (PROXY mode, no decorators) | No decorators means the domain has zero framework imports. |
| **Validation** | **Zod** | Parse-at-the-boundary for env and external input. |
| **Observability** | **OpenTelemetry** (opt-in via OTLP endpoint) | Tracing when configured; zero cost when not. |
| **Config** | Zod-validated env loader | Fail fast on bad configuration. |
| **Testing** | **Vitest + Testcontainers** (real Postgres) | Repository and migration tests run against real SQL, not a mock. |
| **Package manager** | **pnpm** (Node 22+) | — |

## Runtime & infrastructure

- **Platform:** GKE (Kubernetes) in **`europe-central2`**, private VPC — data at rest stays in the EU (GDPR / data residency, [ADR-0007](../blob/main/docs/adr/0007-region-and-data-residency.md)).
- **Database:** Cloud SQL Postgres (HA + PITR), a dedicated schema for payments.
- **Async backbone:** **not** a message bus. A Postgres **transactional inbox** drained by a **Kubernetes CronJob relay**, plus scheduled CronJobs for billing / dunning / reconciliation ([ADR-0003](../blob/main/docs/adr/0003-async-backbone.md)). This was chosen over GCP Pub/Sub and pg-boss for a 3-person team at single-digit-TPS scale.
- **Migrations at deploy:** a pre-deploy Migration Job applies DDL and gates the rollout ([ADR-0005](../blob/main/docs/adr/0005-database-migrations.md)).
- **Secrets:** GCP Secret Manager / KMS ([ADR-0006](../blob/main/docs/adr/0006-secrets-management.md)).
- **Auth:** service-to-service GCP service-account tokens + a forwarded user JWT (attested actor), [ADR-0004](../blob/main/docs/adr/0004-api-auth.md).

## Domain rules the stack must preserve

- **Money is integer minor units (grosze) held as `bigint`** — never floats (NFR-10). Postgres `bigint` round-trips as strings, so DAO code converts with `.toString()` / `BigInt(...)`.
- **The ledger is append-only**; corrections are new reversing entries, never updates or deletes.
- **`balance == Σ ledger_entries`** per account, maintained in the *same* transaction.
- **Idempotency** is ours: an `Idempotency-Key` header maps to a unique DB constraint; a replay returns the original result.

## Alternatives considered (and rejected)

| Alternative | Why not |
| --- | --- |
| **NestJS** | Great DI and ecosystem, but code-first Swagger and framework coupling work against API-first (1) and DDD (5). |
| **Prisma** | Schema-first with a generated ORM client — contradicts migration-first (2) and generated-from-migrations (3). |
| **TypeORM** | Decorator entities are code-first and ORM-coupled. |
| **MikroORM** | The one ORM worth revisiting (Data Mapper + Unit of Work), but still entity-first rather than generated-from-migrations. |

## Accepted trade-offs

- No Spring-grade contract-first server generator exists in TypeScript; `fastify-openapi-glue` + `openapi-typescript` is the pragmatic best and needs the two codegen steps wired into CI.
- No ORM Unit of Work out of the box — repositories and a `UnitOfWork` port are hand-written (cleaner for DDD anyway).
- A bare-Node ESM production build is deferred; dev/test run via `tsx` / `vitest`. A bundler is added when a production artifact is needed.
- Generated code lives in a **gitignored** `.generated/` tree, so a fresh clone must run `pnpm codegen` before typecheck/tests — and `codegen:db` needs a migrated database. See **[Architecture & Code Generation](Architecture-and-Code-Generation)**.

---

*Next: [Contributing & Spec Process](Contributing-and-Spec-Process) →*
