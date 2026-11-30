# le31-a-bill-can-be-paid-before-its-visit-opened — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/554-le31-a-bill-can-be-paid-before-its-visit-opened-first-party-the-money-lands-on-a-day-the-guest-was-not-here-v1-bill-payment-instant-constraint.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `554`
- Slug: `le31-a-bill-can-be-paid-before-its-visit-opened`
- Contract file: `features/554-le31-a-bill-can-be-paid-before-its-visit-opened-first-party-the-money-lands-on-a-day-the-guest-was-not-here-v1-bill-payment-instant-constraint.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; project `le31 Research` (P-HMM-1).**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A bill can be paid for a visit that had not started yet — and the money is booked on the wrong day.**

`Bill.visit_id` is a foreign key to `visit.id` and is `unique=True`: **one bill per visit, enforced by the schema.** The bill is *about* the visit. It carries the visit's money and its own instant (`paid_at`). The visit carries its span (`opened_at`, `closed_at`). **Nothing relates the two instants.**

**Why this one matters more than a routine constraint addition — it is the only one of this pass's three picks that moves MONEY between days:**

Executed: a bill for a visit that opened `2026-11-30 12:00Z` was accepted with `paid_at = 2026-11-25 12:00Z` and `total_paid = 60.00`. The day's revenue query then returned:

```
  2026-11-25=60; 2027-11-30=11
```

**The meal happened on the 30th. The restaurant's books say the 25th.** A day the restaurant was not open reads sixty euros; the day it served the guest reads nothing.

**Seven things must not be confused with it, and the corpus says so itself:**

| rule | mechanism | owner |
|---|---|---|
| `paid_at` must **exist** (`NOT NULL`) | a column-level constraint | **feature 517** |
| **writing** `paid_at` in the close-bill route | a route | **feature 415** |
| which instant **`closed_at`** carries (payment vs. close) | an open product question | **feature 415** (*Open questions* 1) |
| the **dwell KPI's population** | an aggregation rule | **feature 428** |
| `Bill.closed_by` vs `Visit.server_id` | a comparison | **feature 443** |
| `closed_at ≥ opened_at` (the visit's own span) | a `CHECK` constraint | **feature 542** |
| **`paid_at` vs the visit's span** | **a database-level rule** | **THIS SLICE** |

**⚠️ The one thing that can go wrong here is filing a duplicate of 415 or 517.** 415 owns *the route that writes the instant*; 517 owns *the instant's presence*. **Neither says the value may be impossible relative to the visit it pays for.** Feature 517's own *Out of scope* says, verbatim: *"**Which instant `Visit.closed_at` should carry.** That is feature **415**'s Open question 1, verbatim. **This slice does not decide it** — it only says `Bill.paid_at` must exist. The two are **adjacent, not duplicate**."* — **this slice is the other half of that adjacency: 517 makes the instant exist, this slice makes it possible.**

**⭐ And the corpus recorded this instance TWICE without picking it.** Feature **452**'s *Adjacent work — recorded, NOT picked*:

> *"**`Bill.paid_at` is not tied to the visit it belongs to** — executed: a bill was accepted with `paid_at = 2020-01-01` against a visit that opened today. Feature **415** owns the bill-closes-visit edge; feature **443** owns `Bill.closed_by`. **Recorded, not picked.**"*

And feature **542**'s HANDOFF:

> *"**`visit.opened_at` vs `visit.closed_at` vs `bill.paid_at`** — the *third* timestamp in the same span. Feature **415**'s *Open questions* 1 … is **not answered here**, and this constraint is compatible with either answer."*

**The single sentence this feature exists to make true:** *a bill is paid for a visit, and a visit happens after it opens.*

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**: `SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with one table, one server, one menu item, one visit opened `2026-11-30 12:00Z` and closed `2026-11-30 13:30Z`, and one bill.

A bill with `paid_at = 2026-11-25 12:00Z` against that visit was **ACCEPTED**. The probe then read back **two numbers that must agree**, and they disagreed:

| what | value | should say |
|---|---|---|
| the bill's own span, `paid_at − opened_at` | **−120.0 hours** | ≥ 0 |
| the revenue for the visit's own day | **0.00** | 60.00 — the meal happened that day |
| the revenue for the bill's `paid_at` day | **60.00** | 0.00 — the guest was not there that day |

The re-runnable probe is `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_final.py` (Pick A section).

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). **INFERRED for priority** — no code writes `paid_at` today (feature **453** records the `datetime` columns have no writer; feature **415** is about to create one), so the defect is **latent**.

**The finding shapes present:** omission (no ordering rule where one is needed), the **seventh shape** (a covered concept — 517's presence, 415's write, 428's population, 542's visit span — with an uncovered **instance** — the relation between the bill's instant and the visit's span), **upstream-of-filed-work** (415 and 517 will both make the instant more load-bearing), the **two-numbers-that-must-agree** family, and the **cross-table** family (**the first cross-table timestamp rule in LE31**).

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/413-le31-database-triggers-…md` BEFORE choosing the mechanism** — it is the corpus's authority on database triggers and the precedent for the trigger family this slice may use. **And read `features/453-le31-sqlite-silently-drops-the-utc-offset-…md`** — it is the authority on the SQLite `DATETIME` offset behaviour this comparison sits on. **And read `features/542-le31-a-visit-can-close-before-it-opened-…md`** — it is the sibling slice and it explicitly placed `bill.paid_at` in "the third timestamp in the same span".

## Files the slice touches

- **A new module that creates the trigger** — the trigger must be created alongside the schema. **⚠️ Read feature 413 first for where the project puts its trigger DDL**; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.
- **Tests** — the regression tests listed in the contract's *Verification protocol*, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that a bill's payment instant is bounded by its visit's start.

**⚠️ Do NOT add a `CHECK` with a subquery.** SQLite does not permit a subquery inside a `CHECK` constraint; Postgres does, with a different guarantee. **The portable form is a trigger.**

**⚠️ Do NOT denormalise `visit.opened_at` onto `bill`.** That would make a plain intra-row `CHECK` possible, but it creates a **second copy of another table's fact** — exactly the shape feature **471** filed against `Batch.qty_remaining` and feature **435** filed against `Bill.subtotal_items`. The contract's *Open questions* 1 records the rejection and the reason; if the owner overrides it, **the drift risk must be recorded in the commit message.**

**NOT touched:** `backend/app/models.py` (**no column changes — `Bill.visit_id` is already a foreign key and `paid_at` is already `NOT NULL`**; feature **517** owns the nullability change if it has not landed), `index.html` (feature **08**'s scope; a thirteen-way collision zone — features 465/466/467/474/475/476/484/487/489/509/511/516 and this corpus's other UI owners), `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `backend/app/services/` (does not exist), and every file outside the trigger module, the tests and `PROJECT_CHARTER.md`.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses. **⚠️ Do not add a writer to produce it** — feature **415** owns the close-bill route, and 415 must land first or in the same PR.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched — a bill's instant is a fact about the bill, not a cook-side command.

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_final.py` (Pick A section). **Before the fix it prints `A1 bill.paid_at 5 days BEFORE visit.opened_at  ACCEPTED` and `A4 revenue-by-day rows  2026-11-25=60; 2027-11-30=11`.** After the fix, the same probe must show the backdated payment **refused** and the revenue rows landing on the visit's day.

**The negative control is load-bearing.** A test that asserts *"a bill paid before its visit opened is refused"* **must fail** when the trigger is removed — comment out the trigger and watch the test go red. **A test that passes both with and without the trigger proves nothing.**

The assertions, in order:

1. A `Bill` on a visit opened `2026-11-30 12:00Z` with `paid_at = 2026-11-25 12:00Z` → **REJECTED**.
2. A `Bill` on a visit opened `2026-11-30 12:00Z` with `paid_at = 2026-11-30 12:00Z` → **ACCEPTED** (the boundary — equal is not before).
3. A `Bill` on a visit opened `2026-11-30 12:00Z` with `paid_at = 2026-11-30 13:00Z` → **ACCEPTED** (inside the visit).
4. ⭐ A `Bill` on a visit opened `2026-11-30 12:00Z` with `paid_at = 2027-11-30 12:00Z` → **ACCEPTED** (**late is allowed** — **this slice does not bound `paid_at` from above**, because the bill may be paid after the visit closed; see the contract's *Open questions* 2).
5. A `Bill` whose `visit_id` does not exist → the FK refuses it (the trigger's `SELECT` yields NULL and the rule is vacuously true).
6. **No route, service or model outside the trigger changed**: `git diff --stat` shows the trigger module, the tests and `PROJECT_CHARTER.md` only.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venvs on this VPS (sqlmodel 0.0.48 / SQLAlchemy 2.1.6). **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip.** **Do not report the Postgres behaviour as tested.** The comparison must use a **plain comparison** — **not** a `strftime`/`typeof` expression, which is SQLite-only and therefore a dev/prod divergence (feature **453**).

**⚠️ The trigger body is dialect-specific.** `RAISE(ABORT, ...)` is SQLite syntax; Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body. **Write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⚠️ The demand is UNEVIDENCED.** No code writes `paid_at` today, so the defect is **latent**. **But features 415 and 517 will make it materially more load-bearing** — 415 creates the writer and 517 makes the instant mandatory. **Both must land first, or in the same PR.**

**⚠️ The gap the implementer must record explicitly:** the trigger reads `visit.opened_at` at insert time. **If `Visit.opened_at` is later rewritten, a bill that was valid can become invalid.** The contract's *Open questions* 3 records that **no feature owns `opened_at`'s mutability** and that this slice does not own it either. **The implementer must state whether the trigger fires on `visit` updates, and if not, must record that gap in the commit message.**

## Rollback / feature-removal path

1. Remove the trigger (drop it from the schema-creation path).
2. Remove the tests.
3. Remove the one-line charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. **The one caveat: a row that violates the rule cannot exist while it is in place, so dropping it cannot lose data** — but dropping it re-opens the defect, and any row written in the meantime may violate it.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **`Bill.paid_at` remains exactly as it is** — the same bare timestamp, with the same defect. **The defect returns with the feature; the slice only ever made it impossible to exercise.**
- **Feature 415's route keeps working** — it will again be able to write a bill for a visit that had not started.
- **Feature 517's `NOT NULL` keeps working** — the instant must still exist; only its possibility relative to the visit is lost.
- **Feature 428's dwell aggregation keeps working** — it will again be able to aggregate over a visit whose bill was paid before the visit began.
- **Feature 542's `ck_visit_closed_after_opened` keeps working** — it is a *single-table* constraint and never joined to `bill`.
- **Features 443, 405, 420, 05, 457 are unaffected** — a different rule, a different column or a different question.

## Adjacent work (recorded, NOT picked)

- **`Visit.closed_at` vs `Visit.opened_at`** — filed by this same pass as **feature 542**.
- **`stock_entry.at` vs `batch.prepared_at`** — filed by this same pass as **feature 555**.
- **`order_item`'s instants vs `visit.opened_at`** — filed by this same pass as **feature 556**.
- **`Visit.opened_at`'s own mutability** — equally rewritable, and no feature owns it. **Recorded in the contract's *Open questions* 3. It is NOT taken by this slice.**
- **Bounding `paid_at` from above** — whether a bill must be paid before its visit closes. **Recorded in the contract's *Open questions* 2. It is NOT taken by this slice** — that would decide feature 415's *Open questions* 1 by side effect.
- **Which instant `Visit.closed_at` carries** — feature **415**'s *Open questions* 1. **Not taken.**
- **A repair path for already-stored impossible bills** — the contract's *Open questions* 4 records that this slice does **not** migrate data, and that a repair would be a separate change. **Not taken.**
