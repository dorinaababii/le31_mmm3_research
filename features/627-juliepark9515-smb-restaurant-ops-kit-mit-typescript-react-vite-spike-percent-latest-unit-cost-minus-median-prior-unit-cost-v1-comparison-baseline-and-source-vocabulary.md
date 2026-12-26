# Feature 627 — `juliepark9515/smb-restaurant-ops-kit`: a comparison must NAME ITS BASELINE and NAME THE SOURCE of its current value

> **Slug:** `juliepark9515-smb-restaurant-ops-kit-mit-typescript-react-vite-spike-percent-latest-unit-cost-minus-median-prior-unit-cost-v1-comparison-baseline-and-source-vocabulary`  ·  **HANDOFF:** `specs/juliepark9515-smb-restaurant-ops-kit-mit-typescript-react-vite-spike-percent-latest-unit-cost-minus-median-prior-unit-cost-v1-comparison-baseline-and-source-vocabulary-HANDOFF.md`
>
> **Pick C of Daily Research 2026-12-26.** **FIRST-PARTY on the LE31 side — the gap is in LE31's own schema and is PROVED BY EXECUTION against the real `backend/app/models.py`.** ⭐ **The cross-section artifact is `juliepark9515/smb-restaurant-ops-kit` (MIT ✓ §3.2 STRICTLY-COMPATIBLE, ★0/⑂0, TypeScript, created 2026-12-23 AND pushed 2026-12-23 = IN-WINDOW BY BOTH FIELDS).** ⭐ **A coding agent must NOT implement this artifact's code — vocabulary only.**
>
> ⭐ **⚠️ THE ARTIFACT'S DATA IS SYNTHETIC AND THE CONTRACT SAYS SO.** ⭐ **Its README: *"The repo ships with a 90-day synthetic dataset for a fictional fast-casual restaurant, **Harbor & Spice Kitchen**, plus three fictional suppliers."*** ⭐ **So it is evidence about a way of writing software, not about a real restaurant, and the gate below states that in the cost check.**
>
> ⭐ **THE FINDING, AS READ FROM THE ARTIFACT.** README, *Formulas*, verbatim:
>
> > *"**Spike %** = (latest unit cost − median prior unit cost) ÷ median prior unit cost × 100"*
> >
> > *"**Current unit cost is the latest invoice from the vendor you most recently bought that ingredient from.**"*
>
> ⭐ **THE CORPUS OWNS THE CROSS-CHECK AND THE RATIO EXCLUSION. IT OWNS NO BASELINE AND NO SOURCE.** ⭐ **The parent's sweep over all **1,280** corpus files returns **0** for `most recently bought` / `most recently purchased` / `latest invoice` / `current unit cost`, ⭐ **0** for `latest.{0,30}(vs|versus).{0,30}(previous|prior|median)`, and ⭐ **0** for `compare against target`.** ⭐ **Feature 83 owns a *cost drift* threshold, and its baseline is a different one — the boundary is named in *Out of scope* and in the gate.**
>
> **Bucket: v1** (architecture vocabulary). **Gate verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; the LE31-side gap is proved by execution). **Confidence: high** for the mechanism; ⭐ **low** for the demand — ⭐ **the pain is INFERRED, and this is the WEAKEST of the three picks, and the gate says so.**
>
> ⭐ **This slice produces NO code and changes NO behaviour. Its deliverable is this document plus the handoff contract beside it. A coding agent must not implement it — see the HANDOFF.**

## Goal

Make **one sentence** true that LE31's corpus has never written down:

> **When the system states that something has moved — up, down, off, changed — the reader wants to know what it moved AGAINST and where the current value came from, but struggles because the system has no vocabulary for a baseline or a source, so that "18% up" is a number with no "up" in it.**

Concretely, four outcomes:

1. ⭐ **THE COMPARISON NAMES ITS BASELINE, AND THE BASELINE IS NOT "THE LAST ONE".** ⭐ **A **median** of the priors — ⭐ **which is robust to one bad invoice in a way a single prior is not, and which is a number a reader can be told.**
2. ⭐ **THE CURRENT VALUE NAMES ITS SOURCE, AND THE SOURCE IS A RELATIONSHIP, NOT A PRICE LIST.** ⭐ *"the latest invoice from the vendor you **most recently bought that ingredient from**"* — ⭐ **the current cost follows the BUYING RELATIONSHIP. ⭐ **If you switch supplier, the current cost changes even though no invoice changed.**
3. ⭐ **THE PERCENTAGE IS A FORMULA, NOT A NUMBER, SO IT CAN BE RECOMPUTED.** ⭐ *"÷ median prior unit cost × 100"* — ⭐ **a reader who is given the formula can check the figure instead of trusting it.**
4. ⭐ **THE RULE IS STATED IN LE31'S OWN TERMS, WITHOUT BUILDING THE ANALYTICS.** ⭐ **The artifact's whole toolkit is owner analytics over ingredient cost, ⭐ **and LE31 has no ingredient, no supplier and no unit cost. ⭐ **What transfers is the two-sentence rule about a comparison, and nothing else.**

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, §3.1, *"Explicit state transitions"*):

> - **Operational transitions are explicit user actions.** Do not silently send, serve, close, or reconcile an order.

⭐ **And the charter's §3.1 money invariant** — *"never use binary floats. Preserve exact EUR values and explicit tax/tip derivations"* — ⭐ **is the reason the formula is stated as a FORMULA: ⭐ **a stated formula with stated operands is checkable; a stated percentage is not.**

## Scope

**In scope (v1):**

- ⭐ **THE BASELINE-NAMING RULE, stated in one place:** *a comparison states what it is compared against, and the baseline is named precisely enough to be recomputed.*
- ⭐ **THE SOURCE-NAMING RULE, stated in one place:** *a "current" value states where it came from, and where it came from is a relationship, not merely the most recent record.*
- ⭐ **THE "THE BASELINE IS NOT THE LAST ONE" RULE**, because the artifact's median is the load-bearing part: ⭐ **a single prior is one sample; a median of priors is a population.**
- ⭐ **THE RECOMPUTABILITY RULE:** *a stated percentage carries the formula that produced it.*
- ⭐ **AN EXPLICIT BOUNDARY AGAINST THE THREE NEAREST OWNERS**, so a future implementer does not re-file them:
  - ⭐ **Feature 83** (`weighted-stock-cost-drift-watch`) owns *"menu items whose **weighted-average ingredient cost** has moved **>10% week-over-week**"* — ⭐ **a different SUBJECT (a menu item's weighted cost basis, not a supplier's unit price), a different BASELINE (last week, not the median of priors), a different THRESHOLD (10%, not a configurable spike %) and a different BUCKET (`v2 owner-pains`).**
  - ⭐ **Feature 496** (`audit-ready-daily-export-with-financial-reconciliation-identities`) owns *"the difference between a report and a check"* — ⭐ **that is a REPORTING surface; today is about the BASELINE a comparison names.**
  - ⭐ **Feature 418** (`m7mdbkr/rizq-dual-query-cross-check`) owns *"any number LE31 presents to an operator is expected to be derivable **twice**, by two independently written derivations, and that a disagreement is reported"* — ⭐ **that is a CROSS-CHECK, which asks whether two derivations agree. ⭐ **A BASELINE asks what a single derivation is measured against. ⭐ **They are different questions and the corpus owns the first.**
- ⭐ **A vocabulary note that says plainly what LE31 does NOT have**, so the next implementer does not assume it: ⭐ **there is no baseline column, no comparison column, no ratio column, no supplier and no unit cost — ⭐ **proved by execution, see *Description*.**

**Out of scope:**

- ⭐ **`shift.variance` and every rule about the shift's money columns.** ⭐ **Feature 613 owns the row's deletion; features 536/567/575/578/597 own the other five columns; feature 609 owns `variance`'s mutability; feature 391 owns the derivation of expected cash; feature 528 owns the reason; feature 426 owns the close lifecycle; feature 513 owns the count ordering; feature 544 owns the span — ⭐ **and feature **622** owns *"the shift's three money columns agree with nothing"*, filed as a `build`.** ⭐ **This slice takes the COMPARISON-BASELINE RULE only and must not restate the shift defect.**
- ⭐ **The cost-drift threshold and the weighted-average cost basis.** ⭐ **Feature 83 owns both.**
- ⭐ **Any ingredient, supplier, recipe, BOM or unit-cost concept.** ⭐ **LE31's stock is denominated in PREPARED-ITEM units; ⭐ **feature 395 records the triad *"reserved / available / waste"* and that its denominators differ, and ⭐ **feature 390 records that *"LE31 has no recipe concept, so there is nothing to snapshot."***
- ⭐ **Any menu-engineering, popularity or contribution-margin rule.** ⭐ **Features 19, 21, 58, 74 and 290 own those.**
- ⭐ **Any owner analytics, dashboard, what-if simulator, CSV export or chart.** ⭐ **Feature 496 owns the audit-ready export; ⭐ **feature 377 owns the no-dependency analytics surface.**
- ⭐ **Any P&L, prime-cost or Monte-Carlo vocabulary.** ⭐ **Feature 290 owns it.**
- ⭐ **Any Telegram command, endpoint, router, model, table, column or migration.**
- ⭐ **Alembic, a migration framework, or a new dependency.**
- ⭐ **`PROJECT_CHARTER.md`** — the owner's document.

## Description

⭐ **THE CROSS-SECTION ARTIFACT.** `juliepark9515/smb-restaurant-ops-kit` — **MIT ✓ §3.2 STRICTLY-COMPATIBLE**, ★**0**/⑂**0**, TypeScript (⚠ **off-stack language**), **104 KB** repo size, `default_branch=main`, created **2026-12-23T18:40:49Z** AND pushed **2026-12-23T18:43:00Z** = ⭐ **IN-WINDOW BY BOTH `created_at` AND `pushed_at`**. ⭐ **Its description, verbatim from the GitHub API:** *"Open-source browser-only food cost, vendor invoice spike & POS menu engineering toolkit for U.S. independent restaurants and small multi-unit franchise operators."* ⭐ **All fields parent-verified by direct `GET /repos/`** on 2026-12-26 — ⭐ **NOT from search-result numbers.** Raw JSON: `/tmp/le31-daily-2026-12-26/gh/repos/juliepark9515__smb-restaurant-ops-kit.json` · Raw README: `/tmp/le31-daily-2026-12-26/gh/readmes/juliepark9515__smb-restaurant-ops-kit.md` (4,910 B, read end to end).

⭐ **The artifact's README is a FORMULAS DOCUMENT, which is exactly why it is the right artifact for this rule.** ⭐ **It states eight formulas in the *Formulas* section, each one named:** *"Unit cost = invoice unit price ÷ pack size"* · *"Dish food cost = Σ (qty per serving × current unit cost)"* · *"Food cost % = dish food cost ÷ menu price × 100"* · *"Contribution margin $ = menu price − dish food cost"* · *"Blended food cost % = theoretical food cost ÷ net sales × 100"* · *"Gross profit = net sales − theoretical food cost"* · ⭐ ***"Spike % = (latest unit cost − median prior unit cost) ÷ median prior unit cost × 100"*** · *"Monthly usage = period usage × (30 ÷ days in the loaded period)"*.

⭐ **AND TWO OF ITS RULES ARE LE31-SHAPED, WHICH IS RECORDED AS A CORROBORATION, NOT A PICK:** ⭐ *"Keep recipe units aligned with invoice units (`lb`, `gal`, `each`). Invoice `unit_price` is the price of one pack; recipe unit cost is `unit_price / pack_size`."* ⭐ **That is LE31's own §3.5 unit rule (feature 392's *menu-item unit meaning*), and LE31's charter §3.2 requires one currency.** ⭐ **Its *Privacy* section also states LE31's own shape: *"The production build is a static site: there is no backend, database, or analytics pixel required to run the kit."***

⭐ **THE PARENT'S EXECUTION (2026-12-26).** Against LE31's real schema, built with `SQLModel.metadata.create_all` on a throwaway SQLite file (`/opt/data/le31_parent_execute_2026-12-26.py`, ⭐ **re-runnable, exit code load-bearing**):

```
=== ASSERTION SET C: is there a RECONCILIATION / DIFFERENCE concept? ===
  columns matching reconcil|difference|diff|shortage|overage|expected|collection|settle|refund -> []
  shift.variance exists but is a free-standing number
  variance 0.00 stored while counted-opening = +200.00 (free-standing)  [open=100 counted=300 var=0]

=== ASSERTION SET H: is there a MEASURE-COMPARISON concept? ===
  columns matching per_capita|per_cover|rate|ratio|share|pct|percent|average|avg|total
      -> [('bill','subtotal_items'), ('bill','subtotal_tax'), ('bill','total_due'), ('bill','total_paid')]
  bill carries ABSOLUTE money columns only, no rates
      -> ['id','visit_id','subtotal_items','subtotal_tax','total_due','total_paid','payment_method','paid_at','closed_by']

=== ASSERTION SET I: shipped-code census (grep over backend/) ===
  expected -> 0 files | difference -> 0 files | per_capita -> 0 files
  ratio -> 3 files (requirements.txt, README.md, db.py) — and db.py's hit is the word 'ratio'
               inside an unrelated line
  shipped backend line count: 483 total
```

⭐ **THE OBSERVATION, IN ORDER OF HOW SHARPLY IT CUTS:**

1. ⭐ **LE31 HAS NO BASELINE COLUMN AND NO COMPARISON COLUMN.** ⭐ **The parent's sweep of every column of all ten tables returns **[]** for `per_capita|per_cover|rate|ratio|share|pct|percent|average|avg|total`. ⭐ **The four hits in the broader probe are `bill`'s absolute money columns matching the substring `total` — and ⭐ **`bill` carries ABSOLUTE money columns only, no rates.**
2. ⭐ **THE ONE NUMBER IN LE31 THAT IS *SUPPOSED* TO BE A COMPARISON IS FREE-STANDING.** ⭐ **`shift.variance` — ⭐ **and the parent's execution PROVES it is not derived: a second shift row was written with `opening_float = 100.00`, `counted_cash = 300.00` and `variance = 0.00`, and it was ACCEPTED and STORED. ⭐ **The two columns say the till was €200 up and the recorded verdict says it was exactly right.** ⭐ **A comparison with no baseline named and no rule that binds it to the numbers it compares.**
3. ⭐ **AND THE CORPUS ALREADY OWNS THAT ONE, WHICH IS WHY THIS SLICE EXCLUDES IT.** ⭐ **Feature 622 owns *"the shift's three money columns agree with nothing"*, filed as a `build`, and ⭐ **the 2026-12-24 brainstorm proved the same defect by execution.** ⭐ **So this slice does NOT claim it; it takes the COMPARISON-BASELINE RULE and leaves the shift alone.**
4. ⭐ **THE SHIPPED BACKEND HAS NO COMPARISON CODE AT ALL.** ⭐ **`expected` → **0 files**, `difference` → **0 files**, `ratio` → 3 files but ⭐ **all three are the word appearing in `requirements.txt`, `README.md` and `db.py` — and `db.py`'s hit is the word *"ratio"* inside an unrelated line.** ⭐ **`per_capita` → **0 files**.**
5. ⭐ **AND LE31 HAS NO SUPPLIER AND NO INGREDIENT FOR THE RULE TO ATTACH TO.** ⭐ **The parent's probe confirms the schema has no `ingredient|component|recipe|bom` column — ⭐ **and the corpus already recorded that *"LE31's stock is denominated in prepared-item units"* (feature 395) and *"LE31 has no recipe concept"* (feature 390).** ⭐ **So the demand for THIS rule in LE31 is not merely unmeasured — ⭐ **it has no subject.**

⭐ **THE CORPUS-WIDE OWNERSHIP RE-DERIVATION (parent-run, 2026-12-26, over 1,280 corpus files).**

| phrasing | files | what they are |
|---|---|---|
| `most recently bought` / `most recently purchased` / `latest invoice` / `current unit cost` | ⭐ **0** | — |
| `latest.{0,30}(vs\|versus).{0,30}(previous\|prior\|median)` (two-point comparison) | ⭐ **0** | — |
| `compare against target` | ⭐ **0** | — |
| `every check must read` / `each check must read` / `must read 0.00` | ⭐ **0** | — |
| `collections vs sales` | ⭐ **0** | — |
| `spike` / `price jump` / `unit price jumped` / `cost threshold` | **3** | ⭐ **feature 83** (`weighted-stock-cost-drift-watch`) is the only owner — ⭐ **and it is a DIFFERENT subject, baseline, threshold and bucket. ⭐ **The other two are feature 17's *"Cross-item correlations"* (a demand-forecast note) and the `smb-restaurant-ops-kit` sibling in the raw tree.** |
| `denominator` / `numerator` / `unit of measure` | 24 | ⭐ **feature 392** (*"Make LE31's unit of measure a stated thing"*), ⭐ **feature 423** (*"`party_size` is a denominator and an aggregator"*), ⭐ **feature 533** (the `spend_per_cover` KPI) — ⭐ **all about the UNIT or the AGGREGATOR, none about the BASELINE of a comparison** |

⭐ **THE NAME CHECK:** `juliepark9515` → **0 files**; `smb-restaurant-ops-kit` → **0 files**. ⭐ **The artifact has never been in the corpus.**

## Data model

⭐ **NO SCHEMA CHANGE. NO COLUMN. NO TABLE. NO MIGRATION. This slice is a vocabulary reference and nothing else.**

That is deliberate, and it is why the slice is cheap. The corpus's own precedent for this shape is feature 618 (the 2026-12-23 brainstorm), which changed no column either.

⭐ **WHAT THE CONTRACT RECORDS INSTEAD, so that a future implementer does not re-derive it:**

| thing | status today | what a future build would need | who owns that |
|---|---|---|---|
| a **baseline** (what a comparison is measured against) | ⭐ **DOES NOT EXIST** — ⭐ **no column, no helper, no vocabulary** | a named prior set and a stated rule for reducing it to one number | ⭐ **nobody — THIS IS THE GAP** |
| a **source rule** (where a "current" value comes from) | ⭐ **DOES NOT EXIST** | a rule that follows a relationship rather than a timestamp | ⭐ **nobody — THIS IS THE GAP** |
| a **comparison that says "up" or "off"** | ⭐ **DOES NOT EXIST** — ⭐ **the only candidate is `shift.variance`, and it is free-standing** | a comparison bound to its operands | ⭐ **feature 622 owns the shift defect** |
| a **rate / ratio / percentage** | ⭐ **DOES NOT EXIST** | ⭐ **`bill` carries absolute money only** | ⭐ **nobody** |
| a **supplier** | ⭐ **DOES NOT EXIST** | ⭐ **a supplier relationship, which §3.2 says requires an explicit decision** | ⭐ **feature 363's Open question records the supplier role as an owner decision** |
| an **ingredient / unit cost** | ⭐ **DOES NOT EXIST** | ⭐ **a recipe concept, which LE31 does not have** | ⭐ **features 390 and 395 record this** |

⭐ **DATA MODEL — WHAT IS NOT CHANGED:**

- ⭐ **`shift` is NOT restructured.** ⭐ **Its three money columns belong to features 536/567/575/578/597/609, and ⭐ **the row's survival to feature 613.**
- ⭐ **`bill` is NOT restructured.** ⭐ **Its money columns belong to features 391, 411, 420 and 457.**
- ⭐ **`menu_item` gains NO cost field.** ⭐ **Feature 19 and feature 74 own recipe and dish costing.**
- ⭐ **`stock_entry` is NOT restructured.** ⭐ **Feature 83 already records the `unit_cost_eur` idea on the ledger, and ⭐ **it owns it.**

## Implementation steps

⭐ **THERE ARE NO IMPLEMENTATION STEPS. THIS IS A `defer` VOCABULARY CONTRACT, AND THE HANDOFF SAYS SO IN THESE WORDS SO THAT A CODING AGENT CANNOT MISTAKE IT FOR A TICKET.**

For completeness, and only so the future implementer knows the order:

1. ⭐ **READ THE CONTRACT AND STOP.** ⭐ **There is no supplier, no ingredient, no unit cost and no baseline column. ⭐ **Nothing can be built on top of a shape with no subject.**
2. ⭐ **IF AND ONLY IF the owner decides LE31 has recipes and suppliers,** the order is: **recipe concept → ingredient unit cost → baseline rule → source rule → the comparison.** ⭐ **And the baseline and source rules must land WITH the first comparison, not after it — ⭐ **a comparison shipped before its baseline rule is a number with no "up" in it.**
3. ⭐ **DO NOT BUILD THE ARTIFACT'S TOOLKIT.** ⭐ **No dashboard, no what-if simulator, no CSV export, no chart, no menu-engineering matrix. ⭐ **Those belong to features 496, 377, 290 and 19.**
4. ⭐ **DO NOT ADD A SURFACE.** ⭐ **The waiter's screen and the cook's bot are the only two surfaces the charter names, and this slice adds neither.**
5. ⭐ **DO NOT TAKE ANY CODE FROM THE ARTIFACT.** ⭐ **It is MIT, so it is legally importable — ⭐ **but it is browser-only TypeScript with a synthetic dataset, and ⭐ **the transferable content is two sentences, not a codebase.**

## Telegram interaction

**None.** ⭐ **This is a vocabulary slice: no bot command, no waiter screen change, no owner surface.** ⭐ **The cook bot registers exactly two commands (`help`, `start_today`) — ⭐ **so this slice changes no interface.** ⭐ **If the owner later wants a `/cost_drift` command, that is a separate slice, and ⭐ **feature 83 already owns that idea, so it must cite 83 and this one.**

## Dependencies

- ⭐ **Feature 83** (`weighted-stock-cost-drift-watch`) — ⭐ **the nearest owner of the cost-drift concept and the sibling this slice must not restate.** ⭐ **Read it in full; it names the `unit_cost_eur` idea on the ledger.**
- ⭐ **Feature 622** (`le31-the-shift-s-three-money-columns-agree-with-nothing`, filed `build`) — ⭐ **the owner of the only comparison-shaped column in LE31.** ⭐ **This slice must NOT re-file it.**
- ⭐ **Feature 496** (`audit-ready-daily-export-with-financial-reconciliation-identities`) — ⭐ **the reporting surface where a stated identity would live.**
- ⭐ **Feature 500** (`v2-cross-ledger-voucher-register-as-the-single-reconciliation-surface`) — ⭐ **the single reconciliation surface; ⭐ **its own ordering constraint says it must land BEFORE 496.**
- ⭐ **Feature 418** (`m7mdbkr/rizq-dual-query-cross-check`) — ⭐ **the nearest owner of the *cross-check* rule. ⭐ **Read it and do not merge the two.**
- ⭐ **Feature 603** (`korekiran/restaurant-ai-agents`) — ⭐ **the corpus's one ratio rule, and the nearest owner of *"both sides of the ratio"*.** ⭐ **Read it.**
- ⭐ **Feature 390 / 395** — ⭐ **the recipe and the reserved/available/waste triad. ⭐ **Read them; they record that LE31 has no ingredient concept and that its denominators differ.**
- ⭐ **Feature 19 / 21 / 58 / 74** — menu engineering and dish costing. ⭐ **Read them; they own the adjacent analytics.**
- ⭐ **Feature 290** (`AlvaroVerona/prime-cost`) — ⭐ **the P&L / prime-cost / menu-engineering analytics vocabulary. ⭐ **Read it; do not duplicate it.**
- ⭐ **Feature 392** — the menu-item unit meaning. ⭐ **Read it; the artifact's own unit-alignment rule corroborates it.**
- ⭐ **Features 391 / 411 / 420 / 457** — the money derivations and the precision guard. ⭐ **Read them if a comparison over money is ever built.**
- ⭐ **Feature 363** — ⭐ **the supplier role's Open question, which records the supplier as an owner decision.**
- ⭐ **Charter §3.1** — explicit operational transitions; money never as binary floats. **Constraint.**
- ⭐ **Charter §3.2** — the fixed stack and the single-currency rule. **Constraint on any cost model.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. ⭐ **Does LE31 have recipes and ingredients at all?** ⭐ **Recorded default: NOT DECIDED HERE.** ⭐ **The reason is that features **390** and **395** already record that LE31 has no recipe concept and that its stock is denominated in prepared-item units — ⭐ **and a recipe model is a charter-sized decision, not a slice-sized one.**
2. ⭐ **Is the baseline a single prior or a reduced set?** ⭐ **Recorded default: A REDUCED SET — the artifact uses the MEDIAN of the priors.** ⭐ **The reason is the artifact's own formula, ⭐ **and the reason a median and not a mean is that a median is robust to one bad invoice, which a restaurant's supplier invoices will certainly contain.**
3. ⭐ **Does the source rule follow a timestamp or a relationship?** ⭐ **Recorded default: A RELATIONSHIP — *"the vendor you most recently bought that ingredient from."*** ⭐ **The reason is the artifact's own sentence, and the reason it is the interesting one: ⭐ **the current cost follows the BUYING RELATIONSHIP, so switching supplier changes the current cost without any invoice changing.**
4. ⭐ **What is the window for "prior"?** ⭐ **Recorded default: NOT DECIDED HERE.** ⭐ **The reason is that LE31 has no business date yet — ⭐ **feature 405 owns the service-day boundary and it is filed as a `build`, and ⭐ **feature 585 records the same dependency for a day-lock.**
5. ⭐ **Is a comparison a stored number or a derived one?** ⭐ **Recorded default: DERIVED.** ⭐ **The reason is the corpus's own convention — ⭐ **features 374 and 457 exist because a stored number with no derivation cannot be explained, and ⭐ **a comparison that cannot be recomputed is exactly the defect this pick is about.**
6. ⭐ **Does this become a corpus-wide "every comparison names its baseline" policy?** ⭐ **Recorded default: NO — this slice is the supplier-price comparison only.** ⭐ **The reason is the corpus's convention: each instance of a pattern is filed as its own slice with its own evidence, ⭐ **and the corpus already has a *derivation* family (391, 374, 457) that this must not be confused with.**

## Why this matters

⭐ **THE CORPUS'S OWN FAILURE MODE IS A NUMBER WITH NO "UP" IN IT — AND IT KEEPS FINDING IT.** ⭐ **Feature 465 records the tip the screen shows differing from the tip the ledger stores; ⭐ **feature 480 records the displayed tip and the recorded tip differing by €4.40; ⭐ **feature 509 records the menu saying 18 and the cook transcript saying 20; ⭐ **feature 428 records the average dwell silently dropping an open visit. ⭐ **Every one of those is a case where a figure was presented without the thing it should be checked against.**

⭐ **A COMPARISON IS THE SHARPEST VERSION OF THAT CLASS, BECAUSE IT ADDS A SECOND NUMBER AND MAKES THE FIRST ONE LOOK MEANINGFUL.** ⭐ **An absolute figure is at least a figure; ⭐ **"18% up" is a claim about a change, and a change without a named baseline is a claim with no witness.**

⭐ **AND THE ARTIFACT'S OWN FORMULAS ARE A MODEL OF THE DISCIPLINE THE CORPUS WANTS.** ⭐ **Eight formulas, each named, each with its operands stated, so that a reader can recompute any of them. ⭐ **That is exactly the property features 411, 457 and 480 are about — a number that cannot be checked against the rule that produced it.**

⭐ **THE COST OF GETTING IT WRONG IS AN OWNER WHO CANNOT ACT.** ⭐ **The owner sees *"tomato +18%"* and raises the price on the next menu. ⭐ **If the baseline was the most recent invoice and that invoice was a one-off, the price is wrong and the restaurant's margin is wrong, and ⭐ **nothing in the system records which comparison was made, so the mistake repeats every week.**

⭐ **AND THE CONTRACT IS HONEST ABOUT ITS OWN WEAKNESS, WHICH IS THE POINT.** ⭐ **The artifact's data is synthetic, for a fictional restaurant, in a domain (ingredient cost) where LE31 has no schema at all. ⭐ **The demand is INFERRED and the confidence is LOW, and ⭐ **the gate says so in those words rather than dressing the artifact up as evidence of a real restaurant's pain.**

## Evidence

- ⭐ **THE EXECUTION:** `/opt/data/le31_parent_execute_2026-12-26.py`, run against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file. ⭐ **Re-runnable; its exit code is load-bearing.** ⭐ **27 checks, 23 passed, 4 failures — and the 4 failures ARE the findings** (no identifier-allocation concept, no reconciliation/difference concept, no payment state, no external payment reference).
- ⭐ **THE OWNERSHIP SWEEPS:** `/opt/data/le31_parent_sweep_2026-12-26.py` (32 targeted sweeps over 1,296 corpus files) and `/opt/data/le31_parent_sweep2_2026-12-26.py` (the decisive per-candidate adjudication, every hit's matching line printed for reading).
- ⭐ **THE RAW FETCHES:** `/tmp/le31-daily-2026-12-26/` — ⭐ **324 body records, 0 orphans, 0 phantoms, 0 byte mismatches, 98,759,022 bytes.** ⭐ **The anti-fabrication canary returns 0 token matches over every raw file.**
- ⭐ **THE ARTIFACT:** `juliepark9515/smb-restaurant-ops-kit`, direct-GET'd by the parent — ⭐ **detail body `/tmp/le31-daily-2026-12-26/gh/repos/juliepark9515__smb-restaurant-ops-kit.json`, README `/tmp/le31-daily-2026-12-26/gh/readmes/juliepark9515__smb-restaurant-ops-kit.md` (4,910 B, read end to end).** ⭐ **MIT ✓ §3.2, ★0/⑂0, TypeScript, created 2026-12-23 AND pushed 2026-12-23.**
- **The corpus reads:** features **83** (cost drift), **622** (the shift's money columns), **496** / **500** (the reconciliation surfaces), **418** (the cross-check), **603** (both sides of the ratio), **390 / 395** (no recipe, the triad), **19 / 21 / 58 / 74** (menu engineering and costing), **290** (the P&L vocabulary), **392** (unit meaning), **391 / 411 / 420 / 457** (the money derivations), **363** (the supplier role), **405** (the service day), **585** (the day-lock).
- ⭐ **THE PARENT'S OWN OWNERSHIP RE-DERIVATION** on 2026-12-26, over the whole corpus (**1,280 files**): ⭐ *"most recently bought"* → **0**; ⭐ *"latest invoice"* → **0**; ⭐ *"current unit cost"* → **0**; ⭐ *"two-point comparison"* → **0**; ⭐ *"compare against target"* → **0**; ⭐ **the name `juliepark9515` → 0 files.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The cost-drift threshold and the weighted-average cost basis** — feature **83**.
- ⭐ **The shift's free-standing variance** — ⭐ **feature **622** (filed as a `build`), with features 613, 536/567/575/578/597/609/391/528/426/513/544 around it.
- ⭐ **The audit-ready export with reconciliation identities** — feature **496**; ⭐ **the single reconciliation surface** — feature **500**.
- ⭐ **The dual-query cross-check** — feature **418**.
- ⭐ **The ratio exclusion on both sides** — feature **603**.
- ⭐ **The P&L / prime-cost / menu-engineering analytics** — feature **290**; ⭐ **menu engineering and dish costing** — features 19/21/58/74.
- ⭐ **The recipe and the reserved/available/waste triad** — features **390** and **395**.
- ⭐ **The unit-alignment rule, which this artifact corroborates** — feature **392**.
- ⭐ **The supplier role's open question** — feature **363**.
- ⭐ **`Manali-Aranke/food-waste-india`** (licence NONE, Python, ★0, created 2026-12-24 / pushed 2026-12-25) — ⭐ **its two-measures rule (*"Report both measures side by side. A total alone ranks countries by population."*) is a NATIONAL-tonnes rule, not a restaurant-operations mechanism, and ⭐ **the corpus's nearest owner is feature **603**. Recorded, not picked.**

⭐ **The other two picks of this pass** — ⭐ **feature 625 (the late-arrival flag)** and ⭐ **feature 626 (the valid-set refusal and the alias).**
