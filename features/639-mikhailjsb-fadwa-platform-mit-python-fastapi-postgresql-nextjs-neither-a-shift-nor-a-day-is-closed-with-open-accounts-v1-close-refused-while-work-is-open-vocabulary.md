# Feature 639 — `mikhailjsb-fadwa-platform-mit-python-fastapi-postgresql-nextjs-neither-a-shift-nor-a-day-is-closed-with-open-accounts-v1-close-refused-while-work-is-open-vocabulary` (defer)

> **Slug:** `mikhailjsb-fadwa-platform-mit-python-fastapi-postgresql-nextjs-neither-a-shift-nor-a-day-is-closed-with-open-accounts-v1-close-refused-while-work-is-open-vocabulary`  ·  **HANDOFF:** `specs/639-mikhailjsb-fadwa-platform-mit-python-fastapi-postgresql-nextjs-neither-a-shift-nor-a-day-is-closed-with-open-accounts-v1-close-refused-while-work-is-open-vocabulary-HANDOFF.md`
>
> **Pick C of Daily Research 2026-12-30.** ⭐ **THIRD-PARTY mechanism, FIRST-PARTY gap.** ⭐ **The mechanism is read verbatim from the in-window README of `mikhailjsb/fadwa-platform`; ⭐ **the LE31-side gap is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-30 by the parent.**
>
> ⭐ **⚠️ THIS IS A `defer` ARTEFACT — A CODING AGENT MUST NOT IMPLEMENT IT.** ⭐ **This contract authorises NO column, NO route, NO write path, NO migration. ⭐ **Its whole output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
>
> ⭐ **⚠️ THE LICENCE MUST NOT BE ROUNDED UP.** ⭐ **`mikhailjsb/fadwa-platform` returns NO `license` object — the GitHub API gives `license.spdx_id = None` — ⭐ **so it is NOASSERTION, and per the corpus's own `github-spdx-case-sensitive-license-filter` rule an absent SPDX id is NOT a permissive licence.** ⭐ **The repository is ON-STACK (FastAPI + PostgreSQL 16 + Next.js 16) and that is a temptation, not a permission: ⭐ **no code may be taken from it.** ⭐ **It is a 2-star, 51-open-issue, pre-release project (its README badges it `v0.18.0 pre-release`) for ONE café, and LE31 is a different product with a different charter.**
>
> ⭐ **AND THIS PICK IS MUCH NARROWER THAN THE ARTIFACT ON PURPOSE.** ⭐ **The artifact's `v0.18.0` line lists NINE changes — number/money formatting, a single number reader (*«1.500» es 1500*), a reconciliation cut, unique table names, voiding an empty account, discarded thawing that decrements stock, one price in force, payment webhooks with 403, and ⭐ **the close guard**. ⭐ **The corpus owns or excludes each of the others already; ⭐ **only the close guard is un-owned, and only that is taken.**

## Goal

Make **one sentence** true that LE31's storage layer cannot deliver:

> **A close is REFUSED while work is still open, and the refusal NAMES what is open. LE31's schema lets a bill be raised for a visit that is still open, and a visit that has been paid for, so the refusal has nothing to refuse on.**

Concretely, four outcomes:

1. ⭐ **The rule is stated as a REFUSAL, in the artifact's own words**: ⭐ ***"#384 primer corte: no se cierra turno ni día con cuentas abiertas"*** — ⭐ **neither a shift nor a day is closed with open accounts.** ⭐ **LE31's vocabulary has a *refusal* taxonomy (features 438, 522 → 409; feature 533 → 423; feature 439 → 422) and ⭐ **it has no name for *the period is not over*.**
2. ⭐ **The rule is stated as a REFUSAL THAT NAMES**, not a refusal that merely fails: ⭐ **"with open accounts" implies the refusal says WHICH accounts. ⭐ **A refusal that returns only *"not allowed"* teaches the operator nothing and is indistinguishable from a permissions error.**
3. ⭐ **The gap is stated with the schema's own words**: ⭐ **a bill for an open visit was ACCEPTED, and the visit's `closed_at` stayed `None` — ⭐ **so LE31's money and LE31's service state are not connected by anything.**
4. ⭐ **The rabbit hole is NAMED**: ⭐ **this rule needs a *definition of what is open*, and ⭐ **the corpus already records that LE31 has no such definition** — ⭐ **feature 436's *active visit* is undefined, and feature 426's own Open Question 5 (*"Does LE31 ever need more than one shift open at once?"*) is never answered. ⭐ **A refusal that must name what is open cannot be built on an undefined "open".**

## Scope

**In scope (v1, vocabulary — `defer`):**

- ⭐ **A written statement of the close-refusal rule**: ⭐ **a close is refused while work is open, and the refusal names the open work.**
- ⭐ **The measured LE31-side gap**, with the parent's execution output quoted.
- ⭐ **The explicit boundary with each of the five neighbours** — see *Out of scope*.
- ⭐ **A recorded note that the artifact's *void an empty account* and *one price in force* rules are different mechanisms and are not part of this slice.**


## Out of scope

- ⭐ **Any schema change.** No `closed_at` guard, no `open_count`, no `blocking_reason` column, no constraint, no trigger. ⭐ **The columns do not exist and this feature does not add them.**
- ⭐ **A day that is CLOSED refusing later writes.** ⭐ **That is feature 585** (closed-day write barrier) — ⭐ **and it is the OPPOSITE side of this rule. ⭐ **585 protects a finished period; this slice is the guard at the moment of closing.** ⭐ **The corpus's own sweep for `cannot be closed|must not be closed|may not be closed` returns **0 owning files**, so the *refusal* half is un-owned while the *barrier* half is 585's.**
- ⭐ **The shift-close transition itself.** ⭐ **That is feature 426** (shift-close lifecycle, `build`) — ⭐ **its Goal says verbatim: *"This feature is that separate change. It is the exact complement of feature 391: 391 makes the data capable of supporting the endpoint; this feature builds the endpoint that uses it."* ⭐ **426 owns the TRANSITION. This slice owns the PRECONDITION that refuses it — ⭐ **and the two must land in that order for 426 to be satisfiable.**
- ⭐ **The bill↔visit pairing.** ⭐ **That is feature 415** (bill closes visit). ⭐ **This slice is about whether the close may happen AT ALL, not about what the close does to the visit.**
- ⭐ **Whether a line may be added to a closed visit.** ⭐ **That is feature 436** (active-visit definition and write guard).**
- ⭐ **A visit closed with order lines and no bill.** ⭐ **That is feature 454** — ⭐ **the reverse direction.**
- ⭐ **Whether LE31 needs a shift close at all.** ⭐ **The charter names `POST /api/shifts/{id}/close` as P1; ⭐ **426 builds it. This feature does not.**
- ⭐ **Any migration, any alembic change, any change to `PROJECT_CHARTER.md`, any new pip dependency.**
- ⭐ **Any adoption of the artifact's code, its schema, its migrations or its OpenAPI.** ⭐ **The artifact records its own migrations are reversible and that *"`0178` borra datos; ninguna se aplica en producción sin orden"* — ⭐ **LE31's §3.2 v1 policy is `init_db()`, and none of this is copied.**

## Description

### What the source actually says

`mikhailjsb/fadwa-platform`'s README, read raw by the parent on 2026-12-30, states the rule inside its `v0.18.0` changelog line, verbatim:

> *"**Novedades de `v0.18.0`:** **formato y moneda configurables** y un solo lector de números («1.500» es 1500), **concilio de revisión** (corte Z que cuadra, crédito que no se cobra en caja, CSV sin inyección de fórmulas, `.xlsx` acotado), **salón** con mesas de nombre único y «Agregar» en orden, **anular cuenta vacía**, descongelación descartada que baja stock, un solo precio vigente, webhooks de pasarela con 403 y freno de logins, y **#384 primer corte: no se cierra turno ni día con cuentas abiertas**."*

⭐ **Read in order, the rule is: *"neither a shift nor a day is closed with open accounts"* — ⭐ **and it is an **OWNER-LEVEL ACTION** that the system REFUSES, not a cron job and not a timeout.** ⭐ **The same line records the adjacent rules the corpus already owns or excludes: *"anular cuenta vacía"* (void an empty account) and *"un solo precio vigente"* (one price in force).**

⭐ **The artifact's own governance line, read with it, verbatim:** *"**Gobernanza SDD v1.1:** todos los RF implementables están en `TESTED` y los 6 RF externos… en `TESTED en simulación`… ⭐ **Ningún requisito pasa a `ACCEPTED` hasta la firma del Acta v1.1 de Gerencia**"* — ⭐ **i.e. even this artifact distinguishes a tested requirement from an accepted one, and only a management signature accepts one.**

### The gap in LE31's own schema, as observed

Parent-run probe (re-runnable: `/opt/data/le31_parent_probe_2026-12-30.py`, venv `/opt/data/le31-verify-venv-2026-12-30/`, `sqlmodel 0.0.59` / `sqlalchemy 2.1.10`, SQLite):

```
-- PROBE 2 — WHAT DOES THE SCHEMA ENFORCE ABOUT OPEN WORK? --
-- 2a. Can a bill exist for a visit that is still open / has open lines? --
  bill 1 created while visit 1 is OPEN (closed_at is NULL) -> ACCEPTED
  bill.paid_at was set at insert time: 2026-12-30 06:42:43.196232
  visit.closed_at after a PAID bill exists: None
  -> NOTHING in the schema ties a paid bill to a closed visit.

-- 2b. Can a bill be created for a visit that DOES NOT EXIST? --
  Bill(visit_id=424242) -> ACCEPTED, id=2  (no such visit)
  bill.visit_id declared UNIQUE? -> [('bill', 'visit_id')]
  -> bill.visit_id IS unique, so a second bill for the SAME visit is refused,
     but a bill for a NON-EXISTENT visit is not.

-- 2c. Can an order line be added to a visit that is already closed? --
  OrderItem added to CLOSED visit 2 -> ACCEPTED, id=2
  visit.closed_at=2026-12-30 06:42:43.196236 and the line was written afterwards
  -> no 'active visit' constraint; the corpus calls this feature 436's subject.

-- 2d. How many concurrent OPEN shifts does the schema allow? --
  concurrent open shifts ACCEPTED: 3
  shift columns: ['id', 'opened_at', 'closed_at', 'opening_float',
                  'counted_cash', 'variance', 'by_user_id']
  -> shift has NO 'closed_by'/'closed_reason' and no open-shift uniqueness.
```

⭐ **THE SHIPPED-CODE SWEEP OVER `backend/`** (9 Python files, **489 lines**):

```
  'close refused / guard on close': 0 files
  'open work blocking close':       0 files
  'checklist|attestation|pre-?billing|billing.?check': 0 files
  routers present: ['__init__.py', 'tables.py']
  bot files:     ['__init__.py', 'cook_bot.py']
```

⭐ **⭐ **AND THE DEFECT IS LATENT, NOT CORRUPTING — the corpus's own discipline requires saying so:** ⭐ **no shipped code writes a `Bill`, a `Shift` or a `Visit` today. ⭐ **The only router is `routers/tables.py` with `GET /api/tables/` and `POST /api/tables/{table_id}/seat`; ⭐ **the only bot commands are `start_today` and `help`. ⭐ **So no operator can corrupt anything today — ⭐ **the day a bill route opens, the absence of this guard becomes load-bearing, and ⭐ **that is the condition under which the corpus has repeatedly said a latent defect must be written down before it becomes an incident.**

### The corpus sweep that establishes this is net-new

Parent-run over **all 1,299 files** in `features/` + `specs/` of the **live** clone:

| Pattern | Owning files |
|---|---|
| `cannot be closed\|must not be closed\|may not be closed` | **0** |
| `operational (?:exceptions?\|red flags?)` | **0** |
| `close the day\|day clos\w+\|closing the day` | 6 — ⭐ **only 585 and 119 are owners** |
| `still open\|remaining work\|outstanding work\|work (?:is )?open` | 43 — ⭐ **none is a close precondition** |
| `open accounts\|outstanding bills\|open bills\|open tables\|open checks` | **1** — ⭐ **feature 474, a neighbour, not an owner** |

### The nearest owners, and why none of them is this

- ⭐ **Feature 585** (closed-day write barrier, `defer`) — ⭐ **it owns a day that has been CLOSED refusing later writes.** ⭐ **Its own Goal says verbatim: *"**A whole *day* — not an object, not a column — being closed and refusing later writes is the one thing nobody owns.**"* ⭐ **⭐ **That sentence is about the OTHER SIDE of the rule.** ⭐ **585 protects a finished period from later edits; this slice is the guard that refuses to FINISH a period while work is open. ⭐ **A day-lock and a close-refusal are two halves of a period's lifecycle and neither is the other.**
- ⭐ **Feature 426** (shift-close lifecycle, `build`) — ⭐ **it owns the close TRANSITION.** ⭐ **Its Goal says verbatim: *"The gap is not 'an endpoint is missing'. It is that the `Shift` table, as it stands, **cannot represent a closed shift in any trustworthy way**"* — ⭐ **and its own Open Question 5 asks *"Does LE31 ever need more than one shift open at once?"* and never answers it. ⭐ **426 is the operation; this is the precondition it needs.**
- ⭐ **Feature 436** (active-visit definition and write guard) — ⭐ **owns whether a LINE may be written to a closed visit.** ⭐ **This slice owns whether a CLOSE may happen while work is open.** ⭐ **Two directions, and the corpus's own pattern is that they must be separate features.**
- ⭐ **Feature 415** (bill closes visit) — ⭐ **owns the pairing of a paid bill with a closed visit.** ⭐ **This slice is about whether the bill may be RAISED at all.**
- ⭐ **Feature 454** (a visit closed with order lines and no bill) — ⭐ **owns the reverse direction.**
- ⭐ **Feature 474** — ⭐ **the only corpus file that says "open tables".** ⭐ **Its subject is the shipped waiter screen holding ONE visit for the whole restaurant — ⭐ **a UI defect, not a close precondition.**
- ⭐ **Feature 474's neighbours and the remaining shift family** — 544 (the shift's span), 567/568/578 (shift instants), 536/609 (shift money), 391 (shift variance), 528 (variance reason) — ⭐ **all recorded, none re-picked.**

## Data model

⭐ **NO DATA MODEL CHANGE. This feature adds no table, no column, no constraint, no trigger and no index.**

For the record, the **measured** state of the schema a close-refusal would have to read:

```
visit:  id, table_id, server_id, opened_at, closed_at, party_size,
        adults, children
        ^^ 'open' would mean closed_at IS NULL -- but LE31 HAS NO
           DEFINITION OF AN OPEN VISIT (feature 436's subject), and
           the shipped code has no such query
order_item: id, visit_id, menu_item_id, qty, unit_price, course,
            status, notes, fired_at, ready_at, served_at
            ^^ 'unfinished work' would mean a status != served/cancelled
               -- and status IS a 5-value enum (new, preparing, ready,
                  served, cancelled) with NO write site today
               (feature 394 records the enum has no write site)
bill:   id, visit_id, subtotal_items, subtotal_tax, total_due, total_paid,
        payment_method, paid_at, closed_by
        ^^ the UNIQUE on visit_id is a DATA constraint, not an
           authorisation mechanism
shift:  id, opened_at, closed_at, opening_float, counted_cash, variance,
        by_user_id
        ^^ NO closed_by, NO closed_reason, and no uniqueness on
           'one open shift' -- the probe ACCEPTED 3 concurrent open shifts
```

⭐ **⭐ **THE STRUCTURAL POINT, which is the reason this is `defer` and not `build`:** ⭐ **a refusal that must NAME what is open requires a *definition* of "open" for each of at least three subjects — ⭐ **an open visit (undefined per 436), an unfinished order line (a status enum with no write site, per 394), and an open shift (no uniqueness, proven by execution). ⭐ **Three undefined predicates; ⭐ **the refusal is the easy half.**

## Implementation steps

⭐ **THIS IS A `defer` ARTEFACT. THE IMPLEMENTATION IS ONE DOCUMENT AND NOTHING ELSE.**

1. ⭐ **Write the sentence into LE31's lifecycle boundary documentation**: ⭐ **"A close is refused while work is open, and the refusal names the open work. LE31's schema permits a bill against an open visit and a bill against a visit that does not exist, so today there is nothing to refuse on — ⭐ **and LE31 has no definition of 'open' for a visit, an order line or a shift.**"**
2. ⭐ **Record the corpus-uniqueness result** so the next pass does not re-derive it: the five patterns and their counts, including the `open accounts` → 1 hit and who it is.
3. ⭐ **Record the execution measurement** quoted above.
4. ⭐ **Record the boundary** with 585 / 426 / 436 / 415 / 454 / 474.
5. ⭐ **Record the three undefined predicates** as the thing that must be settled before any implementation.
6. ⭐ **Record that the defect is LATENT** — no shipped code writes a bill, a shift or a visit — ⭐ **so a reader does not mistake this for an active incident.**

⭐ **Explicitly NOT part of this slice:** any code, any test, any route, any migration, any `PROJECT_CHARTER.md` edit.

## Telegram interaction

⭐ **NONE. This feature adds no Telegram command, no callback and no message template.** ⭐ **The cook Telegram bot's surface is unchanged by this contract.**

⭐ **And the reason is the corpus's own invariant, not an oversight: ⭐ **§3.4 and `le31-conventions` §State say operational transitions are **explicit user actions** and that LE31 must not *"silently send, serve, close, or reconcile an order"*. ⭐ **A close-refusal is a refusal of an explicit action, and it belongs at the surface where that action is taken — ⭐ **not at the cook's queue, which is a different surface with a different actor.**

## Dependencies

⭐ **Read these before touching anything in this area** (all filed, none merged into this contract):

- ⭐ **Feature 426** — the shift-close lifecycle. ⭐ **`build`. ⭐ **THE HARDEST DEPENDENCY: 426 needs this slice's answer to be satisfiable, and 426's Open Question 5 is unanswered.**
- ⭐ **Feature 585** — the closed-day write barrier. ⭐ **The opposite side of the same lifecycle.**
- ⭐ **Feature 436** — the active-visit definition and write guard. ⭐ **⭐ **THE PREREQUISITE: a refusal that must name what is open needs a definition of "open", and the corpus records that LE31 has none.**
- ⭐ **Feature 415** — the bill-closes-visit edge.**
- ⭐ **Feature 454** — a visit closed with order lines and no bill.**
- ⭐ **Features 394 / 436** — the `ItemStatus` enum's missing write site, and the active visit.**
- ⭐ **Features 544 / 567 / 568 / 578 / 536 / 609 / 391 / 528** — the shift family. ⭐ **All recorded, none re-picked.**

⭐ **No dependency blocks this document.**

## Open questions

⭐ **Recorded, not decided. This contract does not answer any of them.**

1. ⭐ **What is "open"?** ⭐ **Three candidates, three different answers: an open visit (`closed_at IS NULL`), an unfinished line (a `status` not in `served`/`cancelled`), an unpaid bill. ⭐ **⭐ **The corpus already records that LE31 has no definition of an active visit (feature 436) — ⭐ **and this slice cannot answer it either, because the answer belongs to 436.**
2. ⭐ **Is the refusal a `409` or a `422`?** ⭐ **The corpus's own taxonomy: 409 for a duplicate (438, 522), 423 for a wrong state (533), 422 for an unknown code (439). ⭐ **⭐ **585 already records the distinction it needs — *"a closed day is a conflict with current state, not a malformed request"* — ⭐ **and a close that is refused because work is open is the SAME kind of thing. ⭐ **But the choice is 426's, not this slice's, because 426 owns the endpoint.**
3. ⭐ **Which surface performs the close?** ⭐ **The charter names an HTTP endpoint (`POST /api/shifts/{id}/close`); the artifact performs it as an owner action in its own UI.**
4. ⭐ **Does LE31 need a shift close at all?** ⭐ **The charter names it as P1, and ⭐ **426 builds it — but a one-restaurant, two-surface product might not need a *day* close at all.** ⭐ **That is a charter question and this contract does not answer it.**
5. ⭐ **Should the refusal be a hard block or a warning?** ⭐ **The artifact's word is a **first cut** — ⭐ **"primer corte" — ⭐ **which is a block. ⭐ **But LE31's §3.1 product (one small restaurant) may prefer a warning. ⭐ **An owner decision.**

## Why this matters

⭐ **Because the money and the service state are not connected, and the day the money is, the gap becomes load-bearing.**

The execution is unambiguous and it is not a subtle finding: ⭐ **a `Bill` was created for a visit whose `closed_at` is `NULL`, and it was ACCEPTED; ⭐ **the bill's `paid_at` was stamped at insert time while the visit stayed open forever; ⭐ **and a `Bill` was created for `visit_id = 424242`, a visit that does not exist, and it was ACCEPTED.**

⭐ **⭐ **Read that against the schema's ONE constraint:** ⭐ **`bill.visit_id` is the only UNIQUE in the entire database — ⭐ **so a second bill for the SAME visit is refused, ⭐ **while a bill for a visit that does not exist is not. ⭐ **The schema constrains the multiplicity of a bill and not the existence of its subject. ⭐ **That is a precise, checkable statement about where LE31's integrity stops.**

⭐ **And it stops there for a reason that is documented, not accidental:** ⭐ **the charter's P1 row says *"End-of-shift cash reconciliation computes expected vs counted cash and stores variance"* — ⭐ **and the corpus has already recorded (feature 426) that **`POST /api/shifts/{id}/close` is named by the charter and owned by NO feature.** ⭐ **This slice is the precondition that endpoint needs, and the corpus's own note that 426 *"cannot represent a closed shift in any trustworthy way"* is the same finding seen from the other side.**

⭐ **The reason to write it down NOW, while nothing corrupts anything, is the corpus's own pattern: ⭐ **every latent defect in this corpus was filed *before* the route that would corrupt it existed — ⭐ **features 436, 454, 415 and 585 are all of that shape. ⭐ **A defect that is latent today is cheap to record and expensive to diagnose.**

⭐ **And the corpus's own discipline is why this is `defer` and not `build`: ⭐ **a refusal that must name what is open rests on three predicates LE31 has never defined — ⭐ **and ⭐ **the refusal is the easy half.**

## Evidence

- **Mechanism — OBSERVED, confidence high.** Read verbatim from `mikhailjsb/fadwa-platform` README, the `v0.18.0` changelog line (line 18). ⭐ **Repository metadata from a direct `GET /repos/` GET: `license.spdx_id = None` (NOASSERTION), ★2, ⑂0, `language = Python` (**ON-STACK**), `size = 29,147` KB, `open_issues_count = 51`, `default_branch = main`, created `2026-12-02T14:20:23Z`, pushed `2026-12-29T18:04:20Z` — ⭐ **IN-WINDOW BY `pushed_at` ONLY** (created four weeks before the window opened — ⭐ **not a fresh repository, though the `v0.18.0` line is dated *"corte 2026-12-29"*, i.e. inside the window).** ⭐ **Raw body: `/tmp/le31-daily-2026-12-30/gh/readme/mikhailjsb__fadwa-platform.md` and `gh/repo/mikhailjsb__fadwa-platform.json`.**
- ⭐ **The artifact's own governance and maturity, recorded**: ⭐ **badges read `v0.18.0 pre-release` and `OpenAPI público 0.6.0`; ⭐ **its governance line says no requirement reaches `ACCEPTED` without a management signature; ⭐ **and its migration line says *"`0178` borra datos; ninguna se aplica en producción sin orden"*. ⭐ **So this is a young, pre-release, one-venue system whose discipline is real but whose scale is not LE31's.**
- **LE31-side gap — OBSERVED by execution, confidence high.** ⭐ **Parent-run probe `/opt/data/le31_parent_probe_2026-12-30.py`, output at `/opt/data/le31_parent_probe_2026-12-30.txt`.** ⭐ **⚠️ **NO POSTGRES WAS EXERCISED** — the probe ran against SQLite, so every claim about Postgres behaviour is proved from the DDL rendering and dialect semantics, not from a live round trip. ⭐ **⭐ **This matters SPECIFICALLY for this slice: a Postgres `CHECK` constraint or a partial unique index would express this refusal differently from SQLite, and this contract claims NEITHER.**
- **Corpus uniqueness — OBSERVED, confidence high.** ⭐ **Parent sweep `/opt/data/le31_parent_sweep3_2026-12-30.py` over **1,299** files.**
- **Demand — INFERRED, confidence LOW.** ⭐ **No operator has asked for this, and ⭐ **the defect is LATENT: no shipped code writes a bill, a shift or a visit today.**

## Gate — the seven-check verdicts

| # | Check | Verdict |
|---|---|---|
| 1 | **Raison d'être / JTBD** | ⭐ **FAILS as a build.** *"When the owner closes the till at the end of a shift, they want to know the service is finished, but struggles because a bill can be raised against a visit that is still open, so that the close cannot refuse what it cannot see."* ⭐ **The pain is INFERRED, confidence LOW** — ⭐ **and the defect is LATENT, not corrupting: ⭐ **no shipped code writes a `Bill`, a `Shift` or a `Visit` today, so no operator feels it yet.** |
| 2 | **Viability** | ⭐ **Passes for a document.** ⭐ **An owner reads "you cannot close the till while a table is still open" and understands it without help. ⭐ **No recurring administration.** |
| 3 | **Practicability & confidence** | ⭐ **Passes.** ⭐ **Vocabulary only.** ⭐ **Rabbit holes NAMED: ⭐ **(a) THREE undefined predicates — open visit, unfinished line, open shift — and ⭐ **(b) the 409-vs-422-vs-423 choice, which is 426's to make, not this slice's.** |
| 4 | **Conflict** | ⭐ **NO HARD CONFLICT.** ⭐ **Five neighbours, each scoped out and each read: 585 (the closed-day barrier — ⭐ **the opposite side**), 426 (the close transition), 436 (the active-visit write guard), 415 (the bill↔visit edge), 454 (the reverse direction).** ⭐ **⭐ **A REAL TENSION with 585 is recorded and is the most important boundary in this contract: ⭐ **both are about closing a period, and 585's Goal says *"the one thing nobody owns"* about closing a day — ⭐ **but 585 protects a CLOSED day from later writes, and this slice is the guard at the moment of closing. ⭐ **Resolved by scoping: 585 owns the barrier AFTER, this slice owns the refusal BEFORE.** |
| 5 | **Outcome, appetite, scope** | ⭐ **Serves a v1 outcome** (the close lifecycle). ⭐ **Maximum time worth spending: 1 hour, one document.** ⭐ **Scope is fixed at that; ⭐ **if it grew into a constraint or a route, the scope would be cut instead.** |
| 6 | **Cost to operational value** | ⭐ **Passes for a document.** ⭐ **Cost: one paragraph and one measurement. ⭐ **Value: states the precondition 426 needs, before 426 ships.** ⭐ **No arithmetic is manufactured.** |
| 7 | **Circuit breaker & reversibility** | ⭐ **Passes.** ⭐ **Stop evidence: a bill or shift route opens — ⭐ **and then this rule is load-bearing immediately.** ⭐ **Review point: that moment, or when feature 436 defines "open", whichever comes first.** ⭐ **Disable/delete path: delete one paragraph.** ⭐ **Migration/rollback cost: zero.** ⭐ **What remains safe if removed: everything — ⭐ **because nothing was written and nothing currently writes a bill.** |
| | **DECISION** | ⭐ **`defer`** |

## Adjacent work (recorded, NOT picked)

- ⭐ **Feature 585** — the closed-day write barrier. ⭐ **The opposite side of this rule. Not re-picked.**
- ⭐ **Feature 426** — the shift-close lifecycle. ⭐ **`build`. **The hard dependency.** Not re-picked.**
- ⭐ **Feature 436** — the active-visit definition and write guard. ⭐ **The prerequisite. Not re-picked.**
- ⭐ **Feature 415** — the bill-closes-visit edge. ⭐ **Not re-picked.**
- ⭐ **Feature 454** — a visit closed with order lines and no bill. ⭐ **The reverse direction. Not re-picked.**
- ⭐ **Feature 474** — ⭐ **the only corpus file that says *"open tables"*; ⭐ **a shipped-UI defect, not a close precondition. Not re-picked.**
- ⭐ **Features 394 / 544 / 567 / 568 / 578 / 536 / 609 / 391 / 528** — the status-enum and shift families. ⭐ **All recorded, none re-picked.**
- ⭐ **`fadwa-platform`'s OTHER `v0.18.0` rules** — ⭐ **a single number reader (*«1.500» es 1500*), a reconciliation cut that balances, voiding an empty account, one price in force, payment webhooks with 403, and a login brake. ⭐ **Recorded, not picked. ⭐ **The corpus owns the number-formatting question (features 465, 481), the empty-account question (feature 37's void rationale), and the payment-webhook question (feature 514).**
- ⭐ **The artifact's `v0.17.0` *"cortes X/Z por día en `/efectivo`"* and its `v0.15.0` *"cierre de caja estructurado y configurable"* — ⭐ **the day-cut vocabulary of a system with a real accounting period. ⭐ **Recorded, not picked — ⭐ **LE31 has no books, no fiscal year and no general ledger (feature 505's own Out of scope says so).**
