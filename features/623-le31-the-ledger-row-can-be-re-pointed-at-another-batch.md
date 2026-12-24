# Feature 623 — The ledger row can be re-pointed at another batch: `stock_entry.batch_id` is freely rewritable, and a sale of cake can be re-stated as a sale of pie — or as a sale against a *different cake batch*, which no rule can see

> **Slug:** `le31-the-ledger-row-can-be-re-pointed-at-another-batch`  ·  **HANDOFF:** `specs/le31-the-ledger-row-can-be-re-pointed-at-another-batch-HANDOFF.md`
>
> **Pick B of Daily Brainstorm 2026-12-24.** **FIRST-PARTY — the defect is in LE31's own schema, and it is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-24 by the parent.**
>
> ⭐ **THE LAYER LENS: THE RULE EXISTS AT ONE LAYER AND IS SILENT AT THE OTHER.** ⭐ **Feature 441 owns a *coherence* rule — `batch.menu_item_id == order_item.menu_item_id`, read *through* the order line — enforced at the write path, *"at the moment the ledger row is written"*.** ⭐ **It says nothing about the ledger row's own `batch_id` moving afterwards.** ⭐ **And the corpus already noticed the gap: feature 537's own text says 441's rule *"is enforced at the write path … so it was true when the row was written. It is not true afterwards."***

`backend/app/models.py`, `class StockEntry`, verbatim (lines 113–126):

```python
class StockEntry(SQLModel, table=True):
    """Append-only ledger. Never UPDATE or DELETE rows.

    Current stock for a batch = SUM(qty_delta) WHERE batch_id = X.
    """
    __tablename__ = "stock_entry"

    id: int | None = Field(default=None, primary_key=True)
    batch_id: int = Field(foreign_key="batch.id", index=True)
    qty_delta: int              # positive = added, negative = consumed
    reason: StockReason
    ref_order_item_id: int | None = None
    by_user_id: int | None = None
    at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
```

⭐ **THE TABLE'S OWN DOCSTRING NAMES THE COLUMN THAT CARRIES THE MEANING:** *"Current stock for a batch = SUM(qty_delta) WHERE batch_id = X."* ⭐ **`batch_id` is not one field among several — it is the **key** the whole stock derivation groups by.**

## Goal

Make **one sentence** true that the table's own docstring already asserts and the schema does not:

> **A ledger row's batch is the batch it was written about — and it cannot be moved to another batch afterwards.**

Concretely, four outcomes:

1. **The row's batch is part of the row's identity, fixed at construction.** A ledger row that says *"−1 cake, at 12:00"* cannot afterwards say *"−1 pie"*.
2. ⭐ **THE RE-POINT THAT NO COHERENCE RULE CAN SEE.** ⭐ **Re-pointing the row to a *different batch of the **same dish*** satisfies feature 441's rule perfectly** — the dish still matches — ⭐ **and the sale is silently charged to the wrong batch's stock. ⭐ **This is the sharp half of the defect, and it is the half a coherence rule cannot address.**
3. ⭐ **THE WRITE PATH IS THE RIGHT PLACE, AND THE WRITE PATH DOES NOT EXIST YET.** ⭐ **Feature 421 owns *"the single write path"* and records verbatim that *"Nothing writes `StockEntry` today; this feature provides the **guard rails** for that future writer, not the writer."* ⭐ **This slice is a guard rail on the row's identity, and it must land with or before the writer it constrains.**
4. ⭐ **THE ROW'S OTHER FIXED FIELDS ARE A SIBLING SLICE, NOT A BUNDLE.** ⭐ **The ledger row's own *instant* (`at`) is THIS PASS'S PICK C (feature 624)** — ⭐ **a sibling slice on the same table, filed separately, and the two must AGREE on the mechanism.**

## Scope

**In scope (v1):**

- ⭐ **A rule that a ledger row's `batch_id` is fixed at construction**, enforced at the write path:
  - a ledger row is constructed with its batch and **that batch never changes**;
  - ⭐ **the correction path is an APPEND, never an edit** — ⭐ **feature 421 already owns the `StockReason` reversal/correction member, and this slice reuses it rather than adding a second.**
- ⭐ **THE CONSTRUCTOR-SIDE RULE, NOT AN UPDATE-SIDE RULE.** ⭐ **A lint rule that rejects `UPDATE stock_entry` (feature 421's mechanism) is a *different* mechanism from a rule that says *which values a row's identity consists of*.** ⭐ **This slice states the identity; 421's lint is the second line of defence, not the first.**
- ⭐ **THE RE-EXPRESSION CASE, EXPLICITLY.** ⭐ **The rule must be stated so that it also forbids moving a row to a *different batch of the same dish*.** ⭐ **A rule that only checked the dish would pass the measurement in *Description* — and that is the point.**
- **A regression test** that fails on today's schema and passes on the fixed one, and that asserts **all three** directions:
  1. ⭐ **a ledger row written against batch 1 stays against batch 1** — and the stock derivation's per-batch sums are unchanged;
  2. ⭐ **moving the row to batch 2 (same dish) is REFUSED** — ⭐ **and the test asserts the row's `batch_id` did **not** move** (the *"the state did not move"* assertion);
  3. ⭐ **moving the row to batch 3 (a different dish) is REFUSED** — ⭐ **and the test asserts that feature 441's coherence rule, read *through* the order line, is still satisfied afterwards** (⭐ **because 441's rule would be defeated by the move, this slice must not leave it defeated**).
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), **or the implementer must record why it cannot**.

## Out of scope

- ⭐ **THE LEDGER COHERENCE RULE** (`batch.menu_item_id == order_item.menu_item_id`). ⭐ **Feature 441 owns it**, and 441's *Out of scope* says so explicitly. ⭐ **This slice does not add it, does not re-implement it, and does not bundle it.** ⭐ **But 441's rule is the one this slice must NOT defeat — and the *Description* below measures exactly how a rewrite defeats it.**
- ⭐ **THE ORDER LINE'S FORWARD POINTER** (`OrderItem.batch_id`). ⭐ **Feature 385 owns it** — *"the order-line → batch provenance and batch selection"*. ⭐ **This slice owns the **ledger row's** pointer, which is a different column on a different table.**
- ⭐ **THE APPEND-ONLY LINTER RULE AND THE SINGLE WRITE PATH.** ⭐ **Feature 421 owns them** — *"This feature owns **where a ledger row may be written** and **how it may not be changed**"*. ⭐ **This slice adds no lint rule, adds no write path, and does not touch the lint configuration or the pre-commit hook.** ⭐ **It states what the write path must accept.**
- ⭐ **THE LEDGER ROW'S OWN INSTANT** (`at`). ⭐ **THIS PASS'S PICK C (feature 624)** — ⭐ **a sibling slice on the same table; not merged.** ⭐ **The two must AGREE on the mechanism.**
- ⭐ **THE `ref_order_item_id` FOREIGN KEY** — feature **426**. ⭐ **THE `by_user_id` FOREIGN KEY** — feature **417**. ⭐ **THE REASON/SIGN COHERENCE** — feature **432**. ⭐ **THE `qty_remaining` DERIVATION** — feature **374**. ⭐ **THE SOLD-OUT INVERSE OPERATION** — feature **419**. ⭐ **THE NULL-SAFE ACTIVE-BATCH PREDICATE** — feature **404**. ⭐ **The quantity-type constraint** — feature **437**.
- ⭐ **THE LEDGER ROW'S OWN DELETE GUARD** — feature **470**. ⭐ **THE ORDER LINE'S OWN DELETE GUARD** — feature **610**.
- ⭐ **THE DISH COHERENCE WITH THE ORDER LINE** — feature **441**. ⭐ **The order line's own dish swap** — feature **537**.
- ⭐ **ANY TRIGGER.** ⭐ **Feature 413 owns the trigger vocabulary and records the dev/prod divergence honestly** (triggers are enforced in Postgres, absent in SQLite). ⭐ **This slice's rule is enforced in the application helper, which behaves identically on both databases. Recorded, not adopted.**
- ⭐ **ANY NEW TABLE** — ⭐ **including a "batch change" event table.** ⭐ **The ledger row is the fact; a row that moves has to be *replaced*, not annotated.** ⭐ **Feature 421's reversal member is the correction mechanism; this slice reuses it.**
- **Any endpoint, any router, any new Python file beyond the service helper this slice names.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`; the prod-migration step is **recorded as known debt**.
- **`PROJECT_CHARTER.md`** — the owner's document.

## Description

⭐ **THE PARENT'S EXECUTION (2026-12-24).** Against LE31's real schema, built with `SQLModel.metadata.create_all` on a throwaway SQLite file (`/opt/data/le31-brainstorm-2026-12-24-scripts/probe_b_c_ledger.py`, **12 checks, 0 failures**, re-runnable, exit code load-bearing):

- Seeded **two batches of the SAME dish** (1 = Cake, 2 = Cake) **and one of another** (3 = Pie), plus one order line for a Cake. ⭐ **Two batches of the same dish is the corpus's own scenario** — the 2026-12-20 pass named it: *"a €−400 variance against a €100 float can be re-expressed as €+400 against a €500 float"* — ⭐ **and it is also the realistic case (the same dish prepared twice in a day).**
- Wrote one ledger row: `batch_id=1, qty_delta=-1, reason='sale', ref_order_item_id=1`.
- ⭐ **MOVE 1 — to batch 3 (a DIFFERENT DISH):**
  ```
  UPDATE stock_entry SET batch_id = 3 WHERE id = 1   ->  ACCEPTED
  per-batch sums: {3: -1}      (batch 1's ledger now says 0 sold)
  441's rule: order line dish = 1 | ledger batch dish = 2  -> rule holds? FALSE
  ```
  ⭐ **The sale of cake is now recorded against the pie batch, and feature 441's coherence rule is violated.**
- ⭐ **MOVE 2 — to batch 2 (the SAME DISH) — THE SHARP ONE:**
  ```
  UPDATE stock_entry SET batch_id = 2 WHERE id = 1   ->  ACCEPTED
  per-batch sums: {2: -1}      (batch 1 now says 0 sold; batch 2 says -1)
  441's rule: order line dish = 1 | ledger batch dish = 1  -> rule holds? TRUE
  ```
  ⭐ **⭐ THIS IS THE FINDING.** ⭐ **A coherence rule that checks the DISH **passes** — and the sale has moved to the wrong batch of the same dish. ⭐ **The batch whose stock the sale consumed now reports a ledger of zero, and a different batch reports the sale.** ⭐ **This is the layer lens in its sharpest form: the rule exists at the coherence layer and is *silent* at the identity layer, and no amount of strengthening the coherence rule fixes this case.**
- **Schema census from the created database:** the `stock_entry` DDL carries `batch_id INTEGER NOT NULL` with `FOREIGN KEY(batch_id) REFERENCES batch (id)` — ⭐ **and nothing else.** ⭐ **0 triggers, 0 tables with a `CHECK`, `PRAGMA foreign_keys = 0`** (⭐ **feature 427 owns the pragma**).

⭐ **THE CORPUS-WIDE OWNERSHIP RE-DERIVATION (parent-run, 2026-12-24, over all 1,272 corpus files).** ⭐ **The unit is the ledger row's **own pointer moving**, not the word *batch_id***:

- ⭐ *"`stock_entry` … `batch_id` … (rewrit|mov|re-point|repoint|chang)"* → **3 files** — ⭐ **all three are *neighbours' incidental mentions*: 592, 593 and 594 are the `table_`/`app_user` position-and-name rewrites, and they mention `batch_id` only in passing.**
- ⭐ *"ledger row … batch … (rewrit|mov|re-point)"* → **2 files** — ⭐ **both are the same neighbours.**
- ⭐ *"batch pointer"* → **2 files** — ⭐ **the same neighbours again.**
- ⭐ *"re-pointed … batch"* → **0 files.**

⭐ **And the corpus's own texts state the neighbours' boundaries exactly:** ⭐ **441 owns *"the ledger row's dish coherence with its order line"* and says nothing about the pointer moving**; ⭐ **385 owns *"the order-line → batch provenance and batch selection"* and says nothing about the ledger row's pointer**; ⭐ **568 owns *"the `batch_id` foreign key points at a row whose own preparation instant is editable"* — ⭐ **the batch's side, not the row's side.**

## Data model

**No schema change is required by this slice's core rule**, and that is deliberate. ⭐ **The rule is a *write-path* rule — the same shape as every sibling ledger rule in this corpus.**

⭐ **Why not a foreign key, a `CHECK` or a trigger:**
- ⭐ **A foreign key cannot express this.** ⭐ **The FK is already declared** (`FOREIGN KEY(batch_id) REFERENCES batch (id)`) and it is **not** the rule: it says *the batch must exist*, not *the batch must never change*, and ⭐ **it does not even fire in dev** (feature 427 owns the pragma).
- ⭐ **A `CHECK` cannot express this either.** ⭐ **A `CHECK` sees one row.** ⭐ **The rule is about a row's *history* — that the value did not change between two moments — and no single-row predicate can see that.** ⭐ **This is the same conclusion feature 586 reached for the `bill` → `derived_tip` edge, in the corpus's own words: *"a `CHECK` constraint cannot compare a row against a row in another table."***
- ⭐ **A trigger would be a new mechanism** (⭐ **feature 413 owns the trigger vocabulary and records the dev/prod divergence**) **and it would still be a *row-level* rule that fires on the UPDATE — which is the second line, not the identity.**

⭐ **The service helper this slice adds — at the path the existing HANDOFFs already name, `backend/app/services/stock_service.py`** (the directory **does not exist** and must be created; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape):

```python
# backend/app/services/stock_service.py
def ledger_row_batch_is_fixed(row_batch_id: int, proposed_batch_id: int) -> tuple[bool, str]:
    """Return (permitted, reason). The reason names the batch when refused.

    The batch a ledger row names is part of the row's identity: the row
    documents one batch's stock movement, and `SUM(qty_delta) WHERE batch_id = X`
    groups by it. Moving the row changes what the row says it happened to.
    """
    if row_batch_id != proposed_batch_id:
        return False, (
            f"ledger row names batch {row_batch_id}; it may not be re-pointed to "
            f"batch {proposed_batch_id} — the batch is the row's identity")
    return True, ""
```

⭐ **⭐ AND THE CONSTRUCTOR-SIDE RULE, WHICH IS THE ONE THAT ACTUALLY PREVENTS THE MOVE:**

```python
def new_ledger_row(*, batch_id: int, qty_delta: int, reason: StockReason,
                   ref_order_item_id: int | None = None,
                   by_user_id: int | None = None,
                   at: datetime | None = None) -> StockEntry:
    """The ONLY constructor for a ledger row (feature 421's single write path).

    The batch is fixed here, at construction, and never re-derived.
    """
    ...
```

⭐ **This slice adds **no** second constructor and **no** second write path** — ⭐ **feature 421 owns *"the single write path"* and this slice states what that path must accept.** ⭐ **If 421 has not landed, this slice's rule has no home yet — and that must be recorded in the commit message, not silently assumed away.**

**Data model — what is NOT changed:**

- `stock_entry` keeps its seven columns. ⭐ **No column is added, renamed or dropped.**
- ⭐ **No `CHECK`, no trigger, no FK change, no index change.**

## Implementation steps

1. **Write the regression test first.** It must fail on today's schema and pass on the fixed one, and it must assert **all three** directions listed in *Scope* — ⭐ **including the *"the state did not move"* assertion, so a test that passes because the UPDATE was never issued cannot pass.**
2. ⭐ **Supply the helper** at `backend/app/services/stock_service.py` — `ledger_row_batch_is_fixed` — ⭐ **and the constructor-side rule, in the SAME module, so the two halves of the identity live in one place.**
3. ⭐ **DO NOT re-implement feature 441's coherence rule and DO NOT re-implement 385's batch selection.** ⭐ **441 owns the dish coherence; 385 owns which batch a sale names.** ⭐ **This slice owns neither, and must not weaken either.**
4. ⭐ **THE CORRECTION PATH IS AN APPEND.** ⭐ **A wrong batch is corrected by **appending** a correcting row** — ⭐ **feature 421's `StockReason` reversal member is the mechanism, and this slice reuses it.** ⭐ **Do NOT add a "batch change" event table and do NOT add a `previous_batch_id` column** — ⭐ **the corpus already settled that shape for the menu price** (feature **523**: *"Implemented as a TABLE, not a column — a `previous_price` column preserves one change and loses the second"*) **and for the dish swap** (feature **537**), ⭐ **and here the answer is *neither*: the ledger row is the fact, and a fact that moved has to be replaced.**
5. ⭐ **STATE THE RE-EXPRESSION CASE IN THE RULE, NOT JUST IN THE TEST.** ⭐ **The rule must refuse a move to a different batch of the **same dish*** — ⭐ **because that is the case feature 441's coherence rule cannot see, and a rule that only checked the dish would be defeated by the measurement in *Description*.**
6. ⭐ **DO NOT TOUCH THE LINT CONFIGURATION, THE PRE-COMMIT HOOK OR THE CI STEP.** ⭐ **Feature 421 owns all three.**
7. ⭐ **RECORD THE ORDERING EXPLICITLY: THIS SLICE LANDS WITH OR BEFORE 421's WRITE PATH, AND WITH OR BEFORE 441's COHERENCE RULE.** ⭐ **A guard with no write path constrains nothing; a coherence rule that can be defeated after the fact is not a guard.** ⭐ **Say which lands first, and name the feature number.**
8. ⭐ **RECORD THE DECISION IN THE FEATURE AND THE HANDOFF** — the charter is the owner's document and is **not** edited by this slice.

## Telegram interaction

**None.** ⭐ **This is a schema-and-service-rule slice: no bot command, no waiter screen change, no owner surface.** ⭐ **The `/sold_out` and `/leftover` paths write ledger rows and are therefore *affected* by this rule** — ⭐ **feature 421's write path is where they will route — but this slice adds no bot command and changes no bot code.**

## Dependencies

- ⭐ **Feature 421** (`le31-stockentry-append-only-linter-rule`) — ⭐ **the single write path and the append-only linter.** ⭐ **Read it FIRST.** ⭐ **Its *Out of scope* says verbatim: *"Writing the ledger itself. Nothing writes `StockEntry` today; this feature provides the **guard rails** for that future writer, not the writer."* ⭐ **This slice is one of those guard rails, stated at the row's identity rather than at the statement level.**
- ⭐ **Feature 441** (`le31-stockentry-may-name-a-batch-and-an-order-line-for-different-dishes`) — ⭐ **the ledger coherence rule.** ⭐ **Read it FIRST.** ⭐ **This slice must not defeat it, and 441's rule is the one the *Description* measures a rewrite defeating.**
- ⭐ **Feature 537** (`le31-an-order-line-s-dish-can-be-swapped-after-the-line-exists`) — ⭐ **the order line's own dish mutability.** ⭐ **Read it for the *layer-lens* argument it already states verbatim:** *"That rule is enforced **at the write path, at the moment the ledger row is written** — so it was true when the row was written. **It is not true afterwards.**"* ⭐ **This slice applies the same argument one layer down, to the ledger row's own batch.**
- ⭐ **Feature 385** — the order line's `batch_id` forward pointer and the batch selection. ⭐ **Must not be re-opened.**
- ⭐ **Feature 470** — the `stock_entry` delete guard. ⭐ **Feature 426** — the `ref_order_item_id` FK. ⭐ **Feature 417** — the `by_user_id` FK. ⭐ **Feature 432** — the reason/sign rule. ⭐ **Feature 374** — the `qty_remaining` derivation. ⭐ **Feature 419** — the sold-out inverse. ⭐ **Feature 404** — the active-batch predicate. ⭐ **Feature 437** — the quantity-type constraint. ⭐ **Feature 413** — the trigger vocabulary.**
- ⭐ **THIS PASS'S SIBLING:** feature **624** (the ledger row's own instant) — ⭐ **a sibling slice on the same table; not merged.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. ⭐ **Should a moved ledger row be REFUSED, or accepted and corrected by an appended reversal row?** ⭐ **Recorded default: REFUSED at the write path, with the *appended reversal* as the operator's way forward.** ⭐ **The reason is feature 421's reversal member — *"a ledger that cannot be corrected is a ledger people are tempted to edit"* — ⭐ **and feature 521's discipline (*"the operator must be told what is missing, not merely that the operation failed"*): a refusal with no way forward is a rule operators route around.**
2. ⭐ **Does the rule apply to a row that has not yet been written?** ⭐ **Recorded default: the rule is on the *construction* of the row, not on a later update — ⭐ **a row is created with its batch and the batch is fixed.** ⭐ **The reason is that the write path does not exist yet (feature 421), so a rule expressed as "reject the UPDATE" would have nothing to reject; ⭐ **a rule expressed as "the constructor takes the batch once" binds the writer that does exist.**
3. ⭐ **Should the batch pointer be compared by *dish* or by *batch identity*?** ⭐ **Recorded default: by **batch identity**, with no dish test at all.** ⭐ **The reason is measured in *Description*: a same-dish move passes every dish test and still mis-charges the stock.** ⭐ **The implementer must not implement a dish test here — that would duplicate 441's rule and still be defeatable.**
4. ⭐ **What happens to the *derivation* when a row moves?** ⭐ **Recorded default: nothing — the move never happens, so the derivation is unaffected.** ⭐ **The reason is the refusal in question 1.** ⭐ **The implementer must not add a compensating rule that recomputes a batch's stock to accommodate a moved row.**
5. ⭐ **Is the batch pointer fixed at *construction* or at *close of the service day*?** ⭐ **Recorded default: at construction.** ⭐ **The reason is the table's own docstring — the ledger row documents one movement — ⭐ **and feature 421's single write path is the only moment a row comes into existence.**
6. ⭐ **Should this become a corpus-wide "every ledger row's identity is fixed" policy?** ⭐ **Recorded default: NO — this slice is the `batch_id` pointer only.** ⭐ **The reason is the corpus's sibling slices (421 for the append-only mechanism, 441 for the coherence rule, 624 for the row's instant) each carry the same recorded default, and the three must AGREE on the shape — ⭐ **but they are **not** merged, because each is a different column with a different failure mode.**

## Why this matters

⭐ **THE `batch_id` IS NOT ONE FIELD AMONG SEVEN — IT IS THE KEY THE STOCK DERIVATION GROUPS BY.** The table's own docstring says it: *"Current stock for a batch = SUM(qty_delta) WHERE batch_id = X."* ⭐ **Move one row and the derivation regroups: the batch that was sold from reports zero sold, and a batch that was never touched reports the sale.** ⭐ **Every number the owner reads about stock is computed from that grouping, so a moved row does not corrupt one number — it **re-partitions** all of them.**

⭐ **THE SHARP CASE IS THE ONE NOBODY WILL CATCH.** ⭐ **Re-point a sale to a batch of the **same dish** and everything a coherence rule could check still passes** — the dish matches, the quantity matches, the order line is untouched. ⭐ **And yet the sale has moved to a different preparation of the same cake, made at a different time, for a different service.** ⭐ **The owner who reconciles the till is looking at a ledger that says the second cake batch sold one and the first sold none, and **nothing on the screen tells them the first was the one that went out**.** ⭐ **This is the hardest kind of wrong to see, and it is exactly the kind a rule written at the wrong layer cannot catch.**

⭐ **THE LEDGER IS THE ONE ARTEFACT THAT IS SUPPOSED TO BE UNCHANGEABLE — AND ITS KEY IS THE UNPROTECTED PART.** ⭐ **Feature 421 exists because the charter names an append-only invariant that had no mechanism.** ⭐ **But 421's mechanism is a *lint rule* — it rejects `UPDATE`/`DELETE` **statements** in future code.** ⭐ **It does not say **which values a row's identity consists of**, and a rule about statements and a rule about a row's identity are different rules.** ⭐ **If the ledger's key can move, then "append-only" is a statement about how the rows are *written*, while the thing that makes a ledger a ledger — which batch this row is about — was never pinned down.**

⭐ **AND THE CORPUS HAS ALREADY PROVED THE GAP EXISTS, IN ITS OWN WORDS.** ⭐ **Feature 537 states it: a rule enforced *"at the write path, at the moment the ledger row is written … It is not true afterwards."* ⭐ **That sentence is about the *order line's* dish, and it applies verbatim to the *ledger row's* batch — ⭐ **one layer down, from the same mechanism, with the same consequence.** ⭐ **A ledger whose key can move is a ledger whose rows can be made to say something they did not say.**

⭐ **THE TRUTHFUL LIMIT OF THIS SLICE, STATED PLAINLY.** ⭐ **No shipped code writes a `StockEntry` today** — ⭐ **feature 421 records it verbatim: *"Nothing writes `StockEntry` today"* — ⭐ **so this defect is **LATENT, not corrupting**.** ⭐ **The defect is execution-proven against the real schema; the frequency is not evidenced, and this contract keeps the two claims apart.** ⭐ **But the schema is the thing that will be read by every future writer, and the writer is what feature 421 is building — ⭐ **this slice is the guard rail that writer needs, and it must land with or before it.**

## Evidence

- ⭐ **THE EXECUTION:** `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_b_c_ledger.py`, run against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file. ⭐ **12 checks, 0 failures** (⭐ **the file also proves THIS PASS'S PICK C — see feature 624's Evidence**). ⭐ **The probe is re-runnable and its exit code is load-bearing.**
- ⭐ **THE PROBE'S OWN DISCIPLINE, STATED SO A REVIEWER CAN CHECK IT:** ⭐ **one INSERT per row** (⭐ **so a `UNIQUE` refusal cannot fire and lose rows**), ⭐ **one connection per phase**, ⭐ **every write committed explicitly**, ⭐ **and the read-backs are on a **fresh** connection** — ⭐ **the SQLModel sibling of the *"the state did not move after dispatch"* class.
- ⭐ **THE RAW FETCHES:** `/tmp/le31-brainstorm-2026-12-24/` (70 files / 6,051,545 bytes, re-derived by the parent from disk: `gh/` 50 / 5,176,167 B, `openalex/` 6 / 757,534 B, `hn/` 12 / 58,152 B, `ph/` 1 / 43,957 B, ROOT 1 / 15,735 B; **helper scripts live OUTSIDE the raw tree** at `/opt/data/le31-brainstorm-2026-12-24-scripts/`). ⭐ **The anti-fabrication canary returns 0 non-zero matches over every raw file.** ⭐ **ScienceDirect was NOT attempted (blocked on this VPS).**
- ⭐ **THE SOURCE-FAMILY SIGNAL, AS A RAW FIELD:** ⭐ **the fetch's own GitHub search returned `total_count` values for the restaurant-cluster queries** — and ⭐ **the corpus's own vocabulary for this shape is *"append-only"* and *"inventory-management"*, both of which the fetch returned non-zero for.** ⭐ **The picks were NOT chosen from the star ordering** — ⭐ **the GitHub candidates are a *source-family* signal and the three picks are all **first-party**: the defect is in LE31's own schema, and the corpus's own hand-off pointed at it.**
- **The corpus reads:** feature **421** (the write path and the linter), **441** (the coherence rule), **537** (the order line's dish swap, and the layer-lens argument), **385** (the order line's `batch_id`), **470** (the delete guard), **426** / **417** (the two FKs), **432** (the reason/sign rule), **374** (the derivation), **419** (the sold-out inverse), **404** (the active-batch predicate), **437** (the quantity type), **413** (the trigger vocabulary), **523** (the event-not-column precedent).
- ⭐ **THE PARENT'S OWN OWNERSHIP RE-DERIVATION** on 2026-12-24, over the whole corpus (**1,272 files**): ⭐ *"`stock_entry` … `batch_id` … (rewrit|mov|re-point|repoint|chang)"* → **3 files**; ⭐ *"ledger row … batch … (rewrit|mov|re-point)"* → **2 files**; ⭐ *"batch pointer"* → **2 files**; ⭐ *"re-pointed … batch"* → **0 files**. ⭐ **Every hit is a *neighbour's incidental mention* — features 592, 593 and 594 are the `table_`/`app_user` rewrites and mention `batch_id` only in passing.**
- ⚠️ **POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in `/opt/data/le31-verify-venv-2026-12-10`) — ⭐ **every Postgres row is proved from the DDL rendering and dialect behaviour, not a live round trip, and this contract says so rather than implying a live test.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The ledger coherence rule** (`batch.menu_item_id == order_item.menu_item_id`) — feature **441** owns it. ⭐ **Recorded here so a later pass does not re-derive it.** ⭐ **This slice must not defeat it.**
- ⭐ **The order line's forward pointer** (`OrderItem.batch_id`) and the batch selection — feature **385** owns it. ⭐ **Recorded here so a later pass does not re-derive it.**
- ⭐ **The append-only linter rule and the single write path** — feature **421** owns it. ⭐ **Recorded here so a later pass does not re-derive it.**
- ⭐ **The ledger row's own *instant*** — ⭐ **THIS PASS'S PICK C (feature 624).** ⭐ **A sibling slice on the same table; not merged.**
- ⭐ **The `ref_order_item_id` FK** — feature **426**. ⭐ **The `by_user_id` FK** — feature **417**. ⭐ **The reason/sign rule** — feature **432**. ⭐ **The `qty_remaining` derivation** — feature **374**. ⭐ **The sold-out inverse** — feature **419**. ⭐ **The active-batch predicate** — feature **404**. ⭐ **The quantity-type constraint** — feature **437**. ⭐ **The delete guard** — feature **470**.
- ⭐ **The order line's own dish swap** — feature **537** owns it. ⭐ **Its *Out of scope* already records the layer-lens gap this slice closes.**
- ⭐ **THE ORDER LINE'S OWN DELETE GUARD** — feature **610** owns it. ⭐ **Not re-picked.**
- ⭐ **THE SHIFT'S THREE MONEY COLUMNS** — ⭐ **THIS PASS'S PICK A (feature 622).** ⭐ **A sibling slice on a different table; not merged.**
