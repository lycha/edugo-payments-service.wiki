# Product Decisions & Assumptions

Every behaviour in this service traces back to a **decision** made in a gap-interrogation workshop (2026-09-21, with follow-ups 2026-09-22), or to an explicit **assumption** with a revisit trigger. This page is the product-level record: goals, the decisions that shaped scope, the assumptions the build rests on, and what was deliberately left out. Sources: [`docs/prd.md`](../blob/main/docs/prd.md), [`specs/payments/decisions.yaml`](../blob/main/specs/payments/decisions.yaml), [`specs/payments/spec.md`](../blob/main/specs/payments/spec.md).

> **Governing philosophy:** *a missing decision is a stop, not a guess.* Nothing is silently dropped — a deferred item becomes a numbered non-goal, an assumption carries a revisit trigger, and an open item names an owner. See [Contributing & Spec Process](Contributing-and-Spec-Process).

## Goals & non-goals (PRD §3)

| Goals | Non-goals (this iteration) |
| --- | --- |
| **G1** — shift the majority of collections to automatic **pull**; keep **push** for arrears/ad-hoc. | Institutional / B2B payers (noted for the real product). |
| **G2** — guarantee `balance == Σ ledger history` at all times (immutable, auditable). | Multi-currency — **PLN only** for now. |
| **G3** — handle month-start concentration reliably: **exactly-once**, no data loss. | Direct KSeF integration (handled via the accounting system). |
| **G4** — full operations: refunds (incl. partial), discounts, late fees, corrections, overpayments, arrears. | Full fraud/AML platform (basic protections only). |
| **G5** — on-demand invoices; feed accounting (SALDEO → KSeF). | |
| **G6** — extensible to multiple operators (cost-based routing; Stripe for foreign markets). | |

## Key product decisions (from the workshop)

| # | Decision |
| --- | --- |
| **Q-1** — Account model | The balance-bearing unit is **one account per parent** (the primary user). Bank-style: a parent profile with **N child sub-accounts** (one per child); each classroom onboarding is an **enrollment** linked to a sub-account. The **parent balance is the single authoritative balance**; per-student / per-class figures are computed views. |
| **Q-2** — Operator integration | **Design for the worst case:** verify HMAC and **own dedup + idempotency** — never rely on an operator-supplied idempotency key (derive it from `(operator, operator_event_id)`). Build an **operator abstraction/port**; first operator **PayU**. For this exercise the operator is **mocked** behind the port. *(Escalated: real PayU contract must be confirmed before live integration.)* |
| **Q-4** — Manual corrections | **Maker/checker** (two distinct users, no self-approval) is required for **all** manual money-moving operations — refunds, adjustments, disbursements, dunning overrides. |
| **Q-5** — Time | Business timezone = **Europe/Warsaw** (billing day, dunning windows); timestamps are **stored in UTC**. |
| **Q-6** — Dunning | Retry + comms at **Day 0 / +3 / +7 / +10**, **access block at +14** (Europe/Warsaw); email + in-app, one message per step, daytime send-window. |
| **Q-6** — State machine | Define **our own canonical** charge/payment state machine and **map operator outcomes onto it** — never adopt operator vocabulary. *(See the [state machine](Payment-Processes-and-Diagrams#the-charge--payment-state-machine).)* |
| **Q-6** — RBAC | **Parent** → own account only; **Admin / back-office** → operations, all under maker/checker; **Accounting** → invoices/settlement. Authorization is enforced *inside* payments from a validated JWT. |
| **Q-6** — Ledger transaction | Ledger append **+** balance update happen in **one DB transaction**; the balance update is atomic (INV-1). |
| **Q-6** — Balance reads | **Materialized balance ⇒ O(1) reads** (no Σ-over-history recompute); ledger history is paginated. |
| **Q-6** — Cancellation | Cancellation **stops billing + prorates the current charge**; the account and ledger **persist** (cancellation ≠ deletion). A charge is cancellable only while `PENDING`/`REQUIRES_ACTION`; once `SETTLED`, reversal is only via refund/chargeback. |
| **Q-6** — Retries | **Bounded exponential backoff, max 5 attempts → DLQ → back-office queue**; manual operator replay from there. |
| **Q-6** — PII minimization | In payments, the **only PII stored is the parent's billing information**. Students (minors) are referenced by opaque id; their PII lives in the out-of-scope student system. |

### Follow-up decisions (2026-09-22)

- **FU-1 / FU-2 — Dunning window & ceiling:** comms send **only 09:00–20:00 Europe/Warsaw** (else hold to the next in-window time); the fatigue ceiling **is** the one-message-per-step count — exactly **5 messages/cycle** (Day 0/+3/+7/+10 + the +14 block notice).
- **FU-3 — Refund auto-approve threshold:** set to **100 PLN** (Finance) — below it a single approver suffices; above it, full maker/checker.
- **FU-7 — IdP confirmed** for this exercise (ASM-4); re-verify with the platform team before production auth.

## Assumptions the build rests on

**Business assumptions confirmed with EduGo (PRD §7):**

| # | Assumption |
| --- | --- |
| A1 | ~35k paying parents (≈1.4–1.5 children/parent; 50k = students + tutors). |
| A2 | Payments **normally distributed** around the billing day → **peak ≈ single-digit TPS** (~2–5/s; low tens with growth). **Optimize for correctness, not throughput.** |
| A3 | Growth **≥30% YoY**. |
| A4 | **PLN only** (this exercise). |
| A5 | **Fixed monthly fee** per subscription, prorated to actual usage on cancellation. |
| A6 | **Same billing day** for all except the first month (prorated / pay before first class). New:existing = 5–20%/month. |
| A7 | **A new order triggers the first charge**; a recurring billing run generates subsequent charges. |
| A8 | **Dunning = automated communication → access block.** |
| A9 | **Invoices on demand.** |
| A10 | Accounting via **SALDEO**; **KSeF via accounting**, not direct. |
| A11 | Card data **tokenized at the operator** → **PCI SAQ-A**; store tokens/mandates only. |
| A12 | Stack: **TypeScript + GCP**; team of 3. |

**Technical assumptions with revisit triggers (spec §7):**

| # | Assumption | Revisit when |
| --- | --- | --- |
| **ASM-1** | Operator webhooks are **at-least-once and HMAC-signed**, with no operator-supplied idempotency key (we own dedup). | The real PayU contract is obtained / before first live integration. |
| **ASM-2** | A charge with no operator confirmation **expires after 72h** (`PENDING → EXPIRED`). | Ops confirms real operator confirmation latencies. |
| **ASM-3** | Dunning intervals **0/+3/+7/+10 → block +14** (send-window and ceiling now concrete). | After M1 real collection data (arrears / collection-rate). |
| **ASM-4** | EduGo operates a central **IdP** issuing OIDC/JWT (`sub`, `role`, `acr`/MFA) + a JWKS endpoint. | Confirmed for the exercise; re-verify with the platform team before production auth. |

## Explicit non-goals (spec §5)

Each traces to a deferred decision:

- **NG-1 / NG-2** — no UI concerns (loading states, accessibility) — this is a backend service.
- **NG-3 / NG-8** — no live SALDEO/KSeF or operator integration; both are **ports, mocked** for M1. SALDEO/KSeF stays the legal fiscal system of record.
- **NG-4** — no teacher/instructor payouts (charge-level attribution retained for a future payout feature).
- **NG-5** — chargebacks don't re-open the receivable and post no chargeback fee this iteration.
- **NG-6** — no billing-note document, no multi-jurisdiction tax; the in-scope tax document is the Invoice, tax scope is **Poland only**.
- **NG-7** — minor-access-block legal-risk handling not modelled this iteration.
- **NG-9** — **no balance snapshotting, no read-replicas** for M1 (INFRA-1).
- **NG-10** — **no automatic cost-based operator routing; failover is manual** for M1 (the abstraction exists to prove it).

## Open items (owners assigned)

| ID | What | Owner | Status |
| --- | --- | --- | --- |
| **E-OPERATOR-CONTRACT** | Confirm PayU webhook guarantees, settlement format, refund/chargeback/mandate APIs. | CTO | Open — confirm before live integration (rests on ASM-1; mocked for M1). |
| **E-RETENTION-POLICY** | Exact retention-vs-erasure policy for minors' data. | DPO / Legal | Deferred (the high-level rule stands). |
| **Q-3** | SALDEO/KSeF integration specifics. | CTO | Deferred / mock-only. |

---

*See also: [Non-Functional Requirements & Technical Decisions](Non-Functional-Requirements-and-Technical-Decisions) · [Payment Processes & Diagrams](Payment-Processes-and-Diagrams)*
