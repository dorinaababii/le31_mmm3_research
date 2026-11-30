# le31-a-ledger-row-can-be-stamped-before-the-batch-it-records-was-prepared — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/555-le31-a-ledger-row-can-be-stamped-before-the-batch-it-records-was-prepared-first-party-the-sale-is-of-food-that-was-not-yet-made-v1-ledger-row-instant-constraint.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `555`
- Slug: `le31-a-ledger-row-can-be-stamped-before-the-batch-it-records-was-prepared`
- Contract file: `features/555-le31-a-ledger-row-can-be-stamped-before-the-batch-it-records-was-prepared-first-party-the-sale-is-of-food-that-was-not-yet-made-v1-ledger-row-instant-constraint.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; project `le31 Research` (P-HMM-1).**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The stock ledger can record a sale of food that was not yet made.**

`StockEntry.batch_id` is a foreign key to `batch.id`, and the ledger row carries its own instant (`at`). The batch carries its preparation instant (`prepared_at`). **Nothing relates the two.** The schema has **zero `CHECK` constraints** across all ten tables.

**Why this one matters more than a routine constraint addition — feature 374 makes it worse:**

Feature **374** is about to **remove** `Batch.qty_remaining` and replace every read with `SUM(stock_entry.qty_delta) WHERE batch_id = X`. **The ledger IS the stock.** So a misdated ledger row is not a cosmetic problem — after 374 lands, it is **indistinguishable from a real sale**, because the derivation reads the sum and the sum says a portion was sold.

**Seven things must not be confused with it, and the corpus says so itself:**

| rule | mechanism | owner |
|---|---|---|
| the ledger's **append-only** invariant | a linter rule + a DB delete guard | **features 421 / 470** |
| the ledger's **actor** (`by_user_id`) | a foreign key | **feature 417** |
| where a ledger row may be **written** | a write-path rule | **feature 421** |
| a ledger row's batch and line must name the **same dish** | a write-path rule | **feature 441** |
| **deriving** `qty_remaining` from the ledger | removing a column | **feature 374** |
| `expires_at ≥ prepared_at` (the batch's own window) | a `CHECK` constraint | **feature 543** |
| **a ledger row stamped before its batch was prepared** | **a database-level rule** | **THIS SLICE** |

**⚠️ The one thing that can go wrong here is filing a duplicate of 421 or 470.** 421 owns *where a row may be written*; 470 owns *that a row may not be deleted or updated*. **Neither says the row's instant may be impossible relative to the batch it records.**

**⭐ And the corpus recorded this instance THREE TIMES, in three different files, and picked it ZERO times.** Feature **543**'s *Open questions* 4:

> *"**Does the same rule apply to `StockEntry.at` versus the batch's `prepared_at`?** A ledger row stamped before its batch was prepared is the same class of defect on a different table, and feature **417** owns the ledger's actor and feature **421** owns where the row may be written. **It is recorded here and NOT taken by this slice.**"*

Feature **543**'s HANDOFF:

> *"**`stock_entry.at` vs `batch.prepared_at`** … **Recorded in the contract's *Open questions* 4. Not taken.**"*

Feature **542**'s HANDOFF:

> *"**`stock_entry.at` vs `batch.prepared_at`** — the same class on the ledger. Feature **417** owns the actor and **421** owns where the row may be written. **Not taken.**"*

**Three recordings, one answer: not taken. This is the most-recorded unpicked instance in the corpus's timestamp family.**

**The single sentence this feature exists to make true:** *a portion was not sold before it was made.*

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**: `SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with one menu item, one server, and one batch prepared `2026-11-30 09:00Z` expiring `2026-11-30 21:00Z`.

A `StockEntry` with `at = 2026-11-30 03:00:00`, `qty_delta = -1`, `reason = 'sale'` against that batch was **ACCEPTED**. The probe then read back **two numbers that must agree**, and they disagreed:

| what | value | should say |
|---|---|---|
| the entry's age relative to its batch, `entry.at − batch.prepared_at` | **−6.0 hours** | ≥ 0 |
| the batch's own `SUM(qty_delta)` | **−1** | the batch has a sale — **and it was sold before it existed** |
| the batches the FEFO query finds at 12:00 | **0** | 1 — the batch was prepared at 09:00 and holds stock |

The re-runnable probe is `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_final.py` (Pick B section).

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). **INFERRED for priority** — no code writes `stock_entry` at all today (feature **470** records that `StockEntry(` is constructed zero times outside its own class declaration), so the defect is **latent**.

**The finding shapes present:** omission (no ordering rule where one is needed), the **seventh shape** (a covered concept — 421's write path, 470's delete guard, 374's derivation, 543's batch window — with an uncovered **instance** — the row's instant against its batch), **upstream-of-filed-work** (374 will make the misdated row indistinguishable from a real sale), the **two-numbers-that-must-agree** family, and the **cross-table** family (**the first cross-table timestamp rule in LE31**).

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/413-le31-database-triggers-…md` BEFORE choosing the mechanism** — it is the corpus's authority on database triggers and the precedent for the trigger family this slice may use. **And read `features/453-le31-sqlite-silently-drops-the-utc-offset-…md`** — it is the authority on the SQLite `DATETIME` offset behaviour this comparison sits on. **And read `features/543-le31-a-batch-can-expire-before-it-was-prepared-…md`** — it is the sibling slice AND the file that recorded this exact instance in its *Open questions* 4.

## Files the slice touches

- **A new module that creates the trigger** — the trigger must be created alongside the schema. **⚠️ Read feature 413 first for where the project puts its trigger DDL**; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.
- **Tests** — the regression tests listed in the contract's *Verification protocol*, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that a ledger row cannot predate the batch it records.

**⚠️ Do NOT add a `CHECK` with a subquery.** SQLite does not permit a subquery inside a `CHECK` constraint; Postgres does, with a different guarantee. **The portable form is a trigger.**

**⚠️ Do NOT denormalise `batch.prepared_at` onto `stock_entry`.** That would make a plain intra-row `CHECK` possible, but it creates a **second copy of another table's fact** — exactly the shape feature **471** filed against `Batch.qty_remaining`. The contract's *Open questions* 1 records the rejection and the reason; if the owner overrides it, **the drift risk must be recorded in the commit message.**

**⚠️ Do NOT touch `qty_remaining` and do NOT touch `qty_start`.** Feature **374** owns both — 374 removes `qty_remaining`, and its *Open questions* 1 asks whether `qty_start` survives. **That question is not answered here.**

**NOT touched:** `backend/app/models.py` (**no column changes** — `stock_entry.batch_id` is already a foreign key and `at` is already `NOT NULL` via its `default_factory`), `index.html` (feature **08**'s scope; a thirteen-way collision zone — features 465/466/467/474/475/476/484/487/489/509/511/516 and this corpus's other UI owners), `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `backend/app/services/` (does not exist), and every file outside the trigger module, the tests and `PROJECT_CHARTER.md`.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses. **⚠️ Do not add a writer to produce it** — feature **421** owns the ledger's write path and its linter, and 421 must land first or in the same PR.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched — a ledger row's instant is a fact about the row, not a cook-side command.

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-brainstorm-2026-11-30-scripts/_probe_final.py` (Pick B section). **Before the fix it prints `B1 stock_entry.at 6 hours BEFORE batch.prepared_at  ACCEPTED` and `B4 FEFO query at 12:00 finds batches for this dish  0`.** After the fix, the same probe must show the backdated entry **refused** and the FEFO query finding the batch.

**The negative control is load-bearing.** A test that asserts *"a ledger row stamped before its batch was prepared is refused"* **must fail** when the trigger is removed — comment out the trigger and watch the test go red. **A test that passes both with and without the trigger proves nothing.**

The assertions, in order:

1. A `StockEntry` for a batch prepared `2026-11-30 09:00Z` with `at = 2026-11-30 03:00Z` → **REJECTED**.
2. A `StockEntry` for a batch prepared `2026-11-30 09:00Z` with `at = 2026-11-30 09:00Z` → **ACCEPTED** (the boundary — equal is not before).
3. A `StockEntry` for a batch prepared `2026-11-30 09:00Z` with `at = 2026-11-30 10:00Z` → **ACCEPTED**.
4. A `StockEntry` with the **default** `at` (now) for a batch prepared today → **ACCEPTED**. **⚠️ THIS IS THE CASE A BADLY-WRITTEN RULE WOULD REJECT — AND IT IS THE COMMON CASE**, because `at` defaults to `utcnow`.
5. A `StockEntry` whose `batch_id` does not exist → the FK refuses it (the trigger's `SELECT` yields NULL and the rule is vacuously true).
6. **No route, service or model outside the trigger changed**: `git diff --stat` shows the trigger module, the tests and `PROJECT_CHARTER.md` only.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venvs on this VPS (sqlmodel 0.0.48 / SQLAlchemy 2.1.6). **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip.** **Do not report the Postgres behaviour as tested.** The comparison must use a **plain comparison** — **not** a `strftime`/`typeof` expression, which is SQLite-only and therefore a dev/prod divergence (feature **453**).

**⚠️ The trigger body is dialect-specific.** `RAISE(ABORT, ...)` is SQLite syntax; Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body. **Write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⚠️ The demand is UNEVIDENCED.** No code writes `stock_entry` at all today, so the defect is **latent**. **But feature 374 will make it materially worse**, because the ledger derivation it introduces reads the sum and cannot tell a misdated row from a real sale. **374 must land first, or in the same PR.**

**⚠️ The gap the implementer must record explicitly:** the trigger reads `batch.prepared_at` at insert time. **If `Batch.prepared_at` is later rewritten, a ledger row that was valid can become invalid.** The contract's *Open questions* 3 records that **no feature owns `prepared_at`'s mutability** and that this slice does not own it either. **The implementer must state whether the trigger fires on `batch` updates, and if not, must record that gap in the commit message.**

## Rollback / feature-removal path

1. Remove the trigger (drop it from the schema-creation path).
2. Remove the tests.
3. Remove the one-line charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. **The one caveat: a row that violates the rule cannot exist while it is in place, so dropping it cannot lose data** — but dropping it re-opens the defect, and any row written in the meantime may violate it.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **`StockEntry.at` remains exactly as it is** — the same bare timestamp, with the same defect. **The defect returns with the feature; the slice only ever made it impossible to exercise.**
- **Feature 421's linter keeps working** — it will again be able to pass a row that was never possible.
- **Feature 470's delete guard keeps working** — the row still cannot be deleted or updated; only its *instant* is unconstrained again.
- **Feature 374's derivation keeps working** — it will again be able to read a misdated row as a real sale.
- **Feature 543's `ck_batch_expires_after_prepared` keeps working** — it is a *single-table* constraint and never joined to `stock_entry`.
- **Features 417, 441, 445, 404, 447, 385 are unaffected** — a different rule, a different column or a different table.

## Adjacent work (recorded, NOT picked)

- **`Visit.closed_at` vs `Visit.opened_at`** — filed by this same pass as **feature 542**.
- **`bill.paid_at` vs the visit's span** — filed by this same pass as **feature 554**.
- **`order_item`'s instants vs `visit.opened_at`** — filed by this same pass as **feature 556**.
- **`Batch.prepared_at`'s own mutability** — equally rewritable, and no feature owns it. **Recorded in the contract's *Open questions* 3. It is NOT taken by this slice.**
- **Bounding `at` from above** — whether a ledger row must be stamped before its batch expires. **Recorded in the contract's *Open questions* 2. It is NOT taken by this slice** — it would overlap feature 447's write-path precondition and feature 404's predicate.
- **`stock_entry.at` vs `visit.opened_at`** — a sale of a dish ordered before the party sat down is the same class on a third table. **Recorded in the contract's *Open questions* 5. Not taken** — that instance is filed by this same pass as **feature 556**.
- **A repair path for already-stored misdated ledger rows** — the contract's *Open questions* 4 records that this slice does **not** migrate data, and that a repair would be a separate change. **Not taken.**
