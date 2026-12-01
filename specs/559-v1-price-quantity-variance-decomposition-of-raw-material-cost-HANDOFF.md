# HANDOFF — Feature 559: v1 price-quantity variance decomposition of raw material cost

## Active feature path

`features/559-v1-price-quantity-variance-decomposition-of-raw-material-cost.md`

**Disposition:** `experiment` — **a 30-day measurement is authorised; no code is authorised.** A coding agent must **not** implement this feature from this handoff. The handoff records the decomposition identity, the measurement protocol and its stop criteria, and the correction to feature 83's assumption that `StockEntry.unit_cost_eur` already exists.

## Seven-check gate verdict

| Check | Verdict |
|---|---|
| 1. Raison d'être / JTBD | **PARTIAL — REPORTED, medium confidence on the pain, low on the magnitude.** The pain is reported by a **real restaurant operator** (one branch, interviewed by the paper's authors) and echoed by the ecosystem (`Solventus-Software/tasteo`: *"costs, margins net of VAT"*; feature 165, food-cost leak detection). **Not observed at an LE31 owner**, and the effect size is from an Indonesian regional-cuisine restaurant, so it does not transfer. |
| 2. Viability | **PASS, conditional on the data collection.** The owner-facing artefact is one report; the obstacle is *capture discipline*, not comprehension. |
| 3. Practicability / confidence | **CONDITIONAL PASS, and this is the binding constraint.** The parent's first-party probe proves LE31's ledger has **no `unit_cost_eur`**, **no `MenuItemIngredient`** and **no `Recipe`** table — **a price variance is not expressible today.** The recipe side is also blocked: feature 74 records that *"the Recipe-to-IngredientBatch map that the rollup needs does not exist (feature 21 has not shipped)"*. **The quantity half IS fully available today** (`StockReason` already separates `restock`/`initial` from `sale`/`waste`). |
| 4. Conflict | **PASS.** §3.3's *"every prepared-item quantity change is a new `StockEntry`"* is honoured — a standard cost is **derived from** entries, never a stored stock figure. §3.6's *"never use binary floats"* is honoured by `Decimal`. §3.1's domain fits exactly. |
| 5. Outcome, appetite, scope | **PASS.** Serves the v1 owner outcome (a truthful view of what the food actually costs). Scope is fixed: **one number captured at receipt time + one derived report**. |
| 6. Cost to operational value | **PASS, with the source's own caveat carried over.** A 6.09% raw-material overrun is real money for a small restaurant. **But the source says its result is *"indicative only"* with an uncertainty band of *"about 2.7% to 6.1%"*.** LE31 must inherit that honesty rather than quote a percentage it has not measured. |
| 7. Circuit breaker / reversibility | **PASS.** The experiment is additive and stoppable at day 30; the promotion criteria say **drop** as clearly as **promote**. Stop evidence: no material above 5% variance, or fewer than 80% of receipts priceable. |

## Files to touch

**None in this disposition.** The only repository files for this slice are the feature contract above and this HANDOFF.

**The experiment itself touches no repository file.** It is a manual recording: for 30 consecutive days, every inbound stock entry (`StockReason` = `restock` or `initial`) has its **unit price in EUR recorded**, with a reference to the receipt it came from, and the material recorded **as free text**. **No `Ingredient` table, no `MenuItemIngredient`, no `Recipe` table and no `unit_cost_eur` column are created** — finding out whether the *material* axis is worth a table is part of what the experiment decides.

If a future build is separately approved after the experiment promotes, likely touch points are:

- `backend/app/models.py` — the `unit_cost_eur` column on the receipt path (**nullable**, never on the sale path), plus a standard-cost reference table;
- `backend/app/services/costing.py` — the **derived** standard cost, the **derived** price variance and the **derived** quantity variance;
- `backend/app/routers/` — a future cost-variance report endpoint;
- `backend/app/bot/cook_bot.py` — a future receipt-price capture command, **only** once feature **403**'s role mapping is in place;
- tests — the two variance terms sum **exactly** to the total; the standard cost is never stored as *the* cost; a price variance is computed from an actual price, not a default; the result is reproducible from the entries alone.

**Ordering constraints (not optional):**

1. **No schema change before the measurement.** The experiment captures the number out-of-band. **Adding a column before knowing whether the variance is worth decomposing is the failure this contract exists to prevent.**
2. If the experiment promotes, the implementation must land **after** feature **83** is corrected to state that `StockEntry.unit_cost_eur` **does not exist** and must be added, and **with** feature **374**'s derive-never-store rule.
3. **The decomposition must be a read-time derivation over the entries.** A **stored variance row** on a `StockEntry` would freeze a decomposition whose two inputs (the standard and the actual price) change independently afterwards, producing a variance that cannot be re-derived and cannot be audited — **exactly the stored-derivable defect feature 374 records.**
4. **The standard cost is a baseline of a comparison, never the source of the cost.** Feature 153's *"costing from the lots actually consumed (not a moving average or standard cost)"* is **not** overturned by this pick; the two answer different questions. **An implementer must not replace lot-based costing with standard costing.**
5. **Do not import the paper's numbers.** The Manado figures (IDR 247.63m budget, IDR 262.70m actual, 6.09%, pork yield 18-of-20) describe **one restaurant in one Indonesian city**. **No LE31 number may be derived from them.**

## Verification protocol reference

For this experiment disposition, verification is documentary plus a 30-day measurement:

1. Read `features/559-v1-price-quantity-variance-decomposition-of-raw-material-cost.md`.
2. Re-read the source evidence: the OpenAlex record `W7239889903` / DOI `10.58784/cfabr.545`, the raw response at `/tmp/le31-daily-2026-12-01/openalex/oa01.json`, and the abstract **reconstructed from the raw `abstract_inverted_index`** (never paraphrased) — in particular the *"price–quantity decomposition of material variances"* sentence and the *"pork quantity variance"* / *"chili price variance"* sentence.
3. Confirm the parent report at `/opt/data/le31-daily-research-2026-12-01.md` records the pick as `experiment` and the project attachment as `le31 v1 — Core MVP`.
4. Confirm the dedup result by re-running the corpus sweep over `features/` and `specs/`: `grep -rilE 'quantity variance' features/ specs/` → **0 files**; `grep -rn 'standard cost' features/` → **1 hit**, inside feature **153**, and it is a *rejection* of standard costing; `grep -rilE 'price.{0,15}quantity.{0,15}variance|decompos.{0,30}variance' features/ specs/` → **0 files**; `grep -rilE 'yield variance|portion control|theoretical yield|actual yield' features/ specs/` → **0 files**.
5. Confirm the first-party finding by re-running `/opt/data/le31-daily-2026-12-01-scripts/le31_firstparty_2026_12_01.py` under `/opt/data/le31-verify-2026-11-11/.venv/bin/python`: `StockEntry` columns are `['id','batch_id','qty_delta','reason','ref_order_item_id','by_user_id','at']` (**no `unit_cost_eur`**), `MenuItem` columns are `['id','name','category','unit_price','unit','is_prepared','photo_url']` (**no `food_cost_eur`**), `MenuItemIngredient` present? **False**, `Recipe` present? **False**, and two written `StockEntry` rows sum to `qty_delta = -5` while `StockReason` distinguishes `initial`/`restock` from `sale`/`waste`.
6. **The measurement protocol, when run**, must produce a per-material table with: `actual_qty`, `actual_cost`, `standard_qty`, `standard_cost`, `total_variance`, `price_variance`, `quantity_variance`, and an **exact check that `price_variance + quantity_variance == total_variance`**. **If that check fails, the inputs are wrong — not the identity.**

For a future implementation, required verification includes a test proving **the two terms sum exactly to the total with no residual**, a test proving **no column stores the variance or the standard cost**, a test proving **the result is reproducible from the entries alone**, and a test proving **a mid-period price change uses the decided unit-price convention**. The repository currently has **no test harness, no `pyproject.toml`, no `pytest`/`conftest.py` and no test directory** — the implementer must establish the harness as part of the slice, and must not assume one exists.

**Nothing was executed against Postgres during this research pass** (`psycopg` is not importable in the verification venv). The schema findings are from SQLite behaviour and the DDL rendering, not from a live Postgres round trip. A future implementation must verify against a live database.

## Rollback path

- **During the experiment:** stop recording. **Nothing was added to the repository or the schema, so there is nothing to roll back** — the captured records are a spreadsheet the owner keeps.
- If the feature is deleted at review: delete `features/559-v1-price-quantity-variance-decomposition-of-raw-material-cost.md` and `specs/559-v1-price-quantity-variance-decomposition-of-raw-material-cost-HANDOFF.md`, and remove the feature-559 row from `/opt/data/INDEX.md`.
- If a future build is promoted and then reverted: the `unit_cost_eur` column is **nullable and additive**, so removing it is a drop, not a migration — **but the captured prices are irreplaceable**, and the receipt photographs must be retained by the owner regardless of what the software does.

## Mandatory LE31 skill list

Before running the measurement or any future implementation, load and follow:

- `le31-conventions` — charter §3.1 the stack and scope invariants, §3.3 the append-only stock ledger, §3.6 the money invariants (*"never use binary floats; preserve exact EUR values"*), the truth invariant (**never fabricate research results or execution output**), and the **seven-check feature gate**;
- `le31-research-workflow` — signed-delta and source-evidence discipline;
- `le31-v1-feature-pattern` — contract conventions, slicing rules, and the *Definition of Done*;
- `le31-handoff-spec` — frozen-contract and HANDOFF discipline;
- `le31-coding-agent-brief` — paste-in prompt generation from this slice contract;
- `pre-merge-review` — independent review before merge.

## Trigger to promote

Promote the measurement to a build only when **all** of the following hold — **these are the experiment's stop criteria, and "drop" is as likely as "promote":**

1. **At least one material shows a total variance above 5% of standard cost** over the 30 days. If nothing clears 5%, **the feature is dropped** — there is no variance worth decomposing.
2. **Both terms are visible.** At least one material must be **price-driven** and at least one **quantity-driven**. **A feature that only ever reports one of the two is half a feature** — and if every material's variance is dominated by the price term, the price is a market fact LE31 cannot act on, and the kitchen-side term would be empty. **That is a drop.**
3. **At least 80% of receipts could be priced.** Below that, the capture discipline is not sustainable and **no number computed from it can be trusted.**
4. **The purchase-side-to-consumption-side mapping has an owner answer.** This is the single largest gap in the pick: the paper compares a **purchase** budget with actual **purchase** cost; LE31's ledger is a **consumption** ledger.
5. **The standard's owner and review cadence are decided.** A standard nobody reviews is a number that is quietly wrong.
6. **The unit-price convention over a period is decided** — weighted average, first purchase, last purchase, or contract price. **The answer changes the price variance.**
7. **The mid-period recipe-change rule is decided.**
8. **Waste is not dominant.** If the variance turns out to be mostly `waste`, it is a **third term** the source does not have and points at a different feature entirely — **escalate rather than promote.**

**Recorded as a legitimate outcome: this feature is dropped at review.** It may well be that LE31's raw-material variance is under 5%, that the price term dominates every material, or that receipts cannot be priced reliably enough for any of it to be trustworthy. **In that case the correct action is to know that, cheaply, before building anything** — and to have written down the decomposition identity so that the question *"is it the price or the the quantity?"* has a defined answer the day it is asked.
