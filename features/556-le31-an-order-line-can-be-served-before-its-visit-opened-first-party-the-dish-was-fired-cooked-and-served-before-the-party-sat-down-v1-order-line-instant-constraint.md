# Feature 556 — An order line can be served before its visit opened: `OrderItem.fired_at` is unconstrained against `Visit.opened_at`, and the dish was fired before the party sat down

> **Pick C of Daily Brainstorm 2026-11-30 (113th daily-brainstorm pass).** **FIRST-PARTY — the defect is in LE31's own schema, and it is proved by EXECUTION against LE31's real schema**, not by reading.
>
> `backend/app/models.py`, `class OrderItem`, verbatim (lines 142–155):
>
> ```python
> class OrderItem(SQLModel, table=True):
>     __tablename__ = "order_item"
>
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
> **An order line belongs to a visit (`visit_id`, a foreign key). The line's three timestamps and the visit's two are in no relation to each other.**
>
> **Executed against LE31's real schema** (`SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with one table, one server, one menu item, and one visit opened `2026-11-30 12:00Z`):
>
> ```
>   order_item.fired_at  = 2026-11-30 11:00:00    (ONE HOUR BEFORE the visit opened)
>   order_item.ready_at  = 2026-11-30 11:30:00
>   order_item.served_at = 2026-11-30 11:45:00
>   order_item.status    = 'served'
>   ->  ACCEPTED
>   visit.opened_at      = 2026-11-30 12:00:00
> ```
>
> **⭐ TWO NUMBERS THAT MUST AGREE, AND THEY DISAGREE.**
>
> | number | value |
> |---|---|
> | the line's gap to the visit it belongs to, `order_item.fired_at − visit.opened_at` | **−1.0 hours** |
> | the line's own ticket wait, `ready_at − fired_at` | **+30.0 minutes** — the *intra-line* number is well-formed |
>
> **⭐ AND THE CONSEQUENCE IS NOT "A MISDATED LINE" — IT IS "THE DISH WAS FIRED, COOKED AND SERVED BEFORE THE PARTY SAT DOWN."** All three of the line's timestamps precede the visit's opening. Feature **452** owns the *intra-line* coherence rule (`fired_at ≤ ready_at ≤ served_at`) and its two `CHECK` constraints — **the parent's probe executed 452's three proposed constraints and confirmed they reject all six out-of-order mutations**. **They are working.** What they cannot see is that the whole line sits **before the visit exists**.
>
> **⭐ AND THE CONSEQUENCE IS SILENT IN THE ONE PLACE THAT MATTERS MOST.** Feature **09** (`le31-kitchen-delay-visibility`) owns ticket aging — *the kitchen board's "how long has this been waiting" number*. Executed: the line's own wait is **+30.0 minutes**, a perfectly ordinary number. But the **absolute** number — how long the dish has been outstanding relative to when the party arrived — is **negative**. The kitchen board shows a dish that has been waiting half an hour, for a table that had not yet been seated.
>
> **⭐ AND NO FEATURE OWNS IT.** Feature **452**'s own *Out of scope* states, verbatim:
>
> > *"**No change to the shape of `OrderItem`.** `status`, `fired_at`, `ready_at` and `served_at` all stay exactly as they are. This feature adds the **rule** that makes them mean one thing."*
>
> and its rule (line 135) is, verbatim:
>
> > *"And the timestamps must be **monotonic**: `fired_at ≤ ready_at ≤ served_at`."*
>
> **That is a rule about one row. It says nothing about the row's relation to the visit it belongs to.** Feature **452**'s *Adjacent work — recorded, NOT picked* section is explicit that the cross-table case was not taken:
>
> > *"**`Visit.closed_at` is unconstrained against `opened_at`** … **Neither owns the ordering constraint. Recorded, not picked** — a visit's duration is a different fact from a line's state."*
>
> And feature **542**'s HANDOFF says, verbatim:
>
> > *"**`order_item`'s `fired_at` / `ready_at` / `served_at`** — the same class on the order line. Feature **452** owns the *status ↔ timestamps* rule; the timestamps' own ordering and mutability is a separate question, recorded in 452's *Adjacent evidence*. **Not taken.**"*
>
> **⭐ AND THE CORPUS HAS ZERO CROSS-TABLE TIMESTAMP-ORDERING RULES.** A pair-wise sweep over every cross-table timestamp pair crossed with relational language returned **four** timestamp-ordering rules in the whole corpus, and **all four are same-table**: **452** (`order_item`, intra-row), **542** (`visit`), **543** (`batch`), **544** (`shift`). **The order line's instants against the visit's instants — the case 452's rule sits one row away from — is the one nobody wrote.**
>
> **⭐ AND 452's OWN OWNERSHIP STATEMENT ADMITS THE GAP.** Feature **542**'s contract says, verbatim:
>
> > *"**`OrderItem`'s timestamps** (`fired_at`, `ready_at`, `served_at`). Feature **452** owns their ordering; the same class of defect on the line is **452's**, not this slice's."*
>
> — **452 owns their ordering *within the line*.** This slice owns their ordering *against the visit*. **Different rule, different rows, different mechanism.**

## Goal

**Make it impossible to store an `OrderItem` whose first timestamp precedes the `opened_at` of the visit it belongs to, so that a dish cannot be fired, cooked and served before the party it was ordered for arrived.**

The single sentence this feature exists to make true: *nothing is cooked for a table that is not yet seated.*

## Scope

- A **database-level rule on `order_item`** that refuses a row whose earliest non-null timestamp precedes the `opened_at` of the visit it references.
- The rule in the **portable subset** that behaves identically on SQLite (LE31's dev database, charter §3.1) and Postgres (production).
- One **regression test** that fails on today's schema and passes on the fixed one.
- One **documented note** in `PROJECT_CHARTER.md` §4 recording that an order line cannot predate its visit.

## Out of scope

- **The intra-line coherence rule** (`status` ↔ timestamps, and `fired_at ≤ ready_at ≤ served_at`). That is **feature 452**, and it owns it completely — the parent's probe executed 452's three proposed `CHECK` constraints and confirmed all six out-of-order mutations are rejected. **This slice does not add, modify or re-implement 452's rule, and does not change 452's constraint names.** 452's *Out of scope* says, verbatim: *"**No change to the shape of `OrderItem`.** `status`, `fired_at`, `ready_at` and `served_at` all stay exactly as they are."* — **this slice changes none of them either; it adds a rule about the row's relation to another table.**
- **The timestamps' own mutability** — whether `fired_at` can be rewritten after the line exists. Feature **452**'s HANDOFF records it as *"a separate question … Not taken."* **This slice does not own it** (see *Open questions* 3).
- **The order line's dish and course.** Feature **537** owns `order_item.menu_item_id`'s mutability; feature **550** owns `order_item.course`'s. **Not touched.**
- **The order line's quantity.** Feature **531**. **Not touched.**
- **The status transition log and the actor.** Feature **379**. **Not touched.**
- **`OrderItem` has no `by_user_id`.** Feature **379** records it. **This slice does not add an actor column.**
- **The `StockEntry` write path and the ledger's append-only rule.** Features **421** and **470**. **Not touched.**
- **The bill's membership of order lines.** Feature **435**. **Not touched.**
- **An order line added to a closed, already-paid visit.** That is **feature 436** (the active-visit write guard) — feature **453**'s *Adjacent work* records it: *"**An order line can be added to a closed, already-paid visit** — **owned by feature 436** … **Not re-picked.**"* **This slice is a different rule** — it constrains a line's *instant* against the visit's *opening*, not the *act of adding* the line. **Do not bundle.**
- **Ticket aging.** Feature **09** owns it. **This slice does not change what the kitchen board displays** — it only ensures that the instants the board reads were possible.
- **`Visit.closed_at` vs `Visit.opened_at`.** That is **feature 542**. **`Batch.expires_at` vs `Batch.prepared_at`.** That is **feature 543**. **`Bill.paid_at` vs the visit's span.** That is **feature 554**. **Do not bundle any of them.** ⭐ **The three are deliberately landed as three separate slices** — three different tables, three different rules, three different owners — and this slice's *Open questions* 5 explains why they must not be merged.

## Description

### The defect

`OrderItem.visit_id` is a foreign key to `visit.id`. The line is *about* a visit — it is the food that visit ordered. It carries three instants (`fired_at`, `ready_at`, `served_at`) and the visit carries two (`opened_at`, `closed_at`).

**Feature 452's rule keeps the line's three instants in order relative to each other. Nothing keeps them in order relative to the visit.** The corpus has closed the intra-row half of this question with three `CHECK` constraints and has left the cross-row half open.

The result is a line that describes a complete, well-formed, perfectly ordinary *kitchen* event — fired at 11:00, ready at 11:30, served at 11:45, a 30-minute ticket wait, `status = 'served'` — for a party that **was not at the table until 12:00**.

### The mechanism

A **trigger on `order_item`** (the portable form — see *The mechanism*, below, for why a subquery `CHECK` does not work):

```sql
CREATE TRIGGER trg_order_item_not_before_visit_opened
BEFORE INSERT OR UPDATE ON order_item
FOR EACH ROW
BEGIN
    SELECT CASE
        WHEN (SELECT v.opened_at FROM visit v WHERE v.id = NEW.visit_id) IS NOT NULL
         AND COALESCE(NEW.fired_at, NEW.ready_at, NEW.served_at) IS NOT NULL
         AND COALESCE(NEW.fired_at, NEW.ready_at, NEW.served_at)
             < (SELECT v.opened_at FROM visit v WHERE v.id = NEW.visit_id)
        THEN RAISE(ABORT, 'order_item precedes the visit it was ordered for')
    END;
END;
```

**⚠️ THE `COALESCE` IS THE RULE, NOT A SHORTHAND.** The line's three instants are independently nullable, and a line may legitimately carry only `served_at` (a line that was served without a `fired_at` — 452's own scenario table allows this shape under its status rule). The rule this slice states is *"**no instant on the line may precede the visit's opening**"*, so it must be tested against **every** non-null instant on the line, not just the first one in column order. **`COALESCE` picks the earliest in *column* order, not in *time* order** — and a line with `fired_at = NULL, ready_at = 11:00, served_at = NULL` would have its `ready_at` tested (correctly), but a line with `fired_at = 13:00, ready_at = NULL, served_at = 11:00` would be tested on `fired_at` alone and its `served_at` would escape.

> **⚠️ THEREFORE: the implementer must test all three instants, not one.** The portable form is three separate comparisons in the trigger body:
> ```sql
> AND (NEW.fired_at  IS NOT NULL AND NEW.fired_at  < v.opened_at
>  OR NEW.ready_at  IS NOT NULL AND NEW.ready_at  < v.opened_at
>  OR NEW.served_at IS NOT NULL AND NEW.served_at < v.opened_at)
> ```
> **The regression test must include a case where only the *latest* instant precedes the visit's opening** — that is the case a `COALESCE`-on-`fired_at` implementation silently allows.

**⚠️ SUBQUERIES IN `CHECK` CONSTRAINTS ARE NOT PORTABLE.** SQLite **does not** permit a subquery inside a `CHECK` constraint; Postgres **does**, with a different evaluation guarantee. **The portable form is a TRIGGER.** Feature **413** (`le31-database-triggers-as-the-only-mechanism-that-cannot-be-bypassed`) is the corpus's authority on triggers and **must be read before this is implemented**.

> **⚠️ THE ALTERNATIVE, AND WHY IT IS NOT THE ONE CHOSEN — a denormalised `visit_opened_at` on `order_item`.** Adding `order_item.visit_opened_at` would make a plain intra-row `CHECK` possible. **It is rejected** because it creates a **second copy of a fact that lives in another table** — the shape feature **471** filed against `Batch.qty_remaining` and feature **435** filed against `Bill.subtotal_items`. A copy of `visit.opened_at` on `order_item` would drift whenever the visit's opening were rewritten — and **nothing owns `Visit.opened_at`'s mutability either** (feature 542's *Open questions* 5 says so verbatim).

**⚠️ THE NULL-SEMANTICS TRAP (feature 91's shape).** A `CHECK` constraint evaluating to `NULL`/`UNKNOWN` **passes** in SQL three-valued logic. The trigger must write the NULL case **explicitly**, rather than relying on a comparison against a NULL yielding NULL. `OrderItem.fired_at` / `ready_at` / `served_at` are all nullable by design, so this trap is the ordinary case here, not the exception.

**⚠️ THE CROSS-ENGINE-TYPE TRAP.** `OrderItem.fired_at` / `ready_at` / `served_at` and `Visit.opened_at` are all `DateTime(timezone=True)` → `DATETIME` on SQLite, `TIMESTAMPTZ` on Postgres. Feature **453** proved by execution that **SQLite silently drops the UTC offset** on these columns. The comparison must use a **plain comparison**, never a `strftime`/`typeof` expression (those are SQLite-only, and feature **453** already proved that a SQLite-only expression is a dev/prod divergence).

**⚠️ THE `default_factory` DOES NOT APPLY HERE.** All three of the line's instants default to `None`, not to `utcnow` — they are set by the transition path (feature **379**'s helper). **The defect is reachable only through an explicit value**, which means it is reachable through a migration, an import, a back-fill, or a direct SQL client — **exactly the writers an application-level rule does not constrain** (feature **470**'s precedent).

### Why a trigger (or an equivalent database-level rule) and not a write-path guard

1. **The write path is feature 379's, and it does not exist yet** as a rule about the visit's opening. **A write-path guard protects a path that does not exist.**
2. Feature **470** established the corpus's precedent: LE31's invariants are upheld **vacuously** until something enforces them, and a rule in the *application* does not constrain a *migration script*, a `psql` shell, or a direct SQL client.
3. Feature **421** made the same argument for the ledger.

**Both mechanisms are compatible.** The recommendation: **the database-level rule lands first**, because it holds when the write path does not exist; a write-path guard, if 379 later adds one, is a *better error message* on top of the same rule.

## Data model

**No new table. No new column. One database-level rule.**

**Mechanism A — trigger (portable, recommended):** the trigger in *The mechanism* above, with the three-comparison form.

> **⚠️ `RAISE(ABORT, ...)` is SQLite syntax.** Postgres's equivalent is `RAISE EXCEPTION` inside a PL/pgSQL trigger body. **The trigger body must be written per dialect, and the regression test must run on both engines** — or the implementation must use whichever dialect-agnostic facility the project already uses. **Read feature 413 first.**

**Mechanism B — deferred to feature 413.** If 413 has already introduced a trigger family, this slice adds **one trigger in 413's pattern** and nothing else. If 413 has not, this slice's *Open questions* 1 asks the owner to choose between introducing the family here and deferring the slice until 413 lands. **This slice must not invent a second trigger convention.**

**Effect on the DDL** (read back from the created database after this change): the `order_item` table gains no `CHECK` — the enforcement lives in `sqlite_master`'s trigger rows. **The regression test must assert the *behaviour*, not the declaration form**, so it stays valid whichever mechanism is chosen.

**⚠️ THE CONSTRAINT CENSUS IS ALREADY AT ZERO.** The parent's probe read back the created schema: **10 tables, 0 `CHECK` constraints, exactly one `UNIQUE` constraint (`bill.visit_id`)** — the same census features **470** and **543** recorded. **This is the first cross-table enforcement in LE31's schema.**

## Implementation steps

1. **Read feature 413 first** and decide mechanism A or B; record the decision in the commit message.
2. **Write the regression test FIRST.** It must fail on today's schema and pass on the fixed one:
   - a line on a visit opened `2026-11-30 12:00Z` with `fired_at = 2026-11-30 11:00Z` → **REJECTED**;
   - a line on a visit opened `2026-11-30 12:00Z` with `fired_at = 2026-11-30 12:00Z` → **ACCEPTED** (the boundary — equal is not before);
   - a line on a visit opened `2026-11-30 12:00Z` with `fired_at = 2026-11-30 13:00Z` → **ACCEPTED**;
   - a line with **no** timestamps at all (`status = 'new'`) → **ACCEPTED** (**this is the case a badly-written rule would reject**, and it is the common case today);
   - ⭐ **a line with `fired_at = NULL`, `ready_at = 11:00`, `served_at = NULL`** on a visit opened at 12:00 → **REJECTED** (the `COALESCE`-escape case);
   - ⭐ **a line with `fired_at = 13:00`, `ready_at = NULL`, `served_at = 11:00`** on a visit opened at 12:00 → **REJECTED** (the latest-instant-escapes case — **the case a `COALESCE`-on-`fired_at` implementation silently allows**);
   - a line whose `visit_id` does not exist → the FK refuses it (the trigger's `SELECT` yields NULL and the rule is vacuously true).
3. **Add the trigger** (or the chosen mechanism).
4. **Verify the behaviour** by executing the seven cases above against the rebuilt schema, not by reading the source.
5. **Add the charter note** — a sentence in `PROJECT_CHARTER.md` §4 recording that an order line cannot predate its visit.
6. **Do not touch** `routers/`, `models.py`'s other classes, `index.html`, `visit`, `stock_entry`, or any feature contract.
7. **Run the whole test suite** and confirm the new test is the only new failure before the fix and the only new pass after it.

## Telegram interaction if any

**None.** This slice adds no Telegram surface, no bot command, and no message. It is a database-level rule and a test.

## Dependencies

- **Feature 452** (`le31-an-order-line-can-be-served-and-still-say-it-is-new`) — **the sibling slice** on `order_item`, and the feature that owns the *intra-line* half of this rule. 452's three `CHECK` constraints are working (the parent's probe executed them). **This slice does not touch them.** **452 must land first, or in the same PR** — 452 establishes that a line's own instants are coherent; this slice extends the coherence to the row's relation with its visit. 452's *Open questions* and the timestamps' mutability are **not answered here**. **Do not merge the two slices** — 452 is intra-row, this is cross-row.
- **Feature 379** (`le31-order-item-transition-actor-and-append-only-log`) — **the writer this rule feeds.** 379 owns the transition helper that sets `status` and the matching timestamp. **379 must land first, or in the same PR.** Name 379 in the PR description. **No change to 379.**
- **Feature 542** (`le31-a-visit-can-close-before-it-opened`) — **the sibling slice** on `visit`. 542's HANDOFF places the order-line timestamps in *"the same class on the order line"* and declines them; 542's `ck_visit_closed_after_opened` is a *single-table* constraint and does not join to `order_item`. **Do not merge them.** **542 must land first, or in the same PR.**
- **Feature 413** (`le31-database-triggers-as-the-only-mechanism`) — **read this before choosing the mechanism.** It owns the corpus's argument that a database trigger is the only mechanism that cannot be bypassed, and it is the precedent for the trigger family this slice may use. **No change to 413.**
- **Feature 453** (`le31-sqlite-silently-drops-the-utc-offset`) — **read this before writing the comparison.** It is the authority on the SQLite `DATETIME` offset behaviour and holds the "eight `datetime` columns" inventory — **the only first-party corpus mention of the order-line timestamps near a temporal word**, and which is a **column inventory, not a rule**. **No change to 453.**
- **Feature 436** (`le31-…-active-visit-write-guard`) — owns the *act of adding* an order line to a closed, already-paid visit. **A different rule.** **Do not bundle.**
- **Feature 09** (`le31-kitchen-delay-visibility`) — owns ticket aging and the kitchen board. **This slice does not change what the board displays**; it only ensures the instants the board reads were possible. **No change to 09.**
- **Feature 471** (`le31-the-stored-batch-qty-remaining-and-the-charter-formula-disagree`) — the precedent against **denormalising** `visit.opened_at` onto `order_item`. Read 471's *Description* before choosing mechanism B; this slice does not bundle it.
- **Feature 470** (`le31-the-append-only-stock-ledger-is-protected-by-a-docstring`) — owns the corpus's precedent for *"an invariant the database must refuse"*. **Different table, different rule — do not bundle.**

## Open questions

1. **Should the rule be a trigger, and if so — should this slice introduce the trigger family, or defer until feature 413 has?** **Recorded default: use 413's mechanism if 413 has landed; if 413 has not, introduce the trigger in the same shape 413 specifies, and state it in the commit message.** A **denormalised `visit_opened_at` column on `order_item`** is **explicitly rejected** — see *The mechanism* for the reason. **The owner may override this; if they do, the contract must record the drift risk.**
2. **Should the rule bound the line's instants from ABOVE — must a line be ordered before its visit closes?** **Recorded default: no.** A line can legitimately be added to a visit after it closes — that is exactly the case **feature 436** owns as a *write-path* guard, and bounding the instants here would decide 436's question by side effect. **This slice does not decide it.** The regression test must assert that a late `fired_at` is **accepted**.
3. **Should the line's own timestamps be rewritable after the line exists?** Feature **542**'s HANDOFF records it verbatim: *"the timestamps' own ordering and mutability is a separate question, recorded in 452's *Adjacent evidence*. **Not taken.**"* **This slice does not own it** — a different question, recorded here so the next pass files it or discards it deliberately. **It is NOT taken by this slice.** ⭐ **Note the interaction:** if `fired_at` can be rewritten, a line that was valid can become invalid — and this slice's trigger would then be the thing that refuses the rewrite. **The implementer must state whether the trigger fires on `order_item` updates (it must) and how that interacts with 379's transition log.**
4. **Should `Visit.opened_at` itself be rewritten after lines exist?** `opened_at` is equally rewritable and **no feature owns its mutability** — feature 542's *Open questions* 5 says so verbatim. **This slice does not own it.** ⭐ **Note the interaction:** if `opened_at` may be rewritten, a line that was valid can become invalid. **The implementer must state whether the trigger fires on `visit` updates too, and if not, must record that gap explicitly.**
5. **Should the three cross-table timestamp rules land as one rule or three?** **Recorded default: three.** Features **554** (`bill.paid_at` vs the visit's span), **555** (`stock_entry.at` vs `batch.prepared_at`) and **this slice** (`order_item`'s instants vs `visit.opened_at`) are three tables, three foreign keys, three rules and three owners. A single "all timestamps in the system must be ordered" rule would have to name every pair, and would be one contract with three unrelated failure modes and three unrelated rollback paths. **They are designed to land together and must not be merged.** The owner may prefer one mechanism implementing all three; if so, **the three contracts must still be filed separately** and the shared mechanism must be recorded in each.
6. **Should an already-stored impossible line be repaired on migration?** **Recorded default: this slice does not migrate data.** LE31 v1 uses `init_db()` (charter §3.2), so there is no migration path to hang a repair on; and **today no code writes `OrderItem` at all** (feature 470 records that `OrderItem(` is constructed zero times outside its own class declaration), so there is no production data with an impossible value. **If a repair is ever needed, it is a separate change** — and it must be recorded as one.

## Why this matters

**The order line is the record of a human promise: "you ordered this, we will bring it." Its timestamps are how the kitchen knows whether it is keeping that promise. The line's instants can all sit before the guest exists.**

1. **The corpus recorded the class and never the instance.** Feature **452** owns the intra-row rule and its own *Adjacent work* places the cross-row case in the *"not taken"* bucket. **This is that instance.**
2. **The corpus's entire timestamp-ordering family is intra-table, and this is the first cross-table member.** Four rules exist (452, 542, 543, 544) and all four are within one row. **The hard case — two rows joined by a foreign key — is the one that was never written.**
3. **It is the only one of the three picks that is visible to a human without trusting the restaurant.** The kitchen board shows the ticket wait. A ticket that shows **+30 minutes** for a table that had not been seated is a number a cook could read and cannot explain. (The other two picks of this pass are internal-coherence defects.)
4. **452's rule is working, and working *well*, which is exactly why the gap survives.** The parent's probe confirmed 452's three constraints reject all six out-of-order mutations. **A rule that works perfectly within a row makes the missing row-to-row rule invisible.**
5. **The cost is one rule and a test, and it is reversible.** **No new table, no new column, no route, no UI change, no migration directory** (charter §3.2 — **do not silently introduce Alembic**). **Rollback:** drop the trigger; no data is lost.

## Evidence

**Parent-run, 2026-11-30.** Full probe: `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_final.py` (Pick C section) and `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_timestamps.py` (section A, which executes feature 452's three proposed constraints); environment `/opt/data/le31-verify-2026-11-11/.venv` (`sqlmodel 0.0.48`, `SQLAlchemy 2.1.6`).

**Constraint census, read back from the CREATED database:**

```
  10 tables: app_user, batch, bill, derived_tip, menu_item, order_item,
             shift, stock_entry, table_, visit
  CHECK constraints across all ten tables : 0
  UNIQUE constraints                     : bill.visit_id   (the only one)
```

**Probe — the order line against its visit (Pick C):**

```
  C1 order_item.served_at BEFORE its own visit.opened_at         ACCEPTED
  C1 order_item.fired_at                       2026-11-30 11:00:00
  C1 order_item.served_at                      2026-11-30 11:45:00
  C1 visit.opened_at                            2026-11-30 12:00:00
  C1 derived gap (fired_at - visit.opened_at)       -1.0 hours

  C2 derived ticket wait (ready_at - fired_at)       +30.0 minutes
  C2 the dish was 'fired' before the party sat down     yes
  C3 all three order_item timestamps precede visit.opened_at   yes

  C4 NEGATIVE CONTROL line fired after the visit opened   ACCEPTED (and correct)
```

**Probe — feature 452's three proposed `CHECK` constraints, executed as written** (this is what makes the gap visible):

```
  A1 ready_at BEFORE fired_at (both set, status=ready)       REJECTED (IntegrityError)
  A2 served_at BEFORE ready_at (both set, status=served)     REJECTED (IntegrityError)
  A3 served_at BEFORE fired_at (all three set, status=served) REJECTED (IntegrityError)
  A4 fired_at NULL + ready_at in the PAST (status=ready)     REJECTED (IntegrityError)
  A5 ready_at NULL + served_at in the PAST (status=served)   REJECTED (IntegrityError)
  A6 served_at 2 days before fired_at (all three set)        REJECTED (IntegrityError)
```

**⭐ 452's rule is working.** All six intra-line mutations are refused. **The defect this slice files is outside every one of them.**

**Corpus sweep, parent-run and independently re-run, over 587 feature contracts + 540 HANDOFFs (1,127 files):** the pair-wise sweep over every cross-table timestamp pair crossed with relational language returned **four** timestamp-ordering rules in the entire corpus, and **all four are same-table** — **452** (`order_item`, intra-row), **542** (`visit`), **543** (`batch`), **544** (`shift`). **Zero cross-table rules.**

**Neighbours' own scope statements, quoted verbatim:**

- **452 (*Out of scope*):** *"**No change to the shape of `OrderItem`.** `status`, `fired_at`, `ready_at` and `served_at` all stay exactly as they are. This feature adds the **rule** that makes them mean one thing."*
- **452 (the rule, line 135):** *"And the timestamps must be **monotonic**: `fired_at ≤ ready_at ≤ served_at`."*
- **542 HANDOFF:** *"**`order_item`'s `fired_at` / `ready_at` / `served_at`** — the same class on the order line. Feature **452** owns the *status ↔ timestamps* rule; the timestamps' own ordering and mutability is a separate question, recorded in 452's *Adjacent evidence*. **Not taken.**"*
- **542 (contract, on 452):** *"Feature **452** owns their ordering; the same class of defect on the line is **452's**, not this slice's."* — **452 owns their ordering *within the line*. This slice owns their ordering *against the visit*.**

**⚠️ NOT PROVED, AND STATED PLAINLY:** the **Postgres** behaviour of the trigger was **not** executed — `psycopg` is not importable in the verification environment. The Postgres row is proved from the dialect's documented trigger semantics and the DDL rendering, **not** from a live round trip. **Do not report the Postgres behaviour as tested.**
