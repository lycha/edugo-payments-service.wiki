# Non-Functional Requirements & Technical Decisions

This page collects the **SLAs/SLOs**, the **peak-load reasoning**, the **correctness invariants**, and the **technical decisions (ADRs + constraints)** that together define *how* the service must behave — not what features it has. The one-line thesis: at this scale the system is engineered for **correctness over throughput**. Sources: [`docs/prd.md`](../blob/main/docs/prd.md) §9/§11, the [ADRs](../blob/main/docs/adr/), and [`specs/payments/CONSTRAINTS.md`](../blob/main/specs/payments/CONSTRAINTS.md).

## Non-functional requirements (PRD §9)

| # | Requirement | Target / detail |
| --- | --- | --- |
| **NFR-1** | **Availability** | **99.9% / month**; no planned maintenance during the first ~5 business days (the month-start collection burst). |
| **NFR-2** | **Latency** | Initiate **p95 < 400 ms / p99 < 800 ms**; operator-confirmation → balance eventually consistent **p95 < 2 min** (inbox-relay cadence — relaxed from the original 2 s, ADR-0003); **balance read p95 < 100 ms**. |
| **NFR-3** | **Consistency** | **Strong** within an account at ledger-transaction level; **eventual (~1–2 min)** from operator confirmation to balance, with **exactly-once** effect. |
| **NFR-4** | **Durability / DR** | **RPO ≈ 0** for committed financial data (Cloud SQL HA + PITR); **RTO < 1 h**. |
| **NFR-5** | **Scalability** | ≥30% YoY headroom; **autoscale** for the predictable burst (GKE Horizontal Pod Autoscaler). |
| **NFR-6** | **Security** | PCI **SAQ-A** (tokenization at operator); **SCA/PSD2** (CIT first, MIT recurring); secrets in GCP KMS; RBAC + MFA + **segregation of duties (maker/checker)**; rate limiting / anti card-testing. Auth: S2S SA tokens + forwarded user JWT (ADR-0004). |
| **NFR-7** | **Compliance / privacy** | GDPR/RODO (minor beneficiaries; data minimization; **EU data residency**); financial-document **retention (5y)** reconciled with erasure; DPA with operator. |
| **NFR-8** | **Auditability** | **Immutable audit log** of all financial ops; end-to-end **correlation IDs**. |
| **NFR-9** | **Observability** | SLOs + **golden signals** (success rate, latency, **reconciliation drift**, **DLQ depth**), alerting, distributed tracing. |
| **NFR-10** | **Money representation** | **Integer minor units (grosze)** — never floats. |

## SLA / SLO summary

| Signal | Objective | Where it comes from |
| --- | --- | --- |
| Service availability | **99.9%/month** (~43 min/month budget) | NFR-1 |
| Initiate latency | p95 < 400 ms, p99 < 800 ms | NFR-2 |
| Balance read latency | p95 < 100 ms (O(1) materialized read) | NFR-2, Q-6 |
| Confirmation → balance | p95 < 2 min (eventual, relay cadence ~1 min) | NFR-2/3, ADR-0003 |
| **Reconciliation match rate** | **100%**, drift detected **≤ 24 h** | PRD §4, reconciliation |
| Financial-correctness incidents | **Zero** (double charge / lost payment / balance drift) | PRD §4 |
| DLQ depth (`status='DEAD'`) | Alerting threshold (golden signal) | NFR-9, ADR-0003 |

## Peak-load calculation

The load model is what justifies "**correctness over throughput**" and the deliberately simple infrastructure (no read-replicas, no message bus).

- **Population:** ~**35k paying parents** (A1), each owing a recurring monthly charge (A5), on the **same billing day** for all but the first month (A6).
- **Naïve worst case:** 35k charges in one day. Even if compressed into an 8-hour window, that's `35,000 / (8 × 3600 s) ≈ 1.2 charges/s` *average*.
- **With a realistic peaked distribution:** payments are **normally distributed around the billing day** (A2), so the instantaneous peak is a small multiple of the average → **≈ single-digit TPS (~2–5/s), low tens with growth (A3, ≥30% YoY).**
- **Not the bottleneck:** the collection burst is **merchant-initiated pull** driven by a CronJob and confirmed **asynchronously** — it is naturally rate-limited by the billing run, not by inbound API traffic.

**Design consequences of this number:**

- A **materialized balance** gives O(1) reads — no `Σ`-over-history recompute, **no snapshot table, no read-replicas** for M1 (**INFRA-1 / NG-9**). Revisit only if a single account's ledger grows pathological or balance-read p95 breaches SLO.
- **≥ 2 stateless pods** with an HPA absorb the predictable burst (NFR-5); the burst window is protected by "no planned maintenance in the first ~5 business days" (NFR-1).
- A **Postgres inbox + CronJob relay** is sufficient for the async backbone — no Pub/Sub, no pg-boss (ADR-0003).

## Correctness invariants (must always hold)

These are quantified, decidable properties asserted by the integration suite (see [Implemented Modules §7](Implemented-Modules#7-test-coverage-integration-real-postgres-via-testcontainers)).

| # | Invariant | How it's enforced |
| --- | --- | --- |
| **INV-1** | `balance_minor == Σ amount_minor` over an account's ledger entries, **at all times**. | Ledger append + balance update in **one transaction**; concurrent writers serialize on the balance-row lock under READ COMMITTED. |
| **INV-2** | Every operator event is applied **at most once**, regardless of delivery order or redelivery count. | `UNIQUE(operator, operator_event_id)` on the inbox (at-most-once insert) + single-transaction apply. |
| **INV-3** | **No `PAYMENT` ledger entry** without a matching operator confirmation. | The relay writes the `PAYMENT` only on a confirmed event; unmatched → dead-letter, surfaced by reconciliation. |
| **INV-4** | Every posted ledger entry is **immutable**; the only correction is a new **reversing** entry. | `forbid_mutation` trigger on `ledger_entries` (INSERT-only). |
| **INV-5** | No charge is paid **more than once**; any over-allocation becomes **credit**. | Allocation locks target charges `FOR UPDATE`, applies oldest-first, remainder retained as credit. |
| **INV-6** | For every payment, cumulative **refunds never exceed** its captured amount. | Refund guard checks cumulative refunds against the payment. |
| **INV-7** | On every taxable line: `gross_minor == net_minor + tax_minor`. | `TaxBreakdown` value object + a DB `CHECK`; tax computed **per line, half-up**, then summed (FIN-1). |

## Technical decisions (ADRs & constraints)

The stack itself is [ADR-0001](../blob/main/docs/adr/0001-backend-stack.md) (see [Tech Stack](Tech-Stack)). The rest fix the runtime behaviour:

| ADR / constraint | Decision | Key trade-off |
| --- | --- | --- |
| **[ADR-0002](../blob/main/docs/adr/0002-deployment-and-infrastructure.md)** — Deployment | Standalone REST-only bounded context; Docker on **GKE, ≥2 stateless pods**, zero-downtime rolling deploys; **private-by-default**, the *only* public ingress is the operator webhook (IP allowlist + HMAC + rate limit); Cloud SQL over private IP, **dedicated schema + least-privilege role**. | Revises PRD DD-8 (Cloud Run → GKE): more operational surface for explicit rollout control. Shared Postgres → noisy-neighbour risk, mitigated by role isolation. |
| **[ADR-0003](../blob/main/docs/adr/0003-async-backbone.md)** — Async backbone | **Postgres + K8s CronJobs only** — no Pub/Sub, no pg-boss. Webhook ingest does HMAC-verify → insert to `operator_events` → fast `200`. An **inbox relay CronJob** (~1 min) drains it with `FOR UPDATE SKIP LOCKED`, applying each event in **one transaction** (retries/backoff/DLQ as row columns). **Status is pull-based** — no outbox, no push to EduGo. | Confirmation→balance becomes eventually consistent **~1–2 min** (revises NFR-2/3). More hand-rolled code than pg-boss, owned in our schema. |
| **[ADR-0004](../blob/main/docs/adr/0004-api-auth.md)** — API auth | **Two-token model:** GCP service-account OIDC (caller) + forwarded end-user JWT validated against IdP **JWKS** (actor). User token required only on user-initiated/privileged ops; system ops attributed to a service actor. Enables **maker/checker** and per-actor audit with real human identity. | Depends on an **unconfirmed IdP (ASM-4)**. *(Note: JWKS verification is a documented TODO in code today.)* |
| **[ADR-0005](../blob/main/docs/adr/0005-database-migrations.md)** — Migrations | Migrations run as a **pre-deploy K8s Job** (never from app pods); rollout **gated** on it. Separate **migration role (DDL)** vs **runtime role (DML)**. **Expand–contract** for zero downtime; **forward-only** in production. | Destructive changes span **two releases** (expand then contract). |
| **[ADR-0006](../blob/main/docs/adr/0006-secrets-management.md)** — Secrets | **GCP Secret Manager** + **Workload Identity**; no secret in image/git/env. Cloud SQL prefers **IAM DB auth**; operator API key + **HMAC secret rotatable without redeploy**. | Adds a startup dependency (Secret Manager/connector outage delays readiness). |
| **[ADR-0007](../blob/main/docs/adr/0007-region-and-data-residency.md)** — Region | Primary **`europe-central2` (Warsaw)**; **all data at rest stays in the EU**; Cloud SQL **regional HA + PITR**. **Single-region for M1** (multi-region DR out of scope). | A full regional outage exceeds RTO — accepted for M1. |
| **INFRA-1** | No read-replicas / no balance snapshotting for M1 (justified by the load model). | Not a waiver of HA — NFR-4 still applies. |
| **INFRA-2** | Stateless clustered pods; **any pod handles any webhook**. Cross-pod at-most-once relies on **DB-level dedup**, not pod affinity or in-memory state. | Requires the `operator_events` `UNIQUE(operator, event_id)` index as the anchor. |
| **INFRA-3** | The **billing run is single-runner-safe** — advisory lock / `concurrencyPolicy: Forbid` / dedupe on `(subscription, billing_period)`. | Prevents double-charging across ≥2 pods. |
| **FIN-1** | Money as integer minor units; **tax per line, half-up to the minor unit**, then summed for the document total (never on the rounded total). `gross = net + tax`. | — |

## Observability — golden signals (NFR-9)

The four signals that page an on-call engineer:

1. **Payment success rate** — declines/failures trending up.
2. **Latency** — initiate p95/p99 and balance-read p95 against their SLOs.
3. **Reconciliation drift** — match rate < 100% or drift age > 24 h (the financial-correctness tripwire).
4. **DLQ depth** — `count(operator_events.status = 'DEAD')`, i.e. events the relay could not apply after `MAX_ATTEMPTS=5`.

Telemetry is **opt-in** (OpenTelemetry starts only when an OTLP endpoint is configured), with end-to-end **correlation IDs** (NFR-8) threading a request from ingress through the ledger write.

---

*See also: [Product Decisions & Assumptions](Product-Decisions-and-Assumptions) · [Architecture & Code Generation](Architecture-and-Code-Generation) · [Implemented Modules](Implemented-Modules)*
