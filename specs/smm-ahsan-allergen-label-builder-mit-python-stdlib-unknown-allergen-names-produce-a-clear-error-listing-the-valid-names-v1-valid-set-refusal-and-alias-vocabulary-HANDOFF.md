# HANDOFF — smm-ahsan-allergen-label-builder-mit-python-stdlib-unknown-allergen-names-produce-a-clear-error-listing-the-valid-names-v1-valid-set-refusal-and-alias-vocabulary

> **Slice contract for the coding agent.** Produced by the LE31 daily-research pass of **2026-12-26**, **Pick B**.
>
> **Feature file**: `features/626-smm-ahsan-allergen-label-builder-mit-python-stdlib-unknown-allergen-names-produce-a-clear-error-listing-the-valid-names-v1-valid-set-refusal-and-alias-vocabulary.md`
>
> **Active feature path**: `/opt/data/le31_mmm3_research_work/features/626-smm-ahsan-allergen-label-builder-mit-python-stdlib-unknown-allergen-names-produce-a-clear-error-listing-the-valid-names-v1-valid-set-refusal-and-alias-vocabulary.md`
>
> **LE31 feature gate verdict**: ⭐ **`defer`** — **PARKING-LOT REFERENCE, NOT A TICKET.** ⭐ **The failed or uncertain check is stated BEFORE the decision, per the gate: check 1 (raison d'être) **FAILS as a build**, because the pain is **INFERRED** — *"When the cook types a dish's allergens, the cook wants to know which allergen name was not understood and what the accepted names are, but struggles because LE31 has no vocabulary and no alias layer for the free-text columns …"* ⭐ **This is the BEST-ATTESTED of the three picks — the corpus has ALREADY proved the same defect on FOUR columns (features 431, 458, 460, 462) and feature 431 is filed as a `build` — but what is inferred is only the ALIAS and the VALID-SET halves, and the vocabulary itself is feature 431's open owner question.** Evidence class **OBSERVED** for the mechanism (read verbatim from the in-window README; the LE31-side gap proved by EXECUTION against LE31's real `backend/app/models.py`). Confidence **high** for the mechanism, **medium** for the demand. See the feature file's *Description* / *Why this matters* and the gate table in `/opt/data/le31-daily-research-2026-12-26.md`.
>
> ⭐ **⚠️ LICENCE:** the artifact is **MIT ✓ §3.2 STRICTLY-COMPATIBLE**, so it is legally importable — ⭐ **but this slice is a vocabulary reference and **NO CODE MAY BE TAKEN FROM IT**, ⭐ **and the artifact's own README says its output *"is not legal advice"*, so importing its vocabulary wholesale would be wrong even where it is permitted.**
>
> **Report**: `/opt/data/le31-daily-research-2026-12-26.md`
> **Raw fetches**: `/tmp/le31-daily-2026-12-26/` — 324 body files, 98,759,022 bytes, 0 orphans, 0 phantoms, 0 byte mismatches; the anti-fabrication canary returns 0 token matches over every raw file.
> **Parent probes**: `/opt/data/le31_parent_execute3_2026-12-26.py` (the near-miss matrix — **re-runnable, exit code load-bearing**) and `/opt/data/le31_parent_execute2_2026-12-26.py` (the corrected probe; ⭐ **and the BUG in it is recorded in the feature file**).

## Trigger policy

⭐ **This is a `defer` contract. The external coding agent is NOT authorised to implement this slice, and MUST NOT write code for it.**

⭐ **The deliverable of this slice is the two documents beside it — this handoff and `features/626-…`. ⭐ **If you are reading this expecting a task, you are reading the wrong thing: there is no implementation, and the handoff exists precisely so that you STOP.**

**What the agent MAY do, and should do without further scoping:**

1. **Read the feature file (`features/626-…`) and this handoff.** That is the whole task.
2. Load **`le31-conventions`** — §3.1 (explicit state transitions), §3.2 (the fixed stack), §3.4 (AI may assist owner/staff, with observable evidence and a non-AI fallback), the truth invariant, and the **seven-check feature gate**.
3. Load **`le31-v1-feature-pattern`** — the contract shape, the slicing rules, and the *Definition of Done*.
4. Load **`le31-feature-pipeline`** and **`le31-handoff-spec`** — this is a `v1` bucket slice and the artefacts must land where the pipeline expects them.
5. ⭐ **Read `features/431-le31-menu-item-category-is-case-sensitive-free-text` FIRST.** ⭐ **Feature 431 is a `build` and it owns `MenuItem.category`'s canonicalisation AND its vocabulary — ⭐ **and its own Open question records the vocabulary as *"the one genuinely open decision."* ⭐ **This slice must NOT answer that question and must NOT pre-empt 431's build.**
6. ⭐ **Read `features/434-vitrine-erp-normalise-on-read-never-rewrite-the-record-vocabulary`.** ⭐ **It owns READ-time normalisation and it states the division this slice sits on: *"Normalisation is allowed as a projection. Write-time canonicalisation is a decision about what the truth is."***
7. ⭐ **Read `features/439-le31-order-item-has-no-line-level-allergen`.** ⭐ **It owns the refusal that NAMES THE OFFENDING CODE. ⭐ **This slice's refusal SUPPLIES THE GOOD ONES — a refusal that names the bad value ends the write; a refusal that enumerates the valid set ends the retry.**
8. ⭐ **Read `features/442-le31-enum-columns-are-varchar-with-no-membership-constraint`.** ⭐ **It owns the missing constraint, and it is the PROOF that the enum's near-miss refusal is a SQLite property rather than LE31's.**
9. **Record, in one line, that this slice's rule is the valid-set refusal plus the alias, and that 431 owns the canonicalisation and the vocabulary.**

**What the agent MUST NOT do** — each of these is another feature's territory, and widening into any of them is a defect, not initiative:

- ⭐ **Write ANY code for this slice.** ⭐ **No helper, no table, no column, no constraint, no route, no bot command, no test.** ⭐ **The verdict is `defer` and the deliverable is documentation.**
- ⭐ **Canonicalise `MenuItem.category`.** ⭐ **Feature 431 owns it and it is filed as a `build`.**
- ⭐ **Add read-time normalisation.** ⭐ **Feature 434 owns it.**
- ⭐ **Add an allergen field, an allergen code, or a line-level allergen.** ⭐ **Feature 10 owns the per-dish allergens and feature 439 owns the line.**
- ⭐ **Add a `CHECK` constraint to an enum column.** ⭐ **Feature 442 owns that, and feature 404 owns the column-level `CHECK` constraints generally.**
- ⭐ **Decide the canonical set.** ⭐ **The content of the category set is feature 431's Open question — ⭐ **an OWNER decision, and *"the one genuinely open decision."* ⭐ **A coding agent that invents a category list has produced a defect, not a feature.**
- ⭐ **Decide where the canonical set LIVES.** ⭐ **Feature 446 records that *"LE31 has no schema-evolution mechanism"* — ⭐ **that is a separate, already-filed question.**
- ⭐ **Touch the typed names.** ⭐ **Features 455, 458, 462 and 526 own the table label, the dish name, the staff name and the spoken-name presence.**
- ⭐ **Touch `table_.section`.** ⭐ **Feature 460 owns that defect.**
- ⭐ **Add a new pip dependency, or import the artifact's module.** ⭐ **The artifact is stdlib-only; the transferable idea is ~30 lines of LE31's own Python.**
- ⭐ **Introduce Alembic, write a migration, add an `alembic` dependency, an `alembic.ini` or a `migrations/` directory**, or change `PROJECT_CHARTER.md`.
- ⭐ **Change `PROJECT_CHARTER.md`.**

**Disambiguation**: this slice is about **a value the system does not recognise being refused with the set of names it does recognise, and a recognised alias being the same value**. It is **not** about the canonical form of a category (431), read-time normalisation (434), the line-level allergen (439), the enum constraint (442), the `CHECK` constraints (404), the typed-name family (455/458/462/526), the table section (460), the per-dish allergens (10), or the unit meaning (392).

## Frozen contract

**The one thing this contract exists to make true:** *a value the system does not recognise is refused at the point of entry, and the refusal enumerates the names the system DOES recognise, so the author can correct it in one step; and a value the system recognises under a different wording is the SAME value, stored once, in one canonical form.*

Concretely, after this slice lands — **which means after this DOCUMENT lands, because there is no code**:

1. ⭐ **The valid-set refusal rule is written down, in one place.**
2. ⭐ **The alias rule is written down, in one place:** *a recognised synonym resolves to the canonical value and is stored once.*
3. ⭐ **The "one set, not one set per column" rule is written down,** because the corpus has walked four free-text columns separately (431, 458, 460, 462) and has never written the general rule.
4. ⭐ **The near-miss rule is named:** *a value that is almost right — right word, wrong case, trailing space, stray punctuation — is NOT accepted; it is refused like any other unknown value.*
5. ⭐ **The already-working half is recorded as the template:** ⭐ **LE31's five enums already refuse a near-miss, and the database already supplies the valid set — ⭐ **but that is the DATABASE's doing, and on Postgres the same column is a bare `VARCHAR(n)` (feature 442's own finding), so it is not LE31's protection.**
6. ⭐ **The boundary against feature 431 is stated:** ⭐ **431 owns the canonicalisation and the vocabulary; this slice owns the refusal and the alias.**
7. ⭐ **The boundary against feature 439 is stated:** ⭐ **439's refusal names the offending code; this slice's refusal enumerates the valid set.**
8. ⭐ **The boundary against feature 442 is stated:** ⭐ **442 owns the missing constraint; this slice owns the shape of the refusal.**
9. ⭐ **The boundary against feature 434 is stated:** ⭐ **this is the WRITE-time side; 434 is the READ-time side.**

**The prohibition:** ⭐ **treating an almost-right value as right.** ⭐ **The corpus's own near-miss is a dish whose category says `Starter` and whose menu filter says `starter` — ⭐ **the parent proved by execution that the dish is INVISIBLE to the filter. ⭐ **A near-miss is not a formatting problem; it is an item that disappears.**

### The 431 boundary — resolve before any future implementation

⭐ **Feature 431's Open question is the canonical set, and it is an OWNER decision.** ⭐ **This slice deliberately does not answer it, and the handoff says so in those words: ⭐ **an alias map whose targets are not yet canonical is a second, competing vocabulary, so the alias layer must not be built before the set is decided.**

⭐ **The rule this slice records:** ⭐ **the set is decided first; the alias map is built against it; the refusal enumerates it; the canonicalisation happens at the write path; the read path projects it.**

## Files to touch

⭐ **NONE. This slice touches no source file.** The two files this slice produces are:

| file | what it is |
|---|---|
| `features/626-smm-ahsan-allergen-label-builder-mit-python-stdlib-unknown-allergen-names-produce-a-clear-error-listing-the-valid-names-v1-valid-set-refusal-and-alias-vocabulary.md` | the feature contract (v1 template) |
| `specs/smm-ahsan-allergen-label-builder-mit-python-stdlib-unknown-allergen-names-produce-a-clear-error-listing-the-valid-names-v1-valid-set-refusal-and-alias-vocabulary-HANDOFF.md` | this slice contract |

⭐ **If you find yourself about to edit anything under `backend/`, `features/` (other than 626) or `specs/` (other than this file), you have misread the trigger policy. Stop.**

## Verification protocol

Reference: **`coding-agent/skills/le31-verification-protocol/SKILL.md`** in this repository, and the *Definition of Done* in `skills/le31-v1-feature-pattern/SKILL.md`.

⭐ **For a `defer` slice the verification protocol is a DOCUMENT check, not an execution check.** ⭐ **The agent must confirm, and state in its commit message:**

1. ⭐ **The feature file exists at the stated path** and contains all ten required headings: Goal / Scope / Out of scope / Description / Data model / Implementation steps / Telegram interaction / Dependencies / Open questions / Why this matters.
2. ⭐ **This handoff exists at the stated path** and its *Trigger policy* says `defer` in those words — ⭐ **so that no future agent mistakes it for a ticket.**
3. ⭐ **The feature file states the gate verdict `defer` and names the failed check (check 1, raison d'être) before the decision.**
4. ⭐ **The feature file's *Data model* says "NO SCHEMA CHANGE" and the *Implementation steps* section says there are no implementation steps.**
5. ⭐ **The feature file records the PROBE BUG** — ⭐ **that probe #2's near-miss refusals were PRIMARY-KEY collisions and not enum refusals, and that probe #3 re-proved the case with unique ids and separated the refusal reasons.** ⭐ **A contract that hides its own probe's bug is not auditable.**
6. ⭐ **No file under `backend/` was modified.** ⭐ **Run `git diff --stat` and show it is empty for `backend/`.**
7. ⭐ **The artifact's licence (MIT) and the "vocabulary only, no code taken" constraint are recorded** in the feature file, in this handoff and in the report.
8. ⭐ **The commit message states that this is a vocabulary-only `defer` slice and that no code was written.**

⭐ **Do NOT attempt to exercise a waiter, cook or owner path.** ⭐ **There is no behaviour to exercise: nothing changed.**

⭐ **⚠️ WHAT WAS NOT EXERCISED, AND IT IS RECORDED RATHER THAN SMOOTHED OVER:**
- ⭐ **Postgres was NOT exercised.** ⭐ **`psycopg` is not importable in `/opt/data/le31-verify-venv-2026-12-10`.** ⭐ **This matters SPECIFICALLY for this slice: ⭐ **SQLite's CHECK constraint refused the enum near-miss, and ⭐ **feature 442 already proved that on Postgres the same column is a bare `VARCHAR(n)` and accepts anything — ⭐ **so the near-miss refusal this contract records as the template is a SQLite-only property and is NOT claimed as LE31's protection.**
- ⭐ **The shipped backend has no menu-write route, no order route and no bill route** — ⭐ **so the free-text defect is **LATENT, not corrupting** — ⭐ **and the consumer-filter proof in the probe was executed directly against the schema, not through a running app.**
- ⭐ **The manifest for the raw fetches carries no `sha256` field**, so no hash reconciliation was possible and none is claimed.

## Rollback path

⭐ **Fully reversible, and trivially so.**

1. ⭐ **Disable path:** delete `features/626-…` and `specs/…-HANDOFF.md`. ⭐ **That is the entire rollback — there is no code, no schema change, no dependency, no configuration and no data.**
2. ⭐ **Rollback cost:** zero. ⭐ **No migration to reverse, no row to reconcile, no stored value to migrate, and ⭐ **no category has been rewritten — ⭐ **which is the point of feature 434's rule that *"once canonicalised, the original is gone."***
3. ⭐ **Retained data:** none.
4. ⭐ **What remains safe if removed:** ⭐ **everything. ⭐ **LE31's schema, its routes, its bot and its ledger are untouched by this slice.**
5. ⭐ **Reversibility verdict:** ⭐ **the slice is reversible by construction, because a `defer` slice is a document and documents do not change the system.**

## Mandatory LE31 skill list

⭐ **The external agent MUST load these before touching anything, and MUST mirror this contract back before proceeding.**

| skill | path | why it is mandatory |
|---|---|---|
| **`le31-conventions`** | `skills/le31-conventions/SKILL.md` | ⭐ **the seven-check feature gate, the hard invariants, and the truth invariant — ⭐ **and its *Common Pitfall* #2: *"Treating research novelty as user demand. A paper or release is evidence about possibility, not evidence of restaurant pain."* ⭐ **That pitfall is exactly why this slice's demand is INFERRED.** |
| **`le31-v1-feature-pattern`** | `skills/le31-v1-feature-pattern/SKILL.md` | ⭐ **the contract shape, the slicing rules, the *Definition of Done*, and ⭐ **the pitfall *"Adding v2 convenience during v1 implementation"* |
| **`le31-feature-pipeline`** | `skills/le31-feature-pipeline/SKILL.md` | ⭐ **where the artefacts must land, and ⭐ **line 33's rule on the three existing projects — *"do **not** silently invent a project, and do **not** report a project attachment that did not happen"* |
| **`le31-handoff-spec`** | `skills/le31-handoff-spec/SKILL.md` | ⭐ **the trigger policy, the frozen-contract discipline, and the mandatory-inputs checklist — ⭐ **including *"A linear task ID or equivalent durable identifier"* |
| **`le31-research`** | `skills/le31-research/SKILL.md` | ⭐ **the evidence discipline — ⭐ ***"Do not claim a blocked page was read"*, *"Hiding blocked sources or empty results"*, and *"Fabricating source counts or claiming a file was written without verifying it"* |
| **`le31-verification-protocol`** | `coding-agent/skills/le31-verification-protocol/SKILL.md` | ⭐ **the verification steps named above, and ⭐ **the rule that a verification result must be OBSERVED, not asserted |
| **`le31-coding-agent-brief`** | `skills/le31-coding-agent-brief/SKILL.md` | ⭐ **the paste-in prompt this handoff is designed to become |
| **`development`** | `hermes/skills/software-development/development/SKILL.md` | ⭐ **the generic coding pipeline, ⭐ **for the day this slice's verdict changes from `defer` to `build`** |

⭐ **The corpus reads the agent must open before it writes a word:** ⭐ **features **431** (the canonicalisation and the open vocabulary question), **434** (read-time normalisation), **439** (the refusal that names the offending code), **442** (the enum membership and the raw-SQL proof), **404** (the `CHECK` constraints), **460** (the sibling free-text column), **458 / 462 / 526 / 455** (the typed-name family), **10** (per-dish allergens), **446** (no schema-evolution mechanism), **405** (the service day), **465 / 480 / 509 / 483** (the two-surfaces-disagree family).**

## Durable identifier

⭐ **Linear sub-issue: NOT CREATED — the Linear write endpoint returned HTTP 400 `invalid_request` (*"You've exceeded the free issue limit for this workspace"*), requestId `a6fe35b85c06d2e7`.** ⭐ **The response carried NO `data` field, so NO issue exists and NO project attachment occurred.**

⭐ **INTENDED** issue (per `le31-feature-pipeline/SKILL.md` line 33 — `le31 v1 — Core MVP` P-HMM-3, label `Feature`, state `Backlog`):

> **Title:** `Feature 626 — smm-ahsan/allergen-label-builder: an unrecognised input is refused with the set of names the system does recognise (defer, v1)`
> **Project:** `le31 v1 — Core MVP` (P-HMM-3) · **Label:** `Feature` · **State:** `Backlog` · **Parent:** `Research 2026-12-26 — daily`
> **Fallback payload:** `/opt/data/le31-daily-research-2026-12-26.linear-fallback.json`

⭐ **Read endpoints re-verified live on 2026-12-26:** ⭐ `list_projects` confirms exactly **3** projects and that **`le31 v2 owner-pains` / `le31 v2-AI` DO NOT EXIST**; ⭐ `list_issue_labels` confirms `Feature` = `972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`; ⭐ `list_issue_statuses` confirms `Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc` and `Backlog` = `163430e6-5241-44f2-b3b5-723919a091fe`; ⭐ `list_issues` shows the newest issue in the workspace is still **HMM-275** from 2026-09-18 — ⭐ **no issue was created today.**

⭐ **The equivalent durable identifier available today is the slug itself:** ⭐ `smm-ahsan-allergen-label-builder-mit-python-stdlib-unknown-allergen-names-produce-a-clear-error-listing-the-valid-names-v1-valid-set-refusal-and-alias-vocabulary`, ⭐ **carried in `features/626-…` and in `/opt/data/INDEX.md`.**

## Sign-off gap

⭐ **This handoff is complete for a `defer` slice and carries no open blocker.** ⭐ **The agent must mirror the frozen contract back before it finishes, and the mirror is exactly this:**

> *A value the system does not recognise is refused at the point of entry, and the refusal enumerates the names the system DOES recognise; a recognised alias resolves to one canonical value and is stored once; an almost-right value is refused like any other unknown value; the set is decided before the alias map is built. Feature 431 owns the canonicalisation and the vocabulary, 439 owns the refusal that names the offending code, 442 owns the missing constraint, and 434 is the read-time mirror of this write-time rule. There is no code, no schema change and no surface, and the slice is reversible by deleting two documents.*

⭐ **Two items are OWNER decisions that this contract records rather than makes, and the agent must not decide either:**
1. ⭐ **Which canonical set `MenuItem.category` takes** (recorded default: not decided here — ⭐ **it is feature 431's Open question and *"the one genuinely open decision"*).
2. ⭐ **Where the canonical set lives** (recorded default: not decided here — ⭐ **feature 446 records that LE31 has no schema-evolution mechanism, so that is a separate, already-filed question).

⭐ **If the owner later decides to build this, the slice must be re-gated** — ⭐ **the gate's own rule is that a material scope change re-runs the seven checks, and ⭐ **the pass that produced this contract explicitly did not pre-empt that decision.**
