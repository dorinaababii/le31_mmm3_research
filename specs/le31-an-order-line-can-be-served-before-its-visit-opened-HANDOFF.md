# le31-an-order-line-can-be-served-before-its-visit-opened — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/556-le31-an-order-line-can-be-served-before-its-visit-opened-first-party-the-dish-was-fired-cooked-and-served-before-the-party-sat-down-v1-order-line-instant-constraint.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `556`
- Slug: `le31-an-order-line-can-be-served-before-its-visit-opened`
- Contract file: `features/556-le31-an-order-line-can-be-served-before-its-visit-opened-first-party-the-dish-was-fired-cooked-and-served-before-the-party-sat-down-v1-order-line-instant-constraint.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; project `le31 Research` (P-HMM-1).**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A dish can be fired, cooked and served before the party it was ordered for sat down.**

`OrderItem.visit_id` is a foreign key to `visit.id`. The line's three instants (`fired_at`, `ready_at`, `served_at`) and the visit's two (`opened_at`, `closed_at`) are in no relation to each other.

**⭐ And feature 452's rule is working perfectly — which is exactly why this gap survives.** The parent's probe **executed 452's three proposed `CHECK` constraints** and confirmed **all six** intra-line out-of-order mutations are **REJECTED**:

```
  A1 ready_at BEFORE fired_at                                    REJECTED (IntegrityError)
  A2 served_at BEFORE ready_at                                   REJECTED (IntegrityError)
  A3 served_at BEFORE fired_at                                   REJECTED (IntegrityError)
  A4 fired_at NULL + ready_at in the PAST                        REJECTED (IntegrityError)
  A5 ready_at NULL + served_at in the PAST                      REJECTED (IntegrityError)
  A6 served_at 2 days before fired_at                            REJECTED (IntegrityError)
```

**Those six are the wrong six.** Every one of them keeps the line *internally* ordered. **None of them asks whether the line happened before its visit existed.** Executed:

```
  C1 order_item.fired_at  2026-11-30 11:00:00   (visit opened 12:00)
  C1 order_item.served_at 2026-11-30 11:45:00
  C1 derived gap (fired_at - visit.opened_at)     -1.0 hours
  C2 derived ticket wait (ready_at - fired_at)     +30.0 minutes
```

**A perfectly ordinary kitchen event — fired 11:00, ready 11:30, served 11:45, a 30-minute ticket wait, `status = 'served'` — for a party that was not at the table until 12:00.**

**Seven things must not be confused with it, and the corpus says so itself:**

| rule | mechanism | owner |
|---|---|---|
| `status` ↔ timestamps coherence | 3 `CHECK` constraints | **feature 452** |
| `fired_at ≤ ready_at ≤ served_at` | 2 `CHECK` constraints | **feature 452** |
| the **transition log** and the actor | an append-only table + a column | **feature 379** |
| the order line's **dish** mutability | a change-event table | **feature 537** |
| the order line's **course** mutability | a change-event table | **feature 550** |
| the order line's **quantity** mutability | a change-event table | **feature 531** |
| adding a line to a **closed, paid** visit | a write-path guard | **feature 436** |
| **the line's instants vs its visit's opening** | **a database-level rule** | **THIS SLICE** |

**⚠️ The one thing that can go wrong here is filing a duplicate of 452.** 452 owns the *intra-line* rule; this slice owns the *cross-row* rule. Feature **542**'s contract states the boundary verbatim:

> *"**`OrderItem`'s timestamps** (`fired_at`, `ready_at`, `served_at`). Feature **452** owns their ordering; the same class of defect on the line is **452's**, not this slice's."*

— **452 owns their ordering *within the line*. This slice owns their ordering *against the visit*.** Feature 542's HANDOFF adds:

> *"Feature **452** owns the *status ↔ timestamps* rule; the timestamps' own ordering and mutability is a separate question, recorded in 452's *Adjacent evidence*. **Not taken.**"*

**The single sentence this feature exists to make true:** *nothing is cooked for a table that is not yet seated.*

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**: `SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with one table, one server, one menu item, and one visit opened `2026-11-30 12:00Z`.

An `OrderItem` with `fired_at = 2026-11-30 11:00Z`, `ready_at = 11:30Z`, `served_at = 11:45Z`, `status = 'served'` against that visit was **ACCEPTED**. The probe then read back **two numbers that must agree**, and they disagreed:

| what | value | should say |
|---|---|---|
| the line's gap to its visit, `order_item.fired_at − visit.opened_at` | **−1.0 hours** | ≥ 0 |
| the line's own ticket wait, `ready_at − fired_at` | **+30.0 minutes** | — and it is **well-formed**, which is why nothing flags it |

The re-runnable probe is `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_final.py` (Pick C section); the probe that executes feature 452's proposed constraints is `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_timestamps.py` (section A).

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). **INFERRED for priority** — no code writes `OrderItem` at all today (feature **470** records that `OrderItem(` is constructed zero times outside its own class declaration), so the defect is **latent**.

**The finding shapes present:** omission (no ordering rule where one is needed), the **seventh shape** (a covered concept — 452's intra-line rule — with an uncovered **instance** — the line's relation to its visit), **upstream-of-filed-work** (379 is about to create the transition writer), the **two-numbers-that-must-agree** family, and the **cross-table** family (**the first cross-table timestamp rule in LE31**).

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/413-le31-database-triggers-…md` BEFORE choosing the mechanism** — it is the corpus's authority on database triggers and the precedent for the trigger family this slice may use. **And read `features/452-le31-an-order-line-can-be-served-and-still-say-it-is-new-…md`** — it owns the intra-line half of this rule and its three `CHECK` constraints are working. **And read `features/453-le31-sqlite-silently-drops-the-utc-offset-…md`** — it is the authority on the SQLite `DATETIME` offset behaviour, and it holds the "eight `datetime` columns" inventory that is the only first-party corpus mention of these timestamps near a temporal word.

## Files the slice touches

- **A new module that creates the trigger** — the trigger must be created alongside the schema. **⚠️ Read feature 413 first for where the project puts its trigger DDL**; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.
- **Tests** — the regression tests listed in the contract's *Verification protocol*, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that an order line cannot predate its visit.

**⚠️ Do NOT touch feature 452's three `CHECK` constraints.** Do not modify `ck_order_item_status_matches_timestamps`, `ck_order_item_ready_after_fired` or `ck_order_item_served_after_ready`. **They are working** — the probe proved it — and this slice adds a *different* rule. **Do not merge the two slices.**

**⚠️ Do NOT add a `CHECK` with a subquery.** SQLite does not permit a subquery inside a `CHECK` constraint; Postgres does, with a different guarantee. **The portable form is a trigger.**

**⚠️ Do NOT denormalise `visit.opened_at` onto `order_item`.** That would make a plain intra-row `CHECK` possible, but it creates a **second copy of another table's fact** — exactly the shape feature **471** filed against `Batch.qty_remaining` and feature **435** filed against `Bill.subtotal_items`. The contract's *Open questions* 1 records the rejection and the reason; if the owner overrides it, **the drift risk must be recorded in the commit message.**

**NOT touched:** `backend/app/models.py` (**no column changes** — `order_item.visit_id` is already a foreign key; 452's *Out of scope* says *"**No change to the shape of `OrderItem`.** `status`, `fired_at`, `ready_at` and `served_at` all stay exactly as they are."* — **this slice changes none of them either**), `index.html` (feature **08**'s scope; a thirteen-way collision zone — features 465/466/467/474/475/476/484/487/489/509/511/516 and this corpus's other UI owners), `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `backend/app/services/` (does not exist), and every file outside the trigger module, the tests and `PROJECT_CHARTER.md`.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses. **⚠️ Do not add a writer to produce it** — feature **379** owns the transition helper, and 379 must land first or in the same PR.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched — an order line's instant is a fact about the line, not a cook-side command. ⭐ **The consequence is visible on the kitchen board** (feature **09**'s ticket aging), but **this slice does not change what the board displays** — it only ensures the instants the board reads were possible.

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_final.py` (Pick C section). **Before the fix it prints `C1 order_item.served_at BEFORE its own visit.opened_at  ACCEPTED` and `C1 derived gap (fired_at - visit.opened_at)  -1.0 hours`.** After the fix, the same probe must show the backdated line **refused**.

**The negative control is load-bearing.** A test that asserts *"an order line that predates its visit is refused"* **must fail** when the trigger is removed — comment out the trigger and watch the test go red. **A test that passes both with and without the trigger proves nothing.**

The assertions, in order:

1. A line on a visit opened `2026-11-30 12:00Z` with `fired_at = 2026-11-30 11:00Z` → **REJECTED**.
2. A line on a visit opened `2026-11-30 12:00Z` with `fired_at = 2026-11-30 12:00Z` → **ACCEPTED** (the boundary — equal is not before).
3. A line on a visit opened `2026-11-30 12:00Z` with `fired_at = 2026-11-30 13:00Z` → **ACCEPTED**.
4. A line with **no** timestamps at all (`status = 'new'`) → **ACCEPTED**. **⚠️ THIS IS THE CASE A BADLY-WRITTEN RULE WOULD REJECT — AND IT IS THE COMMON CASE**, because all three instants default to `None`.
5. ⭐ A line with **`fired_at = NULL`, `ready_at = 11:00Z`, `served_at = NULL`** on a visit opened at 12:00 → **REJECTED**. *(The `COALESCE`-escape case.)*
6. ⭐ A line with **`fired_at = 13:00Z`, `ready_at = NULL`, `served_at = 11:00Z`** on a visit opened at 12:00 → **REJECTED**. *(The latest-instant-escapes case — **the case a `COALESCE`-on-`fired_at` implementation silently allows**.)*
7. A line whose `visit_id` does not exist → the FK refuses it (the trigger's `SELECT` yields NULL and the rule is vacuously true).
8. **No route, service or model outside the trigger changed**: `git diff --stat` shows the trigger module, the tests and `PROJECT_CHARTER.md` only.

**⚠️ THE TRIGGER MUST TEST ALL THREE INSTANTS, NOT ONE.** `COALESCE(NEW.fired_at, NEW.ready_at, NEW.served_at)` picks the earliest in **column** order, not in **time** order — a line with `fired_at = 13:00, ready_at = NULL, served_at = 11:00` would be tested on `fired_at` alone and its `served_at` would escape. **Assertion 6 exists to catch exactly this.** The portable form is three separate comparisons in the trigger body.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venvs on this VPS (sqlmodel 0.0.48 / SQLAlchemy 2.1.6). **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip.** **Do not report the Postgres behaviour as tested.** The comparison must use a **plain comparison** — **not** a `strftime`/`typeof` expression, which is SQLite-only and therefore a dev/prod divergence (feature **453**).

**⚠️ The trigger body is dialect-specific.** `RAISE(ABORT, ...)` is SQLite syntax; Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body. **Write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⚠️ The demand is UNEVIDENCED.** No code writes `OrderItem` at all today, so the defect is **latent**. **But feature 379 is about to create the transition writer**, and that writer will set `fired_at` on every transition. **379 must land first, or in the same PR.**

**⚠️ The gap the implementer must record explicitly:** the trigger reads `visit.opened_at` at insert time. **If `Visit.opened_at` is later rewritten, a line that was valid can become invalid.** The contract's *Open questions* 4 records that **no feature owns `opened_at`'s mutability** and that this slice does not own it either. **The implementer must state whether the trigger fires on `visit` updates, and if not, must record that gap in the commit message.**

## Rollback / feature-removal path

1. Remove the trigger (drop it from the schema-creation path).
2. Remove the tests.
3. Remove the one-line charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. **The one caveat: a row that violates the rule cannot exist while it is in place, so dropping it cannot lose data** — but dropping it re-opens the defect, and any row written in the meantime may violate it.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **Feature 452's three `CHECK` constraints keep working** — they are untouched by this slice and remain exactly as effective.
- **Feature 379's transition log keeps working** — it will again be able to fire a line for a visit that had not opened.
- **Feature 09's ticket aging keeps working** — it will again be able to show a positive wait for a table that had not been seated.
- **Feature 436's active-visit write guard keeps working** — a *different* rule (whether a line may be **added**), and it is unaffected.
- **Features 537, 550, 531 are unaffected** — different columns, different rules.
- **Features 542, 543, 544 are unaffected** — their constraints are *single-table* and never joined to `order_item`.

## Adjacent work (recorded, NOT picked)

- **`Visit.closed_at` vs `Visit.opened_at`** — filed by this same pass as **feature 542**.
- **`bill.paid_at` vs the visit's span** — filed by this same pass as **feature 554**.
- **`stock_entry.at` vs `batch.prepared_at`** — filed by this same pass as **feature 555**.
- **The line's own timestamps' mutability** — whether `fired_at` can be rewritten after the line exists. Feature **542**'s HANDOFF records it: *"the timestamps' own ordering and mutability is a separate question … **Not taken.**"* **Recorded in the contract's *Open questions* 3. It is NOT taken by this slice.**
- **`Visit.opened_at`'s own mutability** — equally rewritable, and no feature owns it. **Recorded in the contract's *Open questions* 4. It is NOT taken by this slice.**
- **Bounding the line's instants from above** — whether a line must be ordered before its visit closes. **Recorded in the contract's *Open questions* 2. It is NOT taken by this slice** — that would decide feature 436's question by side effect.
- **Whether the three cross-table rules land as one mechanism** — recorded in the contract's *Open questions* 5. **Recorded default: three.** They are designed to land together and **must not be merged**.
- **A repair path for already-stored impossible lines** — the contract's *Open questions* 6 records that this slice does **not** migrate data, and that a repair would be a separate change. **Not taken.**
