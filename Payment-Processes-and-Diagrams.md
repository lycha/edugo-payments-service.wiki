# Payment Processes & Diagrams

This page walks the **key components** and the **money-movement processes**, each with the diagram that encodes its rules. The through-line: a charge and the money that settles it are **decoupled**, money moves **only** when a signed operator confirmation is applied to the ledger in **one transaction**, and status is **pulled, never pushed**.

## Key components

| Component | Role |
| --- | --- |
| **Payments API** (Fastify) | REST `/api/v1`, webhook ingest (fast ACK, no business logic), status-polling reads. |
| **PaymentHub** | The single domain orchestrator; wraps every use case in one transaction via `UnitOfWork`. |
| **UnitOfWork / RepositoryBundle** | One Kysely transaction handing the callback `{ payments, charges, operatorEvents }` DAOs on the same trx. |
| **Ledger** (`ledger_entries`) | Append-only source of truth; `balance == Σ entries`. |
| **Operator inbox** (`operator_events`) | Transactional inbox; `UNIQUE(operator, event_id)` gives at-most-once. |
| **Inbox Relay** (CronJob) | Drains the inbox, applies each event exactly-once, records the `PAYMENT`. |
| **CronJobs** | Billing run, dunning, reconciliation — single-runner via advisory lock. |
| **Operator Router + adapters** | One `PaymentOperator` port, N adapters (PayU/Tpay/Stripe); the domain never names an operator. |

## The charge / payment state machine

EduGo's **own** canonical lifecycle — operator outcomes are *mapped onto* these states, never the reverse.

```mermaid
stateDiagram-v2
    direction TB

    state "FAILED / DECLINED" as FAILDECL

    [*] --> PENDING: billing run (pull) / first-order charge

    PENDING --> REQUIRES_ACTION: Strong Customer Authentication required (first payment)
    PENDING --> AUTHORIZED: merchant-initiated auth OK (recurring, no auth step)
    REQUIRES_ACTION --> AUTHORIZED: customer authentication completed
    AUTHORIZED --> SETTLED: captured → PAYMENT ledger entry

    PENDING --> FAILDECL: operator declines / pull charge fails
    REQUIRES_ACTION --> FAILDECL: authentication failed / abandoned
    PENDING --> EXPIRED: no confirmation for 72h
    REQUIRES_ACTION --> EXPIRED: no confirmation for 72h
    PENDING --> CANCELLED: cancelled before settle
    REQUIRES_ACTION --> CANCELLED: cancelled before settle

    FAILDECL --> Dunning
    state Dunning {
        [*] --> COMMS: comms Day 0/+3/+7/+10
        COMMS --> BLOCKED: unpaid → access block (+14d)
    }
    Dunning --> SETTLED: payment received → recover + unblock

    SETTLED --> REFUNDED: refund (maker/checker, reversing entry)
    SETTLED --> CHARGEBACK: operator reversal (reversing entry)

    SETTLED --> [*]
    EXPIRED --> [*]
    CANCELLED --> [*]
    REFUNDED --> [*]
    CHARGEBACK --> [*]

    note right of EXPIRED
        No-charge terminal (INV-3):
        never recorded as paid.
        Owned by reconciliation,
        NOT dunning.
    end note
```

**Rules the diagram encodes:**

- **Two entry paths.** A *customer-initiated* transaction (CIT — the first payment) needs **Strong Customer Authentication** → `REQUIRES_ACTION`; recurring *merchant-initiated* transactions (MIT) authorize without customer interaction (`PENDING → AUTHORIZED`).
- **`SETTLED` is the only paid state** — it writes the `PAYMENT` ledger entry (INV-3). After settlement, the only reversals are `REFUNDED` (maker/checker + idempotency key) or `CHARGEBACK`; both are new reversing entries (INV-4).
- **`EXPIRED` ≠ `FAILED/DECLINED`.** `EXPIRED` = no operator response within 72h — a no-charge terminal owned by reconciliation. `FAILED/DECLINED` = operator actively rejected → enters dunning immediately.
- **Dunning is recoverable.** Any successful payment during comms or block → immediate unblock, state cleared, charge recovered to `SETTLED`.

---

## Process 1 — Pull auto-charge (the money path)

The recurring collection path: a scheduled billing run charges a stored payment method (merchant-initiated), the operator confirms **asynchronously** via a signed webhook, and the payment is recorded to the ledger by the inbox relay in **one transaction**.

```mermaid
sequenceDiagram
    autonumber
    participant CRON as Billing Run<br/>(CronJob)
    participant OP as Payment Operator<br/>(PayU)
    participant API as Payments API<br/>(webhook ingest)
    participant RELAY as Inbox Relay<br/>(CronJob)
    participant DB as Payments DB
    participant PLAT as EduGo Platform

    Note over CRON,DB: 1 — Billing run (scheduled pull, on the billing day)
    CRON->>DB: acquire advisory lock (single-runner)
    CRON->>DB: select due subscriptions → create charges (PENDING)
    loop each due charge
        CRON->>OP: charge stored token<br/>(merchant-initiated, idempotency key)
        OP-->>CRON: 202 accepted (result comes async)
    end
    CRON->>DB: release lock

    Note over OP,DB: 2 — Operator confirms (asynchronous webhook)
    OP->>API: POST /webhooks/operator (signed)
    API->>API: source-IP allowlist + verify signature
    API->>DB: INSERT operator_events<br/>UNIQUE(operator, event_id) — dedup
    API-->>OP: 200 ACK (fast, no business logic)

    Note over RELAY,DB: 3 — Inbox relay records the payment (~1 min tick)
    RELAY->>DB: claim rows FOR UPDATE SKIP LOCKED (skip processed)
    rect rgb(230,240,255)
    Note over RELAY,DB: one DB transaction — exactly-once effect (INV-2/3)
    alt operator confirmed the charge
        RELAY->>DB: append PAYMENT ledger entry
        RELAY->>DB: update balance (balance == Σ ledger, INV-1)
        RELAY->>DB: charge → SETTLED · mark event processed
    else declined / failed
        RELAY->>DB: charge → FAILED · mark event processed
        Note over RELAY,DB: no ledger entry (INV-3) → enters dunning
    end
    end

    Note over API,PLAT: 4 — EduGo learns by polling (no push)
    PLAT->>API: GET account status (poll)
    API->>DB: read balance & charge state
    API-->>PLAT: settled / current balance
```

**Why it's shaped this way:**

- **The charge and the money are decoupled.** The billing run only *creates* charges and *asks* the operator; it never moves money. A billing-run crash mid-loop cannot post a phantom payment.
- **The webhook does almost nothing.** It verifies the signature, writes the raw event to the inbox, and returns `200`. `UNIQUE(operator, event_id)` is the dedup → at-most-once (INV-2); a duplicate webhook is a no-op insert.
- **One transaction is the whole correctness story.** The relay appends the `PAYMENT` entry, updates the balance, and marks the charge `SETTLED` + the event processed *together*. A crash before commit re-processes safely.
- **Status is pulled, not pushed.** Balance is eventually consistent (~1–2 min, the relay cadence); instant confirmation is not a requirement.

---

## Process 2 — Push payment (hosted page / redirect)

A parent initiates a payment (first charge, ad-hoc top-up, or arrears), completes it on the operator's **hosted page** with SCA, and is redirected back. **The redirect is UX only** — the account moves only from the signed webhook, exactly as in the pull path.

```mermaid
sequenceDiagram
    autonumber
    participant PARENT as Parent<br/>(browser)
    participant PLAT as EduGo Platform
    participant API as Payments API
    participant OP as Payment Operator<br/>(PayU, hosted page)
    participant DB as Payments DB
    participant RELAY as Inbox Relay<br/>(CronJob)

    Note over PARENT,OP: 1 — Initiate (parent-initiated)
    PARENT->>PLAT: "Pay now"
    PLAT->>API: create push payment<br/>(service-to-service + user JWT, idempotency key)
    API->>DB: create charge (PENDING)
    API->>OP: create hosted checkout session (amount, return URL)
    OP-->>API: hosted-page URL
    API-->>PLAT: redirect URL
    PLAT-->>PARENT: redirect to operator

    Note over PARENT,OP: 2 — Hosted page + authentication (card stays at operator)
    PARENT->>OP: enter card + complete Strong Customer Authentication
    OP-->>PARENT: redirect back to EduGo
    Note over PARENT,PLAT: redirect return is UX only — NOT proof of payment

    Note over OP,RELAY: 3 — Authoritative result via webhook (same path as pull)
    OP->>API: POST /webhooks/operator (signed)
    API->>DB: verify signature → INSERT operator_events (dedup)
    API-->>OP: 200 ACK (fast, no business logic)
    rect rgb(230,240,255)
    Note over RELAY,DB: one DB transaction — exactly-once (INV-2/3)
    RELAY->>DB: append PAYMENT ledger entry + update balance (INV-1)<br/>charge → SETTLED (or FAILED)
    end

    Note over PARENT,DB: 4 — Result shown after confirmation (poll, not the redirect)
    PARENT->>PLAT: view balance / payment status
    PLAT->>API: GET account status (poll)
    API-->>PLAT: settled / current balance
```

**Why:** crediting an account when the browser lands back on EduGo is the classic double-/lost-payment bug — the user can close the tab, the network can drop, the return can be forged. So this path **reuses the pull path's inbox + relay verbatim**. Payments is not a browser-facing service; the card never touches it (PCI SAQ-A). The first payment is customer-initiated with SCA; subsequent recurring charges use the pull path.

---

## Process 3 — Dual-operator routing

One `PaymentOperator` port (`charge`, `refund`, `createHostedSession`, `verifyWebhook`, `parseSettlement`), several adapters behind it, and a **router** that picks an operator per charge. The domain never names an operator.

```mermaid
flowchart LR
    hub[PaymentHub<br/>charge / refund] --> router{Operator Router}

    router -->|recurring: mandate affinity| payu
    router -->|PLN: lowest cost| payu
    router -->|PLN: failover| tpay
    router -->|foreign market| stripe

    subgraph port["PaymentOperator port — one interface"]
        payu[PayU adapter]
        tpay[Tpay adapter]
        stripe[Stripe adapter]
    end

    payu --> ePayU[(PayU)]
    tpay --> eTpay[(Tpay)]
    stripe --> eStripe[(Stripe)]

    classDef focus fill:#1168bd,stroke:#0b4884,color:#fff;
    class router focus
```

**Routing policy (priority order):** 1. **Mandate/token affinity** — a stored token is operator-specific; recurring charges must route to the operator that tokenized it (overrides cost). 2. **Currency/market** — PLN → domestic (PayU/Tpay); foreign → Stripe. 3. **Cost** — among eligible healthy operators, lowest fee. 4. **Health/failover** — skip an unhealthy operator, fall back to the alternate.

**Failover is safe only on a *definitive* failure** (connection refused / DNS). On a bare timeout the primary may have actually charged, so the charge is left `PENDING` and resolved by the webhook or reconciliation — **never** blind-retried on the other operator (that would double-charge). The chosen operator is recorded on the charge, so inbound webhooks correlate back and are verified with *that* operator's HMAC secret.

> **M1 scope:** PLN only, so PayU is the effective primary. The abstraction and a second adapter exist to *prove* routing and failover; Stripe is designed here, wired later.

---

## Process 4 — Reconciliation (the daily safety net)

The independent check that the ledger and the operator agree — so INV-3 is *verified*, not just intended.

```mermaid
sequenceDiagram
    autonumber
    participant RECON as Reconciliation<br/>(CronJob, daily)
    participant OP as Payment Operator<br/>(PayU)
    participant DB as Payments DB<br/>(ledger)
    participant BO as Back-office queue<br/>+ ops alert

    Note over RECON,DB: 1 — Ingest settlement (single-runner via advisory lock)
    RECON->>OP: fetch daily settlement (transactions, fees, payout total)
    OP-->>RECON: settlement report
    RECON->>DB: persist settlement rows

    Note over RECON,BO: 2 — Three-way match: ledger ↔ operator status ↔ payout
    loop each settled transaction
        RECON->>DB: find matching PAYMENT ledger entry (amount, status)
        alt agrees on all three
            RECON->>DB: mark matched · post operator fee as a separate entry
        else divergence
            RECON->>DB: mark mismatch
            RECON->>BO: enqueue exception + alert (severity by drift amount)
        end
    end

    Note over RECON,BO: 3 — Payout-level check
    RECON->>DB: assert payout total == Σ(settled txns) − fees
    opt payout does not balance
        RECON->>BO: enqueue payout mismatch + alert
    end

    Note over RECON,DB: 4 — Metrics
    RECON->>DB: record match rate & drift age (target 100%, ≤24h)
```

**Mismatch taxonomy** (all route to the back-office queue + ops alert, **never** to the parent): ledger payment absent from settlement (the INV-3 guard); operator settled with no ledger entry (a missed/dead-lettered webhook); amount mismatch; fee mismatch; refund/chargeback out of sync; settlement-window timing; payout total ≠ Σ(settled) − fees.

**Why:** fees are their own ledger entries (never folded into the payment), so gross/fee/net stay separately auditable. Reconciliation **flags; humans correct** — it never mutates a posted entry; a confirmed correction is a new reversing entry via maker/checker. The SLO lives here: **100% match rate, drift detected within 24h.**

---

## Data model (ERD)

The append-only `ledger_entries` is the spine; `account_balances` is the materialized 1:1 view of `Σ entries`. `accounts` is the single balance-bearing root; `child_sub_accounts → enrollments → subscriptions` are billing structure, not balances. See [Implemented Modules](Implemented-Modules) for which of these tables are live today, and [`docs/diagrams/erd-schema.md`](../blob/main/docs/diagrams/erd-schema.md) for the full ERD.

```mermaid
erDiagram
    accounts ||--|| account_balances : "has (1:1)"
    accounts ||--o{ child_sub_accounts : "children"
    child_sub_accounts ||--o{ enrollments : "enrolls"
    enrollments ||--o{ subscriptions : "billed by"
    accounts ||--o{ charges : "owes"
    subscriptions ||--o{ charges : "generates"
    accounts ||--o{ payments : "pays"
    payments ||--o| payment_intents : "confirms"
    payments ||--o{ operator_events : "confirmed by"
    payments ||--o{ payment_allocations : "allocated"
    charges ||--o{ payment_allocations : "settled by"
    accounts ||--o{ ledger_entries : "ledger"
    payments ||--o{ ledger_entries : "posts"
    charges ||--o{ ledger_entries : "posts"

    accounts {
        uuid id PK
        text currency
        text status
    }
    account_balances {
        uuid account_id PK,FK
        bigint balance_minor
    }
    charges {
        uuid id PK
        uuid account_id FK
        text status
        bigint net_minor
        bigint tax_minor
        bigint gross_minor
        text idempotency_key
    }
    payments {
        uuid id PK
        uuid account_id FK
        bigint amount_minor
        text idempotency_key
    }
    operator_events {
        uuid id PK
        uuid payment_id FK
        text operator
        text operator_event_id
        text status
        integer attempts
    }
    payment_allocations {
        uuid id PK
        uuid payment_id FK
        uuid charge_id FK
        bigint amount_minor
    }
    ledger_entries {
        uuid id PK
        uuid account_id FK
        text entry_type
        bigint amount_minor
    }
```

---

*Next: [Implemented Modules](Implemented-Modules) →*
