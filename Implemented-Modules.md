# Implemented Modules

This page describes what is **actually built today**, file by file. The OpenAPI contract and the ERD describe the full product vision; this page is the honest subset that has real handlers and passing integration tests. Two epics have landed: **charge lifecycle & payment allocation** and **exactly-once operator ingestion**.

> **Legend:** ✅ implemented with tests · 🟡 contract/schema present, handler stubbed (returns `501`).

## Module map

```
src/payments/
  ledger/         ✅ shared kernel — Money, ledger, balance, payments, operator inbox
  charges/        ✅ receivables — Charge, tax breakdown, allocation
  application/    ✅ PaymentHub orchestrator, recordPayment core, InboxRelay
src/platform/     ✅ config, db, http server + error handling, security, telemetry, DI
```

---

## 1. `ledger/` — the shared kernel (framework-free core)

Owns money, the ledger, the balance, payment recording, and the operator inbox. Depends on **no** framework or DB type.

### `domain/model/`
- **`Money.ts`** — the `Money` value object. Private constructor; `bigint` minor units + a 3-letter currency. Statics `of()`, `zero()`; methods `add()`, `negate()`, `isPositive()`. Immutable; throws `InvalidMoneyError` / `CurrencyMismatchError`.
- **`LedgerEntryType.ts`** — a union of 10 entry types: `CHARGE`, `PAYMENT`, `REFUND`, `PARTIAL_REFUND`, `DISCOUNT`, `LATE_FEE`, `ADJUSTMENT`, `CREDIT`, `FEE`, `CHARGEBACK`. The ledger is append-only; balance is the signed sum.
- **`OperatorEvent.ts`** — inbox types: `OperatorEventStatus` (`PENDING`/`PROCESSED`/`FAILED`/`DEAD`/`DUPLICATE`/`REJECTED`), the claimed-row shape, and `ParsedOperatorEvent` (operator reference, correlation ref, status, amount, currency).

### `domain/Errors.ts`
The whole `DomainError` hierarchy (each carries a `code`): `AccountNotFoundError`, `CurrencyMismatchError`, `InvalidMoneyError`, `DuplicateIdempotencyKeyError`, `EnrollmentNotFoundError`, `ChargeNotFoundError`, `InvalidCursorError`, `InvalidTaxBreakdownError` (INV-7), `UnknownOperatorError`, `MalformedOperatorEventError`, `UnresolvableOperatorEventError` (INV-3).

### `domain/port/` — the ports (interfaces the adapters implement)
- **`PaymentRepository`** — `accountExists`, `findAccountByPaymentIntent`, `confirmPaymentIntent`, `findPaymentByIdempotencyKey`, `insertPayment`, `appendLedgerEntry`, `getBalance`, `incrementBalance`.
- **`UnitOfWork`** + **`RepositoryBundle`** — `withTransaction<T>(work: (repos) => Promise<T>)`; the bundle exposes `{ payments, charges, operatorEvents }`, all sharing one transaction.
- **`OperatorEventRepository`** — the transactional-inbox port: `insertReceived` (dedup on operator+eventId), `claimDueOne` (`FOR UPDATE SKIP LOCKED`), `markProcessed`, `markFailed` (backoff), `markDead` (DLQ).
- **`PaymentOperator`** — the operator port: `name`, `verifySignature(rawBody, signature)`, `parse(payload)`. Plus `PaymentOperatorRegistry` = `ReadonlyMap<string, PaymentOperator>`.

### `adapter/storage/`
- **`PaymentRepositoryDB`** `implements UnitOfWork` — `withTransaction` opens one Kysely transaction and builds the bundle (`PaymentDao` + `ChargeDao` + `OperatorEventDao` on the same trx), committing atomically across all three.
- **`PaymentDao`** `implements PaymentRepository` — bound to an `Executor` (`Kysely | Transaction`). `insertPayment` maps a Postgres unique-violation (`23505`) → `DuplicateIdempotencyKeyError`; `incrementBalance` upserts `account_balances` via `ON CONFLICT … balance + delta`.
- **`OperatorEventDao`** `implements OperatorEventRepository` — `insertReceived` uses `ON CONFLICT DO NOTHING` then re-reads the original id (so it never aborts the enclosing transaction); `claimDueOne` selects `PENDING`/`FAILED`-past-backoff oldest-first with `forUpdate().skipLocked()`.

### `adapter/operator/`
- **`MockPayUOperator`** `implements PaymentOperator` (`name='payu'`) — `verifySignature` is a constant-time HMAC-SHA256 (`timingSafeEqual`) over the raw body; `parse` reads PayU's `{order:{…}}` shape, money as string → `BigInt`. Exports a `signPayU` helper shared with test fixtures.

### `adapter/http/incoming/`
- **`OperatorEventApiImpl`** — `receiveOperatorEvent` (`POST /operator-events/{operator}`): select operator from the registry (400 if unknown), verify HMAC over `request.rawBody` (401 on fail), `insertReceived` inside a UoW transaction. Returns **202** (new) / **200** (duplicate). *No ledger write at ingest.*
- **`PaymentApiImpl`** — `recordPayment` (`POST /payments`): reads the `Idempotency-Key` header, calls `paymentHub.recordPayment`, returns **201** (new) / **200** (replay).
- **`PaymentMapper`** — DTO↔domain translation (`amountMinor` → `BigInt`, balance → `Number`).

---

## 2. `charges/` — the receivables sub-domain

Depends on the ledger kernel; owns the charge, its tax breakdown, keyset pagination, and (via the orchestrator) payment allocation.

### `domain/model/`
- **`Charge.ts`** — the persisted charge shape: ids, status, currency, `netMinor`/`taxMinor`/`grossMinor` (`bigint`), tax rate/treatment/legal reason/jurisdiction.
- **`ChargeStatus.ts`** — `PENDING`, `REQUIRES_ACTION`, `AUTHORIZED`, `SETTLED`, `DECLINED`, `EXPIRED`, `FAILED` (only `PENDING → SETTLED` is exercised in M1).
- **`TaxBreakdown.ts`** — a value object enforcing **INV-7** (`gross == net + tax`) and requiring a legal reason for `EXEMPT`/`ZERO_RATED`. Static `exempt(net, jurisdiction, legalReason)` is the only M1 factory (PL tuition is VAT-exempt).
- **`ChargeCursor.ts`** — a pure keyset cursor over `(createdAt, id)`; `encode`/`decode` (base64url, validates ISO date + UUID, throws `InvalidCursorError`).

### `domain/port/ChargeRepository.ts`
**`ChargeRepository`** — `findAccountByEnrollment`, `resolveTaxRate` (effective-dated lookup), `findChargeByIdempotencyKey`, `findChargeById`, `insertCharge`, `findOpenChargesByAccount`, `findOpenChargesByAccountForUpdate` (row-locked), `listChargesByAccount` (returns record + `allocatedMinor`, no N+1), `updateStatus`, `insertAllocation` (link only, no ledger entry), `sumAllocationsForCharge`, `accountExists`.

### `adapter/`
- **`ChargeDao`** `implements ChargeRepository` — `insertCharge` maps `23505` → `DuplicateIdempotencyKeyError`; `listChargesByAccount` left-joins `payment_allocations` with a `SUM` and a row-value keyset (`(date_trunc('milliseconds', created_at), id) > (cursor)`) to avoid re-returning the boundary row; `findOpenChargesByAccountForUpdate` uses `.forUpdate()`.
- **`ChargeApiImpl`** — `createCharge` (201/200 replay), `getCharge` (200), `listCharges` (200, default limit 50, cursor + status filter). **`ChargeMapper`** builds the DTO with a nested `tax` object and `amountOwedMinor`.

---

## 3. `application/` — the single orchestrator

- **`PaymentHub`** (dep `{ unitOfWork }`) — every use case is one `unitOfWork.withTransaction`:
  - **`recordPayment(cmd)`** — checks `accountExists`, delegates to the shared `recordAndAllocate`. On a concurrent `DuplicateIdempotencyKeyError`, replays the original result from a fresh transaction.
  - **`createCharge(cmd)`** — resolves the account from the enrollment (`EnrollmentNotFoundError`), idempotency check, `resolveTaxRate` (M1 EXEMPT-only), `insertCharge`, then posts a **negative `CHARGE` ledger entry for gross** (arrears) + `incrementBalance` — atomically. Duplicate key → replay.
  - **`getCharge` / `listCharges`** — `listCharges` fetches `limit+1` to compute `nextCursor` and derives `owedMinor = -(gross - allocated)` per row (no N+1).
- **`recordPayment.ts`** — the shared core, run *inside* an open transaction so both `PaymentHub` and `InboxRelay` reuse it without double-recording. `recordAndAllocate`: idempotency check → `insertPayment` → positive `PAYMENT` ledger entry → `incrementBalance` → **`allocateOldestFirst`** (locks open charges `FOR UPDATE`, applies oldest-first, transitions fully-covered `PENDING → SETTLED`, leaves the remainder as **credit** — ledger-neutral, INV-5).
- **`InboxRelay`** (deps `{ unitOfWork, paymentOperators, logger }`, `MAX_ATTEMPTS=5`) — `runInboxRelayOnce()` claims one due row per transaction and applies it: parse (malformed → DEAD), non-`COMPLETED` → PROCESSED no-op, resolve the intent (missing → DEAD per INV-3; already-`CONFIRMED` → DEAD, anti-double-credit), warn on amount mismatch, then `recordAndAllocate` with idempotency key `${operator}:${eventId}`, `confirmPaymentIntent` + `markProcessed` atomically. Transient failures roll back and book a `FAILED`+backoff (or `DEAD`) in a **separate** transaction.

---

## 4. `platform/` — non-domain bootstrap

- **`config/env.ts`** — `loadEnv()` with a Zod schema: `NODE_ENV`, `PORT` (3000), `DATABASE_URL`, `SERVICE_NAME`, optional `OTEL_EXPORTER_OTLP_ENDPOINT`, `OPERATOR_WEBHOOK_SECRET`.
- **`db/database.ts`** — `createDb(connectionString)` → `Kysely<DB>` on a `pg.Pool`.
- **`http/server.ts`** — `buildServer(container)`: Fastify + pino, a custom `application/json` parser that **captures `request.rawBody`** (needed for HMAC), the bearer-auth hook, a preValidation hook stripping empty-string query params, the centralized **error handler** (registered *before* the glue plugin), and `openapiGlue` mounted at `/api/v1`. Unimplemented operations resolve to `501` stubs.
- **`http/security.ts`** — `registerBearerAuth`: an `onRequest` hook (so `401` precedes `400`). Public: the operator-events prefix (HMAC) and `/health`. Checks token presence/shape only — **JWT/JWKS verification is a documented TODO (ASM-4)**.
- **`observability/telemetry.ts`** — `startTelemetry` is opt-in: an OpenTelemetry `NodeSDK` + OTLP exporter start **only** when an endpoint is configured.
- **`container.ts`** — the `Cradle` registry + `buildContainer` (Awilix PROXY). See [Architecture & Code Generation](Architecture-and-Code-Generation#dependency-injection) for the registration table.
- **`main.ts`** — composition root: `loadEnv → startTelemetry → createDb → buildContainer → buildServer → listen`, with graceful `SIGTERM`/`SIGINT` shutdown.

---

## 5. API surface: implemented vs stubbed

Real handlers today:

| Method | Path | operationId |
| --- | --- | --- |
| GET | `/health` | `healthCheck` ✅ |
| POST | `/charges` | `createCharge` ✅ |
| GET | `/charges/{chargeId}` | `getCharge` ✅ |
| GET | `/accounts/{accountId}/charges` | `listCharges` ✅ |
| POST | `/payments` | `recordPayment` ✅ |
| POST | `/operator-events/{operator}` | `receiveOperatorEvent` ✅ |

🟡 The remaining ~27 operations (accounts, enrollments, subscriptions, payment-intents, refunds, adjustments, disbursements, invoices, dunning, reconciliation) are defined in the contract and backed by schema, but resolve to `501` stubs — they are the roadmap the ERD and OpenAPI file describe.

---

## 6. Database migrations

| # | Migration | Adds |
| --- | --- | --- |
| 1 | `…_init_payments_ledger.sql` | Base ledger: `accounts`, `payments` (unique idempotency key, `amount_minor > 0`), `ledger_entries` (append-only, 10-type CHECK, signed amount), `account_balances` (materialized). |
| 2 | `…_payments-core.sql` | Core tables (1/3): `set_updated_at()`/`forbid_mutation()`, billing structure (`child_sub_accounts`, `enrollments`, `subscriptions`, `tax_rates`), `charges` (INV-7 CHECK), `payment_methods`, `payment_intents`, `operator_events` (inbox: dedup UNIQUE + attempts/backoff/DLQ), `payment_allocations`. |
| 3 | `…_payments-operations.sql` | Operations (2/3): maker/checker corrections (`refunds`, `adjustments`, `adjustment_batches`, `disbursements`, all with no-self-approval CHECK), invoicing, dunning, reconciliation (`settlements`, `reconciliation_mismatches`), append-only `audit_log`. |
| 4 | `…_payments-ledger-links.sql` | Ledger links & hardening (3/3): `charge_id`/`correlation_id` on `ledger_entries`, currency CHECKs, and the append-only `forbid_mutation` trigger on `ledger_entries` (INV-4). |

---

## 7. Test coverage (integration, real Postgres via Testcontainers)

Every test runs against a throwaway migrated Postgres. Invariants are re-checked after each money step.

| Test file | Covers |
| --- | --- |
| `exactly-once-invariants.int.test.ts` | End-to-end HTTP ingest → relay: **INV-2** (double delivery = one PAYMENT), **INV-1** (balance == Σ ledger), **INV-3** (unconfirmed → no payment, dead-lettered). |
| `charge-invariants.int.test.ts` | **INV-1**, **INV-5** (overpay → credit), **INV-7** (gross == net + tax), oldest-first, EXEMPT legal reason. |
| `inbox-relay.int.test.ts` | Apply-once, PROCESSED no-op, amount-mismatch warn, already-confirmed → DEAD, atomic rollback → FAILED+backoff. |
| `operator-ingest.int.test.ts` | Valid signature → 202 + one PENDING row + no ledger; invalid → 401; redelivery dedup (INV-2); unknown operator → 400. |
| `allocation.int.test.ts` | Oldest-first, ledger-neutral: full settle, partial leaves PENDING, over-allocation → credit (INV-5), no open charges → all credit. |
| `create-charge.int.test.ts` | PENDING charge + negative CHARGE entry (INV-1/7), idempotency (incl. concurrency), keyset pagination, `404`/`400` mapping. |
| `charge-dao.int.test.ts` | Insert + duplicate rejection, oldest-first, `FOR UPDATE` row-lock, shared transaction across payments + charges. |
| `operator-event-dao.int.test.ts` | Signature verify/reject, string→bigint amount, inbox dedup + `claimDueOne` SKIP LOCKED, intent resolution. |
| `record-payment.int.test.ts` | Records PAYMENT + updates balance; idempotent replay posts no second entry. |
| `server-boot.int.test.ts` | Full contract boots; health works; unimplemented → 501; protected route without bearer → 401. |

---

*Back to [Home](Home) · See the money flows in [Payment Processes & Diagrams](Payment-Processes-and-Diagrams).*
