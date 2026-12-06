# Feature 579 — A visit can be deleted while its order lines and its money record still point at it: the `visit` table has no delete guard, and the corpus recorded it four times and never filed it

> **Slug:** `le31-a-visit-can-be-deleted-while-its-lines-and-its-money-still-point-at-it`  ·  **HANDOFF:** `specs/le31-a-visit-can-be-deleted-while-its-lines-and-its-money-still-point-at-it-HANDOFF.md`
>
> **Pick B of Daily Research 2026-12-06 (the daily research cron's 7-day pass).** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-06 by the parent.**
>
> `backend/app/models.py`, `class Visit`, verbatim (lines 129–140), and the two children that point at it:
>
> ```python
> class Visit(SQLModel, table=True):
>     __tablename__ = "visit"
>
>     id: int | None = Field(default=None, primary_key=True)
>     table_id: int = Field(foreign_key="table_.id")
>     server_id: int = Field(foreign_key="app_user.id")
>     opened_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
>     closed_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
>     party_size: int
>     adults: int
>     children: int = 0
>
> class OrderItem(SQLModel, table=True):
>     ...
>     visit_id: int = Field(foreign_key="visit.id", index=True)
>
> class Bill(SQLModel, table=True):
>     ...
>     visit_id: int = Field(foreign_key="visit.id", unique=True)
> ```
>
> **⭐ THE CORPUS RECORDED THIS EXACTLY, IN ITS OWN WORDS, FOUR FEATURES AND FOUR HANDOFFS — AND PICKED IT ZERO TIMES.**
>
> - Feature **564**'s *Open questions* 4, line 186, verbatim: *"4. **What happens to a line whose visit was deleted out from under it?** ⭐ **Recorded default: not decided here.** Executed on 2026-12-02: `DELETE FROM visit WHERE id = 1` was **ACCEPTED** (SQLite's foreign keys are off by default — feature **427**'s subject), leaving `order_item` rows pointing at nothing. ⭐ The `ON DELETE` semantics for `visit` is feature **522**'s neighbourhood (522 owns the *catalogue's* delete guard for `menu_item`) — **but no feature owns the *visit's* delete guard**, and **this slice does not open it.** It is recorded here so the next pass files it or discards it deliberately. ⭐ **The implementer must not widen this slice into the delete path.**"*
> - Feature **566**'s *Adjacent work* table, line 249, verbatim: *"| `visit`'s delete guard | ⭐ **recorded, not taken** — feature **564**'s *Open questions* 4 records it and declines it. |"*
> - Feature **573**'s *Adjacent work* table, line 273, verbatim: *"| `visit`'s delete guard | ⭐ **recorded, not taken** — feature **564**'s *Open questions* 4 records it and declines it. |"*
> - `specs/le31-a-dish-can-be-moved-to-another-table-HANDOFF.md`, line 134, verbatim: *"- **`visit`'s delete guard** — ⭐ **no feature owns it.** Executed on 2026-12-02: `DELETE FROM visit WHERE id = 1` was **ACCEPTED**, leaving `order_item` rows pointing at nothing (SQLite's foreign keys are off by default — feature **427**'s subject). **Recorded…"*
> - `specs/le31-a-visit-s-open-instant-HANDOFF.md`, line 144 — *"**`visit`'s delete guard** — ⭐ **no feature owns it.**"*
> - `specs/le31-a-visit-s-close-instant-HANDOFF.md`, line 157 — *"**`visit`'s delete guard** — ⭐ **no feature owns it.**"*
> - `specs/le31-the-database-accepts-a-party-of-two-with-seven-children-HANDOFF.md`, line 145 — *"The `visit`'s delete guard — ⭐ **no feature owns it.**"*
>
> ⭐ **THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY** on 2026-12-06 over the whole corpus (**1,173 files**): the delete-guard concept appears in **30 files**, and **0 features** match it in a Title or Goal. ⭐ **The concept is owned *per table*, and three tables are covered — `menu_item` (522), `stock_entry` (470), `app_user` (464) — and `visit` is not one of them.** There is **no generic all-tables ON DELETE policy feature** anywhere in the corpus. See *Evidence*.
>
> ⭐ **AND THE PARENT'S OWN EXECUTION PROVED SOMETHING THE CORPUS'S 2026-12-02 PROBE DID NOT: THE TWO SIDES OF THIS DEFECT.** With the pragma off (the shipped dev default) the delete is **ACCEPTED** and orphans the lines, the bill and the tip. With the pragma **on** (what Postgres does) the delete is **REJECTED**. ⭐ **So the guard must live in the schema AND at the write path** — feature **464**'s lesson for `app_user`, generalised. See *Data model*.
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for demand (no shipped code deletes a `Visit` today — the defect is **latent, not corrupting**).

## Goal

Make it **impossible to remove a visit that still carries money or lines**, and make the refusal **legible** to whoever tried.

Concretely, four outcomes:

1. **A visit with order lines or a bill cannot be deleted.** The database refuses, and so does the write path.
2. **The rule is written down**, in one place, so the next implementer does not have to infer it.
3. **A regression test** that fails on today's schema and passes on the fixed one — and that **does not break the legitimate paths**.
4. **A stated answer to the question the corpus deferred**: what *should* happen to a visit that has nothing attached? ⭐ **Recorded default: it may still be deleted.** See *Open questions* 1.

## Scope

**In scope (v1):**

- **A delete guard on `visit`** — a visit that has child rows (`order_item`, `bill`) cannot be removed. ⭐ **The implementer picks the mechanism and records the choice in *Implementation steps*.**
- **The same guard at the write path**, because ⭐ **the database-level FK is not enforced on the development connection** (feature **427**). This is the half of the slice that the corpus's 2026-12-02 probe could not see.
- **An explicit statement of the rule** — *"a visit that carries lines or money is not deletable; a visit is retired, not deleted"* — recorded as a named rule, and noted in `PROJECT_CHARTER.md` §4.
- **A regression test** that asserts:
  - deleting a visit **with** a line or a bill is **REFUSED**;
  - deleting a visit with **no** children is **ACCEPTED** (⭐ the legitimate path — see *Open questions* 1);
  - the refusal message names **what** is still attached, so the operator can act on it;
  - the same rule holds with the SQLite `PRAGMA foreign_keys` **off** (⭐ the shipped dev default) — ⭐ **this is the assertion that proves the write-path guard exists**, because the schema alone would pass the first test only when the pragma is on.
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), or the implementer must record why it cannot.

## Out of scope

- **The generic "every table" ON DELETE policy.** ⭐ **The recorded default is a guard on `visit` only.** The three sibling guards (522 for `menu_item`, 470 for `stock_entry`, 464 for `app_user`) exist and are owned; a corpus-wide policy would re-file all three. ⭐ **See *Open questions* 5** — this slice records the pattern, and does not consolidate it.
- **`visit.opened_at`'s mutability.** Feature **566** — filed 2026-12-04. **Not touched.**
- **`visit.closed_at`'s mutability.** Feature **573** — filed 2026-12-05. ⭐ **This is the sibling concept on the *same row*, filed the previous day. Read 573 first; do not merge with it.**
- **`visit.party_size` / `adults` / `children`.** Features **533**, **423**, **563**. **Not touched.**
- **`visit.table_id`'s mutability.** Feature **538**. **Not touched.**
- **`visit.server_id`'s mutability.** Feature **539**. **Not touched.**
- **`order_item.visit_id`'s mutability.** Feature **564** — filed. ⭐ **564's *Open questions* 4 is the sentence that recorded this gap; 564 owns the *column*, this slice owns the *deletion*. Not merged.**
- **`bill.visit_id`'s mutability.** Feature **576** — filed. ⭐ **576 owns the bill's *owning visit* as a rewritable column; this slice owns the *deletion* of the visit row. Not merged.**
- **A tombstone / soft-delete column on `visit`.** ⭐ **The recorded default is a refusal, not a tombstone.** Feature **438** owns `menu_item`'s availability flag and feature **522** owns the catalogue's retire path — ⭐ **a new tombstone on `visit` would be a third shape and would need its own feature.** See *Open questions* 5.
- **Deleting an `order_item`.** ⭐ **Also unowned, and deliberately NOT taken here** — see *Adjacent work*. A line has no children of its own, so the shape is weaker than a visit's.
- **Any change to `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py` or `index.html`.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`.

## Description

### The defect, as observed on 2026-12-06

⭐ **THE PARENT'S EXECUTION FOUND THE DEFECT HAS TWO SIDES, AND THE CORPUS'S 2026-12-02 PROBE ONLY SAW ONE.**

**Side 1 — with the development connection's shipped settings, the delete succeeds and orphans money.**

- `PRAGMA foreign_keys` is **0** on a default SQLite connection — feature **427**'s subject, unchanged.
- `DELETE FROM visit WHERE id = 1` (a visit that has an `order_item` **and** a `bill` **and** a `derived_tip`) → **ACCEPTED**.
- After the delete: `order_item` id 1 still points at `visit_id = 1`; `bill` id 1 still points at `visit_id = 1` with `total_due = 6`; `derived_tip` still points at `bill_id = 1` with `amount = 1.00`. ⭐ **The customer's lines, the money record and the tip all hang off a row that no longer exists.**
- A reader running the obvious check finds it immediately: `LEFT JOIN visit` on both children returns the orphaned rows. ⭐ **But nothing in the application would run that check**, because nothing in the application ever deletes a visit — see *Evidence*.

**Side 2 — with the pragma on, the database refuses. ⭐ And that is exactly why the schema-level clause alone is not the fix.**

- The same `DELETE FROM visit WHERE id = 1` on a connection with `PRAGMA foreign_keys = ON` → **REJECTED: `IntegrityError: FOREIGN KEY constraint failed`**.
- ⭐ **The reason is visible in the parent's FK census: every one of LE31's ten foreign keys declares `on_delete = NO ACTION`** — the SQLite/Postgres default. ⭐ **`NO ACTION` is, at the database level, a *deferred* check: it is the database refusing to let a parent row disappear out from under its children.**
- ⭐ **So the schema is not the problem — the pragma is.** And the pragma is **off** in development, which is where the corpus's 2026-12-02 probe ran and where a developer runs the code. ⭐ **This is precisely feature **464**'s lesson for `app_user`** (*"deleting one orphans the ledger's actor"*), and feature **522**'s lesson for `menu_item`. ⭐ **Both of those slices put a guard at the write path for exactly this reason, and their contracts say so.**

⭐ **AND THE PARENT CORRECTED ITS OWN FIRST READING.** The parent's initial control deleted a *childless* visit with the pragma on and recorded the result as ACCEPTED; on re-running it against a visit that **has** children, the same statement was **REJECTED**. ⭐ **The corrected reading is the one in this contract, and the corrected result is the one the implementer gets.** ⭐ **This matters for the rule's shape: `NO ACTION` refuses *any* parent delete, including a childless one** — so the schema-level clause is **stricter** than the business rule, and the write path must be the one that expresses *"a visit with nothing attached may still be deleted"*. See *Data model*.

### The executed proof

Parent-run on 2026-12-06 against throwaway SQLite databases built from LE31's **real** `backend/app/models.py` via `SQLModel.metadata.create_all` (re-runnable: `/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK B"; each probe ran on its **own fresh database** so no probe could contaminate another):

```
BEFORE order_item: [(1, 1), (2, 2)]
BEFORE bill      : [(1, 1, 6)]

=== B1. PRAGMA foreign_keys = OFF  (the shipped dev default) ===
    pragma: (0,)
  DELETE FROM visit WHERE id = 1   (a visit that HAS a line and a bill)
      -> ACCEPTED (rowcount=1)
    orphaned order_item rows: [(1, 1)]
    orphaned bill rows      : [(1, 1, 6)]
    derived_tip rows        : [(1, 1)]
    => the money record AND the tip now hang off a visit that no longer exists.

=== B2. PRAGMA foreign_keys = ON  (what Postgres does) ===
    pragma: (1,)
  DELETE FROM visit WHERE id = 1   (a visit that HAS a line and a bill)
      -> REJECTED -> IntegrityError: FOREIGN KEY constraint failed
    => ON the pragma, the FK's NO ACTION finally objects.
    => OFF in dev, so the guard must ALSO live at the write path (feature 464's lesson).

=== B3. PRAGMA foreign_keys = ON — the corrected reading (a CHILDLESS visit) ===
  DELETE FROM visit WHERE id = 2   (no lines, no bill)
      -> REJECTED -> IntegrityError: FOREIGN KEY constraint failed
    => CORRECTED READING: NO ACTION refuses ANY parent delete, childless or not.
    => so the schema-level clause is STRICTER than the business rule, and the write
       path is where "a visit with nothing attached may still be deleted" lives.

=== B4. CONTROL — the schema DOES bite on duplication ===
  INSERT a SECOND bill for visit_id=1
      -> REJECTED -> IntegrityError: UNIQUE constraint failed: bill.visit_id
    => the schema is not uniformly loose; there IS enforcement, and it is exactly this.
```

### Why this table and not another

⭐ **THE CORPUS HAS ESTABLISHED THE PATTERN THREE TIMES, ON THREE DIFFERENT TABLES, AND NEVER APPLIED IT TO `visit`.**

| table | owner | the shape it established |
|---|---|---|
| `menu_item` | **522** | *"the catalogue has no delete path, no tombstone and no refund"* — deleting a dish orphans its batches and its order lines |
| `stock_entry` | **470** | *"the append-only stock ledger is protected by a docstring and nothing else"* — a `DELETE` on a ledger row was accepted |
| `app_user` | **464** | *"a departed waiter stays valid, and deleting one orphans the ledger's actor"* — ⭐ **and this slice's write-path lesson comes from here** |
| **`visit`** | ⭐ **NOBODY** | ⭐ **recorded four times, picked zero times** |

⭐ **THE `visit` IS THE STRONGEST OF THE FOUR, AND THAT IS THE POINT.** A deleted `menu_item` orphans its *batches and lines*. A deleted `app_user` orphans the *ledger's actor*. ⭐ **A deleted `visit` orphans the customer's order lines AND the money record AND the tip** — the whole bill for the party. **The visit is the parent of the money, not a bystander to it.**

## Data model

**No column is added, renamed, retyped or removed.** The change is a *rule* about deleting an existing row.

⭐ **THE RULE MUST LIVE IN TWO PLACES, AND THE PARENT'S EXECUTION PROVES WHY.**

```python
# backend/app/models.py — class Visit — the ON DELETE clause is the schema half.
#
# class Visit(SQLModel, table=True):
#     id: int | None = Field(default=None, primary_key=True)
#     table_id: int = Field(foreign_key="table_.id")
#     ...
#
# The children declare the edge; the guard is expressed on the EDGE:
#   order_item.visit_id  -> visit.id   (ON DELETE RESTRICT)
#   bill.visit_id        -> visit.id   (ON DELETE RESTRICT)
#
# ⭐ SQLModel/SQLAlchemy express this on the ForeignKey:
#     visit_id: int = Field(foreign_key="visit.id", ondelete="RESTRICT")
# ⭐ "RESTRICT" is spelled out rather than left as the default "NO ACTION"
#    because NO ACTION is DEFERRED and the difference is observable in the
#    parent's B1/B2/B3 evidence. See *Open questions* 2.
```

⭐ **THE SCHEMA HALF ALONE IS NOT THE FIX — AND THE PARENT PROVED IT.** With `on_delete="RESTRICT"` declared, the delete is refused **only when the FK is enforced**, and feature **427** records that SQLite **never** enables `PRAGMA foreign_keys` on this project's dev connection. ⭐ **So the write-path guard is the half that actually protects the development database**, and the schema clause is the half that protects Postgres in production. **Both are required. The implementer must not ship one and call it done.**

⭐ **THE WRITE-PATH GUARD IS THE IMPLEMENTER'S OWN CODE, AND IT MUST BE EXPLICIT.** ⭐ **Feature **464** is the precedent:** it put a guard at the write path for `app_user` for exactly this reason, and its contract says so. ⭐ **Read 464 and 522 before implementing** — they are the two prior instances of this exact pattern and their shape should be followed rather than reinvented.

### The states the rule must allow

| operation | verdict | why |
|---|---|---|
| `DELETE FROM visit WHERE id = X` where the visit has **no** `order_item` and **no** `bill` | ⭐ **ACCEPTED** | ⭐ **the legitimate path** — see *Open questions* 1 |
| `DELETE FROM visit WHERE id = X` where the visit **has** an `order_item` | ⭐ **REFUSED** | the defect |
| `DELETE FROM visit WHERE id = X` where the visit **has** a `bill` (with or without a tip) | ⭐ **REFUSED** | ⭐ **the money case — the strongest one** |
| `DELETE FROM visit WHERE id = X` where the visit has children, **with the pragma off** | ⭐ **REFUSED** | ⭐ **the write-path half — the assertion that proves the write-path guard exists** |

## Implementation steps

1. **Read first, in this order:** features **522** and **464** (⭐ **the two prior instances of this exact pattern — the catalogue's delete guard and the staff deactivation — read both before designing anything**), feature **427** (the pragma asymmetry; ⭐ **it is the reason the write-path guard exists**), feature **446** (`create_all()` cannot alter an existing table), feature **564** (the sentence that recorded this gap), feature **470** (the ledger's delete guard).
2. **Choose the schema mechanism and record it.** ⭐ The recommended mechanism is `ondelete="RESTRICT"` on the two child foreign keys (`order_item.visit_id`, `bill.visit_id`), declared explicitly rather than left at the `NO ACTION` default. ⭐ **The implementer must state the chosen mechanism in the commit message.**
3. ⭐ **Add the write-path guard.** Every code path that can delete a visit must refuse when the visit carries lines or a bill, and must return a message naming **what** is attached. ⭐ **This is the half the schema cannot do in development** (feature **427**), and the implementer must not skip it because the schema clause was added.
4. **Write the rule into `PROJECT_CHARTER.md` §4** — one sentence: *"A visit that carries order lines or money is never deleted; it is closed and retained, because the bill and the lines are the restaurant's record of what was owed."* ⭐ **Append, do not rewrite** the charter.
5. **Apply the schema change to an existing development database.** ⭐ Per feature **446**, `create_all()` cannot add an `ondelete` clause to an **existing** table — the child tables' foreign keys must be recreated. ⭐ **The implementer must record the dev-migration step** (drop and re-create the dev database; v1 data is not precious) — per §3.2, **no Alembic**.
6. **Write the regression test** (four cases, from the table in *Data model*). ⭐ **The fourth case — the same delete refused with the pragma OFF — is the one that matters**, because a test suite that runs with `PRAGMA foreign_keys=ON` would pass on the schema clause alone and would prove nothing about the write-path guard. ⭐ **The test must assert that case explicitly.**
7. **Verify against the real schema**, not a hand-written one: build a throwaway SQLite database from `backend/app/models.py` with `SQLModel.metadata.create_all`, apply the clause, and re-run the parent's probes from `/opt/data/le31-verify-2026-12-06/proof_fixed.py` (section "PICK B"). ⭐ **B1 must now be REFUSED, and the child's refusal message must name what was attached.**
8. ⭐ **Postgres was not exercised by the parent** — `psycopg` is not importable in the verification venv (`/opt/data/le31-verify-2026-11-11/.venv`). **Every Postgres claim in this contract is proved from the DDL rendering and the dialect's documented behaviour, not a live round trip.** ⭐ **The implementer must run the guard against Postgres before shipping, and must say so in the PR description.**
9. ⭐ **Demand is unevidenced.** No shipped code deletes a `Visit` row today: `backend/app/routers/` holds only `__init__.py` and `tables.py`, and neither constructs a `Visit`. ⭐ **The defect is LATENT, not corrupting.** ⭐ **The rule must land BEFORE the visit-close route (feature 415 / the walk-out path, feature 454) is written** — a close path that might have wanted to delete a visit is exactly the path that must instead close it.

## Telegram interaction

**None.** This slice adds no command, changes no command, and changes no FSM state. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched.** ⭐ **The cook bot never deletes a visit and must not grow a command that does** — a deletion is an owner action, not a kitchen action.

## Dependencies

- **Feature 522** — ⭐ **the catalogue's delete guard. The closest prior instance of this exact shape: the same `ON DELETE`/`RESTRICT` mechanism, a different table. Read it first and follow its shape.**
- **Feature 464** — ⭐ **the staff deactivation guard. It is the precedent for the WRITE-PATH half of this slice**, because it was written for the same reason (the pragma is off in dev). ⭐ **Read it first.**
- **Feature 470** — the ledger's delete guard. Read, do not re-implement.
- **Feature 427** — the SQLite `PRAGMA foreign_keys` switch. ⭐ **This feature's reason for existing in its write-path half.**
- **Feature 446** — the `create_all()`-cannot-alter-an-existing-table finding; governs step 5.
- **Feature 564** — ⭐ **recorded this gap in its *Open questions* 4; owns `order_item.visit_id` (the column, not the deletion).**
- **Feature 573** and **566** — the same row's other columns; **538**, **539**, **533**, **423**, **563** — the rest of the visit row. ⭐ **Read, do not re-implement.**
- **Feature 576** — owns `bill.visit_id` as a rewritable column. ⭐ **Do not merge: 576 owns the column, this slice owns the deletion.**
- **Feature 415** and **454** — the close route and the walk-out. ⭐ **This rule must land before either is written.**
- **Feature 438** — `menu_item`'s availability flag; ⭐ **the precedent for a "retire, don't delete" shape on the catalogue. Read it before deciding against a tombstone here.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **May a visit with nothing attached still be deleted?** ⭐ **Recorded default: YES — it may still be deleted, and the write path must allow it.** ⭐ **The reason is the parent's B3 evidence: the schema-level `NO ACTION`/`RESTRICT` refuses *every* parent delete, including a childless one, so if the write path mirrors the schema exactly, a completely empty visit becomes undeletable — a rule nobody asked for and which would block legitimate test-data cleanup.** ⭐ **The write path is therefore where the business rule lives, and it must distinguish "has children" from "has no children".**
2. **`RESTRICT` or `NO ACTION`?** ⭐ **Recorded default: declare `RESTRICT` explicitly.** ⭐ **The parent's evidence shows the difference is observable — `NO ACTION` is a *deferred* check and `RESTRICT` is immediate — and the difference is exactly what makes B3 (a childless visit) fail under the schema clause.** ⭐ **The implementer must record the choice and, if they choose `NO ACTION`, must say why the deferred check is acceptable.**
3. **Should the refusal name the children?** ⭐ **Recorded default: yes.** The operator who tried to delete a visit must be told *what* is still attached (how many lines, whether a bill exists), not merely that the operation failed. ⭐ **This is the difference between a guard an owner can act on and a guard they route around.**
4. **Should a visit ever be deleted at all?** ⭐ **Recorded default: a visit that has carried anything is never deleted; a visit that has carried nothing may be.** ⭐ **This is a narrowing of the question, not a new table:** no tombstone column is added by this slice. ⭐ **A tombstone on `visit` would be a third shape alongside `menu_item`'s availability flag (438) and the catalogue's retire path (522), and would need its own feature — see *Open questions* 5.**
5. **Should this become a corpus-wide ON DELETE policy?** ⭐ **Recorded default: NO — this slice is `visit` only.** ⭐ **Three sibling guards already exist (522, 470, 464) and each was filed as its own feature with its own evidence. Consolidating them would re-file all three and is not this slice's job.** ⭐ **This slice records the pattern's third instance; a future pass may consolidate, and that future pass will find this contract as its evidence.**
6. **Should the `order_item`'s own delete be guarded too?** ⭐ **Recorded default: NO — not taken by this slice.** ⭐ **It is also unowned** (see *Adjacent work*), and it is deliberately left for a future pass rather than bundled here: ⭐ **a line has no children of its own, so the shape is materially weaker than a visit's** — and bundling two different shapes into one slice would make the review of both worse. ⭐ **Recorded here so the next pass does not re-probe it.**

## Why this matters

**Because the bill is the restaurant's record of what was owed, and a delete that succeeds silently turns it into a record of nothing.**

The failure mode is not a crash. It is **a gap**: the money is still there, the lines are still there, the tip is still there — and the thing that ties them together is not. ⭐ **Every downstream question becomes unanswerable in a way nobody notices**: *what did table 4 order?* — the lines exist but the visit does not. *how much did that party owe?* — the bill exists but the visit does not. *what was the tip?* — the tip exists but the bill's visit does not.

⭐ **And the failure is silent in the worst way: it is silent *because* the numbers still add up.** The bill's `total_due` still says 6.00. The tip still says 1.00. A reconciliation that sums the bills will still find the same total. ⭐ **Nothing in the application breaks, because nothing in the application deletes a visit — and the moment something does, the gap appears with no error, no log line and no trace.**

⭐ **Compare with the sibling defects the corpus has already filed.** A deleted `menu_item` orphans its batches and lines (522). A deleted `app_user` orphans the ledger's actor (464). A deleted `StockEntry` breaks the append-only ledger (470). ⭐ **A deleted `visit` orphans the customer's lines, the money record *and* the tip — it is the parent of the money, and it is the one the corpus recorded four times and never filed.**

## Evidence

**First-party, executed on 2026-12-06 by the parent** (`/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK B", re-runnable; each probe ran on its own fresh database):

- The shipped file read at the exact lines: `backend/app/models.py:129–140` (`class Visit`), `142–155` (`class OrderItem`, `visit_id` at line 145), `158–169` (`class Bill`, `visit_id` at line 162).
- The mutation executed against throwaway SQLite databases built from the **real** `backend/app/models.py` via `SQLModel.metadata.create_all`:
  - `DELETE FROM visit WHERE id = 1` with the pragma **off** → **ACCEPTED**, and the orphaned `order_item` row, the orphaned `bill` row (`total_due = 6`) and the surviving `derived_tip` row were read back verbatim.
  - The same delete with the pragma **on** → **REJECTED: `IntegrityError: FOREIGN KEY constraint failed`**.
  - ⭐ **The corrected reading:** a *childless* visit is **also** REJECTED with the pragma on — so `NO ACTION` refuses every parent delete, and the business rule must live at the write path. ⭐ **The parent's first control had recorded this as ACCEPTED; the correction is recorded here and the corrected result is the one in this contract.**
- **The control:** a second bill for `visit_id=1` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`) — ⭐ **this proves the schema does bite on exactly one constraint, so the missing guard is a genuine gap and not an artefact of a mis-seeded database.**
- **The constraint census, read back from the created database:** **10 tables, 0 `CHECK`, 1 `UNIQUE` (`bill.visit_id`), 0 `TRIGGER`; 10 foreign keys, every one with `on_delete = NO ACTION`.**

**The corpus's own record, read (not paraphrased):**

- `features/564-…-order-line-visit-id-immutability.md`, line 186 — the *"Recorded default: not decided here"* sentence, quoted verbatim above, including its *"no feature owns the visit's delete guard"* and *"The implementer must not widen this slice into the delete path."*
- `features/566-…-visit-open-instant-immutability.md`, line 249 and `features/573-…-visit-close-instant-immutability.md`, line 273 — the *"recorded, not taken"* table rows.
- Four HANDOFF specs — *"**`visit`'s delete guard** — ⭐ **no feature owns it.**"*
- ⭐ **The parent re-derived the ownership distinction independently**, over the whole `features/` + `specs/` corpus (**1,173 files**, re-measured on 2026-12-06) with a Title/Goal-vs-mention distinction: the delete-guard concept appears in **30 files** and **0 features** match it in a Title or Goal. ⭐ **A table-by-table breakdown shows the concept is owned per table — `menu_item` (522), `stock_entry` (470), `app_user` (464) — and `visit` appears only in the *mention* rows of other tables' owners.** ⭐ **There is no generic all-tables ON DELETE policy feature anywhere in the corpus.**
- ⭐ **The parent also ran an independent near-duplicate sweep** over the delete vocabulary — *delete guard, ondelete, on delete, restrict, cascade, set null, orphan, dangling, retire, purge, hard delete* — and **every hit resolves to a different table's guard or to an unrelated concept** (feature 399's *"refused-at-Pay"* guards, feature 464's *"orphan"*, feature 522's *"retire"*). ⭐ **No feature claims the visit's delete guard under any of these names.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py:129–140` — the `Visit` class, verbatim.
- `backend/app/routers/` — the parent's grep returned exactly one file (`tables.py`), and it constructs no `Visit`. ⭐ **No shipped code deletes a `Visit` row: the defect is latent, not corrupting.**
- ⭐ **The corpus's own boundary statements, quoted verbatim above:** 564's *Open questions* 4; 566's and 573's *Adjacent work*; the four HANDOFFs' *"no feature owns it"*.

## Adjacent work (recorded, NOT picked)

- **Deleting an `order_item`** — ⭐ **also unowned, and deliberately not taken by this slice** (see *Open questions* 6). A line has no children of its own, so the shape is weaker than a visit's. ⭐ **Recorded here so the next pass does not re-probe it.**
- **A tombstone / soft-delete on `visit`** — ⭐ **not taken by this slice** (see *Open questions* 4). Feature **438** owns `menu_item`'s availability flag and feature **522** owns the catalogue's retire path. ⭐ **A new tombstone column on `visit` needs its own feature.**
- **A corpus-wide ON DELETE policy** — ⭐ **not taken by this slice** (see *Open questions* 5). Features **522**, **470**, **464** own the three existing guards.
- **`visit.opened_at`'s mutability** — feature **566**, filed 2026-12-04. **Owned; not re-picked.**
- **`visit.closed_at`'s mutability** — feature **573**, filed 2026-12-05. ⭐ **The sibling on the same row; not re-picked.**
- **`visit.table_id`'s mutability** — feature **538**, filed. **Owned; not re-picked.**
- **`visit.server_id`'s mutability** — feature **539**, filed. **Owned; not re-picked.**
- **`visit.party_size` / `adults` / `children`** — features **533**, **423**, **563**. **Owned; not re-picked.**
- **`order_item.visit_id`'s mutability** — feature **564**, filed. **Owned; not re-picked.**
- **`bill.visit_id`'s mutability** — feature **576**, filed. **Owned; not re-picked.**
- **The `menu_item` delete guard** — feature **522**, filed. **Owned; not re-picked.**
- **The `app_user` delete guard / staff deactivation** — feature **464**, filed. **Owned; not re-picked.**
- **The `stock_entry` delete guard / the append-only ledger** — feature **470**, filed. **Owned; not re-picked.**
- **The visit close route** — feature **415**, filed.
- **The walk-out (a visit closed with lines and no bill)** — feature **454**, filed. ⭐ **This rule must land before it is written.**
