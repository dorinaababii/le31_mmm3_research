# Feature 550 — An order line's course can be rewritten after the line exists, and the batch it points at too

> **Pick C of Daily Brainstorm 2026-11-29 (the 112th daily-brainstorm pass).** **FIRST-PARTY, read from LE31's own schema, proved by EXECUTION on 2026-11-29 — and picked because LE31's own corpus asked for it by name.**
>
> Feature **537**'s HANDOFF, verbatim:
> > *"`menu_item.photo_url`, `menu_item.is_prepared`, `batch.photo_url`, `batch.notes`, `batch.qty_start` — all rewritable, **0** corpus hits for the mutation. **Recorded here so the next pass files it**"*
>
> and, from the same HANDOFF:
> > *"`order_item.course` — the line's course (`appetizer / main / dessert`) is **equally rewritable** after the line exists, and it is **not** covered by the sweep either"*
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the schema read from `backend/app/models.py`; the corpus's own claim **re-proved by execution** on 2026-11-29; ownership confirmed by corpus-wide grep).

## Goal

Make **the columns the catalogue and the batch are built on stop changing underneath a live order**.

Today `order_item.course`, `batch.qty_start`, `batch.notes`, `batch.photo_url`, `menu_item.photo_url` and `menu_item.is_prepared` are all **plain writable columns with no record of a change**. A line ordered as a *main* can be rewritten to a *dessert*; a batch prepared with 10 can be rewritten to 999. **Nothing stores that it happened.**

Concretely:

1. **An immutability rule** for the columns that describe *what was ordered and what was prepared*, once the row exists.
2. **A mechanism that permits a legitimate correction** without erasing the original value.
3. **A regression test** that asserts the rule holds.

**The single sentence this feature exists to make true:** *a kitchen ticket that says "main" and a ledger that says "999 prepared" cannot both be the truth — unless somebody recorded that one of them changed.*

## Scope

**In scope (v1):**

- **An immutability rule** for: `order_item.course`, `batch.qty_start`, `batch.notes`, `batch.photo_url`, `menu_item.photo_url`, `menu_item.is_prepared` — ⭐ **the implementer chooses the mechanism** (a DB-level rule, an app-layer guard, or both) **and records the choice** in *Implementation steps*.
- **A recorded, permitted correction path** for the cases where a change is legitimate (a mistyped course, a miscounted batch), ⭐ **with the original value retained** — the LE31 quality bar is *"reported, never repaired"*.
- **A regression test** that asserts the rule holds, and that asserts a legitimate correction still works and is recorded.

**Out of scope (v1):**

- **`order_item.menu_item_id`.** That is **feature 537** — filed. ⭐ **This slice is a *different column*; see *Open questions* 1.**
- **`visit.party_size`.** Feature **533**. **`visit.table_id`.** Feature **538**. **`visit.server_id`.** Feature **539**. **`visit.opened_at` / `closed_at`.** Features **542** / **428**. **`batch.prepared_at` / `expires_at`.** Feature **543**. **`shift.opened_at` / `closed_at`.** Feature **544**.
- **`batch.qty_remaining`.** Feature **374** owns the derivation; feature **471** owns the stored-vs-derived contradiction. ⭐ **This slice does not touch `qty_remaining` — it owns `qty_start`, the *other* column, and the two must not be confused.**
- **`menu_item.name`.** Feature **458**. **`menu_item.category`.** Feature **431**. **`table_.label`.** Feature **455**. **`table_.section`.** Feature **460**. **`table_.(x, y)`.** Feature **520**.
- **`menu_item.is_prepared` as an *availability* flag.** Features **397 / 398 / 438** own the availability semantics — whether the flag is read, and how a non-prepared item behaves. ⭐ **This slice owns only the *mutability* of the column, not its meaning.**
- **Any new table, any migration, any change to the charter.**

## Description

### The defect, as read on 2026-11-29

**Shape (a) — the corpus named the columns; the parent re-proved the claim by execution.** Feature 537's HANDOFF recorded five rewritable columns with *"0 corpus hits for the mutation"* and invited the next pass to file them. **A corpus's own number can be stale, so it was re-measured** — built LE31's real schema from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file, seeded one table, one user, two menu items, one batch, one visit and one order line, then ran the mutations:

```
menu_item.photo_url      rowcount=1  ACCEPTED
menu_item.is_prepared    rowcount=1  ACCEPTED
batch.notes              rowcount=1  ACCEPTED
batch.qty_start          rowcount=1  ACCEPTED
order_item.course        rowcount=1  ACCEPTED
```

**All five were accepted. The corpus's claim holds on 2026-11-29.**

**Shape (b) — the states after the mutations, which is the finding.**

```
menu_item  id=1 is_prepared=0 photo_url=None
batch      id=1 qty_start=999 qty_remaining=10 notes='re-done'
order_item id=1 qty=2 course='dessert' status='new'
```

**The order line was ordered as a `main` and is now a `dessert`.** The kitchen ticket says dessert. The guest ordered a main. **Nothing records that the line changed.** Feature **483** owns the *fire-mains* behaviour and says so explicitly: it is the feature that fires mains to the kitchen. **A line that fires as a main and is recorded as a dessert is a defect in the same pipeline 483 governs — and 483 does not own it** (see *Open questions* 2).

**Shape (c) — the batch's two columns now state two different prepared counts, and a third number lives in the ledger.** After `UPDATE batch SET qty_start = 999`:

```
qty_start (stored)          = 999   <- rewritten by the UPDATE above
qty_remaining (stored)      = 10
SUM(stock_entry.qty_delta)  = -3   <- the append-only ledger
```

**Three numbers, one batch, all different.** The append-only ledger is the only one of the three that is *protected* — and feature **421** exists precisely because the ledger's protection is *"a docstring and nothing else"*. ⭐ **So the one number nobody can rewrite is the one number that cannot be reconciled with the two numbers everybody can.** The batch's own row is now internally inconsistent (`qty_start` 999 vs `qty_remaining` 10), *and* inconsistent with the ledger it is supposed to summarise.

**Shape (d) — the ordering matters, and the corpus's own family shows the shape is already owned for other columns.** Features **533 / 537 / 538 / 539** each own *"a column is rewritable after the row exists, and nothing records it"* for a *different* column. Features **542 / 543 / 544** own the temporal-ordering family. **Every one of them names the columns it does NOT own in its *Open questions*** — feature 543 says *"Does the same rule apply to `Batch.prepared_at` itself being rewritten? … **This slice does not own it**"*, and feature 537's HANDOFF says the same about the five columns here. **The corpus has been telling successive passes exactly this shape for months; the five columns are the ones it named and nobody took.**

**Shape (e) — ownership, confirmed by corpus-wide grep.** The mechanism sweep (*"rewritable"*, *"can be rewritten/swapped/changed"*, *"mutable after"*, *"after the row exists"*) against the subject terms (`photo_url`, `is_prepared`, `batch.notes`, `qty_start`, `order_item.course`) returns **5 files**, and each is a *neighbour's* mention of a *different* column:

| file | owns |
|---|---|
| feature **471** | `qty_remaining` (derived vs stored) |
| feature **537** | `order_item.menu_item_id` |
| HANDOFF (543) | `batch.prepared_at` |
| HANDOFF (538) | `visit.table_id` |
| HANDOFF (537) | the five columns **as an invitation** |

**Feature 483 — the strongest near-neighbour — puts `OrderItem.course` explicitly out of scope**, verbatim:

> *"A course or sequencing model, `OrderItem.course`, or any course table — feature **430**'s recorded charter-silence decision."*

**And 483 does not own the mutation** — it mentions `course` 29 times, but every one of those is about *which lines the fire button selects*, not about whether the column can change after the line exists. ⭐ **`order_item.course`'s mutability is unowned, and the corpus says so in 483's own words.**

### Why this is a `build` and not a `defer`

The defect is **present and machine-checkable today**: five `UPDATE`s accepted, and the resulting states printed above. **The corpus has already chosen the mechanism** — features 533/537/538/539 each file a *recorded* mutation (an audit column or a transition record) for their own column, and the corpus's hand-off names this slice as the place to do the same for these five. **No charter question is opened** — §3.1 fixes the data model, and "a prepared batch's quantity does not change silently" is not a new product decision; it is the same decision the corpus already made five times.

## Data model

**No new tables. No migrations.** §3.2's v1 policy is `init_db()`.

The artifact is **a rule plus a recorded-correction path**:

```
Option A (DB-level, preferred for the columns that describe a completed fact):
    a rule that refuses an UPDATE of the immutable columns,
    with a permitted correction expressed as a NEW ROW, not an UPDATE

Option B (app-layer guard, required either way):
    the write path refuses to change these columns after the row exists,
    and a correction writes the previous value to the audit record
    the corpus's existing family already establishes
```

⭐ **The implementer picks A, B, or both, and records the choice in *Implementation steps*.** ⭐ **For `batch.qty_start` specifically, the correction must go to the ledger** (`StockEntry`), because feature **374** owns the derivation of `qty_remaining` and feature **421** owns the append-only write path — **a corrected prepared-count is a `restock`/`waste` ledger row, not an edit of a stored column.** ⭐ **That is the part of this slice that must be coordinated with features 374 and 421, and the implementer states the ordering.**

## Implementation steps

1. **Write the failing regression test FIRST.** ⭐ **Assert that `UPDATE order_item SET course = 'dessert'` and `UPDATE batch SET qty_start = 999` are refused (or recorded), and watch them succeed against the current schema.** The parent's measured baseline on 2026-11-29: **all five accepted, `rowcount=1`.**
2. **Choose the mechanism** (A, B, or both) and record it in *Implementation steps*.
3. **Apply the rule to the six columns.** ⭐ **`order_item.course` and `batch.qty_start` are the two that carry the consequence; the other four are the same rule and should land with them.**
4. **Define the correction path.** ⭐ **The original value must be retained.** For `order_item.course`, the correction is a recorded change (the corpus's transition-log family — feature **379** owns the order-line transition log; **the implementer states whether this slice writes to it or defines a parallel record, and does not modify 379's log**). For `batch.qty_start`, the correction is a `StockEntry` row (**feature 421** owns that write path).
5. **Run the parent's probe again** and confirm the mutations are now refused or recorded. ⭐ **The check count must go UP** — the parent's probe printed `PASS: 8  FAIL: 0` on 2026-11-29; a re-run that prints fewer checks means something crashed silently.
6. **Record the ordering** relative to features **374 / 379 / 421 / 471**, in *Open questions* of this contract.

## Telegram interaction

**None directly.** `order_item.course` is a *kitchen ticket* field — the ticket that goes to the cook is built from the order line's course. ⭐ **The implementer must state whether the recorded course change is visible to the cook**, because a ticket printed before the change and a ticket printed after it are different tickets. **No Telegram code is written by this slice.**

## Dependencies

- **Feature 421** — the append-only ledger write path and the `StockEntry` linter rule. ⭐ **The `batch.qty_start` correction depends on it.** **This slice does not change 421's write path; it routes the correction through it.**
- **Feature 374** — `qty_remaining` is derived, not stored. ⭐ **The `batch.qty_start` correction must be consistent with 374's derivation.** **This slice does not change the derivation.**
- **Feature 471** — the stored-vs-derived `qty_remaining` contradiction. **Adjacent; not changed here.**
- **Feature 379** — the order-line transition log and its actor. ⭐ **If the correction is recorded there, this slice must not modify 379's log — it must state the boundary.**
- **Feature 483** — the fire-mains button. ⭐ **Adjacent, and the neighbour whose wording must not be confused with this defect.** 483 owns *which lines fire*; **this slice owns whether a fired line's course can change afterwards.**
- **Feature 430** — the order-line's insertion time; its recorded charter-silence decision on a course model. **Adjacent; 483 defers the course question to 430.**
- **Features 397 / 398 / 438** — `menu_item.is_prepared` as an availability flag. ⭐ **Adjacent, and a warning rather than a dependency: this slice must not change what the flag *means*, only whether it can change silently.** 398's own scope is the *read* path.

## Open questions

**These are decisions LE31 has not made.** They are recorded here, and the HANDOFF says which one the implementation must pick a default for.

1. **Is `order_item.course` part of this slice, or is it feature 483's?** The recommendation is **it belongs here** — 483's *Out of scope* names `OrderItem.course` explicitly, and 483's subject is *which lines the button fires*, not *whether the column can change*. **Recorded, not decided.**
2. **Does `menu_item.is_prepared` belong here at all?** ⭐ **It is the weakest of the six.** `is_prepared` is a *capability* flag whose value legitimately changes when the kitchen re-prepares a dish (features **397 / 398 / 438** own that semantic), so an immutability rule may be wrong for it. **Recorded default: `is_prepared` is EXCLUDED from this slice's immutability rule, and the implementer records that decision.** ⭐ **This slice must not make the kitchen's availability flag unchangeable.**
3. **What does "a legitimate correction" mean for `course`?** A waiter who picks the wrong course. **Recorded default: the correction is permitted and recorded, and the original is retained.** The implementer records the mechanism.
4. **Is `menu_item.photo_url` really in scope?** Changing a dish's photo is a *catalogue edit*, not an order mutation — **the photo is not attached to the order line.** ⭐ **Recorded default: `menu_item.photo_url` and `batch.photo_url` are EXCLUDED from the immutability rule** (they are catalogue/preparation metadata, not a record of what was ordered or prepared), and the implementer records that. **This is the "re-scope away from the stated neighbour" step: the corpus's invitation named six columns; the consequence analysis shows two of the six are the wrong kind of column.**
5. **Which columns are actually in the slice after the re-scoping?** ⭐ **Recorded default: `order_item.course`, `batch.qty_start`, `batch.notes`** — the three whose change contradicts an order or a preparation that already happened. **The implementer records the final list and states the reason for each exclusion.**

## Why this matters

**LE31's kitchen runs on the order line.** The `course` field is what decides whether a dish is fired with the mains or held back; `qty_start` is what the kitchen prepared; `notes` is what the cook was told. **All three can be changed after the fact, and none of the changes leaves a trace.**

**The trace is the whole point, and the corpus knows it.** LE31 has already decided this five times — features 533, 537, 538 and 539 each built a *recorded* mutation for their own column, and feature 421 exists because the append-only ledger is *"protected by a docstring and nothing else"*. **The principle is established; five columns were simply never carried through.** A reader of the corpus who files 537 without noticing the hand-off's list believes the family is complete. **It is not, and the incompleteness is now written down in two places.**

**The batch case is the sharp one.** After `qty_start` is rewritten to 999, the batch row says it was prepared with 999, the row also says 10 remain, and the append-only ledger says 3 were sold. **Three numbers, one batch, no way to tell which is the mistake** — because the one column that *could* have recorded the change (`qty_start`) is itself the thing that changed. **A ledger can only protect what it is never allowed to rewrite, and it can only reconcile against columns that do not move.**

**And this is the fifth pass in a row that has found a defect of exactly this shape.** 533, 537, 538, 539 and now this one. **The corpus's own *Open questions* sections have been pointing here for months.** The cost of filing it now is one contract; the cost of not filing it is that the next six columns are found the same way.

## Evidence

All measurements taken **by the parent on 2026-11-29**. Reproduce with
`/opt/data/le31-brainstorm-2026-11-29-scripts/probe_pick3.py`.

| claim | how it was measured | number |
|---|---|---|
| the schema is LE31's own | `backend/app/models.py` imported; `SQLModel.metadata.create_all` | 10 tables |
| the corpus's claim holds | 5 `UPDATE`s executed against the built schema | **5 of 5 ACCEPTED**, `rowcount=1` each |
| the resulting states | read back after the mutations | `is_prepared=0`, `photo_url=None`, `qty_start=999`, `qty_remaining=10`, `notes='re-done'`, `course='dessert'` |
| the batch's three numbers disagree | `qty_start` vs `qty_remaining` vs `SUM(stock_entry.qty_delta)` | **999 / 10 / −3** |
| `order_item.course` is unowned | feature 483's *Out of scope*, verbatim | *"A course or sequencing model, `OrderItem.course`, or any course table — feature **430**'s recorded charter-silence decision."* |
| the mechanism owner sweep | corpus-wide grep for the mechanism near the subject terms | 5 files, **all neighbours or invitations** — **none owning these columns** |
| the invitation is verbatim | feature 537's HANDOFF | *"all rewritable, 0 corpus hits for the mutation. **Recorded here so the next pass files it**"* |
