# EduGo Payments Service

The payments module for the **EduGo** portal — an online school where ~50k active users translate to **~35k paying parents** who owe **recurring monthly tuition** for their children's courses. This service collects that money.

Its one hard requirement drives every design decision: **each account's balance must always be provably consistent with its full operation history.** No double charges, no lost payments, no balance drift. The design centres on an **append-only ledger** as the single source of truth, **idempotent** operator integration with an **exactly-once** effect, and **daily reconciliation** against operator settlements.

> **Stack in one line:** TypeScript (strict, ESM) · Fastify v5 · Kysely + Postgres · Awilix DI · hexagonal / DDD · API-first + migration-first, with two code-generation pipelines. Runs on GKE in `europe-central2`.

---

## What's on this wiki

| Page | What it covers |
| --- | --- |
| **[Tech Stack](Tech-Stack)** | Every technology choice and *why* — the four architecture principles, the ADR-backed rationale, and the alternatives that were rejected. |
| **[Contributing & Spec Process](Contributing-and-Spec-Process)** | The contribution philosophy (four ground rules) and the full spec-preparation pipeline from raw material to traceable code. |
| **[Architecture & Code Generation](Architecture-and-Code-Generation)** | Hexagonal / DDD layering, the C4 model, dependency injection, and the two codegen pipelines (contract→types, migrations→types). |
| **[Payment Processes & Diagrams](Payment-Processes-and-Diagrams)** | The key components and money-movement flows — pull auto-charge, push payment, exactly-once ingestion, reconciliation, dual-operator routing, and the charge/payment state machine. |
| **[Implemented Modules](Implemented-Modules)** | A precise, file-level description of what is actually built today: the ledger kernel, the charges sub-domain, the orchestrator, and the platform bootstrap. |
| **[Product Decisions & Assumptions](Product-Decisions-and-Assumptions)** | Goals & non-goals, the workshop decisions that shaped scope, the assumptions the build rests on (with revisit triggers), and open items. |
| **[NFRs & Technical Decisions](Non-Functional-Requirements-and-Technical-Decisions)** | SLAs/SLOs, the peak-load calculation, the seven correctness invariants, and the ADR-backed technical decisions. |

---

## The system at a glance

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

Three facts this encodes: the service is **standalone, service-to-service, private-by-default** (one REST API); the **only public ingress** is the operator-webhook path; async is **Postgres + CronJobs only** (no message bus), and status is **pull-based**. Humans reach payments **only through** the EduGo Platform.

---

## The five correctness invariants

These hold at all times and are asserted by the integration suite:

| # | Invariant |
| --- | --- |
| **INV-1** | `balance(account) == Σ ledger_entries(account)` — maintained in the *same* transaction. |
| **INV-2** | Each operator event is applied **at most once** (exactly-once effect). |
| **INV-3** | No payment is recorded without a matching operator confirmation. |
| **INV-4** | Ledger entries are **immutable**; corrections are new **reversing** entries. |
| **INV-5** | A charge is never double-paid; over-allocation becomes **credit**. |

*(INV-7: a charge's `gross == net + tax`.)*

---

## Repository map

```
openapi/openapi.yaml     # THE API contract (source of truth); routes bound by operationId
db/migrations/*.sql      # THE schema (source of truth); hand-written SQL
src/
  payments/
    ledger/              # shared kernel: Money, ledger, balance, payments, operator inbox
    charges/             # charges sub-domain: Charge, tax, allocation
    application/         # PaymentHub orchestrator + InboxRelay
  platform/              # non-domain bootstrap: db, http, DI, config, telemetry
.generated/              # gitignored, machine-generated (two pipelines) — never hand-edited
docs/                    # ADRs, PRD, C4 model, sequence diagrams, ERD
specs/payments/          # spec, glossary, decisions, contracts
```

Start with the [Tech Stack](Tech-Stack), or jump to [Payment Processes & Diagrams](Payment-Processes-and-Diagrams) for the money paths.
