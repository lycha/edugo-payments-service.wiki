# Contributing & Spec Process

This service treats **specs as first-class artefacts** and **traceability as a hard requirement**: a line of code must trace back to an acceptance criterion, and a criterion back to the decision that produced it. This page describes the contribution philosophy and the spec-preparation pipeline. Full text: [`CONTRIBUTING.md`](../blob/main/CONTRIBUTING.md).

## Contribution philosophy — four rules that never bend

Whatever the size of the change:

1. **A pull request, never a push to `main`.** If an agent asks permission to commit, the answer is a branch and a PR — never "push it live".
2. **The gate is green before merge.** The static gate is:
   ```bash
   pnpm typecheck && pnpm test
   ```
   There is no separate linter — `tsc --noEmit` *is* the static gate, and `pnpm test` runs the integration suite. Run both locally before opening a PR.
3. **A missing decision is a stop, not a guess.** If a question is genuinely undecided, it goes back to the team — you don't "pick something sensible" and bury the choice in a handler.
4. **API-contract and database changes get an engineer review.** Those two are hard contracts that outlive the change.

## How a large feature gets built

A big feature travels one pipeline, from pinned raw material to code that can be traced back to a decision. **Each stage produces an artefact the next one consumes** — and a purpose-built agent skill drives each hand-off.

```mermaid
flowchart TD
    SRC["raw material<br/>PRD, design handoff, user stories, workshop notes"]
    INV["specs/&lt;context&gt;/feature-inventory.yaml<br/>screens, states, data, transitions — and what is MISSING"]
    WS(["gap-interrogation workshop<br/>humans decide"])
    DEC["decisions<br/>decided, deferred, assumed"]
    SPEC["spec + acceptance criteria<br/>and numbered non-goals"]
    API["openapi/openapi.yaml<br/>API-first, hand-written"]
    MIG["db/migrations/*.sql<br/>migration-first, hand-written"]
    TASK["epic + tickets<br/>sequencing, dependencies"]
    IMPL(["implementation"])
    CR(["code review"])

    SRC -->|prototype-harvest skill| INV
    INV --> WS
    WS -->|gap-interrogation-capture skill| DEC
    DEC --> |spec-writer skill| SPEC
    SPEC --> API
    SPEC --> MIG
    API & MIG -->|agile-task-writer| TASK
    TASK --> IMPL --> CR
    IMPL -.->|"gap found: amend the decision, do not patch"| DEC
```

### The two rules that make the pipeline worth having

- **Traceability runs both ways.** A line of code traces back to an acceptance criterion; a criterion traces back to the decision that produced it. If you cannot walk the line back, either the criterion is missing or the code is.
- **A late discovery goes back to the artefact that owns it.** Finding a gap during implementation means *amending the decision or the spec and coming forward again* — not patching the handler and leaving the spec describing something else.

### Not every change earns the full pipeline

The pipeline is for a feature big enough that people would otherwise argue later about what was agreed. Most changes are smaller — a bug fix, a copy tweak, a new field. Start where it makes sense, but the four ground rules still apply, **especially** a PR, a green gate, and an engineer review the moment the change touches the contract or the database.

## Changing the API contract

`openapi/openapi.yaml` is the source of truth. Routes bind to handlers by `operationId` via `fastify-openapi-glue`; DTO types are generated, never hand-written.

1. Edit `openapi/openapi.yaml`.
2. Run `pnpm codegen:openapi` (or `pnpm codegen`) to regenerate the DTO types.
3. Implement/adjust the handler in the relevant `adapter/http/incoming/`, keeping DTO↔domain translation in the mapper.
4. Map any new domain error in `setErrorHandler` (`src/platform/http/server.ts`) so it surfaces with the right status.

**An API-contract change needs an engineer review.**

## Changing the database

Schema is migration-first — hand-written SQL under `db/migrations/`.

1. `pnpm db:migrate:create <name>` scaffolds a SQL migration.
2. Write the `up` **and a real `down`**; apply with `pnpm db:migrate`.
3. Re-run `pnpm codegen:db` so `kysely-codegen` re-introspects the migrated database — the generated schema must match what actually ran.

Invariants the schema and DAO code must preserve: money as `bigint` minor units, an append-only ledger, `balance == Σ ledger_entries` in the *same* transaction, and idempotency via a unique key. **A database change needs an engineer review.**

## Testing

Tests are **integration tests against real Postgres via Testcontainers** — Docker must be running. `test/setup/postgres.ts` starts a throwaway `postgres:16-alpine`, applies the migrations, and hands back a connection string (separate from your dev DB). Timeouts are 120s; the pool is `forks`.

```bash
pnpm test                                                    # full suite
pnpm test:watch                                              # watch mode
pnpm vitest run test/payments/record-payment.int.test.ts     # a single file
pnpm vitest run -t '<name>'                                   # filter by title
```

## Review

Open a PR against `main`. Use `/code-review` for an automated pass; the `peer-reviewer` skill is available for a deeper review of specs, plans, or code. **A green gate is necessary but not sufficient** — a human still signs off, and any change to the API contract or the database is reviewed by an engineer.

## Project-pinned agent skills

Skills live in `.agents/skills/` and are tracked by `skills-lock.json` — notably `domain-driven-design`, `postgresql-table-design`, `prototype-harvest`, `gap-interrogation-capture`, `agile-task-writer`, `peer-reviewer`, `zod`, and `ponytail`. Each maps to a stage of the pipeline above; use them rather than reinventing the step.

---

*Next: [Architecture & Code Generation](Architecture-and-Code-Generation) →*
