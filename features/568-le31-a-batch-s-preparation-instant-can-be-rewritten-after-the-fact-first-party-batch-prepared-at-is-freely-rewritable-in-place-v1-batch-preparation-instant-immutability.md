# Feature 568 — A batch's preparation instant can be rewritten after the fact: `batch.prepared_at` is freely rewritable in place, and it is the anchor the whole ledger is read against

> **Slug:** `le31-a-batch-s-preparation-instant-can-be-rewritten-after-the-fact` · **HANDOFF:** `specs/le31-a-batch-s-preparation-instant-can-be-rewritten-after-the-fact-HANDOFF.md`

> **Pick C of Daily Research 2026-12-04.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-04 by the parent.**
>
> `backend/app/models.py:107` — verbatim:
>
> ```python
> prepared_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
> ```
>
> **⭐ THE SCHEMA HAS NO IMMUTABILITY MECHANISM OF ANY KIND.** Read back from the created database:
>
> ```
> total CHECK clauses across all tables: 0
> total UNIQUE clauses across all tables: 1
> ```
>
> `grep -c 'CheckConstraint|check_constraint' models.py` → **0**; `grep -c 'TRIGGER|trigger'` → **0**; `grep -c 'event.listen|before_update|after_update'` → **0**.
>
> **Executed on 2026-12-04** (the real `backend/app/models.py`, `SQLModel.metadata.create_all` on a throwaway SQLite file; the re-runnable parent script is `/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py`):
>
> ```
> STEP 1 create Batch(id=1, prepared_at=2026-12-04 06:43:58.582131)
> STEP 1b create StockEntry(id=1, batch_id=1, at=2026-12-04 06:43:58.590041)
> STEP 2 UPDATE batch SET prepared_at -> rowcount=1  ACCEPTED
> STEP 2 READBACK batch.prepared_at = 2020-01-01 00:00:00+00:00
> STEP 3 READBACK stock_entry.at     = 2026-12-04 06:43:58.590041
> STEP 3 READBACK -> the ledger row now reads as SOLD 2529 days, 6:43:58.590041 AFTER the batch was prepared
> ```
>
> **⭐ THE CONTROL PROVES THE GAP IS REAL:** duplicate `bill.visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`). **So the schema does enforce constraints — exactly one — and the immutability guards are genuine gaps.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped file read at the exact line; the mutation executed against the real schema; the resulting ledger read back; the corpus ownership sweep re-derived by the parent over 1,149 files).

## Goal

Make it impossible to rewrite `batch.prepared_at` after the batch has been created, so that **the preparation instant every ledger row is read against — the thing that makes a `StockEntry` interpretable at all — cannot be moved after the fact.**

## Scope

**In scope (v1):**

- **One rule: `batch.prepared_at` is written once, at insert, and never rewritten.** The legitimate insert (`default_factory=utcnow`) must keep working.
- **A mechanism** that refuses a later `UPDATE` of `batch.prepared_at` while leaving every other column's update behaviour untouched.
- **A regression check** that fails on today's `models.py` and passes on the fixed one — ⭐ **executed against the real schema, the same way the parent proved the defect.**
- **A charter note** recording that a batch's preparation instant is fixed for the life of the batch.

## Out of scope

- ⭐ **Any change to `batch.expires_at`.** Feature **543** owns the *ordering* of the pair (`expires_at` must not precede `prepared_at`); **this slice owns the immutability of `prepared_at` alone.** ⭐ **543's *Out of scope* is explicit that the span rule is 543's, and this slice must not widen into the expiry column.**
- ⭐ **Any change to `batch.qty_start` or `batch.qty_remaining`.** Features **404** and **374** own them.
- ⭐ **Any change to `StockEntry` — no column, no rule, no constraint.** Feature **555** owns `stock_entry.at`'s ordering against the batch; feature **471** owns the ledger's reason-sign rule; feature **421** owns its append-only-ness; feature **435** owns the bill's line membership. ⭐ **This slice touches no ledger row at all** — it makes the ledger's *reference* trustworthy.
- ⭐ **Any copy of `prepared_at` onto `stock_entry`.** ⭐ **Feature 555's own body rejects exactly this**: *"A copy of `batch.prepared_at` on `stock_entry` would drift whenever the batch's preparation were rewritten — and **nothing owns `Batch.prepared_at`'s mutability either**."* ⭐ **This slice makes the anchor trustworthy instead of duplicating it — and must not duplicate it.**
- **Any change to feature 543's `CHECK` or feature 555's guard.** Those are the *readers* of this column.
- **Any generic "immutable once written" framework across all tables.** ⭐ **The recorded default is a narrow slice — see *Open questions* 5.**
- **Any change to `backend/app/routers/*.py` or `backend/app/bot/cook_bot.py`.**
- **Any change to `index.html`** (feature **08**'s scope).

## Description

### The defect, as observed on 2026-12-04

**Shape (b) — omission, combined with shape (d) — undefined term.** `batch.prepared_at` is a *default* value, not a *fact*. A `default_factory` says "if the caller does not supply one, use this" — **it does not say "and only this".**

### ⭐ Why this one reaches the ledger — and why that is the whole point

⭐ **LE31's charter makes the stock ledger the authoritative artefact.** `StockEntry`'s own docstring says it: *"Append-only ledger. Never UPDATE or DELETE rows. Current stock for a batch = SUM(qty_delta) WHERE batch_id = X."*

**But a ledger row is a delta with no meaning on its own.** A `StockEntry` says "−1 tiramisu, reason: sale, at T". **It does not say when the tiramisu was prepared, which batch it came from, or whether the batch it points at existed at all.** ⭐ **The `batch_id` foreign key points at a row whose own preparation instant is editable — and so the row that is supposed to give the delta its meaning is not itself anchored.**

### The executed proof: a valid ledger row becomes invalid

⭐ **This is the sharpest consequence of the three picks, and it is not hypothetical — it was executed.**

```
STEP 1 create Batch(id=1, prepared_at=2026-12-04 06:43:58.582131)
STEP 1b create StockEntry(id=1, batch_id=1, at=2026-12-04 06:43:58.590041)
STEP 2 UPDATE batch SET prepared_at -> rowcount=1  ACCEPTED
STEP 3 READBACK -> the ledger row now reads as SOLD 2529 days, 6:43:58.590041 AFTER the batch was prepared
```

⭐ **The ledger row was VALID when it was written — the sale came 7 milliseconds after the preparation — and the rewrite made it INVALID.** No ledger row was touched. **The append-only ledger is intact, and it now says something false.**

⭐ **And the rewrite can go the other way.** The same proof with `prepared_at` moved forward would make a ledger row that predates the batch read as *following* it — so the defect is **"the anchor is unconstrained in both directions"**, not "the anchor can be too early". ⭐ **The rule to write is immutability, not a bound**, and the implementer must not substitute a bound for it.

### The two filed rules this void

| feature | the rule it implements | the column it reads |
|---|---|---|
| **543** | `batch.expires_at` must not precede `batch.prepared_at` | `batch.prepared_at` |
| **555** | `stock_entry.at` must not precede `batch.prepared_at` | `batch.prepared_at` |

⭐ **Both put the rule on the *other* column of the comparison and leave the anchor writable — so both are enforced at the moment of the write and voided by the next write.** And the executed proof above is **precisely the case feature 555 exists to prevent** — a sale reading as earlier than its batch's preparation — **arrived at through the other door.**

### The gap this slice is closing, in the corpus's own words

⭐ **The corpus recorded it and deliberately declined it — twice, in two different files, on two different days.**

**Feature 543's *Open questions* 3, verbatim:**

> *"Does the same rule apply to `Batch.prepared_at` itself being rewritten? `prepared_at` is equally rewritable and no feature owns its mutability. **This slice does not own it** — a different question, recorded here so the next pass files it or discards it deliberately. **It is NOT taken by this slice.**"*

**Feature 555's *Open questions* 3, verbatim:**

> *"Should `Batch.prepared_at` itself be rewritten after a ledger row exists? `prepared_at` is equally rewritable and **no feature owns its mutability** — feature 543's *Open questions* 3 says so verbatim. **This slice does not own it** … **It is NOT taken by this slice.**"*

**And in feature 555's own body:**

> *"A copy of `batch.prepared_at` on `stock_entry` would drift whenever the batch's preparation were rewritten — and **nothing owns `Batch.prepared_at`'s mutability either** (feature 543's *Open questions* 3 says so verbatim)."*

⭐ **That last sentence is the argument for this slice in the corpus's own voice:** the shortcut (copy the instant onto the ledger row and compare the copy) is rejected *because* the anchor is mutable — **so the fix is to make the anchor trustworthy, not to duplicate it.**

**And in `specs/le31-a-batch-can-expire-before-it-was-prepared-HANDOFF.md`:**

> *"`batch.prepared_at` itself — equally rewritable, and no feature owns its mutability. **Recorded in the contract's *Open questions* 3. It is NOT taken by this slice.**"*

### The parent-re-derived ownership sweep

Swept by the parent over **1,149 files** (599 `features/*.md` + 550 `specs/*.md`):

| pattern | files | reading |
|---|---|---|
| `batch.{0,40}prepared_at` | **22** | ⭐ **0 files claim ownership of the column's mutability**; every hit is a disclaimer |
| disclaimer markers across the corpus | — | **22** × *"It is NOT taken by this slice"*, **13** × *"This slice does not own"*, **29** × *"not taken"* |

### Why this is worth a slice at all, when nothing writes `batch` today

**Because the ledger is the artefact LE31's charter calls authoritative, and the batch is what gives a ledger row its meaning.**

⭐ **The honest statement, which must travel with this contract: no shipped code writes `batch` or `stock_entry` today.** There is no production router and the cook bot's write path is not implemented (features **468** / **488** own that). **So the defect is LATENT, not corrupting — the ledger has never been corrupted, because it has never been written by shipped code.** ⭐ **Any contract that implied otherwise would be overstating.**

**But 555 and 543 are already filed and specify their guards — and both read a column that is writable.** ⭐ **And the append-only discipline of §3.3 means the ledger itself can never be repaired. Once a `StockEntry` is written against a moved anchor, it is wrong forever, and the ledger forbids the correction that would fix it.**

## Data model

**None.** ⭐ **This slice changes no column, no table and no type.** It adds a *rule* about an existing column.

| column | type | change |
|---|---|---|
| `batch.prepared_at` | `DATETIME` (nullable in the DDL — see *Open questions* 4) | ⭐ **no type change**; a rule is added |

**The DDL read back from the created database (verbatim) — no `CHECK`, no `TRIGGER`, no immutability mechanism:**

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

⭐ **Note that `stock_entry` has `batch_id INTEGER NOT NULL` with `FOREIGN KEY(batch_id) REFERENCES batch(id)` — so the ledger row points at the batch by key, and the batch's own instant is the only thing that dates the preparation.**

## Implementation steps

1. **Extract the defect into a test first.** ⭐ **The regression check must be written so that it fails on today's `models.py`.** The parent proved the defect by executing the mutation against the real schema and reading back the ledger — **the test should do the same, so that the test and the proof are the same artefact.** ⭐ **A test that greps `models.py` for a string is not enough — the defect is *behavioural*.**
2. **Add the rule.** The mechanism is the implementer's choice and must be recorded:
   - a **`CHECK` constraint** on `batch` — ⭐ **read *Open questions* 2 first: a `CHECK` evaluates a row's own values and **cannot compare against the row's previous value**, so "unchanged since insert" is generally **not** expressible as a `CHECK`.**
   - a **trigger** (`BEFORE UPDATE`) — ⭐ **feature 413 is the corpus's mechanism authority for triggers; read it first and use whatever convention it establishes, and do not create a second one.**
   - a **write-path guard** — ⭐ **only if the implementer can show it covers every write path. Today there is no `batch` write path at all, so a write-path guard would guard a door that does not exist — ⭐ and it would leave the direct-`UPDATE` hole open.**
3. ⭐ **THE INSERT MUST KEEP WORKING.** The `default_factory=utcnow` write at insert time is legitimate and must not be refused. ⭐ **This is the single most likely way to implement this slice wrong**, and it is why assertion 2 in the verification protocol exists.
4. **The rule must be narrow.** An `UPDATE` that does **not** touch `prepared_at` must be **ACCEPTED** — so that feature **404**'s `qty_remaining` updates keep working, and so that the `expires_at` write (feature **543**'s column) keeps working.
5. ⭐ **DO NOT copy `prepared_at` onto `stock_entry`, and do not add a column to `stock_entry`.** See *Out of scope* and feature 555's own rejection of that shortcut.
6. **Do NOT touch `batch.expires_at`, `qty_start`, `qty_remaining`, or any ledger column.**

**Files touched:** `backend/app/models.py` (`class Batch` only — the `__table_args__` entry, if a `CHECK` is chosen), **OR** a trigger module (if 413 establishes the convention), the tests, and `PROJECT_CHARTER.md` (one sentence).

**NOT touched:** `class StockEntry`, `class Visit`, `class Shift`, `class Bill`, `class OrderItem`, `class MenuItem`, `class Table`, `class AppUser`, `class DerivedTip`, every router, `backend/app/bot/cook_bot.py`, `index.html`, and every file outside the list above.

⭐ **Features 566 and 567, filed by the same pass, touch `visit.opened_at` and `shift.opened_at` respectively. Two slices, two tables, two rules — they must not be merged, and neither depends on the other.**

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A batch's preparation instant is a fact about the kitchen's own production, not an instruction to the kitchen** — and the bot's write path is not implemented anyway (feature **468**).

## Dependencies

| feature | relationship |
|---|---|
| **543** (the batch's window) | ⭐ **THE DIRECT NEIGHBOUR — and the READER of this column.** 543 owns the *ordering* of the pair (`expires_at` vs `prepared_at`); **this slice owns the immutability of the anchor.** ⭐ **543's *Open questions* 3 is the source of this pick, verbatim.** ⭐ **If 543 has landed, this slice must extend 543's mechanism rather than create a second one — and must record that 543's `CHECK` and this slice's rule are different rules.** |
| **555** (the ledger row's instant) | ⭐ **THE READER WHOSE RULE THIS VOIDS — and the closest neighbour.** 555 owns `stock_entry.at` against `batch.prepared_at`. ⭐ **555's *Open questions* 3 is the second source of this pick, verbatim, and 555's body is the argument against the denormalisation shortcut.** ⭐ **555 must not duplicate this slice, and this slice must not touch `stock_entry`.** |
| **471** (the ledger's reason-sign rule) | Adjacent — the ledger's other rule. **Not touched.** |
| **421** (the ledger's append-only-ness) | ⭐ **THE INVARIANT THIS SLICE PROTECTS.** §3.3: *"every prepared-item quantity change is a new `StockEntry`. Never update or delete ledger events."* ⭐ **This slice does not weaken it — it makes the ledger's *anchor* immutable too, which is the same principle applied one level up.** |
| **435** (the bill's line membership) | Different question. **Not touched.** |
| **404** (the active-batch predicate) | ⭐ **A READER — and the one that makes the consequence concrete.** 404 reads `expires_at` against now; 543 reads the pair. ⭐ **This slice must not change 404's predicate.** |
| **374** (`qty_remaining`) | ⭐ **A WRITER on the same table.** The rule must be narrow enough that 374's updates to `qty_remaining` keep working. **Not touched.** |
| **453** (SQLite drops the UTC offset) | ⭐ **ADJACENT, AND THE IMPLEMENTER MUST KNOW IT.** The parent's probe hit the naive/aware `TypeError` on the rewritten instant. **That is 453's shape, not this slice's rule** — and this slice must not fix 453. ⭐ **The implementer must record which dialect they tested.** |
| **413** (database triggers) | ⭐ **THE MECHANISM AUTHORITY if a trigger is chosen.** Read it first. |
| **446** (schema evolution) | ⭐ **ADJACENT AND IMPORTANT.** `create_all()` cannot add a constraint to an existing table. ⭐ **The implementer must record the migration story, exactly as features 404 and 446 require.** |
| **08** (`features/08-index-mockup.md`) | ⭐ **Not changed** — no UI change. |

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should the batch's preparation instant be immutable, or merely bounded (not in the future / not before the ledger's rows)?** ⭐ **Recorded default: immutable.** The executed proof shows the defect works in **both directions**, so a bound is not a substitute — **and even a bound would leave the ledger row's *meaning* movable, which is the thing that must not move.** ⭐ **A bound is the wrong shape for this column; the implementer must not substitute one.**
2. **What mechanism — `CHECK`, trigger, or write-path guard?** ⭐ **Recorded default: the implementer's choice, recorded in the commit message.** ⭐ **The constraint on the choice: a plain SQL `CHECK` cannot compare against the row's previous value, so "unchanged since insert" is generally **not** expressible as a `CHECK`.** ⭐ **The implementer must read feature 413's trigger conventions (or 404's / 446's `CHECK`-family conventions) and pick accordingly, and must not attempt a `CHECK` that cannot express the rule and then weaken it.** ⭐ **This is the most important open question in this contract.**
3. ⭐ **What happens when the cook re-prepares the same dish?** ⭐ **Recorded default: a NEW `Batch` row, never a rewrite of the old one.** ⭐ **The reason is §3.3's append-only discipline: a re-preparation is a new preparation, so it gets a new row, and the old batch's row keeps its own preparation instant — which is exactly what makes the ledger's history readable.** ⭐ **The implementer must state this in the implementation notes, because "the batch's timestamp was wrong so I fixed it" is the failure mode this slice exists to prevent, and it is also how §3.3's discipline would be broken by accident.**
4. **What about `prepared_at` being nullable in the DDL?** ⭐ **Recorded default: not decided here, and the implementer must record it.** The created schema renders `prepared_at DATETIME` (nullable) even though `default_factory=utcnow` always supplies a value. ⭐ **A rule that depends on the column being non-null would be vacuously true for a null** (feature **91**'s shape). ⭐ **The implementer must state whether the rule depends on `prepared_at` remaining non-null.**
5. **Should this be one generic "immutable once written" mechanism across all tables?** ⭐ **Recorded default: NO — three narrow slices, not one generic mechanism.** Features **566** and **567**, filed by the same pass, are the other two. ⭐ **The reason is the corpus's own history: the generic paths are where the risk concentrates** — feature **446** recorded that `create_all()` cannot alter an existing table, and feature **453** recorded that the storage layer does not enforce what the model declares. ⭐ **The implementer must NOT widen this slice into a generic immutability framework, and must not touch `visit` or `shift`.**
6. **Does the rule fire on every `UPDATE`, or only on an `UPDATE` that changes `prepared_at`?** ⭐ **Recorded default: only on an update that changes `prepared_at`.** A rule that rejects every `UPDATE batch` would break feature **374**'s `qty_remaining` updates and feature **543**'s `expires_at` write. ⭐ **This is the second most likely way to implement this slice wrong.**

## Why this matters

**Because a ledger is only worth what its anchor is worth, and LE31's ledger rows are anchored to a column that can be moved.**

**LE31's whole stock proposition is that the owner can trust the numbers later.** The charter says it plainly: the ledger is append-only, never updated, never deleted — *so that a fact cannot quietly become something else*. **That discipline protects the rows. It does not protect the batch the rows point at.**

⭐ **And the executed proof is the clearest statement of the failure there is: a ledger row that was true became false, and no ledger row was touched.** The sale still happened. The tiramisu still existed. **What changed is the meaning of the delta — because the batch it belongs to now claims to have been prepared 2,529 days before the sale, or after it.**

The consequences:

- ⭐ **The owner's stock number becomes un-interpretable.** "How much tiramisu do I have?" is answered by `SUM(qty_delta)` over a batch. **Which batch, and when it was made, is the question the number depends on** — and the answer is editable.
- ⭐ **The expiry logic loses its meaning.** Features **543** and **404** read `prepared_at` and `expires_at` as a *pair* — a preparation window. ⭐ **One half of that pair is mutable, so the window can be widened or broken after the fact**, and a batch that was genuinely expired can be made to look live.
- ⭐ **The audit trail cannot repair it.** §3.3 forbids updating or deleting ledger rows. **So once a row is written against a moved anchor, it is wrong permanently** — the correction that would fix it is the very operation the charter prohibits. ⭐ **That asymmetry is why the anchor, not the row, is the thing to protect.**
- ⭐ **The corridor is the same one the corpus has been walking for months.** Features **538** (the visit's table), **539** (the visit's server), **533** (the party size), **563** (the party triple), **564** (the order line's visit), **565** (the shipped seat form), and now **566 / 567 / 568** — **each one a column that could be rewritten after the fact.** ⭐ **Each contract has written down the next column it is *not* taking, and the corpus has been working through that list one column per pass. This is the third entry in today's pass and the one that reaches the ledger.**

## Evidence

**First-party, executed on 2026-12-04 by the parent** (`/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py`, re-runnable; the control is `/opt/data/le31-daily-2026-12-04-scripts/parent_control.py`):

- The shipped file read at the exact line: `backend/app/models.py:107`.
- The mutation executed against a throwaway SQLite DB built from the **real** `backend/app/models.py` via `SQLModel.metadata.create_all`, seeded with one batch and one ledger row — `UPDATE batch SET prepared_at='2020-01-01T00:00:00Z'` → **rowcount=1, ACCEPTED**; the ledger row then read as **SOLD 2529 days, 6:43:58.590041 AFTER the batch was prepared**.
- The control: duplicate `bill.visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`) — with the **complete** `Bill` payload.
- The constraint census: **10 tables, 0 `CHECK`, 1 `UNIQUE`.**
- `grep -c 'CheckConstraint|check_constraint' backend/app/models.py` → **0**; `grep -c 'TRIGGER|trigger'` → **0**; `grep -c 'event.listen|before_update|after_update'` → **0**.

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py:96-110` — the `Batch` class, verbatim, including its docstring *"A concrete prepared quantity of a MenuItem for a specific day. E.g. '8 pieces of Tiramisu, prepared 09:00 today'."* and the `prepared_at` declaration at line 107.
- `backend/app/models.py:113-126` — the `StockEntry` class, verbatim, including its docstring *"Append-only ledger. Never UPDATE or DELETE rows. Current stock for a batch = SUM(qty_delta) WHERE batch_id = X."*

**The corpus sweep (parent-re-derived, 1,149 files: 599 feature contracts + 550 HANDOFFs):**

| pattern | files | reading |
|---|---|---|
| `batch.{0,40}prepared_at` | **22** | ⭐ **0 files claim ownership of the column's mutability**; every hit is a disclaimer |
| `batch.{0,40}prepared_at.{0,80}(immutab\|rewrit\|mutab)` | 7 | the disclaimers, verbatim, quoted above |
| `no feature owns its mutability` | 8 files | 542, 543, 544, 554, 555, 556 + 3 HANDOFFs |

**⭐ THE NEIGHBOURS' OWN WORDS, READ BEFORE PICKING:**

- **543's *Open questions* 3** and **555's *Open questions* 3** and 555's body — quoted in full above.
- **543's *Out of scope*:** the span rule is a `CHECK` on `batch` — **it does not claim the anchor's immutability.**
- **555's body:** the denormalisation shortcut is rejected *because* the anchor is mutable — quoted above.
- **`specs/le31-a-batch-can-expire-before-it-was-prepared-HANDOFF.md`** — quoted above.

**⭐ THE CANDIDATES THIS PASS REJECTED, AND WHY (recorded so the next pass does not re-probe them):**

| candidate | rejected because |
|---|---|
| `batch.expires_at`'s ordering against `prepared_at` | ⭐ **OWNED** — feature **543**, titled for it. |
| `stock_entry.at`'s ordering against `batch.prepared_at` | ⭐ **OWNED** — feature **555**, titled for it. |
| `batch.qty_start` / `qty_remaining` | ⭐ **OWNED** — features **404**, **374**, **471**. |
| the ledger's reason-sign rule / append-only-ness / bill-line membership | ⭐ **OWNED** — features **471**, **421**, **435**. |
| copying `prepared_at` onto `stock_entry` | ⭐ **REJECTED BY THE CORPUS** — feature 555's body, quoted above. |
| `visit.opened_at` and `shift.opened_at` mutability | ⭐ **FILED BY THIS SAME PASS** as features **566** and **567**. Different tables. |
| the ledger's *order* (id vs `at`) and the ledger's *instant bound* | ⭐ **the 2026-12-03 picks; still unowned, but today's three are stronger and the quota is three.** Recorded so the next pass does not re-probe them. |
| a generic "immutable once written" mechanism | ⭐ **DEFERRED BY RECORDED DEFAULT** — see *Open questions* 5. |
