# Feature 559 — `v1-price-quantity-variance-decomposition-of-raw-material-cost`

> **Pick C of Daily Research 2026-12-01.** **Bucket: v1.** **Verdict: `experiment` — a measurement protocol, no code authorised.**
>
> **Source artifact:** OpenAlex `W7239889903`, DOI **`10.58784/cfabr.545`** — *"Raw material cost control in a restaurant: A standard cost benchmark and price–quantity variance analysis of two menu items in Manado, Indonesia"*, Dey Gloria Tabaru, Jessy D.L Warongan, Meily Y. B. Kalalo, *The Contrarian Finance Accounting and Business Research*, **published 2026-11-25** (the window's first day), **0 citations**, OA PDF linked from the OpenAlex record. Retrieved via the OpenAlex API (`openalex/oa01.json`, `meta.count` 158 for the *restaurant operations* query); the abstract was reconstructed from the raw `abstract_inverted_index` and **never paraphrased**.
>
> **Why this pick:** it is the **only source in the entire window** that is (a) in LE31's domain — restaurant *operations*, not "a restaurant app" — and (b) **peer-reviewed**, and (c) states a **mechanism** rather than a feature. Every other in-window artefact is a repository's README; this one is a study of a method applied to real purchase receipts.
>
> **Topics (verbatim from the title and abstract):** `raw material cost`, `standard cost`, `price–quantity variance decomposition`, `budget–actual comparison`, `yield variance`, `portion control`, `price monitoring`, `restaurant cost control`.
>
> **Why it is net-new:** the parent ran a targeted dedup sweep across all **1,180 feature and spec files** (590 contracts + 590 HANDOFFs). `quantity variance` → **0 hits**. `standard cost` → **1 hit**, and it is a *rejection* inside feature 153: *"costing from the lots actually consumed (not a moving average or **standard cost**)"* — **feature 153 argues against standard costing.** `price variance` → 2 hits (427, 426), neither a decomposition. `price.{0,15}quantity.{0,15}variance|decompos.{0,30}variance` → **0 hits**. `yield variance|portion control|theoretical yield|actual yield` → **0 hits**.
>
> **First-party corroboration, proved by EXECUTION** (parent-run probe `/opt/data/le31-daily-2026-12-01-scripts/le31_firstparty_2026_12_01.py`, against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file): `StockEntry` columns = `['id','batch_id','qty_delta','reason','ref_order_item_id','by_user_id','at']` — **no `unit_cost_eur`**. `MenuItem` columns = `['id','name','category','unit_price','unit','is_prepared','photo_url']` — **no `food_cost_eur`**. `MenuItemIngredient` table present? **False**. `Recipe` table present? **False**. Two `StockEntry` rows were written (`qty_delta=-3`, `qty_delta=-2`, both `reason=sale`) and `SUM(qty_delta) = -5` — **the quantity half is fully expressible today; the price half has no column to live in.** `StockReason` *does* distinguish inbound from outbound (`initial`, `sale`, `waste`, `restock`, `sold_out`) — **so the ledger's shape is right; only the EUR price is missing.**
>
> **Project constraint:** the workspace contains only `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2), and `le31 Research` (P-HMM-1). The matching Linear sub-issue is attached to **`le31 v1 — Core MVP`** — this is v1-bucket work, so no v2 project was invented.

## Goal

**Measure** — do not build — whether LE31's restaurant has a raw-material cost variance worth decomposing, and **record the decomposition identity** (price variance vs quantity variance) so that the question *"is it the price or is it the quantity?"* has a defined answer in LE31's own terms before any column is added.

Three things this contract makes true:

1. **One variance has two causes, and they have different fixes.** A supplier price rise is a **commercial** problem; a yield drop is a **kitchen** problem. **A single number cannot tell the owner which one happened**, and therefore cannot tell the owner what to do.
2. **The decomposition is exact, not approximate.** Total variance = price variance + quantity variance, and **both terms are computable from the same two numbers** (standard quantity at standard price, and actual quantity at actual price). **No extra data is needed beyond the standard and the actual.**
3. **A variance computed without a portion audit is indicative, not conclusive.** The source says so about its own results. **LE31 must inherit that honesty, not quietly drop it.**

**The single sentence this feature exists to make true:** *"the price went up" and *"we used more" are different facts, and only one of them is the kitchen's fault.*

No column, no report, no endpoint, and no schema change are built by this feature. **The only thing this contract authorises is a 30-day measurement.**

## Scope

**In scope (experiment):**

- The **decomposition identity**, stated exactly, in LE31's own terms.
- The **30-day measurement protocol** below: what is captured, how, by whom, and what the stop criteria are.
- The dedup result establishing that **the two-factor decomposition** is net-new, even though quantity variance, cost drift, theoretical plate cost and stock variance are each individually in the corpus.
- The explicit **boundary with features 15, 83, 74 and 290**, stated in both directions.
- The first-party finding that LE31's ledger **already distinguishes inbound from outbound** but has **no place to put a EUR price**.
- The **correction** to feature 83's assumption that `StockEntry.unit_cost_eur` exists (it does not).
- A future-project attachment decision: `le31 v1 — Core MVP`.

## Out of scope

- **No schema change.** No `unit_cost_eur` column, no `PurchaseOrder`, no `PurchaseLine`, no `MenuItemIngredient`, no `Recipe`, no `Ingredient`, no `StandardCost` table. **This contract measures first and adds nothing.**
- **No report, no endpoint, no bot command, no dashboard tile.**
- **No portion audit, no yield capture, no yield standard.** The source's own study *"performed no portion audit"* and calls its results *"indicative only"*. **LE31's measurement inherits that limit and does not pretend to a precision the source did not claim.**
- **No menu-engineering, no menu-mix analysis, no pricing recommendation, no menu-price change.** The source's *"Portion control and price monitoring appear to be the most practical points of intervention"* is a conclusion about the source's restaurant and **is not carried over as a recommendation to LE31's owner.**
- **No purchase-ordering, no supplier management, no reorder logic.** Features 16 and 26 own those.
- **No import of the paper's numbers.** The Manado figures (IDR 247.63 million budget, IDR 262.70 million actual, 6.09% unfavourable, pork yield 18-of-20) describe **one restaurant in one Indonesian city**. **No LE31 number is derived from them.**
- **No change to `StockEntry`, `Batch`, `MenuItem`, `Bill` or `StockReason`.**

## Description

### The mechanism, as read on 2026-12-01

The paper builds a **standard cost** from recipe standards and compares it to actual cost, then **decomposes the difference**. Verbatim from the reconstructed abstract:

> *"Observation and three semi-structured interviews were combined with a budget–actual comparison and a **price–quantity decomposition of material variances** based on May 2026 purchase receipts."*

And the decomposition's two terms, verbatim:

> *"About IDR 15.0 million arises from a **pork quantity variance** in Ragey, consistent with a **yield of 18 instead of 20 skewers per kilogram**, while the Ba' Isi Bulu variance stems mainly from a **chili price variance** of IDR 2.36 million."*

**Read the two sentences as a pair, because the pair *is* the mechanism.** The Ragey variance is attributed to the **kitchen** — the recipe standard said 20 skewers per kilogram and the kitchen got 18. The Ba' Isi Bulu variance is attributed to the **market** — the recipe standard said a certain chili price and the market charged more. **The total variance number is the same in both cases.** Only the decomposition separates them, and only the decomposition tells the owner which conversation to have.

**The identity, stated exactly.** For one material over one period:

```
standard cost  = standard quantity × standard price        (from the recipe)
actual cost    = actual quantity   × actual price           (from the purchases)

total variance      = actual cost − standard cost

price variance      = actual quantity   × (actual price − standard price)
quantity variance   = (actual quantity − standard quantity) × standard price

total variance  =  price variance  +  quantity variance
```

**The identity is exact — the two terms sum to the total, always, with no residual.** That is the property that makes it worth building: **there is no unexplained remainder to argue about.** The paper's own figures demonstrate the split in practice: a large quantity variance on one dish and a large price variance on another, from the same month of receipts.

### Why "standard cost" is a *rejected* idea in LE31's corpus — and why that is not a contradiction

**Feature 153** says, verbatim: *"costing from the lots actually consumed (not a moving average or **standard cost**). This makes the cost **exact** and **traceable** back to the supplier invoices."*

**That is a real and correct position**, and this contract does not overturn it. The distinction is **which question is being asked**:

- **Feature 153 asks:** *"what did the lot we actually consumed cost?"* → **actual cost from actual lots.** Correct, and it is what LE31's §3.3 append-only ledger is for.
- **This pick asks:** *"how does actual cost compare to what the recipe says it should have cost?"* → **a standard cost is the *baseline of the comparison*, not the *source of the answer*.**

**The standard cost is never stored as the cost.** It is the reference against which actual cost is measured, and it is derived from the recipe — which LE31 has as a *specification*, not as a ledger. **The two features are complementary, and the corpus's single mention of "standard cost" is a statement about costing *from lots*, which is a different question from costing *against a standard*.**

**Feature 290 makes the same distinction in its own words** and confirms the corpus already half-sees it: *"the v1 `MenuItem.food_cost_eur` is the **recipe-derived cost**; the v1 derived `DishProfitability.food_cost_eur` is the **actual cost including waste + supplier-price-variance**."* **Two values, compared — but not decomposed.** This pick supplies the missing step between them.

### Why the quantity half is available today and the price half is not — proved by execution

The parent's first-party probe wrote two `StockEntry` rows against LE31's real schema and read the sum back: `qty_delta = -3` and `-2`, `SUM(qty_delta) = -5`. **The quantity side of a variance is computable from the ledger LE31 already has.**

**The price side has nowhere to live.** The probe confirms `StockEntry` has no `unit_cost_eur`, `MenuItem` has no `food_cost_eur`, and there is no `MenuItemIngredient` or `Recipe` table. **A price variance is not expressible in the shipped schema.**

**But the ledger's shape is already right for it.** `StockReason` distinguishes `initial`, `restock` (inbound, positive delta) from `sale`, `waste` (outbound, negative delta). **That is exactly the inbound/outbound distinction a standard-cost measurement needs** — the receipt side and the consumption side are already distinguishable by `reason` and by the sign of `qty_delta`. **Only the EUR price is missing.** This is why the verdict is `experiment` and not `defer`: the measurement needs one number captured at receipt time, not a data model.

### What the source does not specify, and this contract therefore does not guess

- **How the standard is set.** The paper builds the standard from *"recipe standards"*. **It does not say who sets them, how often, or how a standard is revised.** A standard nobody reviews is a number that will be wrong in a way nobody notices.
- **How the standard quantity survives a recipe change.** If the recipe changes mid-period, which standard applies to which portion of the period? **Unstated.**
- **Whether sales volume is needed.** The paper is explicit: *"Because actual sales volumes were unavailable, the budget covers 30 of 31 days"* and *"no portion audit was performed"*, so *"the overrun is uncertain (about 2.7% to 6.1%) and the results are indicative only."* **A budget-over-actual comparison is a purchase-side comparison; a cost-per-plate comparison is a sales-side one and needs volumes.**
- **Which unit cost is "standard" over a period** when the supplier's price changes mid-period — a weighted average, the first purchase, the last, or a contract price. **Unstated.**
- **Whether the decomposition applies to the *purchase* side or the *consumption* side.** The paper compares a 30-day *purchase* budget with actual *purchase* cost. **LE31's ledger is a consumption ledger.** **The mapping from the paper's purchase-side comparison to LE31's consumption-side ledger is not in the paper**, and it is not obvious.
- **Whether waste is a third term.** The paper's two terms absorb everything else into quantity or price. **Waste, shrinkage and substitution have their own causes** and LE31's `StockReason` already separates `waste` from `sale`. **A third term is not in the source.**
- **The threshold at which a variance is worth the owner's attention.** The paper reports 6.09%; **it does not say what is worth acting on.**

## Data model

**None is created by this feature.** This is an experiment, and its output is a **measurement record**, not a schema.

The measurement captures, per inbound stock entry, and per material, over 30 days:

```
MeasurementStockEntry                — the captured receipt facts
  stock_entry_ref   the existing StockEntry this receipt corresponds to
  material_ref      the material received (text, for the experiment)
  qty_received      the quantity received
  unit_price_eur    the EUR unit price paid      <- THE ONE NEW NUMBER
  receipt_ref       where the price came from (invoice photo, receipt id)
  captured_at       when the price was entered
  captured_by       who entered it

MeasurementStandard                 — the baseline the comparison is against
  material_ref      the material
  standard_qty      the quantity the recipe calls for
  standard_price_eur the price the recipe or the owner assumes
  standard_source   where this number came from
  period            which period the standard applies to
```

**The two rules, stated once each, as the contract's load-bearing sentences:**

1. *The standard cost is a **baseline of a comparison**, never a stored cost.* **It is derived from the recipe specification and is never the answer to "what did this cost".**
2. *The two variance terms are exact and exhaustive.* **`total = price + quantity`, with no residual.** **If a residual appears, the inputs are wrong — not the identity.**

**The measurement record is deliberately incomplete**, and the gaps are named rather than guessed: **the standard's owner and review cadence** are unspecified; **the mid-period recipe-change rule** is unspecified; **the unit-price convention over a period** is unspecified; **the purchase-side-to-consumption-side mapping** is unspecified; **waste as a third term** is unspecified; and **the materiality threshold** is unspecified. An implementer must decide all six and record the decisions.

## Implementation

**No implementation is authorised by this feature.** It is an `experiment`.

**The measurement protocol, which IS authorised:**

1. **For 30 consecutive days**, every inbound stock entry (`StockReason` = `restock` or `initial`) has its **unit price in EUR recorded**, together with a reference to the receipt it came from. **One number, captured once, at the moment of receipt.**
2. **The unit of material** is recorded as free text for the duration of the experiment. **No `Ingredient` table, no `MenuItemIngredient`, no `Recipe` table is created** — the experiment's purpose is to find out whether the *material* axis is worth a table.
3. **At the end of the 30 days**, for each material, compute:
   - `actual_qty` = Σ received qty; `actual_cost` = Σ (qty × unit_price_eur);
   - `standard_qty` = the quantity consumed per plate × the plates made (or the nearest available proxy);
   - `standard_cost` = `standard_qty` × `standard_price_eur`;
   - `total_variance` = `actual_cost` − `standard_cost`;
   - `price_variance` = `actual_qty` × (`actual_price_eur` − `standard_price_eur`);
   - `quantity_variance` = (`actual_qty` − `standard_qty`) × `standard_price_eur`;
   - **and check that `price_variance + quantity_variance == total_variance` exactly.**
4. **Report, per material:** the total variance as a percentage of standard cost, and the **split** of that variance into its price and quantity terms.
5. **Stop criteria — the experiment ends, one way or the other:**
   - **Promote to `build`** if, in the 30 days, **at least one material** shows a total variance above **5% of standard cost** AND the two terms are **not** dominated by the same term for every material (i.e. **both** a price-driven and a quantity-driven variance are visible, because a feature that only ever reports one of them is half a feature).
   - **Drop** if **no** material shows a total variance above **5%**, or if **every** material's variance is dominated by the price term (the price is a market fact LE31 cannot act on, and the kitchen-side term would be empty), or if **fewer than 80% of receipts could be priced** (the capture discipline is not sustainable and no number computed from it can be trusted).
   - **Escalate to the owner** if the price/quantity split is dominated by **waste** — which is a **third term** the source does not have, and which points at a different feature entirely.

**Why the experiment comes first, in the source's own terms.** The paper's result is *"indicative only"* with a stated uncertainty band of *"about 2.7% to 6.1%"* on a **single branch of a single restaurant**, measured over **30 of 31 days** because sales volumes were unavailable. **A 30-day measurement on LE31's own receipts is the same experiment, run on LE31's own data, with the same limits stated honestly.**

**Ordering constraint.** If the experiment promotes to a build, the implementation must land **after** feature **83** is corrected to state that `StockEntry.unit_cost_eur` does **not** exist and must be added, **and with** feature **374**'s derive-never-store rule (the standard cost is derived, never stored as *the* cost), **and after** the recipe/ingredient map exists — which feature **74** records is blocked on feature **21** (recipe generation), which has not shipped.

**The trap this contract exists to prevent.** A price/quantity decomposition is tempting to build as a **stored variance row** on a `StockEntry` — one number, computed at write time, done. **That would freeze a decomposition whose two inputs (the standard and the actual price) change independently afterwards**, producing a variance that cannot be re-derived and cannot be audited. **The decomposition is a read-time derivation over the entries, exactly as feature 374 requires of `Batch.qty_remaining`.**

## Telegram interaction

**None during the experiment.** The capture of the unit price is a **manual, out-of-band recording** during the experiment (a photograph of the receipt plus a recorded number), **not** a new bot command — **adding a bot command would be a build, and this contract is an experiment.**

**The bot command that a promoted build would need, recorded rather than designed:** a command to record the unit price for a receipt. **Feature 26** and **feature 74** already sketch receipt-side flows, and feature **403** owns the chat→role mapping that would govern who may enter a price. **If the promoted build adds a bot command, it must land with 403's role mapping and must not create a second actor model.** **None of that is designed here.**

**One §3.4 note recorded explicitly:** a price is the restaurant's **commercial information**. A price-entry surface reachable by any allowlisted chat is a **purchasing-intelligence disclosure surface** — the same concern feature 553 records for a low-stock notice. **The bot's allowlist governs who may read it; the contract does not answer who *should*.**

## Dependencies

**Existing LE31 features this pick depends on or is adjacent to:**

- **Feature 83** (`weighted-stock-cost-drift-watch`) — **prerequisite, and it needs a correction.** It is the closest existing feature: *"surfaces menu items whose weighted-average ingredient cost has moved >10% week-over-week"*. **Its Scope says *"Adds a `unit_cost_eur` Decimal column to `StockEntry`"* as though the column existed — the parent's execution proves it does not.** **Feature 83 should be corrected to name the column's absence explicitly, exactly as the corpus names other prerequisites with *"must land before or with"*.** This pick **reuses** 83's capture discipline rather than duplicating it.
- **Feature 15** (`inventory-variance`) — **adjacent, and the nearest neighbour.** It computes *"Variance = actual − theoretical (positive = over, negative = under)"* — **a quantity variance with no price dimension.** Its `PurchaseLine.unit_cost` appears only in a **data-model sketch** of tables that were never built. **This pick is the decomposition *of* that variance, not a replacement for it.**
- **Feature 74** (`per-recipe-cost-margin-rollup`) — **adjacent, and the blocked one.** It owns *"the theoretical plate cost of each menu item"* — the standard cost — but is an **AGPL parking-lot with no data model**, parked on feature **21**'s recipe map. Its own words: *"the Recipe-to-IngredientBatch map that the rollup needs does not exist (feature 21 has not shipped)"*.
- **Feature 290** (`AlvaroVerona-prime-cost`) — **adjacent.** It already distinguishes `MenuItem.food_cost_eur` (recipe-derived) from `DishProfitability.food_cost_eur` (actual incl. waste + supplier-price-variance) — **two values compared, not one variance decomposed.**
- **Feature 374** (`derive-batch-qty-remaining-from-stockentry-ledger`) — **prerequisite.** The standard cost and the variance are **derivations**, never stored facts.
- **Feature 470** (`le31-ledger-delete-guard`) — **adjacent.** The capture must not weaken the append-only guard: **a recorded unit price is an attribute of an existing entry, never a rewrite of one.**
- **Feature 165** (`ladle` restaurant prep forecasting food cost leak detection) — **adjacent.** The closest existing feature to *detecting* food-cost problems; **this pick names the cause, which 165 does not.**
- **Feature 26** (reorder point) and **Feature 16** (supplier orders) — **adjacent.** The receipt-side flows a unit price would attach to.
- **Feature 403** (`role-carrying-bot-chat-table`) — **adjacent.** Governs who may enter a price in a future build.

**External dependency:** none. **The paper is OA and no code is involved.** The measurement is entirely LE31's own receipts.

## Open questions

1. **Who sets the standard, and how often is it revised?** The paper builds it from *"recipe standards"* and does not say who owns them. **A standard nobody reviews is a number that is quietly wrong.** **Blocking for a promoted build**, not for the experiment.
2. **Is the comparison purchase-side or consumption-side?** The paper compares a **purchase** budget with **actual purchase** cost; LE31's ledger is a **consumption** ledger. **The mapping between the two is not in the source and is not obvious.** **This is the single largest gap in the pick.**
3. **Which unit price is "standard" over a period** — weighted average, first purchase, last purchase, or a contract price? **Unstated, and the answer changes the price variance.**
4. **What happens to the standard when the recipe changes mid-period?** **Unstated.**
5. **Is waste a third term?** LE31's `StockReason` already separates `waste` from `sale`. **The source's two terms force waste into one of them, which would misattribute it.** **If the experiment shows waste dominating, the promotion criterion is different — and that is why the escalation path exists.**
6. **Does this need sales volumes at all?** The paper's *"actual sales volumes were unavailable"* forced its *"30 of 31 days"* budget and its *"about 2.7% to 6.1%"* uncertainty band. **LE31 may have the volumes** (`OrderItem` exists) — **and if it does, the measurement can be sharper than the source's.**
7. **Should the standard live per material or per dish?** A material-level standard is what the paper builds; a dish-level standard is what LE31's owner thinks in. **Unstated.**
8. **Is the 5% materiality threshold right for LE31?** The source's restaurant ran at 6.09%. **A threshold copied from another restaurant's result is not a threshold;** it is an observation. **The experiment should report the distribution and let the owner set the threshold**, and 5% here is a **stopping rule for the experiment, not a business threshold.**

## Why this matters

**This is the first in-window, peer-reviewed, in-domain source of the whole pass, and it found a gap the corpus has circled for months without naming.**

The corpus has four features that touch the cost of a dish and **none of them decomposes a variance**. Feature 15 computes a quantity variance. Feature 83 watches a cost drift. Feature 74 computes a theoretical plate cost. Feature 290 compares a recipe cost against an actual cost. **Between them they hold every ingredient of the decomposition — and the decomposition itself is `quantity variance` → 0 hits, `price–quantity decomposition` → 0 hits, `standard cost` → 1 hit, and that one hit is feature 153 arguing *against* it.**

**The gap matters because the two terms have different owners.** A price variance is a supplier conversation and a menu-pricing decision. A quantity variance is a yield problem and a portion-control problem — *"a yield of 18 instead of 20 skewers per kilogram"* is a **kitchen** fact. **FEEDing the owner a single variance number tells them the size of the problem and nothing about who has to act on it.** LE31's §3.4 requires AI assistance to come *"with observable evidence"*; **a variance with no decomposition is not observable evidence of a cause** — it is an observation with a cause attached.

**And LE31's own schema shows exactly where the missing number goes.** The probe found that `StockReason` **already separates inbound from outbound** — `restock` and `initial` against `sale` and `waste` — so the ledger's *shape* is already right for a standard-cost comparison. **One EUR number at receipt time is the whole gap.** That is why the verdict is `experiment` and not `defer`: **the measurement is one field and 30 days of discipline, not a data model.**

**The honest counter-argument is recorded in the open questions rather than hidden.** The paper is a **single-case exploratory study** of **one branch of one restaurant in Manado, Indonesia**, with **0 citations**, a **30-day** window, **30 of 31 days** covered because sales volumes were missing, **no portion audit performed**, and a self-declared uncertainty band of *"about 2.7% to 6.1%"* on a result it calls *"indicative only"*. **A regional-cuisine restaurant in Indonesia is not a European bistro**; the effect sizes do not transfer, and **the paper's own numbers are not used anywhere in this contract.** The evidence class is **REPORTED** — a real operator interviewed by the paper's authors — with **medium** confidence in the pain and **low** confidence in its magnitude for LE31.

**But the method transfers completely.** A standard cost, a budget–actual comparison, and a two-term decomposition are arithmetic, not domain. **They work on any restaurant's receipts, and the decomposition is exact — the two terms sum to the total with no residual.** So the experiment is cheap, bounded, and falsifiable: **30 days, one number at receipt time, and a stop criterion that says *drop* as clearly as it says *promote*.**

**A legitimate outcome of this feature is that it is dropped at review.** It may well be that LE31's raw-material variance is under 5%, that the price term dominates every material, or that receipts cannot be priced reliably enough for any of it to be trustworthy. **In that case the correct action is to know that, cheaply, before building anything** — and to have written down the decomposition identity so that the question *"is it the price or the quantity?"* has a defined answer the day it is asked.
