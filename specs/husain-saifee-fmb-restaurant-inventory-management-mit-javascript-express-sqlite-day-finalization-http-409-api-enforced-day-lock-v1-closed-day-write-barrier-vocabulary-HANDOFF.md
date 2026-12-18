# husain-saifee-fmb-restaurant-inventory-management-mit-javascript-express-sqlite-day-finalization-http-409-api-enforced-day-lock-v1-closed-day-write-barrier-vocabulary — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/585-husain-saifee-fmb-restaurant-inventory-management-mit-javascript-express-sqlite-day-finalization-http-409-api-enforced-day-lock-v1-closed-day-write-barrier-vocabulary.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `585`
- Slug: `husain-saifee-fmb-restaurant-inventory-management-mit-javascript-express-sqlite-day-finalization-http-409-api-enforced-day-lock-v1-closed-day-write-barrier-vocabulary`
- Contract file: `features/585-husain-saifee-fmb-restaurant-inventory-management-mit-javascript-express-sqlite-day-finalization-http-409-api-enforced-day-lock-v1-closed-day-write-barrier-vocabulary.md`
- Bucket: **v1** (cross-section reference)
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**This is a `defer` artifact. There is nothing to implement. The deliverable is the contract file itself.**

**A day can be closed, and a closed day refuses writes — at the API, with a conflict.**

The artifact states it (README line 51, verbatim):

> *"**Atomic Daily Operations & Day Locking**: Record menu servings, direct ingredient usage, and miscellaneous expenses for any date, then lock the day with `Finalize Day` to prevent accidental edits (`HTTP 409` enforced on the API)."*

And the storage-side half (README line 75, verbatim):

> *"**Backend (`backend/`)**: Express 4 ESM server exposing REST endpoints with input validation, serialized SQLite transactions (`withTransaction`), foreign key enforcement, and day-finalization guards."*

⭐ **The corpus owns *which day a row belongs to*. It owns nothing about *a day being over*.** The parent's sweep over all **1,000** corpus files finds:
- `(frozen|locked|sealed)[- ]?(period|day|month)|period.{0,20}(immutable|frozen|locked)` → **0 files**
- `close the books|books.{0,20}closed|closing process` → **0 files**
- ⭐ and **the parent grepped feature 405 itself** for `close the day|day.close|closing the (day|business)` → **0 hits**. ⭐ **405 owns the day; it does not own closing it.**

⭐ **AND THE HARD PREREQUISITE IS EXPLICIT: a lock needs a day.** Feature **405** ("LE31 has no business day") is filed as a **`build`**; this artifact is a **`defer`**. ⭐ **The order is 405 first, then a close — and this artifact does not re-file, re-argue or re-scope 405.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `defer`.** Bucket: **v1** (cross-section reference).

**Evidence precondition: OBSERVED** for the mechanism (read verbatim from the in-window README on disk at `/tmp/le31-daily-2026-12-18/gh/readme-husain-saifee__fmb-restaurant-inventory-management.md`, re-read by the parent), **and INFERRED for demand** — ⭐ **no LE31 operator has asked for a day close, and LE31 has no business date at all, so the gap is real but not yet reachable.**

**Confidence: high** for the mechanism; **medium** for the demand.

⭐ **The failed check is stated before the decision, per the gate: check 1 (raison d'être) fails as a build**, because *"When LE31 finally knows its business day, the owner wants to be able to end it…"* describes a **future** surface — ⭐ **and its prerequisite, feature 405, has not landed.** Per the gate's own rule, **this is a `defer`.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions and the table conventions.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

⭐ **Read `features/405-le31-service-day-boundary-first-party-no-business-date-column-on-any-core-table-charter-3-5-…md` FIRST** — it is the hard prerequisite and a `build`. ⭐ **Read `features/505-v2-close-readiness-checkup-separate-from-the-close-with-scheduling-that-does-not-authorise-…md`** — it owns *readiness-then-close*. ⭐ **Read features **438**, **522**, **533**, **439** — the corpus's four existing refusal idioms and their status codes (409 / 409 / 423 / 422); a future day-lock must reuse one of them rather than invent a fifth.

## Files the slice touches

**NONE.** This artifact is documentation only.

- ⭐ **No file in `backend/` is touched.** No model, no router, no bot, no test.
- ⭐ **No file in `index.html` is touched.**
- ⭐ **No charter sentence is added.** ⭐ **The charter records *rules that exist*; a day-close rule LE31 does not keep would be a false statement in the source of truth.**
- The only files this slice produces are **the contract file** (`features/585-…md`) and **this HANDOFF**.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**.

⭐ **The `Finalize Day` verb is named in this artifact only as vocabulary.** ⭐ **A future build needs a route for it, and that route's path, body shape and error shape are **not** decided here** — ⭐ **and the contract's Open questions 1, 2, 3 and 4 are all open questions for that build, not for this artifact.**

## Telegram interaction

**None.** No Telegram surface is added or changed. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched.**

⭐ **Worth naming, because it is where a day close would meet LE31's surface:** a `Finalize Day` would be an **owner** action (charter §3.1), and the corpus already owns the owner's daily recap (feature **39**), the pre-shift briefing (feature **12**) and the audit-ready daily export (feature **496**) — ⭐ **none of them is re-picked here and none of them is changed.**

⭐ **And the explicit close is a charter §3.2 matter:** *"operational transitions are explicit user actions"*. ⭐ **A `Finalize Day` button satisfies that; a midnight auto-close would violate it.**

## Verification protocol (end-to-end acceptance path)

⭐ **There is no behavioural verification, because there is no behaviour.** The acceptance path for a `defer` artifact is a read:

1. **The contract file exists** at `features/585-…md` and contains the ten sections: Goal / Scope / Out of scope / Description / Data model / Implementation steps / Telegram interaction / Dependencies / Open questions / Why this matters. ⭐ **The implementation steps section must say, in terms, that there is nothing to implement.**
2. **The quote is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-18/gh/readme-husain-saifee__fmb-restaurant-inventory-management.md` lines 51 and 75 and confirm both quotes in the contract match character for character.**
3. **The metadata is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-18/gh/repo-husain-saifee__fmb-restaurant-inventory-management.json` and confirm `license.spdx_id`, `created_at`, `pushed_at`, `stargazers_count`, `forks_count`, `size`, `open_issues_count` and the nine `topics` in the contract match the file.**
4. **The uniqueness claim holds.** ⭐ **Re-run the sweep over `features/` + `specs/` for `(frozen|locked|sealed)[- ]?(period|day|month)|period.{0,20}(immutable|frozen|locked)` and confirm it returns **0 files**, and for `business[_ ]date` and confirm it returns a **large** number — so the "the day is owned, the closing is not" statement is honest in both directions.**
5. **The prerequisite claim holds.** ⭐ **Re-grep feature 405 for `close the day|day.close|closing the (day|business)` and confirm **0 hits** — ⭐ **405 must not own the close.**
6. **The first-party gap holds.** ⭐ **Re-run `grep -rn "closed_at\|business_date\|day_close" backend/app/models.py` and confirm the only hits are the two `closed_at` columns (Visit and Shift) and no date/period column exists.**

⭐ **A `defer` artifact has no negative control**, because it changes nothing that could regress. ⭐ **Do not add a test.**

## Rollback / feature-removal path

- **Delete the contract file and this HANDOFF.**
- ⭐ **Nothing else changes, so the rollback is free.** ⭐ **No column is added, renamed or retyped; no route is added; no data is written; no dependency is added.**
- ⭐ **The retained value is the corpus entry itself** — the closed-period vocabulary survives in the corpus even if the artefact is removed.

## What remains safe if removed

- **Every other feature, every schema rule and every route** is unaffected.
- ⭐ **In particular, feature 405 is unaffected and unblocked** — ⭐ **this artifact adds no dependency on it beyond stating that it comes first.**
- ⭐ **The only thing lost is the written record of the *closed-period* rule and the 409-for-a-closed-day distinction.** Nothing else changes.

## Linear status

⭐ **The Linear write endpoint is blocked** — the workspace plan limit (`activeIssueCount`): *"You've exceeded the free issue limit for this workspace."* ⭐ **The research issue and this sub-issue were therefore **NOT CREATED**; the full payload is in `/opt/data/le31-daily-research-2026-12-18.linear-fallback.json`. ⭐ **The intended sub-issue: project `le31 v1 — Core MVP` (P-HMM-3), label `Feature`, state `Backlog`, title `Feature 585 — husain-saifee/fmb-restaurant-inventory-management day finalization + HTTP 409 day lock (defer, v1 cross-section)`.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The business-date column.** Feature **405** — **filed as a `build`; owned; not re-picked, and the hard prerequisite for this artifact.**
- **The close-readiness checkup.** Feature **505** — **owned; not re-picked.**
- **The owner's daily recap.** Feature **39** — **owned; not re-picked.**
- **The audit-ready daily export.** Feature **496** — **owned; not re-picked.**
- **The pre-shift briefing.** Feature **12** — **owned; not re-picked.**
- **The object-level immutability rules.** Features 532, 583, 573, 578, 565, 572, 566, 567, 568, 570, 571, 574, 580. ⭐ **All owned; none re-picked.** ⭐ **They are the *motivation* for a period-level rule and the reason a period-level rule must not duplicate them.**
- **The refusal idioms.** Features 438, 522 (409), 533 (423), 439 (422), 394 (guarded transitions), 413 (triggers), 446 (create_all cannot alter). **Owned; not re-picked.**
