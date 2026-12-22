# Feature 613 — A shift can be deleted, and the cash reconciliation goes with it: the `shift` row's own delete is guarded by nothing

> **Slug:** `le31-a-shift-can-be-deleted-and-the-cash-reconciliation-goes-with-it`  ·  **HANDOFF:** `specs/le31-a-shift-can-be-deleted-and-the-cash-reconciliation-goes-with-it-HANDOFF.md`
>
> **Pick B of Daily Brainstorm 2026-12-22.** **FIRST-PARTY — the defect is in LE31's own schema, and it is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-22 by the parent.**

`backend/app/models.py`, `class Shift`, verbatim (lines 182–192):

```python
class Shift(SQLModel, table=True):
    """For end-of-shift cash reconciliation."""

    id: int | None = Field(default=None, primary_key=True)
    opened_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
    closed_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
    opening_float: Decimal = Field(max_digits=10, decimal_places=2)
    counted_cash: Decimal | None = Field(default=None, max_digits=10, decimal_places=2)
    variance: Decimal | None = Field(default=None, max_digits=10, decimal_places=2)
    by_user_id: int = Field(foreign_key="app_user.id")
```

⭐ **THE MODEL'S OWN DOCSTRING PROMISES THE ROW IS THE RECONCILIATION.** *"For end-of-shift cash reconciliation."* ⭐ **And `opening_float`, `counted_cash` and `variance` are the three numbers that reconciliation consists of.** ⭐ **The corpus already knows the third number is a *verdict* — feature **609** (*"The shift's verdict can be rewritten…"*) owns `shift.variance`'s mutability — and feature **536** owns `opening_float`, feature **597** owns `counted_cash`.**

⭐ **THE GAP IS THE ROW ITSELF: all six columns are owned for their MUTABILITY, and none of them owns the row's own DELETION.**

## Goal

Make the **`shift` row's own deletion** mean one thing: **a shift that carries a cash reconciliation may not be deleted** — because deleting it destroys the record of what the till held, what was counted and what the difference was, and no record of that survives anywhere.

Concretely, four outcomes:

1. **A `shift` row that has been closed (`closed_at` is set) may not be deleted.** The delete is **refused**, not cascaded and not ignored.
2. **A `shift` row that is still open (`closed_at` is NULL) may be deleted** — an abandoned shift is not money history, and a rule that refuses *every* shift delete would make a mis-started shift permanently stuck.
3. **The refusal names the shift and the numbers it protects** — the shift id, the `opening_float`, the `counted_cash` and the `variance`.
4. **The rule is written down**, in one place, so the next implementer does not have to infer it.

⭐ **WHY THE CLOSED/OPEN DISTINCTION IS THE RIGHT CUT, AND IT IS NOT A NEW IDEA:** ⭐ **it is feature 579's recorded default for the `visit`, quoted by feature 586** — *"a visit that has carried anything is never deleted; a visit that has carried nothing may be"* — ⭐ **and it is feature 586's own recorded default for the bill** (*"a bill with no tip may be deleted"*). ⭐ **All three are the SAME rule at three tables, and the corpus has never said so.**

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, P1 row 52 — the shift close):

> | **P1** | … shift close … | … |

⭐ **The charter's acceptance for the shift close is that the shift is closed and its numbers are recorded.** ⭐ **Deleting the row afterwards does not make the numbers wrong — it makes them **absent**, which is a different and worse failure.**

## Scope

**In scope (v1):**

- **A rule that the `shift` row's own deletion is guarded**, mirroring the shape of the sibling guards the corpus already owns:
  - a `shift` whose `closed_at` is **set** → the delete is **REFUSED**;
  - a `shift` whose `closed_at` is **NULL** → the delete is **ACCEPTED**;
  - the refusal **names the shift and its three money numbers**, ⭐ **exactly as 586's Open question 4 requires of its own refusal.**
- **A regression test** that fails on today's schema and passes on the fixed one, and that asserts **both** directions:
  - deleting a **closed** shift is **refused**;
  - deleting an **open** shift is **accepted**.
  ⭐ **The second assertion is load-bearing**, ⭐ **for 586's recorded reason**: a rule that refuses *every* delete makes a wrongly-created row permanently stuck.
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), **or the implementer must record why it cannot**.

## Out of scope

- ⭐ **The `shift` table's six COLUMNS and their mutability.** Features **567** (`opened_at`), **578** (`closed_at`), **536** (`opening_float`), **597** (`counted_cash`), **575** (`by_user_id`) and **609** (`variance`) own them — ⭐ **609's own Adjacent work lists exactly these five as *"All owned; recorded here so a later pass does not re-derive them."*** ⭐ **This slice does not re-open any of them.**
- ⭐ **The `shift` table's own span rule** (`closed_at` before `opened_at`) — feature **544** owns it. Not re-picked.
- ⭐ **The money relation `variance = counted_cash − opening_float`.** ⭐ **That is a first-party defect recorded on 2026-12-20 and it is NOT a feature contract yet** — ⭐ **the 2026-12-20 pass filed it as a `defer` in the research report only.** ⭐ **This slice does NOT adopt it, and it must not: the three columns are freely writable and independent, so the relation is a *separate* defect from the row's deletion.** ⭐ **It is recorded in *Adjacent work* so the next pass can pick it.**
- ⭐ **The `bill` → `derived_tip` edge and the `derived_tip` row's own delete** — ⭐ **THIS PASS'S PICK A (feature 612)** and feature **586**. ⭐ **Sibling slices; not merged.**
- ⭐ **The `table_` row's own delete** — ⭐ **THIS PASS'S PICK C (feature 614)**. ⭐ **A sibling slice at a different table; not merged.**
- ⭐ **The `visit` delete guard** — feature **579** owns it. ⭐ **This slice must not re-implement 579's guard, and must not re-open it.**
- ⭐ **The `Payment` table's own delete guard** — ⭐ **feature 609 records it as *"the `Payment` table does not exist yet (feature 391 creates it), so there is nothing to guard today."** ⭐ **A recorded default; there is nothing to guard and nothing to file.**
- ⭐ **The till's denominations, the inventory variance, the two money-rule sources, the owner-PIN gate and the owner daily recap.** Features **504**, **15**, **410**, **557** and **39**. ⭐ **Not re-picked.**
- **A tombstone column (`deleted_at`) on `shift`.** ⭐ **Feature 579 owns the corpus's tombstone precedent for `visit`; the tombstone decision is not this slice's to take.**
- **A new "shift event" table, or any event mechanism.** ⭐ **The corpus already has an event mechanism family (features 523, 524, 535, 444); a second one for `shift` is a different, larger slice.**
- **Any endpoint, any router, any new table, any Python file beyond the service helper this slice names.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`; the prod-migration step is **recorded as known debt**.
- **`PROJECT_CHARTER.md`** — the owner's document.

## Description

⭐ **THE PARENT'S EXECUTION (2026-12-22).** Against LE31's real schema, built with `SQLModel.metadata.create_all` on a throwaway SQLite file (`/opt/data/le31-brainstorm-2026-12-22-scripts/probe_b_shift_delete.py`, **8 checks, 0 failures**, re-runnable, exit code load-bearing):

- Seeded: a `shift` with `opening_float = 100.00`, `counted_cash = 300.00`, `variance = 200.00` — **a shift whose reconciliation shows a €200 difference**, the corpus's canonical example of a shift that must not quietly disappear.
- `DELETE FROM shift WHERE id = 1` → **rowcount = 1 — ACCEPTED.**
- Read back on a **fresh connection**: `shifts_left = 0`. ⭐ **The whole shift table is now empty.**
- ⭐ **THE SCHEMA CENSUS (same probe):** `shift` columns `['id', 'opened_at', 'closed_at', 'opening_float', 'counted_cash', 'variance', 'by_user_id']` — ⭐ **no `deleted_at`, no `is_deleted`.** ⭐ **Triggers across the whole schema: `0`.** ⭐ **Nothing can refuse the delete.**
- ⭐ **NEGATIVE CONTROLS:** `PRAGMA foreign_keys` = **0** (the declared `by_user_id` foreign key does not fire — feature 427 owns the pragma), and **a shift whose `by_user_id` points at a missing user is ALSO deletable** (rowcount = 1) — ⭐ **so the schema does not discriminate between a well-formed and a broken row; it refuses nothing.**

⭐ **THE CORPUS-WIDE OWNERSHIP RE-DERIVATION (parent-run, 2026-12-22, over 1,251 corpus files).** Three patterns, all returning **0 files**:

- `shift.{0,50}(delete guard|must not be delet|cannot be delet|never delet)` → **0 files**
- `(delete|DELETE) FROM shift` → **0 files**
- `shift row.{0,40}delet` → **0 files**

⭐ **SO: NO FEATURE IN THE CORPUS OWNS A DELETE GUARD FOR THE `shift` TABLE, AND NO FEATURE EVEN DISCUSSES DELETING A SHIFT.**

⭐ **AND THE CORPUS ITSELF SAYS SO — IN THE HIGHEST-NUMBERED FEATURES.** Feature **611** (2026-12-21) states, verbatim:

> *"⭐ **THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY on 2026-12-21** over the whole corpus (**1,245 files**): the delete-guard concept is owned **per table** — `menu_item` (522), `stock_entry` (470), `app_user` (464), `visit` (579), `bill`/`derived_tip` (586), `order_item` (610, this pass) — ⭐ **and `batch` is not one of them.**"*

⭐ **After 610 and 611, the tables with NO delete-guard owner in LE31's shipped schema are exactly three: `derived_tip` (the child row), `shift`, and `table_`.** ⭐ **This slice takes the second of the three, and its two siblings take the first and the third.** ⭐ **That is the whole remaining surface, and it is a bounded, finite list — not an open-ended hunt.**

⭐ **THE SHIFT IS ALSO THE ONLY TABLE WHOSE OWN DOCSTRING SAYS IT IS A MONEY RECORD.** *"For end-of-shift cash reconciliation."* ⭐ **No other table in LE31's schema carries money in its own docstring.** ⭐ **The corpus's own words about this table are unusually strong, and they are about the RECORD, not about the row's survival.**

## Data model

**No schema change is required by this slice's core rule**, and that is deliberate — ⭐ **the rule is a *write-path* rule, and 586's own Implementation step 3 names the precedent for supplying a service helper rather than a constraint.**

The service helper this slice adds — ⭐ **at the path the existing HANDOFFs already name, `backend/app/services/shift_service.py`** (the directory **does not exist** and must be created; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape):

```python
# backend/app/services/shift_service.py
from decimal import Decimal

def shift_delete_is_permitted(shift: Shift) -> tuple[bool, str]:
    """Return (permitted, reason). The reason names the shift and the money it protects."""
    if shift.closed_at is not None:            # the shift is CLOSED
        return False, (
            f"shift {shift.id} is closed (closed_at={shift.closed_at}); it carries the "
            f"cash reconciliation (opening_float={shift.opening_float}, "
            f"counted_cash={shift.counted_cash}, variance={shift.variance}) "
            f"and may not be deleted"
        )
    return True, ""
```

⭐ **The cut is `closed_at IS NULL` — and that cut is already the corpus's own vocabulary.** ⭐ **Feature 542 owns *"a visit can close before it opened"* and feature 544 owns *"a shift can close before it opened"*, and **both use `closed_at` as the marker that a record has become history.** ⭐ **Using the same marker keeps the three sibling slices (612, 613, 614) on one shape.**

**Data model — what is NOT changed:**

- `shift` keeps its seven columns. ⭐ **No `deleted_at` column is added** — ⭐ **a tombstone would make the shift row permanent, which is the corpus's `visit` precedent (feature 579) and not this slice's decision to take.**
- ⭐ **No `CHECK` is added** — the rule needs the row's own `closed_at`, which a `CHECK` *could* express, ⭐ **but the corpus's `CHECK` family is owned by features 404 and 446 and this slice does not add to it.**
- ⭐ **No trigger is added** — ⭐ **the schema has **0** triggers today and adding one would be a new mechanism, not a new rule.**
- ⭐ **The three money columns are NOT touched.** ⭐ **`opening_float`, `counted_cash` and `variance` stay freely writable** — their mutability is owned by 536, 597 and 609, and ⭐ **this slice's rule is about the ROW's survival, not about any column's writability.**

## Implementation steps

1. **Write the regression test first.** It must fail on today's schema and pass on the fixed one, and it must assert **both** directions:
   - deleting a **closed** shift is **REFUSED**, and the refusal **names the shift and its three money numbers**;
   - deleting an **open** shift is **ACCEPTED**.
   ⭐ **The second assertion's half is load-bearing**, ⭐ **for 586's recorded reason**: *"the schema-level `NO ACTION`/`RESTRICT` refuses *every* parent delete, including a childless one"* — ⭐ **the same trap applies here, and a rule that refuses *every* shift delete would make a mis-started shift permanently stuck.**
2. **Supply the helper** at `backend/app/services/shift_service.py` — one function, callable from the write path and from the test.
3. ⭐ **DO NOT create the shift-close route.** ⭐ **Feature 05 owns the bill router + derived tip + shift close.** ⭐ **This slice supplies the helper; 05 calls it.** ⭐ **If 05 lands first, re-run this slice's test — 05 changes the same moment.**
4. ⭐ **Do NOT re-implement 579's `visit` guard and do NOT re-open 536/597/609's columns.** ⭐ **The `shift` table's *columns* are owned; only the row's *deletion* is unowned.**
5. **Enforce the declared foreign key in dev.** ⭐ **Feature 427 owns the pragma** — read it, and record whether this slice's test can rely on it. ⭐ **If 427 has not landed, the test must set the pragma itself and the contract must say so.**
6. ⭐ **The refusal must be a REFUSAL, not a warning.** ⭐ **The corpus's precedent is feature 585's HTTP-409 shape and feature 521's *"name the collision in the refusal"* discipline.** ⭐ **A delete that logs and proceeds is the same defect as no delete guard.**
7. **Record the decision in the feature and the HANDOFF** — the charter is the owner's document and is **not** edited by this slice.

## Telegram interaction

**None.** ⭐ **This is a schema-and-service-rule slice: no bot command, no waiter screen change, no owner surface.** ⭐ **The refusal message is produced by the service helper and reaches the operator through whatever surface calls it** — ⭐ **feature 05's shift-close route is the caller, and this slice does not build it.**

## Dependencies

- ⭐ **Feature 05** (the bill router + derived tip + shift close) — ⭐ **owns the shift-close route; this slice supplies the helper that route calls.**
- ⭐ **Feature 609** — `shift.variance`'s mutability. ⭐ **Read it first; it is the nearest neighbour and it names this table's other five columns as owned.**
- ⭐ **Features 536, 597, 575, 567, 578** — the other five `shift` columns. ⭐ **All owned; not re-opened.**
- ⭐ **Feature 544** — the shift's span rule. Not re-picked.
- ⭐ **Feature 579** — the `visit` delete guard, and the corpus's *"has carried anything vs has carried nothing"* precedent. ⭐ **Read it first; do not merge with it.**
- ⭐ **Feature 586** — the `bill` → `derived_tip` edge and its *"name the bill in the refusal"* precedent. ⭐ **Read it first; do not merge with it.**
- ⭐ **Feature 521** — naming the collision in the refusal. ⭐ **Read it first.**
- ⭐ **Feature 585** — the HTTP-409 shape. ⭐ **Read it first.**
- ⭐ **Feature 427** — the `PRAGMA foreign_keys` gap in dev.
- ⭐ **Feature 404 / 446** — the `CHECK` family. ⭐ **This slice adds no `CHECK`.**
- ⭐ **THIS PASS'S SIBLINGS:** feature **612** (the `derived_tip` row's own delete) and feature **614** (the `table_` row's own delete) — ⭐ **the same shape at two other tables, filed separately, and they must AGREE on the refusal wording.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. ⭐ **May a CLOSED shift ever be deleted — for a mis-counted till, a correction, or a re-open?** ⭐ **Recorded default: NO, not by DELETE.** ⭐ **The reason is the table's own docstring: the row *is* the reconciliation, and a closed shift that has been counted is money history.** ⭐ **The implementer must implement a CORRECTION path — a new shift row, or an owner-visible adjustment — or a refusal with no way forward is a rule operators route around** (feature 521's discipline). ⭐ **The corpus already owns the vocabulary for such a correction: the shift-change event family (features 523, 524, 535, 444).**
2. ⭐ **May an OPEN shift be deleted?** ⭐ **Recorded default: YES — a shift that was opened and never closed is an abandoned session, not money history, and it may be removed.** ⭐ **The reason is 586's recorded trap in mirror: a rule that refuses *every* delete makes a mis-started row permanently stuck.** ⭐ **The implementer must distinguish "closed" from "open" at the write path.**
3. ⭐ **Is `closed_at IS NOT NULL` the right cut, or is it "the shift has a counted cash"?** ⭐ **Recorded default: `closed_at IS NOT NULL`.** ⭐ **The reason is that `closed_at` is the corpus's existing marker for *"this record has become history"*** — ⭐ **features 542 and 544 use it for the visit and the shift respectively — ⭐ **and a rule keyed on `counted_cash` would make a closed-but-uncounted shift deletable, which is exactly the case where the variance is unknown and the operator most needs the row to stay.**
4. ⭐ **Should the refusal name the money, or only the shift id?** ⭐ **Recorded default: name the shift id AND `opening_float`, `counted_cash` and `variance`.** ⭐ **The reason is 586's Open question 4 — *"the operator … must be told *what is missing*"* — and a shift id alone does not tell an operator which reconciliation they are about to lose.**
5. ⭐ **Should this become a corpus-wide "every money record's delete is guarded" policy?** ⭐ **Recorded default: NO — this slice is the `shift` row only.** ⭐ **The reason is 586's Open question 5, verbatim: *"this slice is the `bill` → `derived_tip` edge only … This slice records the pattern's instance at the tip and does not consolidate it."** ⭐ **The sibling slices (612 for `derived_tip`, 614 for `table_`) each carry the same recorded default, and the three must AGREE on the shape.**
6. ⭐ **Does the shift guard belong to the `shift` row or to the `bill`?** ⭐ **Recorded default: the `shift` row.** ⭐ **The reason is that the reconciliation is the shift's own — ⭐ **the model docstring says so — and the corpus's `bill` delete guard is already owned by 586.**

## Why this matters

⭐ **THE CHART'S SHIFT CLOSE IS A P1 ACCEPTANCE CRITERION, AND THE RECORD OF IT CAN BE ERASED WITHOUT A TRACE.** ⭐ **A shift that was closed with a €200 variance is, in LE31's own vocabulary, *"the cash reconciliation"* — ⭐ **and today the row that holds it can be deleted with no refusal, no tombstone and no record.**

⭐ **THE THREE NUMBERS ARE INDEPENDENTLY WRITABLE, WHICH MAKES THE ROW'S SURVIVAL THE ONLY THING HOLDING THEM TOGETHER.** ⭐ **Features 536, 597 and 609 each own one of `opening_float`, `counted_cash` and `variance` for its *mutability*, and ⭐ **the 2026-12-20 pass recorded the deeper defect — the three are independent, freely-writable `Decimal` columns with no constraint tying them together.** ⭐ **The corpus's own recorded reason is *"there is no table that can hold a change record"* (feature 606's finding).** ⭐ **So the `shift` row is the ONLY record of the reconciliation, and the row is unprotected.**

⭐ **THE FAILURE IS SILENT AND IT TAKES THE EVIDENCE WITH IT.** ⭐ **A variance of €200 is a thing the owner can see and chase. A **missing** shift row is not a variance anyone can see — it is simply not there, and the till for that evening appears never to have existed.** ⭐ **That is the same failure shape as the corpus's other two silent deletions** — 579's *"a deleted visit orphans the lines, the bill and the tip"* and 611's *"a deleted batch leaves the append-only ledger describing a thing that no longer exists"* — ⭐ **and it is why each was filed as its own slice with its own evidence.**

⭐ **THE PATTERN IS THE POINT, AND IT IS FINITE.** ⭐ **The corpus now owns five delete guards — `menu_item` (522), `stock_entry` (470), `app_user` (464), `visit` (579) — plus `order_item` (610) and `batch` (611) on the two previous days.** ⭐ **After this pass's three slices, every table in LE31's shipped schema has a delete-guard owner, and the pattern is complete rather than open-ended.** ⭐ **A completed pattern is worth more than an unfinished one: it lets the corpus state the rule ONCE.**

⭐ **AND THE SHIFT IS THE MOST NATURAL PLACE TO STATE IT, BECAUSE THE TABLE SAYS SO ITSELF.** ⭐ **No other table's docstring says it is a money record.** ⭐ **The rule the corpus is converging on — *a record that carries money may not be destroyed; it may only be corrected* — is written, in LE31's own words, in the docstring of the one table where it has not yet been enforced.**

## Evidence

- ⭐ **THE EXECUTION:** `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_b_shift_delete.py`, run against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file. ⭐ **8 checks, 0 failures.** ⭐ **The probe is re-runnable and its exit code is load-bearing.**
- ⭐ **THE RAW FETCHES:** `/tmp/le31-brainstorm-2026-12-22/` (36 files / 5,197,432 bytes, re-derived by the parent from disk) — GitHub Search 17/17 dated queries + 4 qualifier probes, all HTTP 200; HN Algolia 6/6 HTTP 200; OpenAlex 3/3 + 1 nonsense control, all HTTP 200; ProductHunt HTTP 200. ⭐ **The anti-fabrication canary returns 0 non-zero matches over every raw file.** ⭐ **ScienceDirect was NOT attempted (blocked on this VPS).**
- **The corpus reads:** feature **609** (the shift's verdict, and the per-table ownership map), features **536**, **597**, **575**, **567**, **578** (the other five columns), feature **544** (the shift's span), feature **579** (the `visit` delete guard and the *"has carried anything"* precedent), feature **586** (the *"name it in the refusal"* precedent and the recorded default against consolidation), feature **521** (naming the collision in the refusal), feature **585** (the HTTP-409 shape), features **05** (the shift-close route) and **410** (the money-rule sources).
- ⭐ **THE PARENT'S OWN OWNERSHIP RE-DERIVATION** on 2026-12-22, over the whole corpus (**1,251 files**): three patterns searched, all returning **0 files** — ⭐ **no feature owns a `shift` delete guard, and no feature even discusses deleting a shift.**
- ⚠️ **POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in the verification venv) — ⭐ **every Postgres claim is proved from the DDL rendering and dialect behaviour, not a live round trip, and this contract says so.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The `shift` table's other six columns** — `opened_at` (567), `closed_at` (578), `opening_float` (536), `counted_cash` (597), `variance` (609), `by_user_id` (575). ⭐ **All owned; recorded here so a later pass does not re-derive them.**
- ⭐ **The `Payment` table's own delete guard** — ⭐ **feature 609 records it as *"the `Payment` table does not exist yet (feature 391 creates it), so there is nothing to guard today."** ⭐ **A recorded default; not pickable.**
- ⭐ **The money relation `variance = counted_cash − opening_float`** — ⭐ **recorded as a first-party defect by the 2026-12-20 pass and NOT yet a feature contract.** ⭐ **It is a *different* mechanism from this slice's (a relation between columns, not the row's survival) and is recorded here so the next pass can pick it.**
- ⭐ **The `bill` → `derived_tip` edge** — feature **586** owns it.
- ⭐ **The `derived_tip` row's own delete** — ⭐ **THIS PASS'S PICK A (feature 612).** ⭐ **A sibling slice at a different table; not merged.**
- ⭐ **The `table_` row's own delete** — ⭐ **THIS PASS'S PICK C (feature 614).** ⭐ **A sibling slice at a different table; not merged.**
- ⭐ **The `visit` delete guard** — feature **579** owns it.
- ⭐ **The `bill`'s own delete guard** — feature **586** owns it.
- ⭐ **The `order_item` delete guard** — feature **610** owns it.
- ⭐ **The `batch` delete guard** — feature **611** owns it.
- ⭐ **The `stock_entry` delete guard** — feature **470** owns it.
- ⭐ **The `menu_item` delete guard** — feature **522** owns it.
- ⭐ **The `app_user` delete guard** — feature **464** owns it.
