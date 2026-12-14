# Feature 592 — A table's floor-map position can be rewritten after the table is placed: `table_.x` and `table_.y` are the pair the floor map is made of, and nobody owns their mutability

> **Slug:** `le31-a-table-s-floor-map-position-can-be-rewritten-after-the-table-is-placed`  ·  **HANDOFF:** `specs/le31-a-table-s-floor-map-position-can-be-rewritten-after-the-table-is-placed-HANDOFF.md`
>
> **Pick A of Daily Research 2026-12-14.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-14 by the parent.**
>
> `backend/app/models.py`, `class Table`, verbatim (lines 61–68):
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
> **⭐ THE FINDING, AS OBSERVED BY EXECUTION ON 2026-12-14** (parent-run probe, `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK A`, against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file):
>
> ```
>   seed: [(1, 'T1', 3, 7), (2, 'T2', 9, 9)]
>
>   A1: UPDATE table_ SET x=40, y=40 WHERE id=1   (the table is dragged)
>       -> ACCEPTED (rowcount=1)
>       now: [(1, 'T1', 40, 40), (2, 'T2', 9, 9)]
>
>   A2: UPDATE table_ SET x=3, y=7 WHERE id=2   (a second table onto T1's ORIGINAL point)
>       -> ACCEPTED (rowcount=1)
>       now: [(1, 'T1', 40, 40), (2, 'T2', 3, 7)]
>
>   A3: UPDATE table_ SET x=40, y=40 WHERE id=2   (T2 moves onto T1's NEW point)
>       -> ACCEPTED (rowcount=1)
>       now: [(1, 'T1', 40, 40), (2, 'T2', 40, 40)]
>
>   CONSEQUENCE: two tables at one coordinate -> [(40, 40, 2)]
>       <-- the state feature 520 exists to forbid, manufactured by the schema itself
>
>   CONTROL (a constraint that DOES bite on this same table):
>       INSERT a duplicate PRIMARY KEY id -> REJECTED (IntegrityError: (sqlite3.IntegrityError) UNIQUE constraint failed: table_.id)
>       => the harness reports rejections faithfully; table_ enforces NOTHING about x/y.
>       tables created: ['app_user', 'batch', 'bill', 'derived_tip', 'menu_item', 'order_item', 'shift', 'stock_entry', 'table_', 'visit']
> ```
>
> ⭐ **THE SHARP END: A1–A3 MANUFACTURE THE EXACT STATE FEATURE 520 EXISTS TO FORBID, USING ONLY THE SCHEMA'S OWN WRITE PATH.** When 520's `UniqueConstraint` lands it will **fail at UPDATE time on data LE31's own schema created** — so 520's constraint is not merely incomplete, it is **positively dangerous until this slice lands.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for the demand — no shipped code writes a `Table` today (`backend/app/routers/` holds only `__init__.py` and `tables.py`, and `tables.py` has **no create or update route for a table**), so the defect is **latent, not corrupting**.

## Goal

Make the floor map's **position** mean one thing: *a table's place on the floor is a fact, and the fact is not replaced in silence.*

Concretely, three outcomes:

1. **A table's coordinates are not silently replaced.** ⭐ **Either the move is refused, or the move is recorded** — and the implementer picks one branch and records the choice in the commit message. ⭐ **The branch is the owner's; this contract states both.**
2. **The position a table was laid out at stays recoverable.** ⭐ **If a table is moved, the position it was drawn at is still knowable** — because the floor map the owner drew is itself a record of what the restaurant looked like.
3. **The rule is written down, in one place.** ⭐ **And it does not collide with feature 520's uniqueness rule** — 520 owns *"two tables cannot share a coordinate"*, **this slice owns *"a table's coordinate does not change without a record"*.** ⭐ **Those are two different sentences about the same pair of columns.**

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, P0 row 42 — the waiter can seat a party at any free table):

> | **P0** | Waiter can seat a party at any free table and capture `party_size`, `adults`, `children`. | `POST /api/tables/{id}/seat` works; UI shows table card turning yellow. |

⭐ **AND THE CHART'S OWN DATA MODEL MAKES THE COORDINATE A FACT.** ⭐ Feature **01** (`features/01-table-management.md`) defines the table with its floor position, and the shipped router returns it on every table — `backend/app/routers/tables.py:22-26`, verbatim:

```python
            "label": t.label,
            "section": t.section,
            "seats": t.seats,
            "x": t.x,
            "y": t.y,
```

⭐ **THE POSITION IS SERVED ON EVERY TABLE, ON EVERY LOAD.** ⭐ It is not a decorative column — it is the second half of the floor map's identity.

## Scope

**In scope (v1):**

- **A guard on `table_.x` and `table_.y`** — a move that changes a table's coordinate pair is **refused** (or **recorded**, per the chosen branch) once the table **exists**.
- ⭐ **The interaction with feature 520's uniqueness rule, stated explicitly: 520 owns the *collision*; this slice owns the *move*.** ⭐ **Both rules apply to the same `UPDATE` statement, and the implementer must make them agree** — a move into an occupied coordinate is refused by 520's rule; a move into a free coordinate is governed by this slice.
- ⭐ **The interaction with feature 24, stated explicitly: 24 forbids a drag-editor for layout authoring** (*"Drag-and-drop table **editor** (admin-only layout authoring) — explicitly forbidden by charter §3.2"*, `features/24-visual-table-layout-v2.md:24-25`). ⭐ **This slice must NOT build an editor, and must not treat "admin-only" as an enforcement mechanism** — ⭐ **there is no admin role, no auth, and no write path that distinguishes an owner from anyone else.**
- **A regression test** that fails on today's schema and passes on the fixed one, asserting:
  - a coordinate change on an existing table is **refused** (or produces a record, per the branch);
  - ⭐ **a table that has never been placed (both coordinates still at the schema default `0`, i.e. no layout has happened) may still be placed** — ⭐ **the first placement is not a move**;
  - ⭐ **an `UPDATE` that touches no coordinate is accepted** — ⭐ **this slice must not freeze the whole row**;
  - ⭐ **a move that would put two tables at one coordinate is refused by 520's rule**, and the implementer must state which rule fires first when 520 has not landed.

## Out of scope

- **`table_.x` / `table_.y` uniqueness** — ⭐ **feature 520 owns it.** ⭐ **This slice does not add a `UniqueConstraint`, a `CHECK`, or any collision rule.** ⭐ **It must not duplicate 520's work; it must be compatible with it.**
- **A `CHECK` constraint or `STRICT` tables** — feature **404** owns the first `CHECK` in the schema. ⭐ **A plain `CHECK` cannot express "unchanged since insert"** (it evaluates a row's own values and cannot compare against the row's previous value), so ⭐ **this slice's mechanism is a trigger, not a `CHECK`** — ⭐ **and if the implementer finds themselves weakening a `CHECK` to make it fit, they have chosen the wrong mechanism.** Feature **413** owns the trigger vocabulary.
- **`table_.section`** — feature **460** owns the area's *spelling*. ⭐ **The area's *mutability* is unowned and is deliberately NOT taken here** — ⭐ **it is recorded in the daily report's *Adjacent evidence* so the next pass does not re-probe it.** ⭐ **One table, one slice, one pair of columns.**
- **`table_.label`** — ⭐ **feature 594 of the same pass owns the label's rewrite.** ⭐ **Not merged.**
- **`table_.seats`** — feature **590** owns the seat count's mutability.
- **`table_.status`** — feature **388** owns the status column and the double-seating guard.
- **`visit.table_id`** — feature **538** owns which table a party is seated at. ⭐ **That is a different question: *which table is the party at* is not *where the table is*.**
- **A drag-and-drop floor-plan editor** — ⭐ **feature 24 explicitly forbids it.** ⭐ **This slice adds a guard, not an authoring surface.**
- **A floor-grid layout, a table-arrangement feature, or a `Table` CRUD route** — ⭐ **there is no route that creates a table today, and this slice must not create one.**
- **Alembic / schema evolution** — feature **446** owns that. ⭐ **This slice adds no column, so it does not need 446** — ⭐ **unless the implementer chooses a `CHECK`, in which case 446 becomes a dependency.**
- **A general "the row is immutable" rule** — ⭐ **feature 574 (`bill.closed_by`) and the sibling slices own their own columns' guards. This slice owns two columns and nothing else.**

## Description

**The defect, as observed.** ⭐ **`table_.x` and `table_.y` are two bare `INTEGER NOT NULL DEFAULT 0` columns with no constraint of any kind.** ⭐ The parent's DDL census reads **0 `CHECK` occurrences on all ten tables**, and `PRAGMA index_list(table_)` returns **`[]`** — **there is no index on `x`, no index on `y`, and no composite index on the pair.** ⭐ The 2026-12-06 pass already measured this for `table_` as a whole: *"**`table_` carries **zero** `UniqueConstraint`s and **zero** `CheckConstraint`s**"* (feature 520's Goal).

**Why it matters that the move is unguarded, and not merely the collision.** ⭐ **A collision is a *state*; a move is an *event*.** ⭐ Feature 520 forbids the state *"two tables cannot share a coordinate"*. ⭐ **Nothing forbids the event *"a table that was at (3,7) is now at (40,40), and there is no record that it moved"* — and that event is the one that loses information.** ⭐ If the owner lays out a 14-table floor over a week of service, moves a few tables around, and the layout is later changed to reflect a different arrangement, **the map LE31 holds is the latest arrangement and nothing else** — there is no way to ask what the floor looked like when a particular party's bill was rung up.

⭐ **AND THE CONSEQUENCE IS ALREADY VISIBLE IN THE SHIPPED CODE.** ⭐ The served payload (`tables.py:22-26`) puts `x` and `y` in every table's JSON, and ⭐ **the current `index.html` mock-up does not read them** — `renderFloor()` iterates `MOCK_TABLES`, groups by `section`, and never touches `t.x` or `t.y`. ⭐ **So today the coordinates are served and consumed by nothing.** ⭐ **That is precisely why the demand is LOW, and this contract states it rather than pretending a waiter is being misdirected today.**

⭐ **THE OTHER HONEST FACT: FEATURE 24'S "ADMIN-ONLY" IS NOT ENFORCED BY ANYTHING.** ⭐ The corpus records the intent — *"Drag-and-drop table **editor** (admin-only layout authoring) — explicitly forbidden by charter §3.2"* — but ⭐ **LE31 has no role on `Table`, no auth on the tables router, and no write path at all.** ⭐ **"Admin-only" describes a UI that does not exist; it does not describe a rule the database enforces.** ⭐ **This slice does not build the editor — it makes the column honest about being a fact.**

⭐ **WHAT THE THIRD-PARTY CORPUS SAYS, AND WHY IT IS A CORROBORATION AND NOT A PICK.** ⭐ Across 25 directly-verified repositories in the 2026-12-14 window, ⭐ **not one ships a floor-plan authoring editor** — the highest-starred candidate (`opensourcepos/opensourcepos`, ★4,553, NOASSERTION) has **no floor plan at all**; the most feature-complete (`Raktim94/orderrestro`, ★332, AGPL-3.0) describes *"tables, kitchen display (KDS), reservations, inventory"* and says nothing about authoring a layout. ⭐ **A real POS treats its layout as owner-authored configuration, not as a value the system rewrites.** ⭐ **That is a corroboration of the *shape*; the pick is the *defect*, which is first-party and unowned.**

## Data model

**No new column. No new table, on the recommended branch.**

⭐ **Option (a) — refuse the move once the table is placed (recommended, smallest).**

⭐ **The "has it been placed?" test is the schema default**: a table that has never been laid out still has `x = 0` and `y = 0` (the `Field(default=0)` values). ⭐ **So the first placement is distinguishable from a move without any new state column** — ⭐ **and that is why this slice needs no schema change and no migration.**

```sql
-- The mechanism is a TRIGGER, not a CHECK.  A CHECK evaluates a row's own
-- values and cannot compare them against the row's previous value, so
-- "unchanged since insert" is not expressible as a CHECK.  Feature 413 owns
-- the trigger vocabulary this follows.
CREATE OR REPLACE FUNCTION le31_table_position_immutable() RETURNS trigger AS $$
BEGIN
    IF (NEW.x IS DISTINCT FROM OLD.x) OR (NEW.y IS DISTINCT FROM OLD.y) THEN
        IF NOT (OLD.x = 0 AND OLD.y = 0 AND NEW.x = 0 AND NEW.y = 0) THEN
            RAISE EXCEPTION 'a table''s floor position is a fact: moving a placed table is refused (LE31 charter §3.3 append-only discipline)'
                USING ERRCODE = 'integrity_constraint_violation';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER table_position_immutable
    BEFORE UPDATE ON table_
    FOR EACH ROW EXECUTE FUNCTION le31_table_position_immutable();
```

⭐ **Option (b) — record the move.**

⭐ **A new append-only table**, mirroring feature **523**'s price-change record and feature **533**'s visit-composition change event:

```python
class TablePositionChange(SQLModel, table=True):
    __tablename__ = "table_position_change"

    id: int | None = Field(default=None, primary_key=True)
    table_id: int = Field(foreign_key="table_.id", index=True)
    old_x: int
    old_y: int
    new_x: int
    new_y: int
    by_user_id: int | None = Field(foreign_key="app_user.id")
    at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
```

⭐ **And a `CHECK (NOT (old_x = new_x AND old_y = new_y))`** — ⭐ **a "move" that moves nothing is a noise row.**

⭐ **Option (b) costs more and buys what option (a) does not: the position the table was laid out at stays recoverable.** ⭐ **That is what makes the layout a *record* rather than a *setting*.** ⭐ **The corpus's precedent for this exact choice is feature 523 (record) against feature 533 (refuse with an event).**

⭐ **THE IMPLEMENTER MUST PICK ONE AND RECORD IT** in the commit message and in this contract's *Open questions*.

## Implementation steps

1. **Read first** — `features/520-…` (the coordinate's uniqueness), `features/460-…` (the area's spelling and its recorded invitation), `features/24-…` (the forbidden editor), `features/413-…` (the trigger vocabulary), `features/404-…` (the first `CHECK`), `features/446-…` (the migration path), `features/538-…` (which table a party is at), `features/574-…` and `features/572-…`/`573-…`/`575-…` (the sibling trigger slices).
2. **Decide the branch** — (a) refuse, or (b) record. ⭐ **Write the decision into this contract's *Open questions* and into the commit message.**
3. **Implement the guard** as a trigger (option (a)) or as a trigger plus the change table (option (b)). ⭐ **There is no `Table` write path today** — ⭐ **the trigger guards every write regardless of who issues it, which is the point: there is no route to hang the guard on, and the schema is the only place that sees every write.**
4. **⭐ ADD THE FIRST-PLACEMENT EXCEPTION, EXPLICITLY.** ⭐ **A table whose coordinates are still the schema default `(0, 0)` has never been placed; its first placement must be permitted.** ⭐ **The implementer must state this rule, not just the trigger.**
5. **⭐ ADD THE NO-OP EXCEPTION, EXPLICITLY.** ⭐ **An `UPDATE` that touches no coordinate must be accepted** — ⭐ **this slice guards two columns, not a row.**
6. **Add the regression test** — the four assertions in *Scope*, ⭐ **including the 520 interaction, which must be attributed to feature 520 and must be asserted only after 520 lands** (see *Dependencies*).
7. **Add forward-pointer lines** — in `features/520-*.md` (the value's owner) and in `features/460-*.md` (the pass that recorded the gap). ⭐ **Neither may be rewritten; the pointers are appended.**
8. **Run the probe** `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py` against the fixed schema, and confirm A1–A3 are now refused.
9. **Update `INDEX.md`** (both files) with the row.

## Telegram interaction

⭐ **None.** ⭐ **This slice adds no Telegram surface.** ⭐ The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and ⭐ **this slice touches no bot command, no notification, and no message.** ⭐ The cook bot does not read `table_.x` or `table_.y` today, and this slice does not change that.

## Dependencies

| feature | relationship | ordering |
|---|---|---|
| **520** (`table_.x` / `table_.y` uniqueness) | ⭐ **Owns the *collision*.** 520's Goal is *"Two tables cannot share a coordinate"*; its mechanism is a `UniqueConstraint`. ⭐ **This slice owns the *move*.** ⭐ **Both fire on the same `UPDATE`.** | ⭐ **Must land first, or in the same PR.** ⭐ **The interaction is load-bearing: without 520, a move into an occupied coordinate is *accepted* by this slice's rule and *accepted* by the schema — the two tables then share a point, and 520's later constraint will fail at UPDATE time on that data.** ⭐ **The regression test's collision assertion passes only after 520 lands — so the test must state which feature closes it.** |
| **460** (`table_.section` spelling) | ⭐ **The pass that recorded this gap as unowned** (*"it is not owned by any feature either … it is recorded here so a later pass can file it"*). | Read, not changed. ⭐ **460 owns the *area's spelling*; this slice owns the *position's mutability*. They are different columns and must not be merged.** |
| **24** (the visual floor plan) | ⭐ **Forbids a drag-editor** and describes the coordinates as server-side. | Read, not changed. ⭐ **This slice must not build an editor, and must not treat "admin-only" as enforcement.** |
| **413** (the trigger mechanism) | Owns the mechanism vocabulary. | ⭐ **Read before choosing the mechanism.** |
| **404** (the first `CHECK`) | Owns the `CHECK` family. | ⭐ **Read so the implementer does not attempt a `CHECK` that cannot express the rule and then weaken it.** |
| **446** (the migration path) | Owns schema evolution. | ⭐ **Needed only if the implementer adds a `CHECK`; this slice adds no column.** |
| **538** (`visit.table_id`) | Owns which table a party is seated at. | Read, not changed. ⭐ **A different question from where the table *is*.** |
| **590** (`table_.seats` mutability) | The sibling slice on the same table, one column over. | Independent. ⭐ **Two slices on one table, two columns, two owners.** |
| **594** (`table_.label` rewrite, same pass) | The other sibling slice on the same table. | Independent. ⭐ **Three slices across the corpus, one table, one column each — and they must not be merged.** |
| **427** (SQLite's unenforced FKs) | Owns the dev database's `PRAGMA foreign_keys` finding. | Read, not changed. ⭐ **This slice's trigger is a `BEFORE UPDATE` trigger and is not FK-dependent, but the implementer must remember the dev/prod difference when testing.** |

## Open questions

1. **⭐ WHICH BRANCH — refuse or record?** ⭐ **The implementer picks one and records it.** ⭐ **The deciding consideration, stated plainly: option (a) is smaller and cheaper; option (b) is the only one that makes the layout a *record* rather than a *setting*.** ⭐ **If the owner ever wants to know what the floor looked like last Tuesday, option (a) cannot answer and option (b) can.**
2. **⭐ IS "THE FIRST PLACEMENT IS NOT A MOVE" THE RIGHT TEST?** ⭐ **The contract proposes the schema default `(0, 0)` as the test for "never placed".** ⭐ **This is a shortcut with a known edge: a table legitimately placed at `(0, 0)` would be re-placeable.** ⭐ **The alternative — a new boolean or a `placed_at` column — is a schema change that pulls in feature 446.** ⭐ **The implementer must either accept the shortcut and say so, or take the column and own the dependency.**
3. **⭐ WHICH RULE FIRES FIRST WHEN 520 HAS NOT LANDED?** ⭐ **A move onto an occupied coordinate is refused by 520's rule and permitted by this slice's rule — so with 520 absent, the two rules disagree.** ⭐ **The implementer must state the answer and must not silently let the collision through.**
4. **⭐ IS "ADMIN-ONLY" A RULE OR A HOPE?** ⭐ **Feature 24 says the editor is admin-only; nothing enforces that.** ⭐ **This slice does not build an editor and does not add an admin role.** ⭐ **The question is recorded so the next pass does not assume a role model exists.**
5. **⭐ WHAT ABOUT THE COORDINATES THE UI DOES NOT RENDER?** ⭐ **The shipped `index.html` never reads `t.x` or `t.y`.** ⭐ **So the *operational* consequence today is a served-but-unused pair of columns plus a schema that will break 520's future constraint — not a waiter being misdirected.** ⭐ **The implementer must not claim a user-facing consequence that does not exist yet.**
6. **⭐ SHOULD THIS SLICE OWN THE COORDINATES' *PLACEMENT*, OR ONLY THEIR *MUTABILITY*?** ⭐ **A table that has never been placed has coordinates `(0, 0)` and sits on top of another table at `(0, 0)` — ⭐ **so the placement write is where a collision is *born*, and 520's rule will fire on it.** ⭐ **This slice guards the move; 520 guards the collision; the placement itself is the moment both apply.** ⭐ **Recorded so the two slices agree on the moment.**
7. **⚠️ POSTGRES WAS NOT EXERCISED.** ⭐ **The probe ran on SQLite (LE31's dev database per charter §3.1).** ⭐ **The defect is engine-independent — `table_` carries zero `CHECK` occurrences and no index on `x` or `y` — but the implementer must run the trigger against Postgres before shipping.**

## Why this matters

⭐ **The floor map is the one thing in LE31 that the owner *authored*.** ⭐ Everything else in the schema describes what the restaurant *is* — the dishes, the staff, the tables. ⭐ The coordinates describe what the owner *decided*, and a decision is a fact; ⭐ **a fact that can be replaced in silence is not a fact, it is a default that happens to be current.**

⭐ **And the specific harm is that 520's fix is currently unsafe.** ⭐ The probe's A1–A3 show the schema *manufacturing* a two-tables-at-one-coordinate state through its own ordinary write path. ⭐ **So when 520's `UniqueConstraint` lands, it will refuse a legitimate future move — on a database that already contains the collision.** ⭐ **This is not a theoretical ordering concern: it is the reason this slice should land first, and the reason the two features must ship in a known order.**

⭐ **The honest framing, which the corpus itself uses for the sibling column:** ⭐ **the schema permits a table's place on the floor to change with no record that it did.** ⭐ **That is not a crash, not a corruption, and not a money bug.** ⭐ **It is the quiet loss of the restaurant's own layout — the thing the owner spent an evening drawing, and the thing that makes "where is table 4?" answerable at all.**

⭐ **A reviewer who thinks this is low-value should read the A1–A3 output before deciding.** ⭐ **The defect's severity is not the point; the point is that the schema is one constraint away from a failure that will look like someone else's bug.**

## Evidence

**Proved by EXECUTION on 2026-12-14 by the parent** (not taken on the subagent's account). The re-runnable probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK A`, run against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**.

⭐ **The numbers quoted in this contract are reproduced from that run.** ⭐ **The daily report at `/opt/data/le31-daily-research-2026-12-14.md` carries the same output verbatim in its *Three feature picks* section.**

**Corroboration from LE31's own corpus, quoted verbatim:**

- `features/460-…:73`: *"**`Table.x` / `Table.y` uniqueness.** The floor-map coordinates are **also unconstrained** — two tables may sit at the same `(x, y)` (executed: `SELECT COUNT(*) FROM table_ WHERE x=3 AND y=7` → **2**). **That is a *different* rule with a *different* mechanism** (a `UniqueConstraint` over a coordinate pair, not a spelling rule), and **it is not owned by any feature either.** **It is recorded here so a later pass can file it — it is NOT taken by this slice**…"*
- `features/520-…:11-14` (520's Goal): *"**Two tables cannot share a coordinate.** `Table.x` / `Table.y` is the pair the API returns as the floor-map position, and **nothing stops two tables from claiming the same one.** `table_` carries **zero** `UniqueConstraint`s and **zero** `CheckConstraint`s."*
- `features/520-…:219` (520's *Out of scope*): *"**Deleting, renumbering or moving an existing table** to make a constraint apply."*
- `features/24-visual-table-layout-v2.md:24-27`: *"Drag-and-drop table **editor** (admin-only layout authoring) — explicitly forbidden by charter §3.2. … `Table.x, Table.y` server-side; runtime drag is a display-only convenience."*

⭐ **The ownership map** (all 70 columns of all 10 tables, screened against 625 feature contracts and 572 HANDOFFs, distinguishing a Title/Goal claim from a mere mention) is at `/opt/data/le31-daily-2026-12-14-scripts/OWNERSHIP_MAP_2026-12-14.md`. ⭐ **`table_.x` and `table_.y`: 19 files mention them, 1 claims them in a Title/Goal, and that claim (520) is about *uniqueness*, not about the *rewrite*.**

## Adjacent work (recorded, NOT picked)

- **`table_.section`'s mutability** — ⭐ **also unowned** (460 owns the *spelling*; 526 and 520 both disclaim `section`). ⭐ **Deliberately not taken here: it is a fourth slice on the same table in the same pass, and moving a table between areas breaks no name and moves no money.** ⭐ **Recorded in the daily report's *Adjacent evidence* so the next pass does not re-probe it.**
- **`table_.label`'s rewrite** — ⭐ **feature 594 of the same pass.**
- **`table_.seats`'s rewrite** — ⭐ **feature 590.**
- **`visit.table_id`'s rewrite** — ⭐ **feature 538.**
- **A floor-plan authoring surface** — ⭐ **feature 24 forbids it.** ⭐ **Not taken, and not proposed.**
- **`stock_entry.batch_id` re-pointing** — ⭐ **proven ACCEPTED by the 2026-12-14 probe, but feature 470's Postgres trigger refuses ALL `UPDATE` on `stock_entry`, so it is already covered by a filed feature.** ⭐ **Not a clean gap; not taken.**
