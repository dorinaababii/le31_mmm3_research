# HANDOFF — 639-mikhailjsb-fadwa-platform-mit-python-fastapi-postgresql-nextjs-neither-a-shift-nor-a-day-is-closed-with-open-accounts-v1-close-refused-while-work-is-open-vocabulary

> ⭐ **⚠️ THIS SLICE IS A `defer` ARTEFACT. A CODING AGENT MUST NOT IMPLEMENT IT.**
> ⭐ **It authorises NO column, NO route, NO write path, NO migration, NO test.**
> ⭐ **Its entire output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
> ⭐ **If you were sent here to build something, **you were sent to the wrong slice**. Read §"What this slice does NOT authorise" below and stop.
>
> ⭐ **⭐ **THE MOST IMPORTANT LINE IN THIS FILE:** ⭐ **feature **426** (`le31-shift-close-lifecycle`, `build`) **needs this slice's answer to be satisfiable.** ⭐ **If you are implementing 426, **read this contract first** — not as a prerequisite to install, but as a precondition to satisfy.**

## Frozen identifiers (do not rename)

| Thing | Value |
|---|---|
| **Feature number** | **639** |
| **Slug** | `mikhailjsb-fadwa-platform-mit-python-fastapi-postgresql-nextjs-neither-a-shift-nor-a-day-is-closed-with-open-accounts-v1-close-refused-while-work-is-open-vocabulary` |
| **Feature contract** | `features/639-mikhailjsb-fadwa-platform-mit-python-fastapi-postgresql-nextjs-neither-a-shift-nor-a-day-is-closed-with-open-accounts-v1-close-refused-while-work-is-open-vocabulary.md` |
| **This file** | `specs/639-mikhailjsb-fadwa-platform-mit-python-fastapi-postgresql-nextjs-neither-a-shift-nor-a-day-is-closed-with-open-accounts-v1-close-refused-while-work-is-open-vocabulary-HANDOFF.md` |
| **Bucket** | **v1** — external cross-section reference, **vocabulary only** |
| **Verdict** | **`defer`** |
| **Evidence class** | mechanism **OBSERVED** (high) · operator demand **INFERRED** (low) |
| **Source artifact** | `https://github.com/mikhailjsb/fadwa-platform` |
| **Licence** | ⭐ **NOASSERTION — the GitHub API returns **NO `license` object** (`spdx_id = None`). ⭐ **Nothing may be taken from this artifact.** ⭐ **It is ON-STACK (FastAPI + PostgreSQL 16 + Next.js 16) and that is a temptation, not a permission.** |
| **In-window by** | `pushed_at` **2026-12-29T18:04:20Z** — ⭐ **IN-WINDOW BY `pushed_at` ONLY** (`created_at` 2026-12-02). ⭐ **The `v0.18.0` line that carries the rule is itself dated *"corte 2026-12-29"*, i.e. inside the window.** |
| **Raw bodies** | `/tmp/le31-daily-2026-12-30/gh/readme/mikhailjsb__fadwa-platform.md` · `/tmp/le31-daily-2026-12-30/gh/repo/mikhailjsb__fadwa-platform.json` |
| **Report** | `/opt/data/le31-daily-research-2026-12-30.md` |
| **Probe** | `/opt/data/le31_parent_probe_2026-12-30.py` → output `/opt/data/le31_parent_probe_2026-12-30.txt` |
| **Probe venv** | `/opt/data/le31-verify-venv-2026-12-30/bin/python` (`sqlmodel 0.0.59`, `sqlalchemy 2.1.10`) |
| **Corpus sweep** | `/opt/data/le31_parent_sweep3_2026-12-30.py` (1,299 files) |

## The one rule this slice records

> ⭐ **A close is REFUSED while work is still open, and the refusal NAMES what is open.**
> ⭐ **The artifact's own words (README, `v0.18.0` line):** ***"#384 primer corte: no se cierra turno ni día con cuentas abiertas"*** — ⭐ **neither a shift nor a day is closed with open accounts.**

⭐ **The refusal is an OWNER-LEVEL ACTION the system refuses — ⭐ **not a cron job, not a timeout, not a midnight roll-over.** ⭐ **And "with open accounts" means the refusal says WHICH accounts: ⭐ **a refusal that returns only *"not allowed"* teaches the operator nothing and is indistinguishable from a permissions error.**

## LE31 feature-gate verdict (recorded)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | ⭐ **FAILS as a build** — the pain is INFERRED, confidence **LOW**, ⭐ **and the defect is LATENT, not corrupting: ⭐ **no shipped code writes a `Bill`, a `Shift` or a `Visit` today.** |
| 2 | Viability | passes for a document |
| 3 | Practicability & confidence | passes — vocabulary only. ⭐ **Rabbit holes named: ⭐ **(a) THREE undefined predicates — open visit, unfinished line, open shift; ⭐ **(b) the 409-vs-422-vs-423 choice, which is 426's to make.** |
| 4 | Conflict | ⭐ **NO HARD CONFLICT.** Scoped against **585** (the closed-day barrier — ⭐ **the opposite side**), **426** (the close transition), **436** (the active-visit write guard), **415** (the bill↔visit edge), **454** (the reverse direction), **474** (the only file that says "open tables" — ⭐ **a UI defect, not a close precondition**). |
| 5 | Outcome / appetite / scope | v1 outcome; ⭐ **≤ 1 hour, one document.** |
| 6 | Cost to operational value | passes for a document; ⭐ **no arithmetic is manufactured** |
| 7 | Circuit breaker / reversibility | passes — nothing was written; deleting one paragraph undoes it |
| | **DECISION** | ⭐ **`defer`** |

⭐ **Read the gate verdict before you read anything else.**

## What this slice does NOT authorise

⭐ **Write these down so a coding agent cannot mistake this for a build ticket:**

- ⭐ **NO column, NO constraint, NO trigger.** No `closed_at` guard, no `open_count`, no `blocking_reason`, no `CHECK`, no partial unique index.
- ⭐ **NO route.** ⭐ **In particular ⭐ **it does NOT build `POST /api/shifts/{id}/close` — ⭐ **that is feature 426's endpoint.**
- ⭐ **NO write path.** No change to how a bill, a shift or a visit is written.
- ⭐ **NO Telegram command** — ⭐ **and the reason is the corpus's own invariant: ⭐ **§3.4 / `le31-conventions` §State say operational transitions are **explicit user actions** and that LE31 must not *"silently send, serve, close, or reconcile an order"*. ⭐ **The refusal belongs at the surface where the action is taken, not at the cook's queue.**
- ⭐ **NO migration, NO alembic change, NO `PROJECT_CHARTER.md` edit, NO new pip dependency.**
- ⭐ **NO test** — ⭐ **a test would assert a behaviour that this feature does not define.**
- ⭐ **NO adoption of the artifact's code, schema, migrations or OpenAPI.** ⭐ **The artifact's own line says *"`0178` borra datos; ninguna se aplica en producción sin orden"* — ⭐ **LE31's §3.2 v1 policy is `init_db()`, and none of this is copied.**

## Mandatory LE31 skill list (load these first)

1. **`le31-conventions`** — ⭐ **the seven-check gate, the hard invariants, and §"Common Pitfalls" pitfall 2** (*"Treating research novelty as user demand"*). ⭐ **Also read its §"Hard invariants" §State and §Truth.** |
2. **`le31-daily-research`** — the pass that produced this slice and the report it belongs to.
3. **`le31-feature-pipeline`** — the pipeline that produced this contract and this file.
4. **`le31-v1-feature-pattern`** — the contract shape and the slicing rules.
5. **`le31-research`** — the evidence discipline: observations vs inference, and the null-handling rules.

## Files the slice touches

⭐ **NONE. This is a documentation-only slice.**

```
# This slice adds NO file to the repository.
# It records ONE sentence in LE31's lifecycle boundary documentation.
# It adds no source file, no test file, no migration.
#
# The measurement it cites (already produced by the parent):
#   /opt/data/le31_parent_probe_2026-12-30.py
#   /opt/data/le31_parent_probe_2026-12-30.txt
```

## Endpoints and contracts added

⭐ **NONE. No HTTP endpoint, no bot command, no schema contract.**

⭐ **The rule, written as it should appear in LE31's lifecycle boundary:**

```
# LE31's lifecycle boundary — close refused while work is open

A close is refused while work is still open, and the refusal names the
open work. LE31's schema permits a bill against a visit that is still
open, and a bill against a visit that does not exist, so today there is
nothing to refuse on — and LE31 has no definition of "open" for a visit,
an order line or a shift.

The corpus records three undefined predicates behind this rule:
  - "open visit"          -> undefined (feature 436's subject)
  - "unfinished line"     -> a status enum with NO WRITE SITE (feature 394)
  - "open shift"          -> no uniqueness; 3 concurrent open shifts
                              were ACCEPTED by execution
The refusal is the easy half. The definitions are the hard half, and they
belong to features 436 and 426.
```

## Telegram interaction

⭐ **NONE.** ⭐ **No command, no callback, no message template. ⭐ **The cook Telegram bot's surface is unchanged by this contract.**

## Verification protocol (end-to-end acceptance path)

⭐ **There is NO end-to-end acceptance path for this slice, because there is no behaviour.** ⭐ **The acceptance path is a READ-BACK:**

```
# 1. The rule is recorded in LE31's lifecycle boundary documentation.
# 2. The measurement is reproducible:
/opt/data/le31-verify-venv-2026-12-30/bin/python \
    /opt/data/le31_parent_probe_2026-12-30.py
#    -> must reproduce, in substance:
#       'bill 1 created while visit 1 is OPEN (closed_at is NULL) -> ACCEPTED'
#       'visit.closed_at after a PAID bill exists: None'
#       'Bill(visit_id=424242) -> ACCEPTED, id=2  (no such visit)'
#       "bill.visit_id declared UNIQUE? -> [('bill', 'visit_id')]"
#       'OrderItem added to CLOSED visit 2 -> ACCEPTED'
#       'concurrent open shifts ACCEPTED: 3'
#       'close refused / guard on close': 0 files
#       'open work blocking close':       0 files
#
# 3. The corpus sweep still reports the sweep results:
python3 /opt/data/le31_parent_sweep3_2026-12-30.py
#    -> 'B3 day/shift cannot be closed'  -> OWNING FILES: 0
#    -> 'B4 closing the day / period close guard' -> OWNING FILES: 6
#       (585 and 119 are the only owners; neither owns the refusal half)
#    -> 'B5 explicit user action to close' -> OWNING FILES: 97
#       (every hit is about an order or a bill transition, not a period close)
#
# 4. THE NEGATIVE CHECK — the one that matters:
#    git diff --stat  must show NO change to backend/, NO new column,
#    NO new constraint, NO new route, NO new test.
```

⭐ **⭐ **The negative check IS the definition of done for a `defer` slice: ⭐ **the corpus grew by one document and the code did not change at all.**

⭐ **⭐ **AND THE EXTRA CHECK THAT MAKES THIS SLICE DIFFERENT FROM THE OTHER TWO: ⭐ **the LATENCY CHECK.** ⭐ **Before any implementation of this rule, re-run the probe and confirm the defect is still LATENT — i.e. still no shipped code writes a `Bill`, a `Shift` or a `Visit` — ⭐ **and record the result in the implementation ticket. ⭐ **If a bill route has since opened, ⭐ **this slice has become load-bearing and the gate must be re-run, not inherited.**

## Rollback / feature-removal path

⭐ **Trivial and total: delete the paragraph and delete this contract and its HANDOFF.** ⭐ **No data was written, no column was added, no route was created, no constraint was applied.**

⭐ **Nothing in LE31 depends on this document existing.**

## What remains safe if removed

⭐ **Everything.** ⭐ **No operator, no route and no query depends on it.** ⭐ **Removing it does not make the absence of a close guard worse; it makes it undocumented again.**

## Linear status

⭐ **BLOCKED — no issue exists.**

- ⭐ **The Linear MCP **write** endpoint returned **HTTP 400 `invalid_request`** — *"You've exceeded the free issue limit for this workspace. Please upgrade or contact sales@linear.app for a free trial."* ⭐ **The write failed BEFORE any write, so ⭐ **NO issue was created and NO project attachment occurred.**
- ⭐ **The sub-issue was NEVER ATTEMPTED** — ⭐ **an unattempted write is a plan, not an event.**
- ⭐ **The read endpoints were re-verified BEFORE the write attempt**: `list_projects` confirms exactly **3** projects — `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2), `le31 Research` (P-HMM-1) — and ⭐ **`le31 v2 owner-pains` / `le31 v2-AI` DO NOT EXIST**; `list_issue_labels` confirms **`Feature`** exists; `list_issue_statuses` confirms **`Done`** and **`Backlog`** exist. ⭐ **Team key: `HMM`.**
- ⭐ **Per `le31-feature-pipeline/SKILL.md` line 33**, the sub-issue is routed to **`le31 Research` (P-HMM-1)** in the fallback payload **ONLY**, with the **INTENDED** project being **`le31 v1 — Core MVP` (P-HMM-3)** and the **INTENDED** status **`Backlog`**, label **`Feature`**.
- ⭐ **Fallback payload:** `/opt/data/le31-daily-research-2026-12-30.linear-fallback.json` → `issues[3]`.

## Adjacent work (recorded, NOT picked)

⭐ **These were read in full during the pass and deliberately NOT taken. ⭐ **Do not re-pick them; do not re-litigate them.**

| Feature | Owns | Why it is NOT this slice |
|---|---|---|
| **585** | ⭐ **a CLOSED day refusing later writes** | ⭐ **⭐ **THE OPPOSITE SIDE. 585 protects a finished period from later edits; this slice is the guard AT THE MOMENT of closing.** ⭐ **Its own Goal: *"the one thing nobody owns"* about closing a day — ⭐ **but it is the barrier AFTER, not the refusal BEFORE.** |
| **426** | ⭐ **the shift-close TRANSITION** (`build`) | ⭐ **⭐ **THE HARDEST DEPENDENCY. 426 needs this slice's answer. ⭐ **Its own Open Question 5 — *"Does LE31 ever need more than one shift open at once?"* — is never answered.** |
| **436** | ⭐ **the active-visit definition and write guard** | ⭐ **⭐ **THE PREREQUISITE: a refusal that must name what is open needs a definition of "open", and the corpus records that LE31 has none.** |
| **415** | ⭐ **the bill-closes-visit edge** | ⭐ **Whether the bill may be RAISED, not what the close does to the visit.** |
| **454** | ⭐ **a visit closed with order lines and no bill** | ⭐ **The reverse direction.** |
| **474** | ⭐ **the only corpus file that says "open tables"** | ⭐ **A shipped-UI defect, not a close precondition.** |
| **394** | ⭐ **the `ItemStatus` enum has no write site** | ⭐ **One of the three undefined predicates.** |
| **544 / 567 / 568 / 578 / 536 / 609 / 391 / 528** | ⭐ **the shift family** | ⭐ **All recorded, none re-picked.** |
| ⭐ **`fadwa-platform`'s other `v0.18.0` rules** | ⭐ **a single number reader (*«1.500» es 1500*), a reconciliation cut, voiding an empty account, one price in force, payment webhooks with 403, a login brake** | ⭐ **The corpus owns the number-formatting question (465, 481), the empty-account question (feature 37's void rationale) and the payment-webhook question (514).** |
| ⭐ **the artifact's `v0.17.0` *"cortes X/Z por día"* and `v0.15.0` *"cierre de caja estructurado"*** | ⭐ **the day-cut vocabulary of a system with a real accounting period** | ⭐ **Recorded, not picked — ⭐ **LE31 has no books, no fiscal year and no general ledger (feature 505's own Out of scope says so).** |

## Handoff summary

⭐ **This slice records ONE rule and changes NO code.**

> ⭐ **A close is REFUSED while work is open, and the refusal names what is open.**
> ⭐ **The execution is unambiguous: a `Bill` was created for a visit whose `closed_at` is `NULL` and it was ACCEPTED; ⭐ **a `Bill` was created for `visit_id = 424242` — a visit that does not exist — and it was ACCEPTED; ⭐ **and `bill.visit_id` is the schema's ONLY UNIQUE, so a second bill for the same visit is refused while a bill for a non-existent visit is not. ⭐ **The schema constrains the multiplicity of a bill and not the existence of its subject.**

⭐ **⭐ **AND THE REASON TO WRITE IT DOWN NOW IS THE CORPUS'S OWN PATTERN:** ⭐ **every latent defect in this corpus was filed **before** the route that would corrupt it existed — features 436, 454, 415 and 585 are all of that shape. ⭐ **A defect that is latent today is cheap to record and expensive to diagnose.**

⭐ **⭐ **AND THE REASON IT IS `defer` AND NOT `build` IS THE SAME HONESTY:** ⭐ **a refusal that must NAME what is open rests on **three predicates LE31 has never defined** — ⭐ **an open visit (undefined per 436), an unfinished line (a status enum with no write site, per 394), and an open shift (no uniqueness; 3 concurrent open shifts were ACCEPTED by execution). ⭐ **The refusal is the easy half.**

⭐ **If you have been asked to implement this: ⭐ **you have been asked to implement a `defer`. ⭐ **Stop, and say so.**
