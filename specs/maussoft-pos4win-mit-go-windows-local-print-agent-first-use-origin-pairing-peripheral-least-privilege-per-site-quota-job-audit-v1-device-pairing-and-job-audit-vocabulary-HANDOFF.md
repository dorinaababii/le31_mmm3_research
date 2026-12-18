# maussoft-pos4win-mit-go-windows-local-print-agent-first-use-origin-pairing-peripheral-least-privilege-per-site-quota-job-audit-v1-device-pairing-and-job-audit-vocabulary — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/586-maussoft-pos4win-mit-go-windows-local-print-agent-first-use-origin-pairing-peripheral-least-privilege-per-site-quota-job-audit-v1-device-pairing-and-job-audit-vocabulary.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `586`
- Slug: `maussoft-pos4win-mit-go-windows-local-print-agent-first-use-origin-pairing-peripheral-least-privilege-per-site-quota-job-audit-v1-device-pairing-and-job-audit-vocabulary`
- Contract file: `features/586-maussoft-pos4win-mit-go-windows-local-print-agent-first-use-origin-pairing-peripheral-least-privilege-per-site-quota-job-audit-vocabulary.md`
- Bucket: **v1** (cross-section reference)
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**This is a `defer` artifact. There is nothing to implement. The deliverable is the contract file itself.**

**Pairing on first use. The device belongs to the connection. Bounded per-site limits. Every job is logged with its result.**

The artifact states all four (README lines 97–106, verbatim):

> *"**Pairing on first use.** The first site that connects is paired and stored; other sites are then refused with a message that says how to change it."*
>
> *"**Least privilege.** A serial port belongs to the connection that opened it. pos4win makes no network connections for pages and reads no files."*
>
> *"**Limits.** At most 120 print jobs per minute per site and 64 MB per message."*
>
> *"**Audit.** Every job is logged with its site, printer, size and result."*

⭐ **The corpus owns one origin rule and it is the MIRROR IMAGE of this one.** Feature **469** is a first-party `build`: *"the waiter API answers any origin with a wildcard CORS"* — an **open** browser→server policy. ⭐ **This artifact is a **closed** server→device policy.** ⭐ **The parent's sweep over all **1,000** corpus files finds:**
- `origin.{0,25}(allow|pair|authori)|allow[- ]list.{0,20}origin` → **2 files, and both are feature 469's own text** — ⭐ **no other corpus file authorises a caller by its origin**
- `port belongs|owns the (port|device)|connection that opened` → **0 files**
- `per[- ](tenant|site).{0,25}quota|quota.{0,25}per[- ](tenant|site)` → **0 files**
- `with its (site|printer|size|result)|size and result` → **0 files**
- `binds? to (127|localhost)|listens on.{0,20}(127|::1)` → **0 files** — ⭐ **the loopback precondition is unowned too**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `defer`.** Bucket: **v1** (cross-section reference).

**Evidence precondition: OBSERVED** for the mechanism (read verbatim from the in-window README on disk at `/tmp/le31-daily-2026-12-18/gh/readme-maussoft__pos4win.md`, re-read by the parent), **and INFERRED for demand** — ⭐ **no LE31 operator has asked for a device edge, and LE31 has no printing surface and no second machine.**

**Confidence: high** for the mechanism; **low** for the demand.

⭐ **The failed check is stated before the decision, per the gate: check 1 (raison d'être) fails as a build**, because *"When LE31 eventually ships something that reaches a device, the owner wants to not hand the printer to the wrong client…"* describes a **future** surface. Per the gate's own rule, **this is a `defer`.**

⭐ **AND CHECK 4 (conflict) IS A GENUINE TENSION, RECORDED NOT RESOLVED:** charter §3.2 commits LE31 to a **single, online, server-authoritative** VPS, and a local device agent is a **second machine on the premises**. ⭐ **That is an owner-level charter decision. This artifact does not resolve it and must not pretend it does.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions and the table conventions.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

⭐ **Read `features/469-le31-the-waiter-api-answers-any-origin-with-a-wildcard-cors-…md`** — the corpus's one origin rule and the nearest neighbour. ⭐ **Read `features/403-le31-role-based-bot-allowlist-…md`** — the corpus's identity-based "who may talk to LE31" rule. ⭐ **Read `features/348-ninondev-stove-mit-kitchen-ticket-printing-…md`** — the corpus's ESC/POS vocabulary. ⭐ **Read `features/562-yousefkhames-matbakh-mit-vanilla-js-static-qr-menu-…md`** — the closest corpus artefact on the *local-agent topology*; ⭐ **this artifact adds the *authorization* half and must not duplicate the topology half.**

## Files the slice touches

**NONE.** This artifact is documentation only.

- ⭐ **No file in `backend/` is touched.** No model, no router, no bot, no test.
- ⭐ **No file in `index.html` is touched.**
- ⭐ **No charter sentence is added.** ⭐ **The charter records *rules that exist*; a device-pairing rule LE31 does not keep would be a false statement in the source of truth.**
- The only files this slice produces are **the contract file** (`features/586-…md`) and **this HANDOFF**.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**.

⭐ **The pairing handshake, the refusal message and the audit record's shape are all named as vocabulary only** — ⭐ **a future build's pairing API, its refusal body and its audit columns are **not** decided here, and the contract's Open questions 2, 3 and 4 are open questions for that build.**

## Telegram interaction

**None.** No Telegram surface is added or changed. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched.**

⭐ **Worth naming, because it is where a device edge would meet LE31's existing surface:** the cook's Telegram bot is the one place where an *external* system talks to LE31 today, and ⭐ **the corpus already governs that channel** — feature **403** owns the role-based chat-id allowlist and feature **469** owns the API's origin policy. ⭐ **Both are about *identities*; this artifact's pairing model is about *connections*. The corpus has no rule about connections.**

## Verification protocol (end-to-end acceptance path)

⭐ **There is no behavioural verification, because there is no behaviour.** The acceptance path for a `defer` artifact is a read:

1. **The contract file exists** at `features/586-…md` and contains the ten sections: Goal / Scope / Out of scope / Description / Data model / Implementation steps / Telegram interaction / Dependencies / Open questions / Why this matters. ⭐ **The implementation steps section must say, in terms, that there is nothing to implement.**
2. **The quote is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-18/gh/readme-maussoft__pos4win.md` lines 91, 97–106 and 20–21 and confirm every quote in the contract matches character for character.**
3. **The metadata is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-18/gh/repo-maussoft__pos4win.json` and confirm `license.spdx_id`, `language` (`Go`), `created_at`, `pushed_at`, `stargazers_count`, `forks_count`, `size` and the twelve `topics` in the contract match the file.**
4. **The uniqueness claim holds.** ⭐ **Re-run the sweep over `features/` + `specs/` for `port belongs|owns the (port|device)|connection that opened` and confirm it returns **0 files**; for `with its (site|printer|size|result)|size and result` and confirm **0 files**; ⭐ **and re-run `origin.{0,25}(allow|pair|authori)` and confirm the only hits are feature 469's own text** — so the "the corpus owns the browser direction and not the device direction" statement is honest in both directions.**
5. **The first-party gap holds.** ⭐ **Re-run `grep -rniE "escpos|printer|print" backend/app/` and confirm **zero hits** — ⭐ **there is no printing surface to adopt this into.** ⭐ **Re-run `grep -n "^class" backend/app/models.py` and confirm ten model classes, no site/device/job table, and that `Table` is a *dining* table.**

⭐ **A `defer` artifact has no negative control**, because it changes nothing that could regress. ⭐ **Do not add a test.**

## Rollback / feature-removal path

- **Delete the contract file and this HANDOFF.**
- ⭐ **Nothing else changes, so the rollback is free.** ⭐ **No column is added, renamed or retyped; no route is added; no data is written; no dependency is added.**
- ⭐ **The retained value is the corpus entry itself** — the device-authorization vocabulary survives in the corpus even if the artefact is removed.

## What remains safe if removed

- **Every other feature, every schema rule and every route** is unaffected.
- ⭐ **In particular, feature 469's wildcard-CORS `build` is unaffected and unblocked** — ⭐ **this artifact records the *mirror* rule and changes nothing about 469.**
- ⭐ **The only thing lost is the written record of the *pairing*, the *connection-scoped privilege*, the *bounded limits* and the *operational audit*.** Nothing else changes.

## Linear status

⭐ **The Linear write endpoint is blocked** — the workspace plan limit (`activeIssueCount`): *"You've exceeded the free issue limit for this workspace."* ⭐ **The research issue and this sub-issue were therefore **NOT CREATED**; the full payload is in `/opt/data/le31-daily-research-2026-12-18.linear-fallback.json`. ⭐ **The intended sub-issue: project `le31 v1 — Core MVP` (P-HMM-3), label `Feature`, state `Backlog`, title `Feature 586 — maussoft/pos4win first-use origin pairing + device least privilege + job audit (defer, v1 cross-section)`.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The waiter's wildcard-CORS origin policy.** Feature **469** — **a first-party `build`; owned; not re-picked.** ⭐ **The mirror image of this artifact.**
- **The role-based bot allowlist.** Feature **403** — **owned; not re-picked.**
- **The ESC/POS byte-protocol vocabulary.** Feature **348** — **owned (`defer`); not re-picked.**
- **The static QR-menu / kitchen-screen / local-agent topology.** Feature **562** — **owned (`defer`); not re-picked.** ⭐ **The topology half; this artifact is the authorization half.**
- **The other ESC/POS references.** Features **362**, **353**, **355**, **400** — **owned; not re-picked.**
- **The audit-vocabulary family.** Features **181**, **289**, **300**, **301**, **564**. ⭐ **All about *records*; none about an *operation's outcome*.** ⭐ **Recorded as the adjacent gap this artifact's audit rule would fill.**
