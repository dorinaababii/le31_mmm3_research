# HANDOFF — 638-ury-erp-ury-mit-typescript-frappe-erpnext-postgresql-operational-red-flags-delayed-orders-kot-not-started-unclosed-bills-v1-named-operational-exception-surface-vocabulary

> ⭐ **⚠️ THIS SLICE IS A `defer` ARTEFACT. A CODING AGENT MUST NOT IMPLEMENT IT.**
> ⭐ **It authorises NO column, NO route, NO write path, NO migration, NO test.**
> ⭐ **Its entire output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
> ⭐ **If you were sent here to build something, **you were sent to the wrong slice**. Read §"What this slice does NOT authorise" below and stop.

## Frozen identifiers (do not rename)

| Thing | Value |
|---|---|
| **Feature number** | **638** |
| **Slug** | `ury-erp-ury-mit-typescript-frappe-erpnext-postgresql-operational-red-flags-delayed-orders-kot-not-started-unclosed-bills-v1-named-operational-exception-surface-vocabulary` |
| **Feature contract** | `features/638-ury-erp-ury-mit-typescript-frappe-erpnext-postgresql-operational-red-flags-delayed-orders-kot-not-started-unclosed-bills-v1-named-operational-exception-surface-vocabulary.md` |
| **This file** | `specs/638-ury-erp-ury-mit-typescript-frappe-erpnext-postgresql-operational-red-flags-delayed-orders-kot-not-started-unclosed-bills-v1-named-operational-exception-surface-vocabulary-HANDOFF.md` |
| **Bucket** | **v1** — external cross-section reference, **vocabulary only** |
| **Verdict** | **`defer`** |
| **Evidence class** | mechanism **OBSERVED** (high) · operator demand **INFERRED** (low) |
| **Source artifact** | `https://github.com/ury-erp/ury` |
| **Licence** | ⭐ **`AGPL-3.0` — copyleft, INCOMPATIBLE with LE31 v1 §3.2 → ⭐ **VOCABULARY ONLY, NO CODE MAY BE TAKEN.** |
| **In-window by** | `pushed_at` **2026-12-29T19:18:07Z` — ⭐ **IN-WINDOW BY `pushed_at` ONLY** (`created_at` 2023-10-09, nearly three years before the window — ⭐ **not a fresh repository discovery**) |
| **Raw bodies** | `/tmp/le31-daily-2026-12-30/gh/readme/ury-erp__ury.md` · `/tmp/le31-daily-2026-12-30/gh/repo/ury-erp__ury.json` |
| **Report** | `/opt/data/le31-daily-research-2026-12-30.md` |
| **Probe** | `/opt/data/le31_parent_probe_2026-12-30.py` → output `/opt/data/le31_parent_probe_2026-12-30.txt` |
| **Probe venv** | `/opt/data/le31-verify-venv-2026-12-30/bin/python` (`sqlmodel 0.0.59`, `sqlalchemy 2.1.10`) |
| **Corpus sweeps** | `/opt/data/le31_parent_sweep2_2026-12-30.py` · `/opt/data/le31_parent_sweep3_2026-12-30.py` (1,299 files) |

## The one rule this slice records

> ⭐ **A set of NAMED exceptions, each DERIVED from live operational rows rather than stored as a flag.**
> ⭐ **The artifact's own list, verbatim (README lines 92–98):**
> ⭐ **"Delayed orders and preparation time breaches" · "KOT not started after order placement" · "Unclosed bills and prolonged table occupancy" · "Excessive KOT cancellations and modifications" · "Real-time alerts for operational exceptions" · "Dashboard view for quick issue resolution across outlets"**

⭐ **Read as a set of DERIVED QUESTIONS over operational rows, the artifact's list is a specification: ⭐ **is there an order whose elapsed time exceeds a target? is there an order placed but never begun? is there a bill that has not closed? is there a table held past a time? is there an unusual NUMBER of cancellations?**

⭐ **⭐ **THE UNIT IS THE SET, AND EACH MEMBER IS DERIVED.** ⭐ **A stored flag can be wrong the moment the world changes; a derived exception cannot.**

## LE31 feature-gate verdict (recorded)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | ⭐ **FAILS as a build** — the pain is INFERRED, confidence **LOW**. ⭐ **LE31's charter §3.1 names exactly TWO surfaces (waiter web UI, cook Telegram bot); ⭐ **an exceptions surface is neither, so the "owner" in the JTBD has no surface at all.** |
| 2 | Viability | passes for a document |
| 3 | Practicability & confidence | passes — vocabulary only. ⭐ **Rabbit holes named: (a) TWO of the six exceptions have NO SOURCE in LE31's schema; (b) a derived set with no surface to show it on produces a number nobody acts on.** |
| 4 | Conflict | ⭐ **NO HARD CONFLICT.** Scoped against **530** (one line late), **505** (a period's readiness list), **039** (a recap message), **012** (a pre-shift briefing), **397/620** (availability), **553** (a stock threshold), **416** (a derived count), **388** (the table's derived status), **436** (the active visit). |
| 5 | Outcome / appetite / scope | v1 outcome; ⭐ **≤ 1 hour, one document.** |
| 6 | Cost to operational value | passes for a document; ⭐ **no arithmetic is manufactured, and note the honest limit: LE31 cannot yet answer two of the six** |
| 7 | Circuit breaker / reversibility | passes — nothing was written; deleting one paragraph undoes it |
| | **DECISION** | ⭐ **`defer`** |

⭐ **Read the gate verdict before you read anything else. ⭐ **A competitor's feature list is evidence about *possibility*, not evidence of *restaurant need*.**

## What this slice does NOT authorise

⭐ **Write these down so a coding agent cannot mistake this for a build ticket:**

- ⭐ **NO exception table, NO flag column.** No `is_late`, no `is_exception`, no `exception_count`, no `exception_type`.
- ⭐ **NO route, NO dashboard, NO ops board, NO alert channel, NO webhook, NO notification.**
- ⭐ **NO write path.** No change to how a line, a bill or a visit is written.
- ⭐ **NO Telegram command** — ⭐ **and the absence is deliberate: the artifact shows its set on a DASHBOARD, and the cook's queue is not a resolution surface.**
- ⭐ **NO migration, NO alembic change, NO `PROJECT_CHARTER.md` edit, NO new pip dependency.**
- ⭐ **NO test** — ⭐ **a test would assert a behaviour that this feature does not define.**
- ⭐ **NO adoption of the artifact's code.** ⭐ **AGPL-3.0 is copyleft and incompatible with §3.2.**
- ⭐ **NO pre-billing checklist** — ⭐ **a gate before an action is a different mechanism; it is recorded in *Adjacent work*, not taken.**

## Mandatory LE31 skill list (load these first)

1. **`le31-conventions`** — ⭐ **the seven-check gate, the hard invariants, and §"Common Pitfalls" pitfall 2** (*"Treating research novelty as user demand"*). ⭐ **Also read its §"Hard invariants" §State: ⭐ **operational transitions are explicit user actions.**
2. **`le31-daily-research`** — the pass that produced this slice and the report it belongs to.
3. **`le31-feature-pipeline`** — the pipeline that produced this contract and this file.
4. **`le31-v1-feature-pattern`** — the contract shape and the slicing rules.
5. **`le31-research`** — the evidence discipline: observations vs inference, and the null-handling rules.

## Files the slice touches

⭐ **NONE. This is a documentation-only slice.**

```
# This slice adds NO file to the repository.
# It records ONE sentence in LE31's operational boundary documentation.
# It adds no source file, no test file, no migration.
#
# The measurement it cites (already produced by the parent):
#   /opt/data/le31_parent_probe_2026-12-30.py
#   /opt/data/le31_parent_probe_2026-12-30.txt
```

## Endpoints and contracts added

⭐ **NONE. No HTTP endpoint, no bot command, no schema contract.**

⭐ **The rule, written as it should appear in LE31's operational boundary:**

```
# LE31's operational boundary — named exceptions

LE31 has no set of named operational exceptions. Each exception LE31
would need is a question over live rows — an order placed but never begun,
a bill not closed, a table held past a time — and LE31 does not yet derive
any of them.

The unit is the SET, and each member is DERIVED rather than stored. A
stored flag is wrong the moment the world changes; a derived exception
cannot be.

Two of the six exceptions a real system would name have NO SOURCE in
LE31's schema today: prolonged table occupancy (no table has an occupancy
record) and excessive cancellations (there is no cancellation counter).
```

## Telegram interaction

⭐ **NONE.** ⭐ **No command, no callback, no message template.**

⭐ **⭐ **AND THE ABSENCE IS A DESIGN DECISION, NOT AN OMISSION:** ⭐ **the artifact presents its set on a *dashboard* (*"Dashboard view for quick issue resolution across outlets"*), and LE31's charter §3.1 names exactly two surfaces — a waiter web UI and a cook Telegram bot — neither of which is an exceptions surface.** ⭐ **The cook bot's surface is a work queue; ⭐ **putting an exceptions set there would make the cook responsible for a set he cannot act on.**

## Verification protocol (end-to-end acceptance path)

⭐ **There is NO end-to-end acceptance path for this slice, because there is no behaviour.** ⭐ **The acceptance path is a READ-BACK:**

```
# 1. The rule is recorded in LE31's operational boundary documentation.
# 2. The measurement is reproducible:
/opt/data/le31-verify-venv-2026-12-30/bin/python \
    /opt/data/le31_parent_probe_2026-12-30.py
#    -> must reproduce, in substance:
#       'tables whose name suggests a checklist/guard/attestation: []'
#       'columns that could carry a checklist item:
#            [('batch','prepared_at'), ('menu_item','is_prepared')]'
#          (and the note that BOTH are false positives)
#       'checklist|attestation|pre-billing|billing check': 0 files
#       'close refused / guard on close':                   0 files
#       'open work blocking close':                         0 files
#       routers present: ['__init__.py', 'tables.py']
#       bot files:     ['__init__.py', 'cook_bot.py']
#
# 3. The corpus sweep still reports zero owning files:
python3 /opt/data/le31_parent_sweep2_2026-12-30.py
#    -> 'M-C1 KOT/kitchen ticket not started'  -> OWNING FILES: 2 (neither owns this)
#    -> 'M-C3 excessive cancellations'         -> OWNING FILES: 0
#    -> 'M-C4 operational exception surface'   -> OWNING FILES: 9 (none owns this)
python3 /opt/data/le31_parent_sweep3_2026-12-30.py
#    -> 'C1 a set of named operational exceptions' -> OWNING FILES: 0
#    -> 'C5 derived exception count'                -> OWNING FILES: 0
#    -> 'C6 exception is a derived value not a stored flag' -> OWNING FILES: 0
#
# 4. THE NEGATIVE CHECK — the one that matters:
#    git diff --stat  must show NO change to backend/, NO new column,
#    NO new route, NO new test, NO new alert channel.
```

⭐ **⭐ **The negative check IS the definition of done for a `defer` slice: ⭐ **the corpus grew by one document and the code did not change at all.**

## Rollback / feature-removal path

⭐ **Trivial and total: delete the paragraph and delete this contract and its HANDOFF.** ⭐ **No data was written, no column was added, no route was created, no alert channel was opened.**

⭐ **Nothing in LE31 depends on this document existing.**

## What remains safe if removed

⭐ **Everything.** ⭐ **No operator, no route and no query depends on it.** ⭐ **Removing it does not make the absence of exceptions worse; it makes it undocumented again.**

## Linear status

⭐ **BLOCKED — no issue exists.**

- ⭐ **The Linear MCP **write** endpoint returned **HTTP 400 `invalid_request`** — *"You've exceeded the free issue limit for this workspace. Please upgrade or contact sales@linear.app for a free trial."* ⭐ **The write failed BEFORE any write, so ⭐ **NO issue was created and NO project attachment occurred.**
- ⭐ **The sub-issue was NEVER ATTEMPTED** — ⭐ **an unattempted write is a plan, not an event.**
- ⭐ **The read endpoints were re-verified BEFORE the write attempt**: `list_projects` confirms exactly **3** projects — `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2), `le31 Research` (P-HMM-1) — and ⭐ **`le31 v2 owner-pains` / `le31 v2-AI` DO NOT EXIST**; `list_issue_labels` confirms **`Feature`** exists; `list_issue_statuses` confirms **`Done`** and **`Backlog`** exist. ⭐ **Team key: `HMM`.**
- ⭐ **Per `le31-feature-pipeline/SKILL.md` line 33**, the sub-issue is routed to **`le31 Research` (P-HMM-1)** in the fallback payload **ONLY**, with the **INTENDED** project being **`le31 v1 — Core MVP` (P-HMM-3)** and the **INTENDED** status **`Backlog`**, label **`Feature`**.
- ⭐ **Fallback payload:** `/opt/data/le31-daily-research-2026-12-30.linear-fallback.json` → `issues[2]`.

## Adjacent work (recorded, NOT picked)

⭐ **These were read in full during the pass and deliberately NOT taken. ⭐ **Do not re-pick them; do not re-litigate them.**

| Feature | Owns | Why it is NOT this slice |
|---|---|---|
| **530** | ⭐ **ONE line marked late** | ⭐ **A threshold on a single row is not a named set over the floor.** |
| **505** | ⭐ **a list of what needs attention before a PERIOD close** (v2) | ⭐ **505's own Out of scope: *"LE31 has no books, no fiscal year, no tax return, and no general ledger."* ⭐ **Its subject is a PERIOD; this slice's is LIVE SERVICE.** |
| **039** | ⭐ **the owner daily recap (Telegram)** | ⭐ **A message, not a derived set.** |
| **012** | ⭐ **the pre-shift briefing** | ⭐ **BEFORE service, not during it.** |
| **397 / 620** | ⭐ **sold-out state, derived dish availability** | ⭐ **A DISH's availability, not an exception over the floor.** |
| **553** | ⭐ **immutable stock movement with a low-stock threshold** | ⭐ **A threshold on STOCK, not a set of exceptions.** |
| **416** | ⭐ **peak party count from occupancy sessions** | ⭐ **Adjacent — a derived count. Not re-picked.** |
| **388** | ⭐ **the table's derived status** | ⭐ **Relevant because two of the six exceptions are about tables.** |
| **436** | ⭐ **the active-visit definition and write guard** | ⭐ **Relevant because "an unclosed bill" depends on what an open visit is.** |
| ⭐ **`ury-erp/ury`'s other bullets** | ⭐ **POS & Billing, Menu & Recipe (BOM, combos, modifiers), Table Order Management, KDS & KOT routing, Reports & Analytics** | ⭐ **The artifact's twenty-one bullets; ⭐ **the corpus owns or excludes each one already.** |
| ⭐ **the artifact's *Pre-billing checklists* bullet** | ⭐ **a gate before an action** | ⭐ **A DIFFERENT mechanism. Recorded, not taken.** |

## Handoff summary

⭐ **This slice records ONE rule and changes NO code.**

> ⭐ **A set of NAMED exceptions over live service state, each DERIVED rather than stored.**
> ⭐ **The corpus has the individual halves — 530 (one line late), 397/620 (availability), 039 (a recap), 012 (a briefing) — ⭐ **and has never had the WHOLE: six sweep patterns, ZERO owning files, across 1,299 corpus documents.**

⭐ **The reason it is `defer` and not `build` is the honest reason, and it is stated rather than dressed up: ⭐ **URY is a 10-outlet ERPNext deployment and LE31 is ONE small restaurant with TWO surfaces. ⭐ **A derived set of exceptions with nowhere to show it is a report, and LE31 does not need a report it cannot act on.**

⭐ **If you have been asked to implement this: ⭐ **you have been asked to implement a `defer`. ⭐ **Stop, and say so.**
