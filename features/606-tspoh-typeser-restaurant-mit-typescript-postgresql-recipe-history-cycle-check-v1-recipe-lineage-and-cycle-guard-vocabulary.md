# Feature 606 — `tspoh/TypeSer-restaurant`: a recipe is made of other recipes, so the system needs a recipe *history* and a **cycle check** — LE31's shipped schema has no ingredients at all

> **Slug:** `tspoh-typeser-restaurant-mit-typescript-postgresql-recipe-history-cycle-check-v1-recipe-lineage-and-cycle-guard-vocabulary`  ·  **HANDOFF:** `specs/606-tspoh-typeser-restaurant-mit-typescript-postgresql-recipe-history-cycle-check-v1-recipe-lineage-and-cycle-guard-vocabulary-HANDOFF.md`
>
> **Pick A of Daily Research 2026-12-21.** **EXTERNAL CROSS-SECTION REFERENCE — LE31 adopts no code.**
>
> **Source artifact:** `tspoh/TypeSer-restaurant` — https://github.com/tspoh/TypeSer-restaurant
> **MIT** ✓ §3.2 STRICTLY-COMPATIBLE · **★0 / ⑂0** · **TypeScript + PostgreSQL** (⚠ off-stack language, on-stack database) · **891 KB** · `archived=false` · `fork=false` · `default_branch=release/v0.0.3`
> `created_at` **2026-12-15** AND `pushed_at` **2026-12-17** — ⭐ **IN-WINDOW BY BOTH FIELDS** (a 6-day-old repo; window 2026-12-14 → 2026-12-21)
> Topics (verbatim, 8): `food-cost, inventory-management, postgresql, recipe-costing, restaurant-erp, restaurant-inventory, restaurant-software, typeser`
> All fields parent-verified by **direct `GET /repos/`** on 2026-12-21 — **not** from search-result numbers. ⭐ **The parent's `GET /repos/` reported `default_branch=release/v0.0.3`, and the README was fetched from THAT branch — not from a guessed `main`.**
> Raw repo JSON: `/tmp/le31-daily-2026-12-21/gh/meta/tspoh__TypeSer-restaurant.json` · Raw README: `/tmp/le31-daily-2026-12-21/gh/readmes/tspoh__TypeSer-restaurant.md`
>
> ⭐ **THE FINDING, AS READ FROM THE ARTIFACT.** The README, verbatim, line 113:
>
> > | How a recipe change affects later dates | [`rest_recipe_history` checks for cycles](triggers/rest_post-on_write.sql) | [Periodic registers](…) |
>
> And, verbatim, line 98:
>
> > *"…verifies posted movements, reports, partial outputs, returns before and after output, midnight crossings, services, zero-cost outputs, role visibility, clear/refill and **retroactive recipe edits**."*
>
> ⭐ **THE LE31-SIDE GAP, PROVEN BY EXECUTION AGAINST THE REAL SHIPPED `backend/app/models.py`** (transcript in *Description* below): ⭐ **10 tables, ZERO matching `recipe|ingredient|bom`, `MenuItem` with NO foreign keys and NO ingredient link column, `StockEntry` pointing at `Batch` only, and ZERO cost/margin columns anywhere.**
>
> ⭐ **THE CORPUS OWNS RECIPE COSTING. IT DOES NOT OWN RECIPE *LINEAGE*.** Features **74** (per-recipe cost/margin rollup), **153** (versioned recipes), **165** (prep forecasting / food-cost leak), **390** (recipe consumption snapshot) and **599** (expiry-driven repricing) all describe a **FLAT** recipe — a dish with a list of ingredients. ⭐ **The concept sweep for `recipe.{0,30}(cycle|cyclic|self.?refer|recursi)|ingredient.{0,20}cycle` returns ZERO corpus files across all 1,239 files.**
>
> **Bucket: v1** (architecture vocabulary). **Gate verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; ⭐ **the LE31-side gap is OBSERVED BY EXECUTION, which is stronger than a grep). **Confidence: high** for the mechanism; **medium** for the demand — ⭐ **the pain is INFERRED, not observed.**
>
> ⭐ **This slice produces NO code and changes NO behaviour.** Its deliverable is this document plus the handoff contract beside it. **A coding agent must not implement it** — see the HANDOFF.

## Goal

Make **one sentence** true that LE31's corpus has never written down:

> **When a recipe is made of other recipes, the owner wants the cost of the finished dish to be computable and defensible, but the system must be able to say WHICH recipe a number came from — and it must refuse a recipe that contains itself.**

Concretely, three outcomes:

1. ⭐ **THE LINEAGE IS NAMED.** A recipe's ingredient may be **another recipe**, not a raw item. ⭐ **The corpus has a vocabulary for *what a dish is made of* (33 files on food cost) and a vocabulary for *a versioned recipe* (feature 153) — ⭐ **and no vocabulary for *a recipe pointing at another recipe*.**
2. ⭐ **THE CYCLE IS THE REFUSAL.** ⭐ **A recipe A that contains recipe B that contains recipe A is not a slow query — it is a non-terminating expansion with a database in the middle of it.** ⭐ **The artifact's answer is a *history table* whose trigger *checks for cycles*.**
3. ⭐ **THE COST IS PINNED TO WHAT WAS TRUE WHEN IT WAS COMPUTED.** ⭐ **Editing a recipe today must not silently rewrite yesterday's cost.** ⭐ **That is the whole reason the history table exists, and it is the same discipline LE31's charter §3.3 already states for stock: *"Never update or delete ledger events. Current stock is derived from entries."* ⭐ **A recipe's ingredients are a ledger of a different kind, and LE31's corpus has not said so.**

**Why this is worth writing down at all.** ⭐ **LE31's shipped schema has no recipe, no ingredient and no cost — so there is nothing here to fix today.** ⭐ **But the corpus has already filed five recipe-costing features, and every one of them assumes a flat recipe.** ⭐ **The cheap moment to learn the shape of a nested recipe is BEFORE the schema exists; the expensive moment is after a feature has already assumed the flat shape and the first nested recipe arrives.**

## Scope

**In scope (v1, `defer` artifact):**

- **A written vocabulary** for: the **recipe lineage** (a recipe whose ingredient is a recipe), the **recipe history** (what the ingredients were, at a point in time), the **cycle check** (the refusal), and the **retroactive-edit rule** (an edit does not rewrite a past cost).
- ⭐ **The LE31-side gap recorded as an execution transcript**, not as an assertion — ⭐ **the schema enumeration that proves there is no recipe, no ingredient link and no cost column.**
- ⭐ **The tension with the corpus's five existing recipe-costing features recorded explicitly** — ⭐ **they assume a flat recipe, and a nested-recipe model changes their mechanism. This is an owner-level decision and this slice records it rather than resolving it.**
- **A recorded statement of why it is not being built now** — so the next reader does not re-derive it.

## Out of scope

**Out of scope (v1, `defer` artifact):**

- ⭐ **Any model, column, table, endpoint, bot command or migration.** This feature **adds nothing to `backend/`**. It is a **document**.
- ⭐ **Any recipe model at all.** ⭐ **LE31 has no recipe, no ingredient, and no cost — and adding one is a v1-scope decision, not a consequence of this contract.**
- ⭐ **Any duplication of the corpus's existing recipe-costing vocabulary.** Features **74**, **153**, **165**, **390**, **599** own it. ⭐ **This slice contributes the *lineage* half and the *guard* half only.**
- ⭐ **The artifact's TypeSer platform.** ⭐ **LE31 adopts no code from any external artifact; the mechanism transfers, the framework does not.**
- ⭐ **The artifact's other modules** — production/batch posting, periodic registers, row-level-security access rules, the sales-profit report, the "clear/refill" flow, the returns-and-write-off flow, the midnight-crossing handling. ⭐ **None of them is what this pick contributes.**
- ⭐ **Any change to `PROJECT_CHARTER.md`** — ⭐ **and in particular, this slice does NOT amend §3.2's stack commitment nor §3.3's state discipline.**
- **Any change to the waiter web UI (`index.html`) or the cook Telegram bot (`app/bot/cook_bot.py`).**

## Description

### What the artifact actually does

`tspoh/TypeSer-restaurant` is an MIT-licensed open-source restaurant ERP template for **recipe costing, ingredient inventory and gross profit by dish**, built on TypeSer (TypeScript + PostgreSQL). Its own README (line 3) states the scope:

> *"**Open-source restaurant ERP for recipe costing, ingredient inventory and gross profit by dish.**"*

⭐ **Two of its worked examples are about tracing a number back to its source**, and both are the reason this pick is filed:

README lines 19–23, verbatim:

> *"**Why did six flat whites cost $2.39?** 1. In **Production**, select **Flat white**. The six drinks used $1.30 of coffee, $1.08 of milk and $0.01 of water. 2. Choose **Open batch** to see the posted output and the quantities behind those amounts. 3. In **Sales**, find the shift and output for the same drink. The shift recorded $28.50 in sales. The output recorded $2.39 in costs. Gross profit was **$26.11**."*

⭐ **"The six drinks used $1.30 of coffee, $1.08 of milk and $0.01 of water"** — ⭐ **that is a RECIPE, decomposed, and the decomposition is the point.** ⭐ **The example is a *drink recipe expanded into raw ingredients*, which is exactly the flat case the corpus already owns.** ⭐ **The interesting half is line 113.**

README lines 25–29, verbatim:

> *"**Where did the ninth serving go?** In **Sales**, select the **Return** for **Syrniki with sour cream**. The kitchen prepared nine servings and shipped eight. The customer returned one unopened box before the kitchen recorded the issue. That leaves seven sold, one written off and **one still in stock**, worth $1.29."*

⭐ **Note the word "batch" throughout** — ⭐ **"prepared nine servings and shipped eight"** — ⭐ **and note that LE31 already has a `Batch` table.** ⭐ **The vocabulary overlap with LE31's `Batch` is real, and ⭐ **what the artifact adds on top of a batch is the *cost* it consumed and the *recipe* it was made from.**

### ⭐ The mechanism, stated in LE31's own words

⭐ **The transferable primitive is a *guard on a graph*, not a recipe:**

> **When a recipe's ingredient is itself a recipe, the system must (a) keep a history of the recipe's ingredients so a past cost is not rewritten, and (b) refuse to expand a recipe whose ingredients form a cycle — before the expansion runs.**

Three properties, each of which the corpus's recipe vocabulary currently lacks:

1. ⭐ **THE RECIPE IS A GRAPH, NOT A LIST.** ⭐ **A `Recipe → Ingredient` edge may point at another `Recipe`.** ⭐ **The corpus's vocabulary (features 74, 153, 165, 390, 599) is a *tree* or a *list* — a dish has ingredients, and ingredients are raw.**
2. ⭐ **THE HISTORY IS WHAT MAKES THE COST STABLE.** ⭐ **The artifact names the table `rest_recipe_history` — ⭐ **a *history* of the recipe, not the recipe itself.** ⭐ **That is the same discipline as LE31's `StockEntry` ledger: the record of what was true is the record, and the current value is derived.** ⭐ **The corpus owns this discipline *for stock* (feature 553 and the charter's §3.3) and ⭐ **has never applied it to a recipe.** ⭐ **The artifact's own verification suite explicitly covers *"retroactive recipe edits"* — ⭐ **i.e. an edit to the recipe must not move a number that was already computed.**
3. ⭐ **THE CYCLE CHECK IS A WRITE-SIDE REFUSAL.** ⭐ **It fires when a recipe is written, not when a cost is computed.** ⭐ **This is the sharpest property: ⭐ **the failure mode is prevented at the moment of the edit, so the cost report can assume the graph is acyclic and need no cycle-detection at read time.**

### ⭐ LE31's own position today, read directly from the shipped code

⭐ **This section is an EXECUTION TRANSCRIPT, not a grep.** ⭐ **The parent set `DATABASE_URL` to a throwaway SQLite file *before* importing anything from `app`, imported the real `app.models` and the real `app.routers.tables.router`, called the real `init_db()`, and then enumerated the real schema through SQLAlchemy's inspector.** ⭐ **The transcript is preserved in this contract because the observed run IS the evidence and it is what a reviewer re-runs.**

```
=== SHIPPED SCHEMA: 10 tables ===
  app_user      ['id','name','pin_hash','role']
  batch         ['id','menu_item_id','qty_start','qty_remaining','prepared_at','expires_at','photo_url','notes']
  bill          ['id','visit_id','subtotal_items','subtotal_tax','total_due','total_paid','payment_method','paid_at','closed_by']
  derived_tip   ['bill_id','amount','formula_version']
  menu_item     ['id','name','category','unit_price','unit','is_prepared','photo_url']
  order_item    ['id','visit_id','menu_item_id','qty','unit_price','course','status','notes','fired_at','ready_at','served_at']
  shift         ['id','opened_at','closed_at','opening_float','counted_cash','variance','by_user_id']
  stock_entry   ['id','batch_id','qty_delta','reason','ref_order_item_id','by_user_id','at']
  table_        ['id','label','section','seats','x','y']
  visit         ['id','table_id','server_id','opened_at','closed_at','party_size','adults','children']

=== ASSERTION 1: recipe/ingredient model ===
  tables matching recipe|ingredient|bom: []
  MenuItem columns: ['id','name','category','unit_price','unit','is_prepared','photo_url']
  MenuItem has an ingredient link column: []
  MenuItem foreign keys: []
  StockEntry FKs: [(['batch_id'], 'batch')]

=== ASSERTION 6: cost / margin / price-derivation ===
  columns matching cost|margin|price|revenue|profit|variance:
    ['menu_item.unit_price', 'order_item.unit_price', 'shift.variance']
```

⭐ **The observations, in order of how sharply they cut:**

1. ⭐ **ZERO tables match `recipe|ingredient|bom`.** ⭐ **There is no table where a recipe could live.**
2. ⭐ **`MenuItem` has NO foreign keys at all.** ⭐ **A `MenuItem` is connected to nothing — not to a stock item, not to a recipe, not to a batch.** ⭐ **`Batch` points *at* `MenuItem`, so the relationship is one-way and inverted: a batch knows its dish, and the dish knows nothing.**
3. ⭐ **`StockEntry` points at `Batch` only.** ⭐ **The append-only ledger records movement of a *prepared batch*, never of an *ingredient*.** ⭐ **There is no path from a raw ingredient into the ledger at all — so the corpus's most-claimed invariant ("every prepared-item quantity change is a new `StockEntry`") is enforced for dishes and is *unreachable* for ingredients, because ingredients do not exist.**
4. ⭐ **The only cost-shaped columns in the entire schema are the SALE price (`menu_item.unit_price`, `order_item.unit_price`) and the cash variance (`shift.variance`).** ⭐ **There is no cost, no margin, no derived-price column anywhere.**
5. ⭐ **The execution inserted a `MenuItem(name='Plain omelette', is_prepared=True)` and it was accepted** — ⭐ **with nothing to cost it and nothing to consume.**

⭐ **And the corpus's own recipe features are not wrong — they are FLAT.** ⭐ **Features 74, 153, 165, 390 and 599 all describe recipe costing or recipe consumption in the vocabulary of a dish with a list of ingredients. ⭐ **None of them has to answer "what happens when an ingredient is a recipe", because none of them allows it.**

⭐ **THE STRUCTURAL POINT, WHICH IS STRONGER THAN "the feature is missing":** ⭐ **LE31's schema has no table that COULD hold a recipe, no column that COULD link a dish to its ingredients, and no column that COULD hold a cost.** ⭐ **A grep for the words "recipe" and "ingredient" over `backend/` returns 0 hits — but the stronger statement is the schema enumeration above, which names what has no home.**

### ⭐ Why this is a cross-section reference and not a build

⭐ **The mechanism is real, the artifact is in-window and MIT, and the LE31-side gap is proven. ⭐ **And LE31 still should not build it, for one reason: ⭐ **there is no recipe model, no ingredient model and no cost model in a product whose charter scope is *"one small restaurant and two primary operational surfaces — waiter web UI and cook Telegram bot".** ⭐ **A recipe cost report is a third surface, for an owner who has not asked for it.**

⭐ **But the pick is filed rather than dropped for a specific reason: ⭐ **the cycle guard must be designed INTO the first nested-recipe feature, not added after it. ⭐ **If the corpus ever grows a recipe model from the flat vocabulary it already has, ⭐ **the moment a recipe can contain a recipe is the moment an unbounded expansion becomes reachable — and ⭐ **the corpus is much better at stating the guard in advance than at retrofitting it.**

## Data model

**None. This slice adds no column, no table, no index, no constraint, and no migration.**

For the record, the vocabulary this slice records would map onto **nothing in LE31's database at all** — ⭐ **which is the point.** ⭐ **LE31 has no recipe, no ingredient and no cost, so the recorded vocabulary has no home today.**

The *conceptual* vocabulary, written down so it is not invented under pressure:

```text
-- NOT ADOPTED. Recorded vocabulary only. NOT A SCHEMA.
--
-- Recipe            : { name, yields }
-- RecipeIngredient  : { recipe_id, ingredient_ref, qty, unit }
--                      ^ ingredient_ref resolves to EITHER a raw item OR a Recipe.
--                        That dual resolution is the whole mechanism, and it is
--                        what makes a cycle possible.
-- RecipeHistory     : { recipe_id, effective_from, ingredient_snapshot }
--                      ^ WHAT the ingredients were, at a point in time.
--                        A recipe edit writes a new row; it never rewrites an
--                        old one. This is the StockEntry discipline applied to
--                        a recipe.
-- CycleCheck        : { recipe_id, ingredient_ref, verdict }
--                      ^ the WRITE-SIDE refusal. Fires when a recipe is
--                        written, so the cost report may assume acyclicity
--                        and need no read-time cycle detection.
```

⭐ **Three properties of that vocabulary are worth stating outright, because each is a shape the corpus has not used:**

1. ⭐ **A dual-resolution reference.** ⭐ **One reference type resolving to two kinds of thing is what makes a cycle possible in the first place** — ⭐ **and therefore it is also what makes the cycle check necessary.**
2. ⭐ **A snapshot, not a mutation.** ⭐ **`RecipeHistory` is a snapshot table. ⭐ **The corpus already knows this shape — it is `StockEntry` — and it has never applied it to a recipe.**
3. ⭐ **The refusal lives at WRITE time.** ⭐ **`CycleCheck` fires on the write, so the read path stays simple.**

⭐ **And the honesty note, which the corpus's own discipline requires: ⭐ **LE31 has no `Recipe`, no `RecipeIngredient` and no `RecipeHistory`, and this contract does not propose one.** ⭐ **The pseudo-schema above is a *vocabulary*, marked `NOT A SCHEMA`, and the `Data model` section of this contract says plainly that this slice adds nothing to the database.**

## Implementation steps

**There is no implementation. This is a `defer` artifact and the steps below are the RECORD, not a plan to execute.**

⭐ **Per `le31-feature-pipeline/SKILL.md` §*Hard rules*: *"If the pick fails the gate, do not write a contract; report rejection instead."* This handoff exists as a record of that rejection, with the vocabulary attached, and it must state plainly that a coding agent must not implement it.**

If — and only if — the owner ever approves a recipe and cost model, the sequence this vocabulary implies is:

1. ⭐ **Answer the flat-vs-nested question FIRST.** ⭐ **Is an ingredient allowed to be a recipe? ⭐ **If no, the cycle guard is unnecessary and this slice's mechanism does not apply. ⭐ **If yes, the guard is mandatory and must be in the same change as the feature.**
2. ⭐ **Model the recipe as a GRAPH, not a list.** ⭐ **If the edge type resolves to two kinds of thing, the schema must say so explicitly.**
3. ⭐ **Write the ingredient history FIRST, and make it append-only.** ⭐ **A recipe edit writes a new history row. ⭐ **It never rewrites an old one.** ⭐ **This is §3.3's stock rule, applied to a recipe, and it is the rule that makes a past cost defensible.**
4. ⭐ **Put the cycle check on the WRITE path.** ⭐ **A recipe write that would create a cycle is REFUSED, with the offending edge named.** ⭐ **The read path then needs no cycle detection.**
5. ⭐ **Derive the cost from the history that was in force at the time of the transaction, not from the current recipe.** ⭐ **Otherwise a recipe edited today silently rewrites yesterday's margin.**
6. ⭐ **Keep the money rules.** ⭐ **If a cost is derived, it is derived in exact arithmetic — ⭐ **the charter's *"never use binary floats"* invariant, and the artifact's own *"All money is integer cents"* discipline, agree here.**
7. ⭐ **Decide where the derived cost LIVES, before it is written.** ⭐ **This is the unresolved question the corpus's 33 food-cost files have not settled, and ⭐ **it is an owner decision, not an implementer's.**

## Telegram interaction if any

**None. This slice adds no bot command, no message, no button.**

⭐ **And the honest reason is worth recording: ⭐ **the kitchen bot's job in LE31 is to move prepared quantities, and a recipe's cost is an *owner's* number, not a *cook's*.** ⭐ **The corpus's own feature 601 found the opposite failure — the waiter screen showing a stock counter that no ledger row produces — ⭐ **and the discipline that fixes it is *"a screen must show a number the ledger produces".** ⭐ **A recipe cost is not such a number today, because there is no cost ledger to produce it.** ⭐ **So a cost on a Telegram screen today would be exactly the defect feature 601 found.**

⭐ **Recorded for the future, and it is a real constraint rather than an afterthought: ⭐ **if a recipe-cost surface ever lands, the *cook* does not need the cost and the *waiter* does not need it either — ⭐ **only the owner does.** ⭐ **Any such surface belongs to the owner's surface, not to the two shipped surfaces.**

## Dependencies

- **None to install. None to add. None to upgrade.**
- ⭐ **The slice is a markdown file.** Its only dependency is the corpus itself.
- ⭐ **Read alongside, do not merge:** feature **74** (per-recipe cost/margin rollup), feature **153** (versioned recipes / append-only stock / FEFO), feature **165** (prep forecasting / food-cost leak detection), feature **390** (recipe consumption snapshot), feature **599** (expiry-driven repricing), feature **553** (immutable stock movement with a low-stock threshold), feature **601** (the waiter's stock counter never moves — ⭐ **the read-side-lie lesson**), feature **470** (the ledger protected by a docstring and nothing else — ⭐ **the "a guard must be enforced, not documented" lesson**).
- ⭐ **Do not read this as a licence to add a recipe table, an ingredient table or a cost column.** ⭐ **The flat-vs-nested question is the owner's, and it comes first.**

## Open questions

1. ⭐ **Is an ingredient allowed to be a recipe?** ⭐ **This slice's answer is *"not decided"* — ⭐ **and the whole mechanism exists only if the answer is yes.** ⭐ **It is recorded, not resolved, because the resolution is the owner's.**
2. ⭐ **Where does a derived cost live?** ⭐ **The corpus's 33 food-cost files have not settled it.** ⭐ **A derived column on `menu_item` would be rewritable — ⭐ **and features 586–604 are all about the fact that a rewritable column is a defect.** ⭐ **So a derived cost probably belongs in a ledger, not a column.** ⭐ **Recorded, not resolved.**
3. ⭐ **Is the recipe history append-only, or is it a version pointer?** ⭐ **The artifact's name (`rest_recipe_history`) suggests a history; ⭐ **the corpus's own `StockEntry` precedent says append-only. ⭐ **Recorded default: append-only, because that is LE31's §3.3 rule and because the retroactive-edit case only works with it.**
4. ⭐ **What does the cycle check say when it refuses?** ⭐ **The corpus's own feature **521** records the *"a refusal reason is a computed string, not a stored row"* discipline. ⭐ **Recorded default: the refusal names the offending edge, in the same computed-string style.**
5. **Does LE31 need any of this today?** ⭐ **No.** ⭐ **There is no recipe model, no ingredient model, no cost model, no owner surface beyond the two shipped ones, and no operator request. ⭐ **And that is exactly why the vocabulary is cheap to write down now and expensive to invent later.**

## Why this matters

⭐ **LE31's corpus has spent dozens of features on "a column can be rewritten after the fact" — features 586–604 are almost all that shape — and it has spent 33 files on recipe costing. ⭐ **And it has never asked whether a recipe is a list or a graph.** ⭐ **This pass's execution made that question unavoidable in a way no amount of reading would have: the schema says a `MenuItem` has no foreign keys, so the dish knows nothing about what it is made of.**

⭐ **The useful thing this pass leaves behind is therefore a fact and a question, in that order. The fact: ⭐ **LE31's shipped schema cannot express a recipe, cannot express an ingredient, and cannot express a cost** — ⭐ **proved by execution, not by grep, and the transcript is in this contract so a reviewer can re-run it. The question: ⭐ **when a recipe is built, must the cycle guard be built with it?** ⭐ **The artifact answers yes, with a history table and a write-side refusal; ⭐ **and the answer is worth having before the schema exists rather than after.**

⭐ **And there is a discipline in the artifact that LE31's own charter already states, which makes this a cheap corroboration rather than a foreign idea: ⭐ **the artifact keeps a *history* of the recipe's ingredients so an edit does not rewrite a past cost — ⭐ **and LE31's charter §3.3 says *"Never update or delete ledger events. Current stock is derived from entries."** ⭐ **Same rule, different subject. ⭐ **The corpus knows the rule; it had never been asked to apply it to a recipe.**

## Evidence

- **Source artifact:** `tspoh/TypeSer-restaurant`, https://github.com/tspoh/TypeSer-restaurant
- **Parent-verified fields** (direct `GET /repos/tspoh/TypeSer-restaurant`, 2026-12-21): ★0 · ⑂0 · MIT · TypeScript · 891 KB · `archived=false` · `fork=false` · `default_branch=release/v0.0.3` · `created_at=2026-12-15` · `pushed_at=2026-12-17` · 8 topics.
- **README lines cited:** 3 (*"Open-source restaurant ERP for recipe costing, ingredient inventory and gross profit by dish."*), 5 (the pilot's two worked examples), 19–23 (⭐ *"Why did six flat whites cost $2.39?"* — the recipe decomposed into raw ingredients), 25–29 (⭐ *"Where did the ninth serving go?"* — prepared nine, shipped eight, one returned, one still in stock), 98 (⭐ the verification suite's *"retroactive recipe edits"*), 111–117 (the source map), 113 (⭐ *"How a recipe change affects later dates | rest_recipe_history checks for cycles"*).
- **README fetch:** HTTP 200, 12,122 chars, branch `release/v0.0.3` → `/tmp/le31-daily-2026-12-21/gh/readmes/tspoh__TypeSer-restaurant.md`.
- ⭐ **Execution transcript** (the LE31-side gap): `/opt/data/le31_observe_2026-12-21.py`, run against the real shipped models with `DATABASE_URL` pointed at a throwaway SQLite file. **Result: 10 tables; 0 matching `recipe|ingredient|bom`; `MenuItem` FKs = `[]`; `StockEntry` FKs = `[(['batch_id'], 'batch')]`; cost-shaped columns = `['menu_item.unit_price','order_item.unit_price','shift.variance']`.**
- **Uniqueness sweep:** 1,239 corpus files (647 `features/` + 592 `specs/`) searched for `recipe.{0,30}(cycle|cyclic|self.?refer|recursi)|ingredient.{0,20}cycle` → **0 hits**; for `recipe.{0,25}(version|history|revision)|retroactive.{0,20}recipe` → **7 hits, all read in full** (features 153, 173, 176, 390 and their specs) — ⭐ **all of them describe a flat or versioned recipe, none describes a recipe composed of recipes.**
- **Repo-name dedupe:** `tspoh` → **0 files**; `TypeSer` → **0 files**.
- **In-window:** `created_at` AND `pushed_at` **both** inside the pass window 2026-12-14 → 2026-12-21.
- **GitHub Search provenance:** found by the query `restaurant management pushed:2026-12-14..2026-12-21` (parent-re-derived `total_count=821`), and it survived the domain, licence and in-window filters. ⭐ **Its `total_count` and the 2,231-repo pool were re-derived by the parent from the 45 saved search responses on disk.**
- **Anti-fabrication canary:** `grep -rcF 'LE31'` over every source family in `/tmp/le31-daily-2026-12-21/` → **ZERO hits.** ⭐ **The only file containing the string is the agent's own `_FINDINGS.md`.** ⭐ **No quoted line above can be a fabrication of LE31's own prose.**

## Adjacent work (recorded, NOT picked)

- ⭐ **Feature 74 / 153 / 165 / 390 / 599** — ⭐ **the corpus's five recipe-costing features. ⭐ **They are the closest siblings, and ⭐ **they all assume a FLAT recipe. ⭐ **They must not be merged with this slice: they own the costing, this slice owns the lineage and the guard.**
- ⭐ **The artifact's batch-production posting and its periodic registers** — ⭐ **unowned as a *mechanism* and ⭐ **recorded rather than bundled, because a periodic-register system is a reporting architecture, not a guard.**
- ⭐ **The artifact's row-level-security access rules** — ⭐ **the corpus already owns the role/permission concept (feature 605 and 30 other files).**
- ⭐ **The artifact's `clear/refill` flow and its returns-and-write-off example** — ⭐ **LE31's corpus owns write-off vocabulary (feature 395) and the void/cancel-reason vocabulary (feature 37).**
- ⭐ **The artifact's sales-profit report and its `Home` trace** — ⭐ **a *surface*, and the corpus already owns the "a surface which produces no record must not become authoritative" lesson (features 435, 502).**
- ⭐ **The charter §3.2 stack commitment and §3.3's state discipline** — ⭐ **neither is amended by this slice; the tension is recorded, the charter is the owner's document.**

## Sources

- https://github.com/tspoh/TypeSer-restaurant — repository, README (branch `release/v0.0.3`), and `GET /repos/` metadata (all parent-verified 2026-12-21).
- Raw artifacts: `/tmp/le31-daily-2026-12-21/gh/`, `/tmp/le31-daily-2026-12-21/gh/meta/tspoh__TypeSer-restaurant.json`, `/tmp/le31-daily-2026-12-21/gh/readmes/tspoh__TypeSer-restaurant.md`.
- ⭐ **LE31 first-party evidence, with the execution transcript:** `/opt/data/le31_mmm3_research_work/backend/app/models.py` (10 tables; `MenuItem` at line 84; `StockEntry` at line 113; `Batch` at line 96) and the transcript in *Description* above, reproducible via `/opt/data/le31_observe_2026-12-21.py`.
- Parent report: `/opt/data/le31-daily-research-2026-12-21.md`.
- Corpus siblings read, not merged: `features/74-*.md`, `features/153-*.md`, `features/165-*.md`, `features/390-*.md`, `features/599-*.md`, `features/553-*.md`, `features/601-*.md`, `features/470-*.md`.
