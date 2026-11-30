# Feature 554 — A bill can be paid before its visit opened: `Bill.paid_at` is unconstrained against the visit it pays for, and the money lands in the wrong day's revenue

> **Pick A of Daily Brainstorm 2026-11-30 (113th daily-brainstorm pass).** **FIRST-PARTY — the defect is in LE31's own schema, and it is proved by EXECUTION against LE31's real schema**, not by reading.
>
> `backend/app/models.py`, `class Bill`, verbatim (lines 158–170):
>
> ```python
> class Bill(SQLModel, table=True):
>     __tablename__ = "bill"
>
>     id: int | None = Field(default=None, primary_key=True)
>     visit_id: int = Field(foreign_key="visit.id", unique=True)
>     subtotal_items: Decimal = Field(max_digits=10, decimal_places=2)
>     subtotal_tax: Decimal = Field(max_digits=10, decimal_places=2)
>     total_due: Decimal = Field(max_digits=10, decimal_places=2)
>     total_paid: Decimal = Field(max_digits=10, decimal_places=2)
>     payment_method: PaymentMethod
>     paid_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
>     closed_by: int = Field(foreign_key="app_user.id")
> ```
>
> **A bill pays for a visit. The schema says so — `visit_id` is a foreign key and it is `unique=True`. But the two timestamps that describe the visit (`opened_at`, `closed_at`) and the one timestamp that describes the payment (`paid_at`) are in no relation to each other.** The schema has **zero `CHECK` constraints** across all ten tables (read back from the created database — see *Evidence*).
>
> **Executed against LE31's real schema** (`SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with one table, one server, one menu item, one visit opened `2026-11-30 12:00Z` and closed `2026-11-30 13:30Z`, and one bill):
>
> ```
>   bill.paid_at = 2026-11-25 12:00:00      (FIVE DAYS BEFORE the visit opened)
>   ->  ACCEPTED
>   bill.total_paid = 60.00
>   visit.opened_at = 2026-11-30 12:00:00
>   visit.closed_at = 2026-11-30 13:30:00
> ```
>
> **⭐ TWO NUMBERS THAT MUST AGREE, AND THEY DISAGREE.**
>
> | number | value |
> |---|---|
> | the bill's own span, `paid_at − opened_at` | **−120.0 hours** |
> | the day's revenue for `2026-11-30` (the visit's day) | **0.00** — the 60.00 is on `2026-11-25` |
>
> **⭐ AND THE CONSEQUENCE IS NOT "AN IMPOSSIBLE INSTANT" — IT IS "THE MONEY IS BOOKED ON A DAY THE GUEST WAS NOT AT THE RESTAURANT."** Executed: `SELECT date(paid_at), SUM(total_paid) FROM bill GROUP BY date(paid_at)` returned **`2026-11-25=60; 2027-11-30=11`** for a restaurant that was open on `2026-11-30`. **The service-day revenue report for the day the meal happened reads zero, and a day the restaurant was not open reads sixty euros.**
>
> **⭐ AND THE OPPOSITE DIRECTION IS EQUALLY ACCEPTED.** A bill whose `paid_at` is a **year** after its visit closed was accepted; the derived gap `paid_at − closed_at` was **+8,759.0 hours**.
>
> **⭐ AND NO FEATURE OWNS IT.** A corpus-wide sweep over all **587** feature contracts and **540** HANDOFFs returns **zero** rules constraining `Bill.paid_at` against a visit timestamp. Every feature that touches the column owns a *different* rule:
>
> | rule | mechanism | owner |
> |---|---|---|
> | `paid_at` must **exist** (`NOT NULL`) | a column-level constraint | feature **517** |
> | **writing** `paid_at` in the close-bill route | a route | feature **415** |
> | which instant **`closed_at`** should carry (payment vs. close) | an open product question | feature **415** (*Open questions* 1) |
> | the **dwell KPI's population** (which visits count) | an aggregation rule | feature **428** |
> | `Bill.closed_by` vs `Visit.server_id` | a comparison | feature **443** |
> | **`closed_at ≥ opened_at`** (the visit's own span) | a `CHECK` constraint | feature **542** |
> | **`paid_at` vs the visit's span** | — | **THIS SLICE** |
>
> **⭐ AND THE CORPUS RECORDED IT TWICE, WITHOUT PICKING IT.** Feature **452**'s own *Adjacent work — recorded, NOT picked* section says, verbatim:
>
> > *"**`Bill.paid_at` is not tied to the visit it belongs to** — executed: a bill was accepted with `paid_at = 2020-01-01` against a visit that opened today. Feature **415** owns the bill-closes-visit edge; feature **443** owns `Bill.closed_by`. **Recorded, not picked.**"*
>
> And feature **542**'s HANDOFF says, verbatim:
>
> > *"**`visit.opened_at` vs `visit.closed_at` vs `bill.paid_at`** — the *third* timestamp in the same span. Feature **415**'s *Open questions* 1 (*"should `closed_at` be the payment instant or the moment the waiter taps close?"*) is **not answered here**, and this constraint is compatible with either answer."*
>
> **⭐ AND THE CORPUS HAS ZERO CROSS-TABLE TIMESTAMP-ORDERING RULES.** A pair-wise sweep over every cross-table timestamp pair (`paid_at` × `opened_at`/`closed_at`; `stock_entry.at` × `prepared_at`/`opened_at`/`closed_at`; `expires_at` × `prepared_at`/`opened_at`/`closed_at`; `served_at`/`fired_at`/`ready_at` × `opened_at`/`closed_at`/`prepared_at`/`expires_at`) crossed with relational language (`before|after|precede|earlier|later|>=|<=|ordering|monotonic|must not|may not|cannot|refus`) returned — **after opening every surviving hit** — **four rules, and all four are SAME-TABLE**:
>
> | # | feature | table | rule |
> |---|---|---|---|
> | 1 | **452** | `order_item` | `fired_at ≤ ready_at ≤ served_at` (`ck_order_item_ready_after_fired`, `ck_order_item_served_after_ready`) |
> | 2 | **542** | `visit` | `closed_at IS NULL OR closed_at >= opened_at` (`ck_visit_closed_after_opened`) |
> | 3 | **543** | `batch` | `expires_at IS NULL OR expires_at >= prepared_at` (`ck_batch_expires_after_prepared`) |
> | 4 | **544** | `shift` | `closed_at IS NULL OR closed_at >= opened_at` (`ck_shift_closed_after_opened`) |
>
> **Every timestamp-ordering rule in LE31 is intra-table. Not one is cross-table. This is the first one.** The corpus systematically handled the *within-one-row* case and never once the *between-two-rows* case — and `bill` and `visit` are joined by a foreign key, so this is the case the corpus was closest to and still missed.

## Goal

**Make it impossible to store a `Bill` whose `paid_at` precedes the `Visit.opened_at` it pays for, so that "the day the money was taken" and "the day the guest ate" stop being different days.**

The single sentence this feature exists to make true: *a bill is paid for a visit, and a visit happens after it opens.*

## Scope

- A **`CHECK` constraint on `bill`** that refuses a row whose `paid_at` precedes the `opened_at` of the visit it references.
- The constraint in the **portable subset** that behaves identically on SQLite (LE31's dev database, charter §3.1) and Postgres (production).
- One **regression test** that fails on today's schema and passes on the fixed one.
- One **documented note** in `PROJECT_CHARTER.md` §4 recording that a bill's payment instant is bounded by its visit's start.

## Out of scope

- **Which instant `Visit.closed_at` should carry** — the payment instant or the moment the waiter taps close. That is **feature 415's *Open questions* 1**, verbatim, and it is still open. **This slice does not decide it.** The constraint below is **compatible with either answer**: if `closed_at` is the payment instant, the two are equal and the constraint holds; if `closed_at` is the waiter's tap, `paid_at` may precede `closed_at` and the constraint still holds — because this constraint constrains `paid_at` against **`opened_at`**, not against `closed_at`.
- **`Visit.closed_at` vs `Visit.opened_at`.** That is **feature 542** — the same mechanism, a different table, and it owns only the *intra-visit* ordering. **Do not bundle.**
- **`Bill.paid_at`'s nullability.** That is **feature 517** (`NOT NULL`). 517's *Out of scope* says, verbatim: *"**Which instant `Visit.closed_at` should carry.** That is feature **415**'s Open question 1, verbatim. **This slice does not decide it** — it only says `Bill.paid_at` must exist. The two are **adjacent, not duplicate**."* — this slice is the **other half** of that adjacency: 517 makes the instant **exist**, this slice makes it **possible**.
- **The close-bill route.** Feature **415** owns it. **This slice does not build the route** and does not change 415's write path.
- **The dwell KPI and its population.** Feature **428** owns `avg dwell` and the open-visit aggregate rule. **This slice does not change the aggregation**, does not change which visits are counted, and does not decide which instant is the dwell endpoint — 428's own words: *"**Deciding the dwell *endpoint*.** Whether dwell is `closed_at − opened_at` or `paid_at − opened_at` is **feature 415's open question** … **This feature does not decide it**."*
- **`Bill.closed_by` vs `Visit.server_id`.** That is **feature 443**. **Not touched.**
- **The tip formula, the tip derivation, `DerivedTip`.** Features **05 / 415 / 457**.
- **`total_paid` meaning tendered vs received.** Feature **420**.
- **The service-day boundary and the `business_date` column.** Feature **405** — 405's *Out of scope* explicitly keeps `paid_at` as a stored UTC instant, and this slice keeps that too.
- **Any `CHECK` on the silent-corruption columns.** Feature **404** (that file) proposes *type* constraints; feature **413** is about database triggers. **This is a *temporal ordering* constraint, not a type constraint and not a trigger.** **Do not bundle.**

## Description

### The defect

`Bill.visit_id` is a foreign key to `visit.id` and is `unique=True` — **one bill per visit, enforced by the schema**. The bill is *about* the visit. It carries the visit's money (`subtotal_items`, `subtotal_tax`, `total_due`, `total_paid`) and its own instant (`paid_at`). The visit carries its span (`opened_at`, `closed_at`).

**Nothing ties the bill's instant to the visit's span.** Not a `CHECK`, not a trigger, not an application rule. And the schema is the only thing that can say it: feature **415**'s route is a *writer*, and feature **428**'s aggregation is a *reader* — **neither reader can detect that the value they read was never a possible value.**

### The mechanism

A `CHECK` constraint on `bill` that joins to `visit`:

```sql
CHECK (paid_at >= (SELECT opened_at FROM visit WHERE visit.id = bill.visit_id))
```

**⚠️ SUBQUERIES IN `CHECK` CONSTRAINTS ARE NOT PORTABLE.** SQLite **does not** permit a subquery inside a `CHECK` constraint; Postgres **does**, but with a different evaluation guarantee. **The portable form is a TRIGGER**, or a **denormalised copy** of the visit's `opened_at` on the bill.

**The recommended mechanism is a `BEFORE INSERT OR UPDATE` trigger on `bill`** that reads `visit.opened_at` and raises when `paid_at` is earlier. Feature **413** (`le31-database-triggers-as-the-only-mechanism-that-cannot-be-bypassed`) is the corpus's authority on triggers and **must be read before this is implemented** — it is the feature that owns *"a database trigger, and not an application rule, is what actually cannot be bypassed."* If 413 has landed, this slice's trigger follows its pattern. **If 413 has not, this slice must state whether it introduces a trigger family or defers to 413 — and it must not introduce a second, different trigger convention.**

> **⚠️ THE ALTERNATIVE, AND WHY IT IS NOT THE ONE CHOSEN — a denormalised `opened_at` column on `bill`.** Adding `bill.visit_opened_at` would make a plain intra-row `CHECK` possible (`CHECK (paid_at >= visit_opened_at)`), and would be portable. **It is rejected** because it creates a **second copy of a fact that lives in another table** — exactly the shape feature **471** filed against `Batch.qty_remaining` (*"the stored column is a second copy of a number the charter says must be derived"*), and exactly the shape feature **435** filed against `Bill.subtotal_items` (*"a bill has no edge to order item, so the stored subtotal is a number nobody can audit"*). A copy of `visit.opened_at` on `bill` would drift the moment the visit's open were rewritten — and **nothing owns `Visit.opened_at`'s mutability either** (see *Open questions* 3).

**⚠️ THE NULL-SEMANTICS TRAP (feature 91's shape).** A `CHECK` constraint evaluating to `NULL`/`UNKNOWN` **passes** in SQL three-valued logic — it does **not** reject the row. The comparison must therefore write the NULL case **explicitly**, rather than relying on a comparison against a NULL yielding NULL. `Visit.opened_at` is `NOT NULL` today (it has a `default_factory`), so the row's own `paid_at` is the only NULL in the comparison — and the trigger must handle it explicitly rather than by accident.

**⚠️ THE CROSS-ENGINE-TYPE TRAP.** `Bill.paid_at` and `Visit.opened_at` are both `DateTime(timezone=True)` → `DATETIME` on SQLite, `TIMESTAMPTZ` on Postgres. Feature **453** proved by execution that **SQLite silently drops the UTC offset** on these columns. The comparison must therefore use a **plain comparison**, never a `strftime`/`typeof` expression (those are SQLite-only, and feature **453** already proved that a SQLite-only expression is a dev/prod divergence).

### Why a trigger (or an equivalent database-level rule) and not a write-path guard

The same argument feature **542** and feature **543** make, applied to the bill:

1. **There is no writer.** Feature **453** records that `paid_at` has no writer today; feature **415** is about to create one. **A write-path guard protects a path that does not exist yet.**
2. Feature **470** established the corpus's precedent: LE31's invariants are upheld **vacuously** until something enforces them, and a rule in the *application* does not constrain a *migration script*, a `psql` shell, or a direct SQL client.
3. Feature **421** made the same argument for the ledger.

**Both mechanisms are compatible.** The recommendation: **the database-level rule lands first**, because it holds when the write path does not exist; a write-path guard, if 415 later adds one, is a *better error message* on top of the same rule.

## Data model

**No new table. No new column. One database-level rule.**

**Mechanism A — trigger (portable, recommended):**

```sql
-- created by the migration/init path, alongside the schema
CREATE TRIGGER trg_bill_paid_at_after_visit_opened
BEFORE INSERT OR UPDATE ON bill
FOR EACH ROW
BEGIN
    SELECT CASE
        WHEN (SELECT v.opened_at FROM visit v WHERE v.id = NEW.visit_id) IS NOT NULL
         AND NEW.paid_at IS NOT NULL
         AND NEW.paid_at < (SELECT v.opened_at FROM visit v WHERE v.id = NEW.visit_id)
        THEN RAISE(ABORT, 'bill.paid_at precedes the visit it pays for')
    END;
END;
```

> **⚠️ `RAISE(ABORT, ...)` is SQLite syntax.** Postgres's equivalent is `RAISE EXCEPTION` inside a PL/pgSQL trigger body. **The trigger body must be written per dialect, and the regression test must run on both engines** — or the implementation must use whichever dialect-agnostic facility the project already uses. **Read feature 413 first.** This is the same dev/prod divergence risk feature **453** documents, in a different place.

**Mechanism B — deferred to feature 413.** If 413 has already introduced a trigger family, this slice adds **one trigger in 413's pattern** and nothing else. If 413 has not, this slice's *Open questions* 1 asks the owner to choose between introducing the family here and deferring the slice until 413 lands. **This slice must not invent a second trigger convention.**

**Effect on the DDL** (read back from the created database after this change): the `bill` table gains no `CHECK` — the enforcement lives in `sqlite_master`'s trigger rows. **The regression test must assert the *behaviour*, not the declaration form**, so it stays valid whichever mechanism is chosen.

**⚠️ THE CONSTRAINT CENSUS IS ALREADY AT ZERO.** The parent's probe read back the created schema: **10 tables, 0 `CHECK` constraints, exactly one `UNIQUE` constraint (`bill.visit_id`)** — the same census features **470** and **543** recorded. **This is the first cross-table enforcement in LE31's schema.**

## Implementation steps

1. **Read feature 413 first** and decide mechanism A or B; record the decision in the commit message.
2. **Write the regression test FIRST.** It must fail on today's schema and pass on the fixed one:
   - a bill whose visit opened `2026-11-30 12:00Z` with `paid_at = 2026-11-25 12:00Z` → **REJECTED**;
   - a bill whose visit opened `2026-11-30 12:00Z` with `paid_at = 2026-11-30 12:00Z` → **ACCEPTED** (the boundary — equal is not before);
   - a bill whose visit opened `2026-11-30 12:00Z` with `paid_at = 2026-11-30 13:00Z` → **ACCEPTED** (inside the visit);
   - a bill whose visit opened `2026-11-30 12:00Z` with `paid_at = 2027-11-30 12:00Z` → **ACCEPTED** (late is allowed — **this slice does not bound `paid_at` from above**, because the bill may be paid after the visit closed; see *Open questions* 2);
   - a bill whose `visit_id` does not exist → the FK refuses it (the trigger's `SELECT` yields NULL and the rule is vacuously true).
3. **Add the trigger** (or the chosen mechanism).
4. **Verify the behaviour** by executing the five cases above against the rebuilt schema, not by reading the source.
5. **Add the charter note** — a sentence in `PROJECT_CHARTER.md` §4 recording that a bill's payment instant is bounded by its visit's start.
6. **Do not touch** `routers/`, `models.py`'s other classes, `index.html`, `visit`, or any feature contract.
7. **Run the whole test suite** and confirm the new test is the only new failure before the fix and the only new pass after it.

## Telegram interaction if any

**None.** This slice adds no Telegram surface, no bot command, and no message. It is a database-level rule and a test.

## Dependencies

- **Feature 415** (`le31-bill-closes-visit-first-party-no-bills-router-exists`) — **the writer this rule feeds.** 415 is about to write `Bill.paid_at` and `Visit.closed_at` in one transaction. **415 must land first, or in the same PR** — **not because 415 would break, but because the constraint's value is realised only once there is a writer that depends on it.** Name 415 in the PR description. **No change to 415.** 415's *Open questions* 1 is **not answered here** and is **not blocked by this slice** — this constraint is compatible with either answer.
- **Feature 517** (`le31-a-bill-can-carry-money-and-no-time`) — **makes the constraint enforceable.** 517 makes `paid_at` `NOT NULL` and gives it a writer. **517 must land first, or in the same PR** — while `paid_at` is nullable, the rule is vacuous on the null branch. 517's own recorded default is quoted verbatim in *Out of scope* above. **No change to 517.**
- **Feature 542** (`le31-a-visit-can-close-before-it-opened`) — **the sibling slice** on `visit`. Same mechanism family, same shape, **different table and different rule** — 542's `ck_visit_closed_after_opened` is a *single-table* constraint and does not join to `bill`. 542's HANDOFF explicitly places `bill.paid_at` in "the third timestamp in the same span" and declines to answer it. **Do not merge them.** **542 must land first, or in the same PR** — 542 establishes that a visit's own span is coherent, and this slice extends the coherence to the bill.
- **Feature 413** (`le31-database-triggers-as-the-only-mechanism`) — **read this before choosing the mechanism.** It owns the corpus's argument that a database trigger is the only mechanism that cannot be bypassed, and it is the precedent for the trigger family this slice may use. **No change to 413.**
- **Feature 453** (`le31-sqlite-silently-drops-the-utc-offset`) — **read this before writing the comparison.** It is the authority on the SQLite `DATETIME` offset behaviour, and on the "eight `datetime` columns" inventory — the only first-party corpus mention of `paid_at` near a temporal word, and which is a **column inventory, not a rule**. **No change to 453.**
- **Feature 428** (`le31-avg-dwell-silently-excludes-still-open-visits`) — owns the dwell KPI's population. Its own words: *"**This feature does not decide it** and does **not** change `Visit.closed_at`'s semantics."* **No change to 428.**
- **Feature 470** (`le31-the-append-only-stock-ledger-is-protected-by-a-docstring`) — owns the corpus's precedent for *"an invariant the database must refuse"*. **Different table, different rule — do not bundle.**
- **Feature 471** (`le31-the-stored-batch-qty-remaining-and-the-charter-formula-disagree`) and **feature 435** (`le31-bill-records-no-which-lines-it-charged`) — the precedent against **denormalising** the visit's `opened_at` onto the bill. Read 471's *Description* before choosing mechanism B; this slice does not bundle either.
- **Feature 520** (`le31-two-tables-can-sit-on-the-same-floor-map-coordinate`) — the precedent for **adding a constraint to a table that carried zero constraints**, and for a constraint that must work on SQLite as well as Postgres. **Read it before writing the rule.** **No change to 520.**

## Open questions

1. **Should the rule be a trigger, and if so — should this slice introduce the trigger family, or defer until feature 413 has?** **Recorded default: use 413's mechanism if 413 has landed; if 413 has not, introduce the trigger in the same shape 413 specifies, and state it in the commit message.** A **denormalised `visit_opened_at` column on `bill`** is **explicitly rejected** — see *The mechanism* for the reason (a second copy of another table's fact, the shape features 471 and 435 filed against). **The owner may override this; if they do, the contract must record the drift risk.**
2. **Should `paid_at` also be bounded from ABOVE — must a bill be paid before its visit closes?** **Recorded default: no.** A bill may legitimately be paid after the visit closed — the guest pays at the counter while the waiter closes the table afterwards, which is **exactly the case feature 415's *Open questions* 1 describes**. Bounding from above would decide 415's question by side effect. **This slice does not decide it.** The regression test must assert that a late `paid_at` is **accepted**.
3. **Should `Visit.opened_at` itself be rewritten after the bill exists?** `opened_at` is equally rewritable and **no feature owns its mutability** — feature 542's *Open questions* 5 says so verbatim for the same table. **This slice does not own it** — a different question, recorded here so the next pass files it or discards it deliberately. **It is NOT taken by this slice.** ⭐ **Note the interaction:** if `opened_at` may be rewritten, the trigger's read of it changes meaning, and a bill that was valid can become invalid. **The implementer must state whether the trigger fires on `visit` updates too, and if not, must record that gap explicitly.**
4. **Should an already-stored impossible bill be repaired on migration?** **Recorded default: this slice does not migrate data.** LE31 v1 uses `init_db()` (charter §3.2), so there is no migration path to hang a repair on; and **today no code writes `paid_at`**, so there is no production data with an impossible value. **If a repair is ever needed, it is a separate change** — and it must be recorded as one.
5. **What is the service day a bill belongs to — the visit's day or the payment's day?** Feature **405** owns the service-day boundary and the `business_date` column, and 405's *Out of scope* keeps `paid_at` as a stored UTC instant. **This slice does not add a day column and does not convert a stored timestamp to a local wall-clock time.** **With this constraint in place the two days can only differ when the payment is made after midnight** — which is a real case, and it is 405's question, not this slice's.

## Why this matters

**The day's revenue is the number the owner looks at, and it is derived from the one timestamp that is unconstrained.**

The bill's `paid_at` is the only thing that says *when the money changed hands*. Everything the owner reports on — the day's takings, the service-day reconciliation, the payment-method split — groups or filters on it. **Today it can name any instant at all**, including one before the restaurant served the guest.

1. **The corpus recorded the class and never the instance — twice, in two different files.** Feature **452**'s *Adjacent work* and feature **542**'s HANDOFF both name `bill.paid_at` as *"the third timestamp in the same span"* and both decline it. **This is the instance they both pointed at.**
2. **The corpus's entire timestamp-ordering family is intra-table, and this is the first cross-table member.** Four rules exist (452, 542, 543, 544) and all four are within one row. **The hard case — two rows joined by a foreign key — is the one that was never written.**
3. **It is the only one of the three picks a customer can be affected by.** A meal served on the 30th is booked on the 25th. **The restaurant's books disagree with the restaurant's memory.** (The other two picks of this pass are internal-coherence defects; this one moves money between days.)
4. **The cost is one rule and a test, and it is reversible.** **No new table, no new column, no route, no UI change, no migration directory** (charter §3.2 — **do not silently introduce Alembic**). **Rollback:** drop the trigger; no data is lost.
5. **It lands with two features that will make the disagreement matter more.** Feature **415** creates the writer and feature **517** makes `paid_at` mandatory. **Both must land first, or in the same PR** — after them, a bill's instant is written by a route on every close, and the rule is what keeps it possible.

## Evidence

**Parent-run, 2026-11-30.** Full probe: `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_final.py` (Pick A section) and `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_lifecycle.py`; environment `/opt/data/le31-verify-2026-11-11/.venv` (`sqlmodel 0.0.48`, `SQLAlchemy 2.1.6`).

**Constraint census, read back from the CREATED database:**

```
  10 tables: app_user, batch, bill, derived_tip, menu_item, order_item,
             shift, stock_entry, table_, visit
  CHECK constraints across all ten tables : 0
  UNIQUE constraints                     : bill.visit_id   (the only one)
```

**Probe — the bill's instant against its visit (Pick A):**

```
  A1 bill.paid_at 5 days BEFORE visit.opened_at                    ACCEPTED
  A1 bill.paid_at                    2026-11-25 12:00:00
  A1 visit.opened_at                 2026-11-30 12:00:00
  A1 visit.closed_at                 2026-11-30 13:30:00
  A1 derived bill span (paid_at - opened_at)     -120.0 hours
  A1 the bill's money is 60.00 for a visit that had not started    yes

  A2 bill.paid_at a YEAR AFTER visit.closed_at                     ACCEPTED
  A2 derived gap (paid_at - closed_at)                 +8759.0 hours

  A3 open visits for the table after both bills                     0

  A4 revenue-by-day rows    2026-11-25=60; 2027-11-30=11
  A4 a bill dated BEFORE the visit's day lands in an earlier day    yes

  A5 NEGATIVE CONTROL paid_at inside the span         ACCEPTED (and correct)
```

**Corpus sweep, parent-run and independently re-run, over 587 feature contracts + 540 HANDOFFs (1,127 files):**

| sweep | hits | what the hits are |
|---|---|---|
| `paid_at.{0,60}(opened_at\|visit)` | 14 | 415, 417, 428, 443, 452, 453, 517, 542 and their HANDOFFs — **every one a different rule** |
| `paid_at.{0,50}(before\|earlier)` | **0** | — |
| `paid_at.{0,50}(ordering\|monotonic)` | **0** | — |
| `bill.{0,30}paid_at.{0,60}(order\|span\|constrain\|check)` | 1 | 452's *Adjacent work* — a **recorded-not-picked** entry |

**Cross-table timestamp-ordering sweep** (every cross-table timestamp pair × relational language; every surviving hit opened and read): **four rules, all same-table** — 452 (`order_item`), 542 (`visit`), 543 (`batch`), 544 (`shift`). **Zero cross-table rules.**

**Neighbours' own scope statements, quoted verbatim:**

- **542 HANDOFF:** *"**`visit.opened_at` vs `visit.closed_at` vs `bill.paid_at`** — the *third* timestamp in the same span. Feature **415**'s *Open questions* 1 … is **not answered here**, and this constraint is compatible with either answer."*
- **452 (*Adjacent work — recorded, NOT picked*):** *"**`Bill.paid_at` is not tied to the visit it belongs to** … **Recorded, not picked.**"*
- **517 (*Out of scope*):** *"**Which instant `Visit.closed_at` should carry.** That is feature **415**'s Open question 1, verbatim. **This slice does not decide it** — it only says `Bill.paid_at` must exist. The two are **adjacent, not duplicate**."*
- **428 (*Out of scope*):** *"**Deciding the dwell *endpoint*.** Whether dwell is `closed_at − opened_at` or `paid_at − opened_at` is **feature 415's open question** … **This feature does not decide it**."*

**⚠️ NOT PROVED, AND STATED PLAINLY:** the **Postgres** behaviour of the trigger was **not** executed — `psycopg` is not importable in the verification environment. The Postgres row is proved from the dialect's documented `CHECK`/trigger semantics and the DDL rendering, **not** from a live round trip. **Do not report the Postgres behaviour as tested.**
