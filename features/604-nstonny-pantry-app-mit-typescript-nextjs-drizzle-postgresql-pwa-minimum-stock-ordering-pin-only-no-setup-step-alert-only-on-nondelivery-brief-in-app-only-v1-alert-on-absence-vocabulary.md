# Feature 604 — `nstonny-pantry-app-mit-typescript-nextjs-drizzle-postgresql-pwa-minimum-stock-ordering-pin-only-no-setup-step-alert-only-on-nondelivery-brief-in-app-only-v1-alert-on-absence-vocabulary` (defer)

> **Slug:** `nstonny-pantry-app-mit-typescript-nextjs-drizzle-postgresql-pwa-minimum-stock-ordering-pin-only-no-setup-step-alert-only-on-nondelivery-brief-in-app-only-v1-alert-on-absence-vocabulary`  ·  **HANDOFF:** `specs/nstonny-pantry-app-mit-typescript-nextjs-drizzle-postgresql-pwa-minimum-stock-ordering-pin-only-no-setup-step-alert-only-on-nondelivery-brief-in-app-only-v1-alert-on-absence-vocabulary-HANDOFF.md`
>
> **Pick B of Daily Research 2026-12-19 (the daily research cron's 7-day pass).** **EXTERNAL cross-section reference**, read from an in-window README. **Vocabulary only — no code.**
>
> **Source:** https://github.com/nstonny/pantry-app — **MIT** ✓ §3.2 STRICTLY-COMPATIBLE, **★0 / ⑂0**, **TypeScript** (Next.js + Drizzle + Postgres, PWA; off-LE31-stack, but the *operator UX* is stack-neutral), **11,255 KB**, `archived=false`, `fork=false`.
>
> **Window:** `created_at` **2026-12-18** AND `pushed_at` **2026-12-18** — ⭐ **IN-WINDOW BY BOTH FIELDS** (a 1-day-old repo). Description (verbatim, GitHub API direct-GET 2026-12-19): *"Minimum-stock ordering for independent cafés and restaurants, as a progressive web app."* Topics (verbatim, 7): `drizzle-orm`, `i18n`, `inventory`, `nextjs`, `offline-first`, `postgresql`, `pwa`.
>
> ⭐ **THE NEW MECHANISM:** the parent's sweep over all **1,026** corpus files returns **0** for `alert.{0,40}(absence|missing|not received|did not arrive|never arrived)|absence of.{0,30}expected|expected.{0,30}(but|never) (arrived|came)|silence as a signal|absence is the signal|no news is bad news`, **0** for `no setup step|provider sets up|there is no setup|without a setup step`, and **3** for the "brief only in the app" pattern — ⭐ **none of the three being about an *absent* event.** ⭐ **The corpus owns the *draft-then-send* order flow (feature 16) and the *device-revocation* concept (feature 557). Neither owns the alert-on-absence rule.**
>
> **Evidence, verbatim from the README (line 54):**
>
> > *"You are alerted only when an order is not delivered."*
>
> **Also verbatim (lines 52–53):** *"The app always opens on the Brief, which shows what is low, ready to send and on the way (or 'Nothing to order today.'); it is shown only in the app and never sent by email, WhatsApp or push."*
>
> **Also verbatim (line 50):** *"Your provider sets up your business and gives you a 6-digit PIN; the PIN alone opens your account (there is no setup step in the app)."*
>
> **Also verbatim (line 58):** *"the app reads the lines, you check them and tick the ones to save, and nothing is saved before you confirm."*
>
> **Bucket: v1** (operator-UX vocabulary). **Verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; the LE31-side absence is proved by the parent's sweep and by reading `backend/app/`). **Confidence: high** for the mechanism; **low** for the demand.

## Goal

Retain the **`alert-only-on-nondelivery`** rule — together with the **`in-app-only` brief** and the **`no-setup-step` access** that make it usable — as a persistent cross-section reference for LE31's v1 *interruption discipline*, and record — as a written vocabulary — the three rules LE31's own corpus has never stated together:

1. **The absence of an expected event is the trigger.** The system interrupts you when something did *not* happen, not when it did.
2. **The positive case stays quiet.** The routine state ("what is low, ready to send and on the way") is shown *in the app* and is never pushed, emailed or messaged.
3. **Access needs no setup step.** The person who sets up the business is not the person who uses it; the user's first action is a PIN, not an onboarding flow.

⭐ **No v1 code ships today.** The artifact is a document.

## Scope

**In scope (defer artifact):**

- A written record of the **alert-on-absence** rule — *"a message is sent when an expected event did not occur; the ordinary case is silent."*
- A written record of the **in-app-only brief** rule — *"the routine picture is a screen the owner opens, not a message the owner receives."*
- A written record of the **no-setup-step** rule — *"the operator provisions the account; the user authenticates with a PIN and has nothing to set up."*
- A **first-party gap record**: what LE31's own schema and code do and do not have today (see *Description*).

## Out of scope

**Defer artifact — the following is explicitly NOT in scope:**

- **Any change to `backend/app/models.py`, `backend/app/routers/`, `backend/app/bot/cook_bot.py` or `index.html`.**
- **Any adoption of the artifact's code.** The artifact is a Next.js + Drizzle + Postgres PWA with Web Push, WhatsApp Cloud API, an ElevenLabs voice agent and an OpenAI/Google-Vision OCR path. ⭐ **None of those transfers to LE31 v1** — the voice agent and the OCR path are AI surfaces, and charter §3.4 permits AI to assist owner/staff with a non-AI fallback, not to be a required part of the operator's path.
- ⭐ **The minimum-stock reorder rule itself.** The corpus owns it: feature **26** (*reorder point on StockEntry*), feature **28** (*shelf-threshold receiving bot*), feature **553** (*immutable stock movement with low-stock threshold*), feature **16** (*supplier orders*). ⭐ **This slice must not restate any of them.**
- ⭐ **The draft-then-send purchase-order flow.** Feature **16** owns `PurchaseOrder` + `PurchaseLine` with a `draft → ordered → partial → received` lifecycle and the *"Yes — send order"* button. ⭐ **Pick B's rule changes *when* the message fires, not the flow. Recorded, not re-picked.**
- ⭐ **The device-revocation / lock-every-device concept.** Feature **557** owns it and states verbatim that *"No device-management surface"* is in scope because *"LE31 v1 does not have"* one. ⭐ **Not re-picked, and explicitly not the reason this pick was chosen.**
- ⭐ **The offline-sync mechanism.** Features **266**, **343**, **353**, **400** own the offline vocabulary. Not re-picked.
- **The `is_demo` / AI-simulation labels.** The artifact says the count-from-photo feature *"reads the lines, you check them and tick the ones to save, and nothing is saved before you confirm"* — ⭐ **feature 407** owns the *review-before-write gate* vocabulary. Not re-picked.
- **Any AI capability in LE31 v1.** Charter §3.4.

## Description

### The mechanism, as observed on 2026-12-19

Read verbatim from `gh/readme-nstonny__pantry-app.md` (the parent re-read the file from disk; the quote is reproduced in *Evidence*):

- **The absence is the trigger.** *"You are alerted only when an order is not delivered."* ⭐ **One sentence, one rule: the message is triggered by a non-event.** In a restaurant the owner already knows what arrived. What the owner cannot see from inside the building is the thing that *did not* happen.
- **The routine case is deliberately silent.** *"The app always opens on the Brief, which shows what is low, ready to send and on the way (or 'Nothing to order today.'); it is shown only in the app and never sent by email, WhatsApp or push."* ⭐ **The brief contains the three states a reorder system cares about — low, ready to send, on the way — and all three are *pull*, not *push*.** ⭐ **And note the empty case is explicitly first-class: *"Nothing to order today."***
- **The setup step is someone else's job.** *"Your provider sets up your business and gives you a 6-digit PIN; the PIN alone opens your account (there is no setup step in the app)."* ⭐ **The consequence for the vendor is that support and onboarding move out of the app.**
- **The confirmation is on the write.** *"the app reads the lines, you check them and tick the ones to save, and nothing is saved before you confirm."*
- **A forgotten PIN revokes access wholesale.** *"The admin resets it under Businesses → the business → Customer PIN (every device of that business is locked and must enter the new PIN)."* ⭐ **Recorded as adjacent — feature 557 owns the device-revocation concept — and *not* the reason this pick was chosen.**

### LE31's own position today, read directly from the shipped code

- ⭐ **LE31 has no notification concept at all.** The parent's grep for `not delivered|alerted only|notification|push|notify` across `backend/` returns **0 hits** — the entire `backend/` tree contains **no** notification, alert or delivery-tracking code.
- ⭐ **There is no delivery-tracking table among the ten.** The parent's schema-shape grep for `class .*Notification|class .*Alert|class .*Token|class .*Qr|class .*Scan|class .*Completeness|class .*Quality` returns **0 files.** ⭐ **Nothing in LE31 can record that an order *should* have arrived.**
- ⭐ **The one PIN-bearing field in the whole schema is `AppUser.pin_hash`** (`backend/app/models.py:80`, comment verbatim: *"bcrypt-hashed"*) — ⭐ **and the parent's grep shows it is never verified anywhere in the shipped code.** There is no login route, no session, and no router other than `tables.py`.
- ⭐ **LE31's only message surface is the cook Telegram bot**, and it has exactly **two commands**: `start_today` and `help`. ⭐ **`start_today` is the closest thing LE31 has to a brief, and it is a *pull* — the cook asks.** ⭐ **That is an accidental cousin of the artifact's Brief tab, and it is not a notification system.**
- ⭐ **The corpus's own supplier-order feature is a push shape.** Feature **16**'s flow ends with *"Cook taps 'Yes'. Bot records the PO and (if configured) sends an email to the supplier."* ⭐ **That is an alert-on-every-order shape. Pick B's rule would change *when* that email fires — and that is a tension with an already-filed feature, recorded in *Why this matters* and in the HANDOFF, not resolved here.**

### Why this is a cross-section reference and not a build

⭐ **There is no expectation to be violated.** LE31 has no supplier-order *receiving* event, no expected delivery date, and no due-date concept — ⭐ **the parent's grep for `not delivered|notification` returns 0 hits across the whole backend.** ⭐ **You cannot alert on the absence of a thing you never expect.** ⭐ **Filing a build here would be manufacturing demand for a delivery-tracking surface LE31 does not have, on a repo whose only AI surface (the count-from-photo path) is exactly the kind of thing charter §3.4 constrains.** The honest value of this pick is the **three written rules** — and the interruption rule is the kind of thing a restaurant owner feels rather than reads, which makes it worth writing down while it is cheap.

## Data model

**None. This artifact adds no table, no column, no index and no constraint.** The defer artifact is documentation only.

⭐ **The rules are recorded here so that a future surface can be built against them without re-deriving them:**

| rule | the mechanism, in the artifact's words | the LE31-side statement, if it is ever built |
|---|---|---|
| alert on absence | *"You are alerted only when an order is not delivered."* | *"A message is sent when an expected event did not occur; the ordinary case is silent."* |
| pull, not push | *"it is shown only in the app and never sent by email, WhatsApp or push"* | *"The routine picture is a screen the owner opens, not a message the owner receives."* |
| the empty case is stated | *"or 'Nothing to order today.'"* | *"An all-clear is a named state, not an empty screen."* |
| no setup step | *"the PIN alone opens your account (there is no setup step in the app)"* | *"The operator provisions the account; the user authenticates and has nothing to set up."* |
| confirm before write | *"nothing is saved before you confirm"* | *"The human confirmation gates the write, not merely the display of it."* |

⭐ **The fifth rule is not the reason this pick was chosen** — feature 407 owns the review-before-write gate — ⭐ **but it is in the same README and the same sentence, so it is recorded to keep the three rules together.**

## Implementation steps

**There are no implementation steps. This is a `defer` artifact.** ⭐ **A coding agent handed this contract must NOT implement it.** The deliverable is the file you are reading, plus the five sentences the artifact adds to the corpus's vocabulary.

1. ⭐ **Do not write code.** Do not add a table, a column, a route, a bot command or a test.
2. ⭐ **Do not adopt the artifact's code.** Next.js + Drizzle + Web Push + WhatsApp + ElevenLabs + OpenAI is off-LE31-stack for v1; only the five rules transfer.
3. **Read** `features/16-supplier-orders.md` before writing anything at all about supplier orders — ⭐ **it owns the draft → send → receive lifecycle and the email that fires on every order, and Pick B's rule is a change to *when* that fires.** ⭐ **Do not restate or re-implement it.**
4. **Read** `features/26-reorder-point-on-stockentry.md`, `features/28-shelf-threshold-receiving-bot.md` and `features/553-v1-immutable-stock-movement-with-low-stock-threshold.md` — ⭐ **they own the minimum-stock threshold and the receiving path. This artifact must not restate any of them.**
5. **Read** `features/557-v1-a-settled-transaction-cannot-be-voided-without-the-owners-pin.md` — ⭐ **it owns the device-revocation concept and records verbatim that LE31 has no device surface. A future implementer must know the difference between *"the PIN gate"* (owned) and *"the PIN-only access with no setup step"* (this artifact).**
6. ⭐ **If a future pass builds the alert-on-absence rule, it must land the *expectation* and the *alert* together.** An alert with no recorded expectation is a timer; an expectation with no alert is a silent log. ⭐ **The artifact states both halves in one sentence, and the two are not separable in practice.**

## Telegram interaction

**None.** This artifact adds no command, changes no command and changes no FSM state. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched** — and ⭐ **this artifact must not be read as a proposal to add an "order not delivered" alert to the cook bot.** ⭐ **A supplier-delivery alert is an *owner* signal, not a *cook* signal, and the corpus's owner-facing surfaces are a different family (features 39, 383).** ⭐ **If a future pass wants a delivery alert, that is a separate slice with its own gate, and it must first decide which surface carries it.**

## Dependencies

- ⭐ **Feature 16** — supplier purchase orders and receiving. ⭐ **The nearest LE31 surface, and the owner of the draft → send → receive lifecycle and the email. Read it first; this artifact must not restate it.**
- ⭐ **Feature 26** — the reorder point on `StockEntry`. ⭐ **The corpus's minimum-stock rule.**
- ⭐ **Feature 28** — the shelf-threshold receiving bot. ⭐ **The corpus's receiving surface, and the one file that mentions a confirm-before-write.**
- ⭐ **Feature 553** — immutable stock movement with a low-stock threshold. ⭐ **The corpus's §3.3-compliant way to hold a threshold.**
- ⭐ **Feature 557** — the owner-PIN void gate. ⭐ **Owns the device-revocation concept and the PIN-as-credential idea. Adjacent, not competing.**
- ⭐ **Feature 407** — the *review-before-write* gate (`penny`). ⭐ **Owns the confirm-before-write vocabulary.**
- ⭐ **Feature 39** — the owner daily recap Telegram bot. ⭐ **The corpus's owner-facing *pull* surface; read it before proposing any owner notification.**
- ⭐ **Feature 383** — the cafe-sales-alert *readonly integration* / daily-notification push surface. ⭐ **The corpus's only notification-shaped feature, and it is explicitly read-only — read it before any alert shape is designed.**
- ⭐ **Features 266 / 343 / 353 / 400** — the offline-sync vocabulary. Not re-picked.

## Open questions

**These are owner decisions. No implementer may act on this artifact until they are answered, because the answers decide whether a build is ever warranted.**

1. ⭐ **Which event, if any, does LE31 expect and could therefore be missing?** ⭐ **Recorded default: not answered by this artifact — the question is out of scope for a `defer`.** The honest position is that LE31's candidate surfaces are the supplier delivery (feature 16), the shift (features 544, 567) and the bill close (feature 415) — ⭐ **and each of them is a state LE31 *records*, not a state LE31 *expects*, so none of them can be violated yet.**
2. ⭐ **Is "the routine case is silent" compatible with LE31's `start_today` bot?** ⭐ **Recorded default: not decided.** ⭐ **`start_today` is already a pull — the cook asks — and the artifact's Brief is also a pull. The open question is whether a *push* surface should exist at all, and if so, what it is allowed to say.**
3. ⭐ **Does the corpus's existing notification feature 383 (a read-only daily push) already own this rule?** ⭐ **Recorded default: not decided.** ⭐ **Feature 383 is a *daily* push on a cadence; Pick B's rule is an *event* push on an absence. The parent's sweep returns 0 files for the absence pattern, so the corpus does not have it — but a future pass must read 383 before adding a second notification shape.**
4. ⭐ **Does this belong in v1 or v2?** ⭐ **Recorded default: v1 as an *operator-UX cross-section reference*, because the *rules* are stack-neutral.** ⭐ **If a build is ever proposed, it must be re-gated on its own — the bucket recorded here is the bucket of the *vocabulary*, not of a future build.**
5. ⭐ **Is the no-setup-step rule compatible with charter §3.1's two-role product?** ⭐ **Recorded default: not decided.** ⭐ **LE31's charter names one owner and two operational surfaces. The artifact's rule assumes a *provider* who provisions businesses and a *customer* who uses them — ⭐ **which is a multi-tenant SaaS shape, and LE31 is explicitly single-venue. Recorded as a real tension, not resolved here.**

## Why this matters

**Because a restaurant owner's phone is a scarce resource, and the corpus has never written down when to spend it.**

Look at what the corpus actually holds. ⭐ **There are 21 files that mention a minimum-stock threshold and 23 that mention an owner/manager approval, and 9 that mention an order drafted but not sent.** ⭐ **And there is not one file — not one — about the *absence* of an expected event.** The parent's sweep for `alert.{0,40}(absence|missing|not received|did not arrive|never arrived)|silence as a signal|no news is bad news` returns **0 files** across 1,026.

⭐ **That gap is not academic.** Consider the ordinary evening of a single-restaurant kitchen. The owner is on the floor. The supplier order from yesterday was due at ten this morning. ⭐ **Nobody knows it did not arrive, because "did not arrive" is not an event — it is the absence of one, and LE31's schema has no way to hold an expectation.** The delivery comes at four; the owner finds out at four; and the missing two hours of prep are absorbed silently by whoever was on the line.

⭐ **The artifact's rule inverts the default, and that is the whole point of it.** Every notification system a restaurant could buy pings on *changes*: a new order, a status update, a daily digest. ⭐ **This one pings on *silence*.** And crucially it pairs that with the second rule — *"it is shown only in the app and never sent by email, WhatsApp or push"* — so the system is not merely quiet about good news, it is quiet about *most* news, and loud about exactly one thing.

⭐ **The third rule is why the pair is usable.** *"the PIN alone opens your account (there is no setup step in the app)"* — ⭐ **the person who uses the system is not the person who set it up, so there is no onboarding to get between the owner and the screen.** For a single-restaurant owner in France, whose supplier is the one who provisions the account, that is the difference between a tool used daily and a tool abandoned in week two.

⭐ **Why this is worth a `defer` and not a `build`:** because **there is nothing to alert about.** ⭐ **LE31's backend contains no notification code, no delivery-tracking table, and no expected-delivery concept; its only message surface is a Telegram bot with two commands, one of which (`start_today`) is already a pull.** ⭐ **Building an alert-on-absence subsystem on top of a system with no expectations would be building a siren for an empty room.**

⭐ **And the tension with feature 16 is real and is stated here rather than buried.** Feature 16's flow ends with *"Cook taps 'Yes'. Bot records the PO and (if configured) sends an email to the supplier"* — ⭐ **which fires on every order. Pick B's rule says the message should fire when the delivery *doesn't* come.** ⭐ **Those two shapes are not the same, and a future pass that builds one must decide whether it also changes the other.** ⭐ **The corpus owns both sides of that question, and this artifact does not decide it.**

## Evidence

**External, read from the in-window README on 2026-12-19 by the parent** (the file is on disk at `/tmp/le31-daily-2026-12-19/gh/readme-nstonny__pantry-app.md`; the parent re-read it from disk rather than taking the fetch pass's account):

- **Line 54, verbatim:** *"You are alerted only when an order is not delivered."*
- **Lines 52–53, verbatim:** *"The app always opens on the Brief, which shows what is low, ready to send and on the way (or "Nothing to order today."); it is shown only in the app and never sent by email, WhatsApp or push."*
- **Line 50, verbatim:** *"**English.** The app opens in German. Your provider sets up your business and gives you a 6-digit PIN; the PIN alone opens your account (there is no setup step in the app). Count stock under Stock (tap a product, then Count); anything at or below its minimum goes into a draft order per supplier."*
- **Line 58, verbatim:** *"tick the ones to save, and nothing is saved before you confirm."*
- **Line 60, verbatim:** *"install it; counts and receipts made offline sync when you are back online."*
- **Line 95, verbatim:** *"The admin resets it under Businesses → the business → Customer PIN (every device of that business is locked and must enter the new PIN)."*
- **Repo metadata, from a direct `GET /repos/nstonny/pantry-app` (HTTP 200, saved as `gh/repo-nstonny__pantry-app.json`):** `full_name` = `nstonny/pantry-app`; `html_url` = https://github.com/nstonny/pantry-app; `description` = *"Minimum-stock ordering for independent cafés and restaurants, as a progressive web app."*; `language` = `TypeScript`; `license.spdx_id` = **`MIT`**; `stargazers_count` = **0**; `forks_count` = **0**; `size` = **11,255 KB**; `created_at` = **2026-12-18**; `pushed_at` = **2026-12-18**; `archived` = `false`; `fork` = `false`; `topics` = **`["drizzle-orm", "i18n", "inventory", "nextjs", "offline-first", "postgresql", "pwa"]`**.
- ⭐ **The artifact's own limitations are recorded, not glossed.** Its README says the count-from-photo and Ask features *"stay unavailable without them"* (their API keys), and that *"Two features switch on with their own keys and stay unavailable without them (the rest of the app works either way)."* ⭐ **Nothing in this contract asserts that the artifact runs in production, that it has users, or that its rules work at scale.** The repo has **★0 / ⑂0**.

**The corpus's own record, re-derived by the parent on 2026-12-19** over all **1,026** corpus files (`features/` 530 + `specs/` 496):

- ⭐ **The alert-on-absence pattern → 0 files.** `alert.{0,40}(absence|missing|not received|did not arrive|never arrived)|absence of.{0,30}expected|expected.{0,30}(but|never) (arrived|came)|silence as a signal|absence is the signal|no news is bad news` → **0 files.**
- ⭐ **The no-setup-step pattern → 0 files.** `no setup step|provider sets up|there is no setup|without a setup step|onboarding is (the provider|someone else)` → **0 files.**
- `pin[- ]only|no setup step|pin alone|without a setup step|zero-knowledge|setup step` → **3 files** — ⭐ **and the parent read them: `features/27-uvicorn-0-52-pin.md`, `features/32-solo-operator-floor-pin.md` and their spec. None is a *no-setup-step* rule; two are a `uvicorn` pin bump and the third is the solo-operator floor PIN.**
- `minimum[- ]stock|min[- ]stock|below its minimum|at or below|reorder point|reorder threshold` → **21 files** — ⭐ **the threshold is well owned (features 26, 28, 553, 16, 39, 45, 127, 171, 238, 241, 359, 471, 553, 559 among them).**
- `draft order|draft.{0,20}order|proposed order|order proposal` → **7 files** — ⭐ **including feature 16, which owns the whole draft → ordered → received lifecycle.**
- `nothing is saved before|nothing is written before|before you confirm|until you confirm|requires confirmation before` → **1 file** — `features/28-shelf-threshold-receiving-bot.md`, ⭐ **and the parent read it: it is the *threshold* confirmation in a receiving flow, not a general confirm-before-write gate. Feature 407 owns the latter.**
- `locks every device|every device of that business|lock.{0,30}device` → **4 files** — ⭐ **all of them are feature 557 or its neighbours (features 558, 356, 358). The device-revocation concept is owned.**
- ⭐ **So: the threshold is owned, the draft-then-send is owned, the device lock is owned, and the alert-on-absence and the no-setup-step are owned by nobody.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py` — lines 27–191; **ten model classes** and **five enums**. ⭐ **No `Notification`, `Alert`, `Delivery`, `Token`, `Scan` or `Quality` class.**
- `backend/app/models.py:80` — `pin_hash: str     # bcrypt-hashed` — ⭐ **the only PIN-bearing field in the schema.**
- `backend/app/` — the parent's grep for `not delivered|alerted only|notification|push|notify` → **0 hits**; for `no setup step|provider sets up` → **0 hits**.
- `backend/app/routers/` — `__init__.py` and `tables.py` (`GET /`, `POST /{table_id}/seat`). ⭐ **No login route, no session, no vendor route.**
- `backend/app/bot/cook_bot.py` — commands `start_today`, `help`. ⭐ **No notification path; `start_today` is a pull.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The supplier purchase order and receiving flow.** Feature **16**. ⭐ **The nearest LE31 surface; owns the draft → send → receive lifecycle and the email that fires on every order. Not re-picked.**
- ⭐ **The reorder point.** Feature **26**. ⭐ **The corpus's minimum-stock rule. Not re-picked.**
- ⭐ **The shelf-threshold receiving bot.** Feature **28**. ⭐ **The corpus's receiving surface. Not re-picked.**
- ⭐ **The immutable stock movement with a low-stock threshold.** Feature **553**. ⭐ **The corpus's §3.3-compliant threshold. Not re-picked.**
- ⭐ **The owner-PIN void gate and the device-revocation concept.** Feature **557**. ⭐ **Adjacent and owned; explicitly not the reason this pick was chosen. Not re-picked.**
- ⭐ **The review-before-write gate.** Feature **407**. ⭐ **Owns the confirm-before-write vocabulary; not re-picked.**
- ⭐ **The owner daily recap bot.** Feature **39**. ⭐ **The corpus's owner-facing pull surface. Not re-picked.**
- ⭐ **The read-only daily notification push surface.** Feature **383**. ⭐ **The corpus's only notification-shaped feature. Adjacent, not competing — a *cadence* push, not an *absence* push. Not re-picked.**
- ⭐ **The offline-sync vocabulary.** Features 266, 343, 353, 400. Not re-picked.
