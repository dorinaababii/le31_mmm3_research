# le31-a-visit-s-open-instant-can-be-rewritten-after-the-fact — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/566-le31-a-visit-s-open-instant-can-be-rewritten-after-the-fact-first-party-visit-opened-at-is-freely-rewritable-in-place-v1-visit-open-instant-immutability.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `566`
- Slug: `le31-a-visit-s-open-instant-can-be-rewritten-after-the-fact`
- Contract file: `features/566-le31-a-visit-s-open-instant-can-be-rewritten-after-the-fact-first-party-visit-opened-at-is-freely-rewritable-in-place-v1-visit-open-instant-immutability.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A visit's open instant can be rewritten after the fact — and three filed features read that column.**

`visit.opened_at` is a plain writable column with no constraint, no trigger, and no immutability mechanism of any kind. **The schema has zero `CHECK` constraints across all ten tables and exactly one `UNIQUE`.**

**Executed on 2026-12-04 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file):

```
STEP 1 create Visit(id=1, opened_at=2026-12-04 06:43:54.668801)
STEP 2 UPDATE visit SET opened_at='2020-01-01T00:00:00Z' -> rowcount=1
STEP 2 RESULT  ACCEPTED — the UPDATE was persisted
STEP 2 READBACK opened_at = 2020-01-01 00:00:00+00:00   (was 2026-12-04 06:43:54.668801)
STEP 2 READBACK the visit now claims it opened 2530 days in the PAST
```

**⭐ AND THE CONTROL PROVES THE GAP IS REAL** (with the complete `Bill` payload — two earlier attempts were rejected for the *wrong* reason, `NOT NULL` on `total_paid` then `closed_by`):

```
STEP 1 first Bill for visit_id=1 -> ACCEPTED
STEP 2 second Bill for the SAME visit_id -> REJECTED: IntegrityError: UNIQUE constraint failed: bill.visit_id
```

**So the schema DOES enforce constraints — exactly one — and the missing immutability guards are genuine gaps.**

⭐ **THE THREE FILED RULES THAT READ THIS COLUMN — and each of them leaves the anchor writable:**

| feature | the rule it implements | reads |
|---|---|---|
| **542** | `visit.closed_at` must not precede `visit.opened_at` | `visit.opened_at` |
| **554** | `bill.paid_at` must not precede the visit's opening | `visit.opened_at` |
| **556** | `order_item.fired_at` must not precede the visit's opening | `visit.opened_at` |

**⭐ AND THE CORPUS RECORDED THIS AND DELIBERATELY DECLINED IT.** Feature 542's *Open questions* 5, verbatim: *"Does the same rule apply to `visit.opened_at` itself being rewritten? `opened_at` is equally rewritable … **This slice does not own `opened_at`'s mutability** … **It is NOT taken by this slice.**"* — **the same disclaimer in 554, 556, and the 542 HANDOFF**, which names all three of today's picks: *"The same question applies to `batch.prepared_at` and `shift.opened_at`."*

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py` (the CANDIDATE A section). The control is `/opt/data/le31-daily-2026-12-04-scripts/parent_control.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no code writes `visit` today** (there is no orders router), so the defect is **LATENT, not corrupting**. ⭐ **But the write paths are coming: 542, 554 and 556 all specify rules over this column, and none of them will notice the anchor is mutable — because that is a different question, and each one said so.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/542-le31-a-visit-can-close-before-it-opened-…md` BEFORE implementing** — it is the corpus's authority on the visit's span, on the `CHECK` mechanism, and on the *Open questions* 5 that is the source of this pick. **And read `features/554-…md` and `features/556-…md`** — they are the two other readers of this column. ⭐ **And read `features/413-le31-database-triggers-…md` if the implementer chooses a trigger** — it is the corpus's mechanism authority.

## Files the slice touches

- **`backend/app/models.py`** — `class Visit` only: the `__table_args__` entry, **if the implementer chooses a `CHECK`**.
- **OR a new trigger module** — ⭐ **if the implementer chooses a trigger. Read feature 413 first for where the project puts its trigger DDL; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that a visit's open instant is fixed for the life of the visit.

**⚠️ Do NOT touch `class Shift` or `class Batch`.** ⭐ **Features 567 and 568, filed by the same pass, own `shift.opened_at` and `batch.prepared_at`.** Two slices, two tables, two rules — **they must not be merged**, and neither depends on the other.

**⚠️ Do NOT touch `visit.closed_at`, `visit.table_id`, `visit.server_id`, `visit.party_size`, `visit.adults`, `visit.children`.** Features **542**, **538**, **539**, **533** and **563** own those.

**⚠️ Do NOT change `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**

**NOT touched:** `index.html` (feature **08**'s scope — a thirteen-way collision zone: 465/466/467/474/475/476/484/487/489/509/511/516/565), every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A visit's open instant is a fact about the floor, not a kitchen instruction.**

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py` (the CANDIDATE A section). **Before the fix it prints `STEP 2 UPDATE visit SET opened_at='2020-01-01T00:00:00Z' -> rowcount=1` and `STEP 2 READBACK opened_at = 2020-01-01 00:00:00+00:00`.** After the fix, the same probe must show the rewrite **REFUSED** and the visit still holding its original instant.

**The negative control is load-bearing.** A test that asserts *"a visit's open instant cannot be rewritten"* **must fail** when the rule is removed — remove the rule and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. `UPDATE visit SET opened_at = <other instant> WHERE id = 1` → **REJECTED**.
2. ⭐ **A `Visit` INSERTED with a valid `opened_at`** → **ACCEPTED**. ⭐ **This assertion is load-bearing: `opened_at` is written by `default_factory=utcnow` at insert, and a rule that refuses the insert breaks every write path.**
3. ⭐ **An `UPDATE` that does NOT change `opened_at`** — e.g. `UPDATE visit SET closed_at = <instant> WHERE id = 1` → **ACCEPTED**. ⭐ **Essential: a rule that fires on every `UPDATE visit` would break feature 542's close path and features 538/539/533's legitimate column rewrites.**
4. ⭐ **An `UPDATE` that changes `visit.party_size`** (e.g. `2` → `4`) → **ACCEPTED** — feature **533**'s rewrite must keep working.
5. ⭐ **An `UPDATE` that changes `visit.table_id`** → **ACCEPTED** — feature **538**'s rewrite must keep working.
6. An `UPDATE` that changes `visit.server_id` → **ACCEPTED** — feature **539**'s rewrite must keep working.
7. ⭐ **The rule read back** from the created database (a constraint in `__table_args__`, or a trigger in `sqlite_master`) → **present**.
8. ⭐ **The neighbouring rules still hold:** a `Visit` with `closed_at` earlier than `opened_at` is still **REJECTED** (feature 542's rule must not be broken by this slice).
9. **No file outside the scope list changed**: `git diff --stat` shows the mechanism file, the tests and `PROJECT_CHARTER.md` only.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venv on this VPS. **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip. Do not report the Postgres behaviour as tested.** ⭐ **And the migration story must be recorded** — feature **446** recorded that `create_all()` cannot add a constraint to an existing table.

**⭐ THE MECHANISM IS DIALECT-SENSITIVE AND THE CONTRACT NAMES IT.** ⭐ **A plain SQL `CHECK` evaluates a row's own values and CANNOT compare against the row's previous value — so "unchanged since insert" is generally NOT expressible as a `CHECK`.** The implementer must read feature 413 (triggers) and features 404/446 (the `CHECK` family) and record the choice. ⭐ **If the implementer chooses a trigger, `RAISE(ABORT, ...)` is SQLite syntax and Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body — write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⭐ THE NULL-SEMANTICS TRAP.** The created schema renders `opened_at DATETIME` (nullable) even though `default_factory=utcnow` always supplies a value. ⭐ **A rule that depends on the column being non-null is vacuously true for a null** (feature **91**'s shape). **The implementer must state whether the rule depends on `opened_at` remaining non-null, and must not leave that unstated.**

## Rollback / feature-removal path

1. Remove the rule (the constraint or the trigger).
2. Remove the tests.
3. Remove the charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. ⭐ **The one caveat: because §3.3 forbids editing ledger rows, a visit whose `opened_at` was rewritten while the rule was absent is permanently misdated — the rollback does not undo the rewrite.** Dropping the rule re-opens the defect; it does not repair history.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **Feature 542 keeps working** — the visit's span rule (`closed_at` ≥ `opened_at`) is unaffected.
- **Features 554 and 556 keep working** — they compare a payment instant and a firing instant against `visit.opened_at`; they will again be defeatable by a rewrite of that column.
- **Features 538 / 539 / 533 keep working** — the visit's table, server and party size remain rewritable.
- **Feature 563 keeps working** — the party triple's `CHECK` is a different rule on the same table.
- **Features 410 / 405 keep working** — the business-day helper is untouched; it will again read a movable anchor.
- **Features 428 / 415 / 541 keep working** — the open-visit population and the bill→visit edge are untouched.

## Adjacent work (recorded, NOT picked)

- **`visit.closed_at`'s mutability** — ⭐ **NOT taken.** Feature 542's `CHECK` governs the pair's ordering; the executed proof in 542's own family shows the same rewritability, but this slice is scoped to the anchor. **Recorded in the contract's *Open questions* 4's neighbourhood.**
- **`visit`'s delete guard** — ⭐ **no feature owns it.** Recorded in feature **564**'s *Open questions* 4 and **not taken** — this slice is about one column's mutability, not about deletion.
- **`visit.table_id` / `server_id` / `party_size`** — owned by **538**, **539**, **533**.
- **The party triple's `CHECK`** — feature **563**.
- **`shift.opened_at`** — ⭐ **filed by this same pass as feature 567.** A different table.
- **`batch.prepared_at`** — ⭐ **filed by this same pass as feature 568.** A different table.
- **A generic "immutable once written" mechanism across all tables** — ⭐ **deferred by recorded default** (contract *Open questions* 5).
