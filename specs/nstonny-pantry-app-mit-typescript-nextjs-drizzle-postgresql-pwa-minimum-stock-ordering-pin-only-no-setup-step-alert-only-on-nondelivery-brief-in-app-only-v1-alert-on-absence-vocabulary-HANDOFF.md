# nstonny-pantry-app-mit-typescript-nextjs-drizzle-postgresql-pwa-minimum-stock-ordering-pin-only-no-setup-step-alert-only-on-nondelivery-brief-in-app-only-v1-alert-on-absence-vocabulary — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/604-nstonny-pantry-app-mit-typescript-nextjs-drizzle-postgresql-pwa-minimum-stock-ordering-pin-only-no-setup-step-alert-only-on-nondelivery-brief-in-app-only-v1-alert-on-absence-vocabulary.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `604`
- Slug: `nstonny-pantry-app-mit-typescript-nextjs-drizzle-postgresql-pwa-minimum-stock-ordering-pin-only-no-setup-step-alert-only-on-nondelivery-brief-in-app-only-v1-alert-on-absence-vocabulary`
- Contract file: `features/604-nstonny-pantry-app-mit-typescript-nextjs-drizzle-postgresql-pwa-minimum-stock-ordering-pin-only-no-setup-step-alert-only-on-nondelivery-brief-in-app-only-v1-alert-on-absence-vocabulary.md`
- Bucket: **v1** (operator-UX cross-section reference)
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**This is a `defer` artifact. There is nothing to implement. The deliverable is the contract file itself.**

**The system interrupts you when something did *not* happen. The routine case is a screen, not a message. The PIN alone opens the account.**

The artifact states the first of these in one sentence (README line 54, verbatim):

> *"You are alerted only when an order is not delivered."*

And the second, in the same paragraph (lines 52–53, verbatim):

> *"The app always opens on the Brief, which shows what is low, ready to send and on the way (or "Nothing to order today."); it is shown only in the app and never sent by email, WhatsApp or push."*

⭐ **The corpus owns the *loud* half of this vocabulary and nobody owns the *quiet* half.** The parent's sweep over all **1,026** corpus files finds:
- `alert.{0,40}(absence|missing|not received|did not arrive|never arrived)|absence of.{0,30}expected|silence as a signal|no news is bad news` → **0 files**
- `no setup step|provider sets up|there is no setup|without a setup step` → **0 files**
- ⭐ **`minimum[- ]stock|reorder point|reorder threshold` → 21 files** (features 26, 28, 553, 16, 39, 45 and others) — **the threshold is well owned**
- ⭐ **`draft order|draft.{0,20}order|proposed order|order proposal` → 7 files**, including **feature 16**, which owns the whole `draft → ordered → partial → received` lifecycle and the *"Yes — send order"* button
- ⭐ **`locks every device|every device of that business|lock.{0,30}device` → 4 files**, all of them feature **557** or its neighbours — **the device-revocation concept is owned, and is explicitly NOT why this pick was chosen**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `defer`.** Bucket: **v1** (operator-UX cross-section reference).

**Evidence precondition: OBSERVED** for the mechanism (read verbatim from the in-window README on disk at `/tmp/le31-daily-2026-12-19/gh/readme-nstonny__pantry-app.md`, re-read by the parent), **and INFERRED for demand** — ⭐ **no LE31 operator has asked for any of this, and LE31 has no delivery expectation, no delivery-tracking table and no notification code anywhere in the shipped backend.**

**Confidence: high** for the mechanism; **low** for the demand.

⭐ **The failed check is stated before the decision, per the gate: check 1 (raison d'être) fails as a build**, because *"When an order goes unacknowledged, the owner wants to know about the silence…"* describes a surface that **does not exist** — LE31's backend contains **no** notification code, **no** delivery-tracking table, and **no** expected-delivery concept. ⭐ **You cannot alert on the absence of a thing you never expect.** Per the gate's own rule — *"An assumed pain becomes a small experiment, not a full feature"* — **this is a `defer`.**

⭐ **A REAL TENSION IS RECORDED, NOT RESOLVED:** feature **16**'s bot flow ends with *"Cook taps 'Yes'. Bot records the PO and (if configured) sends an email to the supplier"* — ⭐ **which fires on every order, whereas Pick B's rule says the message should fire when the delivery *doesn't* come.** ⭐ **A future pass that builds one must decide whether it also changes the other.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions and the table conventions.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

⭐ **Read `features/16-supplier-orders.md` before writing anything about supplier orders** — it owns the draft → send → receive lifecycle and the email. ⭐ **Read `features/26-reorder-point-on-stockentry.md`, `features/28-shelf-threshold-receiving-bot.md` and `features/553-v1-immutable-stock-movement-with-low-stock-threshold.md`** — they own the threshold and the receiving path. ⭐ **Read `features/557-v1-a-settled-transaction-cannot-be-voided-without-the-owners-pin.md`** — it owns the device-revocation concept. ⭐ **Read `features/407-yuryfilipovich-penny-apache-2-0-typescript-svelte-node-grocy-receipt-pdf-extraction-human-review-before-write-undo-redo-boundary-at-confirm-v1-review-before-write-gate-vocabulary.md`** — it owns the confirm-before-write vocabulary. ⭐ **Read `features/383-huryoungkil-ops-cafe-sales-alert-mit-nodejs-cafe-coffee-sales-report-kakaotalk-discord-daily-notification-readonly-integration-aes-256-gcm-password-encryption-v1-operator-daily-recap-push-surface-vocabulary.md`** — the corpus's only notification-shaped feature, and it is explicitly read-only.

## Files the slice touches

**NONE.** This artifact is documentation only.

- ⭐ **No file in `backend/` is touched.** No model, no router, no bot, no test.
- ⭐ **No file in `index.html` is touched.**
- ⭐ **No charter sentence is added.** ⭐ **The charter records *rules that exist*; this artifact records a vocabulary for a surface that does not exist.**
- The only file this slice produces is **the contract file itself** (`features/604-…md`) and **this HANDOFF**.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**.

## Telegram interaction

**None.** No Telegram surface is added or changed. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched, and this artifact must not be read as a proposal to add an "order not delivered" alert to the cook bot.** ⭐ **A supplier-delivery alert is an *owner* signal, not a *cook* signal, and the corpus's owner-facing surfaces are a different family (features 39, 383).** ⭐ **If a future pass wants a delivery alert, that is a separate slice with its own gate, and it must first decide which surface carries it.**

## Verification protocol (end-to-end acceptance path)

⭐ **There is no behavioural verification, because there is no behaviour.** The acceptance path for a `defer` artifact is a read:

1. **The contract file exists** at `features/604-…md` and contains the ten sections: Goal / Scope / Out of scope / Description / Data model / Implementation steps / Telegram interaction / Dependencies / Open questions / Why this matters. ⭐ **The implementation steps section must say, in terms, that there is nothing to implement.**
2. **The quote is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-19/gh/readme-nstonny__pantry-app.md` lines 50, 52–54, 58, 60 and 95 and confirm the quotes in the contract match them character for character.** ⭐ **Note that the README's "Using it" paragraph is hard-wrapped, so lines 50–54 continue across line breaks — compare the joined text, not the raw line.**
3. **The metadata is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-19/gh/repo-nstonny__pantry-app.json` and confirm `license.spdx_id` (`MIT`), `created_at`, `pushed_at`, `stargazers_count` (`0`), `forks_count` (`0`), `size` (`11255`) and `topics` in the contract match the file.**
4. **The uniqueness claim holds.** ⭐ **Re-run the sweep over `features/` + `specs/` for the alert-on-absence pattern and confirm it returns **0 files** — and re-run it for `no setup step|provider sets up|there is no setup|without a setup step` and confirm **0 files** — and re-run it for `minimum[- ]stock|reorder point|reorder threshold` and confirm a **large** number, so the "the threshold is owned, the silence is not" statement is honest in both directions.**
5. **The first-party gap holds.** ⭐ **Re-run `grep -rn "not delivered\|alerted only\|notification\|push\|notify" backend/` and confirm **0 hits**; and `grep -rn "no setup step\|provider sets up" backend/` → **0 hits**. ⭐ **Re-run `grep -n "^class " backend/app/models.py` and confirm ten model classes and no Notification/Alert/Delivery/Token class; and confirm the only PIN-bearing field is `backend/app/models.py:80` (`pin_hash: str  # bcrypt-hashed`), which is never verified anywhere in the shipped code.**

⭐ **A `defer` artifact has no negative control**, because it changes nothing that could regress. ⭐ **Do not add a test.** ⭐ **A test that asserts "this artifact changes nothing" is noise.**

## Rollback / feature-removal path

- **Delete the contract file and this HANDOFF.**
- ⭐ **Nothing else changes, so the rollback is free.** ⭐ **No column is added, renamed or retyped; no route is added; no data is written; no dependency is added.**
- ⭐ **The retained value is the corpus entry itself** — the five rules survive in the corpus even if the artefact is removed, which is the point of a parking-lot slice.

## What remains safe if removed

- **Every other feature, every schema rule and every route** is unaffected.
- ⭐ **The corpus keeps features 16, 26, 28, 553, 557, 407, 39 and 383, all of which are unaffected and none of which this artifact duplicates.**
- ⭐ **The only thing lost is the written record of the *alert-on-absence* rule, the *pull-not-push* rule and the *no-setup-step* rule.** Nothing else changes.

## Linear status

⭐ **The Linear write endpoint is blocked** — the workspace plan limit (`activeIssueCount`): *"You've exceeded the free issue limit for this workspace."* ⭐ **The research issue and this sub-issue were therefore **NOT CREATED**; the full payload is in `/opt/data/le31-daily-research-2026-12-19.linear-fallback.json`. ⭐ **The intended sub-issue: project `le31 v1 — Core MVP` (P-HMM-3), label `Feature`, state `Backlog`, title `Feature 604 — nstonny/pantry-app alert-only-on-nondelivery + in-app-only brief (defer, v1 operator-UX cross-section)`.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The supplier purchase order and receiving flow.** Feature **16**. ⭐ **The nearest LE31 surface; owns the draft → send → receive lifecycle and the email that fires on every order. Not re-picked.**
- ⭐ **The reorder point.** Feature **26**. ⭐ **The corpus's minimum-stock rule. Not re-picked.**
- ⭐ **The shelf-threshold receiving bot.** Feature **28**. ⭐ **The corpus's receiving surface. Not re-picked.**
- ⭐ **The immutable stock movement with a low-stock threshold.** Feature **553**. ⭐ **The corpus's §3.3-compliant threshold. Not re-picked.**
- ⭐ **The owner-PIN void gate and the device-revocation concept.** Feature **557**. ⭐ **Adjacent and owned; explicitly not the reason this pick was chosen. Not re-picked.**
- ⭐ **The review-before-write gate.** Feature **407**. ⭐ **Owns the confirm-before-write vocabulary; not re-picked.**
- ⭐ **The owner daily recap bot.** Feature **39**. ⭐ **The corpus's owner-facing pull surface; not re-picked.**
- ⭐ **The read-only daily notification push surface.** Feature **383**. ⭐ **The corpus's only notification-shaped feature — a *cadence* push, not an *absence* push. Adjacent, not competing; not re-picked.**
- ⭐ **The offline-sync vocabulary.** Features 266, 343, 353, 400. Not re-picked.
