# le31-shelf-life-capped-ordering — HANDOFF

> **Slice contract for the external coding agent.**
> **⭐ THIS SLICE IS A `defer` ARTIFACT. A CODING AGENT MUST NOT IMPLEMENT IT.** ⭐ Read *Frozen identifiers* and *⭐ READ THIS BEFORE ORDERING ANY OTHER WORK* first.

## Frozen identifiers (do not rename)

- **Feature contract:** `/opt/data/le31_mmm3_research_work/features/607-saizul-restaurant-ops-skills-mit-python-stdlib-order-to-par-capped-by-shelf-life-cover-days-v1-shelf-life-capped-ordering-vocabulary.md`
- **Slug:** `saizul-restaurant-ops-skills-mit-python-stdlib-order-to-par-capped-by-shelf-life-cover-days-v1-shelf-life-capped-ordering-vocabulary`
- **Spec file:** `specs/607-saizul-restaurant-ops-skills-mit-python-stdlib-order-to-par-capped-by-shelf-life-cover-days-v1-shelf-life-capped-ordering-vocabulary-HANDOFF.md`
- **Feature number:** 607
- **Source artifact:** `saizul/restaurant-ops-skills` — https://github.com/saizul/restaurant-ops-skills
- **Bucket:** **v1** (architecture vocabulary) · **Verdict:** **`defer`** (parking-lot) · **Evidence class:** OBSERVED (mechanism and worked output read verbatim from the in-window README; ⭐ **the artifact's own figures are attributed to the artifact, and the artifact states its own prices are invented**)
- **Parent report:** `/opt/data/le31-daily-research-2026-12-21.md`
- **Linear:** **[linear: blocked]** — the write endpoint returned `HTTP 400 invalid_request` (*"You've exceeded the free issue limit for this workspace."*), requestId `a6d4f1e5f8cd1e32`; ⭐ **the sub-issue was NEVER ATTEMPTED.** Fallback: `/opt/data/le31-daily-research-2026-12-21.linear-fallback.json`. **Intended project: `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

⭐ **THERE IS NO WORK TO ORDER.** This is a **vocabulary reference**, not a slice to build.

Per `le31-feature-pipeline/SKILL.md` §*Hard rules*: *"If the pick fails the gate, do not write a contract; report rejection instead."* ⭐ **This handoff exists as the record of that rejection, with the vocabulary attached.**

**The gate verdict was `defer`, and the failed check is check 1 (raison d'être):** the pain is **inferred**, not observed — no LE31 operator has asked for ingredient ordering, and ⭐ **LE31 has no ingredient model, no supplier, no par level and no purchase order at all** (proved by execution: 10 shipped tables, none of which could hold any of them).

⭐ **THE SHARPEST CONSTRAINT ON THIS MECHANISM IS NOT THE MISSING TABLE — IT IS THE `daily_use` NUMBER.** ⭐ **The charter forbids AI-generated numbers LE31 cannot evidence, and the artifact's own discipline is *"the skills never invent prices, benchmarks or rules"*. ⭐ **So a `daily_use` figure LE31 cannot derive from its OWN stock movements is a fabricated number, and ⭐ **under LE31's rules the order must then NOT be produced.** ⭐ **Record that constraint; do not design around it.**

⭐ **If you were asked to implement this slice, the correct response is to stop and read the feature contract's *Scope* and *Implementation steps*.** Both say the same thing: there is no implementation, and the steps are a **record**, not a plan.

⭐ **In particular: do NOT add an ingredient table, a supplier table, a par-level column, a shelf-life column or a purchase-order flow.** ⭐ **LE31's par level is owned by features 16, 512 and 553, and ⭐ **the ingredient-model question is the owner's, and it comes first.**

## LE31 feature-gate verdict (recorded)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | ⭐ **FAILS as a build** — inferred pain, no operator request. ⭐ **LE31 has no ingredient model, no supplier and no par level (proved by execution)**, so there is nothing to cap. ⭐ **Adjacent to, not owned by: feature 16 (`supplier-orders`), features 512 and 553 (par level).** |
| 2 | Viability | PASS — a document is operable by the owner with no hidden administration. |
| 3 | Practicable and confidence | PASS for a document. ⭐ **For a build: the stack fit is excellent (Python, stdlib-only, deterministic, CI-friendly exit codes — ⭐ **the artifact's own posture matches LE31's). ⭐ **Named rabbit hole: `daily_use` is a forecast, and ⭐ **the charter forbids AI-generated numbers it cannot evidence — so `daily_use` must be derived from LE31's own ledger, which the corpus does not yet compute.** |
| 4 | Conflict | ⭐ **NO hard conflict with an invariant.** ⭐ **One recorded tension: the artifact also computes food cost % and "price at a target %", ⭐ **which touches the charter's *"Money: never use binary floats"* and the corpus's unresolved question of where a derived cost is stored.** |
| 5 | Outcome, appetite, scope | v1 (vocabulary). **Time worth spending: ≤ 1 hour — one document.** |
| 6 | Cost to operational value | Pain frequency **unmeasured** for LE31. ⭐ **The pain is REAL in the field — the artifact's worked output shows the cap binding on 2 of 2 example rows — ⭐ **and the `shelf life` concept has exactly ONE corpus file, which is about a different thing.** Cost **≈ 0**. |
| 7 | Circuit breaker and reversibility | **Fully reversible** — one markdown file; no code, schema or dependency change. Disable path: delete the file. Rollback cost: zero. Retained data: none. ⭐ **Note the artifact's own model is the reversibility model: it "prepares orders, checks and drafts. The manager sends orders."** |
| | **Decision** | ⭐ **`defer`** |

## Mandatory LE31 skill list (load these first)

1. `le31-conventions` — the seven-check gate, the hard invariants (⭐ **especially §3.2's stack/architecture commitment, §3.3's state discipline and the *"never use binary floats"* money rule**), and the source-of-truth order. **Read the *Feature gate* section in full.**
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
| `features/607-<slug>.md` | **NEW** — the contract (written). |
| `specs/607-<slug>-HANDOFF.md` | **NEW** — this document (written). |
| `INDEX.md` | **ROW ONLY** — one row recording the pick, the feature path and the Linear reference. |
| `backend/**` | ⭐ **NOTHING.** |
| `index.html` | ⭐ **NOTHING.** |
| `PROJECT_CHARTER.md` | ⭐ **NOTHING.** |

## Endpoints and contracts added

**None.** No API route, no bot command, no Telegram interaction, no table, no column, no constraint, no migration, no dependency.

⭐ **Note the shape of the recorded vocabulary: ⭐ **this slice's vocabulary maps onto NOTHING in LE31's database.** ⭐ **LE31 has no `OnHand`, no `ParLevel`, no `ShelfLife`, no `DailyUse` and no `OrderQuantity`, ⭐ **and the contract's *Data model* section contains a pseudo-schema marked `NOT A SCHEMA` rather than a migration.**

## Telegram interaction

**None.** ⭐ **Recorded for the future only, and the reason is a charter boundary:** ⭐ **an order quantity is an OWNER's number. ⭐ **The cook needs to know how much to PREPARE, not how much to BUY. ⭐ **A bot that computed an order would put an owner decision on a kitchen surface, and ⭐ **the charter's §3.3 discipline about explicit user actions does not permit a silent purchase.** ⭐ **A promising connection worth recording and NOT acting on: the cook bot's `/leftover <item> <qty>` command records waste for tomorrow's prep estimate — ⭐ **that is the demand signal an order would need, and it is also the reason this slice is a document rather than a bot command.**

## Verification protocol reference

⭐ **For a `defer` artifact there is no executable verification. The verification is a **read-back**, and it is the parent's, already done:**

1. **Read the feature contract** and confirm it states, in *Scope*, that it adds nothing to `backend/`.
2. **Confirm the *Data model* section's block is labelled `NOT A SCHEMA`** and that the surrounding text says it is recorded vocabulary, not a plan.
3. **Confirm the *Implementation steps* section opens with "There is no implementation."** and that step 1 is **"Decide whether LE31 has an INGREDIENT model at all."**
4. ⭐ **Confirm the HANDOFF's *⭐ READ THIS BEFORE ORDERING ANY OTHER WORK* section says a coding agent must not implement it**, and that it names the `daily_use` constraint as the sharpest one.
5. ⭐ **Confirm the uniqueness sweep result is stated** — the parent's sweep over **1,239** corpus files for `par level|order to par|par-level` returned **3 hits** (features 16, 512, 553 — ⭐ **all about the par level itself, none about a cap**), and for `cover.{0,10}days|days.{0,10}cover|shelf life` returned **2 hits** (features 153 and 559 — ⭐ **153 is about *versioned recipes*, 559 about *price/quantity variance*, and ⭐ **neither caps a purchase quantity**).
6. ⭐ **Confirm the artifact's figures are attributed to the artifact and not restated as real data** — the README states at line 180: *"The repo has no ingredient prices, supplier rates or food cost benchmarks; fixture prices are invented."* ⭐ **The parent did not contact the artifact's authors; the figures are the README's own worked example over its own invented fixtures.**
7. ⭐ **Confirm the README quotes carry their line numbers** (7, 10–12, 14–17, 23–28, 25, 75–83, 169–170, 176–177, 180) and that the `Notes` string *"capped from 3 to 1 pack(s): shelf life 4 days at 5/day"* is quoted verbatim.
8. ⭐ **Confirm the anti-fabrication canary result is stated** — **zero** `LE31` hits across every source family in `/tmp/le31-daily-2026-12-21/`.

⭐ **Do not write a test for this slice. Do not write a fixture. Do not write a migration. Do not write a par-level column.** A `defer` artifact's only artefact is its text, and its verification is that the text is accurate about its own status.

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
- ⭐ **Must NOT add an ingredient table, a supplier table, a par-level column, a shelf-life column or a purchase-order flow.**
- ⭐ **Must NOT duplicate the corpus's par-level vocabulary.** Features **16**, **512**, **553** own the par level; ⭐ **this slice owns the CAP only.**
- ⭐ **Must NOT treat the par level and the order quantity as the same column.** ⭐ **They are a set number and a derived number, and ⭐ **a derived number stored in a rewritable column is the defect class features 586–604 describe.**
- ⭐ **Must NOT produce an order from a `daily_use` figure LE31 cannot derive from its own ledger.** ⭐ **That would be a fabricated number, and the charter forbids it — ⭐ **and the artifact's own discipline forbids it too.**
- ⭐ **Must NOT duplicate feature 599's expiry-driven repricing** (⭐ **that is about changing a *price* when stock nears expiry; ⭐ **this is about not *buying* stock that will expire**).
- ⭐ **Must NOT adopt the artifact's Bangla/English output, its Bangladesh VAT framing, or its Claude Code / Codex agent-skill packaging.**
- ⭐ **Must NOT amend `PROJECT_CHARTER.md`.**
