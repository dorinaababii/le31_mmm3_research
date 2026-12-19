# korekiran-restaurant-ai-agents-mit-python-fastapi-langgraph-postgresql-sql-warehouse-extracts-certified-sql-grounding-check-incomplete-feed-excludes-both-sides-of-the-ratio-v1-aggregate-exclusion-and-disclosure-vocabulary — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/603-korekiran-restaurant-ai-agents-mit-python-fastapi-langgraph-postgresql-sql-warehouse-extracts-certified-sql-grounding-check-incomplete-feed-excludes-both-sides-of-the-ratio-v1-aggregate-exclusion-and-disclosure-vocabulary.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `603`
- Slug: `korekiran-restaurant-ai-agents-mit-python-fastapi-langgraph-postgresql-sql-warehouse-extracts-certified-sql-grounding-check-incomplete-feed-excludes-both-sides-of-the-ratio-v1-aggregate-exclusion-and-disclosure-vocabulary`
- Contract file: `features/603-korekiran-restaurant-ai-agents-mit-python-fastapi-langgraph-postgresql-sql-warehouse-extracts-certified-sql-grounding-check-incomplete-feed-excludes-both-sides-of-the-ratio-v1-aggregate-exclusion-and-disclosure-vocabulary.md`
- Bucket: **v1** (cross-section reference)
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**This is a `defer` artifact. There is nothing to implement. The deliverable is the contract file itself.**

**A failed completeness check. An unmatched record excluded from *both* sides of the ratio. The answer says so.**

The artifact states all three in one sentence (README lines 44–48, verbatim):

> *"**The labour feed is incomplete**, and the platform treats that as a first-class fact rather than a rounding error. There is no labour record for Halyard Oyster Bar on 2026-10-25. The loader raises a failed completeness check; the dashboard shows a banner; and any labour answer covering that date excludes the unmatched day from *both* sides of the ratio and says so. A naive implementation would quietly report a labour percentage that is too low."*

⭐ **The corpus owns the *quiet* half of this vocabulary and nobody owns the *loud* half.** The parent's sweep over all **1,026** corpus files finds:
- `completeness check|failed completeness|incomplete feed|incomplete extract|completeness fail` → **0 files**
- `golden question|golden set|golden case` → **0 files**
- `both sides` → **8 files**, and ⭐ **the parent read all eight: every one is a row-versus-row relationship, none is a ratio**
- `denominator` → 11 files, `unmatched` → 5 files — ⭐ **none of the sixteen is an aggregate-exclusion rule**

⭐ **The nearest neighbour is feature 428, and it is the OPPOSITE rule.** 428 is the *silent* NULL-drop (proved by execution); this artifact is the *disclosed* exclusion. **Read both, or you will implement 428 and reintroduce the quiet number.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `defer`.** Bucket: **v1** (cross-section reference).

**Evidence precondition: OBSERVED** for the mechanism (read verbatim from the in-window README on disk at `/tmp/le31-daily-2026-12-19/gh/readme-korekiran__restaurant-ai-agents.md`, re-read by the parent), **and INFERRED for demand** — ⭐ **no LE31 operator has asked for any of this, and LE31 has no analytics surface, no ratio and no denominator anywhere in the shipped code.**

**Confidence: high** for the mechanism; **medium** for the demand.

⭐ **The failed check is stated before the decision, per the gate: check 1 (raison d'être) fails as a build**, because *"When the owner reads a labour percentage, the owner wants to not be misled by a missing feed…"* describes a surface that **does not exist** — LE31's charter P1 asks for *covers today, sales, tips, avg dwell, top items*: **four absolute numbers and one average, and no ratio at all.** Per the gate's own rule — *"An assumed pain becomes a small experiment, not a full feature"* — **this is a `defer`.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions and the table conventions.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

⭐ **Read `features/428-le31-avg-dwell-silently-excludes-still-open-visits-first-party-a-null-closed-at-row-is-dropped-by-avg-with-no-signal-v1-open-visit-aggregate-rule.md` before writing anything about aggregates** — it owns the nearest LE31 surface, it is a `build`, and it is the *opposite* rule. ⭐ **Read `features/405-le31-service-day-boundary-first-party-no-business-date-column-on-any-core-table-charter-3-5-says-time-is-utc-while-the-linear-project-says-paris-timezone-v1-service-day-boundary-and-business-date.md`** — a ratio needs a population and a population needs a day. ⭐ **Read `features/396-koangwy-servicewhy-mit-python-fastapi-react-restaurant-night-incident-explainer-planner-investigator-verifier-writer-evidence-cited-numbers-human-approval-v1-deterministic-verifier-and-insufficient-evidence-vocabulary.md`** — the corpus's home for "the answer must show its work".

## Files the slice touches

**NONE.** This artifact is documentation only.

- ⭐ **No file in `backend/` is touched.** No model, no router, no bot, no test.
- ⭐ **No file in `index.html` is touched.**
- ⭐ **No charter sentence is added.** ⭐ **The charter records *rules that exist*; this artifact records a vocabulary for a surface that does not exist, and adding it now would state a rule LE31 does not keep.**
- The only file this slice produces is **the contract file itself** (`features/603-…md`) and **this HANDOFF**.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**.

## Telegram interaction

**None.** No Telegram surface is added or changed. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched, and this artifact must not be read as a proposal to add an owner-facing analytics bot** — that would be v2-AI work, and the corpus's own v2-AI vocabulary is feature 396.

## Verification protocol (end-to-end acceptance path)

⭐ **There is no behavioural verification, because there is no behaviour.** The acceptance path for a `defer` artifact is a read:

1. **The contract file exists** at `features/603-…md` and contains the ten sections: Goal / Scope / Out of scope / Description / Data model / Implementation steps / Telegram interaction / Dependencies / Open questions / Why this matters. ⭐ **The implementation steps section must say, in terms, that there is nothing to implement.**
2. **The quote is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-19/gh/readme-korekiran__restaurant-ai-agents.md` lines 44–48 and confirm the quote in the contract matches it character for character.**
3. **The metadata is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-19/gh/repo-korekiran__restaurant-ai-agents.json` and confirm `license.spdx_id` (`MIT`), `created_at`, `pushed_at`, `stargazers_count` (`0`), `forks_count` (`0`), `size` (`135`) and `topics` in the contract match the file.**
4. **The uniqueness claim holds.** ⭐ **Re-run the sweep over `features/` + `specs/` for `completeness check|failed completeness|incomplete feed|incomplete extract|completeness fail` and confirm it returns **0 files** — and re-run it for `both sides` and confirm it returns **8 files, none of them a ratio** (re-read all eight).**
5. **The first-party gap holds.** ⭐ **Re-run `grep -rn "completeness\|denominator\|unmatched" backend/` and confirm **0 hits**; and `grep -rn "not delivered\|alerted only\|notification\|push\|notify" backend/` → **0 hits**. ⭐ **Re-run `grep -n "^class " backend/app/models.py` and confirm ten model classes and no completeness/quality/notification/alert class.**
6. ⭐ **The LE31-side surface claim holds.** ⭐ **Re-run `ls backend/app/routers/` and confirm it contains exactly `__init__.py` and `tables.py`, and that `tables.py` holds `GET /` and `POST /{table_id}/seat`. ⭐ **Confirm there is no `reports` router.**

⭐ **A `defer` artifact has no negative control**, because it changes nothing that could regress. ⭐ **Do not add a test.** ⭐ **A test that asserts "this artifact changes nothing" is noise.**

## Rollback / feature-removal path

- **Delete the contract file and this HANDOFF.**
- ⭐ **Nothing else changes, so the rollback is free.** ⭐ **No column is added, renamed or retyped; no route is added; no data is written; no dependency is added.**
- ⭐ **The retained value is the corpus entry itself** — the four rules survive in the corpus even if the artefact is removed, which is the point of a parking-lot slice.

## What remains safe if removed

- **Every other feature, every schema rule and every route** is unaffected.
- ⭐ **The corpus keeps features 428, 405, 396 and 123, all of which are unaffected and none of which this artifact duplicates.**
- ⭐ **The only thing lost is the written record of the *completeness check*, the *symmetric exclusion* and the *self-disclosure*.** Nothing else changes.

## Linear status

⭐ **The Linear write endpoint is blocked** — the workspace plan limit (`activeIssueCount`): *"You've exceeded the free issue limit for this workspace."* ⭐ **The research issue and this sub-issue were therefore **NOT CREATED**; the full payload is in `/opt/data/le31-daily-research-2026-12-19.linear-fallback.json`. ⭐ **The intended sub-issue: project `le31 v1 — Core MVP` (P-HMM-3), label `Feature`, state `Backlog`, title `Feature 603 — korekiran/restaurant-ai-agents completeness-check + exclude-both-sides + disclose (defer, v1 cross-section)`.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The silent NULL-drop in aggregates.** Feature **428**. ⭐ **The corpus's authoritative *quiet* half of this vocabulary and a `build`.** Adjacent, complementary, not re-picked.
- ⭐ **The business date.** Feature **405**. Not re-picked.
- ⭐ **Deterministic verifier and insufficient evidence.** Feature **396**. Not re-picked.
- ⭐ **The deterministic golden test.** Feature **123**. Not re-picked.
- ⭐ **The simulated-domain labelling.** ⭐ **The artifact's own *"the inventory domain is simulated… every inventory answer says that this domain is simulated"* is the nearest neighbour of Pick C's sample-vs-live separation. Recorded, not re-picked here.**
- ⭐ **The v2-AI agent layer, the grounding check and the golden-question suite.** ⭐ **Owned by features 396, 123, 289 and 281-306. All `defer`, all v2-AI. Not re-picked.**
- ⭐ **Idempotency keys on computed writes.** Features **493**, **382**. Not re-picked.
