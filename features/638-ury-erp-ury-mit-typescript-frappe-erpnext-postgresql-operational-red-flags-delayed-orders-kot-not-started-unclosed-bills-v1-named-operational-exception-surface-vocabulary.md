# Feature 638 — `ury-erp-ury-mit-typescript-frappe-erpnext-postgresql-operational-red-flags-delayed-orders-kot-not-started-unclosed-bills-v1-named-operational-exception-surface-vocabulary` (defer)

> **Slug:** `ury-erp-ury-mit-typescript-frappe-erpnext-postgresql-operational-red-flags-delayed-orders-kot-not-started-unclosed-bills-v1-named-operational-exception-surface-vocabulary`  ·  **HANDOFF:** `specs/638-ury-erp-ury-mit-typescript-frappe-erpnext-postgresql-operational-red-flags-delayed-orders-kot-not-started-unclosed-bills-v1-named-operational-exception-surface-vocabulary-HANDOFF.md`
>
> **Pick B of Daily Research 2026-12-30.** ⭐ **THIRD-PARTY mechanism, FIRST-PARTY gap.** ⭐ **The mechanism is read verbatim from the in-window README of `ury-erp/ury`; ⭐ **the LE31-side gap is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-30 by the parent.**
>
> ⭐ **⚠️ THIS IS A `defer` ARTEFACT — A CODING AGENT MUST NOT IMPLEMENT IT.** ⭐ **This contract authorises NO column, NO route, NO write path, NO migration. ⭐ **Its whole output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
>
> ⭐ **⚠️ THE LICENCE MUST NOT BE ROUNDED UP.** ⭐ **`ury-erp/ury` is `AGPL-3.0` — ⭐ **copyleft, incompatible with LE31 v1 §3.2 → ⭐ **VOCABULARY ONLY, NO CODE MAY BE TAKEN.**
>
> ⭐ **AND THIS PICK IS MUCH NARROWER THAN THE ARTIFACT ON PURPOSE.** ⭐ **The artifact's README lists TWENTY-ONE feature bullets across POS, KDS, menu, reports and red flags; ⭐ **the corpus owns most of that ground already (features 386, 400, 447, 494, 530, 585 and more), ⭐ **and the ONE thing the corpus does not own is the *named set of exceptions over live service state*. ⭐ **Only that is taken.**
>
> ⭐ **AND THE ARTIFACT'S OWN *CHECKLIST* BULLET IS DELIBERATELY NOT TAKEN.** ⭐ **`ury-erp/ury` also publishes *"Pre-billing checklists to enforce compliance (e.g., stock check, hygiene checklist)"* — ⭐ **that is a DIFFERENT mechanism (a gate before an action), it belongs to a different pick's family, and ⭐ **it is recorded in *Adjacent work* rather than smuggled in here.**

## Goal

Make **one sentence** true that LE31's storage layer cannot deliver:

> **A set of named exceptions, each DERIVED from live operational rows rather than stored as a flag. LE31 has no such set, and therefore no way to say what is going wrong right now.**

Concretely, four outcomes:

1. ⭐ **The rule is stated as a NAMED SET, in the artifact's own tokens**: ⭐ ***"Delayed orders and preparation time breaches"*, *"KOT not started after order placement"*, *"Unclosed bills and prolonged table occupancy"*, *"Excessive KOT cancellations and modifications"*.** ⭐ **LE31's vocabulary has a single late-marker (feature 530), a sold-out state (features 397/620), a close-readiness list (feature 505) and a daily recap (feature 039) — ⭐ **and no vocabulary for a *set* of *named* exceptions.**
2. ⭐ **The rule is stated as DERIVED, not STORED**: ⭐ **each exception is a question over current rows — *"is there an order that has not started?"* — ⭐ **and not a boolean a writer sets. ⭐ **A stored flag can be wrong the moment the world changes; a derived exception cannot.**
3. ⭐ **The gap is stated with the schema's own words**: ⭐ **ten tables, zero of which could hold an exception, and zero columns across all ten that could carry one.**
4. ⭐ **The rabbit hole is NAMED**: ⭐ **a set of exceptions with nowhere to SHOW them is a report — ⭐ **and LE31's charter §3.1 names exactly two surfaces, a waiter web UI and a cook Telegram bot, neither of which is an exceptions surface. ⭐ **Building the set before the surface exists would produce a number nobody acts on.**

## Scope

**In scope (v1, vocabulary — `defer`):**

- ⭐ **A written statement of the named-exception-set rule**: ⭐ **a set of exceptions over live service state, each derived rather than stored, each named.**
- ⭐ **The measured LE31-side gap**, with the parent's execution output quoted.
- ⭐ **The explicit boundary with each of the six neighbours** — see *Out of scope*.
- ⭐ **A recorded note that the artifact's *other* red-flag bullet — the pre-billing checklist — is a different mechanism and is not part of this slice.**


## Out of scope

- ⭐ **Any schema change.** No exception table, no flag column, no `is_late`, no `is_exception`, no `exception_count`. ⭐ **The columns do not exist and this feature does not add them.**
- ⭐ **One line marked late.** ⭐ **That is feature 530** (kitchen-line wait threshold) — ⭐ **a threshold on ONE line's wait. ⭐ **A named SET over the whole floor is a different subject, and this slice must not re-open 530's threshold.**
- ⭐ **A list of what needs attention before a PERIOD close.** ⭐ **That is feature 505** (close-readiness checkup) — ⭐ **whose own Out of scope says verbatim: *"**No accounting-period concept.** LE31 has no books, no fiscal year, no tax return, and no general ledger."*** ⭐ **505's subject is a period; this slice's subject is live service. ⭐ **Two different states, two different sets.**
- ⭐ **A recap message.** ⭐ **That is feature 039** (owner daily recap, Telegram) — ⭐ **a message, not a derived set.** ⭐ **And feature 012** (pre-shift briefing) — ⭐ **BEFORE service, not during it.**
- ⭐ **A dish's availability.** ⭐ **That is features 397 (sold-out state) and 620 (derived dish availability).**
- ⭐ **Any owner-facing dashboard, exception board, ops board or alert system.** ⭐ **LE31 has no such surface and §3.1 names only two.**
- ⭐ **The pre-billing checklist.** ⭐ **A gate before an action is a different mechanism from a set of exceptions after the fact.**
- ⭐ **Any migration, any alembic change, any change to `PROJECT_CHARTER.md`, any new pip dependency, any notification, webhook or alert channel.**
- ⭐ **Any adoption of the artifact's code.** ⭐ **AGPL-3.0 is copyleft and incompatible with §3.2.**

## Description

### What the source actually says

`ury-erp/ury`'s README, read raw by the parent on 2026-12-30, states the mechanism under a heading, verbatim:

> *"### Operational Red Flags & Alerts"*
> *"**Delayed orders and preparation time breaches**"*
> *"**KOT not started after order placement**"*
> *"**Unclosed bills and prolonged table occupancy**"*
> *"**Excessive KOT cancellations and modifications**"*
> *"**Real-time alerts for operational exceptions**"*
> *"**Dashboard view for quick issue resolution across outlets**"*

⭐ **The artifact's own words for the concept are *exceptions* and *red flags*, and it names SIX of them.** ⭐ **Read the list as a set of DERIVED QUESTIONS over operational rows, and it is a specification:**
- ⭐ *"Delayed orders and preparation time breaches"* → ⭐ **is there an order whose elapsed time exceeds a target?**
- ⭐ *"KOT not started after order placement"* → ⭐ **is there an order that was placed but never begun?**
- ⭐ *"Unclosed bills and prolonged table occupancy"* → ⭐ **is there a bill that has not closed, and is there a table held past a time?**
- ⭐ *"Excessive KOT cancellations and modifications"* → ⭐ **is there an unusual NUMBER of cancellations and modifications?**
- ⭐ *"Real-time alerts for operational exceptions"* → ⭐ **the set is evaluated continuously, not on demand.**
- ⭐ *"Dashboard view for quick issue resolution across outlets"* → ⭐ **the set is shown somewhere, and it is a RESOLUTION surface.**

⭐ **And the artifact states its own limit in the same README**: *"URY is currently in active development, and we are continuously making changes… **Please be aware that until a stable release is reached, backward compatibility is not guaranteed.**"*

### The gap in LE31's own schema, as observed

Parent-run probe (re-runnable: `/opt/data/le31_parent_probe_2026-12-30.py`, venv `/opt/data/le31-verify-venv-2026-12-30/`, `sqlmodel 0.0.59` / `sqlalchemy 2.1.10`, SQLite):

```
-- SCHEMA INVENTORY (by execution) --
tables (10): ['app_user', 'batch', 'bill', 'derived_tip', 'menu_item',
              'order_item', 'shift', 'stock_entry', 'table_', 'visit']
CHECK constraints: 0 | UNIQUE: 1 | TRIGGER: 0

-- PROBE 3 — WHAT COULD CARRY A PRE-BILLING CHECKLIST / an exception? --
  tables whose name suggests a checklist/guard/attestation:
      []
  columns that could carry a checklist item:
      [('batch', 'prepared_at'), ('menu_item', 'is_prepared')]
  -> BOTH ARE FALSE POSITIVES:
     'prepared_at' matches only the substring 'pre'; 'is_prepared' is a
     boolean about whether a dish is made from a prepared batch.
  Bill columns: ['id', 'visit_id', 'subtotal_items', 'subtotal_tax',
                 'total_due', 'total_paid', 'payment_method', 'paid_at',
                 'closed_by']
  -> the bill has NO per-bill checklist, no 'ready to bill' flag, no operator column
  -> Bill.closed_by is an int FK to app_user.id
  -> so the bill records WHO closed it, but nothing about WHAT was checked.
```

⭐ **THE SHIPPED-CODE SWEEP OVER `backend/`** (9 Python files, **489 lines**):

```
  'checklist|attestation|pre-billing|billing check': 0 files
  'close refused / guard on close':                   0 files
  'open work blocking close':                         0 files
  routers present: ['__init__.py', 'tables.py']
  bot files:     ['__init__.py', 'cook_bot.py']
```

⭐ **There is no exception surface, no exception derivation, no exception count, and no place an exception could be stored.**

### The corpus sweep that establishes this is net-new

Parent-run over **all 1,299 files** in `features/` + `specs/` of the **live** clone:

| Pattern | Owning files |
|---|---|
| `operational (?:exceptions?\|red flags?)\|exceptions? (?:list\|surface\|dashboard)` | **0** |
| `kot not started\|ticket not started\|never started\|not started after` | **0** |
| `count of .{0,30}(?:exception\|breach\|late\|delay)` | **0** |
| `exception\w*.{0,40}derived\|derived.{0,30}exception` | **0** |
| `excessive cancellations\|excessive modifications\|too many cancellations` | **0** |
| `operational dashboard\|dashboard.{0,30}(?:live\|real.?time)` | 4 — ⭐ **none of them a derived exception set** |
| `kitchen analytics\|station analytics\|prep analytics` | **0** |

### The nearest owners, and why none of them is this

- ⭐ **Feature 530** — kitchen-line wait threshold. ⭐ **It owns ONE line being marked late.** ⭐ **A threshold on a single row is not a named set over a floor.**
- ⭐ **Feature 505** — close-readiness checkup. ⭐ **It owns a list of what needs attention before a PERIOD is finalised**, and it is a **v2** artifact whose own Out of scope says LE31 *"has no books, no fiscal year, no tax return, and no general ledger"*. ⭐ **Its subject is a period; this one's is live service.**
- ⭐ **Feature 039** — owner daily recap (Telegram). ⭐ **It owns a message about a day.**
- ⭐ **Feature 012** — pre-shift briefing. ⭐ **It owns a briefing BEFORE service.**
- ⭐ **Features 397 / 620** — sold-out state and derived dish availability. ⭐ **They own a DISH's availability, not an exception over the floor.**
- ⭐ **Feature 553** — immutable stock movement with a low-stock threshold. ⭐ **It owns a threshold on STOCK, not a set of exceptions.**
- ⭐ **Feature 416** — peak party count from occupancy sessions. ⭐ **It owns a COUNT derived from a vision system; ⭐ **adjacent (a derived count) and deliberately not re-picked.**

## Data model

⭐ **NO DATA MODEL CHANGE. This feature adds no table, no column, no constraint and no index.**

For the record, the **measured** state of the schema that a derived exception set would eventually read:

```
order_item:  id, visit_id, menu_item_id, qty, unit_price, course, status,
             notes, fired_at, ready_at, served_at
             ^^ status and the three kitchen timestamps are the ONLY
                per-line state a 'late' or 'not started' question could read
visit:       id, table_id, server_id, opened_at, closed_at, party_size,
             adults, children
             ^^ opened_at/closed_at are the only per-visit span
bill:        id, visit_id, subtotal_items, subtotal_tax, total_due,
             total_paid, payment_method, paid_at, closed_by
             ^^ paid_at/closed_by are the only per-bill state
table_:      id, label, section, seats, x, y
             ^^ NO status column — feature 388 records that a table's
                status is DERIVED from the latest open visit
```

⭐ **Note the shape of that census: ⭐ **every one of the six candidate exceptions would have to be computed from timestamps and enums — ⭐ **which is exactly why the rule is "derive, don't store", and exactly why a stored flag would be wrong the moment the world changes.**

⭐ **And note what is MISSING for two of the six: ⭐ **there is no `table` occupancy column and no cancellation counter, so *"prolonged table occupancy"* and *"excessive cancellations"* would need a *source* LE31 does not have today — ⭐ **that is part of why this slice is `defer` and not `build`.**

## Implementation steps

⭐ **THIS IS A `defer` ARTEFACT. THE IMPLEMENTATION IS ONE DOCUMENT AND NOTHING ELSE.**

1. ⭐ **Write the sentence into LE31's operational-boundary documentation**: ⭐ **"LE31 has no set of named operational exceptions. Each exception LE31 would need is a question over live rows — an order not begun, a bill not closed, a table held too long — and LE31 does not yet derive any of them."**
2. ⭐ **Record the corpus-uniqueness result** so the next pass does not re-derive it: the seven patterns and their zero counts.
3. ⭐ **Record the execution measurement** quoted above.
4. ⭐ **Record the boundary** with 530 / 505 / 039 / 012 / 397 / 620 / 553 / 416.
5. ⭐ **Record the two exceptions whose SOURCE LE31 lacks** — prolonged occupancy and excessive cancellations — ⭐ **so a future pass knows a derivation for them would first need a source.**

⭐ **Explicitly NOT part of this slice:** any code, any test, any route, any migration, any `PROJECT_CHARTER.md` edit, any alert channel.

## Telegram interaction

⭐ **NONE. This feature adds no Telegram command, no callback and no message template.** ⭐ **And the absence is deliberate, not an oversight: ⭐ **the artifact's own set is presented on a *dashboard* (its sixth bullet), and LE31 has no dashboard surface at all.**

⭐ **⭐ **THE COOK BOT IS EXPLICITLY NOT THE PLACE FOR IT, and the corpus already records why:** ⭐ **the cook Telegram bot's surface is a work queue; ⭐ **an exceptions set is an owner's resolution surface, and putting it in the cook's queue would make the cook responsible for a set he cannot act on.**

## Dependencies

⭐ **Read these before touching anything in this area** (all filed, none merged into this contract):

- ⭐ **Feature 530** — one line marked late. ⭐ **The nearest subject.**
- ⭐ **Feature 505** — a readiness list before a period close. ⭐ **The nearest *shape* (a list of what needs attention) — and a v2 artifact.**
- ⭐ **Features 039 / 012** — the daily recap and the pre-shift briefing. ⭐ **The nearest *surfaces*.**
- ⭐ **Features 397 / 620** — sold-out and derived dish availability. ⭐ **The nearest *derived-state* work.**
- ⭐ **Feature 553** — a threshold on stock. ⭐ **The nearest *threshold*.**
- ⭐ **Feature 388** — the table's derived status. ⭐ **Relevant because two of the six exceptions are about tables.**
- ⭐ **Feature 436** — the active-visit definition and write guard. ⭐ **Relevant because "an unclosed bill" depends on what an open visit is.**

⭐ **No dependency blocks this document.**

## Open questions

⭐ **Recorded, not decided. This contract does not answer any of them.**

1. ⭐ **Does LE31 ever have a third surface?** ⭐ **§3.1 names two: a waiter web UI and a cook Telegram bot. ⭐ **An exceptions surface is neither, and LE31's charter is a charter-level decision, not a feature-level one.**
2. ⭐ **If it does, who resolves an exception — the waiter, the cook, or the owner?** ⭐ **The artifact's sixth bullet says *"quick issue resolution across outlets"*, which is an OWNER activity. ⭐ **LE31's owner surface today is the Telegram link (feature 029).**
3. ⭐ **Which of the six exceptions can LE31 even answer today?** ⭐ **Two of them — prolonged occupancy and excessive cancellations — ⭐ **have NO source in LE31's schema, because a table has no occupancy record and there is no cancellation counter.**
4. ⭐ **Is a "set" of exceptions a list, a count, or a per-row marker?** ⭐ **The artifact implies all three (a dashboard, real-time alerts, and a resolution view). ⭐ **The corpus's own answer to the count question is the one feature 530 already wrote.**

## Why this matters

⭐ **Because a restaurant's problem is rarely a single loud event; it is six quiet ones.**

The artifact's six bullets are, read together, a **complete picture of a service that is going wrong in ways the staff can each see locally and nobody can see together.** ⭐ **A cook sees a ticket that has not moved. A waiter sees a table that has been occupied too long. The owner sees a bill that was never closed and a cancellation count that is climbing. ⭐ **None of those is visible to the other person, and the sum of them is the thing that actually costs money.**

⭐ **LE31's corpus has already built the individual halves and never built the set:** ⭐ **530 (one line late), 397/620 (availability), 039 (a recap), 012 (a briefing). ⭐ **What the corpus has never done is put them in one place with one name, and that is what this feature records — ⭐ **the observation that the *set* is the unit, and each member is derived.**

⭐ **And the corpus's own rule applies with full force here: ⭐ **a competitor's feature list is evidence about *possibility*, not evidence of *restaurant need*.** ⭐ **URY is a 10-outlet ERPNext deployment; ⭐ **LE31 is ONE small restaurant with two surfaces. ⭐ **That gap in scale is precisely why this is a `defer` and not a `build`, and the contract says so rather than dressing the difference up.**

⭐ **The reason to write it down now is that ⭐ **the corpus has the halves and has never named the whole — ⭐ **six sweep patterns, zero owning files, across 1,299 corpus documents — ⭐ **and naming it costs one paragraph.**

## Evidence

- **Mechanism — OBSERVED, confidence high.** Read verbatim from `ury-erp/ury` README, the *"Operational Red Flags & Alerts"* section (lines 92–98). ⭐ **Repository metadata from a direct `GET /repos/` GET: `license.spdx_id = AGPL-3.0` (copyleft → vocabulary only), ★451, ⑂278, `language = TypeScript`, `size = 18,797` KB, `default_branch = version-2`, `open_issues_count = 84`, created `2023-10-09T05:01:31Z`, pushed `2026-12-29T19:18:07Z` — ⭐ **IN-WINDOW BY `pushed_at` ONLY** (created nearly three years before the window opened — ⭐ **this is not a fresh discovery of the repository, though the README section read is).** ⭐ **Raw body: `/tmp/le31-daily-2026-12-30/gh/readme/ury-erp__ury.md` and `gh/repo/ury-erp__ury.json`.**
- ⭐ **The artifact's own stability caveat, recorded**: *"URY is currently in active development… until a stable release is reached, backward compatibility is not guaranteed."*
- **LE31-side gap — OBSERVED by execution, confidence high.** ⭐ **Parent-run probe `/opt/data/le31_parent_probe_2026-12-30.py`, output at `/opt/data/le31_parent_probe_2026-12-30.txt`.** ⭐ **NOT Postgres — SQLite only.**
- **Corpus uniqueness — OBSERVED, confidence high.** ⭐ **Parent sweeps `/opt/data/le31_parent_sweep2_2026-12-30.py` and `/opt/data/le31_parent_sweep3_2026-12-30.py` over **1,299** files.**
- **Demand — INFERRED, confidence LOW.** ⭐ **No operator has asked for an exceptions surface. ⭐ **LE31's charter names two surfaces and this is not one of them.**

## Gate — the seven-check verdicts

| # | Check | Verdict |
|---|---|---|
| 1 | **Raison d'être / JTBD** | ⭐ **FAILS as a build.** *"When service is going wrong in six small ways, the owner wants to see them together, but struggles because each person sees only their own, so that the whole shift can be corrected."* ⭐ **The pain is INFERRED, confidence LOW** — ⭐ **the JTBD's "owner" has no surface in LE31 at all, so the clause that would make it a build is a THIRD SURFACE existing, which is a charter decision.** |
| 2 | **Viability** | ⭐ **Passes for a document.** ⭐ **A non-technical owner reads "a set of named things that are wrong right now" and understands it. ⭐ **No recurring administration is introduced by a vocabulary.** |
| 3 | **Practicability & confidence** | ⭐ **Passes.** ⭐ **Vocabulary only; no data, permission, integration or infrastructure required.** ⭐ **Rabbit holes NAMED: ⭐ **(a) two of the six exceptions have NO SOURCE in LE31's schema; ⭐ **(b) a derived set with no surface to show it on produces a number nobody acts on.** |
| 4 | **Conflict** | ⭐ **NO HARD CONFLICT.** ⭐ **Six neighbours, each scoped out and each read: 530 (one line), 505 (a period's readiness list), 039 (a recap message), 012 (a pre-shift briefing), 397/620 (availability), 553 (a stock threshold), 416 (a derived count).** ⭐ **⭐ **A REAL TENSION with 505 is recorded** — ⭐ **both are "lists of what needs attention" and the corpus's own rule in 505 says the same words can mean two different subjects — ⭐ **resolved by scoping: 505's subject is a PERIOD, this slice's subject is LIVE SERVICE.** |
| 5 | **Outcome, appetite, scope** | ⭐ **Serves a v1 outcome** (the operational boundary). ⭐ **Maximum time worth spending: 1 hour, one document.** ⭐ **Scope is fixed at that; if it grew into a dashboard, the scope would be cut instead.** |
| 6 | **Cost to operational value** | ⭐ **Passes for a document.** ⭐ **Cost: one paragraph and one measurement. ⭐ **Value: names a unit the corpus has the halves of but never the whole of.** ⭐ **No arithmetic is manufactured — ⭐ **and note the honest limit: LE31 cannot yet answer two of the six.** |
| 7 | **Circuit breaker & reversibility** | ⭐ **Passes.** ⭐ **Stop evidence: LE31 grows a third, owner-facing surface. ⭐ **Review point: that moment — ⭐ **and if the surface never comes, the rule is simply never needed.** ⭐ **Disable/delete path: delete one paragraph. ⭐ **Migration/rollback cost: zero.** ⭐ **What remains safe if removed: everything, because nothing was written.** |
| | **DECISION** | ⭐ **`defer`** |

## Adjacent work (recorded, NOT picked)

- ⭐ **Feature 530** — one line marked late. ⭐ **Not re-picked.**
- ⭐ **Feature 505** — a readiness list before a period close (v2). ⭐ **Not re-picked.**
- ⭐ **Features 039 / 012** — the daily recap and the pre-shift briefing. ⭐ **Not re-picked.**
- ⭐ **Features 397 / 620** — sold-out state and derived dish availability. ⭐ **Not re-picked.**
- ⭐ **Feature 553** — immutable stock movement with a low-stock threshold. ⭐ **Not re-picked.**
- ⭐ **Feature 416** — peak party count from occupancy sessions. ⭐ **Adjacent (a derived count). Not re-picked.**
- ⭐ **`ury-erp/ury`'s OTHER feature bullets** — POS & Billing (role-based access, pre-billing checklists, shift opening/closing), Menu & Recipe Management (BOM, combos, modifiers), Table Order Management, KDS & KOT routing, Reports & Analytics. ⭐ **These are the artifact's twenty-one bullets, and the corpus owns or excludes each one already. ⭐ **Only the named-exception set is un-owned.**
- ⭐ **The artifact's *Pre-billing checklists* bullet** — ⭐ **a DIFFERENT mechanism (a gate before an action) from a set of exceptions after the fact, and ⭐ **it is recorded here rather than taken.**
