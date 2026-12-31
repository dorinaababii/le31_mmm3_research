# Feature 640 — `krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-the-order-line-carries-the-dish-s-name-as-it-was-when-it-was-sold-v1-order-line-name-snapshot-vocabulary` (defer)

> **Slug:** `krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-the-order-line-carries-the-dish-s-name-as-it-was-when-it-was-sold-v1-order-line-name-snapshot-vocabulary`  ·  **HANDOFF:** `specs/640-krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-the-order-line-carries-the-dish-s-name-as-it-was-when-it-was-sold-v1-order-line-name-snapshot-vocabulary-HANDOFF.md`
>
> **Pick A of Daily Research 2026-12-31.** ⭐ **THIRD-PARTY mechanism, FIRST-PARTY gap.** ⭐ **The mechanism is read verbatim from the in-window README of `krishna-2431/zafra`; ⭐ **the LE31-side gap is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-31 by the parent** (`/opt/data/le31_parent_execute_2026-12-31.py`, 15 checks, 15 passed, 0 failed — and the passing checks ARE the findings).
>
> ⭐ **⚠️ THIS IS A `defer` ARTIFACT — A CODING AGENT MUST NOT IMPLEMENT IT.** ⭐ **This contract authorises NO column, NO route, NO write path, NO migration. ⭐ **Its whole output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
>
> ⭐ **⚠️ THE LICENCE MUST NOT BE ROUNDED UP.** ⭐ **`krishna-2431/zafra` returns NO `license` object — the GitHub API gives `license.spdx_id = None` — ⭐ **so it is NOASSERTION, and per the corpus's own `github-spdx-case-sensitive-license-filter` rule an absent SPDX id is NOT a permissive licence.** ⭐ **Nothing may be taken from it. Only its stated rule may be carried.**
>
> ⭐ **AND THIS PICK IS NARROWER THAN THE ARTIFACT ON PURPOSE.** ⭐ **The artifact snapshots *dish names, add-on names and unit prices* together; ⭐ **the corpus ALREADY owns the price half — features 444 and 449, and feature 449's Scope says so in its own words: *"Keep the line's price **a snapshot** — feature **444**'s property, unchanged."* ⭐ **What is NOT owned anywhere is the *name* half on the *line*: that the line carries the dish's name as it was when the line was written.** ⭐ **Only that rule is taken, and the contract EXCLUDES the price half explicitly.**

## Goal

Make **one sentence** true that LE31's storage layer cannot deliver:

> **An order line must carry the dish's name as it was when the line was written. LE31's line carries a reference to a dish, and the dish's name is whatever the dish is called today — so renaming a dish silently rewrites the name on every order line that already exists.**

Concretely, four outcomes:

1. ⭐ **The rule is stated in the artifact's own words**, so it can be checked against its source: ⭐ **a line snapshots the dish's name at the moment of the sale, and a later menu edit never alters a historical order.**
2. ⭐ **The rule is stated in the NEGATIVE, because that is where the damage lives**: ⭐ **a menu edit that changes a dish's name must not reach back into history.** ⭐ **LE31's `OrderItem` has no column for the name, so there is nothing for a rename to miss — the rename simply *is* the history.**
3. ⭐ **The gap is stated with the schema's own words**: ⭐ **`OrderItem`'s eleven columns, and the proof that not one of them holds the dish's name.**
4. ⭐ **The boundary is stated with the neighbour's own words**: ⭐ **the corpus's stated model is that a retired dish's historical lines *"still resolve"* through `menu_item_id` (feature 438's test 3, verbatim: *"assert the `OrderItem` still loads and its `menu_item_id` still resolves to a readable `MenuItem` row"*). ⭐ **This contract does not overturn that — it says what that design costs, and names the one thing it does not decide.**

## Scope

**In scope (v1, vocabulary — `defer`):**

- ⭐ **A written statement of the order-line name-snapshot rule**: ⭐ **the line carries the dish's name as it was when the line was written; a later rename of the dish does not alter the name on that line.**
- ⭐ **The measured LE31-side gap**, with the parent's execution output quoted verbatim.
- ⭐ **The explicit boundary with each of the four neighbours** (444, 449, 438, 596) — see *Out of scope*.
- ⭐ **A recorded note that the artifact is a ★1, licence-null, 5,726 KB Flask/Supabase hobby project** — ⭐ **so a future pass does not cite it as a field-tested rule from a production restaurant.**


## Out of scope


- ⭐ **Any schema change.** No `dish_name`, no `name_snapshot`, no `menu_item_name_at_sale`. ⭐ **The column does not exist and this feature does not add it.**
- ⭐ **The price half of the artifact's snapshot.** ⭐ **That is features 444 and 449.** ⭐ **Feature 449's Scope, verbatim: *"Keep the line's price **a snapshot** — feature **444**'s property, unchanged."* ⭐ **The price's provenance is 449; the price's change history is 444. This contract does not restate, narrow or re-open either.**
- ⭐ **Whether a dish's name may be rewritten on the menu.** ⭐ **That is feature 596** (*"the dish's name can be rewritten after the dish is on the menu"*) — ⭐ **596 owns the *move*; this contract owns the *copy on the line*. 596's own Goal says: *"A dish that was 'Tiramisu' when the bill was rung up must still be traceable as 'Tiramisu'"* — ⭐ **and this contract is the storage half of that sentence: *traceable* is not the same as *carried*.** ⭐ **The two must not be merged; a reviewer must be able to check each on its own.**
- ⭐ **The retirement flag.** ⭐ **That is feature 438** — ⭐ **and 438 already requires that a retired dish's historical `OrderItem` rows stay resolvable. This contract does not touch retirement, availability or the ledger.**
- ⭐ **The name's uniqueness.** ⭐ **That is feature 458.** ⭐ **The dish-name change event on an existing line is feature 537.** ⭐ **The line's own insertion time is feature 430.**
- ⭐ **The add-on half of the artifact's snapshot.** ⭐ **LE31 has no option groups and no add-ons; features 386/387 own that ground and 637 owns price composition.** ⭐ **The artifact's add-on vocabulary is LE31 vocabulary that does not exist.**
- ⭐ **Any migration, any alembic change, any change to `PROJECT_CHARTER.md`, any new pip dependency, any change to `StockEntry` (the append-only ledger).**

## Description

### What the source actually says

`krishna-2431/zafra`'s README, read raw by the parent on 2026-12-31 (the saved body is the GitHub API envelope; the parent decoded the base64 `content` field and extracted the sentence itself), verbatim:

> *"**OrderItem` and `OrderItemAddon` snapshot dish names, add-on names, and unit prices at checkout so future menu edits never alter historical orders.**"*

⭐ **The source's own framing is the whole rule: the snapshot exists *so that* a later menu edit cannot reach back.** ⭐ **The clause *"so future menu edits never alter historical orders"* is the reason, and the reason is what LE31 cannot express.**

⭐ **The artifact's metadata, re-derived by the parent from the direct `GET /repos/` response on 2026-12-31** (⭐ **never from a search-result number**): **★1, ⑂0**, **Python**, **`license.spdx_id = None`** (NOASSERTION), **5,726 KB**, created **2026-12-30**, pushed **2026-12-31** — ⭐ **IN-WINDOW BY BOTH FIELDS**. Description: *"Full-stack multi-restaurant food ordering platform with Flask, Supabase Postgres, WebSockets, Ola Maps/Leaflet tracking, and 60fps GSAP UI"*.

### What LE31 actually does — proved by execution, not by reading

The parent's probe (`/opt/data/le31_parent_execute_2026-12-31.py`) built LE31's **real** schema from `backend/app/models.py` on SQLite (`sqlmodel 0.0.67`, `sqlalchemy 2.1.10`) and executed the defect:

```
  [PASS] A1: OrderItem has NO name/dish_name/snapshot column
          — OrderItem columns = ['id', 'visit_id', 'menu_item_id', 'qty', 'unit_price',
                                  'course', 'status', 'notes', 'fired_at', 'ready_at', 'served_at']
  [PASS] A2: the line's displayed dish name is DERIVED from menu_item, not stored on the line
          — line.menu_item_id=1 -> MenuItem.name='Tiramisu'
  [PASS] A3: after renaming the dish, the ALREADY-EXISTING line now reads the new name
          (no historical copy survives)
          — line id=1 created earlier now resolves to "Tiramisu (Chef's Special)"
  [PASS] A4 (control): the line's OWN unit_price is unchanged by the menu price edit
          (the price half is already owned by features 444/449)
          — oi.unit_price=8.50
```

⭐ **A4 is the boundary check and it is the reason this pick is narrow**: ⭐ **the price half does NOT exhibit the defect — the line's own `unit_price` is a copy and survives the menu edit. ⭐ **The NAME half does. ⭐ **The corpus already fixed the price; it has not fixed the name.**

### The corpus sweep — "not owned" as a re-derived fact

The parent swept **1,305 files** (`features/` + `specs/`) with decisive and loose patterns. The results that matter:

| Pattern | Hits | Reading |
|---|---|---|
| `order_?line.{0,80}(what was ordered\|its own record)` | **0** | no corpus file describes the line as holding its own record of what was ordered |
| `order_?item.{0,120}(name).{0,60}(copied\|recorded\|stored\|captur\|snapshot\|frozen\|fixed)` | **2** | features 438 and 591 — ⭐ **both are about *the dish's* name being rewritten, not a copy on the line** |
| `renam.{0,80}(dish\|menu\|item).{0,80}(order\|line\|histor\|past)` | **2** | feature 596 and its spec — ⭐ **the rename is already covered; the copy on the line is not** |
| `at the time of (the )?sale\|when (it\|the dish\|the item) was sold` | **7** | features 491, 523, 582, 621 + specs — ⭐ **every one is about a *price*, a *batch expiry* or an *allergen*, never a line's dish NAME** |
| `(dish name).{0,40}(at the time of sale\|at sale\|when sold)` | **0** | — |
| `at the time of (the )?sale` for the **name** specifically | **0** | — |

⭐ **The nearest owners, stated in both directions**: ⭐ **feature 444 owns the price's *change history*; feature 449 owns the price's *provenance* and says the price is already a snapshot; feature 596 owns *the dish's* name being rewritten; feature 438 owns the retirement flag and requires historical lines to keep *resolving*. ⭐ **None of the four says the line *carries* the name.**

### The tension this contract records rather than resolves

⭐ **Feature 438's model is that a historical line resolves *through* `menu_item_id` — its test 3 is, verbatim: *"assert the `OrderItem` still loads and its `menu_item_id` still resolves to a readable `MenuItem` row."* ⭐ **That model is coherent and 438 is right about it: the ROW stays, and it stays resolvable.**

⭐ **But resolution is not identity.** ⭐ **A line that resolves to *"Tiramisu (Chef's Special)"* is resolvable and is *no longer the record of what was ordered*. ⭐ **And the corpus already knows the two are different — feature 596's Goal says, verbatim: *"A dish that was 'Tiramisu' when the bill was rung up must still be traceable as 'Tiramisu' — because the kitchen ticket, the bill and the owner's memory all use the spoken name."* ⭐ **Feature 596 makes the *dish* traceable (a rename is refused or recorded). This contract is about the *line* carrying the name, which survives even a *recorded* rename.**

⭐ **THIS IS A TENSION WITH FEATURE 438, NOT A CONTRADICTION OF IT.** ⭐ **438's requirement is that the row stays and resolves; a name column on the line does not remove the row, does not change the join, and does not resurrect the deleted-row problem 522 owns. ⭐ **The two can both hold: the line keeps its reference AND its own copy.** ⭐ **The owner-level decision of *which* mechanism (a copy on the line, or a rename-event table, or both) is an owner decision and this contract does not make it — it records the gap and names the three mechanisms.**

### Why this matters

⭐ **A bill is a historical document and a kitchen ticket is a historical document, and both are built out of a *name*.** ⭐ **If the name is not carried, the name is only ever the current name — and then the two documents silently disagree with the past.** ⭐ **The owner's recourse is the owner's memory, which is exactly what feature 596's own Goal says the corpus is relying on.**

⭐ **And the damage is not loud.** ⭐ **A wrong price is a number a customer can check. A wrong *name* on a ticket is a dish the kitchen cannot recognise, on a bill the guest cannot reconcile, for a visit that happened once and can never be re-derived.** ⭐ **There is no second copy anywhere in LE31: `OrderItem` has eleven columns and none of them is the name.**

⭐ **The cost of the gap today is ZERO, because there is no order flow** — ⭐ **the shipped backend is 190 lines of models, one router (`tables.py`, 71 lines) and a two-command bot (`cook_bot.py`: `start_today`, `help`). ⭐ **Nothing writes an `OrderItem` today, so this defect is LATENT, not corrupting. ⭐ **That is precisely why it should be written down now: the rule costs one sentence to state and a whole migration to retrofit.**

## Data model

⭐ **No schema change. This is a `defer` artifact.**

⭐ **For the record, the shape the rule implies — ⭐ **NOT authorised, NOT implemented, NOT to be added by a coding agent:** a single nullable text column on `order_item` holding the dish's name at the moment the line was written. ⭐ **The three mechanisms an owner could choose between, recorded for the decision that has not been made:**

| Mechanism | Carries the name on | Survives a *recorded* rename | Survives a *deleted* dish | Cost |
|---|---|---|---|---|
| **(a) a copy on the line** | the line itself | ✅ yes | ✅ yes | one nullable column |
| **(b) a rename-event table** | the dish's history | ✅ yes (by replay) | ⚠️ needs its own delete guard | a table + a write path |
| **(c) both** | line + history | ✅ yes | ✅ yes | a column *and* a table |

⭐ **The corpus has already filed (b)-adjacent ground for the *dish*: feature 596 (the rename event) and feature 438 (the retirement flag). ⭐ **This contract is about (a), and it records that (a) is the only mechanism that survives *both* a recorded rename and a deleted dish without a second delete guard.**

## Implementation steps

⭐ **NONE. This is a `defer` artifact and a coding agent must not implement it.**

The deliverable is the contract file itself, plus the HANDOFF, plus the report section that quotes the probe output.

## Telegram interaction if any

⭐ **None.** ⭐ **This rule is enforced at the storage layer, not at a Telegram surface. ⭐ **The waiter screen and the cook's bot both read from the same tables, and the rule is about what a row *carries*.**

## Dependencies

- ⭐ **None.** ⭐ **No new pip dependency, no alembic migration, no change to `PROJECT_CHARTER.md`, no change to `StockEntry` (the append-only ledger is untouched).**
- ⭐ **Read-only reference to features 444, 449, 458, 522, 537, 596 and 638** — ⭐ **none of them is modified by this contract.**

## Open questions

1. ⭐ **Is the name carried on the line, or reconstructed from the dish's rename history?** ⭐ **This is an owner-level decision and the corpus has not made it.** ⭐ **Mechanism (a) is the cheapest and is the only one that survives a deleted dish without a second delete guard; mechanism (b) has one source of truth but needs its own.**
2. ⭐ **What happens to the name when the line's dish is *swapped*?** ⭐ **Feature 537 owns the swap event (*"an order line's dish can be swapped after the line exists"*). ⭐ **If the name is carried on the line, does a swap rewrite it, record a second name, or refuse? ⭐ **This contract does not decide and MUST NOT be merged with 537.**
3. ⭐ **Should the copy be the dish's name at the moment of the line, or at the moment the kitchen was told?** ⭐ **The artifact says *at checkout*. ⭐ **LE31's own order flow does not exist yet, so the moment is a design decision, and feature 379 (transition actor attribution) is the corpus's existing record of who-did-what-when.**
4. ⭐ **Does the same rule apply to `Batch`?** ⭐ **The batch points at the dish the same way the line does, and the artifact snapshots the *line*. ⭐ **The corpus already has a different owner for batches (feature 588 — a batch's own dish can be rewritten). ⭐ **Not decided here.**
5. ⭐ **Is a nullable column enough, or does the line need to distinguish "no name captured" from "the dish had no name"?** ⭐ **The second is the same shape as the corpus's recorded "no `created_at` anywhere" contradiction (feature 429). ⭐ **Not decided here.**

## Why this matters

⭐ **Because an order line is the record of what a guest asked for, and in LE31 it is the record of what a dish is called *now*.**

⭐ **The gap is invisible until the day somebody renames a dish — and then it is invisible in the *worst* way, because the rename succeeds, the ticket prints, the guest is charged the right money, and the historical line quietly says something else.** ⭐ **Nothing errors. Nothing is inconsistent. The system simply stops being a record of the past.**

⭐ **And this is the cheapest possible artefact in the whole corpus for the size of the hole: one sentence of vocabulary, written before the order flow exists, instead of a backfill of every order line ever written.**
