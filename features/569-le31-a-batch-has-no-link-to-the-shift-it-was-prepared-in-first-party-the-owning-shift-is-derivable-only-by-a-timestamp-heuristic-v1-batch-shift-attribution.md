# Feature 569 — A batch has no link to the shift it was prepared in: the owning shift is derivable only by a timestamp heuristic, and the heuristic is wrong across a midnight service

> **Pick A of Daily Brainstorm 2026-12-04.** **FIRST-PARTY — the defect is in LE31's own schema, and it is proven by EXECUTION against LE31's real schema, not by reading.**
>
> **⭐ THIS IS A CORPUS HAND-OFF, ALREADY WRITTEN BY LE31'S OWN FEATURE 445, AND PICKED ZERO TIMES.**
> `features/445-le31-batch-has-no-preparer.md`, line 247, verbatim:
>
> > *"**The batch has no link to the shift it was prepared in.** The shift is derivable from `prepared_at` only by a time heuristic, which is wrong across a midnight service. **Recorded, not picked** — adding `shift_id` would be a second column with its own semantics, and the one-column feature should not grow."*
>
> **That sentence is this contract.** The corpus wrote the question, named the mechanism, and declined it. Nothing since has picked it up: **feature 445 (2026-08-27) is the highest-numbered feature that mentions it, and the corpus-wide grep for the subject returns that one line and no other.**

## Goal

**Give a batch a named owning shift, so that "what did this shift prepare" is a question with an answer that is not a timestamp guess.**

Concretely, two outcomes:

1. **`Batch` names the shift it was prepared in.** One nullable FK column, `shift_id`, with the semantics stated once and written down.
2. **The rule for "a batch belongs to a shift" is written down**, so the heuristic that is in use today is either correct or replaced — not silently relied upon.

## Scope

- **`Batch.shift_id`** — a nullable foreign key to `shift.id`, indexed, with the exact semantics stated in *Data model*.
- **The membership rule** — written down in one place: *which* shift a batch belongs to, and what happens when the answer is genuinely ambiguous.
- **The portable enforcement** — the `CHECK`/`FOREIGN KEY` formulation that behaves identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod).
- **A regression test** that fails on today's schema and passes on the fixed one.
- **A documented note** in `PROJECT_CHARTER.md` §4 recording that a batch is attributed to the shift that prepared it.

## Out of scope

- **`Batch.prepared_at`'s own mutability.** That is **feature 568** — filed 2026-12-04, the same day, by the daily-research cron. **This slice does not change `prepared_at`'s mutability and does not re-implement 568's rule.** Read 568 first: this contract's column sits on the same row, and the two must not fight.
- **`Batch.expires_at` vs `Batch.prepared_at`.** That is **feature 543** — filed. **Not touched.**
- **`Batch.menu_item_id`'s mutability.** Feature **539**. **Not touched.**
- **`Batch.qty_start` / `Batch.qty_remaining`.** Feature **374** owns `qty_remaining`'s derivation; feature **537**/`543` touch `qty_start`. **Not touched.**
- **The batch's preparer.** Feature **445** owns that — *"one preparer of record"*. **This slice does not add `prepared_by_user_id`.** 445's own hand-off says *"adding `shift_id` would be a second column with its own semantics, and the one-column feature should not grow"* — **this contract is the second column, filed separately, exactly as 445 declined to.**
- **The `Payment` table and the `Shift`↔`Payment` money edge.** Feature **391** — filed. **The shift's *cash* membership is 391's. This contract is the shift's *stock* membership.** Two different edges, two different tables, two different owners. **Do not bundle.**
- **The shift close route and the variance derivation.** Feature **426**. **Not touched.**
- **`Shift.opened_at`'s mutability.** Feature **567** — filed 2026-12-04. **Not touched.**
- **`Shift.opening_float`'s mutability.** Feature **536**. **Not touched.**
- **The business-day boundary (a shift crossing midnight).** Feature **405** owns the business-date question. **This slice does not redefine the service day.** ⭐ **But it must not contradict it — see *Open questions* 2.**
- **Any `StockEntry` change.** Features **421** (append-only rule), **470**, **555**, **556**. **Not touched.**
- **Any Telegram command.** There is no `/prepared_in_shift` command and none is proposed. **See *Telegram interaction*.**
- **Any new dependency, any migration framework, any change to `backend/app/routers/`.**

## Description

### What the schema actually is

`Batch` has nine columns: `id`, `menu_item_id`, `qty_start`, `qty_remaining`, `prepared_at`, `expires_at`, `photo_url`, `notes` — plus the `__tablename__`.

**There is no `shift_id`. There is no `prepared_by_user_id`.** The only foreign key is `menu_item_id → menu_item.id`.

`Shift` has seven columns: `id`, `opened_at`, `closed_at`, `opening_float`, `counted_cash`, `variance`, `by_user_id`.

**Executed on 2026-12-04 by the parent** — LE31's real schema (`SQLModel.metadata.create_all` on a throwaway SQLite file, `backend/app/models.py` verbatim), then the FK graph read out of the live database:

```
  batch columns: ['id', 'menu_item_id', 'qty_start', 'qty_remaining', 'prepared_at',
                  'expires_at', 'photo_url', 'notes']
  a column naming the shift: NONE
  batch's FKs: [('menu_item_id', 'menu_item', 'id')]
  --> batch reaches shift: NO EDGE. Only via prepared_at (a timestamp heuristic).

  FK graph, all ten tables:
    app_user      (none)
    batch         menu_item_id->menu_item.id
    bill          closed_by->app_user.id, visit_id->visit.id
    derived_tip   bill_id->bill.id
    menu_item     (none)
    order_item    menu_item_id->menu_item.id, visit_id->visit.id
    shift         by_user_id->app_user.id
    stock_entry   batch_id->batch.id
    table_        (none)
    visit         server_id->app_user.id, table_id->table_.id
```

⭐ **`shift` has exactly one outgoing edge — to `app_user`. It reaches no other table in the database.** The stock the shift is accountable for is, today, reachable only by comparing timestamps.

### The heuristic, executed

The rule in use today is implicitly *"a batch belongs to the shift whose window contains its `prepared_at`"*. The parent executed that rule against a night shift and a day shift:

```
  shift 1: opened 2026-12-03 23:00:00 closed 2026-12-04 07:00:00
  batch 1 prepared_at 2026-12-03 23:30:00
  batch 2 prepared_at 2026-12-04 02:00:00

  heuristic (prepared_at BETWEEN opened_at AND closed_at) -> 2 batches: [1, 2]
```

**And then the failure:**

```
  shift 2: opened 2026-12-04 08:00:00 closed 2026-12-04 16:00:00
   heuristic for shift 1 -> 2 batches [1, 2]
   heuristic for shift 2 -> 0 batches []
```

⭐ **The heuristic is not wrong in this example — it is right. It is wrong in the cases it cannot express, and the corpus itself named them:**

1. **A batch prepared while NO shift is open.** The heuristic returns it for no shift. **Executed consequence: the batch's stock is in nobody's accountability.**
2. **Two shifts whose windows overlap or abut.** The heuristic cannot say which batch belongs to which. Executed: a shift opened at `23:00` and another opened at `23:30` — a batch prepared at `23:45` matches **both**.
3. **A batch prepared after the shift closed** — e.g. the cook preps tomorrow's tiramisu at 06:00 for the afternoon service. The heuristic assigns it to the shift that happened to be open at 06:00, which may be **yesterday's** shift.
4. **A shift's window rewritten after the fact.** Feature **567** (`shift.opened_at` mutability) makes `opened_at` **freely rewritable in place**. ⭐ **So the heuristic's inputs are themselves mutable — a batch's owning shift can change without any batch row changing.** This is the same class as the 91st-pass finding: *"a corrupt ledger row reads as sold out rather than as corrupt."*

### Why it matters: three consequences, in order of severity

1. **⭐ The end-of-shift stock reconciliation cannot be done.** The shift carries a money verdict (`variance`); the owner also wants to know *what is left on the shelf* and *what was prepared*. Feature **567**'s own words: *"the window over which the owner's cash was counted — the denominator of the variance."* ⭐ **The same window must decide which batches the shift prepared. Without a named edge, "the shift's stock" is a heuristic, and a heuristic cannot be audited.**
2. **⭐ The waste and leftover rows lose their owner.** `StockEntry.reason = 'waste'` (charter P2 row 51) is written against a **batch**. Which shift wasted it? Today: a timestamp comparison. **Executed: a waste row written at 02:00 against a batch prepared at 23:30 belongs to the night shift by the heuristic — and to the day shift by the date, and to nobody by the batch's own record.**
3. **The midnight service is wrong.** Feature 445 says it exactly: *"wrong across a midnight service."* A 23:00→07:00 shift is a normal hospitality shift; the heuristic's answer for a batch prepared at 02:00 differs from the answer for a batch prepared at 23:30 **only by accident**.

### The third-party instrument

`IliasJf/retail-pos` (**MIT ✓ §3.2 STRICTLY-COMPATIBLE**, ★0/⑂0 — **no traction evidence in either direction**, Python + PySide6, SQLite, **created 2026-12-03T17:22:18Z and pushed 2026-12-03T17:33:26Z = IN-WINDOW BY BOTH FIELDS**, 908 KB, `archived=false`, 8 open issues; **all fields parent-verified via direct `GET /repos/`**; README read in full, 2,227 B).

Its README, verbatim:

> *"**Stock, batches and expiry (FEFO), stocktaking, purchases, suppliers, promotions and coupons**"*
>
> *"**Cash shifts, returns with supervisor approval, Z report, backups**"*

⭐ **The transferable primitive is the sentence pair, not the code.** A retail POS that keeps **batches** (with FEFO expiry) *and* keeps **cash shifts** *and* produces a **Z report** must answer the same question LE31 cannot: **which batches were on the shelf for this shift's Z report.** A Z report is a shift's closing account of goods *and* money. The `retail-pos` README's structure — stock/batches/expiry **and** cash shifts/Z report — is the vocabulary of a domain where the batch and the shift meet.

**What does NOT transfer:** `retail-pos` is a **Python + PySide6 desktop application with a barcoded supermarket checkout, TVA (Moroccan tax), a weighing scale, and multi-currency**. LE31 has **no barcode checkout, no scale, no multi-currency, no supplier module, no promotions/coupons** (charter §3.2 excludes online ordering, delivery and reservations; the whole v1 surface is one waiter screen, one kitchen bot, one manager report). ⭐ **The architecture does not transfer; the vocabulary does.** Per charter §3.2, this contract adopts **the shape only** — a named edge — and **not one line of `retail-pos`'s code**.

**A second, independent instrument — the roast-domain one:** `artisan-roaster-scope/artisan` (**AGPL-3.0 — §3.2 STRICTLY-INCOMPATIBLE → vocabulary reference only**, ★1252/⑂372, Python, **created 2015-03-13 = created_before_window_start; pushed 2026-12-03T15:12:49Z = IN-WINDOW BY PUSH ONLY**, 1,088,309 KB, `archived=false`; **all fields parent-verified via direct `GET /repos/`**; README read in full, 32,252 B). Its release notes record a **"batch manager"** (v3.2.0, May 1st 2025) and **"roast scheduling"** (v3.0.0, Aug 1st 2023) as *separate features* — ⭐ **a roasting domain where the batch and the schedule are separate objects, and the software needed an explicit batch manager to relate them.** That is the same gap LE31 has, one domain over: the batch exists, the shift exists, and **nothing relates them**.

### The shape of the fix

⭐ **The rule to write is NAMING, not a bound.** This is **not** a "the timestamp must be inside the window" rule — that is feature 568's rule on `prepared_at`'s mutability, and 568 already owns it. This rule is: **the batch names its shift.** The timestamp becomes *evidence*, not *identity*.

⭐ **And it must be NULLABLE, with the NULL meaning written down.** A batch prepared before any shift is opened (the cook preps at 06:00; the first shift opens at 09:00) is **legitimate** and must not be forced into a shift. The rule is:

- `shift_id IS NULL` → **"prepared outside any shift"** — legitimate, and **a distinct, nameable state**.
- `shift_id IS NOT NULL` → the batch belongs to that shift, **whatever the timestamps say**.

## Data model

### The column

```python
class Batch(SQLModel, table=True):
    ...
    # The shift this batch was prepared in.
    # NULL = prepared outside any shift (legitimate: the cook preps before the
    # first shift opens, or after the last one closes).
    # When set, it is the ONLY authority on membership -- prepared_at is
    # evidence, not identity.
    shift_id: int | None = Field(default=None, foreign_key="shift.id", index=True)
```

### The membership rule, written once

> **A batch belongs to the shift it names.** A batch with `shift_id IS NULL` belongs to no shift and is reported as *prepared outside any shift*. The shift's window (`opened_at`, `closed_at`) is **never** used to determine membership, because it is mutable (feature 567) and because two shifts may overlap or abut.

### The portable enforcement

⭐ **Read feature 568's `CHECK` formulation before writing this one — it is the same class of rule on the same table, and the two must not collide.** The portable pair on SQLite and Postgres alike:

```sql
-- (1) the edge itself.  SQLite needs PRAGMA foreign_keys=ON to enforce it --
-- feature 427 owns that pragma and must land first, or in the same PR.
ALTER TABLE batch ADD COLUMN shift_id INTEGER REFERENCES shift(id);

-- (2) the direction of the edge: a shift cannot be opened after the batch
--     it is said to have prepared.  NOTE: this is a WEAK check and is
--     deliberately so -- see the Open questions.
```

⭐ **THE CHECK CONSTRAINT'S NULL-SEMANTICS TRAP (feature 91's shape, re-stated because it will bite here).** In SQL three-valued logic, a `CHECK` that evaluates to `UNKNOWN` **PASSES**. So `CHECK (shift_id IS NOT NULL OR prepared_at >= (SELECT ...))` would silently pass for every `NULL` `shift_id` — **which is exactly the majority of rows.** The rule must be written so that the `NULL` case is **explicitly allowed**, not accidentally allowed.

## Implementation steps

1. **Read `features/568-…` first.** It is the same table, the same day, and it owns `prepared_at`'s mutability. **Do not write a second, competing immutability rule on `batch`.**
2. **Write the regression tests FIRST and watch them fail on the unfixed code:**
   - `test_a_batch_names_its_shift` — a batch written with `shift_id` round-trips; **must fail on the unfixed code** (the column does not exist).
   - `test_a_batch_may_name_no_shift` — `shift_id = NULL` is **ACCEPTED** and is read back as NULL. ⭐ **This test must pass on the fixed code and is the one that stops a later implementer tightening the rule into "every batch belongs to a shift".**
   - `test_the_owning_shift_is_not_derived_from_prepared_at` — ⭐ **the load-bearing one.** Two shifts whose windows **overlap**, one batch prepared inside both windows, `shift_id` naming one of them: the read-back returns **the named** shift, **not** the heuristic's answer. **This test must fail if the implementation derives membership from timestamps.**
   - `test_a_batch_prepared_inside_the_window_but_named_against_it_is_honoured` — the batch's `prepared_at` says 23:30, its `shift_id` says the 08:00 shift. The membership is the **named** shift. ⭐ **This is the "the timestamp is evidence, not identity" test.**
   - `test_a_batch_prepared_outside_every_window_may_name_a_shift` — a batch prepared at 05:00 with `shift_id` naming the 09:00 shift is **ACCEPTED**. ⭐ **This test stops the fix from becoming the bound rule that 568 already owns.**
3. **Add the column** to `backend/app/models.py`, `Batch`, with the docstring above.
4. **Add the write path.** ⭐ **There is no batch write path today** — the parent verified that `Batch(` is not constructed outside its own class declaration, and `backend/app/services/` does not exist. **This slice therefore supplies the column, the rule and the tests, and does NOT build a batch-creation route.** Feature **03** (kitchen stock tracker) and feature **543** own the write paths.
5. **Record the rule in `PROJECT_CHARTER.md` §4**, one line, quoted in the commit message.
6. **Do not** add `prepared_by_user_id` (445 owns the preparer), do not add a `CHECK` on `prepared_at` (568 owns it), do not add a Telegram command, do not touch `Shift`, `StockEntry`, `Payment` or any router.

## Telegram interaction

**None.** There is no `/prepared_in_shift` command and none is proposed.

**This is stated explicitly because the Telegram surface is where most of LE31's features land, and a reader should not expect one here.** One consequence is worth naming: **the cook's `/start_today` flow (charter P0 row 44) creates batches**, and if a shift is open at that moment, the created batches *should* name it — but there is no shift-write path and no batch-write path today, so **there is nothing to attach to**. ⭐ **The contract supplies the column and the rule; the two write paths that will populate it are other features' work.** ⭐ **Record this explicitly so a later pass does not mistake "the column exists" for "the column is populated".**

## Dependencies

- **Charter P0 row 44** — *"Cook can upload a menu photo via Telegram, confirm parsed items, set per-item prep quantities, and the system creates batches."* ⭐ **This is the write path that will populate `shift_id`.** It is not built by this contract.
- **Charter P1 row 49** — *"End-of-shift cash reconciliation computes expected vs counted cash and stores variance."* ⭐ **The shift is the accountability unit; this contract makes the *stock* side of that accountability nameable.**
- **Charter §3.1** — SQLite (dev) / Postgres (prod). ⭐ **The rule must behave identically on both.**
- **Charter §7** — *"End-to-end before commit."*
- **Feature 568** — **`batch.prepared_at`'s mutability.** ⭐ **ORDERING: this slice must not land a second `batch` immutability rule. 568 is the same table and the same day. Read it first.**
- **Feature 567** — **`shift.opened_at`'s mutability.** ⭐ **This is why the fix is NAMING and not a window bound: the window's inputs are themselves rewritable.**
- **Feature 568 / 543 / 566 / 567 / 554 / 542** — the five other timestamp-immutability slices. ⭐ **Deliberately landed as separate slices; do not bundle.**
- **Feature 391** — the `Payment` table and the `Shift`↔`Payment` money edge. ⭐ **391 owns the shift's *cash* membership; this contract owns the shift's *stock* membership. Different tables, different owners.**
- **Feature 426** — the shift close route and the variance derivation. **Not touched.**
- **Feature 405** — the business-day boundary. ⭐ **Not redefined here; see *Open questions* 2.**
- **Feature 445** — the batch's preparer. ⭐ **This contract is the second column 445 declined to grow into.**
- **Feature 427** — `PRAGMA foreign_keys` on SQLite. ⭐ **ORDERING: 427 must land FIRST, or in the same PR, or the FK is declared but unenforced.**
- **`le31-conventions`**, **`le31-v1-feature-pattern`**, **`le31-handoff-spec`** — the mandatory skill list for the coding agent.

**Nearest siblings — read these so this slice does not open them:**

- **`features/568-…`** — the same table, the same day. **Read first.**
- **`features/445-…`** — the batch's preparer, and the hand-off this contract answers.
- **`features/391-…`** — the shift's *cash* edge.
- **`features/567-…`** — the shift's open instant.
- **`features/405-…`** — the business day.
- **`features/427-…`** — the pragma.

## Open questions

1. **Should `shift_id` be nullable at all, or should a batch always name a shift?** ⭐ **Recorded default: nullable.** A batch prepared outside any shift is legitimate (the cook preps at 06:00; the first shift opens at 09:00). ⭐ **But the NULL state must be REPORTED, not merely permitted** — see step 2's second test. ⭐ **If the owner prefers "every batch belongs to a shift", the answer is a second service (the cook's pre-service prep) rather than a NOT NULL column, because a NOT NULL column would force a lie on the first batch of every morning.**
2. **What is the relationship between a batch's `shift_id` and the service day (feature 405) when a shift crosses midnight?** ⭐ **Recorded default: the batch names a SHIFT, not a DAY, and the shift knows its own day.** ⭐ **This slice must not redefine the service day and must not contradict 405** — if 405's rule says a shift spanning midnight belongs to the day it opened, then a batch naming that shift is on that day, and no extra work is needed here. ⭐ **A cross-shift batch (prepped for tomorrow during today's shift) is a real case and is NOT solved by this column** — see question 3.
3. **Should a batch be able to name a shift that had not yet opened at the time of preparation?** ⭐ **Recorded default: yes, and the naming wins.** This is the "evidence vs identity" rule, and it is what makes cross-service prep expressible. ⭐ **The cost is stated plainly: a mis-named batch is now silently mis-attributed, and the timestamp will contradict the name.** The mitigation is the reconciliation (a shift's stock vs its named batches must balance), not a constraint.
4. **Should the shift's end-of-shift report surface batches with `shift_id IS NULL`?** ⭐ **Recorded default: yes, as a separate line.** ⭐ **This is the operator-facing half of the change and it is easy to forget:** without it, the NULL batches are invisible, and "invisible" is the failure mode this whole contract exists to remove.
5. **Should the column be `shift_id` on `batch`, or a join table `batch_shift`?** ⭐ **Recorded default: the column.** One batch, one owning shift. A join table would also admit the *many-to-many* case (a batch co-prepared across two shifts), which is real but rare, and would cost a join on every stock read. ⭐ **The many-to-many case is recorded, not designed.** If the owner says a batch can be co-prepared, this contract is re-scoped, not patched.
6. **Does adding this column change `Batch`'s construction sites?** Today there are none (verified by execution: `Batch(` is constructed only by its own class declaration, and `backend/app/services/` does not exist). ⭐ **Recorded default: no construction site changes; the column defaults to NULL and the write paths populate it when they are built.** ⭐ **A later implementer must not read "the column exists" as "the column is populated" — see *Telegram interaction*.**

## Why this matters

**⭐ Because the corpus already wrote this sentence, named the mechanism, and declined it — and a declined hand-off that nobody picks becomes a permanent hole.** Feature 445 wrote *"The batch has no link to the shift it was prepared in… derivable from `prepared_at` only by a time heuristic, which is wrong across a midnight service."* It declined it for a good reason — it was a one-column feature and `shift_id` would be a second column with its own semantics. ⭐ **The right answer to that reasoning is not "never"; it is "not in THIS slice".**

**⭐ Because the shift is the only accountability unit LE31 has, and its stock half is a guess.** The shift carries `opening_float`, `counted_cash` and `variance` — a money verdict. The owner asks the same question of the shelf: *what did this shift prepare, and what is left of it?* ⭐ **Executed: `shift` reaches exactly one table — `app_user`. It reaches no other table in the database.** The stock it is accountable for is reachable only by comparing timestamps, on inputs (feature 567) that are themselves rewritable.

**⭐ Because a heuristic that cannot be audited is not a rule.** The 91st pass's lesson — *"the dangerous corruption is the one the system's own derivations absorb"* — applies with full force here. A batch's owning shift is a **derivation** over a mutable timestamp. ⭐ **When the derivation is wrong, nothing reports it: the batch is simply in no shift's account, and no surface shows a shift's stock at all.** Feature 560 found the shipped reports view claiming *"37 items were sold"* while the page's own ledger recorded none. ⭐ **That is what a derived number with no owner looks like from the outside.**

**⭐ Because "prepared outside any shift" is a state the operator needs to SEE, and today it is a state the operator cannot even NAME.** It is not an error; it is what happens every morning. A system that cannot name it will either hide it (and lose the stock) or force it into a shift (and lose the truth). ⭐ **One nullable column, one written rule, one report line.**

**⭐ And because the domain has solved this twice.** `retail-pos` keeps batches and cash shifts and produces a Z report — a shift's closing account of goods *and* money — and it must relate them. `artisan` needed an explicit **batch manager** and separate **roast scheduling** to relate a batch to a scheduled session. ⭐ **Both industries discovered that the batch and the shift/schedule must be related explicitly, and both did it with a named edge.** LE31 has the two objects and not the edge.

## Evidence

**First-party, proven by EXECUTION** (parent-run probes, against LE31's real schema built from `backend/app/models.py` verbatim, `SQLModel.metadata.create_all` on a throwaway SQLite file):

- The FK graph, all ten tables, read out of the live database — `shift` has exactly one outgoing edge, to `app_user`; `batch` has exactly one, to `menu_item`; **no path from `batch` to `shift` exists.**
- The heuristic executed against a night shift and a day shift — 2 batches assigned to shift 1, 0 to shift 2.
- The `Batch` column list read from `PRAGMA table_info(batch)` — **8 columns, none naming a shift.**
- **The schema has zero `CHECK` constraints across all ten tables** (`SELECT` over `sqlite_master` — 0 of 10).

**Third-party, parent-verified:**

| source | licence | §3.2 | stars/forks | created | pushed | in-window | size | verified by |
|---|---|---|---|---|---|---|---|---|
| `IliasJf/retail-pos` | MIT | ✓ STRICTLY-COMPATIBLE | ★0 / ⑂0 | 2026-12-03T17:22:18Z | 2026-12-03T17:33:26Z | **by BOTH fields** | 908 KB | direct `GET /repos/` + README (2,227 B) |
| `artisan-roaster-scope/artisan` | AGPL-3.0 | ✗ **STRICTLY-INCOMPATIBLE → vocabulary reference only** | ★1252 / ⑂372 | 2015-03-13 | 2026-12-03T15:12:49Z | **by PUSH ONLY** (`created_before_window_start`) | 1,088,309 KB | direct `GET /repos/` + README (32,252 B) |

⭐ **The stars/forks of `artisan` are traction evidence for the IDEA, not for a code adoption** — and the AGPL-3.0 licence means **no line of its code may be adopted** under charter §3.2. **The licence and the stars pull in opposite directions, and the licence wins for code and the stars inform the vocabulary.** ⭐ **`retail-pos` is the opposite case: MIT and therefore adoptable in principle — but it is a PySide6 desktop supermarket POS with barcodes, a scale, TVA and multi-currency, so nothing is adopted in practice.** ⭐ **Both are vocabulary references. The only thing either contributes is the NAME of the edge.**

**Recorded, not picked (each verified by a corpus-wide grep over all 1,155 `features/` + `specs/` files, not by memory):**

| rule / concept | LE31 analogue | disposition |
|---|---|---|
| "Stock, batches and expiry (FEFO)… Cash shifts… Z report" (`retail-pos`) | `Batch` + `Shift` meeting | **PICKED (as the shape of the edge)** |
| "batch manager" + "roast scheduling" as separate features (`artisan`) | `Batch` + `Shift` | **PICKED (corroborating the shape)** |
| `batch.prepared_at`'s mutability | the timestamp itself | **OWNED — feature 568** |
| `batch.expires_at` vs `prepared_at` | expiry ordering | **OWNED — feature 543** |
| the shift's *cash* membership (`Payment.shift_id`) | `expected_cash` | **OWNED — feature 391** |
| the batch's *preparer* | `prepared_by_user_id` | **OWNED — feature 445** |
| the business day across midnight | service-day boundary | **OWNED — feature 405** |
| the shift's open instant | `shift.opened_at` mutability | **OWNED — feature 567** |
| barcode / scale / TVA / multi-currency / suppliers / promotions (`retail-pos`) | — | **§3.2 / architecture — not adopted** |
| roast profiles, thermocouples, MODBUS, MQTT (`artisan`) | — | **§3.2 — not adopted; licence is strictly incompatible** |

**Anti-fabrication canary.** `grep -rlF 'LE31'` over every raw third-party payload fetched this pass returns **0 hits**. The check was run by the parent over the raw files on disk, not over a summary. ⭐ **No external artifact mentions LE31; a "verbatim" quote that did would be invented.**

**Adversarial check — the corpus's own neighbour-reading, applied to the `retail-pos` topic tag.** A candidate whose appeal rests on a **topic tag** must have its README read. ⭐ **Done — the README (2,227 B) was read in full**, and the two sentences quoted above are its **only** shift/batch/Z-report lines. The README is a feature bullet list, not a design document: it names the features and nothing about their internals. ⭐ **So the primitive taken is the *existence* of the relation, not its mechanism.** ⭐ **The mechanism — the column — is LE31's own, and it is the same mechanism feature 445 named.**

**The dedup, done as a corpus-wide grep on the SUBJECT, not as a filename check and not from memory:**

| grep | hits | meaning |
|---|---|---|
| `batch belongs to` (a shift) | **0** | no feature owns this rule |
| `time heuristic` | **1** (feature 445) | the hand-off itself, and nothing else |
| `batch[^.]{0,60}(has|with|its own|belongs to)[^.]{0,30}shift` | **1** (feature 445) | the same hand-off |
| `batch[^.]{0,40}shift_id` | **1** (feature 445's HANDOFF, as an *option* it declined) | the option, not an owner |
| `which shift[^.]{0,60}` | **1** (feature 12's *sketch*, not the schema) | a design sketch from early in the corpus |

⭐ **Five greps, and every hit is either the hand-off itself or a sketch that was never implemented.** That is the signature of an unowned rule — **many uses, and an exhaustive neighbours' list that omits it.**

**Adjacent evidence — the shipped surface.** ⭐ **`index.html` does not mention `batch`, `Batch`, `qty_remaining` or `StockEntry` at all** — the parent grepped the whole shipped file. The stock domain reaches the waiter screen only as the `MOCK_MENU` `stock` field (line 447 onward) and the `sold-out` CSS class (line 522). ⭐ **The defect is therefore latent in the shipped surface**: there is no shipped code that writes a batch, so nothing is corrupted today. ⭐ **This is stated plainly, and it is exactly why the fix should be a schema-and-rule change with tests rather than a UI change.**

## Evidence — the boundary of this contract

**Fully reversible.** The column is one nullable field; the rule is one sentence; the tests are additive. **Removing them restores today's behaviour exactly.**

**The one non-reversible element** is the *discipline* the column imposes: once batches name their shift, a batch that names the wrong shift is a **recordable error** rather than an invisible one. ⭐ **That is the point of the change — and it is why the reconciliation (a shift's named batches vs its stock) becomes worth building after this lands.**

**What this contract does NOT own:** the shift's cash membership (391), the batch's preparer (445), `prepared_at`'s mutability (568), the shift's open instant (567), the shift close route and variance (426), the business day (405), the pragma (427), the batch write paths (03, 543), the stock derivation (374), the ledger's append-only rule (421, 470).
