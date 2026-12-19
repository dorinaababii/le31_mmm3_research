# Feature 605 — `akhileshhuded369-servesmart-restaurant-management-mit-python-fastapi-sqlalchemy-websocket-qr-table-token-regenerate-invalidates-old-token-scan-counts-seeded-sample-separate-from-live-orders-v1-revocable-capability-credential-vocabulary` (defer)

> **Slug:** `akhileshhuded369-servesmart-restaurant-management-mit-python-fastapi-sqlalchemy-websocket-qr-table-token-regenerate-invalidates-old-token-scan-counts-seeded-sample-separate-from-live-orders-v1-revocable-capability-credential-vocabulary`  ·  **HANDOFF:** `specs/akhileshhuded369-servesmart-restaurant-management-mit-python-fastapi-sqlalchemy-websocket-qr-table-token-regenerate-invalidates-old-token-scan-counts-seeded-sample-separate-from-live-orders-v1-revocable-capability-credential-vocabulary-HANDOFF.md`
>
> **Pick C of Daily Research 2026-12-19 (the daily research cron's 7-day pass).** **EXTERNAL cross-section reference**, read from an in-window README. **Vocabulary only — no code.**
>
> **Source:** https://github.com/Akhileshhuded369/ServeSmart-Restaurant-Management — ⭐ **`license.spdx_id` = `None` — the GitHub API returns NO `license` object for this repository (§3.2 NOASSERTION).** ⭐ **The mechanism is therefore READ-ONLY vocabulary and no code may ever be taken from this artifact.** **★0 / ⑂0**, **Python** ✓ ON-STACK (FastAPI + SQLAlchemy 2.0 + WebSockets), **8,306 KB**, `archived=false`, `fork=false`.
>
> **Window:** `created_at` **2026-12-16** AND `pushed_at` **2026-12-16** — ⭐ **IN-WINDOW BY BOTH FIELDS** (a 3-day-old repo). Description (verbatim, GitHub API direct-GET 2026-12-19): *"ServeSmart - QR-First Smart Restaurant Management System (FastAPI, React, TypeScript, WebSockets, ML Analytics)"*. Topics: **none** (the repo carries no topics).
>
> ⭐ **THE NEW MECHANISM:** the parent's sweep over all **1,026** corpus files returns **0** for `regenerat\w*.{0,60}(invalidat|revoke|supersede)|invalidat\w*.{0,60}(regenerat|old token|previous)|supersed\w*.{0,40}token|old token`, **0** for `scan count|track scan|scan_count|scanCount`, **0** for `never marked paid|marked paid without|without confirmation|explicitly confirmed.{0,30}settlement`, **0** for `seeded sample|sample records vs live|sample data vs live|distinguish.{0,30}(sample|demo) (from|data)|demo data.{0,30}(live|real)|synthetic.{0,30}(vs|versus).{0,20}live`, and **0** for `is_sample|is_demo|is_synthetic|sample_flag|demo_flag|fake_data|seeded_flag`.
>
> **Evidence, verbatim from the README (line 14):**
>
> > *"Generate unique Table QR & Entrance QR codes, download PNGs, print formatted table tent cards, activate/deactivate, **regenerate (invalidating old tokens)**, delete, and **track scan counts**."*
>
> **Also verbatim (line 26):** *"Automated subtotal + tax + discount calculation, explicitly confirmed test-mode UPI/Card/Cash settlement (**never marked paid without confirmation**)…"*
>
> **Also verbatim (line 28):** *"…and **explicit separation of seeded sample records vs live database orders**."*
>
> **Bucket: v1** (architecture vocabulary). **Verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; the LE31-side absence is proved by the parent's sweep and by reading `backend/app/`). **Confidence: high** for the mechanism; **low** for the demand.

## Goal

Retain the **`regenerate-invalidates-the-old-token`** rule — together with the **`activate/deactivate`** lifecycle, the **`track scan counts`** measurement and the **`seeded-sample-vs-live-orders`** separation — as a persistent cross-section reference for LE31's v1 *revocable-capability* discipline, and record — as a written vocabulary — the four rules LE31's own corpus has never stated together:

1. **A capability is a credential with a lifecycle.** A QR table code can be activated, deactivated, regenerated and deleted — ⭐ **and regenerating it invalidates the old token, so the printed card and the live capability cannot drift apart.**
2. **A credential can be measured without being trusted.** The scan count is tracked, so the owner can see that a table's code was never used. ⭐ **Measurement without trust is different from authorisation.**
3. **A settlement state is unreachable without an explicit act.** A bill is never marked paid without a confirmed settlement.
4. **Demo data and live data are different populations, not different rows in one table.** Seeded sample orders are kept explicitly separate from live database orders.

⭐ **No v1 code ships today.** The artifact is a document.

## Scope

**In scope (defer artifact):**

- A written record of the **credential-lifecycle** rule — *"a capability that can be handed out is a credential: it can be activated, deactivated, regenerated and deleted, and regenerating it revokes the previous instance."*
- A written record of the **measurement-without-trust** rule — *"a scan count records that a code was used; it does not grant anything."*
- A written record of the **settlement-needs-an-act** rule — *"a bill is never in the paid state without a confirmed settlement."*
- A written record of the **sample-vs-live separation** rule — *"seeded rows and live rows are different populations, and the distinction is explicit rather than inferred from a flag."*
- A **first-party gap record**: what LE31's own schema and code do and do not have today (see *Description*).

## Out of scope

**Defer artifact — the following is explicitly NOT in scope:**

- **Any change to `backend/app/models.py`, `backend/app/routers/`, `backend/app/bot/cook_bot.py` or `index.html`.**
- ⭐ **Any adoption of the artifact's code — this is a licence constraint, not a preference.** The GitHub API returns **no `license` object** for this repository. ⭐ **Under §3.2 that is NOASSERTION, and the corpus's own rule (`github-spdx-case-sensitive-license-filter`) is that an absent SPDX id is not a permissive licence.** ⭐ **Only the *read* vocabulary transfers. A future pass that wants to build from this artifact must first establish a licence.**
- ⭐ **The customer-facing QR ordering flow.** The corpus owns the QR-menu vocabulary: feature **248** (`Antosha122/qr_qod_mobile_menu` — a QR menu in a Telegram bot) and feature **11** (*customer QR menu*). ⭐ **This slice must not restate either.**
- ⭐ **The virtual queue, the WebSocket ticket board, the 3D homepage, the floor map and the ML demand forecast.** All of them are features of a multi-surface product LE31 does not have. ⭐ **None is re-picked.**
- ⭐ **The payment, invoicing and tax/discount calculation.** The corpus owns money rules: features **410**, **411**, **457**, **532**, **534**, **535**, **583** (and feature **587** for the unit a portion is sold in). ⭐ **Not re-picked.**
- ⭐ **The seeded-sample separation is also the nearest cousin of Pick A's "the inventory domain is simulated" labelling.** ⭐ **Both are *data-honesty* rules; they are recorded side by side and only Pick C's is picked, because Pick A's own pick is the aggregate-exclusion rule.**
- **Any AI capability in LE31 v1.** Charter §3.4. (The artifact's 5-day ML demand forecast is an analytics surface LE31 does not have.)

## Description

### The mechanism, as observed on 2026-12-19

Read verbatim from `gh/readme-Akhileshhuded369__ServeSmart-Restaurant-Management.md` (the parent re-read the file from disk; the quote is reproduced in *Evidence*):

- **The QR code is a credential, not a label.** *"Generate unique Table QR & Entrance QR codes, download PNGs, print formatted table tent cards, activate/deactivate, regenerate (invalidating old tokens), delete, and track scan counts."* ⭐ **Five operations on one artifact: generate, activate, deactivate, regenerate, delete — plus a measurement.** ⭐ **And the load-bearing clause is the parenthetical: *regenerating invalidates the old token*.** ⭐ **That is what keeps the physical card honest: reprinting the card is what revokes the old capability, because the old token is dead the moment the new one exists.**
- **The lifecycle is stated in the artifact's own architecture rule.** *"A customer must scan an active **Entrance QR** (for the virtual queue) or **Table QR** (to unlock that table's digital menu and place an order)."* ⭐ **"An active" — the word is load-bearing. There are inactive codes, and an inactive code is refused.**
- **The settlement needs an explicit act.** *"explicitly confirmed test-mode UPI/Card/Cash settlement (never marked paid without confirmation)"* ⭐ **and this is stated in a demo artifact whose payments are explicitly test-mode — which makes the sentence stronger, not weaker: even in test mode the artifact refuses to fake a settlement.**
- **The data populations are separated.** *"explicit separation of seeded sample records vs live database orders"* ⭐ **and the artifact makes that separation *visible* in the analytics section, so a reader is never misled about which rows they are reading.**

### LE31's own position today, read directly from the shipped code

- ⭐ **LE31 has no QR, no token, no scan and no capability concept.** The parent's grep for `qr|scan_count|scan` across `backend/` returns **0 hits**; `invalidat|regenerat|revoke` returns **0 hits**; and the schema-shape grep for `class .*Token|class .*Qr|class .*QR|class .*Scan` returns **0 files.**
- ⭐ **LE31's `Table` is a *dining* table, not a credential.** `models.py:64` defines `class Table(SQLModel, table=True)` with `TableStatus` (`free`/`seated`/`ordered`/`billed`/`dirty`). ⭐ **There is no second table-like concept in LE31 that could carry a *capability*, so the corpus has no word for a credential at all.**
- ⭐ **There is no payment state to gate.** The schema's `Bill` carries a `PaymentMethod` enum and money columns, ⭐ **but the shipped backend has no payment route and no write path for a bill** — the parent's router listing shows only `GET /` and `POST /{table_id}/seat`. ⭐ **So "never marked paid without confirmation" is, today, trivially true of LE31 for a reason that has nothing to do with the rule: nothing marks it paid at all.**
- ⭐ **The only `UNIQUE` constraint in the whole schema is `bill.visit_id`** (`models.py:159`) — ⭐ **a data constraint, not an authorisation mechanism, and not a revocable credential.**

### Why this is a cross-section reference and not a build

⭐ **There is no capability to revoke.** LE31 has no QR code, no shareable link, no token and no second machine. ⭐ **A revocable credential implies a credential holder other than the server, and charter §3.2 commits LE31 to a single, online, server-authoritative VPS** — ⭐ **and feature 557 states verbatim that LE31 v1 has no *device* concept, which is the nearest cousin of this rule.** ⭐ **Filing a build here would be manufacturing demand for a sharing surface LE31 does not have, out of a repository with no declared licence.** The honest value of this pick is the **four written rules** — and the credential-lifecycle rule in particular is the kind of thing that is cheap to write down now and expensive to retrofit.

## Data model

**None. This artifact adds no table, no column, no index and no constraint.** The defer artifact is documentation only.

⭐ **The rules are recorded here so that a future surface can be built against them without re-deriving them:**

| rule | the mechanism, in the artifact's words | the LE31-side statement, if it is ever built |
|---|---|---|
| the capability is a credential | *"Generate unique Table QR & Entrance QR codes… activate/deactivate"* | *"A capability that can be handed out is a credential with an explicit lifecycle."* |
| regeneration revokes | *"regenerate (invalidating old tokens)"* | *"Issuing a new instance revokes the previous one, so the printed card and the live capability cannot drift apart."* |
| only an active one works | *"A customer must scan an active Entrance QR… or Table QR"* | *"An inactive credential is refused; existence is not authorisation."* |
| measure without trusting | *"track scan counts"* | *"A credential can record that it was used without granting anything."* |
| settlement needs an act | *"never marked paid without confirmation"* | *"A money state is unreachable without an explicit user action."* |
| populations, not flags | *"explicit separation of seeded sample records vs live database orders"* | *"Demo rows and live rows are different populations, and the distinction is explicit."* |

⭐ **The fifth and sixth rules are the ones that tie back to LE31's existing work.** Feature **428**'s remedy is a *written population rule* about which rows an aggregate counts — ⭐ **and the sample-vs-live separation is the same instinct applied to a different axis: not *which rows are in scope* but *which rows are real*.**

## Implementation steps

**There are no implementation steps. This is a `defer` artifact.** ⭐ **A coding agent handed this contract must NOT implement it.** The deliverable is the file you are reading, plus the six sentences the artifact adds to the corpus's vocabulary.

1. ⭐ **Do not write code.** Do not add a table, a column, a route, a bot command or a test.
2. ⭐ **Do not adopt the artifact's code.** ⭐ **The repository has NOASSERTION licence (no `license` object in the GitHub API response).** ⭐ **Even if a licence is later established, the artifact is a React + Three.js + WebSocket multi-surface product; only the six rules transfer.**
3. **Read** `features/248-Antosha122-qr_qod_mobile_menu-mit-qr-menu-telegram-bot-restaurant-business-fine-tuning-ordering-in-telegram-bot-v1-qr-menu-telegram-bot-cross-section.md` and `features/11-customer-qr-menu.md` before writing anything about QR ordering — ⭐ **they own the QR-menu vocabulary and this artifact must not restate them.**
4. **Read** `features/557-v1-a-settled-transaction-cannot-be-voided-without-the-owners-pin.md` — ⭐ **it owns the device-revocation concept and records verbatim that LE31 has no device surface.** ⭐ **This artifact's credential lifecycle is a different shape (a token, not a device), but a future implementer must know the difference.**
5. **Read** `features/29-owner-no-account-live-floor-link.md` — ⭐ **the corpus's only QR-token-adjacent file (`token lifecycle|activate.{0,20}deactivate|qr lifecycle|credential lifecycle|revoke.{0,30}token|token.{0,20}revoke` → 4 files, of which this is one).** ⭐ **It is a *floor link for an owner without an account*, and the parent read it: it does not own a regeneration-invalidation rule.** ⭐ **A future pass must read it before building a QR/token surface.**
6. ⭐ **If a future pass builds the credential-lifecycle rule, it must land the *revocation* and the *measurement* together.** A credential that can be revoked but cannot be counted is unobservable; a credential that can be counted but not revoked is a permanent leak. ⭐ **The artifact states both in one sentence, and the two are not separable in practice.**
7. ⭐ **Before building anything from this artifact, establish a licence.** ⭐ **A NOASSERTION repository contributes vocabulary only, permanently, unless its owner publishes terms.**

## Telegram interaction

**None.** This artifact adds no command, changes no command and changes no FSM state. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched** — and ⭐ **this artifact must not be read as a proposal to give the cook bot a QR-scannable table capability.** ⭐ **The artifact's QR flows are customer-facing; LE31's charter §3.1 makes the customer-facing surface the waiter web UI, and §3.4 forbids customer-facing AI.**

## Dependencies

- ⭐ **Feature 248** — `Antosha122/qr_qod_mobile_menu`, the QR menu in a Telegram bot. ⭐ **The corpus's QR-menu vocabulary. Read it first; this artifact must not restate it.**
- ⭐ **Feature 11** — the customer QR menu. ⭐ **The corpus's second QR-menu file.**
- ⭐ **Feature 29** — the owner floor link for a user without an account. ⭐ **The corpus's closest *token* neighbour, and one of only 4 files that mention a token lifecycle.** Not re-picked.
- ⭐ **Feature 557** — the owner-PIN void gate and the device-revocation concept. ⭐ **The corpus's authority on revocation; records verbatim that LE31 has no device surface.** Adjacent, not competing.
- ⭐ **Feature 428** — the aggregate population rule (*"a `NULL` row is dropped by `AVG` with no signal"*). ⭐ **The corpus's existing *population* discipline, and the nearest neighbour of the sample-vs-live separation.** Read it before writing about populations.
- ⭐ **Features 410 / 411 / 457 / 532 / 534 / 535 / 583** — the money rules and the bill's immutable columns. ⭐ **The corpus's authority on money state; the "settlement needs an act" rule must not contradict them.**
- ⭐ **Feature 402 / 403** — database-level permission enforcement and the role allowlist. ⭐ **Read if a future pass binds *who* may regenerate a credential to *what role*; this artifact does not decide that.**
- ⭐ **Feature 469** — the wildcard-CORS waiter API. ⭐ **The corpus's only origin rule, and the mirror image of "only an active credential works". Recorded, not merged.**

## Open questions

**These are owner decisions. No implementer may act on this artifact until they are answered, because the answers decide whether a build is ever warranted.**

1. ⭐ **Does LE31 ever hand out a capability that outlives the request?** ⭐ **Recorded default: not answered by this artifact — the question is out of scope for a `defer`.** ⭐ **The honest position is that LE31 v1 is a single-venue, single-server product with two operational surfaces and no customer surface at all; the corpus's own feature 29 exists precisely because *"an owner with no account"* needed a floor link, which is the one place the question is already live.**
2. ⭐ **Who may regenerate a credential, and does the old copy get told?** ⭐ **Recorded default: not decided here.** The artifact says the old token is invalidated; ⭐ **it does not say the party holding the old card is notified, and for a printed card in a restaurant that is the whole point.** ⭐ **The corpus's role model (features 402, 403) would decide *who* may regenerate, but it does not decide *whether the old holder is told*.**
3. ⭐ **Is the sample-vs-live separation a population split, a flag, or a separate database?** ⭐ **Recorded default: not decided.** ⭐ **The artifact says *"explicit separation"* without saying which of the three it means, and the parent's sweep finds 0 corpus files for `is_sample|is_demo|is_synthetic|sample_flag|demo_flag|fake_data|seeded_flag`.** ⭐ **This is a real gap in the source artifact's own precision, and it is recorded rather than resolved.**
4. ⭐ **Does the licence question kill this artifact?** ⭐ **Recorded default: not answered — and the answer does not kill the *vocabulary*.** ⭐ **The mechanism was read, the rules are recorded, and the artifact contributes no code. A future pass that wants to *build* from it must first establish a licence; a future pass that wants to *use the vocabulary* needs nothing.**
5. ⭐ **Does this belong in v1 or v2?** ⭐ **Recorded default: v1 as a *cross-section reference*, because the *rules* are stack-neutral.** ⭐ **If a build is ever proposed, it must be re-gated on its own — the bucket recorded here is the bucket of the *vocabulary*, not of a future build.**

## Why this matters

**Because "I gave that QR code to someone and it is still valid" is a security failure that LE31 has no vocabulary for at all.**

Look at what the corpus actually holds. ⭐ **There are 4 files that mention a token lifecycle, and 2 that mention a QR bound to a tenant or site.** ⭐ **There are 0 files that mention regenerating a credential invalidating the previous one. There are 0 that mention a scan count on a credential. There are 0 that mention separating seeded sample rows from live rows.** ⭐ **And there are 0 that mention a payment state being unreachable without a confirmation.**

⭐ **Feature 248 is the corpus's QR-menu reference and it is about the *menu*, not the *credential*.** Feature 29 is the corpus's token reference and it is about a *floor link for an owner without an account*. ⭐ **Neither says what happens when the link needs to be withdrawn** — and a printed table card is exactly the artefact that cannot be un-printed.

⭐ **The rule that bites is the parenthetical.** *"regenerate (invalidating old tokens)"* — ⭐ **it says the *new* instance revokes the *old* one, which is the opposite of the common pattern where issuing a new code leaves the old one alive and nobody notices for a season.** ⭐ **In a restaurant, a table card lives on a table. When the restaurant reprints a card because the laminate tore, the old capability dies with it. That is one sentence, and LE31's corpus does not have it.**

⭐ **The scan count is the quiet half and it is the more useful half.** *"track scan counts"* — ⭐ **the artifact counts that a code was used, without letting the count grant anything.** ⭐ **That separation is the one the corpus most often collapses: a "seen" flag that quietly becomes an authorisation.** ⭐ **LE31's own §3.2 is emphatic that operational transitions are explicit user actions, and a capability that activates itself because it was scanned is the exact opposite of that.**

⭐ **The settlement rule reads as obvious until you notice where it sits.** *"never marked paid without confirmation"* — ⭐ **it appears in a demo whose payments are explicitly test-mode.** ⭐ **A demo that refuses to fake a settlement even in test mode is stating the rule as a discipline, not as a feature.** ⭐ **And LE31, today, satisfies it for the wrong reason: nothing marks a bill paid at all. That is a coincidence, not a discipline, and the corpus should say so.**

⭐ **Why this is worth a `defer` and not a `build`:** because **there is nothing to revoke.** ⭐ **LE31 has no QR code, no shareable link, no token and no customer surface; its `Table` is a dining table; the only unique constraint in the whole schema is `bill.visit_id`; and feature 557 states in its own contract that LE31 v1 has no device concept.** ⭐ **A revocable capability also implies a §3.2 tension — a second holder outside the server — which is an owner-level charter decision, and this artifact does not make it.**

⭐ **And the licence must not be rounded up.** ⭐ **The GitHub API returns no `license` object for this repository, and the corpus's own rule is that an absent SPDX id is NOASSERTION, not permissive.** ⭐ **That is why this contract is a vocabulary slice and not an adoptable mechanism — and it is stated in the contract, in the HANDOFF, and in the report rather than left to be discovered later.**

## Evidence

**External, read from the in-window README on 2026-12-19 by the parent** (the file is on disk at `/tmp/le31-daily-2026-12-19/gh/readme-Akhileshhuded369__ServeSmart-Restaurant-Management.md`; the parent re-read it from disk rather than taking the fetch pass's account):

- **Line 14, verbatim:** *"- Generate unique Table QR & Entrance QR codes, download PNGs, print formatted table tent cards, activate/deactivate, regenerate (invalidating old tokens), delete, and track scan counts."*
- **Line 5, verbatim:** *"> **Core Architecture Rule:** The public 3D homepage introduces the ServeSmart platform and **never** exposes the restaurant food menu directly. A customer must scan an active **Entrance QR** (for the virtual queue) or **Table QR** (to unlock that table's digital menu and place an order)."*
- **Line 26, verbatim:** *"8. **Billing, Test-Mode UPI Payment & PDF Invoices** - Automated subtotal + tax + discount calculation, explicitly confirmed test-mode UPI/Card/Cash settlement (never marked paid without confirmation), ReportLab PDF invoice download, and print view."*
- **Line 28, verbatim:** *"9. **Smart Analytics (`Pandas`, `NumPy`, `Scikit-learn`, `Chart.js`)** - Daily/weekly/monthly revenue trends, popular dishes, peak restaurant hours, average wait time, 5-day ML Linear Regression demand forecast, and explicit separation of seeded sample records vs live database orders."*
- **Repo metadata, from a direct `GET /repos/Akhileshhuded369/ServeSmart-Restaurant-Management` (HTTP 200, saved as `gh/repo-Akhileshhuded369__ServeSmart-Restaurant-Management.json`):** `full_name` = `Akhileshhuded369/ServeSmart-Restaurant-Management`; `html_url` = https://github.com/Akhileshhuded369/ServeSmart-Restaurant-Management; `description` = *"ServeSmart - QR-First Smart Restaurant Management System (FastAPI, React, TypeScript, WebSockets, ML Analytics)"*; `language` = `Python`; ⭐ **`license` = the API response carries NO `license` object (`license.spdx_id` = `None`)**; `stargazers_count` = **0**; `forks_count` = **0**; `size` = **8,306 KB**; `created_at` = **2026-12-16**; `pushed_at` = **2026-12-16**; `archived` = `false`; `fork` = `false`; `topics` = **`[]`** (none).
- ⭐ **The artifact's own scope is recorded, not glossed.** Its README states that the payments are *"Test-Mode"* and that the analytics include *"explicit separation of seeded sample records vs live database orders"* — ⭐ **the artifact itself flags which of its numbers are real, which is the rule it is picked for.** ⭐ **Nothing in this contract asserts that the artifact runs in production, that it has users, or that its rules work at scale.** The repo has **★0 / ⑂0**.

**The corpus's own record, re-derived by the parent on 2026-12-19** over all **1,026** corpus files (`features/` 530 + `specs/` 496):

- `regenerat\w*.{0,60}(invalidat|revoke|supersede)|invalidat\w*.{0,60}(regenerat|old token|previous)|supersed\w*.{0,40}token|old token` → **0 files.**
- `scan count|track scan|scan_count|scanCount` → **0 files.**
- `never marked paid|marked paid without|without confirmation|explicitly confirmed.{0,30}settlement` → **0 files.**
- `seeded sample|sample records vs live|sample data vs live|distinguish.{0,30}(sample|demo) (from|data)|demo data.{0,30}(live|real)|synthetic.{0,30}(vs|versus).{0,20}live` → **0 files.**
- `is_sample|is_demo|is_synthetic|sample_flag|demo_flag|fake_data|seeded_flag` → **0 files.**
- `token lifecycle|activate.{0,20}deactivate|qr lifecycle|credential lifecycle|revoke.{0,30}token|token.{0,20}revoke` → **4 files** — ⭐ **and the parent read them: `features/29-owner-no-account-live-floor-link.md`, `features/438-le31-menu-item-has-no-availability-flag.md` and two specs. None owns a regeneration-invalidation rule.**
- `qr.{0,40}(tenant|restaurantid|site|business|venue)|tenant.{0,30}(qr|token)` → **2 files** — ⭐ **feature 248 and its spec. Neither is a credential-lifecycle rule.**
- ⭐ **So: the QR menu is owned, the floor-link token is owned, the device revocation is owned, the money state is owned — and the credential *lifecycle*, the *scan measurement*, the *seeded/live separation* and the *settlement-needs-an-act* rule are owned by nobody.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py` — lines 27–191; **ten model classes** and **five enums**. ⭐ **No `Token`, `Qr`, `Scan`, `Capability` or `Notification` class.**
- `backend/app/models.py:64` — `class Table(SQLModel, table=True)` with `TableStatus` (`free`/`seated`/`ordered`/`billed`/`dirty`) — ⭐ **a dining table, not a credential.**
- `backend/app/models.py:159` — `visit_id: int = Field(foreign_key="visit.id", unique=True)` — ⭐ **the one `UNIQUE` constraint in the schema; a data constraint, not an authorisation mechanism.**
- `backend/app/` — the parent's grep for `qr|scan_count|scan` → **0 hits**; `invalidat|regenerat|revoke` → **0 hits**.
- `backend/app/routers/` — `__init__.py` and `tables.py` (`GET /`, `POST /{table_id}/seat`). ⭐ **No payment route, no QR route, no session.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The QR menu in a Telegram bot.** Feature **248**. ⭐ **The corpus's QR-menu vocabulary. Not re-picked.**
- ⭐ **The customer QR menu.** Feature **11**. ⭐ **Not re-picked.**
- ⭐ **The owner floor link for a user without an account.** Feature **29**. ⭐ **The corpus's closest token neighbour, and one of only four files that mention a token lifecycle. Not re-picked.**
- ⭐ **The owner-PIN void gate and the device-revocation concept.** Feature **557**. ⭐ **Adjacent and owned; explicitly not the reason this pick was chosen. Not re-picked.**
- ⭐ **The aggregate population rule.** Feature **428**. ⭐ **The nearest neighbour of the seeded-sample separation — same instinct, different axis. Not re-picked.**
- ⭐ **The money rules and the bill's immutable columns.** Features 410, 411, 457, 532, 534, 535, 583. ⭐ **The corpus's authority on money state. Not re-picked.**
- ⭐ **The wildcard-CORS waiter API.** Feature **469**. ⭐ **The corpus's only origin rule, and the mirror image of "only an active credential works". Recorded, not merged.**
- ⭐ **The `wxyz47/kasirin` *"cancel/refund that returns the stock"* mechanism.** ⭐ **Considered as a candidate today and REJECTED as a duplicate of feature 400's void-restores-stock vocabulary.** ⭐ **Recorded here so a later pass does not re-derive it.**
