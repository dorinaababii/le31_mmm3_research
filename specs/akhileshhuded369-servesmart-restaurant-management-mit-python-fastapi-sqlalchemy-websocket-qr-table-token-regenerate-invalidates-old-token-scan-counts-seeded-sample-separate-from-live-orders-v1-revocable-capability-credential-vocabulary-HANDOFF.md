# akhileshhuded369-servesmart-restaurant-management-mit-python-fastapi-sqlalchemy-websocket-qr-table-token-regenerate-invalidates-old-token-scan-counts-seeded-sample-separate-from-live-orders-v1-revocable-capability-credential-vocabulary — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/605-akhileshhuded369-servesmart-restaurant-management-mit-python-fastapi-sqlalchemy-websocket-qr-table-token-regenerate-invalidates-old-token-scan-counts-seeded-sample-separate-from-live-orders-v1-revocable-capability-credential-vocabulary.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `605`
- Slug: `akhileshhuded369-servesmart-restaurant-management-mit-python-fastapi-sqlalchemy-websocket-qr-table-token-regenerate-invalidates-old-token-scan-counts-seeded-sample-separate-from-live-orders-v1-revocable-capability-credential-vocabulary`
- Contract file: `features/605-akhileshhuded369-servesmart-restaurant-management-mit-python-fastapi-sqlalchemy-websocket-qr-table-token-regenerate-invalidates-old-token-scan-counts-seeded-sample-separate-from-live-orders-v1-revocable-capability-credential-vocabulary.md`
- Bucket: **v1** (cross-section reference)
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**This is a `defer` artifact. There is nothing to implement. The deliverable is the contract file itself.**

**A capability is a credential with a lifecycle. Regenerating it revokes the previous one. And the licence is NOASSERTION, so nothing may ever be copied from it.**

The artifact states the load-bearing rule in one line (README line 14, verbatim):

> *"Generate unique Table QR & Entrance QR codes, download PNGs, print formatted table tent cards, activate/deactivate, **regenerate (invalidating old tokens)**, delete, and **track scan counts**."*

And the two companion rules:

> *Line 5:* *"> **Core Architecture Rule:** The public 3D homepage introduces the ServeSmart platform and **never** exposes the restaurant food menu directly. A customer must scan an active **Entrance QR** (for the virtual queue) or **Table QR** (to unlock that table's digital menu and place an order)."*

> *Line 26:* *"Automated subtotal + tax + discount calculation, explicitly confirmed test-mode UPI/Card/Cash settlement (**never marked paid without confirmation**)…"*

⭐ **The corpus owns the QR *menu* and the *floor-link token*, and nobody owns the credential *lifecycle*.** The parent's sweep over all **1,026** corpus files finds:
- `regenerat\w*.{0,60}(invalidat|revoke|supersede)|invalidat\w*.{0,60}(regenerat|old token|previous)|supersed\w*.{0,40}token|old token` → **0 files**
- `scan count|track scan|scan_count|scanCount` → **0 files**
- `never marked paid|marked paid without|without confirmation|explicitly confirmed.{0,30}settlement` → **0 files**
- `seeded sample|sample records vs live|sample data vs live|distinguish.{0,30}(sample|demo) (from|data)|demo data.{0,30}(live|real)|synthetic.{0,30}(vs|versus).{0,20}live` → **0 files**
- `is_sample|is_demo|is_synthetic|sample_flag|demo_flag|fake_data|seeded_flag` → **0 files**
- ⭐ `token lifecycle|activate.{0,20}deactivate|qr lifecycle|credential lifecycle|revoke.{0,30}token|token.{0,20}revoke` → **4 files**, and ⭐ **the parent read them: features 29 and 438 plus two specs — none owns a regeneration-invalidation rule.**

⭐ **THE LICENCE CONSTRAINT IS PART OF THIS CONTRACT, NOT A FOOTNOTE.** ⭐ **The GitHub API returns NO `license` object for `Akhileshhuded369/ServeSmart-Restaurant-Management` — `license.spdx_id` is `None`.** ⭐ **Under §3.2 that is NOASSERTION, and the corpus's own rule (`github-spdx-case-sensitive-license-filter`) is that an absent SPDX id is **not** a permissive licence.** ⭐ **Only the read vocabulary transfers. A future pass that wants to build from this artifact must first establish a licence.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `defer`.** Bucket: **v1** (cross-section reference).

**Evidence precondition: OBSERVED** for the mechanism (read verbatim from the in-window README on disk at `/tmp/le31-daily-2026-12-19/gh/readme-Akhileshhuded369__ServeSmart-Restaurant-Management.md`, re-read by the parent), **and INFERRED for demand** — ⭐ **no LE31 operator has asked for any of this, and LE31 has no QR code, no token, no scan, no customer surface and no second machine.**

**Confidence: high** for the mechanism; **low** for the demand.

⭐ **The failed check is stated before the decision, per the gate: check 1 (raison d'être) fails as a build**, because *"When LE31 eventually gives someone a capability by link, the owner wants to be able to withdraw it…"* describes a surface that **does not exist** — ⭐ **the parent's grep for `qr|scan_count|scan` across `backend/` returns **0 hits**, and `invalidat|regenerat|revoke` returns **0 hits**.** Per the gate's own rule — *"An assumed pain becomes a small experiment, not a full feature"* — **this is a `defer`.**

⭐ **A GENUINE §3.2 TENSION IS RECORDED, NOT RESOLVED:** charter §3.2 commits LE31 to a **single, online, server-authoritative VPS**, while a revocable per-table credential implies a second holder outside the server. ⭐ **Feature 557 states verbatim that LE31 v1 has no *device* concept, and §3.1 makes the customer-facing surface the waiter web UI.** ⭐ **That tension is an owner-level charter decision, and this artifact does not make it.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions and the table conventions.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

⭐ **Read `features/248-Antosha122-qr_qod_mobile_menu-mit-qr-menu-telegram-bot-restaurant-business-fine-tuning-ordering-in-telegram-bot-v1-qr-menu-telegram-bot-cross-section.md` and `features/11-customer-qr-menu.md`** — they own the QR-menu vocabulary. ⭐ **Read `features/29-owner-no-account-live-floor-link.md`** — the corpus's closest token neighbour, and one of only four files that mention a token lifecycle. ⭐ **Read `features/557-v1-a-settled-transaction-cannot-be-voided-without-the-owners-pin.md`** — it owns the device-revocation concept. ⭐ **Read `features/428-le31-avg-dwell-silently-excludes-still-open-visits-first-party-a-null-closed-at-row-is-dropped-by-avg-with-no-signal-v1-open-visit-aggregate-rule.md`** — the corpus's existing *population* discipline, and the nearest neighbour of the sample-vs-live separation.

## Files the slice touches

**NONE.** This artifact is documentation only.

- ⭐ **No file in `backend/` is touched.** No model, no router, no bot, no test.
- ⭐ **No file in `index.html` is touched.**
- ⭐ **No charter sentence is added.** ⭐ **The charter records *rules that exist*; this artifact records a vocabulary for a surface that does not exist, and adding it now would state a rule LE31 does not keep.**
- The only file this slice produces is **the contract file itself** (`features/605-…md`) and **this HANDOFF**.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**.

## Telegram interaction

**None.** No Telegram surface is added or changed. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched, and this artifact must not be read as a proposal to give the cook bot a QR-scannable table capability.** ⭐ **The artifact's QR flows are customer-facing; LE31's charter §3.1 makes the customer-facing surface the waiter web UI, and §3.4 forbids customer-facing AI.**

## Verification protocol (end-to-end acceptance path)

⭐ **There is no behavioural verification, because there is no behaviour.** The acceptance path for a `defer` artifact is a read:

1. **The contract file exists** at `features/605-…md` and contains the ten sections: Goal / Scope / Out of scope / Description / Data model / Implementation steps / Telegram interaction / Dependencies / Open questions / Why this matters. ⭐ **The implementation steps section must say, in terms, that there is nothing to implement.**
2. **The quotes are verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-19/gh/readme-Akhileshhuded369__ServeSmart-Restaurant-Management.md` lines 5, 14, 26 and 28 and confirm the quotes in the contract match them character for character.**
3. **The metadata is verbatim, INCLUDING THE LICENCE.** ⭐ **Re-read `/tmp/le31-daily-2026-12-19/gh/repo-Akhileshhuded369__ServeSmart-Restaurant-Management.json` and confirm that the `license` field is absent / `spdx_id` is `None`, that `created_at` and `pushed_at` are both `2026-12-16`, `stargazers_count` = `0`, `forks_count` = `0`, `size` = `8306` and `topics` = `[]`.** ⭐ **If the file DOES carry a licence object, this contract's NOASSERTION claim is wrong and must be corrected before anything else.**
4. **The uniqueness claim holds.** ⭐ **Re-run the sweep over `features/` + `specs/` for the regeneration-invalidation pattern and confirm it returns **0 files**; for `scan count|track scan|scan_count|scanCount` → **0 files**; for `is_sample|is_demo|is_synthetic|sample_flag|demo_flag|fake_data|seeded_flag` → **0 files**; and for the token-lifecycle pattern → **4 files, none of which owns a regeneration-invalidation rule** (re-read all four).**
5. **The first-party gap holds.** ⭐ **Re-run `grep -rn "qr\|scan_count\|scan" backend/` and confirm **0 hits**; and `grep -rn "invalidat\|regenerat\|revoke" backend/` → **0 hits**. ⭐ **Re-run `grep -n "^class " backend/app/models.py` and confirm ten model classes and no Token/Qr/Scan/Capability class; and confirm `models.py:64` defines `class Table` with `TableStatus` (`free`/`seated`/`ordered`/`billed`/`dirty`) — ⭐ **a dining table, not a credential.**

⭐ **A `defer` artifact has no negative control**, because it changes nothing that could regress. ⭐ **Do not add a test.** ⭐ **A test that asserts "this artifact changes nothing" is noise.**

## Rollback / feature-removal path

- **Delete the contract file and this HANDOFF.**
- ⭐ **Nothing else changes, so the rollback is free.** ⭐ **No column is added, renamed or retyped; no route is added; no data is written; no dependency is added.**
- ⭐ **The retained value is the corpus entry itself** — the six rules survive in the corpus even if the artefact is removed, which is the point of a parking-lot slice.

## What remains safe if removed

- **Every other feature, every schema rule and every route** is unaffected.
- ⭐ **The corpus keeps features 248, 11, 29, 557, 428, 402, 403, 469 and the money rules, all of which are unaffected and none of which this artifact duplicates.**
- ⭐ **The only thing lost is the written record of the *credential lifecycle*, the *measurement-without-trust* rule, the *settlement-needs-an-act* rule and the *sample-vs-live* separation.** Nothing else changes.

## Linear status

⭐ **The Linear write endpoint is blocked** — the workspace plan limit (`activeIssueCount`): *"You've exceeded the free issue limit for this workspace."* ⭐ **The research issue and this sub-issue were therefore **NOT CREATED**; the full payload is in `/opt/data/le31-daily-research-2026-12-19.linear-fallback.json`. ⭐ **The intended sub-issue: project `le31 v1 — Core MVP` (P-HMM-3), label `Feature`, state `Backlog`, title `Feature 605 — Akhileshhuded369/ServeSmart credential regeneration invalidates the old token (defer, v1 cross-section, NOASSERTION licence)`.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The QR menu in a Telegram bot.** Feature **248**. ⭐ **The corpus's QR-menu vocabulary. Not re-picked.**
- ⭐ **The customer QR menu.** Feature **11**. ⭐ **Not re-picked.**
- ⭐ **The owner floor link for a user without an account.** Feature **29**. ⭐ **The corpus's closest token neighbour. Not re-picked.**
- ⭐ **The owner-PIN void gate and the device-revocation concept.** Feature **557**. ⭐ **Adjacent and owned; explicitly not the reason this pick was chosen. Not re-picked.**
- ⭐ **The aggregate population rule.** Feature **428**. ⭐ **The nearest neighbour of the seeded-sample separation — same instinct, different axis. Not re-picked.**
- ⭐ **The money rules and the bill's immutable columns.** Features 410, 411, 457, 532, 534, 535, 583. ⭐ **The corpus's authority on money state. Not re-picked.**
- ⭐ **The wildcard-CORS waiter API.** Feature **469**. ⭐ **The corpus's only origin rule, and the mirror image of "only an active credential works". Recorded, not merged.**
- ⭐ **The `wxyz47/kasirin` *"cancel/refund that returns the stock"* mechanism.** ⭐ **Considered as a candidate today and REJECTED as a duplicate of feature 400's void-restores-stock vocabulary.** ⭐ **Recorded here so a later pass does not re-derive it.**
