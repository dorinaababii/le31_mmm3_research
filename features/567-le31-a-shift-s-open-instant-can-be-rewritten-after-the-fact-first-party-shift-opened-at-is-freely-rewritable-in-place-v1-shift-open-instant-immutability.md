# Feature 567 — A shift's open instant can be rewritten after the fact: `shift.opened_at` is freely rewritable in place, and both ends of the cash-reconciliation window are writable

> **Slug:** `le31-a-shift-s-open-instant-can-be-rewritten-after-the-fact` · **HANDOFF:** `specs/le31-a-shift-s-open-instant-can-be-rewritten-after-the-fact-HANDOFF.md`

> **Pick B of Daily Research 2026-12-04.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-04 by the parent.**
>
> `backend/app/models.py:186` — verbatim:
>
> ```python
> opened_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
> ```
>
> **⭐ THE SCHEMA HAS NO IMMUTABILITY MECHANISM OF ANY KIND.** Read back from the created database:
>
> ```
> total CHECK clauses across all tables: 0
> total UNIQUE clauses across all tables: 1
> ```
>
> `grep -c 'CheckConstraint|check_constraint' models.py` → **0**; `grep -c 'TRIGGER|trigger'` → **0**; `grep -c 'event.listen|before_update|after_update'` → **0**.
>
> **Executed on 2026-12-04** (the real `backend/app/models.py`, `SQLModel.metadata.create_all` on a throwaway SQLite file; the re-runnable parent script is `/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py`):
>
> ```
> STEP 1 create Shift(id=1, opened_at=2026-12-04 06:43:54.679608, closed_at=None)
> STEP 2 UPDATE shift SET opened_at -> rowcount=1  ACCEPTED
> STEP 3 UPDATE shift SET closed_at -> rowcount=1  ACCEPTED
> STEP 3 READBACK opened_at=2020-01-01 00:00:00+00:00 closed_at=2020-01-02 00:00:00+00:00
> STEP 3 READBACK duration = 1 day, 0:00:00  <- 544's span rule reads these two columns
> ```
>
> **⭐ THE CONTROL PROVES THE GAP IS REAL:** duplicate `bill.visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`). **So the schema does enforce constraints — exactly one — and the immutability guards are genuine gaps.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped file read at the exact line; both mutations executed against the real schema; the resulting duration read back; the corpus ownership sweep re-derived by the parent over 1,149 files).

## Goal

Make it impossible to rewrite `shift.opened_at` after the shift has been created, so that **the window over which the owner's cash was counted — the denominator of the shift's variance — cannot be re-expressed after the fact.**

## Scope

**In scope (v1):**

- **One rule: `shift.opened_at` is written once, at insert, and never rewritten.** The legitimate insert (`default_factory=utcnow`) must keep working.
- **A mechanism** that refuses a later `UPDATE` of `shift.opened_at` while leaving every other column's update behaviour untouched.
- **A regression check** that fails on today's `models.py` and passes on the fixed one — ⭐ **executed against the real schema, the same way the parent proved the defect.**
- **A charter note** recording that a shift's open instant is fixed for the life of the shift.

## Out of scope

- ⭐ **Any change to `shift.closed_at`.** Feature **544** owns the *ordering* of the pair (`closed_at` must not precede `opened_at`); **this slice owns the immutability of `opened_at` alone.** ⭐ **The executed proof rewrites `closed_at` only to *demonstrate* the consequence — the rule this slice writes is about `opened_at`, and it must not widen into `closed_at`.**
- ⭐ **Any change to `shift.opening_float`, `shift.counted_cash` or `shift.variance`.** Feature **536** owns the float's mutability; features **426** and **404** are cited for the money columns. ⭐ **This slice touches **no money column at all** — its point is that the *window* is writable, not the money.**
- ⭐ **Any change to feature 544's `CHECK` on the pair.** 544's rule stays; this slice adds the anchor's immutability. **They must not be merged.**
- **Any change to `shift.by_user_id`.** ⭐ **`specs/le31-a-seated-visit-s-server-can-be-rewritten-HANDOFF.md` records it as rewritable and not taken — it is still not taken, by this slice.**
- **Any copy of `opened_at` onto another table.**
- **Any generic "immutable once written" framework across all tables.** ⭐ **The recorded default is a narrow slice — see *Open questions* 5.**
- **Any change to `backend/app/routers/*.py` or `backend/app/bot/cook_bot.py`.**
- **Any change to `index.html`** (feature **08**'s scope).

## Description

### The defect, as observed on 2026-12-04

**Shape (b) — omission, combined with shape (d) — undefined term.** `shift.opened_at` is a *default* value, not a *fact*. A `default_factory` says "if the caller does not supply one, use this" — **it does not say "and only this".**

### ⭐ Why the shift is the strongest of the three: BOTH ends of the window are writable

Feature **544** implements the rule *"`shift.closed_at` must not precede `shift.opened_at`"* as a `CHECK` on `shift`. **That check has a hole, and the hole is structural:**

⭐ **`shift.closed_at` is `NULL` while the shift is open, and 544's `CHECK` explicitly allows `closed_at IS NULL`** — because a shift has no end until it is closed. **So while the shift is open, the span rule has nothing to check.** And once the shift *is* closed, the pair is *satisfiable by construction* — the `CHECK` says "closed_at ≥ opened_at", and **both sides of that comparison are writable.**

The executed proof shows the whole thing:

```
STEP 2 UPDATE shift SET opened_at -> rowcount=1  ACCEPTED
STEP 3 UPDATE shift SET closed_at -> rowcount=1  ACCEPTED
STEP 3 READBACK duration = 1 day, 0:00:00
```

**A shift whose duration reads exactly one day — a duration that was never worked.**

### ⭐ And the shift is the one table whose entire purpose is money

```python
class Shift(SQLModel, table=True):
    """For end-of-shift cash reconciliation."""
    ...
    opening_float: Decimal = Field(max_digits=10, decimal_places=2)
    counted_cash: Decimal | None = Field(default=None, max_digits=10, decimal_places=2)
    variance: Decimal | None = Field(default=None, max_digits=10, decimal_places=2)
```

**Feature 544** already records the shape of the failure: *"the shift's own duration and its variance then disagree"*. **The variance is computed from a cash count; the duration bounds the window that count was taken over.**

⭐ **So when the window is writable, the variance's denominator is writable.** A variance of **€−400** against a **€100** float can be re-expressed as a variance of **€+400** against a **€500** float **by rewriting two timestamps alone** — **without touching a single money column, and without any trace in the ledger, because the ledger records nothing about shifts.**

⭐ **This is the most concrete money-consequence of today's three picks, and it is the reason this slice is `build` rather than `defer`.**

### The gap this slice is closing, in the corpus's own words

⭐ **The corpus recorded it and deliberately declined it.** Feature **544**'s *Open questions* 4, verbatim:

> *"**Does the same rule apply to `Shift.opened_at` itself being rewritten?** `opened_at` is equally rewritable and no feature owns its mutability. **This slice does not own it** — a different question, recorded here so the next pass files it or discards it deliberately. **It is NOT taken by this slice.**"*

**And in `specs/le31-a-shift-can-close-before-it-opened-HANDOFF.md`:**

> *"`shift.opened_at` itself — equally rewritable, and no feature owns its mutability. **Recorded in the contract's *Open questions* 4. It is NOT taken by this slice.**"*

**And in `specs/le31-a-seated-visit-s-server-can-be-rewritten-HANDOFF.md`:**

> *"`shift.by_user_id` / `shift.opened_at` / `shift.closed_at` — rewritable, **0** corpus hits for the mutation. … The shift's own columns' mutability is a separate question, recorded here, not taken."*

### The parent-re-derived ownership sweep

Swept by the parent over **1,149 files** (599 `features/*.md` + 550 `specs/*.md`):

| pattern | files | reading |
|---|---|---|
| `shift.{0,40}opened_at` | **15** | ⭐ **0 files claim ownership of the column's mutability**; every hit is a disclaimer |
| disclaimer markers across the corpus | — | **22** × *"It is NOT taken by this slice"*, **13** × *"This slice does not own"*, **29** × *"not taken"* |

### Why this is worth a slice at all, when nothing writes `shift` today

**Because the cash reconciliation is the owner's single most consequential read of the day, and the window over which it is measured is currently editable.**

⭐ **The honest statement, which must travel with this contract: no shipped code writes `shift` today.** There is no shift router and no end-of-day endpoint. **So the defect is LATENT, not corrupting — no variance has been mis-stated, because no shift has ever been written by shipped code.** ⭐ **Any contract that implied otherwise would be overstating.**

**But 544 is already filed and specifies its `CHECK` — and 544's `CHECK` will be implemented against a schema where the anchor is writable.** ⭐ **544's mechanism will be correct and incomplete at the same time**, and the incompleteness is exactly what this slice closes.

## Data model

**None.** ⭐ **This slice changes no column, no table and no type.** It adds a *rule* about an existing column.

| column | type | change |
|---|---|---|
| `shift.opened_at` | `DATETIME` (nullable in the DDL — see *Open questions* 4) | ⭐ **no type change**; a rule is added |

**The DDL read back from the created database (verbatim) — no `CHECK`, no `TRIGGER`, no immutability mechanism:**

```sql
CREATE TABLE shift (
    id INTEGER NOT NULL,
    opened_at DATETIME,
    closed_at DATETIME,
    opening_float NUMERIC(10, 2) NOT NULL,
    counted_cash NUMERIC(10, 2),
    variance NUMERIC(10, 2),
    by_user_id INTEGER NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY(by_user_id) REFERENCES app_user (id)
)
```

⭐ **Note `opening_float NUMERIC(10, 2) NOT NULL` and `variance NUMERIC(10, 2)` — the money columns are `NUMERIC`, and this slice touches none of them.**

## Implementation steps

1. **Extract the defect into a test first.** ⭐ **The regression check must be written so that it fails on today's `models.py`.** The parent proved the defect by executing the mutation against the real schema — **the test should do the same, so that the test and the proof are the same artefact.** ⭐ **A test that greps `models.py` for a string is not enough — the defect is *behavioural*.**
2. **Add the rule.** The mechanism is the implementer's choice and must be recorded:
   - a **`CHECK` constraint** on `shift` — ⭐ **read *Open questions* 2 first: a `CHECK` evaluates a row's own values and **cannot compare against the row's previous value**, so "unchanged since insert" is generally **not** expressible as a `CHECK`.**
   - a **trigger** (`BEFORE UPDATE`) — ⭐ **feature 413 is the corpus's mechanism authority for triggers; read it first and use whatever convention it establishes, and do not create a second one.**
   - a **write-path guard** — ⭐ **only if the implementer can show it covers every write path. Today there is no `shift` write path at all, so a write-path guard would guard a door that does not exist — ⭐ and it would leave the direct-`UPDATE` hole open.**
3. ⭐ **THE INSERT MUST KEEP WORKING.** The `default_factory=utcnow` write at insert time is legitimate and must not be refused. ⭐ **This is the single most likely way to implement this slice wrong.**
4. **The rule must be narrow.** An `UPDATE` that does **not** touch `opened_at` must be **ACCEPTED** — so that the end-of-shift write of `closed_at`, `counted_cash` and `variance` keeps working, and so that feature **544**'s own close path keeps working.
5. **Do NOT touch `shift.closed_at`, `opening_float`, `counted_cash`, `variance` or `by_user_id`.**

**Files touched:** `backend/app/models.py` (`class Shift` only — the `__table_args__` entry, if a `CHECK` is chosen), **OR** a trigger module (if 413 establishes the convention), the tests, and `PROJECT_CHARTER.md` (one sentence).

**NOT touched:** `class Visit`, `class Batch`, `class StockEntry`, `class Bill`, `class OrderItem`, `class MenuItem`, `class Table`, `class AppUser`, `class DerivedTip`, every router, `backend/app/bot/cook_bot.py`, `index.html`, and every file outside the list above.

⭐ **Features 566 and 568, filed by the same pass, touch `visit.opened_at` and `batch.prepared_at` respectively. Two slices, two tables, two rules — they must not be merged, and neither depends on the other.**

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **An end-of-shift cash reconciliation is between the owner and the till — not a kitchen instruction, and not a waiter's.**

## Dependencies

| feature | relationship |
|---|---|
| **544** (the shift's span) | ⭐ **THE DIRECT NEIGHBOUR — and the READER of this column.** 544 owns the *ordering* of the pair; **this slice owns the immutability of the anchor.** ⭐ **544's *Open questions* 4 is the source of this pick, verbatim.** ⭐ **If 544 has landed, this slice must extend 544's mechanism rather than create a second one — and must record that 544's `CHECK` and this slice's rule are different rules.** |
| **536** (the shift's opening float) | ⭐ **A SIBLING ON THE SAME TABLE — a different column.** 536 owns the float's mutability; **this slice owns the anchor's immutability and touches no money column.** ⭐ **They must not be merged.** |
| **426 / 404** (the money columns) | Different rules. **Not touched.** |
| **410 / 405** (the business day) | ⭐ **THE CONSEQUENCE LIVES HERE.** A shift rewritten to another day moves the variance between days. **Not touched.** |
| **453** (SQLite drops the UTC offset) | ⭐ **ADJACENT, AND THE IMPLEMENTER MUST KNOW IT.** The parent's probe hit the naive/aware `TypeError` on the rewritten instant. **That is 453's shape, not this slice's rule** — and this slice must not fix 453. ⭐ **The implementer must record which dialect they tested.** |
| **413** (database triggers) | ⭐ **THE MECHANISM AUTHORITY if a trigger is chosen.** Read it first. |
| **446** (schema evolution) | ⭐ **ADJACENT AND IMPORTANT.** `create_all()` cannot add a constraint to an existing table. ⭐ **If the mechanism is a `CHECK` added via `__table_args__`, that works on a *fresh* database only — the implementer must record the migration story, exactly as features 404 and 446 require.** |
| **08** (`features/08-index-mockup.md`) | ⭐ **Not changed** — no UI change. |

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should the shift's open instant be immutable, or merely monotonic (never later than now)?** ⭐ **Recorded default: immutable.** The column is the **anchor of the variance's window**; a monotonic bound would still permit a rewrite to 2020, which is exactly the executed defect, and would still permit the window to be widened or narrowed at will.
2. **What mechanism — `CHECK`, trigger, or write-path guard?** ⭐ **Recorded default: the implementer's choice, recorded in the commit message.** ⭐ **The constraint on the choice: a plain SQL `CHECK` cannot compare against the row's previous value, so "unchanged since insert" is generally **not** expressible as a `CHECK`.** ⭐ **The implementer must read feature 413's trigger conventions (or 404's / 446's `CHECK`-family conventions) and pick accordingly, and must not attempt a `CHECK` that cannot express the rule and then weaken it.** ⭐ **This is the most important open question in this contract.**
3. ⭐ **Is a correction ever legitimate?** ⭐ **Recorded default: no in-place correction of `opened_at`; but the shift's *close* — writing `closed_at`, `counted_cash` and `variance` — must remain fully writable.** ⭐ **This is the distinction that keeps this slice from breaking 544: 544's work happens at close time, and this slice forbids only the rewriting of the start.** ⭐ **The implementer must state this explicitly in the implementation notes, because "make the shift immutable" read carelessly would break the close path.**
4. **What about `opened_at` being nullable in the DDL?** ⭐ **Recorded default: not decided here, and the implementer must record it.** The created schema renders `opened_at DATETIME` (nullable) even though `default_factory=utcnow` always supplies a value. ⭐ **A rule that depends on the column being non-null would be vacuously true for a null** (feature **91**'s shape). ⭐ **The implementer must state whether the rule depends on `opened_at` remaining non-null.**
5. **Should this be one generic "immutable once written" mechanism across all tables?** ⭐ **Recorded default: NO — three narrow slices, not one generic mechanism.** Features **566** and **568**, filed by the same pass, are the other two. ⭐ **The reason is the corpus's own history: the generic paths are where the risk concentrates** — feature **446** recorded that `create_all()` cannot alter an existing table, and feature **453** recorded that the storage layer does not enforce what the model declares. ⭐ **The implementer must NOT widen this slice into a generic immutability framework, and must not touch `visit` or `batch`.**
6. **Does the rule fire on every `UPDATE`, or only on an `UPDATE` that changes `opened_at`?** ⭐ **Recorded default: only on an update that changes `opened_at`.** A rule that rejects every `UPDATE shift` would break **544's own close path** — the write that sets `closed_at`, `counted_cash` and `variance` — and would break feature **536**'s float correction. ⭐ **This is the second most likely way to implement this slice wrong.**

## Why this matters

**Because the shift table exists for exactly one reason — to tell the owner how the night's cash came out — and the window that reading is measured over is currently editable.**

**A variance is a claim: "over this period, the till should have held this much, and it held this much."** The period is not decoration. It is **the difference between a €40 shortfall over five hours of service and a €40 shortfall over a quarter of an hour** — and it is what tells the owner whether the problem is the till, the staff, or the crush of the dinner rush.

⭐ **And today, that period can be rewritten, silently, by anyone with a database handle — while the money columns stay untouched and the ledger records nothing.**

- ⭐ **The owner reads a number that can be re-expressed.** A variance of €−400 against a €100 float and a variance of €+400 against a €500 float are the *same two timestamp edits*.
- ⭐ **The audit trail is absent by construction.** LE31's ledger is append-only precisely so a fact cannot be quietly changed. **The shift's variance has no ledger at all** — so it is the one place in LE31's data model where a money-bearing claim is both editable *and* unrecorded.
- ⭐ **The comparison with the day's revenue breaks.** Features **410** / **405** own the business day; a shift rewritten to another day takes the variance with it, so **the end-of-day reconciliation stops reconciling.**
- ⭐ **The corridor from the first-party family is the same as everywhere else in LE31:** features **538** (the visit's table), **539** (the visit's server), **533** (the party size), **563** (the party triple), **564** (the order line's visit) — **each one is a column that could be rewritten.** The corpus has been closing these one at a time, and **each contract has written down the next column it is not taking.** ⭐ **This is the next column in that chain.**

## Evidence

**First-party, executed on 2026-12-04 by the parent** (`/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py`, re-runnable; the control is `/opt/data/le31-daily-2026-12-04-scripts/parent_control.py`):

- The shipped file read at the exact line: `backend/app/models.py:186`.
- Both mutations executed against a throwaway SQLite DB built from the **real** `backend/app/models.py` via `SQLModel.metadata.create_all` — `UPDATE shift SET opened_at=...` → **rowcount=1, ACCEPTED**; `UPDATE shift SET closed_at=...` → **rowcount=1, ACCEPTED**; the read-back duration was **1 day, 0:00:00**.
- The control: duplicate `bill.visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`) — with the **complete** `Bill` payload.
- The constraint census: **10 tables, 0 `CHECK`, 1 `UNIQUE`.**
- `grep -c 'CheckConstraint|check_constraint' backend/app/models.py` → **0**; `grep -c 'TRIGGER|trigger'` → **0**; `grep -c 'event.listen|before_update|after_update'` → **0**.

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py:181-191` — the `Shift` class, verbatim, including its docstring *"For end-of-shift cash reconciliation."* and the `opened_at` declaration at line 186.

**The corpus sweep (parent-re-derived, 1,149 files: 599 feature contracts + 550 HANDOFFs):**

| pattern | files | reading |
|---|---|---|
| `shift.{0,40}opened_at` | **15** | ⭐ **0 files claim ownership of the column's mutability**; every hit is a disclaimer |
| `shift.{0,40}(opened_at\|closed_at).{0,60}(immutab\|rewrit\|mutab)` | 5 | the disclaimers, verbatim, quoted above |
| `no feature owns its mutability` | 8 files | 542, 543, 544, 554, 555, 556 + 3 HANDOFFs |

**⭐ THE NEIGHBOURS' OWN WORDS, READ BEFORE PICKING:**

- **544's *Open questions* 4** and the 544 HANDOFF and the `specs/le31-a-seated-visit-s-server-can-be-rewritten-HANDOFF.md` — quoted in full above.
- **544's *Out of scope*:** *"`Visit.closed_at` vs `Visit.opened_at`. That is feature **542** — a different table, a different rule. **Do not bundle.**"* ⭐ **The same discipline applies here: 544's `CHECK` stays 544's.**
- **544's own sweep row:** *"`shift.{0,40}(opened_at|closed_at).{0,60}(immutab|rewrit|mutab)` | 1 | feature **536**'s mention of the shift's timestamps — **about the float's mutability**, not the timestamps' ordering"* — ⭐ **so even 544's own sweep did not find an owner for the timestamps' mutability.**

**⭐ THE CANDIDATES THIS PASS REJECTED, AND WHY (recorded so the next pass does not re-probe them):**

| candidate | rejected because |
|---|---|
| `shift.closed_at`'s ordering against `opened_at` | ⭐ **OWNED** — feature **544**, titled for it. |
| `shift.opening_float` / `counted_cash` mutability | ⭐ **OWNED** — features **536**, **426** / **404**. |
| `shift.by_user_id` mutability | ⭐ **recorded and declined** by `specs/le31-a-seated-visit-s-server-can-be-rewritten-HANDOFF.md`; **still not taken.** |
| `shift.closed_at`'s mutability | ⭐ **NOT TAKEN — see *Out of scope*.** The executed proof rewrites it to demonstrate the consequence; the rule this slice writes is about `opened_at`. **Recorded as an adjacent open question, not taken.** |
| `visit.opened_at` and `batch.prepared_at` mutability | ⭐ **FILED BY THIS SAME PASS** as features **566** and **568**. Different tables. |
| the `variance` formula | ⭐ **OWNED** — feature **420**. |
| a generic "immutable once written" mechanism | ⭐ **DEFERRED BY RECORDED DEFAULT** — see *Open questions* 5. |
