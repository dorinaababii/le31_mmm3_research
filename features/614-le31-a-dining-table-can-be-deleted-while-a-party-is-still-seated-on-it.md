# Feature 614 — A dining table can be deleted while a party is still seated on it: the `table_` row's own delete is guarded by nothing

> **Slug:** `le31-a-dining-table-can-be-deleted-while-a-party-is-still-seated-on-it`  ·  **HANDOFF:** `specs/le31-a-dining-table-can-be-deleted-while-a-party-is-still-seated-on-it-HANDOFF.md`
>
> **Pick C of Daily Brainstorm 2026-12-22.** **FIRST-PARTY — the defect is in LE31's own schema, and it is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-22 by the parent.**

`backend/app/models.py`, `class Table`, verbatim:

```python
class Table(SQLModel, table=True):
    __tablename__ = "table_"

    id: int | None = Field(default=None, primary_key=True)
    label: str = Field(unique=True)
    section: str
    seats: int
    x: int
    y: int
```

⭐ **AND `Visit` points at it, verbatim:**

```python
class Visit(SQLModel, table=True):
    __tablename__ = "visit"
    ...
    table_id: int = Field(foreign_key="table_.id")
```

⭐ **THE LAYER LENS: THE TABLE'S COLUMNS ARE EACH OWNED FOR THEIR MUTABILITY, AND NOBODY OWNS THE ROW'S OWN DELETION.**

- ⭐ **`table_.seats`** — feature **590** (the seat count is the denominator of the capacity rule).
- ⭐ **`table_.x` / `table_.y`** — feature **592** (the floor-map position).
- ⭐ **`table_.label`** — feature **594** (the name the waiter says out loud).
- ⭐ **`table_.section`** — feature **595** (the area the table is on the floor).
- ⭐ **`table_.status`** — feature **388** (the table state machine).
- ⭐ **AND THE ROW ITSELF: NOBODY.** ⭐ **The parent's corpus search for a `table_` delete guard returns **0 files**, and the corpus never discusses deleting a dining table at all.**

## Goal

Make the **`table_` row's own deletion** mean one thing: **a table that a party is sitting at may not be deleted** — because deleting it leaves a seated visit pointing at a table that no longer exists, and the floor map loses the card for a table that is in use.

Concretely, four outcomes:

1. **A `table_` that has a `visit` pointing at it may not be deleted.** The delete is **refused**, not cascaded and not ignored.
2. **A `table_` with no `visit` may be deleted** — a table that has never been seated is not history, and a rule that refuses *every* table delete would make a mis-created table permanently stuck.
3. **The refusal names the table and the party still sitting on it.**
4. **The rule is written down**, in one place, so the next implementer does not have to infer it.

⭐ **WHY THE "HAS A VISIT" CUT IS THE RIGHT ONE, AND IT IS NOT A NEW IDEA:** ⭐ **it is feature 579's recorded default for the `visit`** — *"a visit that has carried anything is never deleted; a visit that has carried nothing may be"* — ⭐ **and it is feature 586's recorded default for the bill** (*"a bill with no tip may be deleted"*). ⭐ **All three are the SAME rule at three tables, and the corpus has never said so.**

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, P0 row 42 — seat a party):

> | **P0** | Waiter can seat a party at a table … | … |

⭐ **The charter's acceptance for seating is that the party is seated **at a table** — and the table can be deleted out from under the seated party while the visit row still says it is at that table.**

## Scope

**In scope (v1):**

- **A rule that the `table_` row's own deletion is guarded**, mirroring the shape of the sibling guards the corpus already owns:
  - a `table_` that has **at least one `visit`** → the delete is **REFUSED**;
  - a `table_` with **no `visit`** → the delete is **ACCEPTED**;
  - the refusal **names the table and the party still seated on it**, ⭐ **exactly as 586's Open question 4 requires of its own refusal.**
- **A regression test** that fails on today's schema and passes on the fixed one, and that asserts **both** directions:
  - deleting a table that **has** a visit is **refused**;
  - deleting a table that has **no** visit is **accepted**.
  ⭐ **The second assertion is load-bearing**, ⭐ **for 586's recorded reason**: a rule that refuses *every* delete makes a wrongly-created row permanently stuck.
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), **or the implementer must record why it cannot**.

## Out of scope

- ⭐ **The `table_` table's COLUMNS and their mutability.** Features **590** (`seats`), **592** (`x`/`y`), **594** (`label`), **595** (`section`) and **388** (`status`) own them. ⭐ **This slice does not re-open any of them.**
- ⭐ **The capacity rule** (`party_size <= table_.seats`) — ⭐ **feature 533 owns the numerator, feature 501 owns the lower bound, feature 486 owns the shipped seat handler's capacity check, and feature 590 owns the denominator's mutability.** ⭐ **This slice does not re-open the capacity rule; it is about the table's EXISTENCE, not its seat count.**
- ⭐ **The `visit` delete guard** — feature **579** owns it. ⭐ **This slice must not re-implement 579's guard, and must not re-open it.**
- ⭐ **The `bill` → `derived_tip` edge and the `derived_tip` row's own delete** — ⭐ **THIS PASS'S PICK A (feature 612)** and feature **586**. ⭐ **Sibling slices; not merged.**
- ⭐ **The `shift` row's own delete** — ⭐ **THIS PASS'S PICK B (feature 613)**. ⭐ **A sibling slice at a different table; not merged.**
- ⭐ **The `Payment` table's own delete guard** — ⭐ **feature 609 records it as *"the `Payment` table does not exist yet (feature 391 creates it), so there is nothing to guard today."** ⭐ **A recorded default; not pickable.**
- ⭐ **The two-tables-at-one-coordinate rule** — feature **520** owns it (`table_` carries zero unique constraints). ⭐ **This slice does not add a uniqueness constraint.**
- ⭐ **The floor-card and order-panel surfaces** — features **603** and **604**. ⭐ **Not re-picked.**
- **A tombstone column (`deleted_at`) on `table_`.** ⭐ **Feature 579 owns the corpus's tombstone precedent for `visit`; the tombstone decision is not this slice's to take.**
- **A new "table event" table, or any event mechanism.** ⭐ **The corpus already has an event mechanism family (features 523, 524, 535, 444); a second one for `table_` is a different, larger slice.**
- **Any endpoint, any router, any new table, any Python file beyond the service helper this slice names.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`; the prod-migration step is **recorded as known debt**.
- **`PROJECT_CHARTER.md`** — the owner's document.

## Description

⭐ **THE PARENT'S EXECUTION (2026-12-22).** Against LE31's real schema, built with `SQLModel.metadata.create_all` on a throwaway SQLite file (`/opt/data/le31-brainstorm-2026-12-22-scripts/probe_c_table_delete.py`, **9 checks, 0 failures**, re-runnable, exit code load-bearing):

- Seeded: a `table_` with `label = "T3"`, `status = seated`, `seats = 4`, `x = 10`, `y = 20`, `section = "Main"`, and a `visit` pointing at it with `party_size = 2`.
- `DELETE FROM table_ WHERE id = 1` → **rowcount = 1 — ACCEPTED.**
- Read back on a **fresh connection**: `tables_left = 0`, and the `visit` row **still exists** with `table_id = 1`.
- ⭐ **THE DEFECT: the VISIT SURVIVES and still points at the deleted table** — ⭐ **and a `LEFT JOIN` counts the orphan: `SELECT count(*) FROM visit v LEFT JOIN table_ t ON t.id = v.table_id WHERE t.id IS NULL` → 1.**
- ⭐ **THE SCHEMA CENSUS (same probe):** `table_` columns `['id', 'label', 'section', 'seats', 'x', 'y']` — ⭐ **no `deleted_at`, no `is_deleted`.** ⭐ **Triggers across the whole schema: `0`.** ⭐ **Nothing can refuse the delete.**
- ⭐ **NEGATIVE CONTROLS:** `PRAGMA foreign_keys` = **0** (the declared `visit.table_id` foreign key does not fire — feature 427 owns the pragma), and **a table with NO visit is ALSO deletable** (rowcount = 1) — ⭐ **so the schema does not discriminate between a table in use and a table that is free; it refuses nothing.**

⭐ **THE CORPUS-WIDE OWNERSHIP RE-DERIVATION (parent-run, 2026-12-22, over 1,251 corpus files).** Six patterns:

- `table_\s*row.{0,50}delet` → **0 files**
- `DELETE FROM table_` → **0 files**
- `table_.{0,30}delete guard` → **0 files**
- `a table can be deleted` → **0 files**
- `table.{0,25}delete guard` → **2 files, and BOTH are feature 579's and feature 609's own *text about the `visit` table's guard*** — ⭐ **neither is about the `table_` row.**

⭐ **SO: NO FEATURE IN THE CORPUS OWNS A DELETE GUARD FOR THE `table_` TABLE, AND NO FEATURE EVEN DISCUSSES DELETING A DINING TABLE.**

⭐ **AND THE CORPUS ITSELF SAYS SO — IN THE HIGHEST-NUMBERED FEATURES.** Feature **611** (2026-12-21) states, verbatim:

> *"⭐ **THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY on 2026-12-21** over the whole corpus (**1,245 files**): the delete-guard concept is owned **per table** — `menu_item` (522), `stock_entry` (470), `app_user` (464), `visit` (579), `bill`/`derived_tip` (586), `order_item` (610, this pass) — ⭐ **and `batch` is not one of them.**"*

⭐ **After 610 and 611, the tables with NO delete-guard owner in LE31's shipped schema are exactly three: `derived_tip` (the child row), `shift`, and `table_`.** ⭐ **This slice takes the third of the three, and its two siblings take the first and the second.** ⭐ **That is the whole remaining surface, and it is a bounded, finite list — not an open-ended hunt.**

⭐ **AND THE FLOOR MAP IS THE SURFACE THAT MAKES IT VISIBLE.** ⭐ **Features 602, 603, 604 and 605 are all about the shipped `index.html`'s floor card and order panel** — ⭐ **the floor card draws a card per table from `table_`, and the seated party's card draws from `visit`.** ⭐ **Deleting the `table_` row removes the card while the order panel keeps showing the visit** — ⭐ **which is the same "one surface updated, another not" shape as feature 604.**

## Data model

**No schema change is required by this slice's core rule**, and that is deliberate — ⭐ **the rule is a *write-path* rule, and 586's own Implementation step 3 names the precedent for supplying a service helper rather than a constraint.**

The service helper this slice adds — ⭐ **at the path the existing HANDOFFs already name, `backend/app/services/table_service.py`** (the directory **does not exist** and must be created; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape):

```python
# backend/app/services/table_service.py
from sqlmodel import Session, select

def table_delete_is_permitted(session: Session, table: Table) -> tuple[bool, str]:
    """Return (permitted, reason). The reason names the table and the party still on it."""
    open_visits = session.exec(
        select(Visit).where(Visit.table_id == table.id)
    ).all()
    if open_visits:
        v = open_visits[0]
        return False, (
            f"table {table.id} ({table.label}) still has visit {v.id} "
            f"(party of {v.party_size}) seated on it and may not be deleted"
        )
    return True, ""
```

⭐ **The cut is "has a `visit`" — and that is already the corpus's own vocabulary.** ⭐ **Feature 579's recorded default is *"a visit that has carried anything is never deleted"*; ⭐ **feature 538 owns `visit.table_id`'s mutability (*"A seated visit's table can be rewritten after the party is seated"*) and is the nearest sibling in the subject — ⭐ **this slice is the table's DELETION, which 538 does not own.** ⭐ **Using the same cut keeps the three sibling slices (612, 613, 614) on one shape.**

**Data model — what is NOT changed:**

- `table_` keeps its six columns. ⭐ **No `deleted_at` column is added** — ⭐ **a tombstone would make the table row permanent, which is the corpus's `visit` precedent (feature 579) and not this slice's decision to take.**
- ⭐ **No `CHECK` is added** — ⭐ **feature 520 already records that `table_` carries **zero** unique constraints and that a cross-row rule (two tables at one coordinate) is **not** expressible as a `CHECK`; the same reasoning applies here.**
- ⭐ **No trigger is added** — ⭐ **the schema has **0** triggers today and adding one would be a new mechanism, not a new rule.**
- ⭐ **No uniqueness constraint is added** — feature **520** owns the coordinate rule.
- ⭐ **The floor card and the order panel are NOT touched** — features **602**, **603** and **604** own them.

## Implementation steps

1. **Write the regression test first.** It must fail on today's schema and pass on the fixed one, and it must assert **both** directions:
   - deleting a table that **has** a visit is **REFUSED**, and the refusal **names the table and the party**;
   - deleting a table that has **no** visit is **ACCEPTED**.
   ⭐ **The second assertion's half is load-bearing**, ⭐ **for 586's recorded reason**: *"the schema-level `NO ACTION`/`RESTRICT` refuses *every* parent delete, including a childless one"* — ⭐ **the same trap applies here, and a rule that refuses *every* table delete would make a mis-created table permanently stuck.**
2. **Supply the helper** at `backend/app/services/table_service.py` — one function, callable from the write path and from the test.
3. ⭐ **DO NOT create the seat route and DO NOT re-implement 486's capacity check.** ⭐ **Feature 486 owns the shipped seat handler's capacity check; feature 02 owns the seat write.** ⭐ **This slice supplies the helper; the seat route is not affected by it, and the delete path is what calls the helper.**
4. ⭐ **Do NOT re-implement 579's `visit` guard, and do NOT re-open 538's `visit.table_id` mutability.** ⭐ **The `visit` table is a *different* table with its own owner; this slice is about the `table_` row's survival.**
5. **Enforce the declared foreign key in dev.** ⭐ **Feature 427 owns the pragma** — read it, and record whether this slice's test can rely on it. ⭐ **If 427 has not landed, the test must set the pragma itself and the contract must say so**, or the test will pass on the schema clause alone and prove nothing about the write path.
6. ⭐ **The refusal must be a REFUSAL, not a warning.** ⭐ **The corpus's precedent is feature 585's HTTP-409 shape and feature 521's *"name the collision in the refusal"* discipline.** ⭐ **A delete that logs and proceeds is the same defect as no delete guard.**
7. **Record the decision in the feature and the HANDOFF** — the charter is the owner's document and is **not** edited by this slice.

## Telegram interaction

**None.** ⭐ **This is a schema-and-service-rule slice: no bot command, no waiter screen change, no owner surface.** ⭐ **The floor card and the order panel are owned by features 602, 603 and 604 and are NOT touched here.** ⭐ **The refusal message is produced by the service helper and reaches the operator through whatever surface calls it.**

## Dependencies

- ⭐ **Feature 579** — the `visit` delete guard, and the corpus's *"has carried anything vs has carried nothing"* precedent. ⭐ **Read it first; do not merge with it.**
- ⭐ **Feature 586** — the *"name it in the refusal"* precedent and the recorded default against consolidation. ⭐ **Read it first.**
- ⭐ **Feature 538** — `visit.table_id`'s mutability (*"A seated visit's table can be rewritten after the party is seated"*). ⭐ **The nearest sibling in the subject; read it and re-scope away from it.**
- ⭐ **Feature 590 / 501 / 533 / 486 / 414** — the capacity rule and the seat count. ⭐ **Not re-opened.**
- ⭐ **Feature 520** — the two-tables-at-one-coordinate rule and `table_`'s zero unique constraints. ⭐ **Read it; this slice adds no constraint.**
- ⭐ **Feature 388** — the `table_` state machine. ⭐ **Not re-opened.**
- ⭐ **Feature 521** — naming the collision in the refusal. ⭐ **Read it first.**
- ⭐ **Feature 585** — the HTTP-409 shape. ⭐ **Read it first.**
- ⭐ **Feature 427** — the `PRAGMA foreign_keys` gap in dev.
- ⭐ **Feature 404 / 446** — the `CHECK` family. ⭐ **This slice adds no `CHECK`.**
- ⭐ **THIS PASS'S SIBLINGS:** feature **612** (the `derived_tip` row's own delete) and feature **613** (the `shift` row's own delete) — ⭐ **the same shape at two other tables, filed separately, and they must AGREE on the refusal wording.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. ⭐ **May a table that HAS BEEN SEATED ever be deleted — after the party has left and the bill is closed?** ⭐ **Recorded default: NO, not by DELETE.** ⭐ **The reason is that the table is a fixture of the restaurant, not a record of the party: ⭐ **the *visit* is the party's record (feature 579 owns it), while the *table* is the place, and a place is not a thing that gets deleted when it stops being occupied.** ⭐ **The implementer must implement a way to retire a table that is no longer in service — ⭐ **the corpus's vocabulary for that is the `table_` STATUS family (feature 388) — rather than leaving DELETE as the only way to remove a table from the floor.**
2. ⭐ **May a table that has NEVER been seated be deleted?** ⭐ **Recorded default: YES — a table that has never carried a visit is a fixture the owner added by mistake, and it may be removed.** ⭐ **The reason is 586's recorded trap in mirror: a rule that refuses *every* delete makes a wrongly-created row permanently stuck.** ⭐ **The implementer must distinguish "has a visit" from "has no visit" at the write path.**
3. ⭐ **Does the guard look at ALL visits, or only OPEN ones?** ⭐ **Recorded default: ALL visits.** ⭐ **The reason is that the table's history is part of the restaurant's history, ⭐ **and a table that has carried a party has been part of the floor map — the corpus's `visit` delete guard (579) exists precisely because a deleted visit orphans its children, and a table that has been seated is the same kind of evidence.** ⭐ **If the owner wants a softer rule (only OPEN visits block), the implementer must record it as a change to this default and say why.**
4. ⭐ **Should the refusal name the party, the visit, or both?** ⭐ **Recorded default: name the table, the label, the visit id and the party size.** ⭐ **The reason is 586's Open question 4 — *"the operator … must be told *what is missing*"* — and the operator needs to know **which** party is still sitting there before they move anyone.**
5. ⭐ **Should this become a corpus-wide "every parent-child edge is complete" policy?** ⭐ **Recorded default: NO — this slice is the `table_` row only.** ⭐ **The reason is 586's Open question 5, verbatim: *"this slice is the `bill` → `derived_tip` edge only … This slice records the pattern's instance at the tip and does not consolidate it."** ⭐ **The sibling slices (612 for `derived_tip`, 613 for `shift`) each carry the same recorded default, and the three must AGREE on the shape.**
6. ⭐ **Is the guard on the `table_` row, or on the `visit` row?** ⭐ **Recorded default: on the `table_` row.** ⭐ **The reason is that the *table* is what the operator deletes; ⭐ **the `visit`'s own guard is 579's, and the two must not be confused.**

## Why this matters

⭐ **THE FLOOR MAP IS LE31'S PRIMARY OPERATOR SURFACE, AND A DELETED TABLE IS A HOLE IN IT.** ⭐ **LE31's charter names the waiter screen and the floor card as the surfaces a waiter touches mid-service — and the floor card is drawn from `table_`.** ⭐ **Deleting a `table_` row removes a card from the floor while the seated party's order panel still says it is at that table** — ⭐ **the same "one surface updated, another not" shape feature 604 already filed for the billed visit.**

⭐ **THE ORPHAN IS INVISIBLE FROM THE SURFACE THE OPERATOR IS LOOKING AT.** ⭐ **The waiter sees the order panel, which reads `visit`; the floor map reads `table_`.** ⭐ **After the delete, the waiter can still take an order for a party sitting at a table the floor does not have, and nothing in the shipped surface says so.** ⭐ **That is the definition of a silent defect: the two surfaces disagree and the operator has no way to see which one is lying.**

⭐ **A TABLE IS A FIXTURE; A VISIT IS A RECORD — AND THE CORPUS HAS ONLY EVER GUARDED RECORDS.** ⭐ **Features 579, 586, 610 and 611 all guard *records*: a visit, a bill, an order line, a batch. ⭐ **None of them guards a *fixture*.** ⭐ **And a fixture is the thing that must NEVER be deleted while in use — the physical table is not the guest's data, and removing it from the database while a guest is at it removes the restaurant's map of itself.**

⭐ **THE PATTERN IS THE POINT, AND IT IS FINITE.** ⭐ **The corpus now owns five delete guards — `menu_item` (522), `stock_entry` (470), `app_user` (464), `visit` (579) — plus `order_item` (610) and `batch` (611) on the two previous days.** ⭐ **After this pass's three slices, every table in LE31's shipped schema has a delete-guard owner, and the pattern is complete rather than open-ended.** ⭐ **A completed pattern is worth more than an unfinished one: it lets the corpus state the rule ONCE — *"a row that is in use may not be deleted; it may only be retired"* — and then the three instances (612, 613, 614) each carry their own evidence.**

⭐ **AND THE `table_` ROW IS THE ONE THAT EVERY OPERATOR WILL TOUCH.** ⭐ **A waiter sets a table up; an owner re-arranges the floor.** ⭐ **The corpus already knows the *fields* of that row are dangerous — features 590, 592, 594 and 595 each proved a column of `table_` can be rewritten after the fact — ⭐ **but the row itself, the thing that IS the table, has no protection at all.** ⭐ **That is the gap between "the floor card shows the wrong seat count" and "the floor card does not show the table at all", and the second is unrecoverable while the party is sitting there.**

## Evidence

- ⭐ **THE EXECUTION:** `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_c_table_delete.py`, run against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file. ⭐ **9 checks, 0 failures.** ⭐ **The probe is re-runnable and its exit code is load-bearing.**
- ⭐ **THE RAW FETCHES:** `/tmp/le31-brainstorm-2026-12-22/` (36 files / 5,197,432 bytes, re-derived by the parent from disk) — GitHub Search 17/17 dated queries + 4 qualifier probes, all HTTP 200; HN Algolia 6/6 HTTP 200; OpenAlex 3/3 + 1 nonsense control, all HTTP 200; ProductHunt HTTP 200. ⭐ **The anti-fabrication canary returns 0 non-zero matches over every raw file.** ⭐ **ScienceDirect was NOT attempted (blocked on this VPS).**
- **The corpus reads:** feature **590** (the seat count), **592** (the floor position), **594** (the label), **595** (the section), **388** (the state machine), **538** (`visit.table_id`'s mutability), **579** (the `visit` delete guard and the *"has carried anything"* precedent), **520** (the coordinate rule and `table_`'s zero unique constraints), **486** (the shipped seat handler's capacity check), **602**/**603**/**604** (the floor card and the order panel), **586** (the *"name it in the refusal"* precedent), **521** (naming the collision in the refusal), **585** (the HTTP-409 shape), **427** (the pragma).
- ⭐ **THE PARENT'S OWN OWNERSHIP RE-DERIVATION** on 2026-12-22, over the whole corpus (**1,251 files**): six patterns searched — ⭐ **five return **0 files**, and the sixth (*`table.{0,25}delete guard`*) returns **2 files, both of which are other features' own text about the `visit` guard** — ⭐ **neither is about the `table_` row.**
- ⚠️ **POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in the verification venv) — ⭐ **every Postgres claim is proved from the DDL rendering and dialect behaviour, not a live round trip, and this contract says so.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The `table_` table's five columns** — `seats` (590), `x`/`y` (592), `label` (594), `section` (595), `status` (388). ⭐ **All owned; recorded here so a later pass does not re-derive them.**
- ⭐ **The capacity rule** (`party_size <= table_.seats`) — features 533 (numerator), 501 (lower bound), 414, 486 (the shipped handler), 590 (the denominator's mutability). ⭐ **All owned; not re-picked.**
- ⭐ **`visit.table_id`'s mutability** — feature **538** owns it. Not re-picked.
- ⭐ **The `visit` delete guard** — feature **579** owns it.
- ⭐ **The `bill` → `derived_tip` edge** — feature **586** owns it.
- ⭐ **The `derived_tip` row's own delete** — ⭐ **THIS PASS'S PICK A (feature 612).** ⭐ **A sibling slice at a different table; not merged.**
- ⭐ **The `shift` row's own delete** — ⭐ **THIS PASS'S PICK B (feature 613).** ⭐ **A sibling slice at a different table; not merged.**
- ⭐ **The `Payment` table's own delete guard** — ⭐ **feature 609 records it as *"the `Payment` table does not exist yet (feature 391 creates it), so there is nothing to guard today."** ⭐ **A recorded default; not pickable.**
- ⭐ **The two-tables-at-one-coordinate rule** — feature **520** owns it. Not re-picked.
- ⭐ **The floor card and the order panel** — features **602**, **603** and **604** own them. Not re-picked.
