# le31-a-batch-s-preparation-instant-can-be-rewritten-after-the-fact — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/568-le31-a-batch-s-preparation-instant-can-be-rewritten-after-the-fact-first-party-batch-prepared-at-is-freely-rewritable-in-place-v1-batch-preparation-instant-immutability.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `568`
- Slug: `le31-a-batch-s-preparation-instant-can-be-rewritten-after-the-fact`
- Contract file: `features/568-le31-a-batch-s-preparation-instant-can-be-rewritten-after-the-fact-first-party-batch-prepared-at-is-freely-rewritable-in-place-v1-batch-preparation-instant-immutability.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A batch's preparation instant can be rewritten after the fact — and a valid ledger row becomes invalid without any ledger row being touched.**

`batch.prepared_at` is a plain writable column with no constraint, no trigger, and no immutability mechanism of any kind. **The schema has zero `CHECK` constraints across all ten tables and exactly one `UNIQUE`.**

**Executed on 2026-12-04 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with one batch and one ledger row):

```
STEP 1 create Batch(id=1, prepared_at=2026-12-04 06:43:58.582131)
STEP 1b create StockEntry(id=1, batch_id=1, at=2026-12-04 06:43:58.590041)
STEP 2 UPDATE batch SET prepared_at -> rowcount=1  ACCEPTED
STEP 2 READBACK batch.prepared_at = 2020-01-01 00:00:00+00:00
STEP 3 READBACK stock_entry.at     = 2026-12-04 06:43:58.590041
STEP 3 READBACK -> the ledger row now reads as SOLD 2529 days, 6:43:58.590041 AFTER the batch was prepared
```

⭐ **THE LEDGER ROW WAS VALID WHEN IT WAS WRITTEN — the sale came 7 ms after the preparation — and the rewrite made it INVALID. No ledger row was touched.**

⭐ **AND THE REWRITE WORKS IN BOTH DIRECTIONS**, so the defect is **"the anchor is unconstrained", not "the anchor can be too early"** — ⭐ **the rule to write is immutability, not a bound.**

**⭐ AND THE CONTROL PROVES THE GAP IS REAL** (with the complete `Bill` payload — two earlier attempts were rejected for the *wrong* reason, `NOT NULL` on `total_paid` then `closed_by`):

```
STEP 1 first Bill for visit_id=1 -> ACCEPTED
STEP 2 second Bill for the SAME visit_id -> REJECTED: IntegrityError: UNIQUE constraint failed: bill.visit_id
```

⭐ **THE TWO FILED RULES THIS VOIDS — and each of them leaves the anchor writable:**

| feature | the rule it implements | reads |
|---|---|---|
| **543** | `batch.expires_at` must not precede `batch.prepared_at` | `batch.prepared_at` |
| **555** | `stock_entry.at` must not precede `batch.prepared_at` | `batch.prepared_at` |

**⭐ THE EXECUTED PROOF IS PRECISELY THE CASE 555 EXISTS TO PREVENT — a sale reading as earlier than its batch's preparation — ARRIVED AT THROUGH THE OTHER DOOR.**

⭐ **AND THE CORPUS RECORDED THIS AND DELIBERATELY DECLINED IT, TWICE.** Feature 543's *Open questions* 3 and feature 555's *Open questions* 3, verbatim: *"`prepared_at` is equally rewritable and **no feature owns its mutability** … **This slice does not own it** … **It is NOT taken by this slice.**"* ⭐ **And 555's own body rejects the obvious shortcut**: *"A copy of `batch.prepared_at` on `stock_entry` would drift whenever the batch's preparation were rewritten — and **nothing owns `Batch.prepared_at`'s mutability either**."* ⭐ **So the fix is to make the anchor trustworthy, not to duplicate it.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py` (the CANDIDATE C section). The control is `/opt/data/le31-daily-2026-12-04-scripts/parent_control.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no code writes `batch` or `stock_entry` today** (the cook bot's write path is not implemented; features **468** / **488** own that), so the defect is **LATENT, not corrupting**.

⭐ **AND THE ASYMMETRY THAT MAKES IT URGENT: because §3.3 forbids updating or deleting ledger rows, once a `StockEntry` is written against a moved anchor it is wrong permanently.** **The correction that would fix it is the very operation the charter prohibits** — so the anchor, not the row, is the thing to protect.

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/543-le31-a-batch-can-expire-before-it-was-prepared-…md` BEFORE implementing** — it is the corpus's authority on the batch's window, on the `CHECK` mechanism, and on the *Open questions* 3 that is the source of this pick. ⭐ **And read `features/555-le31-a-ledger-row-can-be-stamped-before-the-batch-…md`** — it is the reader whose rule this slice closes, **and it is the corpus's authority on why the denormalisation shortcut must be rejected.** ⭐ **And read `features/471-…` (the ledger's reason-sign rule) and `features/421-…` (the ledger's append-only-ness)** — this slice must not touch either. **And read `features/413-le31-database-triggers-…md` if the implementer chooses a trigger.**

## Files the slice touches

- **`backend/app/models.py`** — `class Batch` only: the `__table_args__` entry, **if the implementer chooses a `CHECK`**.
- **OR a new trigger module** — ⭐ **if the implementer chooses a trigger. Read feature 413 first for where the project puts its trigger DDL; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that a batch's preparation instant is fixed for the life of the batch.

**⚠️ Do NOT touch `class StockEntry`.** ⭐ **No column, no rule, no constraint.** Feature **555** owns `stock_entry.at`; **471** owns the reason-sign rule; **421** owns append-only-ness; **435** owns the bill's line membership. ⭐ **And do NOT copy `prepared_at` onto `stock_entry` — feature 555's body rejects exactly that.**

**⚠️ Do NOT touch `batch.expires_at`, `batch.qty_start` or `batch.qty_remaining`.** Features **543**, **404** and **374** own those.

**⚠️ Do NOT touch `class Visit` or `class Shift`.** ⭐ **Features 566 and 567, filed by the same pass, own `visit.opened_at` and `shift.opened_at`.** Two slices, two tables, two rules — **they must not be merged**, and neither depends on the other.

**⚠️ Do NOT change `backend/app/routers/*.py` or `backend/app/bot/cook_bot.py`.**

**NOT touched:** `index.html` (feature **08**'s scope), every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A batch's preparation instant is a fact about the kitchen's own production, not an instruction to the kitchen** — and the bot's write path is not implemented anyway (feature **468**).

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py` (the CANDIDATE C section). **Before the fix it prints `STEP 2 UPDATE batch SET prepared_at -> rowcount=1  ACCEPTED` and `STEP 3 READBACK -> the ledger row now reads as SOLD 2529 days ... AFTER the batch was prepared`.** After the fix, the same probe must show the rewrite **REFUSED** and the ledger row still reading as sold *after* its batch was prepared.

**The negative control is load-bearing.** A test that asserts *"a batch's preparation instant cannot be rewritten"* **must fail** when the rule is removed — remove the rule and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. `UPDATE batch SET prepared_at = <other instant> WHERE id = 1` → **REJECTED**.
2. ⭐ **A `Batch` INSERTED with a valid `prepared_at`** → **ACCEPTED**. ⭐ **Load-bearing: `prepared_at` is written by `default_factory=utcnow` at insert, and a rule that refuses the insert breaks every batch-creation path.**
3. ⭐ **A `StockEntry` INSERTED against that batch** → **ACCEPTED**, and it still reads as *sold after the batch was prepared* — ⭐ **this is the assertion that proves the ledger's meaning survived the fix.**
4. ⭐ **An `UPDATE` that changes `qty_remaining`** (feature **374**'s write) → **ACCEPTED**.
5. ⭐ **An `UPDATE` that sets `expires_at`** (feature **543**'s column) → **ACCEPTED**.
6. ⭐ **The neighbouring rules still hold:** a `Batch` with `expires_at` earlier than `prepared_at` is still **REJECTED** (543's rule), **and** a `StockEntry` whose `at` precedes the batch's `prepared_at` is still **REJECTED** (555's rule) — ⭐ **neither must be broken by this slice.**
7. ⭐ **A rewrite in the *forward* direction is also refused** — `UPDATE batch SET prepared_at = <later instant>` → **REJECTED**. ⭐ **The defect works both ways; a rule that only blocks backwards movement would not have fixed the executed proof.**
8. ⭐ **The rule read back** from the created database (a constraint in `__table_args__`, or a trigger in `sqlite_master`) → **present**.
9. **No file outside the scope list changed**: `git diff --stat` shows the mechanism file, the tests and `PROJECT_CHARTER.md` only. ⭐ **In particular, `class StockEntry` must be absent from the diff.**

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venv on this VPS. **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip. Do not report the Postgres behaviour as tested.** ⭐ **And the migration story must be recorded** — feature **446** recorded that `create_all()` cannot add a constraint to an existing table.

**⭐ THE MECHANISM IS DIALECT-SENSITIVE AND THE CONTRACT NAMES IT.** ⭐ **A plain SQL `CHECK` evaluates a row's own values and CANNOT compare against the row's previous value — so "unchanged since insert" is generally NOT expressible as a `CHECK`.** The implementer must read feature 413 (triggers) and features 404/446 (the `CHECK` family) and record the choice. ⭐ **If the implementer chooses a trigger, `RAISE(ABORT, ...)` is SQLite syntax and Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body — write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⭐ THE NULL-SEMANTICS TRAP.** The created schema renders `prepared_at DATETIME` (nullable) even though `default_factory=utcnow` always supplies a value. ⭐ **A rule that depends on the column being non-null is vacuously true for a null** (feature **91**'s shape). **The implementer must state whether the rule depends on `prepared_at` remaining non-null, and must not leave that unstated.**

## Rollback / feature-removal path

1. Remove the rule (the constraint or the trigger).
2. Remove the tests.
3. Remove the charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. ⭐ **The one caveat, and it is the sharpest of the three: because §3.3 forbids editing ledger rows, a `StockEntry` written against a batch whose `prepared_at` was moved is permanently misdated, and the rollback cannot repair it.** Dropping the rule re-opens the defect; it does not repair history.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **Feature 543 keeps working** — the batch's window rule (`expires_at` ≥ `prepared_at`) is unaffected.
- **Feature 555 keeps working** — the ledger row's instant rule is unaffected; it will again be defeatable by a rewrite of the batch's anchor.
- **Feature 471 keeps working** — the ledger's reason-sign rule is untouched.
- **Feature 421 keeps working** — the ledger remains append-only; the violation is unchanged.
- **Features 404 / 374 keep working** — the active-batch predicate and `qty_remaining` are untouched.
- **Feature 435 keeps working** — the bill's line membership is untouched.
- **Every other table is untouched.**

## Adjacent work (recorded, NOT picked)

- **`batch.expires_at`'s mutability** — ⭐ **NOT taken.** 543's `CHECK` governs the pair's ordering; this slice is scoped to the anchor. **Recorded in the contract's *Out of scope*.**
- **Copying `prepared_at` onto `stock_entry`** — ⭐ **REJECTED by the corpus** (feature 555's body) and **not taken.** The contract's *Out of scope* states why.
- **`batch.qty_start` / `qty_remaining`** — owned by **404**, **374**, **471**.
- **The ledger's *order* (id vs `at`) and the ledger's *instant bound*** — ⭐ **the 2026-12-03 picks; still unowned, and recorded here so the next pass does not re-probe them.**
- **`visit.opened_at`** — ⭐ **filed by this same pass as feature 566.** A different table.
- **`shift.opened_at`** — ⭐ **filed by this same pass as feature 567.** A different table.
- **A generic "immutable once written" mechanism across all tables** — ⭐ **deferred by recorded default** (contract *Open questions* 5).
