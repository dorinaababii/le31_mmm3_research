# Feature 590 — The table's seat count can be rewritten after the party is seated: `table_.seats` is the denominator of the capacity rule, and nobody owns its mutability

> **Slug:** `le31-the-table-s-seat-count-can-be-rewritten-after-the-party-is-seated`  ·  **HANDOFF:** `specs/le31-the-table-s-seat-count-can-be-rewritten-after-the-party-is-seated-HANDOFF.md`
>
> **Pick A of Daily Brainstorm 2026-12-13.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-13 by the parent.**
>
> `backend/app/models.py`, `class Table`, verbatim (lines 64–72):
>
> ```python
> class Table(SQLModel, table=True):
>     __tablename__ = "table_"  # 'table' is a SQL reserved word
>
>     id: int | None = Field(default=None, primary_key=True)
>     label: str
>     section: str = "main"
>     seats: int = 4
>     x: int = 0        # for floor map coords
>     y: int = 0
> ```
>
> **⭐ THE FINDING, AS OBSERVED BY EXECUTION ON 2026-12-13** (parent-run probes, `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_seats.py` and `probe_two_three.py`, against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file; one connection per phase, every write committed explicitly):
>
> ```
> === P1: Table.seats rewritten after a party is seated ===
>   seeded: table id=1 seats=4 ; visit id=1 party_size=4
>   B1  table_.seats BEFORE                    = 4
>   B1  UPDATE table_ SET seats=40              -> ACCEPTED
>   B1  table_.seats AFTER                     = 40
>   B3  UPDATE table_ SET seats=1  (below party_size=4) -> ACCEPTED  seats=1
>   B4  UPDATE table_ SET seats=-3               -> ACCEPTED  seats=-3
>   B5  live DDL for table_:
>        CREATE TABLE table_ (
>          id INTEGER NOT NULL,
>          label VARCHAR NOT NULL,
>          section VARCHAR NOT NULL,
>          seats INTEGER NOT NULL,
>          x INTEGER NOT NULL,
>          y INTEGER NOT NULL,
>          PRIMARY KEY (id)
>        )
>   B5  CHECK constraints on table_             = 0
>   B6  tables in the database                  = 10
>   B6  CHECK constraints across all tables     = 0
>   B8  plain SELECT id,label,seats FROM table_ -> [(1, 'T1', -3)]
>   B8  cross-check: SUM(seats) over 1 row(s) = -3
>
> === P2: shrink Table.seats below a SEATED party (the violation direction) ===
>   seeded table id=1 seats=4 ; visit id=1 party_size=4 (a party of 4 seated)
>   C1  BEFORE: table_.seats=4  visit.party_size=4  -> rule (party<=seats): HOLDS
>   C2  UPDATE table_ SET seats=1                 -> ACCEPTED
>   C2  AFTER : table_.seats=1  visit.party_size=4  -> rule (party<=seats): *** VIOLATED ***
>   C2  a party of 4 is seated at a 1-seat table
>   C3  plain SELECT id,label,seats FROM table_  -> [(1, 'T1', 1)]
>   C3  cross-check SUM(seats) over 1 row(s)   -> 1
>   C3  cross-check MAX(seats) over 1 row(s)   -> 1
>   C4  visits whose party EXCEEDS its table's seats -> [(1, 4, 1)]
>   C4  count = 1
> ```
>
> **⭐ THE CAPACITY RULE HAS A NUMERATOR AND A DENOMINATOR, AND ONLY THE NUMERATOR IS PROTECTED.** Feature **533** (filed 2026-11-26) owns the mutability of `visit.party_size` — the **numerator**. Feature **414** owns the comparison. Feature **501** owns the lower bound. Feature **486** owns the browser-side guard. **No feature owns the mutability of `table_.seats` — the denominator.**
>
> ⭐ **THE CONSEQUENCE IS EXECUTED, NOT ASSERTED: a party of four is seated at a one-seat table, and the database reports it as a violation** (`C4`: one visit whose party exceeds its table's seats). **The rule was satisfied at the moment of seating and was evaporated by a stored value.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for the demand (no shipped code writes a `Table` today — `backend/app/routers/` holds only `__init__.py` and `tables.py` — so the defect is **latent, not corrupting**).

## Goal

Make the **seat count on a table row** mean one thing: *a table's capacity cannot be quietly replaced while a party sits at it, and the capacity rule holds on the stored value, not only on entry.*

Concretely, four outcomes:

1. **A table's seat count is written once, at creation.** A later write is **refused**, or — if the owner wants a table re-plated mid-service — **recorded** as an event, with the old value recoverable. ⭐ **The choice is the owner's; this contract states both branches and requires one to be picked and recorded.**
2. **The capacity rule holds on the stored value.** ⭐ **This is the outcome that feature 533 established for the numerator: *"the rule holds on entry and evaporates on the stored value."* This slice establishes the same for the denominator.**
3. **The lower bound survives.** ⭐ **Feature 501's `CHECK (seats >= 1)` must still hold — and a rewrite to `seats = -3` (executed, `B4`) must be refused once 501 lands.**
4. **The rule is written down**, in one place, so the next implementer does not have to infer it.

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, P0 row 42 — seat a party):

> | **P0** | Waiter can seat a party at a table; party size is **recorded** and **checked against the table's capacity**. | ...

⭐ **THE CHARTER'S OWN WORD IS *"checked against the table's capacity"* — a check that is not re-run when the capacity changes is a check that no longer describes the data.** ⭐ **And the charter says the party size is *recorded*; a capacity that is rewritten without a record is the same defect on the other end of the comparison.**

## Scope

**In scope (v1):**

- **A write-path guard on `Table.seats`** — once a table row exists and is in use, a change to `seats` is **refused**, unless it carries an event.
- **A recorded seat-count change** (if the owner picks the event branch): the table, the old seat count, the new seat count, the actor (`by_user_id`) and the time. ⭐ **The mechanism is a new append-only table, mirroring feature **533**'s visit-composition change event and feature **532**'s bill-money change event — the corpus's established mechanism for this shape.**
- **The interaction with feature 501's lower bound**, stated explicitly: the constraint `CHECK (seats >= 1)` and the mutability rule must agree, and a `seats = -3` write must be refused **for both reasons** once both land.
- **The interaction with feature 414's capacity comparison**, stated explicitly: 414 compares `party_size` against `seats` *at the seating write site*. ⭐ **This slice does not re-implement that comparison; it makes the comparison it reads stable.**
- **The interaction with feature 486's browser-side guard**, stated explicitly: 486 compares against the table's `seats` in the shipped screen. ⭐ **A guard that reads a value nobody can change is a guard that cannot be evaded — which is what makes it worth having.**
- **A regression test** that fails on today's schema and passes on the fixed one, asserting:
  - a seat-count write on a table with a seated visit is **refused** (or produces an event, per the recorded choice);
  - a seat-count write on a table with **no** visit is **accepted** (⭐ **the table can still be re-plated before it is used**);
  - a write of `seats = -3` is **refused**;
  - after the fix, **no visit's party exceeds its table's seat count** — ⭐ **the property `C4` measured, asserted as an invariant rather than a report of a bad row.**

## Out of scope

- **The capacity comparison itself** (`party_size` vs `Table.seats`). ⭐ **Feature 414** owns it at the seating write site; feature **486** owns it in the shipped screen. ⭐ **This slice changes no comparison and adds no comparison** — it makes the value one comparison reads stable.
- **The lower bound on `Table.seats`.** ⭐ **Feature 501** owns `CHECK (seats >= 1)`. ⭐ **This slice must not write that constraint; it must agree with it and must state the ordering** (see *Dependencies*).
- **`visit.party_size`'s mutability.** ⭐ **Feature 533** — filed, `build`. ⭐ **That is the numerator. The two must not be merged: one slice per column, two owners, both saying so.**
- **The `Table.seats` default of `4`.** ⭐ **Feature 414** says explicitly: *"Changing the default is an owner decision about the restaurant's floor plan, not a code decision. This feature only makes the column **mean** something."* ⭐ **The default is untouched.**
- **The upper bound on `Table.seats`.** Whether 4 is right for a 4-top is an owner decision (414's Open Question 2: *"Is `Table.seats` a hard limit or a guideline?"*). **Not decided here.**
- **`Table.label`'s uniqueness.** ⭐ **Feature 455** — filed, `build`.
- **`Table.section`'s spelling rule.** ⭐ **Feature 460** — filed, `build`.
- **`Table.(x, y)`'s uniqueness.** ⭐ **Feature 520** — filed, `build`. ⭐ **520's own *Out of scope* says verbatim: *"Any change to `Table.label`, `Table.section`, `Table.seats`, `Table.status`, or any other table."* — so 520 does not own this column either.**
- **The table state machine, the status column, the seat idempotency, the release path.** ⭐ **Feature 388** — filed.
- **The "one party per table" model and divisible tables.** 414's Open Question 3. **Not touched.**
- **The peak-count / party-growth question.** ⭐ **Feature 416** — filed as `defer`, and it stays parked. ⭐ **This slice is not about *how many* people may join; it is about the fact that *if* the capacity changes, the change is recorded.**
- **Any change to `PROJECT_CHARTER.md`** — the charter is the owner's document.

## Description

### What LE31 does today

`backend/app/models.py`, `class Table` (verbatim, lines 64–72):

```python
class Table(SQLModel, table=True):
    __tablename__ = "table_"  # 'table' is a SQL reserved word

    id: int | None = Field(default=None, primary_key=True)
    label: str
    section: str = "main"
    seats: int = 4
    x: int = 0        # for floor map coords
    y: int = 0
```

**Four rules in the corpus read this column, and not one of them owns it:**

| rule | owner | what it reads `seats` for |
|---|---|---|
| the capacity comparison at the seating write site | **414** | *does this party fit?* |
| the browser-side capacity guard | **486** | *does this party fit, before the waiter types?* |
| the lower bound `CHECK (seats >= 1)` | **501** | *is this a legal seat count?* |
| the capacity comparison after the seat | **533** (numerator only) | *did the party still fit?* |

⭐ **AND THE SHIPPED SCREEN PRINTS THE VALUE.** `index.html`, `renderFloor()` (verbatim):

```js
<div class="label">${t.label} <span style="color:var(--fg-muted);font-weight:400;font-size:12px;">· ${t.seats} seats</span></div>
```

⭐ **The waiter reads the seat count on the floor card, and that number is the one feature 486's guard compares against — and it is the one number nobody may not quietly replace.**

### Why the corpus's own words make this the right shape

⭐ **Feature 533** wrote the general form of this defect, verbatim:

> *"**Feature 414's rule was satisfied at the moment of seating and is now silently violated afterwards.** 414 compares `party_size` against `Table.seats` *at the seating write site* — **that comparison is the whole of 414's mechanism**, and it does not re-run when the stored value changes. **The rule holds on entry and evaporates on the stored value.**"*

⭐ **533 fixed that for the numerator. The denominator was left.** ⭐ **A comparison has two inputs; the corpus protected one.**

### Why this is not feature 533 again

⭐ **533's own *Scope*, verbatim:** *"Once a visit is open (`closed_at IS NULL`), the composition columns — `party_size`, `adults`, `children` — are **written once** at the seat."* ⭐ **The capacity is a property of the **table**, not of the visit.** ⭐ **A table outlives its visit; a table may be re-plated between parties; and — the defect — a table may be re-plated *during* a party.** ⭐ **Different table, different lifecycle, different owner.**

### The layer lens, applied

⭐ **The rule *\"the party fits the table\"* exists at three layers, and the corpus has protected the party-side of two of them and the table-side of none:**

| layer | the rule | owned? |
|---|---|---|
| the database | `visit.party_size <= table_.seats` | ⭐ **no feature owns the *denominator's* mutability** |
| the API | the seating write site compares the two | **414** |
| the browser | the seat form compares the two | **486** |

⭐ **The rule exists in all three places, and the value that makes it true can be changed underneath all three.**

## Data model

**Two options. Both satisfy the Goal. The implementer picks one and records the choice in the commit message** — ⭐ **the owner decides whether a restaurant re-plates a table during service.**

### Option (a) — refuse the write (recommended, smallest)

⭐ **No new table. A guard in the write path**, mirroring feature 533's rule but against the table:

```python
# backend/app/services/table_service.py  (new; the write path does not exist today)
def assert_seats_not_rewritten_in_use(table_id: int, new_seats: int) -> None:
    """Refuse a seat-count change while a party sits at the table."""
    in_use = db.exec(
        select(Visit.id).where(Visit.table_id == table_id, Visit.closed_at.is_(None))
    ).first()
    if in_use is not None and new_seats != current_seats:
        raise Refused("a table with an open visit cannot change its seat count")
```

⭐ **The same `Visit.closed_at IS NULL` predicate feature 533 uses** — so the two slices agree on what *"in use"* means, and each says so.

### Option (b) — record the change

⭐ **A new append-only table**, mirroring feature **533**'s `VisitCompositionChange` and feature **532**'s bill-money change event:

```python
class TableSeatCountChange(SQLModel, table=True):
    __tablename__ = "table_seat_count_change"

    id: int | None = Field(default=None, primary_key=True)
    table_id: int = Field(foreign_key="table_.id", index=True)
    old_seats: int
    new_seats: int
    by_user_id: int | None = Field(foreign_key="app_user.id")
    at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
```

⭐ **And a `CHECK (new_seats >= old_seats)`** — ⭐ **a table may get *bigger* mid-service (two tops pushed together); it may not get smaller under a seated party.** ⭐ **That direction is not a style choice: it is the direction that breaks the capacity rule (`C2`, `C4`).**

⭐ **Option (b) costs more and buys one thing option (a) does not: the old seat count stays recoverable, so the bill's own arithmetic can be re-explained later.** ⭐ **The corpus's own precedent for choosing between these is feature 523** (a price-change *record* rather than a refusal) and feature 533 (a *refusal with an event*). ⭐ **Either is defensible; the owner decides.**

## Implementation steps

1. **Read first** — `features/414-…`, `features/486-…`, `features/501-…`, `features/533-…`, `features/388-…`, `features/455-…`, `features/460-…`, `features/520-…`, `features/388-…`. ⭐ **Five of them touch this column; three of them explicitly disclaim it.**
2. **Decide the branch** — (a) refuse, or (b) record. ⭐ **Write the decision into this contract's *Open questions* section and into the commit message.** ⭐ **Do not implement both.**
3. **Implement the guard** at the single write path. ⭐ **There is no `Table` write path today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`) — ⭐ **so this slice's guard lands as a service helper plus the check constraint of option (b), and the helper is called from the route that will eventually create or re-plate a table.** ⭐ **The implementer must state where the guard will be called when that route lands, and must not create the route.**
4. **Add the constraint** (option (b) only): `CHECK (new_seats >= old_seats)` on the new table, and the `CHECK (seats >= 1)` interaction with feature 501 — ⭐ **501 owns that constraint; this slice must not write it, and must assert it survives.**
5. **Add the regression test** — the four assertions in *Scope*. ⭐ **The third assertion must fail on today's schema** (a `seats = -3` write is ACCEPTED today — `B4`) **and pass after 501 lands** — ⭐ **so the ordering matters; see *Dependencies*.**
6. **Add the invariant assertion** — ⭐ **after the fix, no visit's party may exceed its table's seat count.** ⭐ **This is the property `C4` measured as a *count of bad rows*; after the fix it is asserted as a *property*.**
7. **Add a forward-pointer line** in `features/533-*.md` recording that this contract owns the denominator — ⭐ **533 must not be rewritten; the pointer is appended.** ⭐ **The same pointer goes in `features/501-*.md`** (the lower bound's sibling) and in `features/414-*.md` (the comparison's input).
8. **Run the probe** `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_seats.py` and `probe_two_three.py` against the fixed schema — ⭐ **the `C4` count must be 0 and the `B4` write must be REFUSED.**
9. **Update `INDEX.md`** (both files) with the row.

## Telegram interaction

⭐ **None.** The kitchen bot (`backend/app/bot/cook_bot.py`) and the waiter screen are **not** touched by this slice. ⭐ **The floor card's `· ${t.seats} seats` rendering stays exactly as it is** — ⭐ **the value it prints becomes stable, which is the point.**

## Dependencies

| feature | relationship | ordering |
|---|---|---|
| **414** (`party_size` vs `Table.seats`) | ⭐ **Reads this column.** 414 compares at the seating write site. | ⭐ **Must land first, or in the same PR.** 414 does not change the *meaning* of `seats`, so it does not conflict — but 414's comparison is meaningless against a value that can change under it. |
| **486** (the browser-side capacity guard) | ⭐ **Reads this column.** 486 compares against `t.seats` in the shipped screen. | ⭐ **Must land first, or in the same PR.** ⭐ **486's guard becomes *load-bearing* only once the value is stable.** |
| **501** (`CHECK (seats >= 1)`) | ⭐ **Owns the lower bound on this column.** 501's constraint and this slice's mutability rule must agree. | ⭐ **Must land first, or in the same PR.** ⭐ **501 adds the bound; this slice adds the mutability. The regression test's third assertion (`seats = -3` refused) passes only after 501 lands — so the test must be written to assert today's ACCEPTED behaviour as the failing case, and to state which feature closes it.** |
| **533** (`visit.party_size` mutability) | ⭐ **The sibling on the numerator.** 533 owns the party side. | **Independent.** ⭐ **Both may land in the same PR; they must not be merged and each must name the other.** |
| **388** (the table state machine) | Owns `Table.status`, the seat idempotency, the release path. | Read, not changed. |
| **455 / 460 / 520** | Own `Table.label` / `Table.section` / `Table.(x,y)`. ⭐ **520's own *Out of scope* explicitly disclaims `Table.seats`.** | Read, not changed. ⭐ **Three slices on one table, three columns, three owners.** |
| **416** (peak party count) | `defer`, and it stays parked. | Not revived. |

## Open questions

1. **Refuse, or record?** ⭐ **The corpus has no answer and the owner does.** ⭐ **Recommendation: option (a), refuse — the table can be re-plated before anyone sits at it, and a re-plate mid-service is a rare event that an owner should not perform by accident.** ⭐ **Recorded default: option (a).**
2. **Should the refusal be permanent, or should the event branch be added later?** ⭐ **Recorded default: permanent for v1.** ⭐ **A later pass may add the event table on top; it must not re-open this slice.**
3. **May a table's seat count change *between* parties?** ⭐ **Recommendation: yes — a table with no open visit may be re-plated freely.** ⭐ **Recorded default: yes.** ⭐ **The guard is scoped to a table with an **open** visit, exactly as 533 scopes its guard to an open visit.**
4. **Which direction is legal when it is allowed at all?** ⭐ **Recorded default: only upward, and only with no open visit.** ⭐ **A downward change under a seated party is the executed defect (`C2`, `C4`).**
5. **Should a *closed* visit's party still be protected?** ⭐ **A closed visit's bill is already written; changing the table's seats afterwards cannot corrupt it.** ⭐ **Recorded default: no — only an open visit protects the value.** ⭐ **This is why the guard's predicate is `closed_at IS NULL`.**
6. **Does the shipped floor card need to show the *old* seat count?** ⭐ **No.** ⭐ **The floor card shows the current value; once the value is stable, the card is right.**

## Why this matters

**A restaurant's capacity is the promise it makes to a guest.** ⭐ **A guest booked a table for four. LE31's floor plan says that table seats four. The party is seated — and then the number the floor plan printed changes, with no record, and the database now reports that four people are sitting at a one-seat table.**

⭐ **This is not a theoretical concern in the corpus's own terms.** ⭐ **Feature 584** found that *"every layer of LE31 accepts"* a party of two with seven children — ⭐ **that slice added the rule at the database, the API *and* the browser, precisely because a rule that lives at one layer is a rule the other layers do not have.** ⭐ **This slice is the same work on the other end of the comparison: the capacity rule lives at the database, the API and the browser, and the value that makes it true had no owner at any of them.**

⭐ **And the corpus has already paid for the discovery of this shape once.** ⭐ **Feature 533's own *Why this matters* says it: *"the denominator of the business's two most important ratios"* — for `party_size`. ⭐ **The denominator of the capacity rule is `seats`, and it was the half that was left.**

## Evidence

- ⭐ **Executed 2026-12-13 by the parent** against LE31's real schema (`SQLModel.metadata.create_all` on a throwaway SQLite file built from `backend/app/models.py`; SQLModel 0.0.48 / SQLAlchemy 2.1.6; one connection per phase; every write committed explicitly; every aggregate cross-checked against a plain `SELECT` of the rows it aggregates).
- ⭐ **The probe is re-runnable**: `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_seats.py` and `probe_two_three.py`.
- ⭐ **Ownership measured by the parent over the whole corpus** on 2026-12-13:
  - the sweep for `table_`/`seats` + a mutation term returns **19 features**, of which the ones that discuss mutability at all are **414, 423, 486, 501, 520 and 533** — ⭐ **and each of the six owns a *different* question: the comparison (414), the composition (423), the browser guard (486), the lower bound (501), the coordinate uniqueness (520) and the *numerator*'s mutability (533).**
  - ⭐ **A separate sweep over every column of every table in `models.py` — 61 columns across 10 tables — found **no** column with zero mutability coverage *except* by the table name on the same line; `table_.seats` is the one column whose mutability nobody names.**
  - ⭐ **A title/goal sweep over every feature mentioning `seats` found **no** feature whose Title or Goal claims `Table.seats`'s mutability.** ⭐ **Feature 533's title says *"A seated visit's **party size** can be rewritten"* — the numerator. Feature 538's title says *"A seated visit's **table** can be rewritten"* — `visit.table_id`, the *link*, not the capacity.**
- ⭐ **The corpus's own queue is consistent with this being a distinct slice:** features **587 / 588 / 589** (the 2026-12-12 pass) each filed a *different* column's mutability and each recorded the *other* columns as *"Adjacent work (recorded, NOT picked)"* — ⭐ **`table_.seats` appears in **533**'s *Out of scope* as *"The capacity comparison (`party_size` vs `Table.seats`). That is **feature 414**"*, ⭐ **which names the comparison and not this column.**
- ⭐ **Demand: unevidenced, and stated as such.** No shipped code writes a `Table` today. **The defect is real and machine-checkable; the frequency of a seat-count rewrite is not evidenced.**

## Adjacent work (recorded, NOT picked)

- ⭐ **`visit.party_size`'s mutability** — feature **533**, filed, `build`. ⭐ **The numerator of the same comparison. Owned; not re-picked.**
- ⭐ **The capacity comparison itself** — feature **414**, filed, `build`.
- ⭐ **The browser-side capacity guard** — feature **486**, filed, `build`.
- ⭐ **`Table.seats`' lower bound** — feature **501**, filed, `build`.
- ⭐ **`Table.label`'s uniqueness** — feature **455**, filed, `build`.
- ⭐ **`Table.section`'s spelling rule** — feature **460**, filed, `build`.
- ⭐ **`Table.(x, y)`'s uniqueness** — feature **520**, filed, `build`.
- ⭐ **`Table.status` and the seat idempotency** — feature **388**, filed, `build`.
- ⭐ **The peak party count** — feature **416**, filed as `defer`. ⭐ **Parked; not revived.**
- ⭐ **The party-composition comparison** (`party_size` vs `adults + children`) — feature **423**, filed.
- ⭐ **The composition mutability** — feature **533**, filed.
- ⭐ **`children <= adults`** — feature **584**, filed.
- ⭐ **The shipped seat form's `min`/`max` attributes** — feature **466**, filed.
- ⭐ **The `Table.seats` upper bound** — 414's Open Question 2. ⭐ **An owner decision, recorded here and not decided.**
- ⭐ **The `Table.seats` default of `4`** — an owner decision (414's own words). ⭐ **Untouched.**
- ⭐ **The "one party per table" model and divisible tables** — 414's Open Question 3. ⭐ **Recorded here and not decided.**
- ⭐ **The `order_item`'s own capacity context** — feature **440** ("`order_item` has no seat partition"). ⭐ **A different table and a different question; cited, not re-picked.**
