# HANDOFF — juliepark9515-smb-restaurant-ops-kit-mit-typescript-react-vite-spike-percent-latest-unit-cost-minus-median-prior-unit-cost-v1-comparison-baseline-and-source-vocabulary

> **Slice contract for the coding agent.** Produced by the LE31 daily-research pass of **2026-12-26**, **Pick C**.
>
> **Feature file**: `features/627-juliepark9515-smb-restaurant-ops-kit-mit-typescript-react-vite-spike-percent-latest-unit-cost-minus-median-prior-unit-cost-v1-comparison-baseline-and-source-vocabulary.md`
>
> **Active feature path**: `/opt/data/le31_mmm3_research_work/features/627-juliepark9515-smb-restaurant-ops-kit-mit-typescript-react-vite-spike-percent-latest-unit-cost-minus-median-prior-unit-cost-v1-comparison-baseline-and-source-vocabulary.md`
>
> **LE31 feature gate verdict**: ⭐ **`defer`** — **PARKING-LOT REFERENCE, NOT A TICKET.** ⭐ **The failed or uncertain check is stated BEFORE the decision, per the gate: check 1 (raison d'être) **FAILS as a build**, and ⭐ **this is the WEAKEST of the three picks** — the pain is **INFERRED** and the confidence is **LOW**: *"When the owner reads that an ingredient's price jumped, the owner wants to know what it jumped against and where the current price came from, but struggles because LE31 has no baseline vocabulary and no supplier, so that '18% up' is a number with no 'up' in it."* ⭐ **LE31 has NO ingredient, NO supplier and NO unit cost — features 390 and 395 already record that — so this rule has no subject.** Evidence class **OBSERVED** for the mechanism (read verbatim from the in-window README; the LE31-side gap proved by EXECUTION against LE31's real `backend/app/models.py`). See the feature file's *Description* / *Why this matters* and the gate table in `/opt/data/le31-daily-research-2026-12-26.md`.
>
> ⭐ **⚠️ THE ARTIFACT'S DATA IS SYNTHETIC AND THIS CONTRACT SAYS SO:** ⭐ *"The repo ships with a 90-day synthetic dataset for a fictional fast-casual restaurant, **Harbor & Spice Kitchen**, plus three fictional suppliers."* ⭐ **So it is evidence about a way of writing software, not about a real restaurant.**
>
> **Report**: `/opt/data/le31-daily-research-2026-12-26.md`
> **Raw fetches**: `/tmp/le31-daily-2026-12-26/` — 324 body files, 98,759,022 bytes, 0 orphans, 0 phantoms, 0 byte mismatches; the anti-fabrication canary returns 0 token matches over every raw file.
> **Parent probe**: `/opt/data/le31_parent_execute_2026-12-26.py` — re-runnable, exit code load-bearing.

## Trigger policy

⭐ **This is a `defer` contract. The external coding agent is NOT authorised to implement this slice, and MUST NOT write code for it.**

⭐ **The deliverable of this slice is the two documents beside it — this handoff and `features/627-…`. ⭐ **If you are reading this expecting a task, you are reading the wrong thing: there is no implementation, and the handoff exists precisely so that you STOP.**

**What the agent MAY do, and should do without further scoping:**

1. **Read the feature file (`features/627-…`) and this handoff.** That is the whole task.
2. Load **`le31-conventions`** — §3.1 (explicit state transitions; money never as binary floats), §3.2 (the fixed stack; the single-currency rule), §3.4, the truth invariant, and the **seven-check feature gate**.
3. Load **`le31-v1-feature-pattern`** — the contract shape, the slicing rules, and the *Definition of Done*.
4. Load **`le31-feature-pipeline`** and **`le31-handoff-spec`** — this is a `v1` bucket slice and the artefacts must land where the pipeline expects them.
5. ⭐ **Read `features/83-weighted-stock-cost-drift-watch` FIRST.** ⭐ **Feature 83 owns the cost-drift concept, the `unit_cost_eur` idea on the ledger and the threshold — ⭐ **and this slice must NOT restate any of them.** ⭐ **Its baseline is a different one: a *week-over-week weighted average per menu item*, not the *median of priors for one supplier's unit price*.**
6. ⭐ **Read `features/622-le31-the-shift-s-three-money-columns-agree-with-nothing` — ⭐ **it is filed as a `build` and it owns the ONLY comparison-shaped column in LE31 (`shift.variance`). ⭐ **This slice must not re-file it.**
7. ⭐ **Read `features/496-audit-ready-daily-export-with-financial-reconciliation-identities` and `features/500-v2-cross-ledger-voucher-register-as-the-single-reconciliation-surface`.** ⭐ **496 owns the reporting surface where a stated identity would live; ⭐ **500's own ordering constraint says it must land BEFORE 496.**
8. ⭐ **Read `features/418-m7mdbkr-rizq-dual-query-cross-check`.** ⭐ **That is the CROSS-CHECK rule — *"derivable twice, by two independently written derivations"* — ⭐ **which is a different question from *"measured against what"*, and the corpus owns the first.**
9. **Record, in one line, that this slice's rule is the comparison's baseline and source, and that 83 owns the drift threshold and 622 owns the shift's variance.**

**What the agent MUST NOT do** — each of these is another feature's territory, and widening into any of them is a defect, not initiative:

- ⭐ **Write ANY code for this slice.** ⭐ **No helper, no column, no table, no route, no bot command, no chart, no export, no test.** ⭐ **The verdict is `defer` and the deliverable is documentation.**
- ⭐ **Touch `shift`, `shift.variance`, or any of the shift's money columns.** ⭐ **Features 613, 536/567/575/578/597, 609, 391, 528, 426, 513, 544 and **622** own them.**
- ⭐ **Restate the cost-drift threshold or the weighted-average cost basis.** ⭐ **Feature 83 owns both.**
- ⭐ **Add a `unit_cost_eur` column to `stock_entry`.** ⭐ **Feature 83 already records that idea on the ledger.**
- ⭐ **Add an ingredient, a supplier, a recipe, a BOM or a unit-cost concept.** ⭐ **LE31's stock is denominated in PREPARED-ITEM units; ⭐ **features 390 and 395 record that LE31 has no recipe concept, and ⭐ **a supplier role is an explicit owner decision (feature 363's Open question).**
- ⭐ **Build the artifact's toolkit** — a dashboard, a what-if simulator, a CSV export, a chart, a menu-engineering matrix, a P&L or prime-cost view, a Monte-Carlo forecast. ⭐ **Features 496, 377, 290 and 19 own those.**
- ⭐ **Add a recipe-costing or menu-engineering rule.** ⭐ **Features 19, 21, 58 and 74 own those.**
- ⭐ **Change `bill.total_paid`, `bill.total_due`, `bill.subtotal_items` or `bill.subtotal_tax`.** ⭐ **Features 391, 411, 420 and 457 own them.**
- ⭐ **Introduce Alembic, write a migration, add an `alembic` dependency, an `alembic.ini` or a `migrations/` directory**, or change `PROJECT_CHARTER.md`.
- ⭐ **Add a new pip dependency, or take any code from the artifact.** ⭐ **The artifact is browser-only TypeScript; ⭐ **the transferable content is two sentences, not a codebase.**

**Disambiguation**: this slice is about **the baseline a comparison names and the source its current value comes from**. It is **not** about the cost-drift threshold (83), the shift's variance (622), the audit-ready export (496), the reconciliation register (500), the dual-query cross-check (418), the ratio exclusion (603), menu engineering (19/21/58/74), the P&L vocabulary (290), the unit meaning (392), the no-dependency analytics surface (377), or the recipe and the reserved/available/waste triad (390/395).

## Frozen contract

**The one thing this contract exists to make true:** *a comparison states what it is compared against and where its current value came from, so that a reader can recompute it instead of trusting it.*

Concretely, after this slice lands — **which means after this DOCUMENT lands, because there is no code**:

1. ⭐ **The baseline-naming rule is written down:** *a comparison states what it is measured against, and the baseline is named precisely enough to be recomputed.*
2. ⭐ **The source-naming rule is written down:** *a "current" value states where it came from, and where it came from is a RELATIONSHIP, not merely the most recent record.* ⭐ **The artifact's rule is *"the vendor you most recently bought that ingredient from"* — ⭐ **so switching supplier changes the current cost even though no invoice changed.**
3. ⭐ **The "the baseline is not the last one" rule is written down:** ⭐ **a single prior is one sample; a **median** of priors is a population, and it is robust to one bad invoice — ⭐ **which a restaurant's supplier invoices will certainly contain.**
4. ⭐ **The recomputability rule is written down:** *a stated percentage carries the formula that produced it.*
5. ⭐ **The boundary against feature 83 is stated:** ⭐ **83 owns the drift threshold and the weighted average; this slice owns the BASELINE and the SOURCE, and must not restate 83's rule.**
6. ⭐ **The boundary against feature 622 is stated:** ⭐ **622 owns `shift.variance`'s free-standing-ness; this slice takes the comparison rule and leaves the shift alone.**
7. ⭐ **The boundary against feature 418 is stated:** ⭐ **a CROSS-CHECK asks whether two derivations agree; a BASELINE asks what a single derivation is measured against.**
8. ⭐ **The boundary against feature 496 / 500 is stated:** ⭐ **those are REPORTING surfaces; today is about what the comparison names.**

**The prohibition:** ⭐ **stating a comparison without naming its baseline.** ⭐ **"18% up" with no witness is a claim, not a fact — ⭐ **and the corpus's own failure mode is exactly this: feature 480 records a displayed tip and a recorded tip differing by €4.40, feature 509 records the menu saying 18 and the cook transcript saying 20, feature 428 records the average dwell silently dropping an open visit.**

### The 83 and 622 boundaries — resolve before any future implementation

⭐ **Feature 83** is a **`v2 owner-pains`** pick with a *different subject* (a menu item's weighted-average ingredient cost), a *different baseline* (last week), a *different threshold* (10%) and a *different bucket*. ⭐ **Feature 622** is a **`build`** that owns `shift.variance`'s freedom. ⭐ **So this slice's future build must land AFTER 83's cost model exists and must NOT touch `shift` at all — ⭐ **and if a future implementer finds themselves adding a `variance` guard, they are in 622's territory and have misread the trigger policy.**

⭐ **The rule this slice records:** ⭐ **the baseline and the source rules must land WITH the first comparison, not after it — ⭐ **a comparison shipped before its baseline rule is a number with no "up" in it.**

## Files to touch

⭐ **NONE. This slice touches no source file.** The two files this slice produces are:

| file | what it is |
|---|---|
| `features/627-juliepark9515-smb-restaurant-ops-kit-mit-typescript-react-vite-spike-percent-latest-unit-cost-minus-median-prior-unit-cost-v1-comparison-baseline-and-source-vocabulary.md` | the feature contract (v1 template) |
| `specs/juliepark9515-smb-restaurant-ops-kit-mit-typescript-react-vite-spike-percent-latest-unit-cost-minus-median-prior-unit-cost-v1-comparison-baseline-and-source-vocabulary-HANDOFF.md` | this slice contract |

⭐ **If you find yourself about to edit anything under `backend/`, `features/` (other than 627) or `specs/` (other than this file), you have misread the trigger policy. Stop.**

## Verification protocol

Reference: **`coding-agent/skills/le31-verification-protocol/SKILL.md`** in this repository, and the *Definition of Done* in `skills/le31-v1-feature-pattern/SKILL.md`.

⭐ **For a `defer` slice the verification protocol is a DOCUMENT check, not an execution check.** ⭐ **The agent must confirm, and state in its commit message:**

1. ⭐ **The feature file exists at the stated path** and contains all ten required headings: Goal / Scope / Out of scope / Description / Data model / Implementation steps / Telegram interaction / Dependencies / Open questions / Why this matters.
2. ⭐ **This handoff exists at the stated path** and its *Trigger policy* says `defer` in those words — ⭐ **so that no future agent mistakes it for a ticket.**
3. ⭐ **The feature file states the gate verdict `defer`, names the failed check (check 1, raison d'être) before the decision, ⭐ **and states that this is the WEAKEST of the three picks with confidence LOW.**
4. ⭐ **The feature file's *Data model* says "NO SCHEMA CHANGE" and the *Implementation steps* section says there are no implementation steps.**
5. ⭐ **The feature file records the artifact's SYNTHETIC dataset** — ⭐ **that it is evidence about a way of writing software, not about a real restaurant.**
6. ⭐ **No file under `backend/` was modified.** ⭐ **Run `git diff --stat` and show it is empty for `backend/`.**
7. ⭐ **The commit message states that this is a vocabulary-only `defer` slice and that no code was written.**

⭐ **Do NOT attempt to exercise a waiter, cook or owner path.** ⭐ **There is no behaviour to exercise: nothing changed.**

⭐ **⚠️ WHAT WAS NOT EXERCISED, AND IT IS RECORDED RATHER THAN SMOOTHED OVER:**
- ⭐ **Postgres was NOT exercised.** ⭐ **`psycopg` is not importable in `/opt/data/le31-verify-venv-2026-12-10`, so every row in the probe is proved from the DDL rendering and SQLite dialect behaviour.**
- ⭐ **The shipped backend has no owner-analytics surface, no recipe, no supplier and no cost model** — ⭐ **so the comparison this slice records has no subject and no consumer, and the defect it generalises is **LATENT, not corrupting**.**
- ⭐ **The manifest for the raw fetches carries no `sha256` field**, so no hash reconciliation was possible and none is claimed.

## Rollback path

⭐ **Fully reversible, and trivially so.**

1. ⭐ **Disable path:** delete `features/627-…` and `specs/…-HANDOFF.md`. ⭐ **That is the entire rollback — there is no code, no schema change, no dependency, no configuration and no data.**
2. ⭐ **Rollback cost:** zero. ⭐ **No migration to reverse, no row to reconcile, no stored value to migrate, and no existing comparison to invalidate.**
3. ⭐ **Retained data:** none.
4. ⭐ **What remains safe if removed:** ⭐ **everything. ⭐ **LE31's schema, its routes, its bot and its ledger are untouched by this slice.**
5. ⭐ **Reversibility verdict:** ⭐ **the slice is reversible by construction, because a `defer` slice is a document and documents do not change the system.**

## Mandatory LE31 skill list

⭐ **The external agent MUST load these before touching anything, and MUST mirror this contract back before proceeding.**

| skill | path | why it is mandatory |
|---|---|---|
| **`le31-conventions`** | `skills/le31-conventions/SKILL.md` | ⭐ **the seven-check feature gate, the hard invariants (§3.1 money never as binary floats, §3.2 the fixed stack and single currency), and the truth invariant — ⭐ **and its *Common Pitfall* #2: *"Treating research novelty as user demand"* — ⭐ **which is exactly why this slice's demand is INFERRED and its confidence LOW.** |
| **`le31-v1-feature-pattern`** | `skills/le31-v1-feature-pattern/SKILL.md` | ⭐ **the contract shape, the slicing rules, the *Definition of Done*, and ⭐ **the pitfall *"Adding v2 convenience during v1 implementation"* — ⭐ **relevant here because feature 83 is a `v2 owner-pains` pick and this slice must not drag v2 into v1.** |
| **`le31-feature-pipeline`** | `skills/le31-feature-pipeline/SKILL.md` | ⭐ **where the artefacts must land, and ⭐ **line 33's rule on the three existing projects — *"do **not** silently invent a project, and do **not** report a project attachment that did not happen"* |
| **`le31-handoff-spec`** | `skills/le31-handoff-spec/SKILL.md` | ⭐ **the trigger policy, the frozen-contract discipline (*"Do not silently change the slice, scope, or verification path"*), and the mandatory-inputs checklist — ⭐ **including *"a Linear task ID or equivalent durable identifier"* |
| **`le31-research`** | `skills/le31-research/SKILL.md` | ⭐ **the evidence discipline — ⭐ ***"Do not claim a blocked page was read"*, *"Hiding blocked sources or empty results"*, and *"Treat zero-result searches as nulls only after several relevant query families"* |
| **`le31-verification-protocol`** | `coding-agent/skills/le31-verification-protocol/SKILL.md` | ⭐ **the verification steps named above, and ⭐ **the rule that a verification result must be OBSERVED, not asserted |
| **`le31-coding-agent-brief`** | `skills/le31-coding-agent-brief/SKILL.md` | ⭐ **the paste-in prompt this handoff is designed to become |
| **`development`** | `hermes/skills/software-development/development/SKILL.md` | ⭐ **the generic coding pipeline, ⭐ **for the day this slice's verdict changes from `defer` to `build`** |

⭐ **The corpus reads the agent must open before it writes a word:** ⭐ **features **83** (cost drift), **622** (the shift's money columns), **496** / **500** (the reconciliation surfaces), **418** (the cross-check), **603** (both sides of the ratio), **390 / 395** (no recipe, the triad), **19 / 21 / 58 / 74** (menu engineering and costing), **290** (the P&L vocabulary), **392** (the unit meaning), **377** (the no-dependency analytics surface), **391 / 411 / 420 / 457** (the money derivations), **363** (the supplier role), **405** (the service day), **585** (the day-lock).**

## Durable identifier

⭐ **Linear sub-issue: NOT CREATED — the Linear write endpoint returned HTTP 400 `invalid_request` (*"You've exceeded the free issue limit for this workspace"*), requestId `a6fe35b85c06d2e7`.** ⭐ **The response carried NO `data` field, so NO issue exists and NO project attachment occurred.**

⭐ **INTENDED** issue (per `le31-feature-pipeline/SKILL.md` line 33 — `le31 v1 — Core MVP` P-HMM-3, label `Feature`, state `Backlog`):

> **Title:** `Feature 627 — juliepark9515/smb-restaurant-ops-kit: a comparison must name its baseline and its source (defer, v1)`
> **Project:** `le31 v1 — Core MVP` (P-HMM-3) · **Label:** `Feature` · **State:** `Backlog` · **Parent:** `Research 2026-12-26 — daily`
> **Fallback payload:** `/opt/data/le31-daily-research-2026-12-26.linear-fallback.json`

⭐ **Read endpoints re-verified live on 2026-12-26:** ⭐ `list_projects` confirms exactly **3** projects and that **`le31 v2 owner-pains` / `le31 v2-AI` DO NOT EXIST**; ⭐ `list_issue_labels` confirms `Feature` = `972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`; ⭐ `list_issue_statuses` confirms `Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc` and `Backlog` = `163430e6-5241-44f2-b3b5-723919a091fe`; ⭐ `list_issues` shows the newest issue in the workspace is still **HMM-275** from 2026-09-18 — ⭐ **no issue was created today.**

⭐ **The equivalent durable identifier available today is the slug itself:** ⭐ `juliepark9515-smb-restaurant-ops-kit-mit-typescript-react-vite-spike-percent-latest-unit-cost-minus-median-prior-unit-cost-v1-comparison-baseline-and-source-vocabulary`, ⭐ **carried in `features/627-…` and in `/opt/data/INDEX.md`.**

## Sign-off gap

⭐ **This handoff is complete for a `defer` slice and carries no open blocker.** ⭐ **The agent must mirror the frozen contract back before it finishes, and the mirror is exactly this:**

> *A comparison states what it is measured against and where its current value came from; the baseline is named precisely enough to be recomputed and is not merely "the last one"; the current value follows a relationship rather than a timestamp; a stated percentage carries the formula that produced it. Feature 83 owns the drift threshold and the weighted average, 622 owns the shift's variance, 496 and 500 own the reporting surfaces, and 418 owns the cross-check — which is a different question from "measured against what". There is no code, no schema change and no surface, and the slice is reversible by deleting two documents.*

⭐ **Two items are OWNER decisions that this contract records rather than makes, and the agent must not decide either:**
1. ⭐ **Whether LE31 has recipes and ingredients at all** (recorded default: not decided here — ⭐ **features 390 and 395 record that it does not, and a recipe model is a charter-sized decision).
2. ⭐ **What the window for "prior" is** (recorded default: not decided here — ⭐ **feature 405 owns the service-day boundary and it is filed as a `build`).

⭐ **If the owner later decides to build this, the slice must be re-gated** — ⭐ **the gate's own rule is that a material scope change re-runs the seven checks, and ⭐ **the pass that produced this contract explicitly did not pre-empt that decision.**
