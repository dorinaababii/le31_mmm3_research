# Feature 564 — A dish can be moved to another table's bill: the order line's own visit is a rewritable column with no owner

> **Slug:** `le31-a-dish-can-be-moved-to-another-table-s-bill`  ·  **HANDOFF:** `specs/le31-a-dish-can-be-moved-to-another-table-s-bill-HANDOFF.md`

> **Pick B of Daily Brainstorm 2026-12-02 (the 115th daily-brainstorm pass).** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-02.**
>
> `backend/app/models.py` — the shipped schema:
>
> ```python
> class OrderItem(SQLModel, table=True):
>     __tablename__ = "order_item"
>     id: int | None = Field(default=None, primary_key=True)
>     visit_id: int = Field(foreign_key="visit.id", index=True)
>     menu_item_id: int = Field(foreign_key="menu_item.id")
>     qty: int = 1
>     unit_price: Decimal = Field(max_digits=10, decimal_places=2)
>     course: str | None = None  # appetizer / main / dessert
>     status: ItemStatus = ItemStatus.new
>     notes: str | None = None
>     fired_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
>     ready_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
>     served_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
> ```
>
> **⭐ THE LINE'S OWNING VISIT IS THE ONE COLUMN ON THIS ROW THAT NO FEATURE OWNS.**
>
> The corpus has filed, separately and with care, a rule for **almost every other column of `order_item`**: the dish (**537**), the quantity (**456**, **531**), the line's price (**444**, **523**), the status transitions (**379**, **452**), the timestamps (**430**, **452**, **556**), the ledger's reference to the line (**426**), the course (**550**), the notes and the batch's provenance (**550**, **385**).
>
> **`visit_id` is the exception.** It is the edge that says **whose table this dish was ordered on** — and it is a plain writable column.
>
> **Executed on 2026-12-02** (`SQLModel.metadata.create_all` on a throwaway SQLite file; seeded with two visits on two tables, two servers and two order lines, one per visit):
>
> ```
>   Before: order_item 1 -> visit 1 (table T1), order_item 2 -> visit 2 (table T2)
>
>   UPDATE order_item SET visit_id = 2 WHERE id = 1
>     -> rowcount=1  err=None          ACCEPTED
>
>   order_item 1 now points at visit 2
>   visit 1's lines: 0     visit 2's lines: 2
>   the line keeps its own unit_price (14)  -> the money moved with it
>   the line keeps its status: new
> ```
>
> **⭐ A DISH ORDERED ON TABLE T1 IS NOW ON TABLE T2'S BILL — AND THE DISH IS STILL `new`, so the kitchen has not yet been told.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped schema read; the shipped model instantiated into a real database; the mutation executed; the resulting rows read back; the corpus vocabulary swept across 1,143 files).

## Goal

Make the database refuse to re-point an order line at a different visit, so that **a dish always belongs to the table it was ordered on** — whoever writes to it, whenever.

## Scope

**In scope (v1):**

- **A `CHECK` constraint on `order_item`** that forbids `visit_id` from being changed after the row exists. ⭐ **The implementer picks the mechanism and records the choice** — and ⭐ **the constraint must be written so that it holds on `UPDATE` as well as on `INSERT`.**
- **An explicit statement of what the rule is for** — the line's `visit_id` is **immutable after creation** — recorded as a named constraint.
- **A regression test** that asserts: a line cannot be re-pointed at another visit; a line created against a visit keeps that visit; a line created against a **non-existent** visit is refused by the foreign key (and the constraint is **vacuously true** for a row whose visit does not exist).
- **A note in `PROJECT_CHARTER.md`** — one sentence — that an order line belongs to the visit it was ordered on, for its whole life.

## Out of scope

- **Any change to `order_item.menu_item_id`.** That is feature **537** — filed, and its own *Out of scope* lists `order_item.visit_id`? ⭐ **NO — 537's out-of-scope list enumerates every other column and never names `visit_id`.** ⭐ **That omission is the reason this slice exists**, and it is recorded in *Evidence*.
- **Any change to `order_item.qty`.** Features **456** and **531**.
- **Any change to `order_item.unit_price`.** Features **444** and **523**.
- **Any change to `order_item.status`, `fired_at`, `ready_at` or `served_at`.** Features **379** and **452**.
- **Any change to `order_item.course`, `notes`, `Batch.qty_start`, `Batch.notes`, `Batch.photo_url`, `MenuItem.photo_url` or `MenuItem.is_prepared`.** Feature **550**.
- **Any change to `StockEntry.ref_order_item_id`.** Feature **426**.
- **Any change to `Visit`, `Bill`, `Table`, `Batch`, `MenuItem`, `StockEntry`, `Shift` or `DerivedTip`.** ⭐ **In particular, this slice does NOT add a `CHECK` to `visit` — that is feature 563, filed by this same pass.**
- **Any new table, any migration framework, any new dependency.**
- **Any change to `index.html`.** Feature **08**'s scope and a thirteen-way collision zone (features 465/466/467/474/475/476/484/487/489/509/511/516).
- **Any change to `PROJECT_CHARTER.md`'s P0 rows** — the charter already names the order line and the visit; this slice adds one sentence of discipline, not a new requirement.
- **Any data repair.** This slice adds a constraint; it does **not** rewrite an existing row to make it apply.

## Description

### The defect, as observed on 2026-12-02

**Shape (c) — missing inverse edge.** `order_item.visit_id` **is written** by the ORM (it is a required field of the row) and **is read** by everything that asks *"which table is this dish on?"* — the bill's membership (feature **435**), the ticket (feature **379**), the ledger's coherence rule (feature **441**) — and **there is no constraint edge connecting the write to the read.** The database does not know that the edge, once made, is meant to be permanent.

**Shape (b) — omission.** The row has no rule about its own identity.

### Why this column and not another

The corpus's own convention has settled the shape of this family: **a fact that changes after the row exists must leave a record** (feature **523**'s `previous_price` column *"preserves one change and loses the second"* → an event table; feature **537**'s `OrderItemDishChange`; feature **538**'s `VisitTableChange`; feature **539**'s `VisitServerChange`; feature **550**'s correction path with the original retained).

⭐ **But `visit_id` is a different case from all of those, and the difference is what makes it a `CHECK` rather than an event table:**

| column | what a change MEANS | mechanism the corpus chose |
|---|---|---|
| `order_item.menu_item_id` | the waiter corrected the dish | an **event** (537) — the change is a fact worth recording |
| `visit.table_id` | the party moved tables | an **event** (538) — a real, legitimate re-seating |
| `visit.server_id` | a different server took over | an **event** (539) — a real, legitimate handover |
| **`order_item.visit_id`** | ⭐ **the line was ORDERED against the wrong visit** — a **mistake**, not a legitimate event | ⭐ **a `CHECK` — the change should be IMPOSSIBLE, so there is nothing to record** |

⭐ **This is feature 91's fifth finding shape, in its purest form: *a written rule and a mechanism that cannot carry it*.** The rule is *"a dish belongs to the table it was ordered on."* A `CHECK` carries it exactly, because there is no "before" to record — **the premise is that there is never an "after".**

⭐ **And there is a stronger reason still, which is that the other mechanisms do not fit here.** A `CHECK` is the only rule that **cannot be forgotten by a writer who does not know it exists**, and LE31's write paths are about to multiply: feature **430** creates the insertion-time helper for a future orders router, feature **379** creates the transition writer, feature **421** creates the ledger's write path, feature **417** owns the ledger's actor. **None of them is `seat_party`, and none of them is the orders router — because the orders router does not exist yet.**

### The consequence, stated concretely

A line that moves visits **keeps its own `unit_price`**. Feature **444** established that the line's price is a **snapshot** — *"the line's price is a snapshot, exactly as feature 444 already established"* — and feature **537** re-affirms it: *"`unit_price` equals the **new** dish's price at the time of the change and is not re-derived later."*

⭐ **So when a line moves to another visit, the money moves with it — and it is the right money for the wrong table.** The bill for visit 2 now contains a dish that was ordered at visit 1, priced at visit 1's dish price. ⭐ **Nothing in the schema or the corpus records that this happened, because nothing forbids it.**

**And the kitchen is not told.** The line's `status` is untouched by the move, so a line that was `new` stays `new`, and a line that was `preparing` stays `preparing`. ⭐ **A dish can be transferred to a table whose cook has not been told, while remaining in the state that means "not yet fired".**

### The rule this slice states

⭐ **A line's `visit_id` is set once, at creation, and never changes.** If the line was ordered against the wrong visit, the answer is **not to move the line** — it is to cancel it and order it again (feature **502** owns the shipped screen's removal behaviour, and feature **459** owns what a cancelled line does to the subtotal). ⭐ **This slice does not change either of those; it states which one is the answer to "the line is on the wrong visit".**

## Data model

**No column changes.** **No new column, no new table, no type change, no nullability change.**

**One constraint, added to `class OrderItem`:**

```python
class OrderItem(SQLModel, table=True):
    __tablename__ = "order_item"
    # ... existing columns unchanged ...

    __table_args__ = (
        # A line belongs to the visit it was ordered on, for its whole life.
        # The rule is "never changes", so there is no "before" to record:
        # this is a CHECK, not an event table.  Compare features 537/538/539,
        # which own EVENTS because those changes are legitimate.
        CheckConstraint(
            "visit_id = OLD.visit_id",     # <-- see the note below
            name="ck_order_item_visit_id_immutable",
        ),
    )
```

⭐ **THE MECHANISM IS THE IMPLEMENTER'S DECISION AND THIS CONTRACT NAMES THE CONSTRAINT ON IT, NOT THE SYNTAX.** `OLD.` is **Postgres-specific** and **not available in a SQLite `CHECK` constraint** — SQLite forbids subqueries and non-deterministic references inside `CHECK`, and `OLD` is not in scope there. ⭐ **The implementer must therefore choose, and record the choice, between:**

1. **A trigger** (the portable-to-both-engines form feature **413** is the corpus's authority on) — ⭐ **the trigger must fire on `UPDATE OF visit_id`, not on every UPDATE**, or it will reject ordinary updates to `qty` and `status`; **or**
2. **An application-layer guard** in the write helper — ⭐ **which is weaker, and the implementer must say so explicitly in the commit message**, because an app-layer guard is exactly the shape that feature **404** recorded as *"corruption that is silent"*.

⭐ **The contract does NOT prescribe the syntax, because a `CHECK` that references `OLD` does not exist in SQLite and the implementer must not discover that after writing it.** The **rule** is fixed; the **mechanism** is the implementer's, and the implementer records it.

**⭐ THE NULL-SEMANTICS TRAP.** `visit_id` is a **required, `NOT NULL`** column in the shipped schema, so the rule is never vacuously true through a NULL. ⭐ **But the implementer must state that in the commit message** — if a future feature makes `visit_id` nullable, a `CHECK` that evaluates to `UNKNOWN` **passes** (feature **91**'s shape) and the rule would silently stop firing.

**⭐ THE COMPARISON MUST BE PLAIN.** No `strftime`/`typeof` expression — that is SQLite-only and therefore a dev/prod divergence (feature **453**'s subject).

## Implementation steps

1. **Choose and record the mechanism** — trigger vs. application-layer guard — following feature **413**'s guidance if 413 has landed. ⭐ **If 413 has not landed, this slice must state where it puts the trigger DDL and must not create a second convention.**
2. **Implement the rule** so that it fires on an `UPDATE` that changes `visit_id` and **not** on an `UPDATE` that leaves it alone.
3. **Create the database and read the rule back** — the census must show the constraint or trigger present. ⭐ **This read-back is the acceptance evidence**; a rule that is declared but not created is not a rule.
4. **Write the regression tests** (see *Verification protocol* in the HANDOFF), **including the negative control**.
5. **Add one sentence to `PROJECT_CHARTER.md`** recording that an order line belongs to the visit it was ordered on, for its whole life.
6. **⚠️ Do NOT touch `visit` in this slice.** Feature **563**, filed by this same pass, adds the party-triple constraint. **Two slices, two tables, two rules — they must not be merged.**

**Files touched:** `backend/app/models.py` **or** a new trigger module (depending on the mechanism chosen), the test file, and `PROJECT_CHARTER.md` (one sentence).

**NOT touched:** `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `index.html`, `class Visit`, every other model class, and every file outside the list above.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **This is deliberate and is worth stating: a line that moved visits would NOT produce a Telegram message today, because the ticket is fired by the line's status transition, not by its visit.** The absence of a message is precisely why the defect is silent.

## Dependencies

| feature | relationship |
|---|---|
| **537** (`order_item.menu_item_id`) | ⭐ **The direct neighbour — a different column, the same row.** 537 owns the dish; **this slice owns the line's owning visit.** ⭐ **537's *Out of scope* enumerates `qty` (456/531), the price (444/523), the status log (379/452), the ledger coherence rule (441), `ref_order_item_id` (426), the catalogue's fields (431/458) and `MenuItem` — and never names `visit_id`.** **Neither slice may be merged into the other; they touch the same table and must both hold.** |
| **435** (bill line membership) | ⭐ **The reader.** 435 owns *which lines a bill charged*. **This slice owns whether a line can change which visit it belongs to** — and therefore which bill it lands on. ⭐ **The interaction is real and the implementer must state it: 435's membership is computed from `order_item.visit_id`, so a mutable `visit_id` makes 435's membership unstable.** **This slice must land before or with 435**, or 435 must not rely on the edge being permanent. |
| **441** (ledger coherence: `batch.menu_item_id == order_item.menu_item_id`) | ⭐ **The reader.** 441's rule reads `order_item.menu_item_id`. This slice owns `visit_id`. **Different columns, same row — independent rules, both must hold.** |
| **459** (a cancelled line is still on the bill) / **502** (the shipped screen's removal) | ⭐ **These are the ANSWER to "the line is on the wrong visit"** — cancel and re-order, rather than move the line. **This slice does not change either; it states which they are.** |
| **379** / **452** (the status transition and its timestamps) | Own the line's state. **A line that moves visits keeps its state** — this slice does not touch it, and the implementer must not let a visit change alter the status. |
| **430** (insertion time) / **431** (menu category) / **444** / **456** / **523** / **526** / **531** / **533** / **537** / **538** / **539** / **550** / **556** | Each owns a different column of a different row. **None conflicts; none may be merged.** |
| **413** (database triggers) | ⭐ **The mechanism authority**, if this slice chooses a trigger. **Read it BEFORE choosing.** |
| **404** (CHECK constraints on silent-corruption columns) | ⭐ **UPSTREAM-OF-FILED-WORK.** 404 establishes that LE31's storage layer does not enforce CHECK constraints today and owns the CHECK discipline on the money/`qty_delta` columns. ⭐ **This slice should land after or with 404** — but ⭐ **404's scope does not name `order_item`**, so **this is a new table, not an extension of 404.** |
| **421** (the `StockEntry` linter) / **417** (the ledger's actor) / **426** (`ref_order_item_id`'s FK) | Not extended here. |
| **563** (the party triple, same pass) | ⭐ **SIBLING — a different table.** 563 owns `visit`'s party triple; this slice owns `order_item.visit_id`'s immutability. **They must not be merged**, and **neither depends on the other.** |

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should a line's `visit_id` be immutable, or should a move be a permitted EVENT?** ⭐ **Recorded default: immutable.** The reason is stated in *Description* — a move is a *mistake*, not a legitimate event, and features 537/538/539 show the corpus's event mechanism is for legitimate changes. ⭐ **If the owner overrides this, the mechanism changes with it**: the answer becomes an event table (like `OrderItemDishChange`), not a `CHECK`, and **the implementer must not ship a `CHECK` against an owner decision that has gone the other way.**
2. **Should the rule forbid the change at `UPDATE` only, or also forbid a line whose `visit_id` points at a **closed** visit?** ⭐ **Recorded default: `UPDATE` only.** ⭐ **The closed-visit rule is a DIFFERENT question** — feature **415** owns the bill-closes-visit edge and feature **554** owns `Bill.paid_at` against the visit's span — and **this slice does not widen into it.** ⚠️ **The consequence must be stated:** after this slice, a line may still be **inserted** against a closed visit, because the constraint is about *changing* the edge, not about the edge being well-formed. **The implementer must record that gap explicitly.**
3. **Should `visit_id` be `NOT NULL`?** ⭐ **Recorded default: it already is, and this slice does not change it.** `visit_id: int = Field(foreign_key="visit.id", index=True)` is required. ⭐ **The implementer must record the dependency in the commit message** — the rule is only meaningful while the column is `NOT NULL`, because a `CHECK` evaluating to `UNKNOWN` **passes** (feature **91**'s shape).
4. **What happens to a line whose visit was deleted out from under it?** ⭐ **Recorded default: not decided here.** Executed on 2026-12-02: `DELETE FROM visit WHERE id = 1` was **ACCEPTED** (SQLite's foreign keys are off by default — feature **427**'s subject), leaving `order_item` rows pointing at nothing. ⭐ **The `ON DELETE` semantics for `visit` is feature **522**'s neighbourhood** (522 owns the *catalogue's* delete guard for `menu_item`) — **but no feature owns the *visit's* delete guard**, and **this slice does not open it.** It is recorded here so the next pass files it or discards it deliberately. ⭐ **The implementer must not widen this slice into the delete path.**
5. **Should the rule also protect `order_item.id` from being reused?** ⭐ **Recorded default: no — not this slice.** The primary key is the row's identity and is the ORM's business.

## Why this matters

**Because the kitchen can be told about a dish that is not on the table it was fired for, and nothing anywhere records that the dish was moved.**

The failure mode is quiet, and it is quiet **because of the status**. A line is `new`. Nobody has fired it. The kitchen does not know about it. Then the line's `visit_id` is re-pointed at another table — by a migration script, by a fixture loader, by a future write path that does not know the edge was supposed to be permanent — and now:

- **The bill for table T2 contains a dish that was ordered at table T1**, at T1's dish price, which the line carries as a snapshot (feature **444**).
- **The ticket for table T2 names a dish the T2 cook never received**, if the line was already `preparing`.
- **The line is still `new`**, so **no Telegram message was sent** and **the kitchen is not waiting for it** — the dish is on two tables' worth of paper and in neither kitchen's queue.
- **Nothing records the move**, because there is no event table for it, because the corpus's event mechanism was never applied to this column.

⭐ **And the asymmetry that makes it worse: every OTHER column of this row has a rule.** The dish cannot be swapped after the kitchen acts on it (537). The quantity's sign and size are pinned (456, 531). The price is a snapshot that does not drift (444). The status has a transition log (379, 452). The timestamps are ordered (452, 556). **The one column that says *whose table this is* has no rule at all** — and it is the column with the most money behind it.

**⭐ AND THE CORPUS'S OWN LIST PROVES THE GAP.** Feature **537**'s *Out of scope* is a careful enumeration of every `order_item` column and every neighbouring feature — and `visit_id` is **not in it**, because 537 had no reason to name a column it did not own. Feature **430** mentions `order_item.visit_id` eight times, but only as the **parent** of the line it is timing. Feature **435** mentions it seven times, but only as the **filter** that selects a bill's lines. **Every mention is a use; none is an ownership.** That is the whole signature of an unowned instance, and it is the same signature the corpus has learned to read.

## Evidence

**First-party, executed on 2026-12-02** (`/opt/data/le31-brainstorm-2026-12-02-scripts/probe3.py`, re-runnable):

- `UPDATE order_item SET visit_id = 2 WHERE id = 1` → **rowcount=1, err=None — ACCEPTED.**
- Read back: `order_item 1 → visit 2`; **visit 1's lines: 0; visit 2's lines: 2**; the line's `unit_price` still **14**; the line's `status` still **`new`**.
- The foreign key **is** declared (`foreign_key="visit.id"`), so a line pointing at a **non-existent** visit is refused — but the existing visit can be **exchanged** freely.

**The shipped schema, read:** `backend/app/models.py`, `class OrderItem` — `visit_id: int = Field(foreign_key="visit.id", index=True)`. **No `__table_args__`, no `CheckConstraint`.**

**The corpus sweep** (1,143 files: 596 feature contracts + 547 HANDOFFs):

| pattern | files | hits | reading |
|---|---|---|---|
| `order_?item.{0,60}visit_?id.{0,60}(mutab\|rewrit\|chang\|updat\|immutab)` | **0** | **0** | ⭐ **no feature owns the rule** |
| `visit_?id.{0,60}(mutab\|rewrit\|chang).{0,60}order_?item` | **0** | **0** | ⭐ **no feature owns the rule** |
| `order_?item.{0,50}visit.{0,50}(immutab\|owning\|belongs to)` | **0** | **0** | ⭐ **no feature owns the rule** |
| `which visit.{0,40}(line\|order\|dish)` | **0** | **0** | ⭐ **no feature owns the rule** |
| `line.{0,40}(moved\|re-?point).{0,40}visit` | 1 | 1 | feature **538** — about `visit.table_id`, a **different column** |
| `(move\|re-?point\|transfer).{0,40}(line\|order_?item).{0,40}(visit\|table)` | 4 | 4 | features 268 / 436 / 474 / 502 — **no owner** |
| `order_?item.{0,60}visit_?id` | 19 | 22 | ⭐ **22 uses, 0 owners** — features 430 (8), 435 (7), 459 (8), 537 (1), 441 (1), 379, 392, 2 … |

⭐ **THE DECISIVE READING — every mention is a USE, none is an OWNERSHIP.** Feature **537** mentions `order_item.visit_id` **once**, and its *Out of scope* enumerates `qty`, the price, the status log, `ref_order_item_id`, the ledger coherence rule, `MenuItem.name`/`category`/`unit` and `MenuItem` as a whole — **and never names `visit_id`.** Feature **430** uses it as the parent of the timed line. Feature **435** uses it as the filter that selects a bill's lines. Feature **441** uses it nowhere for ownership.

**⭐ THE NEIGHBOUR'S OWN WORDS, READ BEFORE PICKING:**

- **537's *Out of scope*:** *"**`order_item.menu_item_id`.** That is **feature 537** … ⭐ **This slice is a *different column**"* — and the enumeration that follows never names `visit_id`.
- **537's *Description*:** *"The line's price is a **snapshot**, exactly as feature **444** already established"* — which is why the money moves with the line.
- **430's *Scope*:** *"**The `fired_at` / `ready_at` / `served_at` trio is NOT touched.**"* — and `visit_id` is not in scope there either.
- **435's *Out of scope*:** *"**`Visit.party_size` / `Table.seats`.** Features **414** and **423** own them."* — the neighbours are careful about naming what they do **not** own, and none of them names `visit_id`.
- **459's *Out of scope*:** *"Feature **502** establishes that a cancelled line is *not* a billable line"* — the corpus's stated answer to a mis-ordered line.

**⭐ THE CANDIDATES THIS PASS REJECTED, AND WHY (recorded so the next pass does not re-probe them):**

| candidate | rejected because |
|---|---|
| the catalogue's delete/retire path | ⭐ **OWNED** — feature **522** and feature **438**. 522's *Open questions* 1 records a **recorded default**, so there is **no unrecorded default** to pick. |
| `StockEntry.ref_order_item_id` has no foreign key | ⭐ **OWNED** — feature **426**, titled for it. Executed to confirm the defect is real (`ref_order_item_id = 9999` **ACCEPTED**, `order_item 9999` does not exist) — **but it is already filed.** |
| `menu_item.is_prepared` mutability | ⭐ **OWNED** — feature **550** lists it and then **excludes it by recorded default** (*"`is_prepared` is **EXCLUDED** from this slice's immutability rule"*). |
| the shipped seat form's `children` bound | ⭐ **OWNED** — feature **466**. |
| the shipped seat handler's party arithmetic | ⭐ **OWNED** — feature **466** (*the form's bounds*) and feature **486** (*the capacity check*). ⭐ **Note the direction of each:** 466 bounds the *form*; 486 checks *capacity*; **neither checks the triple's internal arithmetic**, which is feature 563's subject. |
| `visit.adults` / `visit.children` mutability | ⭐ **OWNED** — feature **423** owns the composition rule and **533** owns `party_size`'s mutability; ⭐ **and 423's *Open questions* 2 is the invitation that feature 563 answers.** |
