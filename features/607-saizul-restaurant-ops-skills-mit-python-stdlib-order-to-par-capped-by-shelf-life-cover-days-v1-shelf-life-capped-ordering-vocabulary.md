# Feature 607 — `saizul/restaurant-ops-skills`: a par level says how much to HAVE, not how much to BUY — the order quantity is **capped by shelf life**, and the cap is visible as a "cover (days)" number

> **Slug:** `saizul-restaurant-ops-skills-mit-python-stdlib-order-to-par-capped-by-shelf-life-cover-days-v1-shelf-life-capped-ordering-vocabulary`  ·  **HANDOFF:** `specs/607-saizul-restaurant-ops-skills-mit-python-stdlib-order-to-par-capped-by-shelf-life-cover-days-v1-shelf-life-capped-ordering-vocabulary-HANDOFF.md`
>
> **Pick B of Daily Research 2026-12-21.** **EXTERNAL CROSS-SECTION REFERENCE — LE31 adopts no code.**
>
> **Source artifact:** `saizul/restaurant-ops-skills` — https://github.com/saizul/restaurant-ops-skills
> **MIT** ✓ §3.2 STRICTLY-COMPATIBLE · **★0 / ⑂0** · ⭐ **Python, standard library only** ✓ ON-STACK (Python; ⭐ **but it is a set of offline *skills*, not a web service — so the language matches and the architecture does not**) · **57 KB** · `archived=false` · `fork=false` · `default_branch=main`
> `created_at` **2026-12-19** AND `pushed_at` **2026-12-20** — ⭐ **IN-WINDOW BY BOTH FIELDS** (a 2-day-old repo; window 2026-12-14 → 2026-12-21)
> Topics (verbatim, 8): `agent-skills, bangla, claude-code, claude-skills, codex, food-cost, food-safety, haccp`
> All fields parent-verified by **direct `GET /repos/`** on 2026-12-21 — **not** from search-result numbers.
> Raw repo JSON: `/tmp/le31-daily-2026-12-21/gh/meta/saizul__restaurant-ops-skills.json` · Raw README: `/tmp/le31-daily-2026-12-21/gh/readmes/saizul__restaurant-ops-skills.md`
>
> ⭐ **THE FINDING, AS READ FROM THE ARTIFACT.** The README, verbatim, line 25:
>
> > | [stock-par-ordering](skills/stock-par-ordering/SKILL.md) | **Order to par rounded to packs, perishables capped by shelf life and daily use, urgent items, per-supplier totals and an order CSV** | "Here is tonight's count: what do we order?" |
>
> And the artifact's own worked output, verbatim, README lines 75–83:
>
> ```
> | Item | On hand | Par | Order | Cover (days) | Cost | Status | Notes |
> | Beef | 14 | 25 | 1 x 5 kg | 2.8 | 3900 | order | capped from 3 to 1 pack(s): shelf life 4 days at 5/day
> | Chicken (whole) | 6 | 30 | 2 x 10 kg | 0.7 | 6400 | urgent | capped from 3 to 2 pack(s): shelf life 3 days at 9/day; only 0.7 day(s) of stock
> ```
>
> ⭐ **THE CORPUS OWNS THE PAR LEVEL. IT DOES NOT OWN THE CAP.** Features **16** (`supplier-orders`), **512** and **553** own par level. ⭐ **The concept sweep for `par level|order to par` returns exactly 3 files; ⭐ **the sweep for `shelf life` returns exactly ONE — feature **153** — ⭐ **and that file is about *versioned recipes*, not about capping a purchase quantity.**
>
> **Bucket: v1** (architecture vocabulary). **Gate verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism and its worked output are read verbatim from the in-window README, including the artifact's own figures). **Confidence: high** for the mechanism; ⭐ **medium** for the demand — the pain is **inferred**, not observed.
>
> ⭐ **This slice produces NO code and changes NO behaviour.** Its deliverable is this document plus the handoff contract beside it. **A coding agent must not implement it** — see the HANDOFF.

## Goal

Make **one sentence** true that LE31's corpus has never written down:

> **When the owner orders ingredients, the owner wants to buy what the kitchen will actually use, but the order must not buy stock that expires in the walk-in — so the order quantity is a SECOND number, capped by shelf life, and the reason for the cap is visible.**

Concretely, three outcomes:

1. ⭐ **THE PAR LEVEL AND THE ORDER QUANTITY ARE NAMED AS TWO DIFFERENT NUMBERS.** ⭐ **`par − on_hand` is the *raw* requirement. ⭐ **The *order* is that requirement, capped.** ⭐ **The corpus has a vocabulary for the first and none for the second.**
2. ⭐ **THE CAP IS DERIVED, NOT SET.** ⭐ **It comes from two other numbers the owner already has — `shelf_life` and `daily_use` — and ⭐ **it can change the order WITHOUT the owner changing the par.** ⭐ **That is the whole mechanism, and it is a *derivation the owner reads*.**
3. ⭐ **THE CAP IS VISIBLE AS A NUMBER.** ⭐ **The artifact's table has a **"Cover (days)"** column, and ⭐ **a `Notes` column that says exactly what the cap did: *"capped from 3 to 1 pack(s): shelf life 4 days at 5/day".** ⭐ **The owner sees the raw requirement, the actual order, the cover, and the reason — all on one line.**

**Why this is worth writing down at all.** ⭐ **The corpus's par-level features (16, 512, 553) all treat the par level as the order quantity.** ⭐ **That is a reasonable simplification when everything is non-perishable. ⭐ **For a perishable it is the wrong number, and ⭐ **the wrong number is not a small error — it is money spent on stock that expires.**

⭐ **And the discipline the artifact states about itself is worth recording verbatim, because it is LE31's own §3.3 posture applied to a vendor-like tool** (README lines 10–12):

> *"Every number comes from your own sheets; **the skills never invent prices, benchmarks or rules**, and nothing is ordered, published or posted without you."*

## Scope

**In scope (v1, `defer` artifact):**

- **A written vocabulary** for: the **raw requirement** (`par − on_hand`), the **order quantity** (the capped number), the **cover in days**, the **shelf-life cap** (`shelf_life × daily_use`), the **pack rounding**, and the **urgent status**.
- **The failure mode each mechanism exists to prevent**, recorded and mapped onto LE31's own surfaces.
- ⭐ **The recorded statement of why it is not being built now** — so the next reader does not re-derive it.
- ⭐ **The recorded observation that this mechanism appears in TWO of today's three candidates** (this artifact's `stock-par-ordering` and its `staff-rota-check`), ⭐ **which is corroboration of the *shape* of the finding — a number that is simultaneously capped and flagged.**

## Out of scope

**Out of scope (v1, `defer` artifact):**

- ⭐ **Any model, column, table, endpoint, bot command or migration.** This feature **adds nothing to `backend/`**. It is a **document**.
- ⭐ **Any duplication of the corpus's par-level vocabulary.** Features **16**, **512**, **553** own par level, low-stock thresholds and supplier orders. ⭐ **This slice contributes the CAP, not the par level.**
- ⭐ **Any purchasing workflow, approval flow, or supplier-management design.** ⭐ **The artifact deliberately does none of these** — *"It prepares orders, checks and drafts. The manager sends orders and posts replies."* ⭐ **LE31's supplier-order feature is feature 16.**
- ⭐ **The artifact's other four skills** — `recipe-costing`, `menu-engineering`, `food-safety-temperature-logs`, `guest-review-replies`. ⭐ **The corpus owns recipe costing (33 files) and menu engineering (9 files: features 19, 68, 74, 290 and others) — ⭐ **the food-safety and review-replies skills are unowned but are ⭐ **not what this pick contributes, and are recorded rather than bundled.**
- ⭐ **The artifact's Bangla/English bilingual output and its Bangladesh-specific VAT-on-menu-prices framing.** ⭐ **LE31's charter fixes `Europe/Paris` and EUR; a market-specific tax model does not transfer.**
- ⭐ **Any adoption of the artifact's `Claude Code` / `Codex` agent-skill packaging.** ⭐ **LE31 ships a Telegram bot and a web UI, not an agent-skill pack.**
- ⭐ **Any change to `PROJECT_CHARTER.md`.**
- **Any change to the waiter web UI (`index.html`) or the cook Telegram bot (`app/bot/cook_bot.py`).**

## Description

### What the artifact actually does

`saizul/restaurant-ops-skills` is a set of **agent skills** — offline, deterministic Python scripts — that help run the daily operations of a restaurant, cafe or cloud kitchen. Its README (line 7) states the scope, verbatim:

> *"**Agent Skills that help Claude Code and Codex run the daily operations of a restaurant, cafe or cloud kitchen: what each plate really costs, which dishes earn their place, what to order tonight, a rota that covers Friday night, temperature logs that pass inspection and calm replies to reviews, in Bangla and English.**"*

⭐ **And the properties it claims for itself, verbatim (line 14–17):**

> *"**Deterministic helpers.** Five standard-library-only Python scripts with text or JSON output and CI-friendly exit codes. **Bilingual.** … **Private.** Scripts are offline and read only the files you name. **Tested.** 30+ unit tests on Python 3.10-3.13 in CI, plus a validator for the skill format and the plugin manifests."*

⭐ **"Standard-library-only Python" + "CI-friendly exit codes" + "read only the files you name"** ⭐ **is precisely LE31's posture on money, on determinism and on data minimisation — ⭐ **and it is worth recording that an independent small project converged on the same three constraints.**

### ⭐ The mechanism, stated in LE31's own words

⭐ **The transferable primitive is a *cap on a derived quantity*, with the cap's reason attached:**

> **A par level says how much stock should be ON HAND. It does not say how much to BUY. The buy quantity is the raw requirement capped by what will actually be consumed before the stock expires — and when the cap binds, the owner must be able to see both the number they asked for and the number they got, and why.**

Three properties, each of which the corpus's par-level vocabulary currently lacks:

1. ⭐ **THE ORDER IS A DERIVATION, NOT A SUBTRACTION.** ⭐ **The artifact's own output shows it: `On hand 14, Par 25` gives a raw gap of 11 — ⭐ **and the order is `1 x 5 kg`, because the shelf-life cap reduced it from 3 packs to 1.** ⭐ **The corpus's par-level features do not have a place to put that second derivation.**
2. ⭐ **THE CAP HAS A REASON AND THE REASON IS SHOWN.** ⭐ *"capped from 3 to 1 pack(s): shelf life 4 days at 5/day"* — ⭐ **this single string names the raw order (3 packs), the actual order (1 pack), the shelf life (4 days) and the daily use (5/day).** ⭐ **That is the corpus's own feature **521** discipline — *"a refusal reason is a computed string, not a stored row"* — applied to a *purchase quantity*.**
3. ⭐ **THE COVER IS A FIRST-CLASS OUTPUT, NOT A DERIVED DETAIL.** ⭐ **The **"Cover (days)"** column is computed per item, and ⭐ **it drives a SECOND, different status: `urgent` on the Chicken row, with *"only 0.7 day(s) of stock"*.** ⭐ **The corpus has no vocabulary for a number that is simultaneously capped and urgent — ⭐ **because "capped" and "urgent" pull in opposite directions and a single status field cannot hold both.**

### ⭐ LE31's own position today, read directly from the shipped code

⭐ **The schema enumeration (execution transcript, reproduced in full in feature 606 and re-runnable via `/opt/data/le31_observe_2026-12-21.py`) shows:**

```
  batch        ['id','menu_item_id','qty_start','qty_remaining','prepared_at','expires_at','photo_url','notes']
  stock_entry  ['id','batch_id','qty_delta','reason','ref_order_item_id','by_user_id','at']
```

⭐ **The observations that bear on this pick, in order:**

1. ⭐ **`batch` HAS an `expires_at`.** ⭐ **So LE31 already stores a shelf-life-ish date — ⭐ **on a *prepared batch*, which is a dish, ⭐ **and there is no ingredient model that could carry a shelf life of its own.**
2. ⭐ **`stock_entry` HAS a `reason`, and the enum's members are `['initial','sale','waste','restock','sold_out']`.** ⭐ **`restock` is there — ⭐ **so the ledger can record a restock, ⭐ **but nothing computes one.**
3. ⭐ **There is no table for on-hand quantity of a raw ingredient, no supplier, no purchase order, and no par level.** ⭐ **LE31's stock model is: a dish is prepared into a `Batch` with a `qty_start` and a `qty_remaining`, and the ledger records movements of that batch.**
4. ⭐ **Consequently `par − on_hand` is not computable today for any ingredient, ⭐ **because there is no ingredient and no on-hand figure for one.**

⭐ **The honest framing: LE31's stock model is a *prepared-dish* model, and this pick's mechanism is an *ingredient* model. ⭐ **The two are different models, and the corpus must not pretend the ingredient model is a small extension of the batch model — ⭐ **it is a second model, with a second on-hand quantity, a second ledger, and a second cost.**

⭐ **And the structural statement, which is stronger than "the feature is missing": ⭐ **there is no table in LE31's schema that could hold a supplier, a par level, a shelf life, or a purchase order.** ⭐ **The `stock_entry.reason` enum has a `restock` member pointing at a quantity that has no upstream rule.**

## Data model

**None. This slice adds no column, no table, no index, no constraint, and no migration.**

For the record, the vocabulary this slice records would map onto **nothing in LE31's database at all** — ⭐ **which is the point.** ⭐ **The vocabulary is *conceptual*, and the pseudo-schema below is marked `NOT A SCHEMA` for exactly that reason.**

```text
-- NOT ADOPTED. Recorded vocabulary only. NOT A SCHEMA.
--
-- OnHand        : { item, qty, measured_at }
-- ParLevel      : { item, par_qty }              -- what SHOULD be on hand.
--                                                 -- The corpus owns this (feat 16/512/553).
-- RawRequirement: par_qty - on_hand_qty          -- the gap. NOT the order.
-- ShelfLife     : { item, days }                 -- how long the item keeps.
-- DailyUse      : { item, qty_per_day }          -- how fast it is consumed.
-- OrderQuantity : min(RawRequirement,
--                     ShelfLife * DailyUse,       -- THE CAP
--                     raw_requirement_rounded_to_packs)
-- Cover         : on_hand_qty / DailyUse         -- days of cover. FIRST-CLASS OUTPUT.
-- CapReason     : computed string, e.g.
--                 "capped from 3 to 1 pack(s): shelf life 4 days at 5/day"
-- Status        : order | urgent                 -- urgent when Cover is low,
--                                                 -- WHICH CAN COEXIST WITH A CAP.
```

⭐ **Two properties of that vocabulary are worth stating outright:**

1. ⭐ **`OrderQuantity` is a MINIMUM over two rules, and the cap is one of them.** ⭐ **The cap is not a separate field — ⭐ **it is the second term of the minimum, ⭐ **which is why the corpus's single-number model cannot express it.**
2. ⭐ **`CapReason` is a computed string, not a stored row.** ⭐ **⭐ **This is the corpus's own feature **521** discipline, reused verbatim** — ⭐ **and the artifact's `Notes` column is exactly such a string.** ⭐ **Note the shape: ⭐ **the reason names the raw order, the actual order, and both inputs — ⭐ **so a reader does not have to re-derive the cap to understand it.**

⭐ **And the honesty note: ⭐ **LE31 has no `OnHand`, no `ParLevel`, no `ShelfLife`, no `DailyUse` and no `OrderQuantity`, and this contract proposes none of them.** ⭐ **The mechanism as recorded is a *derivation*, and the derivations it names have no inputs in LE31's schema today.**

## Implementation steps

**There is no implementation. This is a `defer` artifact and the steps below are the RECORD, not a plan to execute.**

⭐ **Per `le31-feature-pipeline/SKILL.md` §*Hard rules*: *"If the pick fails the gate, do not write a contract; report rejection instead."* This handoff exists as a record of that rejection, with the vocabulary attached, and it must state plainly that a coding agent must not implement it.**

If — and only if — the owner ever approves an ingredient and purchasing model, the sequence this vocabulary implies is:

1. ⭐ **Decide whether LE31 has an INGREDIENT model at all.** ⭐ **Today it does not. ⭐ **Everything below depends on that answer, and ⭐ **the answer is the owner's.**
2. ⭐ **Separate the PAR LEVEL from the ORDER QUANTITY in the data model from the start.** ⭐ **A single "target quantity" column cannot hold both, ⭐ **because the second is derived and the first is set.** ⭐ **⭐ **And a derived number stored in a rewritable column is exactly the defect class features 586–604 describe.**
3. ⭐ **Derive the order quantity, never store it as the decision.** ⭐ **The order is a function of `(par, on_hand, shelf_life, daily_use)` evaluated at order time, ⭐ **and the *reason* for the cap is computed at the same moment.**
4. ⭐ **Make `daily_use` derivable from LE31's OWN ledger, or refuse to produce an order.** ⭐ **⭐ **The artifact's own rule is *"the skills never invent prices, benchmarks or rules"* — ⭐ **and LE31's charter forbids AI-generated numbers it cannot evidence. ⭐ **So a `daily_use` figure LE31 cannot derive from its own stock movements is a fabricated number, and the order must not be produced without it.**
5. ⭐ **Carry the cap's reason into whatever the owner reads.** ⭐ **Not the raw requirement alone, and not the order alone — ⭐ **both, plus the reason.** ⭐ **This is the artifact's `Notes` column and ⭐ **the corpus's feature 521 computed-reason discipline.**
6. ⭐ **Express `urgent` alongside the cap, not instead of it.** ⭐ **A row can be capped AND urgent, and ⭐ **the corpus must not use one status field for two independent facts.**
7. ⭐ **Keep the money rules.** ⭐ **The artifact states *"All money is integer cents"* for its own outputs; ⭐ **LE31's charter says the same, and ⭐ **a cost column in this model is a derived number and must be exact.**

## Telegram interaction if any

**None. This slice adds no bot command, no message, no button.**

⭐ **And the reason is worth recording, because it is a boundary rather than an omission: ⭐ **an order quantity is an OWNER's number. ⭐ **It is not a kitchen number — the cook needs to know how much to prep, not how much to buy.** ⭐ **⭐ **The cook bot's `/leftover <item> <qty>` command records waste for tomorrow's prep estimate; ⭐ **and that is the *demand* signal an order would need, ⭐ **which is a promising connection and ⭐ **also a reason this slice is a document rather than a bot command today.** ⭐ **A bot that computed an order would be putting an owner decision on a kitchen surface, and ⭐ **the charter's §3.3 discipline about explicit user actions does not permit a silent purchase.**

## Dependencies

- **None to install. None to add. None to upgrade.**
- ⭐ **The slice is a markdown file.** Its only dependency is the corpus itself.
- ⭐ **Read alongside, do not merge:** feature **16** (`supplier-orders`), feature **512** (a parked sale holds no stock), feature **553** (immutable stock movement with a low-stock threshold), feature **599** (expiry-driven repricing — ⭐ **the closest sibling on *expiry*, and it is about *repricing*, not about *capping a purchase***), feature **395** (reserved/available stock triad), feature **372** (expiry-first inventory without valuation), feature **521** (the computed-refusal-reason discipline), feature **601** (the waiter screen's stock counter never moves — ⭐ **the read-side-lie lesson**).
- ⭐ **Do not read this as a licence to add an ingredient table, a supplier table, a par-level column or a purchase-order flow.** ⭐ **The ingredient-model question is the owner's, and it comes first.**

## Open questions

1. ⭐ **Does LE31 have an ingredient model at all?** ⭐ **This slice's answer is *"not decided"*, and ⭐ **every other question here is downstream of it.**
2. ⭐ **Is `daily_use` derivable from LE31's own stock ledger?** ⭐ **⭐ **The charter's prohibition on AI-generated numbers it cannot evidence makes this the sharpest constraint on the whole mechanism.** ⭐ **If it is not derivable, the order quantity cannot be produced, and ⭐ **the mechanism becomes a report over numbers the owner typed — ⭐ **which the artifact's own discipline forbids.**
3. ⭐ **Does the cap produce a REFUSAL or a REDUCTION?** ⭐ **The artifact reduces silently-ish and then explains. ⭐ **LE31's charter §3.3 prefers explicit state, so the recorded default is: ⭐ **the reduction is a value the owner sees WITH the reason attached, ⭐ **not a refusal — ⭐ **because refusing to order would be worse for the owner than ordering less.**
4. ⭐ **Which shelf life — the ingredient's, or the batch's?** ⭐ **LE31's `batch.expires_at` is a *prepared dish's* expiry. ⭐ **An ingredient's shelf life is a different fact with a different owner.** ⭐ **Recorded, not resolved.**
5. **Does LE31 need any of this today?** ⭐ **No.** ⭐ **There is no ingredient model, no supplier, no purchase order, and no operator request. ⭐ **The reason this is filed rather than dropped is that ⭐ **the corpus's par-level features are the natural home for the cap later, and ⭐ **a cap that is added to an existing par-level model after the fact is harder to add correctly than one that was in the vocabulary from the start.**

## Why this matters

⭐ **LE31's corpus has a par level and calls it the order. ⭐ **That is right for non-perishables and wrong for perishables, and ⭐ **the difference is not a rounding detail — it is the difference between buying what the kitchen uses and buying what the walk-in can hold.**

⭐ **And the mechanism is a shape the corpus uses nowhere else: ⭐ **a number that is DERIVED, CAPPED, and REASONED.** ⭐ **Features 586–604 are all about numbers that are STORED and REWRITABLE. ⭐ **Today's three picks are all about numbers that are DERIVED and REFUSED: a cycle that is refused, an order that is capped, a shift that is refused. ⭐ **The corpus has been studying one failure shape for weeks; ⭐ **this pass found three instances of the opposite shape, and all three came from the same place: ⭐ **artifacts that treat a number as something the system COMPUTES rather than something the system STORES.**

⭐ **The strongest thing this artifact contributes is not the par level, and not even the cap. ⭐ **It is the `Notes` column: ⭐ **a single computed string that names the raw number, the actual number, and the two inputs that moved it — ⭐ **written so that a human reading one line understands the decision without re-deriving it.** ⭐ **That is the corpus's own feature 521 rule applied to a number that is not even in the database, and ⭐ **it is the cheapest, most portable thing in this whole pass.**

## Evidence

- **Source artifact:** `saizul/restaurant-ops-skills`, https://github.com/saizul/restaurant-ops-skills
- **Parent-verified fields** (direct `GET /repos/saizul/restaurant-ops-skills`, 2026-12-21): ★0 · ⑂0 · MIT · Python · 57 KB · `archived=false` · `fork=false` · `default_branch=main` · `created_at=2026-12-19` · `pushed_at=2026-12-20` · 8 topics.
- **README lines cited:** 7 (the scope sentence), 10–12 (⭐ *"the skills never invent prices, benchmarks or rules, and nothing is ordered, published or posted without you"*), 14–17 (⭐ *"Five standard-library-only Python scripts … CI-friendly exit codes … Scripts are offline and read only the files you name … 30+ unit tests on Python 3.10-3.13 in CI"*), 23 (`recipe-costing`), 24 (`menu-engineering`), 25 (⭐ *"Order to par rounded to packs, perishables capped by shelf life and daily use, urgent items, per-supplier totals and an order CSV"* — **the pick**), 26 (`staff-rota-check`), 27 (`food-safety-temperature-logs`), 28 (`guest-review-replies`), 75–83 (⭐ the worked par-ordering output — **the pick, including both capped rows and the `urgent` row**), 169–170 (*"Check next week's rota; we need 4 servers on Friday from 7 to 10 pm, 11 hours rest minimum."*), 176–177 (⭐ *"It prepares orders, checks and drafts. The manager sends orders and posts replies."*), 180 (⭐ *"The repo has no ingredient prices, supplier rates or food cost benchmarks; fixture prices are invented."*).
- **README fetch:** HTTP 200, 9,908 chars → `/tmp/le31-daily-2026-12-21/gh/readmes/saizul__restaurant-ops-skills.md`.
- **LE31-side gap:** the schema enumeration in `/opt/data/le31_observe_2026-12-21.py` (transcript reproduced in feature 606): `batch` carries `expires_at`; `stock_entry` carries `reason` with the enum `['initial','sale','waste','restock','sold_out']`; ⭐ **no supplier, no par level, no ingredient and no purchase-order table exists among the 10.**
- **Uniqueness sweep:** 1,239 corpus files searched for `par level|order to par|par-level` → **3 hits** (features 16, 512, 553 — ⭐ **all read in full, all about the par level itself, none about a cap**); for `cover.{0,10}days|days.{0,10}cover|shelf life` → **2 hits** (features 153 and 559 — ⭐ **153 is about *versioned recipes*, 559 is about *price/quantity variance decomposition*, and ⭐ **neither caps a purchase quantity**); for `write.?off|written off` → **4 hits** (⭐ **none about ordering**).
- **Repo-name dedupe:** `saizul` → **0 files**; `restaurant-ops-skills` → **0 files**.
- **In-window:** `created_at` AND `pushed_at` **both** inside the pass window 2026-12-14 → 2026-12-21.
- **GitHub Search provenance:** found by the query `inventory restaurant pushed:2026-12-14..2026-12-21` (parent-re-derived `total_count=119`), and it survived the domain, licence and in-window filters.
- ⭐ **Figure attribution:** the par figures (14/25, 6/30, the cover values, the costs) are ⭐ **the ARTIFACT's own worked example over its own invented fixtures.** ⭐ **They are quoted as the artifact's output, not as real restaurant data.** ⭐ **The artifact says so itself, at README line 180.**
- **Anti-fabrication canary:** `grep -rcF 'LE31'` over every source family in `/tmp/le31-daily-2026-12-21/` → **ZERO hits.** ⭐ **The only file containing the string is the agent's own `_FINDINGS.md`.**

## Adjacent work (recorded, NOT picked)

- ⭐ **Feature 16 / 512 / 553** — ⭐ **the par-level siblings. ⭐ **They own the par level, the low-stock threshold and the supplier-order shape. ⭐ **They must not be merged with this slice: they own the *level*, this slice owns the *cap*.**
- ⭐ **Feature 599** (expiry-driven repricing) — ⭐ **the closest sibling on the word *expiry*. ⭐ **It is about *changing a price when stock nears expiry*; ⭐ **this slice is about *not buying stock that will expire*.** ⭐ **Two different questions about the same date.**
- ⭐ **Feature 372** (expiry-first inventory without valuation) — ⭐ **the third expiry sibling, and explicitly *without* valuation — ⭐ **which is the opposite of a food-cost calculation.**
- ⭐ **The artifact's `food-safety-temperature-logs` skill** (line 27: *"Out-of-range readings for fridges, freezers, hot holding, cooking and deliveries, missing corrective actions, missed checks, repeat units; configurable limits"*) — ⭐ **unowned by the corpus, but ⭐ **it is a *different* mechanism (a measured reading with a corrective action) and ⭐ **it is recorded here rather than bundled.** ⭐ **Its sibling concept — a missing corrective action — is already in the corpus as feature 424.**
- ⭐ **The artifact's `staff-rota-check` skill** (line 26) — ⭐ **⭐ **This is the SECOND of today's candidates to carry a "the number is checked and refused" mechanism, ⭐ **and it became today's Pick C.** ⭐ **Recorded here because it is the corroboration of the *shape*, not of this mechanism.**
- ⭐ **The artifact's `recipe-costing` and `menu-engineering` skills** (lines 23–24) — ⭐ **owned by the corpus** (features 74, 165, 19, 290 and others; 33 files on food cost, 9 on menu engineering).
- ⭐ **The artifact's `guest-review-replies` skill** (line 28) — ⭐ **unowned, and ⭐ **its rule — *"rules for public replies"* — is a customer-facing surface, ⭐ **which LE31's charter §3.4 rules out of scope entirely.**
- ⭐ **`Raktim94/orderrestro`'s procurement module** (README line 129) — ⭐ **the operator-side surface that consumes a par calculation. ⭐ **AGPL-3.0, off-stack, and recorded in the parent report as adjacent evidence.**

## Sources

- https://github.com/saizul/restaurant-ops-skills — repository, README, and `GET /repos/` metadata (all parent-verified 2026-12-21).
- Raw artifacts: `/tmp/le31-daily-2026-12-21/gh/`, `/tmp/le31-daily-2026-12-21/gh/meta/saizul__restaurant-ops-skills.json`, `/tmp/le31-daily-2026-12-21/gh/readmes/saizul__restaurant-ops-skills.md`.
- ⭐ **LE31 first-party evidence, with the execution transcript:** `/opt/data/le31_mmm3_research_work/backend/app/models.py` (`Batch` at line 96 — `expires_at` at line 108; `StockEntry` at line 113 — `reason` at line 117; `StockReason` enum at line 54), and the schema enumeration reproducible via `/opt/data/le31_observe_2026-12-21.py`.
- Parent report: `/opt/data/le31-daily-research-2026-12-21.md`.
- Corpus siblings read, not merged: `features/16-*.md`, `features/512-*.md`, `features/553-*.md`, `features/599-*.md`, `features/372-*.md`, `features/395-*.md`, `features/521-*.md`, `features/601-*.md`, `features/424-*.md`.
