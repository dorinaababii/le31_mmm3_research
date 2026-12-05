# le31-a-visit-s-close-instant-can-be-rewritten-after-the-fact — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/573-le31-a-visit-s-close-instant-can-be-rewritten-after-the-fact-first-party-visit-closed-at-is-freely-rewritable-in-place-and-four-filed-rules-read-it-v1-visit-close-instant-immutability.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `573`
- Slug: `le31-a-visit-s-close-instant-can-be-rewritten-after-the-fact`
- Contract file: `features/573-le31-a-visit-s-close-instant-can-be-rewritten-after-the-fact-first-party-visit-closed-at-is-freely-rewritable-in-place-and-four-filed-rules-read-it-v1-visit-close-instant-immutability.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A visit's close instant can be rewritten after the fact — and four filed features read that column.**

`visit.closed_at` is a plain writable column with no constraint, no trigger, and no immutability mechanism of any kind. **The schema has zero `CHECK` constraints across all ten tables, exactly one `UNIQUE`, and zero triggers.**

**Executed on 2026-12-05 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file):

```
STEP 1 create Visit(opened_at=18:00, closed_at=22:00) -> ACCEPTED id=2
STEP 1 READBACK opened_at=18:00:00 closed_at=22:00:00

STEP 2 REWRITE closed_at to 12:00 — the visit now claims it closed SIX HOURS BEFORE it opened
STEP 2 RESULT  ACCEPTED — rowcount=1
STEP 2 READBACK opened_at=18:00:00 closed_at=12:00:00
STEP 2 READBACK the visit now claims a NEGATIVE duration of -360 minutes
STEP 2 READBACK feature 542's rule (closed_at >= opened_at) is now DEFEATED on this row
STEP 2 READBACK feature 570's rule (served_at <= closed_at) is now DEFEATED on this row

STEP 3 REWRITE closed_at backwards across the visit's whole service — the visit claims it closed before it opened
STEP 3 RESULT  ACCEPTED — closed_at=17:00:00 opened_at=18:00:00
STEP 3 READBACK the visit closed 60 minutes BEFORE it opened
```

**⭐ AND THE CONTROL PROVES THE GAP IS REAL** (with the complete `Bill` payload):

```
STEP 4 first Bill for visit_id=1 -> ACCEPTED
STEP 4 second Bill for the SAME visit_id -> REJECTED: IntegrityError: UNIQUE constraint failed: bill.visit_id
```

**So the schema DOES enforce constraints — exactly one — and the missing immutability guards are genuine gaps.**

⭐ **THE FOUR FILED RULES THAT READ THIS COLUMN — and each of them leaves the operand writable:**

| feature | the rule it implements | reads |
|---|---|---|
| **542** | `visit.closed_at` must not precede `visit.opened_at` | `visit.closed_at` |
| **428** | the open-visit population — a `closed_at IS NULL` row is dropped from the dwell average | `visit.closed_at` |
| **554** | the bill's payment instant must not precede the visit's close | `visit.closed_at` |
| **570** | `order_item.served_at` must not precede the visit's close | `visit.closed_at` |

**⭐ AND THE CORPUS RECORDED THIS AND DELIBERATELY DECLINED IT — in four places, and named this slice.** Feature **542**'s *Open questions* 5 records the sibling `opened_at` question and says *"**It is NOT taken by this slice.**"* Feature **566**'s *Adjacent work* records `visit.closed_at`'s mutability as *"recorded but **not taken here**."* ⭐ **And feature 570's HANDOFF, verbatim: *"**`visit.closed_at`'s own mutability** … ⭐ **RECORDED, NOT PICKED — NO FEATURE OWNS IT. Features 542, 554, 556 and 566 all touch a *different* column. **The strongest candidate for a future pass.**"* ⭐ **Feature 571's HANDOFF repeats it word for word.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-verify-2026-12-05/proof_picks.py` (the PICK B section).**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code closes a visit today** (there is no bills router), so the defect is **LATENT, not corrupting**. ⭐ **But the write paths are coming: 542, 428, 554 and 570 all specify rules over this column, and none of them will notice the operand is mutable — because that is a different question, and each one said so.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/542-le31-a-visit-can-close-before-it-opened-…md` BEFORE implementing** — it is the corpus's authority on the visit's span, on the `CHECK` mechanism, and on the *Open questions* 5 that is the source of this pick. **And read `features/566-…md`** — it is the sibling slice on the *same table*, filed one day earlier, and it owns `visit.opened_at`'s immutability. ⭐ **The two must be compatible.** **And read `features/428-…md`, `554-…md` and `570-…md`** — they are the three other readers of this column. ⭐ **And read `features/413-le31-database-triggers-…md` if the implementer chooses a trigger** — it is the corpus's mechanism authority.

## Files the slice touches

- **`backend/app/models.py`** — `class Visit` only: the `__table_args__` entry, **if the implementer chooses a `CHECK`**.
- **OR a new trigger module** — ⭐ **if the implementer chooses a trigger. Read feature 413 first for where the project puts its trigger DDL; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.** ⭐ **Features 556, 570 and the sibling 566 have all used triggers — read them.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that a visit's close instant is fixed for the life of the visit.

**⚠️ Do NOT touch `visit.opened_at`.** ⭐ **Feature 566, filed 2026-12-04, owns `visit.opened_at`'s immutability. Two columns of one table, two rules, two owners — they must not be merged, and neither may block the other's legitimate write.**

**⚠️ Do NOT touch `visit.table_id`, `visit.server_id`, `visit.party_size`, `visit.adults`, `visit.children`.** Features **538**, **539**, **533** and **563** own those.

**⚠️ Do NOT touch `bill.paid_at`, `bill.closed_by`, `bill.total_paid`, `bill.total_due`, `bill.subtotal_items`, `bill.subtotal_tax`.** Features **554**, **574**, **532** and **408** own those.

**⚠️ Do NOT change `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**

**NOT touched:** `index.html` (feature **08**'s scope), every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A visit's close instant is a fact about the floor, not a kitchen instruction.**

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-verify-2026-12-05/proof_picks.py` (the PICK B section). **Before the fix it prints `STEP 2 RESULT  ACCEPTED` and `STEP 2 READBACK the visit now claims a NEGATIVE duration of -360 minutes`.** After the fix, the same probe must show the rewrite **REFUSED** and the visit still holding its original close instant.

**The negative control is load-bearing.** A test that asserts *"a visit's close instant cannot be rewritten"* **must fail** when the rule is removed — remove the rule and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. `UPDATE visit SET closed_at = <other instant> WHERE id = 1` → **REJECTED**.
2. ⭐ **A `Visit` INSERTED with a valid `closed_at`** → **ACCEPTED**. ⭐ **This assertion is load-bearing: the close stamps the instant, and a rule that refuses the insert breaks every close path.**
3. ⭐ **A `Visit` INSERTED with `closed_at = NULL`** (an open visit) → **ACCEPTED**. ⭐ **Essential: `closed_at` is nullable by design — feature 428's open-visit predicate depends on it, and a rule that required it to be non-null would make every visit permanently open.**
4. ⭐ **An `UPDATE` that does NOT change `closed_at`** — e.g. `UPDATE visit SET party_size = 4 WHERE id = 1` → **ACCEPTED**. ⭐ **Essential: a rule that fires on every `UPDATE visit` would break features 538, 539 and 533.**
5. ⭐ **An `UPDATE` that changes `visit.party_size`** (e.g. `2` → `4`) → **ACCEPTED** — feature **533**'s rewrite must keep working.
6. ⭐ **An `UPDATE` that changes `visit.table_id`** → **ACCEPTED** — feature **538**'s rewrite must keep working.
7. An `UPDATE` that changes `visit.server_id` → **ACCEPTED** — feature **539**'s rewrite must keep working.
8. ⭐ **The rule read back** from the created database (a constraint in `__table_args__`, or a trigger in `sqlite_master`) → **present**.
9. ⭐ **The neighbouring rules still hold:** a `Visit` with `closed_at` earlier than `opened_at` is still **REJECTED** (feature 542's rule must not be broken by this slice), and a `Visit` with `opened_at` rewritten is still **REJECTED** (feature 566's rule, if it has landed).
10. **No file outside the scope list changed**: `git diff --stat` shows the mechanism file, the tests and `PROJECT_CHARTER.md` only.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venv on this VPS. **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip. Do not report the Postgres behaviour as tested.** ⭐ **And the migration story must be recorded** — feature **446** recorded that `create_all()` cannot add a constraint to an existing table.

**⭐ THE MECHANISM IS DIALECT-SENSITIVE AND THE CONTRACT NAMES IT.** ⭐ **A plain SQL `CHECK` evaluates a row's own values and CANNOT compare against the row's previous value — so "unchanged since it was closed" is generally NOT expressible as a `CHECK`.** The implementer must read feature 413 (triggers) and features 404/446 (the `CHECK` family) and record the choice. ⭐ **If the implementer chooses a trigger, `RAISE(ABORT, ...)` is SQLite syntax and Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body — write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⭐ THE NULL-SEMANTICS TRAP.** The created schema renders `closed_at DATETIME` (nullable) — **and that is correct**, because an open visit has no close instant. ⭐ **The rule must constrain a *change* from one non-null value to another, and must NOT require the column to be non-null** (feature **91**'s shape: a rule that depends on the column being non-null is vacuously true for a null — and here it would be *wrong* for a null). **The implementer must state this explicitly and must not leave it unstated.**

## Rollback / feature-removal path

1. Remove the rule (the constraint or the trigger).
2. Remove the tests.
3. Remove the charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. ⭐ **The one caveat: because §3.3 forbids editing ledger rows, a visit whose `closed_at` was rewritten while the rule was absent is permanently misdated — the rollback does not undo the rewrite.** Dropping the rule re-opens the defect; it does not repair history.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **Feature 542 keeps working** — the visit's span rule (`closed_at` ≥ `opened_at`) is unaffected.
- **Feature 566 keeps working** — `visit.opened_at` remains as rewritable (or as protected) exactly as 566 leaves it; **this slice never touched it.**
- **Feature 428 keeps working** — the open-visit population is untouched; it will again be movable in and out by a rewrite.
- **Features 554 and 570 keep working** — they compare a payment instant and a serving instant against the visit's span; they will again be defeatable by a rewrite of `closed_at`.
- **Features 538 / 539 / 533 keep working** — the visit's table, server and party size remain rewritable.
- **Feature 563 keeps working** — the party triple's `CHECK` is a different rule on the same table.
- **Features 410 / 405 keep working** — the business-day helper is untouched; it will again read a movable instant.

## Adjacent work (recorded, NOT picked)

- **`visit.opened_at`'s mutability** — ⭐ **OWNED** — feature **566**, filed 2026-12-04. **The sibling slice on the same table.**
- **`visit`'s delete guard** — ⭐ **no feature owns it.** Recorded in feature **564**'s *Open questions* 4 and **not taken** — this slice is about one column's mutability, not about deletion.
- **`visit.table_id` / `server_id` / `party_size`** — owned by **538**, **539**, **533**.
- **The party triple's `CHECK`** — feature **563**.
- **`bill.closed_by`'s mutability** — ⭐ **filed by this same pass as feature 574.** A different table.
- **`order_item`'s trio mutability** — ⭐ **filed by this same pass as feature 572.** A different table.
- **A generic "immutable once written" mechanism across all tables** — ⭐ **deferred by recorded default** (contract *Open questions* 5).
