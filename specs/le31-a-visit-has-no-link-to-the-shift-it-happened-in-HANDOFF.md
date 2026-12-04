# le31-a-visit-has-no-link-to-the-shift-it-happened-in — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/571-le31-a-visit-has-no-link-to-the-shift-it-happened-in-first-party-the-shift-service-is-derivable-only-by-a-timestamp-heuristic-v1-visit-shift-attribution.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `571`
- Slug: `le31-a-visit-has-no-link-to-the-shift-it-happened-in`
- Contract file: `features/571-le31-a-visit-has-no-link-to-the-shift-it-happened-in-first-party-the-shift-service-is-derivable-only-by-a-timestamp-heuristic-v1-visit-shift-attribution.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A visit has no link to the shift it happened in. The shift's service is derivable only by a timestamp heuristic — and three reasonable heuristics give three different answers for the same visit.**

`visit` has eight columns and **not one of them names a shift**. The only foreign keys are `server_id → app_user.id` and `table_id → table_.id`.

**Executed on 2026-12-04 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file, `backend/app/models.py` verbatim), then the FK graph read out of the live database:

```
  visit columns: ['id', 'table_id', 'server_id', 'opened_at', 'closed_at',
                  'party_size', 'adults', 'children']
  a column naming the shift: NONE
  visit's FKs: [('server_id', 'app_user', 'id'), ('table_id', 'table_', 'id')]
  ==> visit reaches shift: NO EDGE. Only via opened_at/closed_at (mutable timestamps).

  shift's outgoing edges: only by_user_id -> app_user.id
  ==> shift reaches NO service entity at all.
```

⭐ **`shift` is the ONLY table in LE31's schema with a money verdict (`opening_float`, `counted_cash`, `variance`) and no relation to any table that records work.** Every other table reaches its neighbours; the shift reaches nobody.

**⭐ AND THREE REASONABLE HEURISTICS DISAGREE. Executed, with a day shift, a night shift that begins exactly when the day shift ends, and one visit straddling the boundary:**

```
  day shift   1: 2026-12-03 08:00:00 .. 2026-12-03 16:00:00
  night shift 2: 2026-12-03 16:00:00 .. 2026-12-04 07:00:00
  visit       1: 2026-12-03 15:30:00 .. 2026-12-03 16:30:00

   day shift: by_close=0  by_open=1  by_overlap=1
   night shift: by_close=1  by_open=0  by_overlap=1
```

⭐ **READ THAT TABLE AGAIN — IT IS THE WHOLE FINDING.** The same visit is counted by the day shift under one heuristic, by the night shift under a second, and by **both** under a third. ⭐ **None of them is wrong. There is no error to find, no exception to raise, no row that looks broken.** The shift's service count is a *choice*, made implicitly, per query, by whoever wrote the query.

**And the consequence:**

```
  day shift: opening_float=100.00 counted_cash=120.00 variance=20.00
  The owner asks: 'which tables did we serve in this shift?'
     day shift / by_close    -> 0 visits
     day shift / by_open     -> 1 visits
     day shift / by_overlap  -> 1 visits
     night shift / by_close    -> 1 visits
     night shift / by_open     -> 0 visits
     night shift / by_overlap  -> 1 visits
```

⭐ **A SHIFT WITH A €20.00 VARIANCE CANNOT EXPLAIN ITS OWN VARIANCE.** The owner's next question after *"the drawer is €20 short"* is always *"which tables did we serve?"* — and the schema's answer depends on which heuristic the reader happened to implement.

⭐ **AND THE CORPUS ALREADY NAMED THE ADJACENT GAP AND DID NOT CLOSE IT.** Feature **391**, line 61, verbatim:

> *"**2. Nothing links a bill or a payment to a shift — in either direction.** The string `shift_id` appears **nowhere** in `backend/app/models.py`."*

⭐ **391 names the BILL and the PAYMENT. It does not name the VISIT.** The visit is the third case, and it is the one the shift's *service* count actually needs.

**The dedup, as a corpus-wide grep over all 1,157 `features/` + `specs/` files:**

| grep | hits | reading |
|---|---|---|
| `shift's (visits\|parties\|covers)` | **0** | **no feature owns this rule** |
| `covers counted per shift` | **0** | no feature asks the question |
| `dwell[^.]{0,50}shift` | **0** | no feature computes a per-shift dwell |
| `visit[^.]{0,50}(belongs to\|is part of\|in\|during)[^.]{0,30}shift` | 2 | **both are feature 405** — the business-day rule, a *different* table's rule |
| `shift_id on visit` | 1 | **feature 391's own statement that nothing links anything to a shift** |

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
| `backend/app/models.py` | **ADD** one field to `class Visit`: `shift_id: int \| None = Field(default=None, foreign_key="shift.id", index=True)` + the docstring quoted in the contract's *Data model*. |
| `backend/tests/test_visit_shift_attribution.py` | **NEW** — the five regression tests in the contract's *Implementation steps*. |
| `PROJECT_CHARTER.md` | **ONE LINE** in §4 recording that a visit belongs to a shift. Quote it in the commit message. |

⭐ **DO NOT TOUCH** `backend/app/routers/` (there is no seat route and this slice does not build one — feature 02 owns the order route, feature 538 the visit write paths), `backend/app/services/` (it does not exist), `backend/app/bot/`, `index.html`, `requirements.txt`.

## Endpoints and contracts added

**None.** This slice adds a column, a rule and tests. It builds **no route and no command**.

⭐ **The seat write path that will populate `shift_id` does not exist yet.** ⭐ **So the column will be `NULL` for every row until it does. That is expected — do not read "the column exists" as "the column is populated", and do not write a backfill for a table that has never been written to.**

## Telegram interaction

**None.** No `/seat_in_shift` command and none is proposed.

## Verification protocol (end-to-end acceptance path)

**Follow `le31-conventions`' verification protocol.** The acceptance path for this slice is:

1. ⭐ **Write the five tests FIRST and watch them FAIL on the unfixed code.** The load-bearing one is `test_the_owning_shift_is_not_derived_from_the_timestamps`: two shifts that **abut**, one visit that **straddles** the boundary, `shift_id` naming the day shift — the read-back must return **the named** shift. ⭐ **If that test passes before the change, the test is wrong.**
2. `test_a_visit_may_name_no_shift` must **PASS** on the fixed code. ⭐ **This is the test that stops a later implementer tightening the rule into "every visit belongs to a shift".**
3. `test_a_visit_opened_before_any_shift_may_name_a_shift` must **PASS** on the fixed code — a visit opened at 06:00 naming the 09:00 shift is **accepted**. ⭐ **This stops the fix from becoming the bound rule that features 542/554/556 already own.**
4. ⭐ **THE NEGATIVE CONTROL IS LOAD-BEARING.** Remove the column, or make the read-back derive membership from `opened_at`/`closed_at`, and confirm the suite flips from green to red. ⭐ **A test that cannot fail proves nothing.**
5. ⭐ **BOTH ENGINES.** The rule must behave identically on SQLite (dev, charter §3.1) and Postgres (prod). ⭐ **Assert the same BEHAVIOUR on both; do not assert the same mechanism.**

### ⭐ THE NULL-SEMANTICS TRAP (feature 91's shape — re-stated because it will bite)

In SQL three-valued logic, a `CHECK` evaluating to `UNKNOWN` **PASSES**. ⭐ **And a `CHECK` in SQLite cannot reference another table at all.** So the edge is a `FOREIGN KEY` (which needs feature 427's `PRAGMA foreign_keys=ON`) and **the rule about which shift is a business rule carried by the write path and a test** — exactly as feature 436 concluded for the same class of rule.

## Rollback / feature-removal path

- **Drop the column** (`ALTER TABLE visit DROP COLUMN shift_id` on a fresh DB; SQLite supports this from 3.35) and delete the test file and the charter line.
- **Fully reversible.** The column is nullable with a default of `NULL`, so no existing row is affected and no data migration is required.
- ⭐ **LE31 has never run a visit write path, so there is no historical data to preserve.** ⭐ **Do not write a backfill.**

## What remains safe if removed

- Everything. Today's behaviour is exactly restored.
- ⭐ **The defect is LATENT today** — the parent grepped the whole shipped `index.html`: it contains **no** `shift`, **no** `Shift`, **no** `variance`, **no** `opening_float` and **no** `counted_cash`. Nothing is corrupted; this closes a hole before it is used.

## Adjacent work (recorded, NOT picked)

| rule | owner | disposition |
|---|---|---|
| the `Shift`↔`Payment` **money** edge | feature **391** | ⭐ **OWNED — this slice is the shift's *service* membership, a different edge** |
| **`batch.shift_id`** — the batch's owning shift | **feature 569, this pass's pick A** | ⭐ **OWNED — two tables, two columns, two owners, one shared rule. Read it first; it establishes the pattern.** |
| **`order_item.served_at` vs `visit.closed_at`** | **feature 570, this pass's pick B** | ⭐ **OWNED — a separate slice, a separate owner** |
| the business-day boundary | feature **405** | ⭐ **OWNED — do not redefine the service day. 405 already records that a visit and a shift disagree about midnight.** |
| `visit.opened_at`'s mutability | feature **566** | OWNED |
| `shift.opened_at`'s mutability | feature **567** | OWNED |
| `visit.closed_at` vs `visit.opened_at` | feature **542** | OWNED |
| `bill.paid_at` vs the visit's span | feature **554** | OWNED |
| the shift close route and the variance derivation | feature **426** | OWNED |
| `avg dwell`'s population rule | feature **428** | OWNED |
| the owner-facing shift recap surface | feature **69** | OWNED |
| `PRAGMA foreign_keys` on SQLite | feature **427** | ⭐ **ORDERING: 427 must land FIRST, or in the same PR, or the FK is declared but unenforced** |
| **`visit.closed_at`'s own mutability** | — | ⭐ **RECORDED, NOT PICKED — NO FEATURE OWNS IT. The strongest candidate for a future pass.** |
| **a visit's owning shift** | — | **⭐ PICKED — this slice** |

⭐ **WARNING — the recorded item interacts.** This slice's rule is checkable, but **the value it checks against (`visit.closed_at`) is itself writable** and no feature owns that. ⭐ **A later pass must pick that up. This one does not take it, and says so here so the two are not confused.**
