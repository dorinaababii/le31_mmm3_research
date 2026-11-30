# Feature 555 — A ledger row can be stamped before the batch it records was prepared: `StockEntry.at` is unconstrained against `Batch.prepared_at`, and the sale is invisible to the batch it belongs to

> **Pick B of Daily Brainstorm 2026-11-30 (113th daily-brainstorm pass).** **FIRST-PARTY — the defect is in LE31's own schema, and it is proved by EXECUTION against LE31's real schema**, not by reading.
>
> `backend/app/models.py`, `class StockEntry`, verbatim (lines 113–127):
>
> ```python
> class StockEntry(SQLModel, table=True):
>     """Append-only ledger. Never UPDATE or DELETE rows.
>
>     Current stock for a batch = SUM(qty_delta) WHERE batch_id = X.
>     """
>     __tablename__ = "stock_entry"
>
>     id: int | None = Field(default=None, primary_key=True)
>     batch_id: int = Field(foreign_key="batch.id", index=True)
>     qty_delta: int              # positive = added, negative = consumed
>     reason: StockReason
>     ref_order_item_id: int | None = None
>     by_user_id: int | None = None
>     at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
> ```
>
> **The ledger row names the batch it belongs to (`batch_id`, a foreign key) and carries its own instant (`at`). The batch carries its preparation instant (`prepared_at`). Nothing relates the two.**
>
> **Executed against LE31's real schema** (`SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with one menu item, one server, and one batch prepared `2026-11-30 09:00Z` expiring `2026-11-30 21:00Z`):
>
> ```
>   stock_entry.at      = 2026-11-30 03:00:00   (SIX HOURS BEFORE the batch was prepared)
>   stock_entry.qty_delta = -1
>   stock_entry.reason  = 'sale'
>   ->  ACCEPTED
>   batch.prepared_at   = 2026-11-30 09:00:00
> ```
>
> **⭐ TWO NUMBERS THAT MUST AGREE, AND THEY DISAGREE.**
>
> | number | value |
> |---|---|
> | the ledger entry's age relative to the batch it records, `entry.at − batch.prepared_at` | **−6.0 hours** |
> | the batch's own `SUM(qty_delta)` | **−1** — a portion was sold |
> | the batch's stored `qty_remaining` | **10** — the stored column does not know |
>
> **⭐ AND THE CONSEQUENCE IS NOT "A MISDATED ROW" — IT IS "A SALE OF FOOD THAT WAS NOT YET MADE, ON A BATCH THAT NO LONGER EXISTS."**
>
> Executed, with the same batch and the same entry:
>
> ```
>   B4 FEFO query at 12:00 finds batches for this dish        0
>   B4 but that batch WAS prepared at 09:00 and has a sale on it   yes
> ```
>
> **The batch was prepared at 09:00, sold at 03:00, and expired at 04:00 — so at noon, when the kitchen asks which batch to sell from, the answer is *none*.** Feature **404**'s active-batch predicate (`expires_at IS NULL OR expires_at > now()`) and feature **447**'s refusal to sell from an expired batch are both *readers* of `expires_at`, and **neither reader can detect that the ledger row they are reconciling against was written for a batch that had not yet been prepared.**
>
> **⭐ AND NO FEATURE OWNS IT — THE CORPUS RECORDED IT THREE TIMES, IN THREE DIFFERENT FILES, AND PICKED IT ZERO TIMES.**
>
> **Feature 543's *Open questions* 4**, verbatim:
>
> > *"**Does the same rule apply to `StockEntry.at` versus the batch's `prepared_at`?** A ledger row stamped before its batch was prepared is the same class of defect on a different table, and feature **417** owns the ledger's actor and feature **421** owns where the row may be written. **It is recorded here and NOT taken by this slice.**"*
>
> **Feature 543's HANDOFF**, verbatim:
>
> > *"**`stock_entry.at` vs `batch.prepared_at`** — a ledger row stamped before its batch was prepared is the same class on a different table. Feature **417** owns the actor, **421** owns where the row may be written, **441** owns the dish coherence. **Recorded in the contract's *Open questions* 4. Not taken.**"*
>
> **Feature 542's HANDOFF**, verbatim:
>
> > *"**`stock_entry.at` vs `batch.prepared_at`** — the same class on the ledger. Feature **417** owns the actor and **421** owns where the row may be written. **Not taken.**"*
>
> **Three files, three recordings, one answer: not taken.**
>
> **⭐ AND THE CORPUS HAS ZERO CROSS-TABLE TIMESTAMP-ORDERING RULES.** A pair-wise sweep over every cross-table timestamp pair crossed with relational language returned **four** timestamp-ordering rules in the whole corpus, and **all four are same-table**: **452** (`order_item`, `fired_at ≤ ready_at ≤ served_at`), **542** (`visit`, `closed_at ≥ opened_at`), **543** (`batch`, `expires_at ≥ prepared_at`), **544** (`shift`, `closed_at ≥ opened_at`). **The ledger's instant against the batch's instant is the first cross-table member.**

## Goal

**Make it impossible to store a `StockEntry` whose `at` precedes the `prepared_at` of the batch it records, so that a ledger row can never describe a batch that did not yet exist.**

The single sentence this feature exists to make true: *a portion was not sold before it was made.*

## Scope

- A **database-level rule on `stock_entry`** that refuses a row whose `at` precedes the `prepared_at` of the batch it references.
- The rule in the **portable subset** that behaves identically on SQLite (LE31's dev database, charter §3.1) and Postgres (production).
- One **regression test** that fails on today's schema and passes on the fixed one.
- One **documented note** in `PROJECT_CHARTER.md` §4 recording that a ledger row cannot predate the batch it records.

## Out of scope

- **`Batch.expires_at` vs `Batch.prepared_at`.** That is **feature 543** — the same mechanism, a different table, and it owns only the *intra-batch* ordering. **Do not bundle.** 543's `ck_batch_expires_after_prepared` is a *single-table* constraint and does not join to `stock_entry`.
- **`Visit.closed_at` vs `Visit.opened_at`.** That is **feature 542**. **`Shift.closed_at` vs `Shift.opened_at`.** That is **feature 544**. **Do not bundle either.**
- **The ledger's append-only enforcement.** Feature **421** owns the linter rule and the write path; feature **470** owns the database-level delete guard. **This slice does not change either, does not add a lint rule, and does not change where a ledger row may be written.** It only ensures that the *instant* a row carries was possible.
- **The ledger's actor (`by_user_id`).** Feature **417**. **Not touched.**
- **The ledger row's dish coherence with its order line.** Feature **441**. **Not touched.**
- **Deriving `qty_remaining` from the ledger.** Feature **374** owns the column removal. **This slice does not remove, rename or derive any column**, and **does not touch `qty_start`**.
- **The active-batch predicate.** Feature **404** owns `"expires_at IS NULL OR expires_at > now()"`. **This slice does not change the predicate, does not change which batches it selects**, and does not decide 404's *Open questions* 1 or 2. It only ensures that the ledger rows reconciled against those batches were written for batches that existed.
- **The refusal to sell from an expired batch.** Feature **447**. **Not touched.**
- **The order-line → batch provenance and batch selection.** Feature **385**. **Not touched.**
- **The batch's preparer.** Feature **445**. **This slice does not add an actor column.**
- **Any `CHECK` on the silent-corruption columns.** Feature **404** (that file) proposes *type* constraints; feature **413** is about database triggers. **This is a *temporal ordering* constraint, not a type constraint and not a trigger.** **Do not bundle.**

## Description

### The defect

The ledger is **append-only** — feature **421** owns that rule and feature **470** owns its database-level enforcement. It is the corpus's most carefully defended invariant, and it is the right one: a stock ledger that can be edited is not a ledger.

**But the ledger's *rows* are unconstrained in time.** `stock_entry.at` is a `default_factory=utcnow` column with no `CHECK`, no trigger and no application rule. It can hold any instant. And because `batch_id` is a foreign key, the row *names* a batch — **a batch with a `prepared_at`** — while carrying an instant from before that batch existed.

The consequence is specific and severe. The ledger is the **source of truth for stock** (feature **374**'s remedy replaces the stored `qty_remaining` with `SUM(stock_entry.qty_delta)`), and the batch is the **unit of prepared stock**. **A ledger row that predates its batch says the kitchen sold a portion of something that was not yet cooked.**

### The mechanism

A **trigger on `stock_entry`** (the portable form — see *The mechanism*, below, for why a subquery `CHECK` does not work):

```sql
CREATE TRIGGER trg_stock_entry_at_after_batch_prepared
BEFORE INSERT OR UPDATE ON stock_entry
FOR EACH ROW
BEGIN
    SELECT CASE
        WHEN (SELECT b.prepared_at FROM batch b WHERE b.id = NEW.batch_id) IS NOT NULL
         AND NEW.at IS NOT NULL
         AND NEW.at < (SELECT b.prepared_at FROM batch b WHERE b.id = NEW.batch_id)
        THEN RAISE(ABORT, 'stock_entry.at precedes the preparation of the batch it records')
    END;
END;
```

**⚠️ SUBQUERIES IN `CHECK` CONSTRAINTS ARE NOT PORTABLE.** SQLite **does not** permit a subquery inside a `CHECK` constraint; Postgres **does**, with a different evaluation guarantee. **The portable form is a TRIGGER.** Feature **413** (`le31-database-triggers-as-the-only-mechanism-that-cannot-be-bypassed`) is the corpus's authority on triggers and **must be read before this is implemented**.

> **⚠️ THE ALTERNATIVE, AND WHY IT IS NOT THE ONE CHOSEN — a denormalised `prepared_at` on `stock_entry`.** Adding `stock_entry.batch_prepared_at` would make a plain intra-row `CHECK` possible. **It is rejected** because it creates a **second copy of a fact that lives in another table** — exactly the shape feature **471** filed against `Batch.qty_remaining` (*"the stored column is a second copy of a number the charter says must be derived"*), and the shape feature **441** exists to prevent on the dish side. A copy of `batch.prepared_at` on `stock_entry` would drift whenever the batch's preparation were rewritten — and **nothing owns `Batch.prepared_at`'s mutability either** (feature 543's *Open questions* 3 says so verbatim).

**⚠️ THE NULL-SEMANTICS TRAP (feature 91's shape).** A `CHECK` constraint evaluating to `NULL`/`UNKNOWN` **passes** in SQL three-valued logic. The trigger must write the NULL case **explicitly**, rather than relying on a comparison against a NULL yielding NULL. `StockEntry.at` is `NOT NULL` today (it has a `default_factory`), so `NEW.at` is the only NULL in the comparison — but the trigger must handle it explicitly rather than by accident.

**⚠️ THE CROSS-ENGINE-TYPE TRAP.** `StockEntry.at` and `Batch.prepared_at` are both `DateTime(timezone=True)` → `DATETIME` on SQLite, `TIMESTAMPTZ` on Postgres. Feature **453** proved by execution that **SQLite silently drops the UTC offset** on these columns. The comparison must use a **plain comparison**, never a `strftime`/`typeof` expression (those are SQLite-only, and feature **453** already proved that a SQLite-only expression is a dev/prod divergence).

**⚠️ THE `default_factory=utcnow` TRAP.** `StockEntry.at` defaults to *now* at insert time — which is **after** any batch prepared earlier today, so **the default is always safe**. The defect is only reachable through an **explicit** `at` value: a migration, an import, a back-fill script, or a direct SQL client. **That is exactly the class of writer an application-level rule does not constrain** (feature **470**'s precedent), and it is why this rule belongs in the database.

### Why a trigger (or an equivalent database-level rule) and not a write-path guard

1. **The write path is feature 421's and it does not exist as a rule yet.** Feature **421** owns *where* a ledger row may be written and its linter; it does not say anything about the row's instant. **A write-path guard protects a path that does not exist.**
2. Feature **470** established the corpus's precedent: LE31's invariants are upheld **vacuously** until something enforces them, and a rule in the *application* does not constrain a *migration script*, a `psql` shell, or a direct SQL client.
3. Feature **421** made the same argument for the ledger.

**Both mechanisms are compatible.** The recommendation: **the database-level rule lands first**, because it holds when the write path does not exist; a write-path guard, if 421 later adds one, is a *better error message* on top of the same rule.

## Data model

**No new table. No new column. One database-level rule.**

**Mechanism A — trigger (portable, recommended):** the trigger in *The mechanism* above.

> **⚠️ `RAISE(ABORT, ...)` is SQLite syntax.** Postgres's equivalent is `RAISE EXCEPTION` inside a PL/pgSQL trigger body. **The trigger body must be written per dialect, and the regression test must run on both engines** — or the implementation must use whichever dialect-agnostic facility the project already uses. **Read feature 413 first.** This is the same dev/prod divergence risk feature **453** documents, in a different place.

**Mechanism B — deferred to feature 413.** If 413 has already introduced a trigger family, this slice adds **one trigger in 413's pattern** and nothing else. If 413 has not, this slice's *Open questions* 1 asks the owner to choose between introducing the family here and deferring the slice until 413 lands. **This slice must not invent a second trigger convention.**

**Effect on the DDL** (read back from the created database after this change): the `stock_entry` table gains no `CHECK` — the enforcement lives in `sqlite_master`'s trigger rows. **The regression test must assert the *behaviour*, not the declaration form**, so it stays valid whichever mechanism is chosen.

**⚠️ THE CONSTRAINT CENSUS IS ALREADY AT ZERO.** The parent's probe read back the created schema: **10 tables, 0 `CHECK` constraints, exactly one `UNIQUE` constraint (`bill.visit_id`)** — the same census features **470** and **543** recorded. **This is the first cross-table enforcement in LE31's schema.**

## Implementation steps

1. **Read feature 413 first** and decide mechanism A or B; record the decision in the commit message.
2. **Write the regression test FIRST.** It must fail on today's schema and pass on the fixed one:
   - a ledger row for a batch prepared `2026-11-30 09:00Z` with `at = 2026-11-30 03:00Z` → **REJECTED**;
   - a ledger row for a batch prepared `2026-11-30 09:00Z` with `at = 2026-11-30 09:00Z` → **ACCEPTED** (the boundary — equal is not before);
   - a ledger row for a batch prepared `2026-11-30 09:00Z` with `at = 2026-11-30 10:00Z` → **ACCEPTED**;
   - a ledger row with the **default** `at` (now) for a batch prepared today → **ACCEPTED** (**this is the case a badly-written rule would reject**, and it is the common case);
   - a ledger row whose `batch_id` does not exist → the FK refuses it (the trigger's `SELECT` yields NULL and the rule is vacuously true).
3. **Add the trigger** (or the chosen mechanism).
4. **Verify the behaviour** by executing the five cases above against the rebuilt schema, not by reading the source.
5. **Add the charter note** — a sentence in `PROJECT_CHARTER.md` §4 recording that a ledger row cannot predate the batch it records.
6. **Do not touch** `routers/`, `models.py`'s other classes, `index.html`, `batch`, `qty_remaining`, or any feature contract.
7. **Run the whole test suite** and confirm the new test is the only new failure before the fix and the only new pass after it.

## Telegram interaction if any

**None.** This slice adds no Telegram surface, no bot command, and no message. It is a database-level rule and a test.

## Dependencies

- **Feature 421** (`le31-stockentry-append-only-linter-rule`) — **the writer this rule feeds.** 421 owns the ledger's write path and its linter. **421 must land first, or in the same PR** — **not because 421 would break, but because the rule's value is realised only once there is a writer that depends on it.** Name 421 in the PR description. **No change to 421.**
- **Feature 374** (`le31-qty-remaining-derived-not-stored`) — **the strongest reason this slice exists.** 374 removes `qty_remaining` and replaces every read with `SUM(stock_entry.qty_delta) WHERE batch_id = X`. **After 374 lands, a misdated ledger row is indistinguishable from a real sale** — the derivation reads the sum, and the sum says a portion was sold. **374 must land first, or in the same PR.** 374's *Open questions* 1 is **not answered here**.
- **Feature 543** (`le31-a-batch-can-expire-before-it-was-prepared`) — **the sibling slice** on `batch`, and the file that **recorded this exact instance and declined it** (its *Open questions* 4). Same mechanism family, same shape, **different table and different rule** — 543's `ck_batch_expires_after_prepared` is *single-table* and does not join to `stock_entry`. **Do not merge them.** **543 must land first, or in the same PR** — 543 establishes that a batch's own window is coherent; this slice extends the coherence to the rows written against that batch.
- **Feature 413** (`le31-database-triggers-as-the-only-mechanism`) — **read this before choosing the mechanism.** It owns the corpus's argument that a database trigger is the only mechanism that cannot be bypassed, and it is the precedent for the trigger family this slice may use. **No change to 413.**
- **Feature 453** (`le31-sqlite-silently-drops-the-utc-offset`) — **read this before writing the comparison.** It is the authority on the SQLite `DATETIME` offset behaviour, and it holds the "eight `datetime` columns" inventory — the only first-party corpus mention of `at` near a temporal word, and which is a **column inventory, not a rule**. **No change to 453.**
- **Feature 470** (`le31-the-append-only-stock-ledger-is-protected-by-a-docstring`) — owns the ledger's *database-level* enforcement and is the corpus's precedent for *"an invariant the database must refuse"*. **Different rule — do not bundle.** Read its *Adjacent evidence*, which is one of the places this class of defect was recorded.
- **Feature 471** (`le31-the-stored-batch-qty-remaining-and-the-charter-formula-disagree`) — the precedent against **denormalising** `batch.prepared_at` onto `stock_entry`. Read 471's *Description* before choosing mechanism B; this slice does not bundle it.
- **Feature 404** (`le31-active-batch-rule-excludes-null-expiry`) — owns the active-batch predicate this rule ultimately protects. **No change to 404.**
- **Feature 447** (`le31-an-expired-batch-can-still-be-sold-from`) — owns the refusal to sell from an expired batch. **No change to 447.**
- **Feature 417** (`le31-stockentry-actor-foreign-key`) — owns the ledger's actor. **No change to 417.**
- **Feature 441** (`le31-…-dish-coherence`) — owns the ledger row's dish coherence with its order line. **No change to 441.**

## Open questions

1. **Should the rule be a trigger, and if so — should this slice introduce the trigger family, or defer until feature 413 has?** **Recorded default: use 413's mechanism if 413 has landed; if 413 has not, introduce the trigger in the same shape 413 specifies, and state it in the commit message.** A **denormalised `batch_prepared_at` column on `stock_entry`** is **explicitly rejected** — see *The mechanism* for the reason. **The owner may override this; if they do, the contract must record the drift risk.**
2. **Should the rule also bound `at` from ABOVE — must a ledger row be stamped before its batch expires?** **Recorded default: no.** A row written against an expired batch is exactly what feature **447** refuses to *sell* from, but the row itself is a historical fact and may legitimately be written late. Bounding from above would overlap 447's write-path precondition and 404's predicate. **This slice does not decide it.**
3. **Should `Batch.prepared_at` itself be rewritten after a ledger row exists?** `prepared_at` is equally rewritable and **no feature owns its mutability** — feature 543's *Open questions* 3 says so verbatim. **This slice does not own it** — a different question, recorded here so the next pass files it or discards it deliberately. **It is NOT taken by this slice.** ⭐ **Note the interaction:** if `prepared_at` may be rewritten, a ledger row that was valid can become invalid. **The implementer must state whether the trigger fires on `batch` updates too, and if not, must record that gap explicitly.**
4. **Should an already-stored misdated ledger row be repaired on migration?** **Recorded default: this slice does not migrate data.** LE31 v1 uses `init_db()` (charter §3.2), so there is no migration path to hang a repair on; and **today no code writes `stock_entry` at all** (feature 470 records that `StockEntry(` is constructed zero times outside its own class declaration), so there is no production data with an impossible value. **If a repair is ever needed, it is a separate change** — and it must be recorded as one.
5. **Does the same rule apply to `StockEntry.at` versus `Visit.opened_at`?** A sale of a dish that was ordered before the party sat down is the same class of defect on a third table, and feature **385** owns the order-line → batch provenance. **It is recorded here and NOT taken by this slice.** (This instance is **feature 556** of this same pass — filed separately, not bundled here.)

## Why this matters

**The ledger is the thing LE31 trusts most, and it is the thing with the weakest time semantics.**

1. **The corpus recorded this instance three times and picked it zero times.** Features **543** (contract), **543** (HANDOFF) and **542** (HANDOFF) each name `stock_entry.at` vs `batch.prepared_at` and each says *"not taken."* **This is the most-recorded unpicked instance in the corpus's timestamp family.** The corpus handled the batch's own window (543) and never the ledger's rows against that window.
2. **The corpus's entire timestamp-ordering family is intra-table, and this is the first cross-table member.** Four rules exist (452, 542, 543, 544) and all four are within one row. **The hard case — two rows joined by a foreign key — is the one that was never written.**
3. **A misdated ledger row is worse than a misdated bill, because the ledger is the source of truth.** Under feature **374**'s remedy, the stock number *is* `SUM(stock_entry.qty_delta)`. A row that predates its batch contributes to that sum like any other. **The restaurant believes it sold a portion of something it had not yet made.**
4. **The cost is one rule and a test, and it is reversible.** **No new table, no new column, no route, no UI change, no migration directory** (charter §3.2 — **do not silently introduce Alembic**). **Rollback:** drop the trigger; no data is lost.

## Evidence

**Parent-run, 2026-11-30.** Full probe: `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_final.py` (Pick B section); environment `/opt/data/le31-verify-2026-11-11/.venv` (`sqlmodel 0.0.48`, `SQLAlchemy 2.1.6`).

**Constraint census, read back from the CREATED database:**

```
  10 tables: app_user, batch, bill, derived_tip, menu_item, order_item,
             shift, stock_entry, table_, visit
  CHECK constraints across all ten tables : 0
  UNIQUE constraints                     : bill.visit_id   (the only one)
```

**Probe — the ledger row against its batch (Pick B):**

```
  B1 stock_entry.at 6 hours BEFORE batch.prepared_at             ACCEPTED
  B1 stock_entry.at                      2026-11-30 03:00:00
  B1 batch.prepared_at                   2026-11-30 09:00:00
  B1 derived gap (entry.at - batch.prepared_at)     -6.0 hours

  B2 SUM(qty_delta) for the batch                          -1
  B2 the batch's stored qty_remaining                      10

  B3 batch.expires_at moved to 04:00 (before the 09:00 prep) ACCEPTED
  B4 FEFO query at 12:00 finds batches for this dish        0
  B4 but that batch WAS prepared at 09:00 and has a sale on it   yes
```

**Corpus sweep, parent-run and independently re-run, over 587 feature contracts + 540 HANDOFFs (1,127 files):** the pair-wise sweep over every cross-table timestamp pair crossed with relational language returned **four** timestamp-ordering rules in the entire corpus, and **all four are same-table** — **452** (`order_item`), **542** (`visit`), **543** (`batch`), **544** (`shift`). **Zero cross-table rules.**

**Neighbours' own scope statements, quoted verbatim:**

- **543 (*Open questions* 4):** *"**Does the same rule apply to `StockEntry.at` versus the batch's `prepared_at`?** A ledger row stamped before its batch was prepared is the same class of defect on a different table … **It is recorded here and NOT taken by this slice.**"*
- **543 HANDOFF:** *"**`stock_entry.at` vs `batch.prepared_at`** … **Recorded in the contract's *Open questions* 4. Not taken.**"*
- **542 HANDOFF:** *"**`stock_entry.at` vs `batch.prepared_at`** — the same class on the ledger. Feature **417** owns the actor and **421** owns where the row may be written. **Not taken.**"*

**⚠️ NOT PROVED, AND STATED PLAINLY:** the **Postgres** behaviour of the trigger was **not** executed — `psycopg` is not importable in the verification environment. The Postgres row is proved from the dialect's documented trigger semantics and the DDL rendering, **not** from a live round trip. **Do not report the Postgres behaviour as tested.**
