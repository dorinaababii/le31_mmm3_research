# le31-a-batch-has-no-link-to-the-shift-it-was-prepared-in — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/569-le31-a-batch-has-no-link-to-the-shift-it-was-prepared-in-first-party-the-owning-shift-is-derivable-only-by-a-timestamp-heuristic-v1-batch-shift-attribution.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `569`
- Slug: `le31-a-batch-has-no-link-to-the-shift-it-was-prepared-in`
- Contract file: `features/569-le31-a-batch-has-no-link-to-the-shift-it-was-prepared-in-first-party-the-owning-shift-is-derivable-only-by-a-timestamp-heuristic-v1-batch-shift-attribution.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A batch has no link to the shift it was prepared in. The owning shift is derivable only by a timestamp heuristic — and the heuristic cannot answer the cases it is asked about.**

`batch` has eight columns and **not one of them names a shift**. The only foreign key is `menu_item_id → menu_item.id`.

**Executed on 2026-12-04 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file, `backend/app/models.py` verbatim), then the FK graph read out of the live database:

```
  batch columns: ['id', 'menu_item_id', 'qty_start', 'qty_remaining', 'prepared_at',
                  'expires_at', 'photo_url', 'notes']
  a column naming the shift: NONE
  batch's FKs: [('menu_item_id', 'menu_item', 'id')]
  --> batch reaches shift: NO EDGE. Only via prepared_at (a timestamp heuristic).

  shift's outgoing edges: only by_user_id -> app_user.id
  ==> shift reaches NO other table in the database.
```

**And the heuristic, executed:**

```
  shift 1: opened 2026-12-03 23:00:00 closed 2026-12-04 07:00:00
  batch 1 prepared_at 2026-12-03 23:30:00
  batch 2 prepared_at 2026-12-04 02:00:00

  heuristic (prepared_at BETWEEN opened_at AND closed_at) -> 2 batches: [1, 2]

  second shift 2: opened 2026-12-04 08:00:00 closed 2026-12-04 16:00:00
   heuristic for shift 1 -> 2 batches [1, 2]
   heuristic for shift 2 -> 0 batches []
```

⭐ **THE SHIFT IS THE ONLY ACCOUNTABILITY UNIT LE31 HAS — `opening_float`, `counted_cash`, `variance` — and it reaches exactly one table: `app_user`.** Every other table reaches its neighbours. The shift reaches nobody.

⭐ **AND THE CORPUS ALREADY WROTE THIS SENTENCE AND DECLINED IT.** `features/445-le31-batch-has-no-preparer.md` line 247, verbatim:

> *"**The batch has no link to the shift it was prepared in.** The shift is derivable from `prepared_at` only by a time heuristic, which is wrong across a midnight service. **Recorded, not picked** — adding `shift_id` would be a second column with its own semantics, and the one-column feature should not grow."*

**A corpus-wide grep over all 1,155 `features/` + `specs/` files returns `batch belongs to` → 0 hits, `time heuristic` → 1 hit (that line, and nothing else).** Nothing since has picked it up.

**⭐ THE RULE TO WRITE IS NAMING, NOT A BOUND.** This is **not** a "the timestamp must be inside the window" rule — feature **568** owns `batch.prepared_at`'s mutability, filed the same day. The rule is: **the batch names its shift.** The timestamp becomes *evidence*, not *identity*.

## LE31 feature-gate verdict (recorded)

- **Bucket:** v1.
- **Gate:** `build`.
- **Evidence class:** **OBSERVED** — proven by EXECUTION against LE31's real schema, not by reading.

## Mandatory LE31 skill list (load these first)

1. `le31-conventions`
2. `le31-v1-feature-pattern`
3. `le31-handoff-spec`
4. `le31-backend`
5. `le31-data`

## Files the slice touches

| file | change |
|---|---|
| `backend/app/models.py` | **ADD** one field to `class Batch`: `shift_id: int \| None = Field(default=None, foreign_key="shift.id", index=True)` + the docstring quoted in the contract's *Data model*. |
| `backend/tests/test_batch_shift_attribution.py` | **NEW** — the five regression tests in the contract's *Implementation steps*. |
| `PROJECT_CHARTER.md` | **ONE LINE** in §4 recording that a batch is attributed to the shift that prepared it. Quote it in the commit message. |

⭐ **DO NOT TOUCH** `backend/app/routers/` (there is no batch router and this slice does not build one), `backend/app/services/` (it does not exist), `backend/app/bot/`, `index.html`, `requirements.txt`.

## Endpoints and contracts added

**None.** This slice adds a column, a rule and tests. It builds **no route and no command** — the batch write paths (feature 03's `/start_today` flow and feature 543) are other features' work.

⭐ **The two write paths that will populate `shift_id` do not exist yet. The parent verified `Batch(` is constructed only by its own class declaration.** So the column will be `NULL` for every row until those paths land. ⭐ **That is expected and correct — do not read "the column exists" as "the column is populated", and do not write a backfill for a table that has never been written to.**

## Telegram interaction

**None.** No `/prepared_in_shift` command and none is proposed.

## Verification protocol (end-to-end acceptance path)

**Follow `le31-conventions`' verification protocol.** The acceptance path for this slice is:

1. ⭐ **Write the five tests FIRST and watch them FAIL on the unfixed code.** The load-bearing one is `test_the_owning_shift_is_not_derived_from_prepared_at`: two shifts whose windows **overlap**, one batch prepared inside both, `shift_id` naming one of them — the read-back must return **the named** shift. ⭐ **If that test passes before the change, the test is wrong.**
2. `test_a_batch_may_name_no_shift` must **PASS** on the fixed code. ⭐ **This is the test that stops a later implementer tightening the rule into "every batch belongs to a shift".**
3. `test_a_batch_prepared_outside_every_window_may_name_a_shift` must **PASS** on the fixed code — a batch prepared at 05:00 naming the 09:00 shift is **accepted**. ⭐ **This stops the fix from becoming the bound rule that feature 568 already owns.**
4. ⭐ **THE NEGATIVE CONTROL IS LOAD-BEARING.** Re-instate the defect — remove the column, or make the read-back derive membership from `prepared_at` — and confirm the test suite flips from green to red. ⭐ **A test that cannot fail proves nothing.**
5. ⭐ **BOTH ENGINES.** The rule must behave identically on SQLite (dev, charter §3.1) and Postgres (prod). ⭐ **Assert the same BEHAVIOUR on both; do not assert the same mechanism.** ⚠️ **Note that SQLite's `CHECK` cannot reference another table — so this rule is a `FOREIGN KEY` (which needs feature 427's `PRAGMA foreign_keys=ON`) plus a business rule carried by the write path and the test.**

### ⭐ THE NULL-SEMANTICS TRAP (feature 91's shape — re-stated because it will bite)

In SQL three-valued logic, a `CHECK` evaluating to `UNKNOWN` **PASSES**. ⭐ **And a `CHECK` in SQLite cannot reference another table at all.** So the membership rule is **not** a `CHECK`; it is a `FOREIGN KEY` for the edge and a written rule plus a test for the semantics.

## Rollback / feature-removal path

- **Drop the column** (`ALTER TABLE batch DROP COLUMN shift_id` on a fresh DB; SQLite supports this from 3.35) and delete the test file and the charter line.
- **Fully reversible.** The column is nullable with a default of `NULL`, so no existing row is affected and no data migration is required.
- ⭐ **LE31 has never run a batch write path, so there is no historical data to preserve.** ⭐ **Do not write a backfill** — "we will clean up the old rows" is a sentence that has never been true of this repo.

## What remains safe if removed

- Everything. Today's behaviour is exactly restored.
- ⭐ **The defect is LATENT today** — no shipped code writes a batch (the parent grepped the whole shipped `index.html`: it contains no `batch`, no `Batch`, no `qty_remaining` and no `StockEntry` at all). Nothing is corrupted; this closes a hole before it is used.

## Adjacent work (recorded, NOT picked)

| rule | owner | disposition |
|---|---|---|
| `batch.prepared_at`'s mutability | **feature 568** (filed the same day) | ⭐ **OWNED — read it first; do not write a second `batch` immutability rule** |
| the batch's **preparer** (`prepared_by_user_id`) | feature **445** | ⭐ **OWNED — do not add it here** |
| the shift's **cash** membership (`Payment.shift_id`) | feature **391** | ⭐ **OWNED — this slice is the shift's *stock* membership, a different edge** |
| `batch.expires_at` vs `batch.prepared_at` | feature **543** | OWNED |
| `shift.opened_at`'s mutability | feature **567** | OWNED |
| the shift close route and the variance derivation | feature **426** | OWNED |
| the business-day boundary | feature **405** | OWNED — do not redefine the service day |
| `batch.qty_remaining`'s derivation | feature **374** | OWNED |
| the ledger's append-only rule | features **421**, **470** | OWNED |
| `PRAGMA foreign_keys` on SQLite | feature **427** | ⭐ **ORDERING: 427 must land FIRST, or in the same PR, or the FK is declared but unenforced** |
| **the batch's owning shift** | — | **⭐ PICKED — this slice** |
