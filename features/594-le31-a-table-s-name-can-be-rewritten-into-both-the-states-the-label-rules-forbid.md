# Feature 594 — A table's name can be rewritten into both the states the label rules forbid: `table_.label` is the name the waiter says out loud, and neither filed rule owns the rewrite

> **Slug:** `le31-a-table-s-name-can-be-rewritten-into-both-the-states-the-label-rules-forbid`  ·  **HANDOFF:** `specs/le31-a-table-s-name-can-be-rewritten-into-both-the-states-the-label-rules-forbid-HANDOFF.md`
>
> **Pick C of Daily Research 2026-12-14.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-14 by the parent.**
>
> `backend/app/models.py`, `class Table`, verbatim (line 65): `label: str`
>
> **⭐ THE FINDING, AS OBSERVED BY EXECUTION ON 2026-12-14** (parent-run probe, `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK C`, against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file):
>
> ```
>   seed: [(1, 'T1'), (2, 'T2')]
>
>   C1: UPDATE table_ SET label='T2' WHERE id=1   (two tables, one spoken name)
>       -> ACCEPTED (rowcount=1)
>       now: [(1, 'T2'), (2, 'T2')]
>
>   C2: UPDATE table_ SET label='' WHERE id=2   (the name the waiter says becomes empty)
>       -> ACCEPTED (rowcount=1)
>       now: [(1, 'T2'), (2, '')]
>
>   CONSEQUENCE: feature 455 owns UNIQUENESS, feature 526 owns PRESENCE.
>              NEITHER owns the REWRITE. A UNIQUE/CHECK constraint, once 455/526 land,
>              fires on INSERT and on UPDATE — but the trigger/guard question is separate.
>
>   CONTROL (a constraint that DOES bite on this same table):
>       INSERT a duplicate PRIMARY KEY id -> REJECTED (IntegrityError: (sqlite3.IntegrityError) UNIQUE constraint failed: table_.id)
>       PRAGMA index_list(table_) -> []
>       => no UNIQUE index on table_.label today; feature 455 has NOT landed.
> ```
>
> ⭐ **THE PARENT'S PROBE ESTABLISHES THE ORDERING FACT: NEITHER 455 NOR 526 HAS LANDED.** ⭐ `PRAGMA index_list(table_)` returns **`[]`** — there is **no UNIQUE index on `table_.label` today** — and the DDL census reads **0 `CHECK` occurrences on all ten tables**, including `table_`. ⭐ **So both forbidden states in C1 and C2 are currently the *only* reachable states.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for the demand — no shipped code writes a `Table` today (`backend/app/routers/` holds only `__init__.py` and `tables.py`, and `tables.py` writes only `Visit`), so the defect is **latent, not corrupting**.

## Goal

Make the **table's name** mean one thing: *when the waiter says "table 4", exactly one table 4 exists, and it has always had that name.*

Concretely, four outcomes:

1. **A table's label is not silently replaced.** ⭐ **Either the rewrite is refused, or the rewrite is recorded** — and the implementer picks one branch and records the choice in the commit message.
2. **The label a table was known by stays recoverable.** ⭐ **A table that was "T4" when the bill was rung up must still be traceable as "T4"** — because the floor plan, the shift's tickets and the owner's memory all use the spoken name.
3. **⭐ THE TWO FILED RULES ARE NOT DUPLICATED, AND THE BOUNDARY IS EXPLICIT.** ⭐ **Feature 455 owns the label's *uniqueness* and feature 526 owns the label's *presence*.** ⭐ **This slice owns the *rewrite* and nothing else** — ⭐ **and the implementer must first check whether 455's and 526's landed mechanisms already cover the rewrite** (see *Open questions* 1, which is a **gate on this slice**).
4. **The rule is written down, in one place.**

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, P0 row 42 — the waiter can seat a party at any free table):

> | **P0** | Waiter can seat a party at any free table and capture `party_size`, `adults`, `children`. | `POST /api/tables/{id}/seat` works; UI shows table card turning yellow. |

⭐ **AND THE LABEL IS THE HANDLE THE WAITER USES OUT LOUD, NOT ON SCREEN.** ⭐ The shipped API returns it (`backend/app/routers/tables.py:22`: `"label": t.label`) and the shipped mock-up renders it (`index.html:489`: `<div class="label">${t.label} …`). ⭐ **And the charter's own framing of the waiter surface identifies a table by its spoken name** — feature **526**'s Goal puts it exactly: *"**`Table.label` is the column the waiter calls across the room.**"*

## Scope

**In scope (v1):**

- **A guard on `table_.label`** — a rewrite of a table's label on an existing row is **refused** (or **recorded**, per the chosen branch).
- ⭐ **The interaction with feature 455's uniqueness rule, stated explicitly: 455 owns the *value* (two tables cannot carry the same label); this slice owns the *move*.** ⭐ **And with 526's presence rule: 526 owns the *value* (the label is never empty after stripping whitespace); this slice owns the *move*.**
- ⭐ **The gate on this slice: before implementing, the implementer must read 455 and 526 and state which of C1 and C2 — if any — survives their landed mechanisms.** ⭐ **If both are already covered, this slice is `defer`, not `build`, and must be closed as such rather than implemented as a second copy of a rule that already exists.**
- **A regression test** that fails on today's schema and passes on the fixed one, asserting:
  - a label rewrite on an existing table is **refused** (or produces a record, per the branch);
  - ⭐ **creating a table with any label is accepted** — ⭐ **including a label another table once had**;
  - ⭐ **an `UPDATE` that touches no label is accepted** — ⭐ **this slice guards one column, not the row**;
  - ⭐ **the seats and coordinates may still be changed by their own owners** — ⭐ **this slice must not freeze the row as a side effect.**

## Out of scope

- **`table_.label` uniqueness** — ⭐ **feature 455 owns it.** ⭐ **This slice does not add a `UniqueConstraint` and must not duplicate 455's work.**
- **`table_.label` presence** — ⭐ **feature 526 owns it.** ⭐ **This slice must not add a presence `CHECK` of its own.**
- **`table_.label` spelling / canonical form** — ⭐ **feature 527 owns the spelling family.**
- **`table_.x` / `table_.y`** — ⭐ **feature 592 of the same pass owns the position's rewrite.** ⭐ **Not merged.**
- **`table_.section`** — ⭐ **feature 460 owns the area's spelling; the area's *mutability* is unowned and is deliberately NOT taken here** — ⭐ **it is recorded in the daily report's *Adjacent evidence*.**
- **`table_.seats`** — ⭐ **feature 590 owns the seat count's mutability.**
- **`table_.status`** — ⭐ **feature 388 owns the status column and the double-seating guard.**
- **`visit.table_id`** — ⭐ **feature 538 owns which table a party is seated at.**
- **A `CHECK` constraint or `STRICT` tables** — ⭐ **feature 404 owns the first `CHECK`.** ⭐ **A plain `CHECK` cannot compare a row against its previous value, so "unchanged since insert" is generally not expressible as a `CHECK`** — ⭐ **the mechanism is a trigger, and the implementer must not weaken a `CHECK` to fit.**
- **Alembic / schema evolution** — feature **446** owns that. ⭐ **Option (a) adds no column, so it does not need 446.**
- **A general "the row is immutable" rule** — ⭐ **the roster and the catalogue each have their own guards; this slice owns one column and nothing else.**
- **A table CRUD route** — ⭐ **there is no route that creates a table today, and this slice must not create one.**

## Description

**The defect, as observed.** ⭐ **`table_.label` is a bare `str` — `VARCHAR NOT NULL` with no `CHECK`, no index, and no uniqueness constraint.** ⭐ The parent's DDL census reads **0 `CHECK` occurrences on all ten tables**, and `PRAGMA index_list(table_)` returns **`[]`** — ⭐ **so there is no UNIQUE index on `table_.label` today, and feature 455 has not landed.**

⭐ **WHY THE REWRITE IS A SEPARATE SLICE AND NOT A RESTATEMENT OF 455 AND 526.** ⭐ Feature **455**'s Goal is *"Make the label **mean one thing**: **exactly one table per label**, so that when the waiter says *"table 4"* there is exactly one table 4"* — and its *Scope* names the mechanism as *"a `UniqueConstraint` (or an equivalent index plus a guarded write path)"*. ⭐ Feature **526**'s Goal is *"Make it impossible for a **table** to carry a label that is empty or only whitespace."* ⭐ **Both are rules about a *value*.** ⭐ **Neither says what happens to a table whose label is *replaced*.** ⭐ **And critically — 455's Goal explicitly offers two mechanisms, and they are not equivalent:** ⭐ **a `UniqueConstraint` fires on UPDATE as well as INSERT, while a *guarded write path* only fires where the guard is called.** ⭐ **So the answer to "is the rewrite already covered?" depends on which branch of 455 lands — and that is a decision this contract must force the implementer to make and record, not a decision this contract may assume.**

⭐ **THE SHARP END IS THAT ONE `UPDATE` REACHES BOTH FORBIDDEN STATES IN SEQUENCE.** ⭐ C1 produces two tables called "T2"; ⭐ C2 then produces a table with no name. ⭐ **Each of 455 and 526 forbids one of those two states — and the corpus's own boundary statement (`features/526-…:219`) is *"6. **Do not touch** `section`, `seats`, `x`/`y` — features 460, 501, 520."*, which shows the corpus's discipline: **one feature, one rule.** ⭐ **The rewrite that produces both is neither feature's rule, so it is nobody's rule.**

⭐ **AND THE CONSEQUENCE IS VISIBLE IN THE SHIPPED SURFACES.** ⭐ The API returns the label (`tables.py:22`) and the mock-up renders it (`index.html:489`, `<div class="label">${t.label} …`). ⭐ **So a duplicate label is displayed on the floor as two identical cards**, and an empty label renders as a card with no name and nothing to click on.

⭐ **WHAT THE THIRD-PARTY CORPUS SAYS, AND WHY IT IS A CORROBORATION AND NOT A PICK.** ⭐ Across 25 directly-verified repositories in the 2026-12-14 window, ⭐ **not one ships a floor-plan authoring editor** — the highest-starred candidate (`opensourcepos/opensourcepos`, ★4,553) has **no floor plan at all**; the most feature-complete (`Raktim94/orderrestro`, ★332) describes *"tables, kitchen display (KDS), reservations, inventory"* and says nothing about renaming a table. ⭐ **A real POS treats the table's name as owner-authored configuration, not as a value the system rewrites.** ⭐ **That corroborates the *shape*; the pick is the *defect*, which is first-party and unowned.**

## Data model

**No new column. No new table, on the recommended branch.**

⭐ **Option (a) — refuse the rewrite once the row exists (recommended, smallest).**

```sql
-- The mechanism is a TRIGGER, not a CHECK.  A CHECK evaluates a row's own
-- values and cannot compare them against the row's previous value, so
-- "unchanged since insert" is not expressible as a CHECK.  Feature 413 owns
-- the trigger vocabulary this follows.
CREATE OR REPLACE FUNCTION le31_table_label_immutable() RETURNS trigger AS $$
BEGIN
    IF NEW.label IS DISTINCT FROM OLD.label THEN
        RAISE EXCEPTION 'a table''s label is a fact: the name a table is called cannot be rewritten silently (LE31 charter §3.4 explicit state)'
            USING ERRCODE = 'integrity_constraint_violation';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER table_label_immutable
    BEFORE UPDATE ON table_
    FOR EACH ROW EXECUTE FUNCTION le31_table_label_immutable();
```

⭐ **Option (b) — record the rewrite.**

⭐ **A new append-only table**, mirroring feature **523**'s price-change record and feature **533**'s visit-composition change event:

```python
class TableLabelChange(SQLModel, table=True):
    __tablename__ = "table_label_change"

    id: int | None = Field(default=None, primary_key=True)
    table_id: int = Field(foreign_key="table_.id", index=True)
    old_label: str
    new_label: str
    by_user_id: int | None = Field(foreign_key="app_user.id")
    at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
```

⭐ **And a `CHECK (old_label <> new_label)`** — ⭐ **a "rename" that changes nothing is a noise row.**

⭐ **Option (b) costs more and buys what option (a) does not: the label a table was known by stays recoverable.** ⭐ **That is what lets a shift's tickets that say "T4" still be traceable to the table now called "T5".**

⭐ **THE IMPLEMENTER MUST PICK ONE AND RECORD IT** in the commit message and in this contract's *Open questions*.

## Implementation steps

1. **⭐ READ 455 AND 526 FIRST, AND STATE THE ANSWER.** ⭐ **Read `features/455-…` and `features/526-…`, determine whether their mechanisms have landed and whether they fire on `UPDATE`, and record the answer in this contract's *Open questions* 1 and in the commit message.** ⭐ **If both C1 and C2 are already covered, STOP and close this slice as `defer`** — ⭐ **do not implement a second copy of a rule that already exists.**
2. **Read first** — `features/455-…` (the label's uniqueness), `features/526-…` (the label's presence), `features/527-…` (the spelling), `features/460-…` (the area's spelling), `features/538-…` (which table a party is at), `features/590-…` (the seat count), `features/592-…` (the position, same pass), `features/413-…` (the trigger vocabulary), `features/404-…`, `features/446-…`.
3. **Decide the branch** — (a) refuse, or (b) record. ⭐ **Write the decision into this contract's *Open questions* and into the commit message.**
4. **Implement the guard** as a trigger (option (a)) or a trigger plus the change table (option (b)). ⭐ **There is no `Table` write path today** — ⭐ **the trigger guards every write regardless of who issues it, which is the point: there is no table-admin route to hang a service helper on, and the schema is the only place that sees every write.**
5. **⭐ ADD THE CREATE EXCEPTION, EXPLICITLY.** ⭐ **Inserting a table with any label — including one another table once had — must remain possible.** ⭐ **The trigger is `BEFORE UPDATE` only; it must not fire on `INSERT`.** ⭐ **The implementer must state this rule, not just the trigger.**
6. **⭐ ADD THE NO-OP EXCEPTION, EXPLICITLY.** ⭐ **An `UPDATE` that touches no label must be accepted** — ⭐ **this slice guards one column, not the row.**
7. **⭐ ADD THE SIBLING-COLUMN EXCEPTION, EXPLICITLY.** ⭐ **A change to `seats` or to `x`/`y` must still be permitted** — ⭐ **those columns have their own owners (590 and 592), and this slice must not freeze them as a side effect.**
8. **Add the regression test** — the four assertions in *Scope*, ⭐ **including the 455 and 526 interactions, which must be attributed to those features and must be asserted only after they land** (see *Dependencies*).
9. **Add forward-pointer lines** — in `features/455-*.md` and `features/526-*.md` (the values' owners). ⭐ **Neither may be rewritten; the pointers are appended.**
10. **Run the probe** `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py` against the fixed schema, and confirm C1 and C2 are now refused.
11. **Update `INDEX.md`** (both files) with the row.

## Telegram interaction

⭐ **None.** ⭐ **This slice adds no Telegram surface.** ⭐ The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`); ⭐ **the cook bot does not read `table_.label` today, and this slice does not change that.** ⭐ **If a future kitchen ticket begins to carry the table's name, this slice's rule is what makes that name trustworthy** — ⭐ **a ticket that says "T2" must mean one table.**

## Dependencies

| feature | relationship | ordering |
|---|---|---|
| **455** (`table_.label` uniqueness) | ⭐ **Owns the *value*.** 455's Goal is *"exactly one table per label"*; its mechanism is *"a `UniqueConstraint` (or an equivalent index plus a guarded write path)"*. | ⭐ **May land in the same PR; must not be merged.** ⭐ **455 HAS NOT LANDED** (`PRAGMA index_list(table_)` is `[]`), so ⭐ **this slice must be buildable and testable on its own** — ⭐ **and the implementer must state whether 455's landed mechanism already covers C1.** ⭐ **This is a gate, not a courtesy: see *Implementation steps* 1.** |
| **526** (`table_.label` presence) | ⭐ **Owns the *presence* value** — *"the label must be non-empty **after stripping whitespace**"*. | ⭐ **Read, not changed.** ⭐ **526 HAS NOT LANDED either.** ⭐ **The empty-string case in C2 is exactly 526's state, so the implementer must state whether 526 covers it.** |
| **527** (the spoken-name family's spelling) | Owns the spelling rule. | Read, not changed. |
| **460** (`table_.section` spelling) | Owns the area's spelling. | Read, not changed. ⭐ **The area's *mutability* is unowned and deliberately not taken here.** |
| **592** (`table_.x` / `table_.y`, same pass) | ⭐ **The sibling slice on the same table, two columns over.** | Independent. ⭐ **Two slices on one table, two columns, two owners — and they must not be merged.** |
| **590** (`table_.seats` mutability) | The sibling slice on the same table, one column over. | Independent. ⭐ **One column, one owner.** |
| **538** (`visit.table_id`) | Owns which table a party is seated at. | Read, not changed. |
| **388** (`table_.status`) | Owns the status column and the double-seating guard. | Read, not changed. |
| **413** (the trigger mechanism) | Owns the mechanism vocabulary. | ⭐ **Read before choosing the mechanism.** |
| **404** (the first `CHECK`) / **446** (the migration path) | Own the constraint and evolution families. | ⭐ **Read so the implementer does not weaken a `CHECK` to fit; 446 is needed only if a column is added (option (b) needs none).** |

## Open questions

1. **⭐ ⭐ THE GATE ON THIS SLICE — DOES 455 OR 526 ALREADY COVER THE REWRITE?** ⭐ **This is the first question and it can end the slice.** ⭐ **If 455's `UniqueConstraint` has landed and fires on `UPDATE`, then C1 is already impossible — ⭐ **and the honest outcome is `defer`, not a second implementation.** ⭐ **If 455's guarded-write-path branch is the one that lands, then the write path is where the rule lives and ⭐ **this slice is that write path.** ⭐ **The implementer must read both features, determine which mechanism exists, and record the answer — ⭐ **and must not implement a duplicate of an existing rule.**
2. **⭐ WHICH BRANCH — refuse or record?** ⭐ **The implementer picks one and records it.** ⭐ **Option (a) is smaller and cheaper; option (b) is the only branch under which a shift ticket saying "T4" is still traceable to the table now called "T5".**
3. **⭐ IS A TABLE EVER LEGITIMATELY RENAMED?** ⭐ **A table might be renumbered when the owner reorganises the floor, or renamed when a table is swapped for a larger one.** ⭐ **Option (a) forbids the rename outright; option (b) permits it and records it.** ⭐ **The corpus owns no "rename a table" feature, so this slice is deciding whether to create one or forbid one — ⭐ **and must say which.**
4. **⭐ IS THE REWRITE'S AUTHORIZATION IN SCOPE?** ⭐ **There is no auth on the tables router and no administrator role in the schema.** ⭐ **So option (b)'s `by_user_id` would record *who renamed what*, but nothing would decide *whether they may*.** ⭐ **Recorded so the next pass does not assume an authorization model exists.**
5. **⭐ SHOULD THE REWRITE BE ALLOWED WHILE THE TABLE IS FREE ONLY?** ⭐ **A table with no open visit is not in service, so a rename touches nobody's live bill; a table with an open visit is.** ⭐ **This is the same "has it been used?" shape features 523 and 533 use, and it is a third possible mechanism (option (c)) — ⭐ **which the implementer must either adopt or explicitly reject, with a reason.**
6. **⚠️ POSTGRES WAS NOT EXERCISED.** ⭐ **The probe ran on SQLite (LE31's dev database per charter §3.1).** ⭐ **The defect is engine-independent — `table_` carries zero `CHECK` occurrences and no index on `label` — but the implementer must run the trigger against Postgres before shipping.**

## Why this matters

⭐ **"Table 4" is how a restaurant is spoken.** ⭐ It is not a database key that happens to have a human-readable rendering; ⭐ **it is the word the owner shouts, the word the waiter writes on a ticket, and the word the kitchen calls back.** ⭐ When that word names two tables, or no table, ⭐ **the restaurant loses the ability to point at a thing in the room.**

⭐ **And the honest framing, which the corpus itself uses for both siblings:** ⭐ **the schema permits the one name the operator uses to refer to a table to be replaced — and to be replaced with either of the two states the corpus has already written two features to forbid.** ⭐ Feature **455**'s Goal says it best: *"so that when the waiter says *"table 4"* there is exactly one table 4."* ⭐ **This slice is the other half of that sentence — that the table 4 the waiter means is the same table it was an hour ago.**

⭐ **A reviewer who thinks this is low-value should read the two `PRAGMA` outputs before deciding.** ⭐ **There is no UNIQUE index on `table_.label` today, and no `CHECK` anywhere in the schema.** ⭐ **So this is not a hole in a rule — it is the state the database is currently in, and it will be the state it is in on the day the floor is first laid out.**

## Evidence

**Proved by EXECUTION on 2026-12-14 by the parent** (not taken on the subagent's account). The re-runnable probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK C`, run against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**.

⭐ **The numbers quoted in this contract are reproduced from that run.** ⭐ **The daily report at `/opt/data/le31-daily-research-2026-12-14.md` carries the same output verbatim in its *Three feature picks* section.**

**Corroboration from LE31's own corpus, quoted verbatim:**

- `features/455-…:54` (455's *Scope*): *"**A uniqueness rule on `Table.label`** — a `UniqueConstraint` (or an equivalent index plus a guarded write path), so that **two tables cannot carry the same label**."*
- `features/526-…:41-42` (526's *Scope*): *"**A presence rule on `Table.label`** — the label must be non-empty **after stripping whitespace**."*
- `features/526-…:219` (526's boundary): *"6. **Do not touch** `section`, `seats`, `x`/`y` — features 460, 501, 520."*
- `features/455-…` (455's Goal): *"Make the label **mean one thing**: **exactly one table per label**, so that when the waiter says *"table 4"* there is exactly one table 4."*
- `features/526-…` (526's Goal): *"**`Table.label` is the column the waiter calls across the room.**"*

⭐ **The ownership map** (all 70 columns of all 10 tables, screened against 625 feature contracts and 572 HANDOFFs, distinguishing a Title/Goal claim from a mere mention) is at `/opt/data/le31-daily-2026-12-14-scripts/OWNERSHIP_MAP_2026-12-14.md`. ⭐ **`table_.label`: 23 files mention it, 2 claim it in a Title/Goal, and both claims (455 and 526) are about the *value* — ⭐ **no file's Title or Goal names the rewrite.****

## Adjacent work (recorded, NOT picked)

- **`table_.section`'s mutability** — ⭐ **also unowned** (460 owns the *spelling*; 526 and 520 both disclaim `section`). ⭐ **Deliberately not taken here: it is a fourth slice on the same table in the same pass.** ⭐ **Recorded in the daily report's *Adjacent evidence* so the next pass does not re-probe it.**
- **`table_.x` / `table_.y`'s rewrite** — ⭐ **feature 592 of the same pass.**
- **`table_.seats`'s rewrite** — ⭐ **feature 590.**
- **`table_.status`** — ⭐ **feature 388.**
- **`visit.table_id`'s rewrite** — ⭐ **feature 538.**
- **`app_user.name`'s rewrite** — ⭐ **feature 593 of the same pass.** ⭐ **Same shape, different entity, two contracts.**
- **`stock_entry.batch_id` re-pointing** — ⭐ **proven ACCEPTED by the 2026-12-14 probe, but feature 470's Postgres trigger refuses ALL `UPDATE` on `stock_entry`, so it is already covered by a filed feature.** ⭐ **Not a clean gap; not taken.**
