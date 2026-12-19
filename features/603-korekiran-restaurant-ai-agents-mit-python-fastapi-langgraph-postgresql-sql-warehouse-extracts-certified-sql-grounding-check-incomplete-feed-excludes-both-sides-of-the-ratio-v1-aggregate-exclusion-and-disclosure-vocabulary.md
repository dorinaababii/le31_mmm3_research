# Feature 603 — `korekiran-restaurant-ai-agents-mit-python-fastapi-langgraph-postgresql-sql-warehouse-extracts-certified-sql-grounding-check-incomplete-feed-excludes-both-sides-of-the-ratio-v1-aggregate-exclusion-and-disclosure-vocabulary` (defer)

> **Slug:** `korekiran-restaurant-ai-agents-mit-python-fastapi-langgraph-postgresql-sql-warehouse-extracts-certified-sql-grounding-check-incomplete-feed-excludes-both-sides-of-the-ratio-v1-aggregate-exclusion-and-disclosure-vocabulary`  ·  **HANDOFF:** `specs/korekiran-restaurant-ai-agents-mit-python-fastapi-langgraph-postgresql-sql-warehouse-extracts-certified-sql-grounding-check-incomplete-feed-excludes-both-sides-of-the-ratio-v1-aggregate-exclusion-and-disclosure-vocabulary-HANDOFF.md`
>
> **Pick A of Daily Research 2026-12-19 (the daily research cron's 7-day pass).** **EXTERNAL cross-section reference**, read from an in-window README. **Vocabulary only — no code.**
>
> **Source:** https://github.com/korekiran/restaurant-ai-agents — **MIT** ✓ §3.2 STRICTLY-COMPATIBLE, **★0 / ⑂0**, **Python** ✓ ON-STACK (FastAPI + LangGraph + SQL warehouse on Postgres), **135 KB**, `archived=false`, `fork=false`.
>
> **Window:** `created_at` **2026-12-16** AND `pushed_at` **2026-12-17** — ⭐ **IN-WINDOW BY BOTH FIELDS** (a 3-day-old repo). Description (verbatim, GitHub API direct-GET 2026-12-19): *"Two AI agents (analytics and inventory) over a SQL warehouse: every number from certified SQL, every sentence grounding-checked."* Topics (verbatim, 6): `ai-agents`, `data-engineering`, `fastapi`, `langgraph`, `react`, `sql`.
>
> ⭐ **THE NEW MECHANISM:** the parent's sweep over all **1,026** corpus files (`features/` 530 + `specs/` 496) returns **0** for `completeness check|failed completeness|incomplete feed|incomplete extract|completeness fail`, **0** for `golden question|golden set|golden case`, and **8** for `both sides` — ⭐ **of which none is a ratio**: every one is a row-versus-row relationship. ⭐ **The corpus owns feature 428's *silent* NULL-drop; this artifact is the opposite discipline — exclude the unmatched record *and disclose the exclusion in the answer*.**
>
> **Evidence, verbatim from the README (lines 44–48):**
>
> > **"The labour feed is incomplete**, and the platform treats that as a first-class fact rather than a rounding error. There is no labour record for Halyard Oyster Bar on 2026-10-25. The loader raises a failed completeness check; the dashboard shows a banner; and any labour answer covering that date excludes the unmatched day from *both* sides of the ratio and says so. A naive implementation would quietly report a labour percentage that is too low."
>
> **Also verbatim (line 18):** *"**Every number comes from SQL.** The language model only writes the sentence around numbers that were already computed, and what it writes is checked against those numbers before it reaches the screen."*
>
> **Bucket: v1** (architecture vocabulary). **Verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; the LE31-side absence is proved by the parent's sweep and by reading `backend/app/`). **Confidence: high** for the mechanism; **medium** for the demand.

## Goal

Retain the **`completeness-check → exclude-from-both-sides → disclose-in-the-answer`** triple-primitive as a persistent cross-section reference for LE31's v1 *truthful-aggregate* discipline, and record — as a written vocabulary — the three rules LE31's own corpus has never stated together:

1. **An incomplete input is a fact, not a rounding error.** A missing record raises a *failed completeness check*, and the failure is surfaced (a banner), not absorbed.
2. **An unmatched record is excluded from *both* sides of a ratio.** If the numerator and the denominator come from the same feed and one day is missing, that day is removed from the numerator *and* the denominator — so the ratio is not silently skewed.
3. **The answer states its own exclusions.** The exclusion is disclosed in the answer itself, so the reader can see what was left out.

⭐ **No v1 code ships today.** The artifact is a document.

## Scope

**In scope (defer artifact):**

- A written record of the **completeness-check** rule — *"a feed that does not cover the period it claims to cover fails a check, and the failure is surfaced rather than absorbed."*
- A written record of the **both-sides exclusion** rule — *"an unmatched record is removed from the numerator and the denominator alike, so the ratio describes the population it actually measured."*
- A written record of the **self-disclosure** rule — *"the answer says which records it excluded and why."*
- A written record of the **certified-SQL** discipline — *"the number is computed first; the prose is written around it and then checked against it."* ⭐ **Recorded as a *reference to* the artifact's mechanism; the v2-AI narration discipline is explicitly out of scope (see *Out of scope*).**
- A **first-party gap record**: what LE31's own schema and code do and do not have today (see *Description*).

## Out of scope

**Defer artifact — the following is explicitly NOT in scope:**

- **Any change to `backend/app/models.py`, `backend/app/routers/`, `backend/app/bot/cook_bot.py` or `index.html`.**
- **Any adoption of the artifact's code.** The artifact is FastAPI + LangGraph + a Postgres warehouse over CSV extracts. LE31 v1 has no warehouse, no ETL and no agent; the CSV-extract pipeline is a demonstration data shape, not a mechanism to copy.
- ⭐ **The narration layer, the grounding check, and the golden-question suite.** The corpus already owns the deterministic-verifier and insufficient-evidence vocabulary (feature **396**, `servicewhy` — *"deterministic verifier and insufficient evidence"*), and feature **123** owns the deterministic-operator-output golden test. ⭐ **This slice must not restate either.** The pick is the *aggregate-exclusion* rule, not the narration discipline.
- **The AI agents themselves.** Charter §3.4: AI may assist owner/staff, with observable evidence and a non-AI fallback — and the artifact's own *"deterministic demo mode"* is the fallback half, which the corpus already owns in **87** files. ⭐ **Recorded, not bundled.**
- **The simulated inventory domain.** The artifact says so itself: *"The inventory domain is simulated… The UI, `/api/health` and every inventory answer say that this domain is simulated."* ⭐ **That labelling discipline is the closest thing to Pick C's "sample vs live" separation, and it is not re-picked here.**
- **Any AI capability in LE31 v1.** Charter §3.4.
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`.

## Description

### The mechanism, as observed on 2026-12-19

Read verbatim from `gh/readme-korekiran__restaurant-ai-agents.md` (the parent re-read the file from disk; the quote is reproduced in *Evidence*):

- **The incompleteness is a first-class fact.** *"**The labour feed is incomplete**, and the platform treats that as a first-class fact rather than a rounding error."* ⭐ **The contrast is explicit: a rounding error is what an incomplete feed becomes when nobody notices it.**
- **The check fails loudly.** *"The loader raises a failed completeness check; the dashboard shows a banner"* — ⭐ **two surfaces: the loader refuses to certify the feed, and the dashboard refuses to hide the consequence.**
- **The exclusion is symmetric.** *"any labour answer covering that date excludes the unmatched day from *both* sides of the ratio and says so."* ⭐ **This is the load-bearing clause.** A ratio with a missing day in only one side is not a ratio; it is a fraction with a fudge factor.
- **The wrong answer is named.** *"A naive implementation would quietly report a labour percentage that is too low."* ⭐ **The artifact names the specific failure it is avoiding, which is what makes it a rule and not a feature.**

### LE31's own position today, read directly from the shipped code

- ⭐ **LE31 has no completeness concept at all.** The parent's grep for `completeness|denominator|unmatched` across `backend/` returns **0 hits**; `both sides|excludes the` returns **0 hits**.
- **The shipped schema has ten tables** (`backend/app/models.py`, lines 27–191): `Table`, `AppUser`, `MenuItem`, `Batch`, `StockEntry`, `Visit`, `OrderItem`, `Bill`, `DerivedTip`, `Shift`, plus five enums (`TableStatus`, `ItemStatus`, `PaymentMethod`, `UserRole`, `StockReason`). ⭐ **There is no `Notification`, no `Alert`, no `Quality`, no `Completeness` and no `Exclusion` class among them** — the parent's schema-shape grep for exactly those names returns **0**.
- ⭐ **The corpus's nearest neighbour is feature 428 — and it is the opposite rule.** Feature 428 (*"LE31 avg dwell silently excludes still-open visits"*) proves by EXECUTION against a real SQLite build that `AVG` drops a row whose `closed_at IS NULL`, and that *"The defect is that the two AGREE: the naive query gives no signal that it dropped a row."* ⭐ **Feature 428's remedy is a written population rule. Pick A's rule is what that written population rule should say when the population is incomplete rather than merely open.** ⭐ **They are adjacent, they are complementary, and a future implementer must read both.**
- ⭐ **There is no analytics surface to attach this to.** The shipped backend contains exactly **one router** (`backend/app/routers/tables.py`, holding `GET /` and `POST /{table_id}/seat`) and **one bot** (`backend/app/bot/cook_bot.py`, with `start_today` and `help`). The charter's P1 KPI row (*"`/api/reports/today` returns KPIs + top-items list"*) is **not implemented** — the parent's grep for `dwell|avg_dwell|closed_at` in `backend/app/routers/*.py` returns exactly one hit, and it is a `Visit.closed_at == None` predicate inside `list_tables`, not a KPI.

### Why this is a cross-section reference and not a build

⭐ **There is no aggregate to make truthful.** LE31 v1 has no `/api/reports/today`, no ratio, and no denominator anywhere in the shipped code. ⭐ **Filing a build here would be manufacturing demand for a surface LE31 does not have.** The honest value of this pick is the **three written rules** — and LE31's corpus needs them written down *before* feature 428's population rule has to be written, so that the two land as a pair rather than one after the other.

## Data model

**None. This artifact adds no table, no column, no index and no constraint.** The defer artifact is documentation only.

⭐ **The rules are recorded here so that a future surface can be built against them without re-deriving them:**

| rule | the mechanism, in the artifact's words | the LE31-side statement, if it is ever built |
|---|---|---|
| incompleteness is a fact | *"treats that as a first-class fact rather than a rounding error"* | *"A feed that does not cover the period it claims to cover fails a check, and the failure is surfaced."* |
| the check fails loudly | *"The loader raises a failed completeness check; the dashboard shows a banner"* | *"Two surfaces refuse the quiet path: the producer will not certify the feed, and the consumer will not hide the consequence."* |
| symmetric exclusion | *"excludes the unmatched day from *both* sides of the ratio"* | *"An unmatched record is removed from the numerator and the denominator alike, so the ratio describes the population it actually measured."* |
| self-disclosure | *"and says so"* | *"The answer states which records it excluded and why."* |

⭐ **The fourth rule is the one that binds to LE31's existing schema if a surface ever needs it.** `Visit.closed_at` is `datetime | None` (`models.py:135`), `Shift.closed_at` is likewise nullable, and `OrderItem` carries a nullable `served_at`. ⭐ **Feature 428 owns the `NULL`-drop defect for `Visit.closed_at`; this rule says what to do when the record is missing from the *input* rather than from the *population*.**

## Implementation steps

**There are no implementation steps. This is a `defer` artifact.** ⭐ **A coding agent handed this contract must NOT implement it.** The deliverable is the file you are reading, plus the four sentences the artifact adds to the corpus's vocabulary.

1. ⭐ **Do not write code.** Do not add a table, a column, a check, a route or a test.
2. ⭐ **Do not adopt the artifact's code.** FastAPI + LangGraph + a Postgres warehouse over CSV extracts is off-LE31-stack for v1; only the four rules transfer.
3. **Read** `features/428-le31-avg-dwell-silently-excludes-still-open-visits-first-party-a-null-closed-at-row-is-dropped-by-avg-with-no-signal-v1-open-visit-aggregate-rule.md` before writing anything at all about aggregates — ⭐ **it owns the nearest LE31 surface, and it is a `build`.** ⭐ **Do not restate or re-implement it.**
4. **Read** `features/405-le31-service-day-boundary-first-party-no-business-date-column-on-any-core-table-charter-3-5-says-time-is-utc-while-the-linear-project-says-paris-timezone-v1-service-day-boundary-and-business-date.md` — ⭐ **a ratio needs a population, and a population needs a business date; 405 owns the boundary.**
5. ⭐ **If a future pass builds the disclosure rule, it must land the *exclusion* and the *disclosure* together.** An exclusion without disclosure is feature 428's defect with a different word for it; a disclosure without exclusion is a footnote on a number that is still wrong. ⭐ **The artifact states both in one sentence, and the two halves are not separable in practice.**

## Telegram interaction

**None.** This artifact adds no command, changes no command and changes no FSM state. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched.** ⭐ **This artifact must not be read as a proposal to add an owner-facing analytics bot** — that would be v2-AI work, and the corpus's own v2-AI vocabulary is feature **396** (`servicewhy`), which this artifact must not restate.

## Dependencies

- ⭐ **Feature 428** — *"LE31 avg dwell silently excludes still-open visits"*. ⭐ **The nearest LE31 surface and the corpus's existing aggregate-population rule; it is a `build`, and it owns the *silent* half of this vocabulary.** Read it first.
- ⭐ **Feature 405** — the service-day boundary and the missing `business_date` column. ⭐ **A ratio needs a population and a population needs a day; 405 owns the day.**
- ⭐ **Feature 396** — `koangwy/servicewhy`, the *deterministic verifier and insufficient evidence* vocabulary. ⭐ **The corpus's existing home for "the answer must show its work".** Adjacent, not competing — 396 is about *verification of a claim*, this artifact is about *the population a ratio describes*.
- ⭐ **Feature 123** — the deterministic-operator-output golden test. ⭐ **The corpus's home for measurement harnesses.**
- ⭐ **Feature 549 / 569** — first-party aggregate and attribution rules. ⭐ **Read before writing about any ratio LE31 computes.**
- **Feature 402 / 403** — database-level permission enforcement and the role allowlist. ⭐ **Read if a future pass binds *who* may see a banner to *what role*; this artifact does not decide that.**
- ⭐ **Feature 493 / 382** — the bill-close and ledger-write idempotency keys. ⭐ **The corpus's existing answer to "the same thing happens twice"; adjacent, not re-picked.**

## Open questions

**These are owner decisions. No implementer may act on this artifact until they are answered, because the answers decide whether a build is ever warranted.**

1. ⭐ **Does LE31 ever compute a ratio?** ⭐ **Recorded default: not answered by this artifact — the question is out of scope for a `defer`.** The honest position is that LE31's charter P1 asks for *covers today, sales, tips, avg dwell, top items* — **four absolute numbers and one average, and no ratio at all.** Whether a ratio ever appears is a product decision, not a research finding.
2. ⭐ **Which rule owns the aggregate population — feature 428's, this one, or a third?** ⭐ **Recorded default: not decided here.** ⭐ **The parent verified 428 does *not* mention an incomplete *input* feed** — its grep is in the report above — **so today they cover two different situations. But they will meet, and the corpus should decide which one states the population rule.**
3. ⭐ **Is the disclosure shown to the owner, or only to the developer?** ⭐ **Recorded default: not decided.** The artifact shows a banner *and* says so in the answer. LE31's charter §3.2 makes explicit operational state a safety principle — ⭐ **a silently-wrong number is the exact failure that principle exists to prevent, so a disclosure surface would be a charter-consistent choice. But it is not this artifact's call.**
4. ⭐ **Does this belong in v1 or v2?** ⭐ **Recorded default: v1 as a *cross-section reference*, because the *rules* are stack-neutral.** ⭐ **If a build is ever proposed, it must be re-gated on its own — the bucket recorded here is the bucket of the *vocabulary*, not of a future build.**
5. ⭐ **Is the corpus's existing idiom (feature 396's insufficient-evidence vocabulary) sufficient, making this artifact redundant?** ⭐ **Recorded default: not decided.** 396 owns *whether a claim is supported*; this artifact owns *which population a number describes*. The parent's sweep proves the corpus owns neither the completeness check nor the symmetric exclusion.

## Why this matters

**Because LE31's corpus has the *quiet* half of this rule and not the *loud* half, and the loud half is the one that keeps a number honest.**

Look at what the corpus actually holds. ⭐ **There are 11 files that contain the word "completeness"** — and the parent read them: every one uses it in a different sense (a complete audit record, a completeness audit log). ⭐ **A tighter pattern for a completeness *check* on an input returns 0 files.** There are 85 files that mention an answer stating its own assumptions. There are **46** files about a row being silently dropped. ⭐ **And there is 8 files about "both sides", none of which is a ratio.**

⭐ **Feature 428 is the sharpest example.** It proves by EXECUTION — against LE31's own `models.py`, built into a throwaway SQLite database — that `AVG` over visits drops the still-open one and that *"The defect is that the two AGREE: the naive query gives no signal that it dropped a row."* ⭐ **That is a superb piece of work about a *silent* loss. And it is about a loss the reader cannot see, in a population the reader believes is complete.**

⭐ **Pick A is the missing half.** A feed that is *incomplete* is a different situation from a population that is *open*. A closed visit with no labour record is not an open row that dropped out of an average; it is a **gap in the input**, and the two need opposite treatment. ⭐ **If you exclude a missing labour day from only one side of the ratio, the number moves; if you exclude it from both sides, the number stays true to the population it measured.** ⭐ **And then — and this is the part the corpus has no word for — the answer has to say so.**

⭐ **Why this is worth a `defer` and not a `build`:** because there is **nothing to attach it to.** LE31's shipped backend has one router with two routes and one bot with two commands. There is no `/api/reports/today`, no ratio, no denominator, no dashboard and no banner. ⭐ **Building a completeness-check subsystem for a system with no aggregates would be building an answer to no question.** ⭐ **The value of this pick is the vocabulary, and the vocabulary is worth taking *before* feature 428's population rule is written, so the two land as a pair.**

⭐ **And note what this artifact is careful about.** It says *"the platform treats that as a first-class fact rather than a rounding error"* and *"The inventory domain is simulated… The UI, `/api/health` and every inventory answer say that this domain is simulated."* ⭐ **It is a demonstration, and it says so — and the parent records that the artefact's own data is fictional, so nothing here is evidence about a real restaurant. It is evidence about a *way of writing software*.**

## Evidence

**External, read from the in-window README on 2026-12-19 by the parent** (the file is on disk at `/tmp/le31-daily-2026-12-19/gh/readme-korekiran__restaurant-ai-agents.md`; the parent re-read it from disk rather than taking the fetch pass's account):

- **Lines 44–48, verbatim:** *"**The labour feed is incomplete**, and the platform treats that as a first-class fact rather than a rounding error. There is no labour record for Halyard Oyster Bar on 2026-10-25. The loader raises a failed completeness check; the dashboard shows a banner; and any labour answer covering that date excludes the unmatched day from *both* sides of the ratio and says so. A naive implementation would quietly report a labour percentage that is too low."*
- **Line 18, verbatim:** *"**Every number comes from SQL.** The language model only writes the sentence around numbers that were already computed, and what it writes is checked against those numbers before it reaches the screen."*
- **Lines 19–22, verbatim:** *"With no model configured the app runs in *deterministic demo mode*: identical numbers, templated wording, clearly labelled as such in the UI."*
- **Line 257, verbatim:** *"**The warehouse reconciles to the files.** The loader re-reads each extract and…"*
- **Line 213, verbatim:** *"narration ── LLM writes the prose, then the grounding check verifies…"*
- **Repo metadata, from a direct `GET /repos/korekiran/restaurant-ai-agents` (HTTP 200, saved as `gh/repo-korekiran__restaurant-ai-agents.json`):** `full_name` = `korekiran/restaurant-ai-agents`; `html_url` = https://github.com/korekiran/restaurant-ai-agents; `description` = *"Two AI agents (analytics and inventory) over a SQL warehouse: every number from certified SQL, every sentence grounding-checked."*; `language` = `Python`; `license.spdx_id` = **`MIT`**; `stargazers_count` = **0**; `forks_count` = **0**; `size` = **135 KB**; `created_at` = **2026-12-16**; `pushed_at` = **2026-12-17**; `archived` = `false`; `fork` = `false`; `topics` = **`["ai-agents", "data-engineering", "fastapi", "langgraph", "react", "sql"]`**.
- ⭐ **The artifact's own data is fictional, and the artifact says so.** Its README states: *"Fictional locations. Demonstration data, not real operational records."* ⭐ **Nothing in this contract asserts that the artifact runs in production, that it has users, or that its rules work at scale.** The repo has **★0 / ⑂0**.

**The corpus's own record, re-derived by the parent on 2026-12-19** over all **1,026** corpus files (`features/` 530 + `specs/` 496):

- `completeness check|failed completeness|incomplete feed|incomplete extract|completeness fail` → **0 files.**
- `golden question|golden set|golden case` → **0 files.**
- `both sides` → **8 files** — ⭐ **and the parent read all eight: every one is a row-versus-row relationship** (`features/431`, `441`, `443`, `494`, `542`, `567`, `587`, `602` and one spec). **None is a ratio, and none excludes a record from a denominator.**
- `denominator` → **11 files**, `unmatched` → **5 files** — ⭐ **none of the sixteen is an aggregate-exclusion rule.**
- `silently (drop|exclud|ignor)|dropped by .{0,20}avg|no signal` → **46 files**, ⭐ **of which feature 428 is the authoritative statement of the *silent* rule.**
- ⭐ **The `completeness` word appears in 11 files** — the parent read them; **all eleven use it in a different sense** (a complete audit record, a completeness audit log). **None is a completeness check on an input feed.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py` — lines 27–191; **ten model classes**: `Table`/`TableStatus`, `AppUser`, `MenuItem`, `Batch`, `StockEntry`, `Visit`, `OrderItem`, `Bill`, `DerivedTip`, `Shift`, plus the enums `ItemStatus`, `PaymentMethod`, `UserRole`, `StockReason`. ⭐ **No completeness, quality, exclusion, notification or alert class.**
- `backend/app/models.py` — the one `UNIQUE` constraint in the whole schema is `visit_id: int = Field(foreign_key="visit.id", unique=True)` (the `Bill`), ⭐ **a data constraint, not a guard.**
- `backend/app/routers/` — the parent's listing returned `__init__.py` and `tables.py`; the router holds `GET /` and `POST /{table_id}/seat`. ⭐ **No `reports` router.**
- `backend/app/bot/cook_bot.py` — commands `start_today` and `help`. ⭐ **No analytics, no KPI, no ratio.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The silent NULL-drop in aggregates.** Feature **428**. ⭐ **The corpus's authoritative statement of the *quiet* half of this vocabulary, and a `build`.** Adjacent, complementary, not re-picked.
- ⭐ **The business date.** Feature **405**. ⭐ **A ratio needs a population and a population needs a day.** Not re-picked.
- ⭐ **Deterministic verifier and insufficient evidence.** Feature **396**. ⭐ **The corpus's home for "the answer must show its work"; adjacent to the disclosure half, not competing.** Not re-picked.
- ⭐ **Deterministic operator output / golden test.** Feature **123**. Not re-picked.
- ⭐ **The simulated-domain labelling.** ⭐ **The artifact's own *"the inventory domain is simulated… every inventory answer says that this domain is simulated"* is the closest corpus neighbour of Pick C's sample-vs-live separation. Recorded, not re-picked here.**
- ⭐ **The v2-AI agent layer, the grounding check and the golden-question suite.** ⭐ **Owned by features 396, 123, 289 and 281-306. All `defer`, all v2-AI. Not re-picked.**
- ⭐ **Idempotency keys on computed writes.** Features **493**, **382**. Not re-picked.
