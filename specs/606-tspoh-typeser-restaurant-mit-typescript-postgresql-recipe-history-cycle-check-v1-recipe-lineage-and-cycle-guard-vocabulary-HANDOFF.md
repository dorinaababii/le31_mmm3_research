# le31-recipe-lineage-and-cycle-guard — HANDOFF

> **Slice contract for the external coding agent.**
> **⭐ THIS SLICE IS A `defer` ARTIFACT. A CODING AGENT MUST NOT IMPLEMENT IT.** ⭐ Read *Frozen identifiers* and *⭐ READ THIS BEFORE ORDERING ANY OTHER WORK* first.

## Frozen identifiers (do not rename)

- **Feature contract:** `/opt/data/le31_mmm3_research_work/features/606-tspoh-typeser-restaurant-mit-typescript-postgresql-recipe-history-cycle-check-v1-recipe-lineage-and-cycle-guard-vocabulary.md`
- **Slug:** `tspoh-typeser-restaurant-mit-typescript-postgresql-recipe-history-cycle-check-v1-recipe-lineage-and-cycle-guard-vocabulary`
- **Spec file:** `specs/606-tspoh-typeser-restaurant-mit-typescript-postgresql-recipe-history-cycle-check-v1-recipe-lineage-and-cycle-guard-vocabulary-HANDOFF.md`
- **Feature number:** 606
- **Source artifact:** `tspoh/TypeSer-restaurant` — https://github.com/tspoh/TypeSer-restaurant
- **Bucket:** **v1** (architecture vocabulary) · **Verdict:** **`defer`** (parking-lot) · **Evidence class:** OBSERVED (mechanism read verbatim from the in-window README; ⭐ **the LE31-side gap OBSERVED BY EXECUTION**)
- **Parent report:** `/opt/data/le31-daily-research-2026-12-21.md`
- **Linear:** **[linear: blocked]** — the write endpoint returned `HTTP 400 invalid_request` (*"You've exceeded the free issue limit for this workspace."*), requestId `a6d4f1e5f8cd1e32`; ⭐ **the sub-issue was NEVER ATTEMPTED.** Fallback: `/opt/data/le31-daily-research-2026-12-21.linear-fallback.json`. **Intended project: `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

⭐ **THERE IS NO WORK TO ORDER.** This is a **vocabulary reference**, not a slice to build.

Per `le31-feature-pipeline/SKILL.md` §*Hard rules*: *"If the pick fails the gate, do not write a contract; report rejection instead."* ⭐ **This handoff exists as the record of that rejection, with the vocabulary attached.**

**The gate verdict was `defer`, and the failed check is check 1 (raison d'être):** the pain is **inferred**, not observed — no LE31 operator has asked for recipe costing, and ⭐ **LE31 has no recipe model, no ingredient model and no cost model at all**, ⭐ **which the parent's execution transcript proves:** 10 shipped tables, **zero** matching `recipe|ingredient|bom`, a `MenuItem` with **no foreign keys**, and a `StockEntry` that points at `Batch` only.

⭐ **BUT THIS IS THE PICK OF THE DAY WITH THE STRONGEST "CHEAP NOW, EXPENSIVE LATER" ARGUMENT, and the reason is specific:** ⭐ **a nested-recipe model without a cycle guard is an unbounded expansion with a database in the middle of it. ⭐ **If LE31 ever grows a recipe model from the flat vocabulary it already has (features 74, 153, 165, 390, 599), ⭐ **the cycle guard and the recipe history must be designed INTO that first change — ⭐ **not added after the first nested recipe has already been posted.**

⭐ **If you were asked to implement this slice, the correct response is to stop and read the feature contract's *Scope* and *Implementation steps*.** Both say the same thing: there is no implementation, and the steps are a **record**, not a plan.

⭐ **In particular: do NOT add a `recipe` table, an `ingredient` table, a recipe-history table, a cost column, or a cycle check.** ⭐ **LE31 has no recipe and no ingredient, and ⭐ **the flat-vs-nested question is the owner's, and it comes first.**

## LE31 feature-gate verdict (recorded)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | ⭐ **FAILS as a build** — inferred pain, no operator request. ⭐ **LE31 has no recipe/ingredient/cost model at all (proved by execution)**, so there is no surface to attach this to. Links to features 74, 153, 165, 390, 599. |
| 2 | Viability | PASS — a document is operable by the owner with no hidden administration. |
| 3 | Practicable and confidence | PASS for a document. ⭐ **For a build: the stack fit is partial (Postgres ✓, Python ✓ — the artifact is TypeScript and LE31 adopts no code). ⭐ **Named rabbit hole: the cycle check is a WRITE-side guard and must fire at recipe-edit time, which needs a recipe table and a validation trigger — neither of which exists.** |
| 4 | Conflict | ⭐ **A GENUINE TENSION, recorded not resolved.** ⭐ **Features 74/165/390/599 all assume a FLAT recipe; a nested-recipe model changes their mechanism. ⭐ **Separately: where a derived cost is stored is unresolved across the corpus's 33 food-cost files, and a derived value in a rewritable column is the defect class features 586–604 describe.** |
| 5 | Outcome, appetite, scope | v1 (vocabulary). **Time worth spending: ≤ 1 hour — one document.** |
| 6 | Cost to operational value | Pain frequency **unmeasured** for LE31 — ⭐ **there is no cost the owner currently reads, because there is no cost model.** ⭐ **The artifact's mechanism is OBSERVED; LE31's pain is not.** Cost **≈ 0**. |
| 7 | Circuit breaker and reversibility | **Fully reversible** — one markdown file; no code, schema or dependency change. Disable path: delete the file. Rollback cost: zero. Retained data: none. |
| | **Decision** | ⭐ **`defer`** — ⭐ **filed rather than dropped, because the guard must exist BEFORE the nested-recipe feature, not after.** |

## Mandatory LE31 skill list (load these first)

1. `le31-conventions` — the seven-check gate, the hard invariants (⭐ **especially §3.2's stack/architecture commitment and §3.3's state discipline**), and the source-of-truth order. **Read the *Feature gate* section in full.**
2. `le31-daily-research` — the pass shape and the report section shape.
3. `le31-feature-pipeline` — the bucket decision and the `defer` rule.
4. `le31-v1-feature-pattern` — the v1 contract shape.
5. `le31-handoff-spec` — this document's required inputs and outputs.
6. `le31-research` — the evidence rules.

⭐ **If any of these are not in the skill index, read them from the repo:** `/opt/data/le31_mmm3_research_work/skills/<name>/SKILL.md`. ⭐ **This has been true on 10 consecutive passes** — the loader's registry is out of sync with the repo. ⭐ **On 2026-12-21 all four cron-named skills were reported "not found and skipped", and all four were read from disk; ⭐ **skipping them would have dropped the entire seven-check gate from the pass.**

## Files the slice touches

**None. This slice touches no file in `backend/`, no model, no router, no bot command, and no front-end asset.**

| Path | Change |
|---|---|
| `features/606-<slug>.md` | **NEW** — the contract (written). |
| `specs/606-<slug>-HANDOFF.md` | **NEW** — this document (written). |
| `INDEX.md` | **ROW ONLY** — one row recording the pick, the feature path and the Linear reference. |
| `backend/**` | ⭐ **NOTHING.** |
| `index.html` | ⭐ **NOTHING.** |
| `PROJECT_CHARTER.md` | ⭐ **NOTHING.** ⭐ **Especially not §3.2's stack commitment nor §3.3's state discipline — the tensions are recorded, the charter is not amended.** |

## Endpoints and contracts added

**None.** No API route, no bot command, no Telegram interaction, no table, no column, no constraint, no migration, no dependency.

⭐ **Note the shape of the recorded vocabulary, because it is deliberate: ⭐ **this slice's vocabulary maps onto NOTHING in LE31's database.** ⭐ **LE31 has no recipe, no ingredient and no cost — ⭐ **which is why the contract's *Data model* section contains a pseudo-schema marked `NOT A SCHEMA` rather than a migration.**

## Telegram interaction

**None.** ⭐ **Recorded for the future only, and it is a real constraint rather than an afterthought:** ⭐ **a recipe cost is an OWNER's number, not a cook's and not a waiter's.** ⭐ **Any such surface belongs to an owner surface, which LE31 does not have today. ⭐ **And note the corpus's own lesson from feature 601: ⭐ **the waiter screen currently shows a stock counter that no ledger row produces — ⭐ **a cost on a Telegram screen today would be exactly that defect.**

## Verification protocol reference

⭐ **For a `defer` artifact there is no executable verification. The verification is a **read-back**, and it is the parent's, already done:**

1. **Read the feature contract** and confirm it states, in *Scope*, that it adds nothing to `backend/`.
2. **Confirm the *Data model* section's block is labelled `NOT A SCHEMA`** and that the surrounding text says it is recorded vocabulary, not a plan.
3. **Confirm the *Implementation steps* section opens with "There is no implementation."** and that step 1 is **"Answer the flat-vs-nested question FIRST."**
4. ⭐ **Confirm the HANDOFF's *⭐ READ THIS BEFORE ORDERING ANY OTHER WORK* section says a coding agent must not implement it.**
5. ⭐ **Confirm the execution transcript is present in the contract's *Description*** and that it shows: **10 tables, `tables matching recipe|ingredient|bom: []`, `MenuItem foreign keys: []`, `StockEntry FKs: [(['batch_id'], 'batch')]`,** and the cost-shaped column list `['menu_item.unit_price','order_item.unit_price','shift.variance']`. ⭐ **This is the load-bearing evidence of the whole pick and it must be re-runnable via `/opt/data/le31_observe_2026-12-21.py`.**
6. ⭐ **Confirm the uniqueness sweep result is stated** — the parent's sweep over **1,239** corpus files for `recipe.{0,30}(cycle|cyclic|self.?refer|recursi)|ingredient.{0,20}cycle` returned **0 hits**, and the sweep for `recipe.{0,25}(version|history|revision)|retroactive.{0,20}recipe` returned **7 hits, all read in full** and all describing a flat or versioned recipe.
7. ⭐ **Confirm the README quotes carry their line numbers** (3, 5, 19–23, 25–29, 98, 111–117, 113) and that the artifact's figures are attributed to the artifact.
8. ⭐ **Confirm the anti-fabrication canary result is stated** — **zero** `LE31` hits across every source family in `/tmp/le31-daily-2026-12-21/`.

⭐ **Do not write a test for this slice. Do not write a fixture. Do not write a migration. Do not write a recipe table.** A `defer` artifact's only artefact is its text, and its verification is that the text is accurate about its own status.

## Rollback path

⭐ **Trivially and completely reversible.**

- **What is added:** one markdown file under `features/`, one markdown file under `specs/`, one row in `INDEX.md`.
- **How to remove:** delete the two files and the INDEX row. **No code, schema, migration or dependency is affected, so nothing else can break.**
- **Retained data:** none.
- **What remains safe if removed:** everything. ⭐ **This slice adds no behaviour, so removing it changes no behaviour.**
- ⭐ **The vocabulary is not lost by deleting the file** — it lives in the parent report at `/opt/data/le31-daily-research-2026-12-21.md` and in the source artifact's own README, both of which remain.

## Linear status

- **[linear: blocked]** — the Linear **write** endpoint returned **HTTP 400 `invalid_request`** (*"You've exceeded the free issue limit for this workspace. Please upgrade or contact sales@linear.app for a free trial."*), requestId **`a6d4f1e5f8cd1e32`**, so **no issue was created and no project attachment occurred**.
- ⭐ **The sub-issue for this slice was NEVER ATTEMPTED** — the write probe failed *before* any sub-issue write, and the MCP auto-retries into a cooldown after three consecutive failures. ⭐ **An unattempted write is a plan, not an event.**
- ⭐ **The post-failure read confirms it:** the newest issue in the workspace is still **HMM-275 from 2026-09-18T06:51:44Z**.
- ⭐ **This is the 105th consecutive day since the block began on 2026-09-08.**
- ⭐ **Read endpoints remain reachable** and were re-verified today *before* the probe: `list_projects` (exactly **3** projects — `le31 v1 — Core MVP` P-HMM-3 / `le31 Workflow` P-HMM-2 / `le31 Research` P-HMM-1 — and **`le31 v2 owner-pains` / `le31 v2-AI` confirmed absent**), `list_issue_labels(name="Feature")` (**`972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`**), and `list_issue_statuses` (**`Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`**).
- Per `le31-feature-pipeline/SKILL.md` line 33, this sub-issue is routed to `le31 Research` (P-HMM-1) **in the fallback payload only**; the **intended** project is `le31 v1 — Core MVP` (P-HMM-3).
- **Fallback file:** `/opt/data/le31-daily-research-2026-12-21.linear-fallback.json`.

## Boundary — what this slice must NOT do

- ⭐ **Must NOT implement anything.** No code, no schema, no migration, no dependency, no endpoint, no bot command.
- ⭐ **Must NOT add a `recipe` table, an `ingredient` table, a recipe-history table, or a cost column.** ⭐ **LE31 has none of them and this slice proposes none.**
- ⭐ **Must NOT resolve the flat-vs-nested question.** ⭐ **Whether an ingredient may be a recipe is the owner's decision, and the contract records it deliberately unresolved.**
- ⭐ **Must NOT duplicate the corpus's recipe-costing vocabulary.** Features **74**, **153**, **165**, **390**, **599** own the costing; ⭐ **this slice owns the lineage and the guard only.**
- ⭐ **Must NOT adopt the artifact's TypeSer platform, its periodic registers, its row-level-security rules or its sales-profit report.**
- ⭐ **Must NOT add a derived cost to a rewritable column.** ⭐ **That is the defect class features 586–604 describe, and the corpus's 33 food-cost files have not settled where a derived cost belongs.**
- ⭐ **Must NOT amend `PROJECT_CHARTER.md`** — ⭐ **especially not §3.2 or §3.3.**
