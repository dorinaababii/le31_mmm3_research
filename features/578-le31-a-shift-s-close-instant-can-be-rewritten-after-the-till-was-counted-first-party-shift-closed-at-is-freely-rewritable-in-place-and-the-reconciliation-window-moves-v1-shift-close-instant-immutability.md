# Feature 578 — A shift's close instant can be rewritten after the till was counted: `shift.closed_at` is freely rewritable in place, and the reconciliation window has no owner

> **Slug:** `le31-a-shift-s-close-instant-can-be-rewritten-after-the-till-was-counted`  ·  **HANDOFF:** `specs/le31-a-shift-s-close-instant-can-be-rewritten-after-the-till-was-counted-HANDOFF.md`
>
> **Pick A of Daily Research 2026-12-06 (the daily research cron's 7-day pass).** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-06 by the parent.**
>
> `backend/app/models.py`, `class Shift`, verbatim (lines 181–190):
>
> ```python
> class Shift(SQLModel, table=True):
>     """For end-of-shift cash reconciliation."""
>     __tablename__ = "shift"
>
>     id: int | None = Field(default=None, primary_key=True)
>     opened_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
>     closed_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
>     opening_float: Decimal = Field(max_digits=10, decimal_places=2)
>     counted_cash: Decimal | None = Field(default=None, max_digits=10, decimal_places=2)
>     variance: Decimal | None = Field(default=None, max_digits=10, decimal_places=2)
>     by_user_id: int = Field(foreign_key="app_user.id")
> ```
>
> **⭐ THE CORPUS RECORDED THIS EXACTLY, IN ITS OWN WORDS, SIX TIMES — AND PICKED IT ZERO TIMES.**
>
> - Feature **567**'s *Out of scope*, line 54, verbatim: *"**`shift.by_user_id` / `shift.opened_at` / `shift.closed_at` — rewritable, **0** corpus hits for the mutation. … The shift's own columns' mutability is a separate question, recorded here, not taken."*
> - Feature **567**'s *Adjacent work* table, line 249, verbatim: *"| `shift.closed_at`'s mutability | ⭐ **NOT TAKEN — see *Out of scope*.** The executed proof rewrites it to demonstrate the consequence; the rule this slice writes is about `opened_at`. **Recorded as an adjacent open question, not taken.** |"*
> - Feature **575**'s *Open questions* 3, line 217, verbatim: *"3. **Should `shift.closed_at`'s own mutability be taken here?** ⭐ **Recorded default: NO — it is not this slice.** Feature **567** and feature **574** both record it as not-taken, and this contract records it as not-taken too."*
> - Feature **575**'s *Adjacent work*, line 259, verbatim: *"- **`shift.closed_at`'s own mutability** — ⭐ **not taken by this slice** (see *Open questions* 3). ⭐ **The strongest remaining candidate for a future pass**, and it is on the same table."*
> - `specs/le31-a-shift-s-reconciler-can-be-rewritten-after-the-till-was-counted-HANDOFF.md`, line 153, verbatim: *"- **`shift.closed_at`'s own mutability** — ⭐ **not taken by this slice; the strongest remaining candidate for a future pass, on the same table.**"*
> - `specs/le31-a-shift-s-open-instant-can-be-rewritten-after-the-fact-HANDOFF.md`, line 137, verbatim: *"- **`shift.closed_at`'s mutability** — ⭐ **NOT taken.** The executed proof rewrites it to demonstrate the consequence; 544's `CHECK` governs the pair's ordering, and this slice is scoped to the anchor. **Recorded in the contract's *Out of scope* and *Open ques…"*
>
> ⭐ **THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY** on 2026-12-06 over the whole corpus (611 feature contracts + 562 HANDOFF specs = **1,173 files**): `shift.closed_at` appears in **95 files**, and **7** of those match the concept in a feature's **TITLE** or **GOAL** — but **every one of the seven is a different concept**: **426** (the close *lifecycle*), **428** (a `NULL closed_at` row dropped by `AVG`), **454** (the walk-out), **542** (the *visit* span), **544** (the *shift* span/ordering), **570** (`served_at` vs `visit.closed_at`), and **573** (the *visit's* close instant — a different table). ⭐ **None of them claims `shift.closed_at`'s mutability.** See *Evidence*.
>
> ⭐ **AND THIS IS THE LAST COLUMN OF THE SHIFT ROW WITH NO OWNER.** The corpus has filed the shift's accountability end by end:
>
> | shift column | owner |
> |---|---|
> | `shift.opened_at` | **567** — filed 2026-12-04 |
> | `shift.by_user_id` | **575** — filed 2026-12-05 |
> | `shift.opening_float` | **536** — the float's change event |
> | `shift.counted_cash` / `shift.variance` | **426** (the close route) / **391** (the derivation) / **544** (the span) |
> | **`shift.closed_at`** | ⭐ **NOBODY — recorded six times, picked zero times** |
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for demand (no code path writes a `Shift` row today — the defect is **latent, not corrupting**).

## Goal

Make the shift's **window** mean **one thing**: the period the till count actually covers, stated once and never rewritten afterwards.

Concretely, three outcomes:

1. **A shift's close instant cannot be re-pointed after the row exists.** The write that sets `closed_at` is the only one.
2. **The rule is written down**, in one place, so the next implementer does not have to infer it.
3. **A regression test** that fails on today's schema and passes on the fixed one — and that **does not break the close path**.

## Scope

**In scope (v1):**

- **An immutability rule on `shift.closed_at`** — a shift's close instant is fixed at the moment the shift row is written. ⭐ **The implementer picks the mechanism and records the choice in *Implementation steps*.**
- **An explicit statement of the rule** — *"the close instant of a shift does not change"* — recorded as a named rule, and noted in `PROJECT_CHARTER.md` §4.
- **A regression test** that asserts:
  - a shift's `closed_at` cannot be changed by an `UPDATE` that changes it;
  - an `UPDATE` that does **not** touch `closed_at` is **ACCEPTED** (⭐ this is the close path — see *Open questions* 2);
  - the write that creates the shift sets `closed_at` and is accepted.
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), or the implementer must record why it cannot.

## Out of scope

- **`shift.opened_at`'s mutability.** Feature **567** — filed 2026-12-04. **This slice does not touch `opened_at` and must not re-implement 567's rule.** Read 567 first: this contract's column sits on the same row.
- **`shift.by_user_id`'s mutability.** Feature **575** — filed 2026-12-05. ⭐ **The sibling slice on the same row; its *Adjacent work* named this column as the strongest remaining candidate. Read 575 first; do not merge with it.**
- **`shift.opening_float`'s mutability.** Feature **536** — filed, and it owns the float's own change-event table. **Not touched.**
- **`shift.counted_cash` and `shift.variance`.** Features **426** (the close endpoint), **391** (the derivation) and **544** (the span) own those. ⭐ **This slice touches no money column at all — its point is that the *period over which* the money was counted can move.**
- **The ordering rule (`closed_at ≥ opened_at`).** Feature **544** — filed. ⭐ **This slice does not re-implement 544's rule.** ⭐ **And the parent proved that 544's rule is a *contract* rule, not a database rule** — see *Description*. The two are complementary, not competing: 544 says *which orderings are legal*, this slice says *the close instant never moves*.
- **The `Shift`↔`Payment` money edge.** Feature **391** — filed. **Not touched.**
- **`visit.closed_at`.** Feature **573** — filed. ⭐ **A sibling concept on a different table. This is the *exact* proof that the gap is real: the visit's close instant has an owner and the shift's does not. Not merged.**
- **The role policy** — which roles may open or close a shift. Feature **403**'s subject. ⭐ **This slice does not become a role check.** It records a *value* that must not move; it does not decide who may write it.
- **Any new event table, and any general audit-log mechanism.** ⭐ **The recorded default is a narrow rule on one column** — the same decision feature **575** recorded for `shift.by_user_id`. See *Open questions* 4.
- **Any change to `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py` or `index.html`.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`; `backend/requirements.txt` already pins `alembic>=1.13` — **do not silently introduce it.**

## Description

### The defect, as observed on 2026-12-06

**Shape (a) — a usable default for a window endpoint that has no owner.** `closed_at` is nullable (correctly: an open shift has no close instant) and carries a foreign key to nothing — it is a bare timestamp. The defect is that **the timestamp that says *when the counting stopped* can be moved after the fact**, and nothing records the move.

- **⭐ THE MOVE CHANGES WHAT THE MONEY MEANS, WITHOUT CHANGING THE MONEY.** The parent's executed probe moved a shift's `closed_at` from `23:00` to `09:30` — the reconciliation window went from **14 hours to 30 minutes** — while `counted_cash` stayed `120` and `variance` stayed `20`. The two numbers are *still consistent with each other*; what changed is **the period they cover**.
- **⭐ AND THE CORPUS'S OWN ORDERING RULE DOES NOT STOP IT.** Feature **544** owns *"a shift can close before it opened"* — the rule `closed_at ≥ opened_at`. ⭐ **The parent executed that rule's absence directly:** `UPDATE shift SET closed_at = NULL` → **ACCEPTED**, and `UPDATE shift SET opened_at = '2030-01-01'` → **ACCEPTED**, producing a shift whose window is **inverted** (`opened_at` 12 years after `closed_at`). ⭐ **544's rule is a contract rule, not a database rule** — and even a perfectly enforced ordering rule would not stop a rewrite that keeps the order valid.
- **⭐ THE CONSEQUENCE IS THE ONE THE OWNER ACTUALLY ASKS ABOUT.** The owner's question is not *"how much cash was counted"* — it is *"how long was the till open, and when did the counting stop?"* A shift whose window can be re-expressed after the fact has no answer to that question that can be trusted.

### The executed proof

Parent-run on 2026-12-06 against throwaway SQLite databases built from LE31's **real** `backend/app/models.py` via `SQLModel.metadata.create_all` (re-runnable: `/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK A"):

```
BEFORE: (1, '2026-12-06 09:00:00.000000', '2026-12-06 23:00:00.000000', 120, 20)

=== A1: rewrite the close instant: 23:00 -> 09:30 (a 14-hour window becomes 30 minutes) ===
  UPDATE shift SET closed_at = '2026-12-06 09:30:00' WHERE id = 1
      -> ACCEPTED (rowcount=1)
    row now: (1, '2026-12-06 09:00:00.000000', '2026-12-06 09:30:00', 120, 20)
    => the MONEY is untouched (counted_cash 120, variance 20) and only the PERIOD moved.
    => a reader cannot tell: no event, no history, no trace.

=== A2: is feature 544's ordering rule ('closed_at >= opened_at') a DB constraint? ===
  SET shift.closed_at = NULL
      -> ACCEPTED (rowcount=1)
    row now: (1, '2026-12-06 09:00:00.000000', None)
  SET shift.opened_at = 2030-01-01 (far AFTER closed_at -> window INVERTED)
      -> ACCEPTED (rowcount=1)
    row now: (1, '2030-01-01 00:00:00', None)
    => NO: the ordering rule is a CONTRACT rule. The database accepts an inverted
       window, so the mutability above has nothing to fight.

=== A3: CONTROLS — the other shift columns, each owned elsewhere ===
  SET shift.by_user_id = 2 (Ana -> Bo)   [feature 575's column, NOT this slice]
      -> ACCEPTED (rowcount=1)
    row now: (1, 2, 120, 20)
  SET shift.opened_at = 18:00           [feature 567's column, NOT this slice]
      -> ACCEPTED (rowcount=1)
    row now: (1, '2026-12-06 18:00:00', None)
    => the shift row has NO guard on ANY of its columns. THIS slice is closed_at ONLY.
```

⭐ **THE CONTROL IS THE POINT, NOT AN AFTERTHOUGHT.** A3 shows the *same row* accepts a rewrite of `by_user_id` (feature **575**'s column) and of `opened_at` (feature **567**'s column). ⭐ **Those two columns have owners; this one does not.** The control's purpose is to prove that the shift row carries **no guard on any column**, so this slice's rule must be **narrow (`closed_at` only)** and must not grow into a generic "shift rows are immutable" rule — which would break the close path.

### Why this column and not another

The corpus has filed the same shape on the shift row's other columns, and this is the one it has **named six times and never taken**:

- **567** owns `shift.opened_at` — *the window's start*.
- **575** owns `shift.by_user_id` — *who reconciled it*.
- **536** owns `shift.opening_float` — *the float's history*.
- **544** owns the *ordering* of the pair — *which window is legal*.
- ⭐ **This slice owns `shift.closed_at`** — *the window's end*.

⭐ **THE BOUNDARY WITH 544 IS THE SHARPEST IN THIS SERIES, BECAUSE THE TWO ARE ABOUT THE SAME TWO COLUMNS.** 544 says *"`closed_at` must not be earlier than `opened_at`"*. This slice says *"`closed_at` does not move"*. ⭐ **They are compatible and both needed:** a shift closed before it opened is a different failure from a shift that was closed at 23:00 and now claims 09:30. ⭐ **544's rule, even fully enforced, does not stop this defect** — and the parent proved that 544's rule is not enforced at the database level at all.

⭐ **THE BOUNDARY WITH 573 IS THE PROOF THAT THE GAP IS REAL.** **573** filed `visit.closed_at`'s immutability on 2026-12-05 — *"A visit's close instant can be rewritten after the fact"*. ⭐ **The visit's close instant has an owner; the shift's close instant does not.** The two columns have the same name, the same nullable shape, the same meaning ("when this stopped"), and the same defect. ⭐ **One is owned, the other is not** — and the corpus itself noticed the asymmetry when it filed 573 and did not file this.

## Data model

**No column is added, renamed, retyped or removed.** The change is a *rule* about one existing column.

```python
# backend/app/models.py — class Shift — the ONLY line the implementer adds is the rule.
# The rule's mechanism is the implementer's choice; the choices are enumerated in
# *Implementation steps* and the choice must be recorded in the commit message.
#
# closed_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
#             ^^^^^^^^^^ unchanged. The column keeps its type, its nullability
#             (NULLABLE — an open shift has no close instant) and its index behaviour.
```

⭐ **THE MECHANISM IS NOT FREE, AND THE IMPLEMENTER MUST SAY SO.** A plain SQL `CHECK` evaluates a row's **own** values and **cannot compare against the row's previous value** — so *"unchanged since insert"* is generally **NOT** expressible as a `CHECK`. ⭐ **The implementer must therefore read feature **413** (the trigger vocabulary) and features **567**/**572**/**573**/**574**/**575** (the sibling slices, all of which face the same choice) and pick accordingly — and must **not** attempt a `CHECK` that cannot express the rule and then weaken it into something that does.** ⭐ **This is the single most important implementation note in this contract.**

**For the reference implementation (the one this contract recommends), the rule is a `BEFORE UPDATE` trigger that raises when the NEW `closed_at` differs from the OLD one.** Written in the portable subset, or in the trigger dialect already chosen by feature **413**.

⭐ **THE NULLABILITY IS THE CORPUS'S OWN RECORDED RULE AND MUST NOT BE CHANGED.** `closed_at` is nullable **by design** — an open shift has no close instant, and feature **428**'s predicate (*"a `NULL closed_at` row is dropped by `AVG`"*) depends on that nullability. ⭐ **A rule that required `closed_at` to be non-null would make every shift permanently open**, and a rule that depends on non-nullness is vacuously true for a null (feature **91**'s shape). ⭐ **The trigger must compare with null-safe semantics** (`IS NOT` rather than `<>`), so that `NULL → '2026-12-06 23:00'` is a legal transition (the close) and `'2026-12-06 23:00' → NULL` is refused (the un-close).

### The three states the rule must allow

| operation | verdict | why |
|---|---|---|
| `INSERT` a shift with `closed_at = NULL` (an open shift) | ⭐ **ACCEPTED** | a shift opens without a close instant |
| `UPDATE shift SET closed_at='2026-12-06 23:00' WHERE id=1` (NULL → a value) | ⭐ **ACCEPTED** | ⭐ **this is the close path** — feature **426**'s endpoint and feature **544**'s span depend on it |
| `UPDATE shift SET closed_at='2026-12-06 09:30' WHERE id=1` (value → a different value) | ⭐ **REFUSED** | the defect |

## Implementation steps

1. **Read first, in this order:** feature **413** (triggers), features **567**/**572**/**573**/**574**/**575** (the sibling immutability slices and the mechanism each chose), feature **544** (the span rule this slice must not re-implement), feature **426** (the close path this slice must not break), feature **391** (the money derivation), feature **573** (the *visit-side* sibling).
2. **Choose the mechanism and record it.** ⭐ The recommended mechanism is a **`BEFORE UPDATE` trigger** on `shift` that raises when `NEW.closed_at IS NOT OLD.closed_at`. ⭐ **The implementer must state the chosen mechanism in the commit message**, and must not attempt a `CHECK` (see *Data model*). ⭐ **The comparison must be null-safe** — see *Data model*.
3. **Write the rule into `PROJECT_CHARTER.md` §4** — one sentence: *"A shift's close instant is fixed when it is written; a shift records the window its till count covers, and that window does not move."* ⭐ **Append, do not rewrite** the charter.
4. **Add the trigger** to the schema-creation path. ⭐ Per charter §3.2, v1 uses `init_db()` — the trigger must be created on every fresh dev database. ⭐ **The trigger's creation must be idempotent** (`CREATE TRIGGER IF NOT EXISTS`), or `init_db()` will fail on the second run. ⭐ **Read feature **446** first** — it records that `create_all()` cannot add a constraint to an **existing** table, so the trigger must be created explicitly, not via `create_all()`. ⭐ **The implementer must record the dev-migration step** (drop and re-create the dev database; v1 data is not precious) — per §3.2, **no Alembic**.
5. **Write the regression test** (three cases, from the table in *Data model*). ⭐ **The second case — the `NULL → value` transition — is the one that matters**, because a trigger written as *"reject every UPDATE on shift"* would pass the corpus's older checks and still break the close path. ⭐ **The test must assert that case explicitly.**
6. **Verify against the real schema**, not a hand-written one: build a throwaway SQLite database from `backend/app/models.py` with `SQLModel.metadata.create_all`, apply the trigger, and re-run the parent's probes from `/opt/data/le31-verify-2026-12-06/proof_fixed.py` (section "PICK A"). ⭐ **The parent's A1 must now be REFUSED, and A2's inverted window must still be refused by 544's rule (which this slice does not implement) — the implementer must not confuse the two.**
7. ⭐ **Postgres was not exercised by the parent** — `psycopg` is not importable in the verification venv (`/opt/data/le31-verify-2026-11-11/.venv`). **Every Postgres claim in this contract is proved from the DDL rendering and the dialect's documented behaviour, not a live round trip.** ⭐ **The implementer must run the trigger against Postgres before shipping, and must say so in the PR description.**
8. ⭐ **Demand is unevidenced.** No shipped code writes a `Shift` row today: `backend/app/routers/` holds only `__init__.py` and `tables.py`, and neither constructs a `Shift`. ⭐ **The defect is LATENT, not corrupting.** ⭐ **The rule must land BEFORE the shift-close route (feature 426) is written** — otherwise the first live shift is written without a guard, and the guard is added after the fact to a table that already has rows.

## Telegram interaction

**None.** This slice adds no command, changes no command, and changes no FSM state. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched.** The shift close is an **HTTP** endpoint (feature **426**), and this slice adds no surface of any kind.

## Dependencies

- **Feature 413** — the trigger vocabulary this slice must reuse rather than reinvent.
- **Feature 427** — the SQLite `PRAGMA foreign_keys` switch. ⭐ **Not a blocker** — this rule is about a *value change*, not a value's existence, and `closed_at` carries no foreign key at all.
- **Feature 446** — the `create_all()`-cannot-alter-an-existing-table finding; governs step 4.
- **Feature 544** — the *ordering* rule on the same two columns. ⭐ **Read, do not re-implement.** ⭐ **This is the closest neighbour in the corpus and the boundary must be explicit.**
- **Feature 426** and **544** — the close path this slice must not break; **391** — the money derivation; **528** — the reason a non-zero variance must carry.
- **Feature 567** (same table, `opened_at`), **575** (same table, `by_user_id`), **536** (same table, `opening_float`) — ⭐ **read, do not re-implement.** ⭐ **575 named this column as the strongest remaining candidate; read it first.**
- **Feature 573** — the *visit-side* sibling, filed the previous day. ⭐ **Read it first; it is the precedent for the exact shape of this defect.**
- **Feature 536** — ⭐ **the float's change event is the precedent for *how* a change to a shift's accountability is recorded.** ⭐ **Read its decision on whether the change is an event row or a column, and follow it** — this slice's rule is *immutability*, not a change event, and must not grow a second event table on the same table.

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should a shift's close instant be immutable, or merely monotonic / "settable until close"?** ⭐ **Recorded default: immutable.** The reason is in *Description* — the column says *when the counting stopped*, and a stop time that can move is not a stop time. ⭐ **A "settable until close" rule would still permit the rewrite *after* the close, which is the executed defect.**
2. **Does the rule block the close path?** ⭐ **Recorded default: no — the rule must fire ONLY on an update that changes `closed_at` *from one non-null value to another*.** ⭐ **This is the second most likely way to implement this slice wrong:** a rule that rejects every `UPDATE shift` would break feature **426**'s close endpoint (which writes `closed_at`, `counted_cash` and `variance` in one statement) and feature **544**'s span rule. ⭐ **The `NULL → value` transition is the close and must be ACCEPTED.** ⭐ **The implementer must state this explicitly in the implementation notes, because "make the shift immutable" read carelessly would break the close path.**
3. **Should `closed_at`'s *nullability* be tightened?** ⭐ **Recorded default: NO — it stays nullable.** ⭐ **An open shift has no close instant, and feature **428**'s predicate depends on the nullability.** ⭐ **Do not change it.**
4. **Should a correction ever be legitimate?** ⭐ **Recorded default: no in-place correction of `closed_at`.** ⭐ **If the owner later decides a shift was closed at the wrong time, that is a *recorded amendment*, not an in-place update** — and it would need its own feature. ⭐ **The implementer must not build the amendment mechanism here, and must not leave a loophole.**
5. **What if the shift row is created *already closed*?** ⭐ **Recorded default: ACCEPTED.** The row states its window at creation; the rule forbids moving it afterwards, not closing it at insert.
6. **Should the rule be a trigger, an application-layer guard, or both?** ⭐ **Recorded default: the implementer's choice, recorded in the commit message** — but see *Data model*: a plain `CHECK` cannot express the rule, and a rule that cannot express it must not be shipped weakened.

## Why this matters

**Because "when did the till stop counting" is the other half of "how much was counted", and LE31 keeps the first half only in a column that can move.**

The failure mode is not a crash and it is not visible in the moment. It is visible **a week later, in a conversation**: the owner asks *"the till was open Tuesday from 9 to 11 — how did we come out €20 down?"* and the system answers with a window that was written on Thursday. **There is no error, no log line, and no way to tell the two apart** — the reconciliation's own numbers are perfectly consistent, and that is exactly what makes it dangerous: **the numbers vouch for the window.**

⭐ **Compare with the sibling defects the corpus has already filed.** A rewritten `visit.opened_at` makes a floor map read `free` while a guest is sitting there (542). A rewritten `batch.prepared_at` makes a ledger row claim a sale before the food existed (568). A rewritten `bill.closed_by` makes the bill's closer a different person (574). A rewritten `shift.by_user_id` makes the reconciliation name someone who did not count (575). ⭐ **A rewritten `shift.closed_at` is the same shape on the only table where the number that matters is MONEY and the period that matters is TIME — and it is the one the corpus recorded six times and never took.**

⭐ **And it is cheap now, for the same reason the sibling slices are cheap now.** Nothing writes a `Shift` row today. The rule is free to install now and expensive to retrofit: once real shifts exist, the question *"how long was the till open that night?"* becomes unanswerable, because the rows no longer record it.

## Evidence

**First-party, executed on 2026-12-06 by the parent** (`/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK A", re-runnable; the same file's "PICK B"/"PICK C" sections are the sibling proofs):

- The shipped file read at the exact line: `backend/app/models.py:181–190` (`class Shift`, including the `closed_at` declaration at line 187).
- The mutation executed against a throwaway SQLite database built from the **real** `backend/app/models.py` via `SQLModel.metadata.create_all`:
  - `UPDATE shift SET closed_at='2026-12-06 09:30:00'` → **ACCEPTED**, read back verbatim. ⭐ **The window went from 14 hours to 30 minutes while `counted_cash=120` and `variance=20` were unchanged.**
  - `UPDATE shift SET closed_at = NULL` → **ACCEPTED**; `UPDATE shift SET opened_at='2030-01-01'` → **ACCEPTED**, producing an **inverted** window. ⭐ **Feature 544's ordering rule is not a database constraint.**
- **The controls:** the same row accepts a rewrite of `by_user_id` (575's column) and of `opened_at` (567's column) — ⭐ **both ACCEPTED**. ⭐ **This proves the shift row has no guard on any column, which is why the rule must be narrow.**
- **The schema's own enforcement, for contrast:** a second bill for `visit_id=1` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`). ⭐ **The schema does bite on exactly one constraint, so the missing guards are genuine gaps and not an artefact of a mis-seeded database.**
- **The constraint census, read back from the created database:** **10 tables, 0 `CHECK`, 1 `UNIQUE` (`bill.visit_id`), 0 `TRIGGER`, 10 foreign keys all with `on_delete = NO ACTION`.**

**The corpus's own record, read (not paraphrased):**

- `features/575-…-shift-reconciler-immutability.md`, lines 217 and 259 — the *"not taken"* and *"the strongest remaining candidate for a future pass"* sentences, quoted verbatim above.
- `features/567-…-shift-open-instant-immutability.md`, lines 54 and 249 — *"*recorded here, not taken"* and *"NOT TAKEN — see Out of scope"*.
- `specs/le31-a-shift-s-reconciler-can-be-rewritten-after-the-till-was-counted-HANDOFF.md`, line 153 — *"the strongest remaining candidate for a future pass, on the same table."*
- `specs/le31-a-shift-s-open-instant-can-be-rewritten-after-the-fact-HANDOFF.md`, line 137 — *"NOT taken."*
- ⭐ **The parent re-derived the ownership distinction independently**, over the whole `features/` + `specs/` corpus (**1,173 files**, re-measured on 2026-12-06) with a Title/Goal-vs-mention distinction: `shift.closed_at` → **95 files mention it**; **7** match the concept in a Title or Goal — **426, 428, 454, 542, 544, 570, 573** — and **every one is a different concept**. ⭐ **Zero features claim `shift.closed_at`'s mutability.**
- ⭐ **The parent also ran an independent near-duplicate sweep** over synonyms — *closed on, close instant, end time, shift end, till close, close timestamp, shift duration, span, session end* — and found **no feature claiming the close instant of a shift**, in either `features/` or `specs/`. ⭐ **The one Owner-hit on "close instant" is feature 573, which is the *visit's* close instant, on a different table.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py:181–190` — the `Shift` class, verbatim, including its own docstring *"For end-of-shift cash reconciliation."*
- `backend/app/routers/` — the parent's grep returned exactly one file (`tables.py`), and it constructs no `Shift`. ⭐ **No shipped code writes a `Shift` row: the defect is latent, not corrupting.**
- ⭐ **The corpus's own boundary statements, quoted verbatim above:** 575's *Adjacent work* and *Open questions* 3; 567's *Out of scope* and *Adjacent work*; 544's span rule; 413's trigger vocabulary.

## Adjacent work (recorded, NOT picked)

- **`shift.opened_at`'s mutability** — feature **567**, filed 2026-12-04. **Owned; not re-picked.**
- **`shift.by_user_id`'s mutability** — feature **575**, filed 2026-12-05. **Owned; not re-picked.**
- **`shift.opening_float`'s mutability** — feature **536**, filed. **Owned; not re-picked.**
- **The shift span rule (`closed_at` vs `opened_at`)** — feature **544**, filed. ⭐ **A companion rule, not a competitor: this slice does not re-implement it.**
- **`visit.closed_at`'s mutability** — feature **573**, filed 2026-12-05. ⭐ **The sibling on the other table, and the proof that this gap is real.**
- **The `Shift`↔`Payment` money edge** — feature **391**, filed.
- **The `Shift` close route** — feature **426**, filed.
- **The cash-variance derivation** — feature **391**, filed.
- **The reason a non-zero variance must carry** — feature **528**, filed.
- **A blind cash-up (the count entered before the expected figure is revealed)** — feature **513**, filed.
- **A till cash position decomposed into denominations** — feature **504**, filed.
- **Any `Payment` table, any split tender, any cash-in/cash-out movement** — features **391**, **14**, **05**.
