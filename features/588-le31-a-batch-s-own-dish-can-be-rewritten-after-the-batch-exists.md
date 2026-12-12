# Feature 588 — A batch's own dish can be rewritten after the batch exists: `batch.menu_item_id` is freely rewritable in place, and it silently breaks the ledger coherence rule

> **Slug:** `le31-a-batch-s-own-dish-can-be-rewritten-after-the-batch-exists`  ·  **HANDOFF:** `specs/le31-a-batch-s-own-dish-can-be-rewritten-after-the-batch-exists-HANDOFF.md`
>
> **Pick B of Daily Brainstorm 2026-12-12.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-12 by the parent.**
>
> `backend/app/models.py`, `class Batch`, verbatim (lines 96–111):
>
> ```python
> class Batch(SQLModel, table=True):
>     """A concrete prepared quantity of a MenuItem for a specific day.
>
>     E.g. '8 pieces of Tiramisu, prepared 09:00 today'.
>     """
>     __tablename__ = "batch"
>
>     id: int | None = Field(default=None, primary_key=True)
>     menu_item_id: int = Field(foreign_key="menu_item.id")
>     qty_start: int
>     qty_remaining: int
>     prepared_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
>     expires_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
>     photo_url: str | None = None
>     notes: str | None = None
> ```
>
> **⭐ THE FINDING, AS OBSERVED BY EXECUTION ON 2026-12-12** (parent-run probe, `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_c_recheck.py`, against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file):
>
> ```
> C1_before   batch 1 -> menu_item_id = 1   (Lasagne)
>             order line 1 -> menu_item_id = 1, qty 1, status 'new'
>             ledger row: qty_delta -1, reason 'sale', ref_order_item_id 1
>             batch_vs_line_same_dish: true
> C2          UPDATE batch SET menu_item_id = 2 WHERE id = 1     ->  ACCEPTED
> C3_after    batch 1 -> menu_item_id = 2   (Salad)
>             order line 1 -> menu_item_id = 1, qty 1, status 'new'   (UNCHANGED)
>             ledger row: qty_delta -1, reason 'sale', ref_order_item_id 1  (UNCHANGED)
>             batch_vs_line_same_dish: false
> C4          feature 441's rule, "batch.menu_item_id == order_item.menu_item_id",
>             read AFTER the rewrite:  holds_now: false
> C6          UPDATE batch SET menu_item_id = NULL WHERE id = 1   ->  REFUSED (NOT NULL)
> C7          UPDATE batch SET menu_item_id = 777 WHERE id = 1   ->  ACCEPTED  (a dish that does not exist)
> C10         the table keeps only the LAST value; the earlier dish names are gone
> ```
>
> **⭐ THE CORPUS'S OWN COHERENCE RULE IS DEFEATED BY A BARE `UPDATE`.** Feature **441** (*"a `StockEntry` may name a batch and an order line for different dishes"*) specifies the rule *"**`batch.menu_item_id == order_item.menu_item_id`**"*. Executed: after `UPDATE batch SET menu_item_id = 2`, that rule **no longer holds** — and it holds nowhere else, because the ledger is append-only by charter and the wrong row can never be corrected.
>
> **⭐ AND THE CORPUS'S OWN POINTER TO THIS RULE IS WRONG — IT NAMES A FEATURE THAT OWNS SOMETHING ELSE ENTIRELY.** Three feature contracts point *"batch.menu_item_id's mutability"* at **feature 539**:
>
> - Feature **582** (*"A batch's expiry can be rewritten after the fact"*), *Out of scope*, verbatim: *"**`batch.menu_item_id`'s mutability.** Feature **539**. **Not touched.**"* and *Adjacent work*: *"**`batch.menu_item_id`'s mutability** — feature **539**. ⭐ **Owned; not re-picked.**"*
> - Feature **569** (*"A batch has no link to the shift it was prepared in"*), *Out of scope*, verbatim: *"**`Batch.menu_item_id`'s mutability.** Feature **539**. **Not touched.**"*
> - Feature **586** (*"A paid bill can exist with no tip at all"*), *Adjacent work (recorded, NOT picked)*, verbatim: *"⭐ **`Batch.menu_item_id`'s mutability** — the batch's own dish can be rewritten after the batch exists. ⭐ **THIS PASS'S PICK C** (feature 588). **Not picked here.**"*
>
> **⭐ FEATURE 539 IS *"A seated visit's server can be rewritten, and the bill's closer stops being the person whose table it was"*.** Its *Scope*, verbatim, is **entirely about a new `VisitServerChange` table** — *"One new table — `VisitServerChange` — recording `visit_id`, `from_server_id`, `to_server_id`, `by_user_id`, `at`"* and *"One write-path rule: the server of a seated visit may be changed only through a helper…"*. **It mentions `batch.menu_item_id` exactly once, and only in passing** (as a field of the order line it was executing against). ⭐ **THE POINTER NAMES THE WRONG FEATURE, AND A POINTER IS A HYPOTHESIS, NOT AN OWNERSHIP.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for the demand (no shipped code writes a `Batch` today — `backend/app/routers/` holds only `__init__.py` and `tables.py` — so the defect is **latent, not corrupting**).

## Goal

Make the **dish a batch is of** mean one thing: *a prepared batch keeps the dish it was prepared for, and the ledger rows that point at it stay coherent with the order lines they claim to serve.*

Concretely, four outcomes:

1. **A batch's dish cannot be swapped after the batch exists.** The `batch.menu_item_id` a batch was prepared with is fixed; changing it afterwards must be **refused or recorded**, never silently accepted.
2. **Feature 441's coherence rule holds afterwards, not only at write time.** The rule *"the batch and the order line name the same dish"* must remain true for every row in the ledger, forever — and not merely at the moment the row was written.
3. **The ledger's wrong row can be identified.** ⭐ **The ledger may not be corrected (feature **421** owns the append-only rule), so the implementer must decide what happens to a batch whose dish is swapped *before* any sale — and that decision must be recorded.**
4. **The rule is written down** in one place, so the next implementer does not have to infer it.

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, the §4.3 stock rule and the batch provenance rule): a batch is *"a concrete prepared quantity of a MenuItem for a specific day"* — **the `MenuItem` in that sentence is part of the batch's identity, not a label on it.**

**⭐ AND THE CORPUS ALREADY PROVED THE CONSEQUENCE ONCE, IN A DIFFERENT COLUMN.** Feature **537** (*"An order line's dish can be swapped after the line exists"*), verbatim:

> *"⭐ **AND THE REWRITE DEFEATS A FILED FEATURE'S OWN RULE.** Feature **441** … specifies the rule *"`batch.menu_item_id == order_item.menu_item_id`"*, and its own text says it *"reads `menu_item_id` **through** the order line"*. That rule is enforced **at the write path, at the moment the ledger row is written** — so it was true when the row was written. **It is not true afterwards.** A later rewrite of the line's `menu_item_id` makes the ledger row permanently, silently incoherent, and the ledger is append-only by charter, so the wrong row can never be corrected: **feature 441's coherence check becomes a check of a value that has since moved.**"*

**⭐ THAT IS THE *MIRROR IMAGE* OF THIS DEFECT.** Feature **537** files the rewrite of the **order line's** dish. **This feature files the rewrite of the *batch's* dish** — the other end of the very same rule. ⭐ **Both breaks make feature 441's coherence check a check of a value that has since moved, and only one of the two was filed.**

## Scope

**In scope (v1):**

- **An immutability rule** for `batch.menu_item_id` — the implementer chooses the mechanism (a DB-level rule, an app-layer guard, or both) and **records the choice** in *Implementation steps*. ⭐ **The corpus's precedent is explicit and is the mechanism this slice must follow**: features **533 / 537 / 538 / 539 / 550** each file a *recorded* mutation (an audit column or a transition record) for their own column, and feature **537** — *the mirror of this slice* — owns the order line's dish change event.
- **A recorded, permitted correction path** for the legitimate case (a batch prepared for the wrong dish), ⭐ **with the original dish retained** — the LE31 quality bar is *"reported, never repaired"*.
- **A rule that keeps feature 441's coherence check true after the fact**, not only at write time. ⭐ **The implementer must state how: a write path that refuses the swap, or a recorded swap that 441's check can see.** ⭐ **The two must not be confused — a recorded swap that 441's check cannot see does not keep 441's rule true, and this slice must say which it is.**
- **A regression test** that fails on today's schema and passes on the fixed one, asserting:
  - a `batch.menu_item_id` rewrite on a batch that already has ledger rows is **refused (or recorded)**;
  - after the fix, feature 441's rule `batch.menu_item_id == order_item.menu_item_id` **still holds** for every ledger row;
  - the **negative control** — a rewrite on a batch with **no** ledger rows is permitted, because nothing depends on it yet.
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), **or the implementer must record why it cannot**.

## Out of scope

- **`order_item.menu_item_id`.** ⭐ **Feature **537** owns it — *"the order line's dish can be swapped after the line exists"* — with its own change-event mechanism. ⭐ **This slice is the batch row, not the order line.** ⭐ **They are the two ends of one rule and they must NOT be merged, and each must name the other.**
- **The ledger's coherence rule itself** (`batch.menu_item_id == order_item.menu_item_id`). ⭐ **Feature **441** owns it.** ⭐ **This slice does not re-implement 441's check and does not widen it — it makes the rule *stay true*, which is a different question from *what the rule is*.** ⭐ **The implementer must read 441 first.**
- **The ledger's append-only enforcement.** Features **421** and **470**. ⭐ **Not touched.**
- **The order line's own dish change event.** Feature **537**. ⭐ **Not touched.** ⭐ **This slice must land **before or with** 537's rule landing, or the two must at least agree — because the same coherence check reads both columns.**
- **`batch.qty_start`, `batch.notes`, `batch.photo_url`.** ⭐ **Feature **550** owns all three explicitly** (they are three of the six columns in its *Scope*). ⭐ **One column, one owner.**
- **`batch.prepared_at` / `batch.expires_at`.** Features **568** / **543** / **582**.
- **`batch.qty_remaining`.** Feature **374** owns the derivation; feature **471** owns the stored-vs-derived contradiction.
- **`batch.shift_id`.** Feature **569**.
- **The batch's preparer.** Feature **445**.
- **The sold-out state.** Feature **397**.
- **`menu_item.unit`'s mutability.** ⭐ **THIS PASS'S PICK A** (feature **587**). **Not picked here.** ⭐ **Same table family, different layer.**
- **A `Batch` → `MenuItem` FK-enforcement change.** ⭐ **Feature **427** owns SQLite's `PRAGMA foreign_keys` being off** (every declared FK is unenforced in dev while Postgres enforces it in prod). ⭐ **This slice does not enable it and must not re-implement it** — ⭐ **it may *cite* it, because the observed `menu_item_id = 777` acceptance is a consequence of 427's gap and not of this slice's.**
- **Any Python file beyond the one write path**, any endpoint the charter does not name, any migration beyond this column's guard.

## Description

### The defect, as observed in LE31's own schema on 2026-12-12

`batch.menu_item_id` is declared:

```python
menu_item_id: int = Field(foreign_key="menu_item.id")
```

**A plain writable foreign key.** There is no immutability rule, no recorded change, and no check that the dish still matches what the ledger and the order lines say. Executed on 2026-12-12, against LE31's real schema:

| write | verdict | what the rule says afterwards |
|---|---|---|
| `UPDATE batch SET menu_item_id = 2 WHERE id = 1` | **ACCEPTED** | feature **441**'s `batch.menu_item_id == order_item.menu_item_id` → **`holds_now: false`** |
| `UPDATE batch SET menu_item_id = NULL WHERE id = 1` | **REFUSED** — `NOT NULL constraint failed: batch.menu_item_id` | — |
| `UPDATE batch SET menu_item_id = 777 WHERE id = 1` | **ACCEPTED** | the batch now names a dish that does not exist |

### The two consequences, and why the second is permanent

**1. The ledger becomes incoherent.** The ledger row (`qty_delta -1`, `reason 'sale'`, `ref_order_item_id 1`) is **unchanged** — same row, same numbers — but the batch it points at now names a different dish. ⭐ **The ledger row is the only record of what was sold, and it is append-only by charter (feature **421**), so the wrong row can never be corrected.** ⭐ **The parent's probe measured it directly: `the_ledger_row_is_the_same_row: true`, and feature 441's rule reads `holds_now: false`.**

**2. The batch's own history is erased.** `C10` measured it: the table keeps only the **last** `menu_item_id` — *"the earlier dish names are gone"*. ⭐ **So "was this batch prepared for the tiramisu or the lasagne?" is unanswerable afterwards, and so is "how much tiramisu did we sell today?"** ⭐ **That second question is the corpus's own, from feature **427**: *"how much tiramisu do I have? — has no single answer in LE31's schema, and the answer depends entirely on which query the developer happens to write."* ⭐ **This slice makes the answer stable.**

### Why this is the same shape as five already-filed siblings, and the one that was missed

The corpus has filed a *recorded mutation* for every column of this row except this one:

| column | owner | mechanism |
|---|---|---|
| `batch.prepared_at` | **568** | the preparation instant cannot move |
| `batch.expires_at` | **582** | the expiry cannot move |
| `batch.qty_start` | **550** | the prepared count cannot move |
| `batch.notes` | **550** | the preparer's note cannot move |
| `batch.photo_url` | **550** | the photo cannot move |
| `batch.shift_id` | **569** | the owning shift cannot be guessed afterwards |
| **`batch.menu_item_id`** | ⭐ **nobody — the corpus's pointer says 539, which owns the visit's server** | ⭐ **this slice** |

**⭐ AND THE CORPUS'S OWN POINTER IS WRONG.** Features **582** and **569** both record *"`batch.menu_item_id`'s mutability — feature 539. Owned; not re-picked."* **Feature 539 is *"A seated visit's server can be rewritten…"*, whose *Scope* is a new `VisitServerChange` table and a server-handover write rule. It does not own this column — its only mention of `menu_item_id` is incidental, in an order-line fixture.** ⭐ **The corpus has been recording this rule as owned for at least two passes on the strength of a number, and the number points at the wrong contract.** ⭐ **This is the same failure the corpus already names: *"never resolve an owning feature by NUMBER from a prior pass's note — resolve it by SUBJECT, from the file's own Title."***

## Data model

**Today's DDL, verbatim** (from the parent's probe, `SQLModel.metadata.create_all` on SQLite):

```sql
CREATE TABLE batch (
	id INTEGER NOT NULL,
	menu_item_id INTEGER NOT NULL,
	qty_start INTEGER NOT NULL,
	qty_remaining INTEGER NOT NULL,
	prepared_at DATETIME,
	expires_at DATETIME,
	photo_url VARCHAR,
	notes VARCHAR,
	PRIMARY KEY (id),
	FOREIGN KEY(menu_item_id) REFERENCES menu_item (id)
)
```

**The target shape — the implementer chooses, and records the choice:**

**Option A — a recorded change event (the corpus's five-times-chosen precedent).** A `BatchDishChange` row carrying `batch_id`, `from_menu_item_id`, `to_menu_item_id`, `by_user_id`, `at`. ⭐ **Feature **523**'s argument applies verbatim: *"a `previous_price` column preserves one change and loses the second"* — **so a column is not enough; a row is.** ⭐ **Feature **537** — *the mirror of this slice* — owns exactly this mechanism for `order_item.menu_item_id`, and this slice must use the same shape so the two are one family.**

**Option B — a refusal.** The dish of a batch that has ledger rows cannot be changed at all. ⭐ **Simpler, and it is a legitimate choice — but it must be recorded, and the implementer must say what happens to the legitimate case (a batch prepared for the wrong dish).**

**⭐ THE IMPLEMENTER MUST RECORD WHICH, AND MUST ANSWER THE COHERENCE QUESTION EXPLICITLY.** Under Option A, a *recorded* swap means feature **441**'s check must be able to see the record — otherwise 441's rule is still false afterwards and the ledger is still incoherent, just with a paper trail. ⭐ **That is the whole point of the slice, and it is the question a reviewer must ask first.**

## Implementation steps

1. **Write the failing regression test FIRST.** ⭐ **Assert that `UPDATE batch SET menu_item_id = 2` on a batch with ledger rows is refused (or recorded), and that afterwards feature 441's rule still holds. The parent's measured baseline on 2026-12-12: **the `UPDATE` was ACCEPTED and 441's rule read `holds_now: false`.****
2. **Read feature 441 first** and state, in the contract, how this slice keeps its rule true — by refusing the swap, or by making 441's check able to see a recorded swap. ⭐ **Without that statement, this slice is a duplicate of 441 with a different verb.**
3. **Implement the recorded-event mechanism** following feature **537**'s shape for the order line, so the two ends of the coherence rule are one family. ⭐ **The implementer names the table and its columns.**
4. **Attach the guard at the write path**, and state the ordering against feature **537** — ⭐ **if 537's rule lands first, the two must agree; if this slice lands first, 537 must read it.**
5. **Handle the no-ledger-rows case** — the negative control — and record it.
6. **Write the portability note** — SQLite and Postgres must behave the same, or the implementer records why not. ⭐ **Feature **427** must be cited: the observed `menu_item_id = 777` acceptance is 427's gap, not this slice's, and a reviewer who reads the probe's `C7` line must not blame this rule.**
7. **Record the decision about the dangling foreign key** — this slice does not enable `PRAGMA foreign_keys`, and the implementer must say so.

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message.

## Dependencies

- **Feature 441 (`le31-stockentry-may-name-a-batch-and-an-order-line-for-different-dishes`)** — ⭐ **THE RULE THIS SLICE MAKES STAY TRUE.** The implementer must read it first. ⭐ **This slice does not own the rule and must not widen it.**
- **Feature 537 (`le31-an-order-line-s-dish-can-be-swapped-after-the-line-exists`)** — ⭐ **THE MIRROR OF THIS SLICE.** It owns `order_item.menu_item_id`'s change event and states the same coherence argument for the order-line end. ⭐ **The two must not be merged, and each must name the other.** ⭐ **Ordering: whichever lands first, the other must read it.**
- **Feature 421 (`le31-stockentry-append-only-linter-rule`)** — owns the append-only rule on `StockEntry` writes. ⭐ **This slice does not implement it.** ⭐ **Its relevance is the *permanence* of the consequence: because the ledger may not be corrected, a batch whose dish moves leaves a permanently wrong row behind.**
- **Feature 550 (`le31-an-order-line-s-course-can-be-rewritten-after-the-line-exists…`)** — owns `batch.qty_start`, `batch.notes`, `batch.photo_url`, `menu_item.photo_url`, `menu_item.is_prepared`, `order_item.course`. ⭐ **Same table, disjoint columns. ⭐ **Feature 550's *Scope* names its six columns explicitly and `batch.menu_item_id` is NOT among them — so this slice does not duplicate it.****
- **Features 568 / 582 / 543 / 374 / 471 / 569 / 445 / 397** — the batch's other columns and edges. ⭐ **All owned; not re-picked.**
- **Feature 427 (`le31-sqlite-never-enables-pragma-foreign-keys`)** — owns the unenforced FK in dev. ⭐ **Cited, not re-implemented.**
- **Feature 587 (this pass's Pick A)** — `menu_item.unit`'s mutability. ⭐ **Same family, different layer; not merged.**
- **Feature 589 (this pass's Pick C)** — `derived_tip.formula_version`'s membership. ⭐ **Different table; not merged.**

## Open questions

1. **Refuse, or record?** ⭐ **Recorded default: **record** — a `BatchDishChange` row, following feature **537**'s mechanism for the order line.** ⭐ **The corpus has chosen the recorded event five times (533/537/538/539/550) and "reported, never repaired" is the LE31 quality bar. ⭐ **Recorded so the implementer does not default to the simpler refusal without saying so.**
2. **What happens to a batch whose dish is swapped *before* any sale?** ⭐ **Recorded default: **permitted** — nothing depends on it yet, and the negative control in *Scope* requires it. ⭐ **Recorded so the guard is not over-broad.**
3. **Should the ledger's own row record the dish it was written against?** ⭐ **Recorded default: **NO in this slice.** ⭐ **Feature **441** owns the coherence rule and feature **421** owns the append-only write path; adding a dish column to the ledger is a different mechanism and is **not authorised here.** ⭐ **Recorded explicitly so the next pass does not widen the slice.**
4. **Does this slice fix the corpus's wrong pointer?** ⭐ **Recorded default: **NO — this slice does not edit features 582 or 569.** ⭐ **Their rows are their record. ⭐ **The implementer of those slices, or a later pass, may add a correction note; this slice records the fact here and in *Adjacent work*.****
5. **Is a dish swap ever legitimate?** ⭐ **Recorded default: **yes — a batch prepared for the wrong dish** — which is why the correction path is in scope and is a *recorded* correction with the original retained. ⭐ **Recorded so the implementer does not treat the rule as absolute.**

## Why this matters

**The batch is the join. Lose it and every stock number in the system loses its meaning.** `qty_remaining` is derived from the ledger; the ledger points at the batch; the batch names the dish. ⭐ **This is the same sentence feature **442** writes about the money inputs — *"a derived number computed over an unconstrained input is a number nobody has checked"* — with the input being the **dish**, and with the consequence being *permanent* because the ledger cannot be corrected.**

**And it is the same consequence the corpus already filed once, on the other end of the same rule.** Feature **537** proved that rewriting an *order line's* dish defeats 441's coherence check. ⭐ **This pass measured that rewriting a *batch's* dish defeats it too — and the corpus had been recording this column as owned since at least feature 582.** ⭐ **One end of a rule was filed; the other end was marked done.**

**The cost of getting it right.** One event table, one write-path guard, one test file. Roughly **2–4 hours**, fully reversible (drop the table, drop the guard). ⭐ **The second-order payoff: the batch's dish becomes a *fact about the batch* rather than a *current setting*, and the corpus's own stock questions — "how much tiramisu did we sell today?" — get a single answer.**

## Evidence

**All numbers in this section were produced by the parent's own probe on 2026-12-12**, run against LE31's real schema built from `backend/app/models.py` (`SQLModel.metadata.create_all` on a throwaway SQLite file). The probe is at `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_c_recheck.py` and its output at `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_c_recheck.json`. ⭐ **Every write was COMMITTED and every read used the SAME connection.**

- `C2` — `UPDATE batch SET menu_item_id = 2 WHERE id = 1` → **ACCEPTED**.
- `C1_before` / `C3_after` — the batch's `menu_item_id` went **1 → 2**; the order line's `menu_item_id` stayed **1**; the ledger row's `qty_delta` (-1), `reason` ('sale') and `ref_order_item_id` (1) stayed **unchanged**; `batch_vs_line_same_dish` went **true → false**.
- `C4` — feature 441's rule, read after the rewrite: **`holds_now: false`**.
- `C6` — `UPDATE batch SET menu_item_id = NULL` → **REFUSED**, `NOT NULL constraint failed: batch.menu_item_id`.
- `C7` — `UPDATE batch SET menu_item_id = 777` → **ACCEPTED** (a dish that does not exist).
- `C10` — *"the table keeps only the LAST value; the earlier dish names are gone."*
- `C6_ddl` — the `batch` DDL, quoted verbatim in *Data model*.

**Ownership, measured by the parent over `features/` + `specs/` on 2026-12-12:** the sweep for `batch` together with `menu_item_id` and an immutability/mutation term returns **6 features** — 582, 569, 537, 564, 441, 586 — and **every one is either a neighbour's mention of a *different* column or an explicit pointer to feature 539**, whose own *Scope* is a `VisitServerChange` table for the **visit's server**. ⭐ **Feature **550**'s *Scope* lists its six columns explicitly and `batch.menu_item_id` is not among them. ⭐ **No feature's Title or Goal claims `batch.menu_item_id`'s mutability.**

**Demand: unevidenced, and stated as such.** No shipped code writes a `Batch` today — `backend/app/routers/` holds only `__init__.py` and `tables.py`. **The defect is real and machine-checkable; the frequency of a dish swap is not evidenced.** ⭐ **The corpus's own rule applies: *"a zero-hit result is a candidate, not a licence"* — but a *proven* defect, ownership-verified against the corpus's own text, is ready to file.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The corpus's wrong pointer** — features **582** and **569** record *"`batch.menu_item_id`'s mutability — feature 539. Owned; not re-picked."* ⭐ **Feature 539 owns the *visit's server*.** ⭐ **Recorded here so the next pass does not inherit the pointer and skip the rule.**
- ⭐ **`derived_tip.formula_version`'s membership constraint** — ⭐ **THIS PASS'S PICK C** (feature **589**). **Not picked here.**
- ⭐ **`menu_item.unit`'s mutability** — ⭐ **THIS PASS'S PICK A** (feature **587**). **Not picked here.** ⭐ **Same table family, different layer.**
- **The batch's shift attribution** — feature **569**. ⭐ **Owned; not re-picked.**
- **The batch's expiry and preparation instants** — features **582** / **568** / **543**. ⭐ **Owned; not re-picked.**
- **The batch's metadata immutability** (`qty_start`, `notes`, `photo_url`) — feature **550**. ⭐ **Owned; not re-picked.**
- **The ledger's coherence rule** — feature **441**. ⭐ **Owned; this slice makes it stay true and does not re-implement it.**
- **The order line's dish change event** — feature **537**. ⭐ **Owned; not re-picked.**
- **The ledger's append-only enforcement** — features **421** / **470**. ⭐ **Owned; not re-picked.**
- **The unenforced foreign key in dev** — feature **427**. ⭐ **Cited, not re-picked.**
