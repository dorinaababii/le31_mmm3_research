# le31-a-shift-s-open-instant-can-be-rewritten-after-the-fact — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/567-le31-a-shift-s-open-instant-can-be-rewritten-after-the-fact-first-party-shift-opened-at-is-freely-rewritable-in-place-v1-shift-open-instant-immutability.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `567`
- Slug: `le31-a-shift-s-open-instant-can-be-rewritten-after-the-fact`
- Contract file: `features/567-le31-a-shift-s-open-instant-can-be-rewritten-after-the-fact-first-party-shift-opened-at-is-freely-rewritable-in-place-v1-shift-open-instant-immutability.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A shift's open instant can be rewritten after the fact — and so can its close. The window over which the owner's cash was counted is editable.**

`shift.opened_at` is a plain writable column with no constraint, no trigger, and no immutability mechanism of any kind. **The schema has zero `CHECK` constraints across all ten tables and exactly one `UNIQUE`.**

**Executed on 2026-12-04 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file):

```
STEP 1 create Shift(id=1, opened_at=2026-12-04 06:43:54.679608, closed_at=None)
STEP 2 UPDATE shift SET opened_at -> rowcount=1  ACCEPTED
STEP 3 UPDATE shift SET closed_at -> rowcount=1  ACCEPTED
STEP 3 READBACK opened_at=2020-01-01 00:00:00+00:00 closed_at=2020-01-02 00:00:00+00:00
STEP 3 READBACK duration = 1 day, 0:00:00  <- 544's span rule reads these two columns
```

⭐ **A shift whose duration reads exactly one day — a duration that was never worked.**

**⭐ AND THIS IS THE ONE TABLE WHOSE WHOLE PURPOSE IS MONEY.** Its docstring says *"For end-of-shift cash reconciliation."* Its columns are `opening_float`, `counted_cash`, `variance`. **The variance is computed from a cash count; the duration bounds the window that count was taken over.** ⭐ **So when the window is writable, the variance's denominator is writable** — a variance of €−400 against a €100 float can be re-expressed as €+400 against a €500 float **by rewriting two timestamps alone**, with no ledger entry and no money column touched.

**⭐ AND THE CONTROL PROVES THE GAP IS REAL** (with the complete `Bill` payload — two earlier attempts were rejected for the *wrong* reason, `NOT NULL` on `total_paid` then `closed_by`):

```
STEP 1 first Bill for visit_id=1 -> ACCEPTED
STEP 2 second Bill for the SAME visit_id -> REJECTED: IntegrityError: UNIQUE constraint failed: bill.visit_id
```

⭐ **THE CORPUS RECORDED THIS AND DELIBERATELY DECLINED IT.** Feature 544's *Open questions* 4, verbatim: *"**Does the same rule apply to `Shift.opened_at` itself being rewritten?** `opened_at` is equally rewritable and no feature owns its mutability. **This slice does not own it** … **It is NOT taken by this slice.**"* — **the same disclaimer in the 544 HANDOFF and in `specs/le31-a-seated-visit-s-server-can-be-rewritten-HANDOFF.md`.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py` (the CANDIDATE B section). The control is `/opt/data/le31-daily-2026-12-04-scripts/parent_control.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no code writes `shift` today** (there is no shift router and no end-of-day endpoint), so the defect is **LATENT, not corrupting**. ⭐ **But feature 544 is already filed and specifies its `CHECK` against a schema where the anchor is writable — so 544's mechanism will be correct and incomplete at the same time, and this slice closes that incompleteness.**

⭐ **AND THIS IS THE HIGHEST-VALUE OF TODAY'S THREE ON MONEY** — the variance is the product of this table, and protecting its denominator is the whole point.

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/544-le31-a-shift-can-close-before-it-opened-…md` BEFORE implementing** — it is the corpus's authority on the shift's span, on the `CHECK` mechanism, on the `closed_at IS NULL` case that makes the span rule vacuous while the shift is open, and on the *Open questions* 4 that is the source of this pick. ⭐ **And read `features/536-le31-…` (the shift's opening float)** — it is the sibling on the same table and owns a different column. **And read `features/413-le31-database-triggers-…md` if the implementer chooses a trigger.**

## Files the slice touches

- **`backend/app/models.py`** — `class Shift` only: the `__table_args__` entry, **if the implementer chooses a `CHECK`**.
- **OR a new trigger module** — ⭐ **if the implementer chooses a trigger. Read feature 413 first for where the project puts its trigger DDL; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that a shift's open instant is fixed for the life of the shift.

**⚠️ Do NOT touch `shift.closed_at`, `shift.opening_float`, `shift.counted_cash`, `shift.variance` or `shift.by_user_id`.** Features **544** and **536** own those. ⭐ **The executed proof rewrites `closed_at` only to *demonstrate* the consequence — the rule this slice writes is about `opened_at`, and it must not widen.**

**⚠️ Do NOT touch `class Visit` or `class Batch`.** ⭐ **Features 566 and 568, filed by the same pass, own `visit.opened_at` and `batch.prepared_at`.** Two slices, two tables, two rules — **they must not be merged**, and neither depends on the other.

**⚠️ Do NOT change `backend/app/routers/*.py` or `backend/app/bot/cook_bot.py`.**

**NOT touched:** `index.html` (feature **08**'s scope), every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **An end-of-shift cash reconciliation is between the owner and the till — not a kitchen instruction, and not a waiter's.**

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py` (the CANDIDATE B section). **Before the fix it prints `STEP 2 UPDATE shift SET opened_at -> rowcount=1  ACCEPTED` and `STEP 3 READBACK duration = 1 day, 0:00:00`.** After the fix, the same probe must show the rewrite of `opened_at` **REFUSED** and the shift still holding its original instant.

**The negative control is load-bearing.** A test that asserts *"a shift's open instant cannot be rewritten"* **must fail** when the rule is removed — remove the rule and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. `UPDATE shift SET opened_at = <other instant> WHERE id = 1` → **REJECTED**.
2. ⭐ **A `Shift` INSERTED with a valid `opened_at`** → **ACCEPTED**. ⭐ **Load-bearing: `opened_at` is written by `default_factory=utcnow` at insert, and a rule that refuses the insert breaks every shift-creation path.**
3. ⭐ **The end-of-shift write** — `UPDATE shift SET closed_at = <instant>, counted_cash = <amount>, variance = <amount> WHERE id = 1` → **ACCEPTED**. ⭐ **This is the assertion that separates this slice from a broken one: 544's close path writes `closed_at`, `counted_cash` and `variance` in one statement, and a rule that rejects it would break the feature this slice depends on.**
4. ⭐ **An `UPDATE` that changes `opening_float`** (feature **536**'s column) → **ACCEPTED**.
5. ⭐ **The neighbouring rule still holds:** a `Shift` with `closed_at` earlier than `opened_at` is still **REJECTED** (feature 544's rule must not be broken by this slice).
6. ⭐ **A shift whose `closed_at` is `NULL`** (open shift) → still **ACCEPTED** — ⭐ **544's `CHECK` explicitly allows `closed_at IS NULL`, and this slice must not change that.**
7. ⭐ **The rule read back** from the created database (a constraint in `__table_args__`, or a trigger in `sqlite_master`) → **present**.
8. **No file outside the scope list changed**: `git diff --stat` shows the mechanism file, the tests and `PROJECT_CHARTER.md` only.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venv on this VPS. **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip. Do not report the Postgres behaviour as tested.** ⭐ **And the migration story must be recorded** — feature **446** recorded that `create_all()` cannot add a constraint to an existing table.

**⭐ THE MECHANISM IS DIALECT-SENSITIVE AND THE CONTRACT NAMES IT.** ⭐ **A plain SQL `CHECK` evaluates a row's own values and CANNOT compare against the row's previous value — so "unchanged since insert" is generally NOT expressible as a `CHECK`.** The implementer must read feature 413 (triggers) and features 404/446 (the `CHECK` family) and record the choice. ⭐ **If the implementer chooses a trigger, `RAISE(ABORT, ...)` is SQLite syntax and Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body — write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⭐ THE NULL-SEMANTICS TRAP.** The created schema renders `opened_at DATETIME` (nullable) even though `default_factory=utcnow` always supplies a value. ⭐ **A rule that depends on the column being non-null is vacuously true for a null** (feature **91**'s shape). **The implementer must state whether the rule depends on `opened_at` remaining non-null, and must not leave that unstated.**

## Rollback / feature-removal path

1. Remove the rule (the constraint or the trigger).
2. Remove the tests.
3. Remove the charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. ⭐ **The one caveat: a shift whose `opened_at` was rewritten while the rule was absent carries a mis-stated window, and — unlike the ledger — a shift has no append-only record of its own, so the wrong window cannot be reconstructed after the fact.** Dropping the rule re-opens the defect; it does not repair history.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **Feature 544 keeps working** — the shift's span rule (`closed_at` ≥ `opened_at`) is unaffected, and its close path still writes `closed_at`, `counted_cash` and `variance`.
- **Feature 536 keeps working** — the opening float remains correctable.
- **Features 426 / 404 keep working** — the money columns are untouched.
- **Features 410 / 405 keep working** — the business-day helper is untouched; it will again read a movable anchor.
- **Every other table is untouched.**

## Adjacent work (recorded, NOT picked)

- **`shift.closed_at`'s mutability** — ⭐ **NOT taken.** The executed proof rewrites it to demonstrate the consequence; 544's `CHECK` governs the pair's ordering, and this slice is scoped to the anchor. **Recorded in the contract's *Out of scope* and *Open questions* 3's neighbourhood.**
- **`shift.by_user_id`'s mutability** — ⭐ **recorded and declined** by `specs/le31-a-seated-visit-s-server-can-be-rewritten-HANDOFF.md`; **still not taken.**
- **`shift.opening_float` / `counted_cash`** — owned by **536**, **426** / **404**.
- **The `variance` formula** — owned by **420**.
- **`visit.opened_at`** — ⭐ **filed by this same pass as feature 566.** A different table.
- **`batch.prepared_at`** — ⭐ **filed by this same pass as feature 568.** A different table.
- **A generic "immutable once written" mechanism across all tables** — ⭐ **deferred by recorded default** (contract *Open questions* 5).
