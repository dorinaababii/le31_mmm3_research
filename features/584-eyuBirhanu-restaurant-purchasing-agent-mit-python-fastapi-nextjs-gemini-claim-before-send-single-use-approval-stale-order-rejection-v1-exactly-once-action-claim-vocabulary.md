# Feature 584 — `eyuBirhanu-restaurant-purchasing-agent-mit-python-fastapi-nextjs-gemini-claim-before-send-single-use-approval-stale-order-rejection-v1-exactly-once-action-claim-vocabulary` (defer)

> **Slug:** `eyuBirhanu-restaurant-purchasing-agent-mit-python-fastapi-nextjs-gemini-claim-before-send-single-use-approval-stale-order-rejection-v1-exactly-once-action-claim-vocabulary`  ·  **HANDOFF:** `specs/eyuBirhanu-restaurant-purchasing-agent-mit-python-fastapi-nextjs-gemini-claim-before-send-single-use-approval-stale-order-rejection-v1-exactly-once-action-claim-vocabulary-HANDOFF.md`
>
> **Pick A of Daily Research 2026-12-18 (the daily research cron's 7-day pass).** **EXTERNAL cross-section reference**, read from an in-window README. **Vocabulary only — no code.**
>
> **Source:** https://github.com/eyuBirhanu/restaurant-purchasing-agent — **MIT** ✓ §3.2 STRICTLY-COMPATIBLE, **★0 / ⑂0**, **Python** ✓ ON-STACK (FastAPI + Next.js), **660 KB**, `archived=false`, `fork=false`.
>
> **Window:** `created_at` **2026-12-11T08:58:06Z** AND `pushed_at` **2026-12-12T20:28:55Z** — ⭐ **IN-WINDOW BY BOTH FIELDS** (a 6-day-old repo). Description (verbatim, GitHub API direct-GET 2026-12-18): *"AI purchasing & inventory agent for restaurants: FastAPI, Next.js, Gemini"*. Topics: **none** (the repo carries no topics).
>
> ⭐ **THE NEW MECHANISM:** the corpus owns *idempotency keys* (47 files), *exactly-once execution* (28 files) and *approval receipts* (features **299**, **300**, **301**, **351** — all `defer`, all v2-AI). **It owns none of the three together, and in particular owns none of the *single-use approval* and none of the *stale-order rejection*.** ⭐ The parent's sweep over all **1,000** corpus files returns **0 hits** for `consum\w*.{0,25}approval|approval.{0,25}(consumed|spent|one-shot|single-use|burn)` and **2 hits** for a stale-write pattern, neither of which is an approval-staleness rule.
>
> **Evidence, verbatim from the README (line 54):**
>
> > **"Nothing happens twice**: each email is claimed in the database before it's sent; unique keys on runs, sales and invoices; approvals are used once; an order that changed after you looked at it can't be approved by mistake."
>
> **Bucket: v1** (architecture vocabulary). **Verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; the LE31-side absence is proved by the parent's sweep and by reading `backend/app/`). **Confidence: high** for the mechanism; **low** for the demand (LE31 has no agent and no purchasing surface today).

## Goal

Retain the **`claim-before-send + unique-keys + single-use-approval + stale-order-rejection`** quadruple-primitive as a persistent cross-section reference for the LE31 v1 *one-write-one-effect* discipline, and record — as a written vocabulary — the three rules LE31's own corpus has never stated together:

1. **Claim before you act.** A side-effecting action takes its row *first*; the send happens after the claim, never before it.
2. **An approval is consumed by the act it approved.** Approving twice is not possible, because the first approval is spent.
3. **An approval is bound to the state it was granted against.** If the underlying row changed between the moment the human looked and the moment the human approved, the approval does not apply.

⭐ **No v1 code ships today.** The artifact is a document.

## Scope

**In scope (defer artifact):**

- A written record of the **claim-before-send** rule — *"an action that reaches outside the database claims its row before the external effect, so a crash between the two leaves a claimed-and-recoverable row rather than an unknown one."*
- A written record of the **single-use approval** rule — *"an approval is a consumable. It authorises exactly one execution and is spent when that execution happens."*
- A written record of the **stale-approval** rule — *"an approval carries the state it was granted against; if that state has moved, the approval is refused."*
- A written record of the **unique-key** rule as the *mechanism* that makes a retried write a no-op rather than a second effect.
- A **first-party gap record**: what LE31's own schema and code do and do not have today on each of the three rules (see *Description*).

**Out of scope (defer artifact):**

- **Any change to `backend/app/models.py`, `backend/app/routers/`, `backend/app/bot/cook_bot.py` or `index.html`.**
- **Any adoption of the artifact's code.** The artifact is a FastAPI + Next.js + Gemini agent; LE31 has no agent in v1 (charter §3.4: AI may assist owner/staff, no customer-facing AI) and Gemini is not on LE31's stack.
- **The invoice three-way match** the artifact also describes (line 9: *"code compares it with the order and the confirmed delivery (three-way match), and drafts a credit request for any overcharge"*). The corpus owns two of the three pieces separately — feature **359** (*three-way match* in a recipe-linked POS) and feature **449** (*overcharge*) — so the **combination** is not re-picked here. ⭐ **Recorded, not bundled.**
- **The bill-close idempotency key.** Feature **493** owns it; feature **494** owns the machine-readable write API. ⭐ **This slice must not re-implement either.**
- **The v2-AI approval-receipt primitive.** Features **299**, **300**, **301**, **351**, **289**. ⭐ **Those are v2-AI `defer` artifacts about *hash-chained receipts for AI-agent actions*; this slice is a v1 *cross-section reference* about *three rules on a human-facing approval*.** They are adjacent, not competing — and the boundary is written down in *Adjacent work*.
- **Any AI capability in LE31 v1.** Charter §3.4.
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`.

## Description

### The mechanism, as observed on 2026-12-18

Read verbatim from `gh/readme-eyuBirhanu__restaurant-purchasing-agent.md` line 54 (the parent re-read the file from disk; the quote is reproduced in *Evidence*):

- **Claim before you act.** *"each email is claimed in the database before it's sent"* — the row is taken first; the external effect follows. ⭐ **A crash between the claim and the send leaves a *claimed* row, which is recoverable. A crash between the send and the claim leaves an *unknown*, which is not.**
- **Unique keys make the retry a no-op.** *"unique keys on runs, sales and invoices"* — ⭐ **the second attempt hits a constraint and changes nothing, instead of producing a second run, a second sale or a second invoice.**
- **An approval is consumable.** *"approvals are used once"* — ⭐ **the approval is not a standing permission; it is a token spent by the act it authorised.**
- **An approval is bound to a state.** *"an order that changed after you looked at it can't be approved by mistake"* — ⭐ **the human approved *a version* of the order. If that version moved, the approval is about a thing that no longer exists.**

⭐ **THE FOURTH RULE IS THE ONE NO LE31 FILE STATES.** The corpus has **47** files that mention an idempotency key, **28** that mention exactly-once, and **23** that mention an owner/manager approval — and the parent's sweep finds **zero** corpus files in which an approval is *consumed*, and **zero** in which an approval is *bound to the state it was granted against*.

### LE31's own position today, read directly from the shipped code

- **`backend/app/` contains no idempotency key, no approval record and no request identifier.** The parent's grep for `idempot|approv|confirm` across `backend/` returns **exactly one file**: `backend/app/bot/cook_bot.py`, and every hit in it is the **cook's OCR confirmation FSM** — `awaiting_confirm` (line 40), `awaiting_confirm ──► awaiting_quantities` (line 22), *"Receive a photo, kick off OCR, transition to awaiting_confirm"* (line 53). ⭐ **That is a conversational state machine over a Telegram chat session. It is not an approval record, it is not consumable, and it is not bound to a version of anything.**
- **The schema has ten tables and no approval table.** `backend/app/models.py`, lines 27–191: `Table`, `AppUser`, `MenuItem`, `Batch`, `StockEntry`, `Visit`, `OrderItem`, `Bill`, `DerivedTip`, `Shift`. ⭐ **No table records *who approved what*.**
- **The one `UNIQUE` constraint in the whole schema is `bill.visit_id`** (`models.py:159`, `visit_id: int = Field(foreign_key="visit.id", unique=True)`) — ⭐ **a data constraint, not an action guard.** The `StockEntry` ledger's own docstring is the corpus's one place where "never UPDATE or DELETE" is stated, and it is a docstring, not a constraint.
- ⭐ **So LE31 today has the *unique-key* mechanism available in exactly one place, the *claim-before-send* mechanism nowhere, the *single-use approval* nowhere, and the *stale-approval* nowhere.**

### Why this is a cross-section reference and not a build

⭐ **There is no purchasing surface in LE31 v1.** No supplier ordering, no invoice processing, no agent. ⭐ **The nearest LE31 surface is the bot's `awaiting_confirm`, and that is a *state*, not an *approval*: it cannot be consumed, it cannot expire, and it does not know what it confirmed.** ⭐ **Filing a build here would be manufacturing demand for a surface LE31 does not have.** The honest value of this pick is the **three written rules** — and LE31's corpus needs them written down before it has the surfaces that will need them.

## Data model

**None. This artifact adds no table, no column, no index and no constraint.** The defer artifact is documentation only.

⭐ **The rules are recorded here so that a future surface can be built against them without re-deriving them:**

| rule | the mechanism, in the artifact's words | the LE31-side statement, if it is ever built |
|---|---|---|
| claim before act | *"each email is claimed in the database before it's sent"* | *"A side-effecting action takes its row before the effect; a crash between the two leaves a claimed row, never an unknown one."* |
| retry is a no-op | *"unique keys on runs, sales and invoices"* | *"A retried write hits a constraint and changes nothing; it never produces a second effect."* |
| approval is consumable | *"approvals are used once"* | *"An approval authorises exactly one execution and is spent by it."* |
| approval is bound to a state | *"an order that changed after you looked at it can't be approved by mistake"* | *"An approval applies to the state it was granted against; if that state moved, the approval is refused."* |

⭐ **The fourth rule is the one that would bind to LE31's existing schema if a surface ever needs it.** `OrderItem` carries `unit_price` (mutable — feature **444**), `qty` (mutable — features **456**, **518**, **476**) and `status` (mutable — feature **565**), and `Bill` carries four money columns (mutable — feature **532**). ⭐ **An approval granted against a bill whose `total_due` has since moved is exactly the case the fourth rule refuses.** ⭐ **That linkage is recorded here as vocabulary; this slice does not build it.**

## Implementation steps

**There are no implementation steps. This is a `defer` artifact.** ⭐ **A coding agent handed this contract must NOT implement it.** The deliverable is the file you are reading, plus the two sentences the artifact adds to the corpus's vocabulary.

1. ⭐ **Do not write code.** Do not add a table, a column, a trigger, a route or a test.
2. ⭐ **Do not adopt the artifact's code.** FastAPI + Next.js + Gemini is off-LE31-stack for v1; only the four rules transfer.
3. **Read** `features/493-bill-close-write-has-no-idempotency-key.md` and `features/494-machine-readable-write-api-for-non-form-clients.md` before writing anything at all about idempotency on the bill close — ⭐ **they own the nearest surface, and this artifact must not restate or re-implement them.**
4. **Read** `features/299-A220man-human-approval-console-ryan-vo-…md` — ⭐ **it owns the *v2-AI* approval-receipt primitive, and this artifact is the *v1* cross-section that sits beside it. A future implementer must know which is which.**
5. ⭐ **If a future pass builds the stale-approval rule, it must land the *state-binding* mechanism and the *consumable* mechanism together.** A consumable approval without state-binding still authorises the wrong thing; a state-bound approval without consumability can be replayed. ⭐ **The artifact states both in one sentence, and the two halves are not separable in practice.**

## Telegram interaction

**None.** This artifact adds no command, changes no command and changes no FSM state. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched** — and ⭐ **this artifact must not be read as a proposal to change its `awaiting_confirm` state.** ⭐ **That state is a *conversation step*; the rules in this artifact are about *authorisations that outlive a conversation step*.** If a future pass wants to change the bot's confirmation flow, that is a separate slice with its own gate.

## Dependencies

- ⭐ **Feature 493** — the bill-close idempotency key. ⭐ **The nearest LE31 surface to the *unique-key* half of this primitive. Read it first; this artifact must not restate it.**
- **Feature 494** — the machine-readable write API for non-form clients; ⭐ **the surface an idempotency key would live on.**
- ⭐ **Feature 299** — the v2-AI approval-receipt primitive (hash-chained receipts for AI-agent actions). ⭐ **Adjacent, not competing: 299 is v2-AI and about *receipts*; this artifact is v1 and about *three rules*.**
- **Feature 289** — the v2-AI exactly-once financial-agent runtime. ⭐ **Adjacent; it owns the runtime vocabulary, this artifact owns the *rules* vocabulary.**
- **Feature 412** — the transactional-outbox vocabulary; ⭐ **the closest corpus analogue to *claim before you act*, and it owns the outbox.** ⭐ **Read it before writing any claim-first rule; the corpus already has an idiom for this and this artifact must not invent a second.**
- **Feature 394** — the guarded-state-transition primitive; ⭐ **the corpus's authority on refusals.**
- **Feature 403** — the role-based bot allowlist and the charter §3.1 role requirement. ⭐ **Read it if a future pass binds *who* may approve to *what role*; this artifact does not decide that.**
- ⭐ **Feature 557** — *a settled transaction cannot be voided without the owner's PIN*. ⭐ **The closest corpus analogue to the *consumable approval* idea and it is a **first-party** slice; read it so a future pass does not build a second PIN-shaped mechanism.**

## Open questions

**These are owner decisions. No implementer may act on this artifact until they are answered, because the answers decide whether a build is ever warranted.**

1. ⭐ **Does LE31 need an approval *record* at all, or is the bot's FSM confirmation enough?** ⭐ **Recorded default: not answered by this artifact — the question is out of scope for a `defer`.** ⭐ **The honest position is that LE31's only human-confirmation surface today is `awaiting_confirm`, and it is a conversational step. Whether LE31 ever needs a durable approval is a product decision, not a research finding.**
2. ⭐ **Which surfaces, if any, would a consumable approval bind to?** ⭐ **Recorded default: none today.** The corpus's candidate surfaces are the bill close (**415**, **493**), the tip (**457**, **583**), and the stock ledger (**564**) — ⭐ **and each of those already has an owner.** ⭐ **The implementer must not pick one of them and build it under this artifact.**
3. ⭐ **Is the *state-binding* half or the *consumable* half more important?** ⭐ **Recorded default: not decided here.** ⭐ **The artifact states both in one sentence; the corpus owns neither.**
4. ⭐ **Does this belong in v1 or v2?** ⭐ **Recorded default: v1 as a *cross-section reference*, because the *rules* are stack-neutral.** ⭐ **If a build is ever proposed, it must be re-gated on its own — the bucket recorded here is the bucket of the *vocabulary*, not of a future build.**
5. ⭐ **Is the corpus's existing idiom (feature 412's transactional outbox) sufficient, making this artifact redundant?** ⭐ **Recorded default: not decided.** ⭐ **412 owns *the outbox*; it does not own *a consumable approval* or *a state-bound approval*, and the parent's sweep proves that.**

## Why this matters

**Because LE31's corpus has three quarters of this idea and is missing the quarter that bites.**

Look at what the corpus actually holds. There are **47** files that mention an idempotency key. There are **28** that mention exactly-once execution. There are **23** that mention an owner or manager approval. ⭐ **And the corpus has a rule for a settled transaction needing the owner's PIN (feature 557), and a rule for the bill close needing an idempotency key (feature 493), and a rule for the outbox (feature 412).**

⭐ **What it does not have — across all 1,000 files, verified by the parent's sweep — is a rule that says an approval is *spent*, or a rule that says an approval is *bound to the state it was granted against*.**

⭐ **Those two rules are the ones that bite in a real restaurant, and they are the ones nobody writes down.** Consider the waiter's tablet: the waiter asks the owner to approve a €40 discount on table 6. The owner looks at the tablet, sees the bill, taps approve. ⭐ **In the meantime the waiter — or the kitchen — changed the bill.** The owner's approval was granted against *a* bill; it is about to be applied to *a different* bill. ⭐ **A rule that says "an approval is used once" does not catch that.** A rule that says "an approval applies to the state it was granted against" catches it exactly.

⭐ **And the *consumable* rule is what makes the whole thing honest.** An approval that can be used twice is not an approval; it is a standing permission wearing an approval's clothes. LE31's charter is explicit that *"operational transitions are explicit user actions"* (charter §3.2, restated in `le31-conventions`) — ⭐ **and a permission that can be replayed is not an explicit user action, it is an implicit one with extra steps.**

⭐ **Why this is worth a `defer` and not a `build`:** because there is **no surface to build it on.** LE31 v1 has no supplier ordering, no invoice processing, no agent, and no approval surface — ⭐ **its only human-confirmation surface is a Telegram FSM state that cannot expire, cannot be consumed and does not know what it confirmed.** ⭐ **The value of this pick is the vocabulary, and the vocabulary is worth taking *before* the surface exists, not after.**

⭐ **And the discipline the artifact names is the same discipline the corpus already keeps insisting on elsewhere.** The stock ledger is append-only (charter §3.3). The bill's money columns are immutable-once-paid (feature 532). The tip's amount is written once (feature 583). ⭐ **Every one of those is a rule about *a thing that must not change after a certain point*.** ⭐ **This artifact is the rule about *the human permission that authorises the change* — and it is the only one of the family the corpus has never written down.**

## Evidence

**External, read from the in-window README on 2026-12-18 by the parent** (the file is on disk at `/tmp/le31-daily-2026-12-18/gh/readme-eyuBirhanu__restaurant-purchasing-agent.md`; the parent re-read it from disk rather than taking the fetch pass's account):

- **Line 54, verbatim:** *"**Nothing happens twice**: each email is claimed in the database before it's sent; unique keys on runs, sales and invoices; approvals are used once; an order that changed after you looked at it can't be approved by mistake."*
- **Line 5, verbatim:** *"**Reads the day's POS sales** and deducts ingredients through recipes (a stock ledger; importing the same file twice changes nothing)."*
- **Line 9, verbatim:** *"**Checks invoices**: Gemini reads the invoice photo, code compares it with the order and the confirmed delivery (three-way match), and drafts a credit request for any overcharge."*
- **Repo metadata, from a direct `GET /repos/eyuBirhanu/restaurant-purchasing-agent` (HTTP 200, saved as `gh/repo-eyuBirhanu__restaurant-purchasing-agent.json`):** `full_name` = `eyuBirhanu/restaurant-purchasing-agent`; `html_url` = https://github.com/eyuBirhanu/restaurant-purchasing-agent; `description` = *"AI purchasing & inventory agent for restaurants: FastAPI, Next.js, Gemini"*; `language` = `Python`; `license.spdx_id` = **`MIT`**; `stargazers_count` = **0**; `forks_count` = **0**; `size` = **660 KB**; `created_at` = **2026-12-11T08:58:06Z**; `pushed_at` = **2026-12-12T20:28:55Z**; `updated_at` = **2026-12-12T20:18:28Z**; `archived` = `false`; `fork` = `false`; `default_branch` = `main`; `topics` = **`[]`** (none).
- ⭐ **The README's own other claims are the artifact's own claims and are quoted as such.** ⭐ **Nothing in this contract asserts that the artifact runs in production, that it has users, or that its rules work at scale.** The repo has **★0 / ⑂0** and **8 open issues is not recorded for it** (it is `0`).

**The corpus's own record, re-derived by the parent on 2026-12-18** over all **1,000** corpus files (`features/` + `specs/`, 517 + 485 minus the 2 duplicate-numbered pairs):

- `consum\w*.{0,25}approval|approval.{0,25}(consumed|spent|one-shot|single-use|burn)` → **0 files.**
- `approval.{0,40}(version|snapshot|hash|state|fingerprint)|(version|snapshot|hash).{0,25}approval` → **15 files**, all of them either v2-AI hash-chained *receipt* artifacts (features 288, 299, 300, 301, 351) or the Telegram *expense-ledger* approval state machine (features 172, 246). ⭐ **None of the fifteen binds a human approval to the version of a row the human looked at.**
- `toctou|time.of.check|stale.{0,30}(approv|write|update)|(approv|write).{0,30}stale` → **2 files** (features 471 and 549) — ⭐ **both are about a stale *stored column*, not a stale *approval*.**
- `idempoten\w*.{0,30}(unique|key)|unique.{0,25}idempoten` → **47 files.** `exactly[- ]once` → **28 files.** `owner approv|manager approv|human approval gate|approval gate` → **23 files.**
- ⭐ **So the three quarters are well owned and the fourth is not owned by anyone.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py` — lines 27–191; **ten model classes**: `Table`/`TableStatus`, `AppUser`, `MenuItem`, `Batch`, `StockEntry`, `Visit`, `OrderItem`, `Bill`, `DerivedTip`, `Shift`, plus the enums `ItemStatus`, `PaymentMethod`, `UserRole`, `StockReason`. ⭐ **No approval table, no idempotency column, no request-id column.**
- `backend/app/models.py:159` — `visit_id: int = Field(foreign_key="visit.id", unique=True)` — ⭐ **the one `UNIQUE` constraint in the schema.**
- `backend/app/bot/cook_bot.py` — the parent's grep for `idempot|approv|confirm` across `backend/` returns **only this file**, and every hit is the OCR confirmation FSM (lines 21, 22, 40, 53). ⭐ **No approval, no idempotency key.**
- `backend/app/routers/` — the parent's listing returned `__init__.py` and `tables.py`. ⭐ **No write path consumes an approval, because none exists.**

## Adjacent work (recorded, NOT picked)

- **The bill-close idempotency key.** Feature **493**. ⭐ **The nearest LE31 surface; owned; not re-picked.**
- **The machine-readable write API.** Feature **494**. **Owned; not re-picked.**
- **The v2-AI approval-receipt primitive.** Features **299**, **300**, **301**, **351**, **289**, **287**, **288**. ⭐ **All `defer`; all v2-AI; all about *hash-chained receipts for AI-agent actions*. This artifact is the *v1* cross-section about *three rules on a human-facing approval*. Adjacent, not competing; not re-picked.**
- **The transactional outbox.** Feature **412**. ⭐ **The corpus's existing idiom for *claim before you act*. Not re-picked.**
- **A settled transaction needs the owner's PIN.** Feature **557**. ⭐ **The corpus's first-party analogue to the *consumable* rule. Not re-picked.**
- **The invoice three-way match + overcharge.** Features **359** and **449**. ⭐ **The artifact's line 9 is not re-picked, because both halves are owned separately.**
- **Guarded state transitions.** Feature **394**. **The corpus's refusal authority; not re-picked.**
- ⭐ **The idempotency gap in LE31's own write paths is real and is already owned** — by feature **493** (bill close) and feature **382** (ledger write). ⭐ **Recorded here so a later pass does not re-derive it as a new finding.**
