# Feature 585 — `husain-saifee-fmb-restaurant-inventory-management-mit-javascript-express-sqlite-day-finalization-http-409-api-enforced-day-lock-v1-closed-day-write-barrier-vocabulary` (defer)

> **Slug:** `husain-saifee-fmb-restaurant-inventory-management-mit-javascript-express-sqlite-day-finalization-http-409-api-enforced-day-lock-v1-closed-day-write-barrier-vocabulary`  ·  **HANDOFF:** `specs/husain-saifee-fmb-restaurant-inventory-management-mit-javascript-express-sqlite-day-finalization-http-409-api-enforced-day-lock-v1-closed-day-write-barrier-vocabulary-HANDOFF.md`
>
> **Pick B of Daily Research 2026-12-18 (the daily research cron's 7-day pass).** **EXTERNAL cross-section reference**, read from an in-window README. **Vocabulary only — no code.**
>
> **Source:** https://github.com/husain-saifee/fmb-restaurant-inventory-management — **MIT** ✓ §3.2 STRICTLY-COMPATIBLE, **★0 / ⑂0**, **JavaScript** (Express + React + SQLite), **2,285 KB**, `archived=false`, `fork=false`, `open_issues_count` = **8**.
>
> **Window:** `created_at` **2026-12-16T05:59:24Z** AND `pushed_at` **2026-12-16T06:01:54Z** — ⭐ **IN-WINDOW BY BOTH FIELDS** (a 2-day-old repo). Description (verbatim, GitHub API direct-GET 2026-12-18): *"Calm restaurant inventory tracking, recipe-aware daily usage logging, and 7-day weekly budget reporting with React, Express, and SQLite."* Topics (verbatim, 9): `budget-tracker`, `express`, `full-stack`, `inventory-management`, `kitchen-management`, `nodejs`, `react`, `restaurant-management`, `sqlite`.
>
> ⭐ **THE NEW MECHANISM:** the corpus owns the *business date* (feature **405**, `build`) and it owns *individual-object* refusals (features **438** and **522** — *"refused with 409"*; feature **533** — *"refused by 423"*). ⭐ **It owns nothing that closes a *period*.** The parent's sweep over all **1,000** corpus files returns **0 hits** for `(frozen|locked|sealed)[- ]?(period|day|month)|period.{0,20}(immutable|frozen|locked)` and **0 hits** for `close the books|books.{0,20}closed|closing process`. ⭐ **A whole *day* — not an object, not a column — being closed and refusing later writes is the one thing nobody owns.**
>
> **Evidence, verbatim from the README (line 51):**
>
> > **"Atomic Daily Operations & Day Locking**: Record menu servings, direct ingredient usage, and miscellaneous expenses for any date, then lock the day with `Finalize Day` to prevent accidental edits (`HTTP 409` enforced on the API)."
>
> **And (line 75), the storage-side half:**
>
> > **"Backend (`backend/`)**: Express 4 ESM server exposing REST endpoints with input validation, serialized SQLite transactions (`withTransaction`), foreign key enforcement, and day-finalization guards."
>
> **Bucket: v1** (architecture vocabulary). **Verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; the LE31-side absence is proved by the parent's sweep and by reading `backend/app/models.py`). **Confidence: high** for the mechanism; **medium** for the demand (LE31's *business date* does not exist yet — feature 405 is filed and is the hard prerequisite — so the gap is real but not yet reachable).

## Goal

Retain the **`day finalization` + `API-enforced day lock` + `HTTP 409`** triple-primitive as a persistent cross-section reference for LE31's *period* discipline, and record the one distinction the corpus has never made:

⭐ **LE31's corpus is full of rules about *objects* and full of rules about *columns*. It has no rule about a *period*.** A rule that says *"this bill cannot be edited"* (feature **532**) protects one bill. A rule that says *"this day cannot be edited"* protects **everything that happened in that day** — and, unlike an object-level rule, it protects it *without knowing in advance which objects will be written*.

The three rules, as the artifact states them:

1. **A day is a unit.** Servings, direct ingredient usage and expenses are recorded **for a date**.
2. **A day can be closed.** `Finalize Day` is an explicit, deliberate owner action — ⭐ **not a midnight job, not a timeout, not an implicit roll-over.**
3. **A closed day refuses writes, and the refusal is at the API.** `HTTP 409` — ⭐ **enforced by the server, not by a disabled button in the UI.**

⭐ **No v1 code ships today.** The artifact is a document.

## Scope

**In scope (defer artifact):**

- A written record of the **closed-period write barrier** — *"once a day is closed, no write to any row of that day is accepted; the refusal is a conflict (409), not a validation error."*
- A written record of the **explicit close** — *"closing a day is an owner action with its own name (`Finalize Day`), not a side-effect of the clock."*
- A written record of the **409-vs-422 distinction** — ⭐ **a closed day is a *conflict with current state*, not a malformed request.** The corpus already uses 409 for a *duplicate* (features 438, 522) and 422 for an *unknown code* (feature 439) — ⭐ **and it has never used 409 for *the period is over*.**
- A written record of the **serialised-transaction half** — ⭐ *"the guard lives inside the same serialised transaction as the write it refuses"*, so a close that races a write cannot half-apply.
- A **first-party gap record**: LE31's own position on periods today (see *Description*).

**Out of scope (defer artifact):**

- **Any change to `backend/app/models.py`, `backend/app/routers/`, `backend/app/bot/cook_bot.py` or `index.html`.**
- ⭐ **The business-date column itself.** Feature **405** owns it, and it is filed as a **`build`** — ⭐ **this artifact does not re-file, re-argue or re-scope 405, and this artifact's prerequisites are 405's, not this artifact's.** ⭐ **A future build of a day lock *cannot* land before 405, because a lock needs a day to lock.**
- **The ticket-code / day-scoped-sequence mechanism** (`K-YYMMDD-NNN`, `code_sequences`) that feature 405 already declined — ⭐ **this artifact declines it too, and for the same reason: it is an off-stack code shape, and only the vocabulary transfers.**
- **The artifact's own budget-reporting surface** (the *"7-day weekly budget reporting"* in its description). The corpus owns the owner's daily recap (feature **39**) and the audit-ready daily export (feature **496**); ⭐ **neither is re-picked here.**
- **Every individual object-level immutability rule in the corpus** — features 532, 583, 573, 578, 565, 572, 566, 567, 568, 570, 571, 574, 580. ⭐ **This artifact is about the *period*, and it must not become a second place where object rules live.**
- **The close-readiness-checkup concept.** Feature **505** owns it (readiness-then-close, with scheduling that does not authorise). ⭐ **Adjacent, not competing; read it before any future day-close design.**
- **Any change to how instants are stored.** Charter §7's *"Time is UTC"* is untouched by this artifact.
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`.

## Description

### The mechanism, as observed on 2026-12-18

Read verbatim from `gh/readme-husain-saifee__fmb-restaurant-inventory-management.md` line 51 (the parent re-read the file from disk):

- **A day is a unit of record.** *"Record menu servings, direct ingredient usage, and miscellaneous expenses **for any date**."* ⭐ **Everything written in a service day carries that day.**
- **Closing is a named action.** *"then **lock the day with `Finalize Day`**"* — ⭐ **a verb with a button, not a background roll-over.**
- **The refusal is at the API, with a conflict status.** *"to prevent accidental edits (`HTTP 409` enforced on the API)"* — ⭐ **the server refuses; the client is not asked to cooperate.**
- ⭐ **And the guard lives with the write, inside a serialised transaction** (line 75): *"serialized SQLite transactions (`withTransaction`), foreign key enforcement, and **day-finalization guards**."*

⭐ **THE POINT IS THE *SCOPE* OF THE REFUSAL, NOT THE EXISTENCE OF IT.** Every other corpus rule says *"this thing cannot change"*. This one says *"**nothing** that happens in this day can change"* — and it says it **without enumerating the things**. ⭐ **That is the difference between a field-level rule and a period-level rule, and it is the difference that makes the day the natural unit for the owner's end-of-day review.**

### LE31's own position today, read directly from the shipped schema

- ⭐ **LE31 has no business date and no closed period.** The parent's grep for `business_date|day_close|closed_at` over `backend/app/models.py` returns **two** hits, and **both are `closed_at`**: `Visit.closed_at` (line 136) and `Shift.closed_at` (line 187). ⭐ **Those are two *instants* — the moment a visit ended and the moment a shift ended. Neither is a *date*, and neither closes anything.**
- **The schema has ten tables** (`models.py`, lines 27–191): `Table`, `AppUser`, `MenuItem`, `Batch`, `StockEntry`, `Visit`, `OrderItem`, `Bill`, `DerivedTip`, `Shift`. ⭐ **No table carries a business date, a period, a closed flag, or a `finalized_at`.**
- ⭐ **And the corpus has already recorded the *absence* as a defect, in a `build`:** feature **405** — *"LE31 has no business day: a Friday-night order lands on Saturday's report"* — reads, verbatim, *"**`grep -rn 'business_date\|service_date' backend/` returns no hits.** There is **no business-date column on `Visit`, `OrderItem`, `Bill`, `StockEntry`, `Shift` or `Batch`**, and **no shared definition of what a service day is**."*
- ⭐ **What feature 405 does *not* contain — verified by the parent by grepping 405 itself — is any notion of *closing* a day.** The parent's grep for `lock|finaliz|immutab|freeze|sealed|409` in 405 returns **9 hits, none of which is a close**, and the grep for `close the day|day.close|closing the (day|business)` returns **0 hits**. ⭐ **405 owns *which day a row belongs to*. It does not own *a day being over*.**
- ⭐ **And nothing in LE31's code can refuse a write today.** The parent's grep for `idempot|approv|confirm` across `backend/` returns **exactly one file** (`backend/app/bot/cook_bot.py`, the OCR confirmation FSM). ⭐ **There is no write-guard layer in LE31's backend at all** — the corpus's refusals are all *prospective* (features 438, 522, 533, 439), which is precisely the shape a future day-close would need to take.

## Data model

**None. This artifact adds no table, no column, no index and no constraint.** The defer artifact is documentation only.

⭐ **The rules are recorded here so that a future surface can be built against them without re-deriving them:**

| rule | the mechanism, in the artifact's words | the LE31-side statement, if it is ever built |
|---|---|---|
| a day is a unit | *"Record menu servings, direct ingredient usage, and miscellaneous expenses for any date"* | *"Every row written during a service day carries that day's date."* |
| closing is explicit | *"lock the day with `Finalize Day`"* | *"Closing a day is an owner action with its own name, not a side-effect of the clock."* |
| the refusal is a conflict | *"`HTTP 409` enforced on the API"* | *"A write into a closed day is refused as a conflict with current state, not as a malformed request."* |
| the guard is inside the transaction | *"serialized SQLite transactions … and day-finalization guards"* | *"The close and the guard live in the same serialised transaction as the write they refuse, so a racing write cannot half-apply."* |

⭐ **The 409-vs-422 distinction is the one the corpus has to learn.** The corpus already uses:
- **409** for a *duplicate* — feature **438** (*"refused with 409"*), feature **522** (*"refused with 409"*).
- **422** for an *unknown code* — feature **439** (*"reject an unknown code with HTTP 422"*).
- **423** for a *locked row* — feature **533** (*"refused by 423"*).

⭐ **And it has never used 409 for *the period is over*.** A closed day is neither a malformed request (422) nor a locked row (423) — ⭐ **it is a conflict with the state of the world, which is what 409 means**, and the artifact's choice of 409 is the useful part of the quote.

## Implementation steps

**There are no implementation steps. This is a `defer` artifact.** ⭐ **A coding agent handed this contract must NOT implement it.** The deliverable is the file you are reading.

1. ⭐ **Do not write code.** Do not add a table, a column, a trigger, a route or a test.
2. ⭐ **Do not build a day lock before feature 405 has landed.** ⭐ **A lock needs a day. 405 is the day; this artifact is the lock. They are sequential, not parallel, and 405 is a `build` while this is a `defer`.**
3. **Read** `features/405-le31-service-day-boundary-first-party-no-business-date-column-on-any-core-table-charter-3-5-…md` first — ⭐ **it is the hard prerequisite and it explicitly disclaims the ticket-code mechanism this artifact also disclaims.**
4. **Read** `features/505-v2-close-readiness-checkup-separate-from-the-close-with-scheduling-that-does-not-authorise-…md` — ⭐ **it owns *readiness-then-close* and the rule that scheduling must not authorise a close. Any future day-close design must sit beside it, not on top of it.**
5. **Read** `features/394-le31-guarded-state-transition-first-party-no-db-constraints-…md` — ⭐ **the corpus's authority on how a refusal is expressed and where it is enforced.**
6. **Read** features **438**, **522**, **533**, **439** — ⭐ **the corpus's four existing refusal idioms and their status codes; the future day-lock must reuse one of them rather than invent a fifth.**
7. ⭐ **If a future pass builds this, the close must be re-gated as a `build` on its own merits.** ⭐ **This artifact's `defer` is not a reservation and it is not a pre-approval.**

## Telegram interaction

**None.** This artifact adds no command, changes no command and changes no FSM state. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched.**

⭐ **But the owner-facing shape of a day close is worth naming, because it is the reason the mechanism matters and because it is the shape a future pass must design.** A `Finalize Day` in LE31 would be an **owner** action (charter §3.1: the owner is the role that reads the day), it would be reachable from the Telegram surface or the waiter web UI — ⭐ **and the corpus already owns both surfaces' concepts**: the owner daily recap (feature **39**) and the pre-shift briefing (feature **12**). ⭐ **None of them is re-picked here, and none of them is changed.**

⭐ **And the explicit close is a charter §3.2 matter, not a convenience.** The charter's invariant is that *"operational transitions are explicit user actions"* — ⭐ **a day close is exactly that: a transition, and it must be explicit.** A midnight auto-close would violate the invariant; this artifact's `Finalize Day` does not. ⭐ **The distinction is the reason this pick is worth keeping even as a `defer`.**

## Dependencies

- ⭐ **Feature 405** — ⭐ **the hard prerequisite: LE31's business day.** A day lock needs a day; 405 owns the day and is filed as a **`build`**. ⭐ **Read it first. Do not merge with it.**
- **Feature 505** — the close-readiness checkup, separate from the close, with scheduling that does not authorise. ⭐ **The closest corpus neighbour; read it before designing any close.**
- **Feature 394** — the guarded-state-transition primitive; ⭐ **the corpus's refusal authority.**
- **Features 438 and 522** — the corpus's `409`-for-duplicate idiom; **the closest status-code precedent.**
- **Feature 533** — the `423`-for-locked-row idiom; ⭐ **read it so a future day-lock does not confuse *a locked row* with *a closed day*.**
- **Feature 439** — the `422`-for-unknown-code idiom.
- **Feature 413** — the trigger vocabulary; ⭐ **if a future day-lock is enforced in the database rather than the API, 413 is where LE31 puts trigger DDL.**
- **Feature 446** — the `create_all()`-cannot-alter-an-existing-table finding; ⭐ **governs how a future guard is added to a dev database.**
- **Feature 39** — the owner daily recap; ⭐ **the first consumer that would want a closed day, and the reason a close is worth having.**
- **Feature 496** — the audit-ready daily export; ⭐ **the second consumer.**
- **Feature 12** — the pre-shift briefing.
- **Feature 496 / 405** — both are in the corpus's *business-date* lineage; ⭐ **read 405 first in either case.**

## Open questions

**These are owner decisions. No implementer may act on this artifact until they are answered.**

1. ⭐ **Does closing a day *refuse writes*, or does it only *warn*?** ⭐ **Recorded default: not answered here — the artifact refuses (409), but this is a v1 product decision, not a research finding.** ⭐ **The corpus's own default elsewhere is to refuse** (features 438, 522, 533, 439) — ⭐ **but those are object-level refusals, and a *period*-level refusal is a much bigger hammer.** ⭐ **An owner who wants to correct last night's mistake must have a route that is not "edit the closed day" — and the corpus has no such route.**
2. ⭐ **What happens to a write that arrives *after* the close — is it rejected, or is it routed to today?** ⭐ **Recorded default: not decided.** ⭐ **The artifact rejects (409). The alternative — silently re-dating the write — is the exact failure feature **405** exists to prevent** ("a Friday-night order lands on Saturday's report").** ⭐ **The corpus does not own this decision and this artifact does not make it.**
3. ⭐ **Is a day closed *per shift*, or once per calendar business day?** ⭐ **Recorded default: not decided.** LE31 has a `Shift` table with `opened_at`/`closed_at` (feature **578** owns the shift's close instant) — ⭐ **and a business day (405) is not the same thing as a shift.** ⭐ **Closing per shift would close *parts* of a business day; closing per business day closes across shifts.**
4. ⭐ **Does closing a day make the day's rows immutable, or merely reject *new* rows?** ⭐ **Recorded default: not decided.** ⭐ **These are different rules** — a closed day that still permits *edits* to its rows is not closed. ⭐ **The corpus's object-level rules (532, 583) already handle the second thing for their own objects; the day lock would need to be a *separate* barrier or it adds nothing.**
5. ⭐ **Which comes first: 405's business date, or a close?** ⭐ **Recorded default: 405 first. A lock needs a day.** ⭐ **The reverse order is not merely inconvenient — it is unimplementable.**

## Why this matters

**Because LE31 is a system about a *day*, and nothing in it can end a day.**

Read the schema again. `Batch` has `prepared_at` and `expires_at` — the docstring says *"A concrete prepared quantity of a MenuItem **for a specific day**"*. `Shift` has `opened_at` and `closed_at`. `Visit` has `opened_at` and `closed_at`. `Bill` has `paid_at`. ⭐ **LE31 is entirely built around the idea of a service day — and it has no way to say that the day is over.**

⭐ **Why that matters concretely, for the owner:** at the end of the evening the owner wants to look at the day's numbers and know they are *final*. Today LE31 cannot offer that, because every column in the day's rows is writable until someone stops writing — ⭐ **and "someone stops writing" is not a fact the system records, it is an absence nobody can point to later.**

⭐ **The corpus has spent dozens of slices making individual things immutable.** The tip's amount cannot be rewritten (feature **583**). The bill's money columns cannot be rewritten after payment (feature **532**). The visit's open instant cannot be rewritten (feature **566**). The shift's close instant cannot be rewritten (feature **578**). The stock ledger is append-only by contract (feature **564**). ⭐ **Each of those is a *scattered* guarantee: eleven of them, each with its own column, each with its own trigger, each protecting one fact.**

⭐ **A day close would be the *single* guarantee that covers all of them at once** — and, crucially, **it would cover the rows nobody thought to protect.** ⭐ **That is the real argument for it, and it is an argument nobody in the corpus has made.** LE31's immutability work is a list of individual locks, and a list of locks is always incomplete: it protects the columns someone noticed. ⭐ **A closed day protects every row of that day, including the ones that do not exist yet — because a row that is written after the close is refused at the API, not audited after the fact.**

⭐ **And the artifact's own framing is the part worth keeping: `Finalize Day` is a *button*, and the guard is `409` *enforced on the API*.** ⭐ **Two properties of that choice matter.** The first is that it is **explicit** — charter §3.2's *"operational transitions are explicit user actions"* is satisfied by a named owner action and violated by a midnight job. The second is that it is **at the API** — ⭐ **a UI that disables a button is a request; an API that returns 409 is a rule.** ⭐ **LE31's charter also says the server is authoritative ("single, online, server-authoritative", §3.2), and a 409 is the server's answer in the server's own language.**

⭐ **Why this is a `defer` and not a `build`:** because **LE31 has no business date yet.** Feature **405** is the day, and it is filed as a `build` — ⭐ **and a lock without a day is not a lock.** ⭐ **This artifact is worth keeping because the *sequence* is now written down — 405, then a close — and because the vocabulary (409 for a closed period, the guard inside the serialised transaction, the explicit `Finalize Day` name) will be needed the day 405 lands, not after.**

## Evidence

**External, read from the in-window README on 2026-12-18 by the parent** (the file is on disk at `/tmp/le31-daily-2026-12-18/gh/readme-husain-saifee__fmb-restaurant-inventory-management.md`; the parent re-read it from disk):

- **Line 51, verbatim:** *"**Atomic Daily Operations & Day Locking**: Record menu servings, direct ingredient usage, and miscellaneous expenses for any date, then lock the day with `Finalize Day` to prevent accidental edits (`HTTP 409` enforced on the API)."*
- **Line 75, verbatim:** *"**Backend (`backend/`)**: Express 4 ESM server exposing REST endpoints with input validation, serialized SQLite transactions (`withTransaction`), foreign key enforcement, and day-finalization guards."*
- **Repo metadata, from a direct `GET /repos/husain-saifee/fmb-restaurant-inventory-management` (HTTP 200, saved as `gh/repo-husain-saifee__fmb-restaurant-inventory-management.json`):** `full_name` = `husain-saifee/fmb-restaurant-inventory-management`; `html_url` = https://github.com/husain-saifee/fmb-restaurant-inventory-management; `description` = *"Calm restaurant inventory tracking, recipe-aware daily usage logging, and 7-day weekly budget reporting with React, Express, and SQLite."*; `language` = `JavaScript`; `license.spdx_id` = **`MIT`**; `stargazers_count` = **0**; `forks_count` = **0**; `size` = **2,285 KB**; `created_at` = **2026-12-16T05:59:24Z**; `pushed_at` = **2026-12-16T06:01:54Z**; `updated_at` = **2026-12-16T06:00:07Z**; `archived` = `false`; `fork` = `false`; `default_branch` = `main`; `open_issues_count` = **8**; `topics` = **`budget-tracker`, `express`, `full-stack`, `inventory-management`, `kitchen-management`, `nodejs`, `react`, `restaurant-management`, `sqlite`**.
- ⭐ **The artifact's own claims are quoted as such.** ⭐ **This contract asserts nothing about production use, users or scale.** The repo has **★0 / ⑂0**.

**The corpus's own record, re-derived by the parent on 2026-12-18** over all **1,000** corpus files (`features/` + `specs/`):

- `(frozen|locked|sealed)[- ]?(period|day|month)|period.{0,20}(immutable|frozen|locked)` → **0 files.**
- `close the books|books.{0,20}closed|closing process` → **0 files.**
- `(refuse|reject|block)\w*.{0,35}(with|by|via) (an? )?(http )?(4\d\d|409|422)` → **7 files**, all of them object-level: features 438, 439, 441, 442, 522, 533, 544.
- `business[_ ]date` → **24 files**; ⭐ **the dominant one is feature **405**, which owns the column. ⭐ **The other 23 are either third-party cross-sections or slices that merely *use* the concept.**
- `finaliz\w*.{0,30}(batch|day|entry)|finalis\w*.{0,25}then` → **1 file**: feature **505**, and its hit is *"finalisation"* in the close-readiness sense, ⭐ **not a day lock.**
- ⭐ **And the parent grepped feature **405** itself** for `lock|finaliz|immutab|freeze|sealed|409` → **9 hits, none of them a close**; and for `close the day|day.close|closing the (day|business)` → **0 hits.** ⭐ **405 owns the day. It does not own closing it.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py` — the parent's grep for `business_date|day_close|closed_at` returns **two** hits, both `closed_at`: `Visit.closed_at` (line 136) and `Shift.closed_at` (line 187). ⭐ **Two instants; no dates, no periods, no close.**
- `backend/app/models.py` — **ten model classes** (lines 27–191); ⭐ **no table carries a business date, a period, a closed flag or a `finalized_at`.**
- `backend/app/` — the parent's grep for `idempot|approv|confirm` returns **only** `backend/app/bot/cook_bot.py` (the OCR FSM). ⭐ **No write-guard layer exists in LE31's backend today.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The business-date column.** Feature **405** — **filed as a `build`; owned; not re-picked, and the hard prerequisite for this artifact.**
- **The close-readiness checkup.** Feature **505** — **owned; not re-picked.** ⭐ **It already distinguishes *readiness* from *the close* and forbids scheduling from authorising a close — which is the same explicit-transition discipline this artifact records.**
- **The owner's daily recap.** Feature **39** — **owned; not re-picked.** ⭐ **The first consumer of a closed day.**
- **The audit-ready daily export.** Feature **496** — **owned; not re-picked.**
- **The pre-shift briefing.** Feature **12** — **owned; not re-picked.**
- **Every object-level immutability rule** — features 532, 583, 573, 578, 565, 572, 566, 567, 568, 570, 571, 574, 580. ⭐ **All owned; none re-picked.** ⭐ **Recorded here as the *motivation* for a period-level rule, and as the reason a period-level rule must not duplicate them.**
- **The refusal idioms** — features 438, 522 (409), 533 (423), 439 (422), 394 (guarded transitions). **Owned; not re-picked.**
- **The trigger vocabulary** — feature **413**. **Owned; not re-picked.**
- ⭐ **The fact that the corpus's immutability work is a *scattered list of column-level locks* is recorded here as adjacent evidence for a future pass** — ⭐ **it is the strongest argument for the mechanism this artifact records, and it is *not* a claim that this artifact should be built.**
