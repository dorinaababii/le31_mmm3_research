# Feature 608 — `marbdalftah72-spec/restaurant-operations-platform`: a shift belongs to a person, so **two shifts for the same person must not overlap** — LE31's `shift` table is about CASH, not about PEOPLE

> **Slug:** `marbdalftah72-spec-restaurant-operations-platform-mit-python-stdlib-staff-shifts-with-overlap-checks-v1-shift-overlap-guard-vocabulary`  ·  **HANDOFF:** `specs/608-marbdalftah72-spec-restaurant-operations-platform-mit-python-stdlib-staff-shifts-with-overlap-checks-v1-shift-overlap-guard-vocabulary-HANDOFF.md`
>
> **Pick C of Daily Research 2026-12-21.** **EXTERNAL CROSS-SECTION REFERENCE — LE31 adopts no code.**
>
> **Source artifact:** `marbdalftah72-spec/restaurant-operations-platform` — https://github.com/marbdalftah72-spec/restaurant-operations-platform
> **MIT** ✓ §3.2 STRICTLY-COMPATIBLE · **★0 / ⑂0** · ⭐ **Python, standard library only** ✓ ON-STACK (Python) · **78 KB** · `archived=false` · `fork=false` · `default_branch=main`
> `created_at` **2026-12-21** AND `pushed_at` **2026-12-21** — ⭐ **IN-WINDOW BY BOTH FIELDS** (⭐ **a repository created AND last pushed today — the freshest in-window candidate of the pass**; window 2026-12-14 → 2026-12-21)
> Topics (verbatim, 4): `operations, python, restaurant, stdlib-only`
> All fields parent-verified by **direct `GET /repos/`** on 2026-12-21 — **not** from search-result numbers.
> Raw repo JSON: `/tmp/le31-daily-2026-12-21/gh/meta/marbdalftah72-spec__restaurant-operations-platform.json` · Raw README: `/tmp/le31-daily-2026-12-21/gh/readmes/marbdalftah72-spec__restaurant-operations-platform.md`
>
> ⭐ **THE FINDING, AS READ FROM THE ARTIFACT.** The README, verbatim, line 55:
>
> > | `staff` | **Roles, shifts with overlap checks, payroll with overtime** |
>
> And the README's own data-model statement, verbatim, line 10:
>
> > *"**All money is integer cents.** All timestamps are ISO-8601 strings. State lives in an in-memory `Store` and persists to a single JSON file."*
>
> ⭐ **THE CORPUS ALREADY OWNS THE ROTA CONCEPT. IT DOES NOT OWN THE *OVERLAP REFUSAL*.** Feature **315** (`samarty-1/fairshift`) owns *"rosters … legal fair-costed constraint programming … minimal-change re-planning when someone calls in sick"*. ⭐ **The concept sweep for `rest between|cover gap|double booking` returns ZERO corpus files across all 1,239 files.**
>
> **Bucket: v1** (architecture vocabulary). **Gate verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is stated verbatim in the in-window README's subsystem table). **Confidence: high** for the mechanism; ⭐ **LOW for the demand — this is the weakest of today's three picks, and the reason is stated in the gate.**
>
> ⭐ **This slice produces NO code and changes NO behaviour.** Its deliverable is this document plus the handoff contract beside it. **A coding agent must not implement it** — see the HANDOFF.

## Goal

Make **one sentence** true that LE31's corpus has never written down:

> **When the owner schedules the team, the owner wants a roster that can actually be staffed, but two shifts for the same person must not overlap — so the system refuses the overlapping shift instead of accepting a roster nobody can execute.**

Concretely, three outcomes:

1. ⭐ **THE OVERLAP IS NAMED AS A REFUSAL, NOT A WARNING.** ⭐ **The mechanism is not "flag the collision" — ⭐ **it is "the second shift is not accepted".**
2. ⭐ **THE SHIFT IS BOUND TO A PERSON, NOT TO A TILL.** ⭐ **LE31's `shift` table has `by_user_id`, and ⭐ **that column records who CLOSED the shift, not who WORKED it.** ⭐ **The corpus's vocabulary has one shift concept and it is a cash concept.**
3. ⭐ **THE REFUSAL NAMES THE COLLIDING SHIFT.** ⭐ **A refusal that does not say *which* shift it collides with is a refusal the operator has to re-derive by hand.**

**Why this is worth writing down at all, honestly.** ⭐ **This is the weakest pick of the three, and the weakness is structural rather than incidental: ⭐ **LE31's charter names *"one small restaurant and two primary operational surfaces — waiter web UI and cook Telegram bot"*. ⭐ **There is no rota surface, no scheduling surface and no payroll in that scope, and ⭐ **a two-surface product may not need a roster at all.**

⭐ **So the pick is filed for one reason only: ⭐ **the corpus already has a `defer` on roster *re-planning* (feature 315), and ⭐ **this is the small, cheap half of that idea — the refusal — which is what a constraint program ends up expressing anyway.** ⭐ **And it appears in a SECOND candidate today** (Pick B's `staff-rota-check`: *"Cover gaps per role and 30-minute slot, double bookings, rest between shifts"*), ⭐ **which corroborates the mechanism while saying nothing about LE31's need for it.**

## Scope

**In scope (v1, `defer` artifact):**

- **A written vocabulary** for: the **person-bound shift** (a shift that belongs to a named person), the **overlap check** (the refusal), the **collision reference** (which shift it collides with), and the distinction between a **cash shift** and a **work shift**.
- ⭐ **The recorded separation of LE31's TWO shift concepts** — ⭐ **the cash-shift (feature 05, `shift` table) and the work-shift (this pick) — ⭐ **which the corpus has never had to separate because it only has the first.**
- **A recorded statement of why it is not being built now** — so the next reader does not re-derive it.
- ⭐ **The recorded corroboration** that the same "checked and refused" shape appears in two of today's three candidates.

## Out of scope

**Out of scope (v1, `defer` artifact):**

- ⭐ **Any model, column, table, endpoint, bot command or migration.** This feature **adds nothing to `backend/`**. It is a **document**.
- ⭐ **Any payroll or wage calculation.** ⭐ **LE31's charter says the product stores *"only data needed for restaurant operations"*; ⭐ **payroll is arguably outside that, and ⭐ **it is recorded as a tension rather than adopted.**
- ⭐ **Any duplication of feature 315's roster vocabulary.** ⭐ **Feature 315 owns the roster-with-replanning idea. ⭐ **This slice contributes only the *refusal* half, and ⭐ **the two must not be merged.**
- ⭐ **The artifact's in-memory `Store` with a single JSON file.** ⭐ **LE31's charter fixes Postgres in production and SQLModel models; ⭐ **the artifact's persistence shape does not transfer and is recorded only as a curiosity.**
- ⭐ **The artifact's other subsystems** — `menu`, `tables`, `customers`, `orders`, `kitchen`, `reservations`, `inventory`, `billing`, `loyalty`, `pricing`, `notifications`, `reporting`, `analytics`. ⭐ **The corpus owns most of these shapes already, and none of them is what this pick contributes.**
- ⭐ **The artifact's own "retry-capable, idempotent" claims** — ⭐ **not adopted, because LE31's idempotency vocabulary is feature 382's and the corpus owns it.**
- ⭐ **Any change to `PROJECT_CHARTER.md`.**
- **Any change to the waiter web UI (`index.html`) or the cook Telegram bot (`app/bot/cook_bot.py`).**

## Description

### What the artifact actually does

`marbdalftah72-spec/restaurant-operations-platform` is a dependency-free Python platform for restaurant operations. Its README (lines 5–8) states the scope:

> *"A dependency-free (Python 3.10+ standard library only) platform for restaurant operations: menu, dining-room tables, orders, kitchen queue, reservations, inventory, staff scheduling and payroll, billing, loyalty, pricing, notifications, reporting, and analytics."*

⭐ **And it publishes a REST-shaped interface without opening a socket** (README lines 36–42):

> *"`RestaurantAPI.handle(method, path, payload)` returns `(status, dict)` with REST-shaped routes (`GET /menu`, `POST /orders`, `POST /orders/{id}/pay`, `GET /reports/summary`, …) and maps domain errors to **400/402/404/409**. It opens no sockets, so it can sit behind a web framework."*

⭐ **The `409` in that list is the mechanism this pick is about, ⭐ **and the choice of 409 over 400 is exactly the corpus's own vocabulary: feature 585 (`husain-saifee-fmb`) is filed as *"day-finalization, HTTP 409, API-enforced day lock"*, ⭐ **so the corpus already owns the idea that a *state conflict* is a 409 rather than a validation error.**

### ⭐ The mechanism, stated in LE31's own words

⭐ **The transferable primitive is a *refusal on a temporal overlap*, expressed as a conflict rather than a validation error:**

> **A shift occupies a time window for a named person. If the person already has a shift overlapping that window, the second shift is REFUSED with a conflict — and the refusal names the shift it collides with.**

Three properties, each of which the corpus's roster vocabulary currently lacks:

1. ⭐ **THE SUBJECT IS A PERSON, NOT A TILL.** ⭐ **The artifact's `staff` module is *"Roles, shifts with overlap checks, payroll with overtime"* — ⭐ **the shift is attached to a role and a person, and the check is over that person's windows.**
2. ⭐ **THE REFUSAL IS A CONFLICT, NOT A VALIDATION ERROR.** ⭐ **A 409 is "the world is in a state that forbids this", ⭐ **not "your input is malformed". ⭐ **The corpus's feature 585 already uses the 409 shape for the day-lock; ⭐ **this is the same shape applied to a person's time.**
3. ⭐ **THE CORPUS HAS ONE SHIFT AND IT IS THE WRONG ONE FOR THIS.** ⭐ **LE31's `shift` table — ⭐ **proved by execution — is `['id','opened_at','closed_at','opening_float','counted_cash','variance','by_user_id']`.** ⭐ **It is a *cash* shift: it opens a till, it counts cash, it computes a variance. ⭐ **`by_user_id` is the user who CLOSED it. ⭐ **There is no roster, no per-person schedule and no overlap rule anywhere in the 10 shipped tables.**

### ⭐ LE31's own position today, read directly from the shipped code

⭐ **The schema enumeration (execution transcript, reproduced in full in feature 606 and re-runnable via `/opt/data/le31_observe_2026-12-21.py`) shows:**

```
  app_user   ['id','name','pin_hash','role']
  shift      ['id','opened_at','closed_at','opening_float','counted_cash','variance','by_user_id']
```

⭐ **The observations that bear on this pick, in order:**

1. ⭐ **`shift` has no `user_id` that owns the shift.** ⭐ **`by_user_id` sits next to `opening_float`, `counted_cash` and `variance` — ⭐ **it is the closer of the cash session, ⭐ **which the schema's own docstring confirms: *"For end-of-shift cash reconciliation."***
2. ⭐ **`app_user` is `['id','name','pin_hash','role']` — ⭐ **there is no employment relationship, no availability, no contract and no working-hours field.** ⭐ **A shift cannot be bound to a person's availability, because a person has no availability.**
3. ⭐ **`UserRole` is a closed 3-value enum — `['server','cook','manager']`** — ⭐ **and the corpus's own feature 605 (filed 2026-12-20) already records that *"a role is a name, not a capability"*. ⭐ **A rota built on a 3-value role name would be building on the thing the corpus just said is insufficient.**
4. ⭐ **And there is no schedule surface for a waiter to write a shift into.** ⭐ **The shipped HTTP surface is two routes — `GET /api/tables` and `POST /api/tables/{table_id}/seat` — ⭐ **so there is nowhere for a roster to be entered, ⭐ **which is the reason the feature is unreachable even in principle today.**

⭐ **The structural statement, which is stronger than "the feature is missing": ⭐ **LE31's schema has no table that could hold a roster, no column that could hold a shift's owner, and no field that could hold a person's availability.** ⭐ **The `shift` table's shape is not a gap in a shift model — ⭐ **it is a complete, coherent *cash* model, and a work-shift model would be a different table.**

### ⭐ Why this is a cross-section reference and not a build

⭐ **The mechanism is real and the artifact is in-window and MIT. ⭐ **And LE31 should not build it, for a stronger reason than "no one asked": ⭐ **LE31 is a one-restaurant product with a waiter screen and a cook bot, and ⭐ **the corpus's own charter names no rota, no scheduling, no payroll and no shift ownership.** ⭐ **Adding a roster to a product that has no roster surface is not a feature — it is a third product.**

⭐ **But it is filed rather than dropped because ⭐ **it is the *cheap half* of a concept the corpus already deferred.** ⭐ **Feature 315 owns the expensive half (re-planning a roster when someone calls in sick, as a constraint program). ⭐ **A constraint program over shifts expresses the overlap rule as one of its constraints anyway — ⭐ **so stating the overlap rule separately, in plain language, costs nothing and saves the next pass from re-deriving it.**

## Data model

**None. This slice adds no column, no table, no index, no constraint, and no migration.**

For the record, the vocabulary this slice records would map onto **nothing in LE31's database at all** — ⭐ **and the reason is sharper here than for the other two picks: ⭐ **LE31 already has a table called `shift`, and it means something else.** ⭐ **Adding a work-shift to that table would collide with the cash shift's meaning, and reusing it would corrupt the cash reconciliation feature 05 depends on.**

The *conceptual* vocabulary, written down so it is not invented under pressure:

```text
-- NOT ADOPTED. Recorded vocabulary only. NOT A SCHEMA.
--
-- WorkShift   : { person_id, starts_at, ends_at, role }
--                ^ A shift that BELONGS TO A PERSON.
--                ^ NOT the same thing as LE31's `shift` table, which is a
--                  CASH session (opening_float / counted_cash / variance).
-- OverlapCheck: { person_id, window } -> refusal
--                ^ Fires when the person's windows already intersect.
-- CollisionRef : the id of the shift it collides with
--                ^ NAMED in the refusal, so the operator does not re-derive it.
-- Refusal     : HTTP 409, not 400. A state conflict, not a malformed request.
--                ^ Same shape as feature 585's day-lock 409.
```

⭐ **Two properties of that vocabulary are worth stating outright:**

1. ⭐ **The refusal names the collision.** ⭐ **`CollisionRef` is the whole difference between a useful refusal and an annoying one**, ⭐ **and it is the corpus's own feature **521** discipline — *"a refusal reason is a computed string, not a stored row"* — applied to a temporal conflict.**
2. ⭐ **It is a 409, not a 400.** ⭐ **The corpus already uses the 409 shape for the day-lock (feature 585); ⭐ **this is the same vocabulary for a person's time.**

⭐ **And the honesty note: ⭐ **LE31 has no `WorkShift`, no `OverlapCheck` and no roster, and this contract proposes none of them.** ⭐ **The pseudo-schema above is a *vocabulary*, marked `NOT A SCHEMA`.**

## Implementation steps

**There is no implementation. This is a `defer` artifact and the steps below are the RECORD, not a plan to execute.**

⭐ **Per `le31-feature-pipeline/SKILL.md` §*Hard rules*: *"If the pick fails the gate, do not write a contract; report rejection instead."* This handoff exists as a record of that rejection, with the vocabulary attached, and it must state plainly that a coding agent must not implement it.**

If — and only if — the owner ever approves a rota or scheduling surface, the sequence this vocabulary implies is:

1. ⭐ **Decide whether LE31 has a ROSTA at all.** ⭐ **This slice's answer is *"not decided"*, and ⭐ **it is the owner's decision.** ⭐ **A one-restaurant product with a waiter and a cook may not need one.**
2. ⭐ **If yes, do NOT extend the `shift` table.** ⭐ **⭐ **The existing `shift` table is a cash session, and feature 05's reconciliation depends on what it means. ⭐ **A work shift is a different record and needs a different table.**
3. ⭐ **Bind the shift to a person, not to a role name.** ⭐ **⭐ **The corpus already recorded that `UserRole`'s 3 closed values are a label, not a capability (feature 605), ⭐ **so a rota keyed on a role name would inherit that limitation immediately.**
4. ⭐ **Refuse the overlapping shift with a 409, and name the collision.** ⭐ **⭐ **Same shape as feature 585's day-lock. ⭐ **The refusal must say *which* shift collides — ⭐ **a computed string, in the corpus's feature 521 style.**
5. ⭐ **Put the check on the WRITE path.** ⭐ **A shift that would overlap is not accepted. ⭐ **The read path then needs no overlap detection.**
6. ⭐ **Decide what a shift *is* for the cook before anything else.** ⭐ **⭐ **The corpus's own feature 601 found the shipped waiter screen showing a stock counter that no ledger row produces. ⭐ **A roster that no shift record produces would be the same defect, one layer up.**
7. ⭐ **Keep the money and time rules.** ⭐ **The artifact states *"All money is integer cents"* and *"All timestamps are ISO-8601 strings"*; ⭐ **LE31's charter says the same in its own words — *"never use binary floats"* and *"persist timezone-aware instants and render business dates in Europe/Paris"*. ⭐ **The artifact's §3.2-compatible discipline is a confirmation, not an import.**

## Telegram interaction if any

**None. This slice adds no bot command, no message, no button.**

⭐ **And the reason is worth recording because it is a charter boundary, not a gap in the artifact: ⭐ **the cook bot is for the KITCHEN, and a rota is for the OWNER and the MANAGER.** ⭐ **LE31's two shipped surfaces are the waiter's web UI and the cook's Telegram bot; ⭐ **there is no owner surface today at all, and ⭐ **the corpus's own feature 39 (`owner-daily-recap-telegram`) records that the owner surface is a Telegram surface in the corpus's vocabulary — ⭐ **but that is a recap, not a roster.**

⭐ **So a shift-overlap refusal has nowhere to live in LE31 today. ⭐ **And the honest framing is that ⭐ **if the roster ever lands, the refusal belongs to whoever writes the roster — ⭐ **the owner or a manager — ⭐ **not to the cook's Telegram bot, ⭐ **because the cook is told their shift, not asked to schedule it.**

## Dependencies

- **None to install. None to add. None to upgrade.**
- ⭐ **The slice is a markdown file.** Its only dependency is the corpus itself.
- ⭐ **Read alongside, do not merge:** feature **05** (the bill router + derived tip + shift close — ⭐ **the cash shift, which this slice must NOT collide with**), feature **315** (`fairshift` — ⭐ **the roster-with-re-planning sibling, the expensive half**), feature **521** (the computed-refusal-reason discipline), feature **585** (⭐ **the HTTP-409 day-lock — the corpus's existing use of the conflict shape**), feature **605** (⭐ **the role-is-a-name-not-a-capability finding**), feature **336** (`alphaman-0/burgercodeemployes` — restaurant employee management and shift scheduling, ⭐ **a sibling vocabulary**), feature **601** (the read-side-lie lesson), feature **470** (⭐ **"a guard must be enforced, not documented" — the day-lock's lesson, and the reason the 409 shape is worth copying**).
- ⭐ **Do not read this as a licence to add a roster table, a shift-owner column or a scheduling endpoint.** ⭐ **The rota question is the owner's, and it comes first.**

## Open questions

1. ⭐ **Does LE31 have a rota?** ⭐ **This slice's answer is *"not decided"* — and ⭐ **given the charter's two-surface scope, ⭐ **the honest prior is *probably not*.** ⭐ **Recorded, not resolved.**
2. ⭐ **Is the work shift a new table or a column on the existing `shift`?** ⭐ **⭐ **The existing `shift` is a cash session and feature 05 depends on its meaning. ⭐ **Recorded default: a new table — ⭐ **because the two records genuinely differ, ⭐ **and because a column that means "who worked it" on a table that means "the cash session" is the ambiguity that produces bugs.**
3. ⭐ **Who writes the roster — the owner, a manager, or a shift-lead?** ⭐ **This determines which surface the refusal appears on, and ⭐ **LE31 has no owner surface today.**
4. ⭐ **What is the minimum rest between two shifts?** ⭐ **⭐ **Pick B's artifact answers it as *"11 hours rest minimum"* for a 30-minute slot grid, ⭐ **and the corpus has NO vocabulary for a rest period at all — the sweep for `rest between` returned ZERO files. ⭐ **Recorded, not resolved.**
5. **Does LE31 need any of this today?** ⭐ **No.** ⭐ **No roster, no schedule surface, no payroll, no operator request, and a charter that does not mention any of them.** ⭐ **This is the weakest of today's three picks and the report says so.**

## Why this matters

⭐ **LE31's corpus has a `shift` table and it means *cash*. ⭐ **Today that is the only shift LE31 has, and it is correct for what LE31 does. ⭐ **But the moment a second, unrelated meaning of "shift" arrives — a person's working hours — ⭐ **the corpus will have two shift concepts with one table name, and ⭐ **the corpus's own house style (features 586–604) is that a table with two meanings is a defect waiting to happen.**

⭐ **So the durable contribution of this pick is small but real: ⭐ **it names the second shift concept BEFORE it collides with the first, and ⭐ **it records that the refusal is a 409 with a named collision — ⭐ **the same shape the corpus already uses for the day-lock (feature 585) and the same computed-reason discipline it already uses for refusals (feature 521).**

⭐ **And the more interesting observation is about the shape of today's three picks as a set.** ⭐ **Feature 606 refuses a cyclic recipe. Feature 607 caps an order. Feature 608 refuses an overlapping shift. ⭐ **All three are *numbers the system computes and then constrains*, and all three are refusals or derivations rather than stored values.** ⭐ **The corpus has spent weeks on the opposite shape — a stored number that can be rewritten (features 586–604) — ⭐ **and this pass found three of the other shape, all of them from artifacts that treat numbers as computed rather than stored.** ⭐ **⭐ **That pattern, not any single pick, is the finding the corpus did not have.**

## Evidence

- **Source artifact:** `marbdalftah72-spec/restaurant-operations-platform`, https://github.com/marbdalftah72-spec/restaurant-operations-platform
- **Parent-verified fields** (direct `GET /repos/marbdalftah72-spec/restaurant-operations-platform`, 2026-12-21): ★0 · ⑂0 · MIT · Python · 78 KB · `archived=false` · `fork=false` · `default_branch=main` · `created_at=2026-12-21` · `pushed_at=2026-12-21` · 4 topics.
- **README lines cited:** 3–4 (author + one-line summary), 5–8 (⭐ the scope sentence, incl. *"staff scheduling and payroll"*), 10 (⭐ *"All money is integer cents. All timestamps are ISO-8601 strings."*), 13–21 (the quick start), 24–33 (the library-use example, ⭐ incl. *"All money is integer cents"* and the `bill`/`pay`/`reporting` calls), 36–42 (⭐ the REST-shaped interface and the 400/402/404/409 error mapping), 44–55 (the subsystem table — ⭐ **line 55 is the pick: *"Roles, shifts with overlap checks, payroll with overtime"***).
- **README fetch:** HTTP 200, 3,037 chars → `/tmp/le31-daily-2026-12-21/gh/readmes/marbdalftah72-spec__restaurant-operations-platform.md`.
- **LE31-side gap:** the schema enumeration in `/opt/data/le31_observe_2026-12-21.py` (transcript reproduced in feature 606): `shift` = `['id','opened_at','closed_at','opening_float','counted_cash','variance','by_user_id']`; `app_user` = `['id','name','pin_hash','role']`; ⭐ **`UserRole` enum = `['server','cook','manager']`**; ⭐ **the shipped HTTP surface is exactly two routes — `GET /api/tables` and `POST /api/tables/{table_id}/seat`.**
- **Uniqueness sweep:** 1,239 corpus files searched for `rest between|cover gap|double booking` → **0 hits**; for `rota|shift.{0,20}attendance|attendance.{0,20}shift` → **30 hits** (⭐ **read: features 04, 11, 112, 174 and others — ⭐ **they cover the roster and the attendance *concepts*, and feature 315 covers re-planning; ⭐ **none covers an overlap *refusal*)**; for `role/permission` → **31 hits** (⭐ **feature 605 is the current owner of the role-is-a-name finding**).
- **Repo-name dedupe:** `marbdalftah72` → **0 files**; `restaurant-operations-platform` → **0 files**.
- **In-window:** `created_at` AND `pushed_at` **both** inside the pass window 2026-12-14 → 2026-12-21, and ⭐ **both are 2026-12-21 — the freshest in-window candidate of the pass.**
- **GitHub Search provenance:** found by the query `restaurant management created:2026-12-14..2026-12-21` (parent-re-derived `total_count=408`), and it survived the domain, licence and in-window filters.
- ⭐ **Figure attribution:** ⭐ **this artifact's figures are its own invented demo data, and the README says so** — ⭐ **no production or revenue claim is made for it anywhere in this contract, because the artifact makes none.**
- **Anti-fabrication canary:** `grep -rcF 'LE31'` over every source family in `/tmp/le31-daily-2026-12-21/` → **ZERO hits.** ⭐ **The only file containing the string is the agent's own `_FINDINGS.md`.**

## Adjacent work (recorded, NOT picked)

- ⭐ **Feature 315** (`samarty-1/fairshift`) — ⭐ **the expensive half of the same idea: a roster with re-planning when someone calls in sick, as a constraint program. ⭐ **The corpus owns it; ⭐ **this slice is the cheap half and must not be merged with it.**
- ⭐ **Feature 05** (the bill router + derived tip + shift close) — ⭐ **⭐ **the CASH shift, and the reason this slice cannot extend the `shift` table.** ⭐ **Read it first.**
- ⭐ **Feature 336** (`alphaman-0/burgercodeemployes` — restaurant employee management, shift scheduling, tips) — ⭐ **the closest *vocabulary* sibling, and a MIT Python FastAPI artifact.** ⭐ **The corpus owns it; ⭐ **its overlap semantics were not read in full, so ⭐ **this slice's distinctness rests on the overlap *refusal* rather than on the absence of the sibling.**
- ⭐ **Feature 585** (the HTTP-409 day-lock) — ⭐ **the corpus's existing use of the conflict shape, and the precedent for a 409 rather than a 400.**
- ⭐ **Feature 521** (the computed-refusal-reason discipline) — ⭐ **the precedent for naming the collision in the refusal.**
- ⭐ **Feature 605** (⭐ **the role-is-a-name-not-a-capability finding, filed the previous day**) — ⭐ **the reason a rota cannot be keyed on `UserRole`.**
- ⭐ **`saizul/restaurant-ops-skills`'s `staff-rota-check`** — ⭐ **⭐ **the SECOND of today's candidates to carry a refusal-shaped mechanism (*"cover gaps per role and 30-minute slot, double bookings, rest between shifts, long shifts and weekly hours against your limits"*), ⭐ **and the source of the "11 hours rest minimum" question above.** ⭐ **Its `rest between` vocabulary is unowned by the corpus — ⭐ **and it is the one part of today's Pick B that is NOT about ordering.**
- ⭐ **The artifact's payroll-with-overtime module** — ⭐ **recorded as a scope tension (payroll is arguably outside *"only data needed for restaurant operations"*), not adopted.**

## Sources

- https://github.com/marbdalftah72-spec/restaurant-operations-platform — repository, README, and `GET /repos/` metadata (all parent-verified 2026-12-21).
- Raw artifacts: `/tmp/le31-daily-2026-12-21/gh/`, `/tmp/le31-daily-2026-12-21/gh/meta/marbdalftah72-spec__restaurant-operations-platform.json`, `/tmp/le31-daily-2026-12-21/gh/readmes/marbdalftah72-spec__restaurant-operations-platform.md`.
- ⭐ **LE31 first-party evidence, with the execution transcript:** `/opt/data/le31_mmm3_research_work/backend/app/models.py` (`Shift` at line 181 — ⭐ **its own docstring says *"For end-of-shift cash reconciliation"***; `AppUser` at line 75; `UserRole` enum at line 48) and `/opt/data/le31_mmm3_research_work/backend/app/routers/tables.py` (⭐ **the entire shipped HTTP surface: `GET /` and `POST /{table_id}/seat`**), reproducible via `/opt/data/le31_observe_2026-12-21.py`.
- Parent report: `/opt/data/le31-daily-research-2026-12-21.md`.
- Corpus siblings read, not merged: `features/05-*.md`, `features/315-*.md`, `features/336-*.md`, `features/521-*.md`, `features/585-*.md`, `features/601-*.md`, `features/605-*.md`.
