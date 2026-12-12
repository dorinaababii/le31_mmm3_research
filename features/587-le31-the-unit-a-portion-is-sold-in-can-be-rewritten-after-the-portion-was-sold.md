# Feature 587 — The unit a portion is sold in can be rewritten after the portion was sold: `menu_item.unit` is free text, and the append-only ledger stores the quantity without it

> **Slug:** `le31-the-unit-a-portion-is-sold-in-can-be-rewritten-after-the-portion-was-sold`  ·  **HANDOFF:** `specs/le31-the-unit-a-portion-is-sold-in-can-be-rewritten-after-the-portion-was-sold-HANDOFF.md`
>
> **Pick A of Daily Brainstorm 2026-12-12.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-12 by the parent.**
>
> `backend/app/models.py`, `class MenuItem`, verbatim (lines 84–93):
>
> ```python
> class MenuItem(SQLModel, table=True):
>     """..."""   # (no docstring on the class)
>     __tablename__ = "menu_item"
>
>     id: int | None = Field(default=None, primary_key=True)
>     name: str
>     category: str
>     unit_price: Decimal = Field(max_digits=10, decimal_places=2)
>     unit: str = "piece"
>     is_prepared: bool = True    # if True, sales decrement a Batch
>     photo_url: str | None = None
> ```
>
> `backend/app/models.py`, `class StockEntry`, verbatim (lines 113–126):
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
> **⭐ THE FINDING, AS OBSERVED BY EXECUTION ON 2026-12-12** (parent-run probe, `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_a_unit.py`, against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file):
>
> ```
> A1_before   batch 1 -> menu_item 1 'Tiramisu' unit='portion'
>             ledger row: qty_delta=-3 reason='sale'   => the row means "-3 portion"
> A2          UPDATE menu_item SET unit = 'kg' WHERE id = 1        ->  ACCEPTED
> A3_after    batch 1 -> menu_item 1 'Tiramisu' unit='kg'
>             ledger row: qty_delta=-3 reason='sale'   => the row means "-3 kg"
> A4          the_ledger_row_is_the_same_row: true
>             the_row_it_points_at_is_the_same_row: true
> A8          UPDATE menu_item SET unit = '' WHERE id = 1            ->  ACCEPTED
>             => the row means "-3 " (no unit at all)
> A10         UPDATE menu_item SET unit = 'kilo-grammes (approx)'   ->  ACCEPTED
>             => the row means "-3 kilo-grammes (approx)"
> A7          UPDATE menu_item SET unit = NULL                      ->  REFUSED (NOT NULL)
> ```
>
> **⭐ THE LEDGER ROW DID NOT CHANGE. ITS MEANING DID.** The `StockEntry` row is the *same row* — same `id`, same `qty_delta`, same `reason`, same `batch_id`, same `at` — and the number it states is **denominated in a unit it does not store.** A `qty_delta = -3` that meant *"three portions sold"* now reads *"three kilograms sold"*, and **the ledger is append-only by charter** (feature **421** owns that rule), so the row that carried the truth can never be corrected. **The wrong row is now permanently, silently wrong, and no write may fix it.**
>
> `PRAGMA table_info(stock_entry)` → `['id', 'batch_id', 'qty_delta', 'reason', 'ref_order_item_id', 'by_user_id', 'at']` — **no `unit` column.**
> `PRAGMA table_info(batch)` → `['id', 'menu_item_id', 'qty_start', 'qty_remaining', 'prepared_at', 'expires_at', 'photo_url', 'notes']` — **no `unit` column either.**
>
> **⭐ THE CORPUS ALREADY KNEW THE SHAPE AND STILL FILLED IT WITH A THIRD-PARTY REFERENCE.**
>
> - Feature **427** (*"A counted quantity is not a rewritten amount: `StockEntry` has no unit…"*), *Description*, verbatim: *"**1. `Batch` has no `unit` column.** … **The unit lives only on `MenuItem`** (`unit: str = "piece"`), so a batch inherits its unit indirectly through `menu_item_id`."* and *"**3. Two `MenuItem` rows named 'Tiramisu' can carry different units, and a name-level aggregate mixes them.**"*
> - Feature **427** is a **`defer`, vocabulary-only third-party reference** — *"no code is adopted"*, *"the demand is INFERRED, not reported"*. **It described the gap and adopted nothing.**
> - Feature **392** owns the **`MenuItem.unit` *vocabulary*** — *"One sentence in LE31's menu-data boundary stating that `MenuItem.unit` is the unit the item is sold and stocked in, and that the values are a **closed vocabulary** to be chosen by the owner, not free text."* — **a documentation slice. It states that the unit is a closed vocabulary; it does not make the database hold that.**
> - Feature **523** (*"The catalogue's own price can be rewritten with no trace"*) owns **`menu_item.unit_price`'s change history** — and its own *Open questions* 6 records: *"**What about the `MenuItem.unit` and `category`?** They are mutable in the same way the price is. **Recorded, not picked** — the same guard should cover them, and **the implementer should say whether it does**."* **A recorded default that points at an existing guard is not a new slice.**
> - Feature **550** owns the immutability of `menu_item.photo_url` and `menu_item.is_prepared` — **and its Scope names `menu_item.photo_url` and `menu_item.is_prepared` explicitly. `menu_item.unit` is not among the six columns it lists.**
>
> **⭐ NO FEATURE OWNS `menu_item.unit`'s MUTABILITY.** A corpus-wide sweep over `features/` + `specs/` for `menu_item`/`MenuItem` together with `unit` and a mutation term (`rewrit|mutab|immuta|history|event|change`) returns **4 files**, and **every one is a neighbour's mention of a different column or a different concept**: 585 (the catalogue *price's* sign, quoting 523), 427 (the *vocabulary* gap, `defer`), 372 (a note that `menu_item.cost_per_unit` does not exist), 476 (the shipped UI's `addToOrder`, quoting the column list).
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for the demand (no shipped code writes a `MenuItem` today — `backend/app/routers/` holds only `__init__.py` and `tables.py` — so the defect is **latent, not corrupting**).

## Goal

Make the **unit a quantity is counted in** mean one thing: *a quantity in the append-only ledger is denominated in a unit that cannot move underneath it*, and the set of units LE31 sells in is **closed and stated**, not free text.

Concretely, three outcomes:

1. **The unit a historical ledger row is denominated in cannot change.** A `MenuItem`'s unit may be set once; changing it afterwards must be **refused or recorded**, never silently accepted.
2. **The unit vocabulary is closed.** `menu_item.unit` is one of a stated set of units (today: `piece`), not free text — the corpus's own feature **392** already says the values are *"a closed vocabulary to be chosen by the owner"*, and today the column accepts `''`, `'kg'`, and `'kilo-grammes (approx)'` alike.
3. **The rule is written down** in one place, so the next implementer does not have to infer it.

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, the §4.3 stock rule and §3.6 money rule): current stock is **derived** from the ledger — `SUM(qty_delta) WHERE batch_id = X` — and the ledger is the **append-only** record of what happened. **A derived number whose unit is not fixed is a number nobody can check.**

## Scope

**In scope (v1):**

- **A rule that the unit a ledger row is denominated in is fixed.** The implementer chooses the mechanism — a DB-level rule, an app-layer guard, or both — and **records the choice** in *Implementation steps*. The corpus's precedent is features **533 / 537 / 538 / 539**, which each file a *recorded* mutation for their own column.
- **A closed unit vocabulary for `menu_item.unit`** — a stated set of units, with the default (`piece`) in it, and a write that names a unit outside the set **refused**. ⭐ **This must be generated from the same declaration the owner edits**, so that adding a unit is one edit and not two — feature **442** established exactly this argument for the enum columns, and its *Out of scope* explicitly left `menu_item.unit` alone *"because it is not an enum column"*. ⭐ **THIS SLICE IS THE ANSWER TO THAT QUESTION, AND IT MUST SAY SO.**
- **A recorded, permitted correction path** for the legitimate case (a dish that was counted in the wrong unit), ⭐ **with the original unit retained** — the LE31 quality bar is *"reported, never repaired"*.
- **A regression test** that fails on today's schema and passes on the fixed one, asserting **both** halves:
  - a `menu_item.unit` write naming a unit outside the set is **refused** (and an empty string is **refused**);
  - a `menu_item.unit` rewrite on a dish that already has ledger rows is **refused or recorded**, and in the recorded case the **old unit is recoverable**.
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), **or the implementer must record why it cannot**.

## Out of scope

- **The order line's own unit.** LE31 has none — feature **392** owns the statement *"an order line inherits its unit from its menu item and does not carry its own"*. ⭐ **This slice does not add a per-line unit column.** ⭐ **The reason matters: if a per-line unit were added later, the ledger's denominator would have to come from the line and not from the batch, and that would be a different slice.**
- **The ledger's append-only enforcement.** That is feature **421** (the charter names a linter rule for `StockEntry` writes) and feature **470**. ⭐ **This slice does not touch the append-only rule and must not re-implement it** — it says *why* the unit cannot move, and the append-only rule is what makes the consequence permanent.
- **`StockEntry`'s missing `unit` column.** ⭐ **THIS SLICE DOES NOT ADD ONE.** ⭐ **Adding a `unit` column to the ledger is a *different* mechanism from making the unit immutable, and it is **not authorised here**: the corpus has not decided whether the ledger should carry its denominator or the batch should fix it. ⭐ **This slice fixes the unit where it lives (`menu_item.unit`) and does not duplicate it.** ⭐ **The implementer must record that decision explicitly so the next pass does not widen the slice.**
- **`menu_item.unit_price`, `menu_item.name`, `menu_item.category`, `menu_item.photo_url`, `menu_item.is_prepared`.** The catalogue's *price history* is feature **523**; `menu_item.photo_url` and `menu_item.is_prepared` are feature **550**; `menu_item.category`'s canonical value is feature **431**. ⭐ **One column, one owner.**
- **The `Batch` ↔ `MenuItem` edge.** ⭐ **Not this slice.** Feature **569** owns `batch.shift_id`; the batch's own dish is this pass's **Pick B** (feature **588**). ⭐ **The two are siblings on the same row and must not be merged.**
- **The cost / valuation of stock.** The corpus's own note (**372**) is that *"LE31 has **never** said that it will not value stock"* — *"a well-meaning contributor could add `menu_item.cost_per_unit`"*. ⭐ **This slice does not add a cost column and does not open the valuation question.**
- **Any Python file beyond the one write path**, any endpoint the charter does not name, any migration beyond this column's guard.

## Description

### The defect, as observed in LE31's own schema on 2026-12-12

`menu_item.unit` is declared:

```python
unit: str = "piece"
```

**A bare string with a default.** There is no `CHECK`, no enum, no reference to any unit table, and no immutability rule on a dish that has already been sold. Executed on 2026-12-12, against LE31's real schema:

| write | verdict | the ledger row now means |
|---|---|---|
| `UPDATE menu_item SET unit = 'kg' WHERE id = 1` | **ACCEPTED** | `-3 kg` (it meant `-3 portion`) |
| `UPDATE menu_item SET unit = '' WHERE id = 1` | **ACCEPTED** | `-3 ` (no unit at all) |
| `UPDATE menu_item SET unit = 'kilo-grammes (approx)' WHERE id = 1` | **ACCEPTED** | `-3 kilo-grammes (approx)` |
| `UPDATE menu_item SET unit = NULL WHERE id = 1` | **REFUSED** | *(the NOT NULL constraint is the only thing that holds)* |

**The `NOT NULL` constraint is the whole of LE31's protection today**, and it protects against a null unit — not against the wrong unit, and not against a unit that is not a unit.

### The chain, and where it breaks

```
MenuItem.unit          <- the only place a unit is stored
    |
    +-- Batch.menu_item_id -> Batch has NO unit column (PRAGMA-verified)
            |
            +-- StockEntry.batch_id -> StockEntry has NO unit column (PRAGMA-verified)
```

**Two joins, and the denominator lives at the far end of both.** Every ledger row's meaning is carried by a column on a row **three hops away**, which is rewritable, and which the ledger may not correct — because the ledger may not be updated at all.

**⭐ The consequence is worse than a wrong number, because the wrong number is recoverable.** A `qty_delta` that was miswritten can be corrected by an appending ledger row — that is feature **421**'s whole point. But a `qty_delta` of `-3` that was *correct* when it was written and has since been *re-denominated* **cannot be corrected at all**: there is no way to append a row that says *"that −3 was portions, not kilograms"*, because the ledger has no unit column to contradict.

### Why this is the same shape as the money rules, and why the corpus already answered it

Features **404** (numeric `CHECK`s), **411** (precision), **437** (the money columns' guards) and **442** (the five enum columns) all say the same thing about the **money** inputs to LE31's derivations:

> *"A derived number computed over an unconstrained input is a number nobody has checked."* — feature **442**, verbatim.

**`menu_item.unit` is the input to the stock derivation that none of those four reaches.** `qty_remaining` is derived from the ledger; the ledger is denominated in the batch's unit; the batch's unit is the dish's unit; and the dish's unit is free text. **The chain is exactly the shape feature 442 names — and feature 442 explicitly, correctly, left `menu_item.unit` out of its own scope because it was not an enum column. This slice is the slice that answers that.**

## Data model

**Today's DDL, verbatim** (from the parent's probe, `SQLModel.metadata.create_all` on SQLite):

```sql
CREATE TABLE menu_item (
	id INTEGER NOT NULL,
	name VARCHAR NOT NULL,
	category VARCHAR NOT NULL,
	unit_price NUMERIC(10, 2) NOT NULL,
	unit VARCHAR NOT NULL,
	is_prepared BOOLEAN NOT NULL,
	photo_url VARCHAR,
	PRIMARY KEY (id)
)
```

```sql
CREATE TABLE stock_entry (
	id INTEGER NOT NULL,
	batch_id INTEGER NOT NULL,
	qty_delta INTEGER NOT NULL,
	reason VARCHAR NOT NULL,
	ref_order_item_id INTEGER,
	by_user_id INTEGER,
	at DATETIME NOT NULL,
	PRIMARY KEY (id)
)
```

**The target shape — the implementer chooses, and records the choice:**

**Option A — a generated `CHECK` from a closed unit set (the corpus's 442 precedent).** A single `UNITS` declaration in code, and a `CHECK (unit IN (<generated>))` on the column. ⭐ **Advantage: the vocabulary and the constraint cannot drift apart, because both are generated from one declaration.** ⭐ **Disadvantage: it does not stop a *rewrite* from one legal unit to another — it only stops an illegal unit. A separate guard is needed for the rewrite, and the rewrite guard is the *whole* of this slice's headline defect.**

**Option B — an immutability rule on the column, with a recorded correction path.** ⭐ **This is the mechanism the corpus has chosen five times** (features **533** / **537** / **538** / **539** / **550**): *"a price change is a **recorded event**, not a bare `UPDATE`."* A `MenuItemUnitChange` row carrying `menu_item_id`, `from_unit`, `to_unit`, `by_user_id`, `at`. ⭐ **Note the corpus's own warning, from feature **523**: *"a `previous_price` column preserves one change and loses the second"* — so **a column is not enough; a row is.**

**⭐ THE IMPLEMENTER MUST SAY WHICH, AND MUST NOT LEAVE THE OTHER UNANSWERED.** A closed vocabulary without an immutability rule stops `'kilo-grammes (approx)'` and leaves `portion → kg` open — **which is the defect this pass actually found.** An immutability rule without a closed vocabulary leaves `''` and `'kilo-grammes (approx)'` open — **which is the second half of the same defect.** ⭐ **Both halves are in scope, and they are two different mechanisms; the implementer records which one is the `CHECK` and which one is the write path.**

## Implementation steps

1. **Write the failing regression test FIRST.** ⭐ **Assert that `UPDATE menu_item SET unit = 'kg'` on a dish that already has ledger rows is refused (or recorded), and that `UPDATE menu_item SET unit = ''` is refused. The parent's measured baseline on 2026-12-12: **both ACCEPTED.****
2. **Declare the unit set once**, in code, as the single source the constraint and the write path both read. ⭐ **The default `piece` must be in it, and the set is small** — LE31 sells by the piece today.
3. **Attach the closed-vocabulary guard** to `menu_item.unit` — a generated `CHECK` if the dialect allows it, an app-layer guard otherwise, with the choice **recorded**.
4. **Attach the immutability guard** for a dish that already has ledger rows, using the corpus's recorded-event precedent (features 533/537/538/539/550). ⭐ **If the write is refused rather than recorded, say so and say why** — feature **421**'s append-only rule makes a *correction* a ledger row, and the implementer must not confuse a *unit correction* with a *quantity correction*.
5. **State the ordering** against feature **421** (the append-only linter rule) and feature **442** (the enum-column generator). ⭐ **Feature 442's generator is the precedent to copy, and 442's own *Out of scope* is what this slice answers** — the implementer must say how the two generators coexist without duplicating one.
6. **Write the portability note** — SQLite and Postgres must behave the same, or the implementer records why not. ⭐ **Feature **411** established that a dev/prod divergence here means *"the bug ships green and fails in production"*.**
7. **Record the decision about the ledger's missing `unit` column** — this slice does not add one, and the reason must be in the contract so the next pass does not widen it.

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message.

## Dependencies

- **Feature 392 (`le31-menu-item-unit-meaning`)** — owns the **vocabulary**: *"the values are a **closed vocabulary** to be chosen by the owner, not free text"*. ⭐ **This slice implements that claim in the database and must read 392 first** — 392 is the *statement*, this slice is the *enforcement*, and **the vocabulary 392 names must be the vocabulary this slice guards.** ⭐ **If 392 has not landed, this slice must still be able to read the owner-chosen set — the implementer must record where that set lives.**
- **Feature 421 (`le31-stockentry-append-only-linter-rule`)** — owns the **append-only** rule on `StockEntry` writes. ⭐ **This slice does not implement it and must not re-implement it.** ⭐ **Its relevance is the *reason* the consequence is permanent:** because the ledger may not be corrected, a unit that moves under it cannot be undone. ⭐ **The implementer states the ordering.**
- **Feature 442 (`le31-enum-columns-are-varchar-with-no-membership-constraint`)** — owns the **five enum columns** and the *generator* mechanism. ⭐ **This slice follows that precedent for a column 442 explicitly excluded.** ⭐ **The two must not both generate a `CHECK` on the same table without an ordering.**
- **Feature 427 (`le31-a-counted-quantity-is-not-a-rewritten-amount`)** — ⭐ **`defer`, vocabulary-only, no code adopted.** It *described* this gap (and named the exact chain: `Batch` has no `unit` column, the unit lives only on `MenuItem`). ⭐ **This slice adopts no code from 427 and owns the mechanism 427 declined to.**
- **Feature 550 (`le31-an-order-line-s-course-can-be-rewritten…`)** — owns `menu_item.photo_url` and `menu_item.is_prepared` on the same table. ⭐ **Same table, different columns; both must land in the same PR is fine, and the implementer must say which.**
- **Feature 523 (`le31-the-catalogue-s-own-price-can-be-rewritten-with-no-trace`)** — owns `menu_item.unit_price`'s **history**, and its *Open questions* 6 recorded `unit` and `category` as *"recorded, not picked"*. ⭐ **This slice answers that recorded question for `unit`; it does not answer it for `category`.**
- **Feature 388 / 397 / 445 / 569 / 537 / 441 / 582 / 588** — the batch's own dish (**this pass's Pick B**, feature **588**), the batch's shift attribution (**569**), the batch's expiry (**582**), the order-line's dish change event (**537**), the ledger's coherence rule (**441**), the preparer (**445**), the sold-out state (**397**). ⭐ **All are siblings on the batch row; none of them owns `menu_item.unit`.**

## Open questions

1. **What is the unit set?** *Recorded default: **the set the owner names, seeded with `piece`.** Feature **392** says the vocabulary is *"to be chosen by the owner"*, so this slice must not invent a unit LE31 does not sell in — and LE31's own fixture sells by the piece (`MenuItem.unit: str = "piece"`). ⭐ **Recorded so the implementer does not widen the slice into a unit-conversion project.***
2. **Is the rewrite refused, or recorded?** ⭐ **Both are in scope and the implementer must pick ONE for the headline case and say why.** The corpus's precedent is a *recorded* event (features 533/537/538/539/550) and feature **523**'s argument against a `previous_*` column (*"a column preserves one change and loses the second"*) applies here. ⭐ **A refusal is simpler; a record is recoverable. Recorded default: **the recorded event**, because the corpus has chosen it five times and because "reported, never repaired" is the LE31 quality bar.***
3. **Does the ledger need its own `unit` column?** ⭐ **Recorded default: **NO — this slice does not add one.**** ⭐ **The corpus has not decided the question, and this slice answers a different one.** ⭐ **Recorded explicitly so the next pass does not widen the slice.**
4. **What happens to a dish whose unit is changed before it has any ledger rows?** ⭐ **Recorded default: **the guard fires only once the dish has ledger rows; before that the unit is a catalogue edit and is governed by the closed-vocabulary check alone.**** ⭐ **This mirrors feature **523**'s framing — the catalogue has no write path today, so the *history* only matters once something has been sold.**
5. **Is this a charter question?** ⭐ **Recorded default: **NO.** The charter's §4.3 says current stock is *derived* from the ledger and §3.6 fixes the money representation; neither names units. ⭐ **The charter's silence is not a defence — feature **372**'s own note says so — but this slice is not a charter amendment either: it is the corpus's own §4.3 rule applied one level down.**

## Why this matters

**A quantity without a unit is not a quantity; it is a shape.** LE31's whole pitch is *"the stock number is derived, and the tip is derived, and the bill is derived — so they are right."* **Derivation is only as good as its inputs, and this input is the one no existing slice touches.**

**The consequence is not a wrong number — it is a wrong number that cannot be fixed.** Every other money defect the corpus has found (features 404, 411, 432, 437, 442, 451, 467, 471) is a wrong number that a later write can correct or a guard can refuse. **This one is different: the ledger row is append-only by charter, so when the unit moves, the row that carried the truth becomes permanently wrong and no write may correct it.** ⭐ **This is the same severity argument feature **582** makes for a batch's expiry — *"a genuinely expired batch can be made to look live"* — applied to the denominator of every stock number in the system.**

**And it is silent in the worst way.** A `qty_delta` of `-3` looks exactly right in every query. **Only the join to `MenuItem.unit` reveals that it now means kilograms.** A stock report that reads `SUM(qty_delta)` will print a perfectly plausible number for a dish that was never weighed.

**The owner's own question, verbatim from feature 427:** *"how much tiramisu do I have?"* — *"has no single answer in LE31's schema, and the answer depends entirely on which query the developer happens to write."* **This slice does not fix that question; it fixes the reason it is unanswerable — that the answer's unit can change under the asker.**

**The cost of getting it right.** One declaration of the unit set, one generated `CHECK`, one immutability guard with a recorded-event table, one test file. Roughly **2–4 hours**, fully reversible (drop the constraint, drop the table). ⭐ **The second-order payoff: the closed vocabulary means the *catalogue* and the *ledger* agree by construction, because there is exactly one place the vocabulary is written down.**

## Evidence

**All numbers in this section were produced by the parent's own probe on 2026-12-12**, run against LE31's real schema built from `backend/app/models.py` (`SQLModel.metadata.create_all` on a throwaway SQLite file). The probe is at `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_a_unit.py` and its output at `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_a_unit.json`. ⭐ **Every write was COMMITTED and every read used the SAME connection**, so the readings are the values the probe wrote.

| # | write | verdict | the ledger row then means |
|---|---|---|---|
| A2 | `UPDATE menu_item SET unit = 'kg' WHERE id = 1` | **ACCEPTED** | `-3 kg` (it meant `-3 portion`) |
| A8 | `UPDATE menu_item SET unit = '' WHERE id = 1` | **ACCEPTED** | `-3 ` |
| A10 | `UPDATE menu_item SET unit = 'kilo-grammes (approx)' WHERE id = 1` | **ACCEPTED** | `-3 kilo-grammes (approx)` |
| A7 | `UPDATE menu_item SET unit = NULL WHERE id = 1` | **REFUSED** — `NOT NULL constraint failed: menu_item.unit` | — |

- `A4`: `the_ledger_row_is_the_same_row: true`, `the_row_it_points_at_is_the_same_row: true`. **The row did not change. Its meaning did.**
- `A5` — `PRAGMA table_info(stock_entry)` → `['id', 'batch_id', 'qty_delta', 'reason', 'ref_order_item_id', 'by_user_id', 'at']`. **No `unit` column.**
- `A6` — `PRAGMA table_info(batch)` → `['id', 'menu_item_id', 'qty_start', 'qty_remaining', 'prepared_at', 'expires_at', 'photo_url', 'notes']`. **No `unit` column.**
- `A12` — the `menu_item` DDL, quoted verbatim in *Data model*.

**Ownership, measured by the parent over `features/` + `specs/` on 2026-12-12:** the sweep for `menu_item`/`MenuItem` together with `unit` and a mutation term returns **4 files**, and each is a neighbour's mention of a *different* column or a *different* concept (585 · 427 · 372 · 476). **No feature's Title or Goal claims `menu_item.unit`'s mutability.** ⭐ **Feature **392** owns the *vocabulary statement*; feature **427** is a `defer` third-party reference; feature **523** owns the *price's* history; feature **550** owns `menu_item.photo_url` and `menu_item.is_prepared`.**

**Demand: unevidenced, and stated as such.** No shipped code writes a `MenuItem` today — `backend/app/routers/` holds only `__init__.py` and `tables.py`. **The defect is real and machine-checkable; the frequency of a unit rewrite is not evidenced.** ⭐ **The contract keeps those two claims apart, and the corpus's own rule applies: *a zero-hit result is a candidate, not a licence* — but a *proven* defect is a candidate that is ready to file.**

## Adjacent work (recorded, NOT picked)

- ⭐ **`menu_item.category`'s mutability** — feature **523** recorded it (*"They are mutable in the same way the price is"*), and feature **431** owns the category's **canonical stored value** while feature **434** owns the *read-time* normalisation. ⭐ **The mutability of `category` is a separate column and a separate slice; recorded here, not picked.**
- ⭐ **`batch.menu_item_id`'s mutability** — ⭐ **THIS PASS'S PICK B** (feature **588**). **Not picked here.** ⭐ **It is a sibling on the batch row and the two must not be merged.**
- ⭐ **`derived_tip.formula_version`'s membership constraint** — ⭐ **THIS PASS'S PICK C** (feature **589**). **Not picked here.** ⭐ **Different table, different layer.**
- **The `StockEntry` ledger's missing `unit` column** — recorded in *Open questions* 3 with a recorded default of **NO**. ⭐ **Recorded, not picked.**
- **Feature 427's name-level aggregate question** (*"sum by name and you get a number with no unit"*) — a `defer` vocabulary reference that owns no rule. ⭐ **Recorded, not picked.**
- **The stock *valuation* question** — feature **372** records it (*"LE31 has never said that it will not value stock"*). ⭐ **Recorded, not picked.**
- **Feature 388 / 397 / 445 / 569 / 537 / 441 / 550 / 582 / 588 / 589** — the batch's dish (**588**), the sold-out state (**397**), the preparer (**445**), the shift attribution (**569**), the order-line's dish change (**537**), the ledger coherence rule (**441**), the batch's metadata immutability (**550**), the batch's expiry (**582**), the tip's version membership (**589**). ⭐ **All owned or this pass's picks; not re-picked.**
