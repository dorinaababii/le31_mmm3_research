# le31-an-order-line-s-kitchen-timestamps-can-be-rewritten-after-the-fact — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/572-le31-an-order-line-s-kitchen-timestamps-can-be-rewritten-after-the-fact-first-party-order-item-fired-at-ready-at-and-served-at-are-freely-rewritable-in-place-v1-order-line-kitchen-timestamp-immutability.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `572`
- Slug: `le31-an-order-line-s-kitchen-timestamps-can-be-rewritten-after-the-fact`
- Contract file: `features/572-le31-an-order-line-s-kitchen-timestamps-can-be-rewritten-after-the-fact-first-party-order-item-fired-at-ready-at-and-served-at-are-freely-rewritable-in-place-v1-order-line-kitchen-timestamp-immutability.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**An order line's kitchen timestamps can be rewritten after the fact — and three filed features read them.**

`order_item.fired_at`, `order_item.ready_at` and `order_item.served_at` are plain writable columns with no constraint, no trigger, and no immutability mechanism of any kind. **The schema has zero `CHECK` constraints across all ten tables, exactly one `UNIQUE`, and zero triggers.**

**Executed on 2026-12-05 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file):

```
STEP 1 create OrderItem(status=served, fired=19:00, ready=19:30, served=19:45) -> ACCEPTED id=1
STEP 1 READBACK fired_at=19:00:00 ready_at=19:30:00 served_at=19:45:00

STEP 2 REWRITE the whole ladder — put 'ready' BEFORE 'fired' (2 hours inverted)
STEP 2 RESULT  ACCEPTED — rowcount=1, the inverted ladder was persisted
STEP 2 READBACK fired_at=19:00:00 ready_at=17:00:00 served_at=16:30:00
STEP 2 READBACK the line now says it was SERVED at 16:30 and READY at 17:00 — 150 minutes BEFORE it was fired
STEP 2 READBACK status still says: served

STEP 3 REWRITE to the FUTURE — a dish 'ready' five days after service
STEP 3 RESULT  ACCEPTED — ready_at=2026-12-10 12:00:00 served_at=2026-12-10 12:30:00
STEP 3 READBACK a visit that opened 18:00:00 has a line served on 2026-12-10
```

**⭐ AND THE CONTROL PROVES THE GAP IS REAL** (with the complete `Bill` payload):

```
STEP 4 first Bill for visit_id=1 -> ACCEPTED
STEP 4 second Bill for the SAME visit_id -> REJECTED: IntegrityError: UNIQUE constraint failed: bill.visit_id
```

**So the schema DOES enforce constraints — exactly one — and the missing immutability guards are genuine gaps.**

⭐ **THE THREE FILED RULES THAT READ THESE COLUMNS — and each of them leaves the operands writable:**

| feature | the rule it implements | reads |
|---|---|---|
| **452** | `fired_at ≤ ready_at ≤ served_at` (the intra-line ladder) | all three |
| **556** | `order_item.fired_at` must not precede the visit's opening | `fired_at` |
| **570** | `order_item.served_at` must not precede the visit's close | `served_at` |

**⭐ AND THE CORPUS RECORDED THIS AND DELIBERATELY DECLINED IT — in five places.** Feature **537**'s HANDOFF, verbatim: *"**`order_item.fired_at` / `ready_at` / `served_at`** — likewise rewritable, **0** corpus hits, **not taken**."* Feature **542**'s HANDOFF: *"the timestamps' own ordering and mutability is a separate question … **Not taken**."* Feature **570**'s HANDOFF: *"**RECORDED, NOT PICKED — NO FEATURE OWNS IT.**"*

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-verify-2026-12-05/proof_picks.py` (the PICK A section).**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code writes `order_item` today** (there is no orders router), so the defect is **LATENT, not corrupting**. ⭐ **But the write paths are coming: 452, 556 and 570 all specify rules over these columns, and none of them will notice the operands are mutable — because that is a different question, and each one said so.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/452-le31-an-order-line-can-be-served-and-still-say-it-is-new-…md` BEFORE implementing** — it owns the intra-line ladder, its three `CHECK` constraints, and the *Adjacent evidence* entry that is the source of this pick. **And read `features/556-…md` and `features/570-…md`** — they are the two other readers of these columns, and 570's HANDOFF names this slice. ⭐ **And read `features/413-le31-database-triggers-…md` if the implementer chooses a trigger** — it is the corpus's mechanism authority. ⭐ **And read `features/566-…md`, `567-…md` and `568-…md`** — the same shape on three other tables, so this slice does not create a second convention.

## Files the slice touches

- **`backend/app/models.py`** — `class OrderItem` only: the `__table_args__` entry, **if the implementer chooses a `CHECK`**.
- **OR a new trigger module** — ⭐ **if the implementer chooses a trigger. Read feature 413 first for where the project puts its trigger DDL; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.** ⭐ **Features 556 and 570 have both already used a trigger on this exact table — read them.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that a kitchen milestone, once stamped, is a fact.

**⚠️ Do NOT touch `order_item.status`, `visit_id`, `menu_item_id`, `qty`, `unit_price`, `course` or `notes`.** Features **452**, **394**, **379**, **564**, **385**, **531**, **537**, **550**, **456** and **449** own those.

**⚠️ Do NOT touch `visit.opened_at` / `visit.closed_at`, `bill.paid_at` / `bill.closed_by`, `batch.prepared_at` or `shift.opened_at`.** Features **566**, **573**, **554**, **574**, **568** and **567** own those.

**⚠️ Do NOT change `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**

**NOT touched:** `index.html` (feature **08**'s scope), every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A kitchen milestone is a fact about the kitchen, not a kitchen instruction.**

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-verify-2026-12-05/proof_picks.py` (the PICK A section). **Before the fix it prints `STEP 2 RESULT  ACCEPTED` and `STEP 2 READBACK the line now says it was SERVED at 16:30 and READY at 17:00 — 150 minutes BEFORE it was fired`.** After the fix, the same probe must show the rewrite **REFUSED** and the line still holding its original instants.

**The negative control is load-bearing.** A test that asserts *"a kitchen milestone cannot be rewritten"* **must fail** when the rule is removed — remove the rule and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. `UPDATE order_item SET fired_at = <other instant> WHERE id = 1` → **REJECTED**.
2. ⭐ **An `OrderItem` INSERTED with a valid `fired_at`** → **ACCEPTED**. ⭐ **This assertion is load-bearing: the transitions stamp the timestamps, and a rule that refuses the insert breaks every write path.**
3. ⭐ **An `UPDATE` that does NOT change any of the three timestamps** — e.g. `UPDATE order_item SET notes = 'no onions' WHERE id = 1` → **ACCEPTED**. ⭐ **Essential: a rule that fires on every `UPDATE order_item` would break features 531, 537, 550, 456, 449, 564 and 385.**
4. ⭐ **An `UPDATE` that changes `order_item.qty`** (e.g. `2` → `4`) → **ACCEPTED** — feature **531**'s rewrite must keep working.
5. ⭐ **An `UPDATE` that changes `order_item.course`** → **ACCEPTED** — feature **550**'s rewrite must keep working.
6. ⭐ **An `UPDATE` that changes `order_item.status`** (e.g. `new` → `preparing`) → **ACCEPTED** — feature **452**'s status ladder must keep working.
7. ⭐ **The rule read back** from the created database (a constraint in `__table_args__`, or a trigger in `sqlite_master`) → **present**.
8. ⭐ **The neighbouring rules still hold:** a line with `ready_at` before `fired_at` is still **REJECTED** (feature 452's rule must not be broken by this slice), and a line fired before its visit opened is still **REJECTED** (feature 556), and a line served after its visit closed is still **REJECTED** (feature 570).
9. **No file outside the scope list changed**: `git diff --stat` shows the mechanism file, the tests and `PROJECT_CHARTER.md` only.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venv on this VPS. **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip. Do not report the Postgres behaviour as tested.** ⭐ **And the migration story must be recorded** — feature **446** recorded that `create_all()` cannot add a constraint to an existing table.

**⭐ THE MECHANISM IS DIALECT-SENSITIVE AND THE CONTRACT NAMES IT.** ⭐ **A plain SQL `CHECK` evaluates a row's own values and CANNOT compare against the row's previous value — so "unchanged since it was written" is generally NOT expressible as a `CHECK`.** The implementer must read feature 413 (triggers) and features 404/446 (the `CHECK` family) and record the choice. ⭐ **If the implementer chooses a trigger, `RAISE(ABORT, ...)` is SQLite syntax and Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body — write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⭐ THE NULL-SEMANTICS TRAP.** The created schema renders all three timestamps as nullable `DATETIME`. ⭐ **A rule that depends on a column being non-null would be vacuously true for a null** (feature **91**'s shape). **The implementer must state whether the rule depends on the columns remaining non-null, and must not leave that unstated.**

## Rollback / feature-removal path

1. Remove the rule (the constraint or the trigger).
2. Remove the tests.
3. Remove the charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. ⭐ **The one caveat: because §3.3 forbids editing ledger rows, an order line whose timestamps were rewritten while the rule was absent is permanently misdated — the rollback does not undo the rewrite.** Dropping the rule re-opens the defect; it does not repair history.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **Feature 452 keeps working** — the intra-line ladder (`fired_at ≤ ready_at ≤ served_at`) is unaffected.
- **Features 556 and 570 keep working** — they compare a firing instant and a serving instant against the visit's span; they will again be defeatable by a rewrite of those columns.
- **Features 531 / 537 / 550 / 456 / 449 / 564 / 385 keep working** — the line's quantity, dish, course, price, visit and batch references remain rewritable.
- **Features 379 and 394 keep working** — the transition actor and the guarded state transition are untouched.
- **Features 410 / 405 keep working** — the business-day helper is untouched; it will again read movable instants.

## Adjacent work (recorded, NOT picked)

- **`order_item.notes`' mutability** — ⭐ **NOT taken.** Feature 537's HANDOFF records it as rewritable with "0 corpus hits". **It is weaker than this pick: a note is a kitchen instruction, not a measured instant.**
- **`order_item`'s insertion time** — ⭐ **OWNED** — feature **430**.
- **`visit.closed_at`'s mutability** — ⭐ **FILED BY THIS SAME PASS as feature 573.** A different table.
- **`bill.closed_by`'s mutability** — ⭐ **FILED BY THIS SAME PASS as feature 574.** A different table.
- **A generic "immutable once written" mechanism across all tables** — ⭐ **deferred by recorded default** (contract *Open questions* 5).
