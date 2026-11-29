# le31-an-order-line-course-can-be-rewritten-after-the-line-exists-first-party-the-kitchen-ticket-course-is-not-recorded-and-the-batch-it-points-at-can-be-rewritten-too-v1-order-line-course-immutability — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/550-le31-an-order-line-course-can-be-rewritten-after-the-line-exists-first-party-the-kitchen-ticket-course-is-not-recorded-and-the-batch-it-points-at-can-be-rewritten-too-v1-order-line-course-immutability.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `550`
- Slug: `le31-an-order-line-course-can-be-rewritten-after-the-line-exists-first-party-the-kitchen-ticket-course-is-not-recorded-and-the-batch-it-points-at-can-be-rewritten-too-v1-order-line-course-immutability`
- Contract file: `features/550-le31-an-order-line-course-can-be-rewritten-after-the-line-exists-first-party-the-kitchen-ticket-course-is-not-recorded-and-the-batch-it-points-at-can-be-rewritten-too-v1-order-line-course-immutability.md`
- Bucket: **v1**
- Linear parent: **see *Linear status* below.**
- Linear sub-issue: **see *Linear status* below.** **Label `Feature`; project `le31 Research` (P-HMM-1).**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**This slice is the one feature 537 asked for.** Feature **537** (`le31-an-order-line-s-dish-can-be-swapped-after-the-line-exists…`) found the gap, proved it by execution, named the mechanism, and left the slice unwritten. Its HANDOFF, verbatim:

> *"`menu_item.photo_url`, `menu_item.is_prepared`, `batch.photo_url`, `batch.notes`, `batch.qty_start` — all rewritable, **0** corpus hits for the mutation. **Recorded here so the next pass files it**"*

and:

> *"`order_item.course` — the line's course (`appetizer / main / dessert`) is **equally rewritable** after the line exists, and it is **not** covered by the sweep either"*

**⭐ A corpus's own number can be stale, so the parent re-proved it by execution on 2026-11-29.** Built LE31's real schema from `backend/app/models.py` via `SQLModel.metadata.create_all`, seeded it, then ran the mutations:

```
menu_item.photo_url      rowcount=1  ACCEPTED
menu_item.is_prepared    rowcount=1  ACCEPTED
batch.notes              rowcount=1  ACCEPTED
batch.qty_start          rowcount=1  ACCEPTED
order_item.course        rowcount=1  ACCEPTED
```

**Five of five accepted.** And the states afterwards:

```
menu_item  id=1 is_prepared=0 photo_url=None
batch      id=1 qty_start=999 qty_remaining=10 notes='re-done'
order_item id=1 qty=2 course='dessert' status='new'
```

**The order line was ordered as a `main` and is now a `dessert`, with nothing recording the change.**

**⭐ FOUR THINGS MUST NOT BE CONFUSED WITH THIS, and the corpus says so in its own words:**

| rule | column | owner |
|---|---|---|
| the order line's **dish** can be swapped | `order_item.menu_item_id` | **feature 537** — filed |
| the **prepared count** is derived, not stored | `batch.qty_remaining` | **features 374 / 471** — filed |
| the ledger is append-only | `StockEntry` | **feature 421** — filed |
| the order line's **course** can change | `order_item.course` | **THIS SLICE** |

⭐ **Feature 483 — the strongest near-neighbour — puts `OrderItem.course` explicitly out of scope**, verbatim: *"A course or sequencing model, `OrderItem.course`, or any course table — feature **430**'s recorded charter-silence decision."*

**The single sentence this feature exists to make true:** *a kitchen ticket that says "main" and a ledger that says "999 prepared" cannot both be the truth — unless somebody recorded that one of them changed.*

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**: `SQLModel.metadata.create_all` on a throwaway SQLite file from the repository's own `backend/app/models.py`, one seeded table / user / two menu items / batch / visit / order line, then five `UPDATE`s — **all accepted, `rowcount=1` each** — followed by a read-back of the resulting states.

**Confidence: high** for the defect (the probe is re-runnable; the numbers are in the contract). **INFERRED for priority** — the columns are not rewritten by any shipped write path today (the shipped surface writes only `Visit` rows), so **the defect is latent**.

**The finding shapes present:** omission (no record of a change that the domain treats as meaningful), contradiction (the batch's `qty_start` and `qty_remaining` now state two different prepared counts), and unenforced mechanism (a domain rule — "a prepared batch's count does not change silently" — that the corpus has already written five times for other columns and never carried through to these).

## Mandatory LE31 skill list (load these first)

External coding agent MUST load before starting:

1. `le31-conventions` (project invariants + the seven-check gate).
2. `le31-v1-feature-pattern` (canonical contract shape + slicing rules).
3. `le31-handoff-spec` (frozen-contract discipline; mirror contract back).
4. `le31-daily-research` (this pick came from the daily brainstorm job).
5. `le31-feature-pipeline` (so the agent understands how this slice will be sequenced after it ships).

If the destination repo does not yet ship these skills, request them from the research-side Hermes instance before writing code.

## Files the slice touches

- `backend/app/models.py` — ⭐ **the rule on the named columns.** Depending on *Implementation steps* 2, this may be an app-layer guard rather than a schema change. **The implementer records which.**
- `backend/tests/test_order_line_course_immutability.py` (NEW) — the regression test.
- Possibly the write path that would perform a legitimate correction — ⭐ **only** if the implementer chooses the app-layer route. **Record which.**

**Do NOT touch:** `order_item.menu_item_id` (feature **537**), `batch.qty_remaining` (features **374 / 471**), `stock_entry`'s write path (feature **421**), `order_item`'s transition log (feature **379**), `visit.party_size` / `table_id` / `server_id` (features 533 / 538 / 539), `menu_item.name` / `category` (458 / 431), `table_.label` / `section` / `(x, y)` (455 / 460 / 520), `PROJECT_CHARTER.md`.

**Do NOT add:** a new table, a migration (§3.2's v1 policy is `init_db()`), a `course` enum or course table (feature **430**'s recorded charter-silence decision, per 483's *Out of scope*), an availability flag, a status column.

⭐ **Do NOT make `menu_item.is_prepared` immutable.** It is a *capability* flag whose value legitimately changes when the kitchen re-prepares a dish — features 397 / 398 / 438 own that semantic. **The contract's *Open questions* 2 records the exclusion.** ⭐ **Do NOT make `menu_item.photo_url` or `batch.photo_url` immutable either** — they are catalogue / preparation metadata, not a record of what was ordered or prepared (*Open questions* 4).

## Endpoints and contracts added

**None.** This slice changes **what the schema and the write path guarantee**, not what the API exposes.

## Telegram interaction

**None written by this slice.** `order_item.course` is a *kitchen ticket* field — the ticket sent to the cook is built from the order line's course. ⭐ **The implementer must state whether a recorded course change becomes visible to the cook**, because a ticket printed before the change and one printed after it are different tickets. **No Telegram code is written here.**

## Verification protocol (end-to-end acceptance path)

1. **Pre-flight**: load all five mandatory LE31 skills; confirm the contract file matches the frozen identifiers above; confirm features **374 / 379 / 421 / 471 / 483**'s status and sequence accordingly.
2. **⭐ THE FAILING TEST FIRST.** Write the regression test **before** the fix and **watch it fail.** The parent's measured pre-fix baseline on 2026-11-29: **`UPDATE order_item SET course = 'dessert'` and `UPDATE batch SET qty_start = 999` are both ACCEPTED (`rowcount=1`).**
3. **⭐ THE NEGATIVE CONTROL — the test must have failed.** Record the failure output in the PR description. **A test that has never failed has not been tested.**
4. **The regression table** — this is the acceptance criterion:

   | scenario | write | expected |
   |---|---|---|
   | rewrite an order line's `course` after it exists | `UPDATE order_item SET course='dessert'` | **refused, or recorded with the original retained** |
   | rewrite a batch's `qty_start` after it exists | `UPDATE batch SET qty_start=999` | **refused, or routed to the ledger** |
   | rewrite a batch's `notes` after it exists | `UPDATE batch SET notes='re-done'` | **refused, or recorded** |
   | rewrite `menu_item.is_prepared` | `UPDATE menu_item SET is_prepared=0` | **ALLOWED** — *not* in scope (Open questions 2) |
   | a legitimate correction | the implementer's recorded path | **succeeds, and the original value is retained** |
   | the ledger after a corrected `qty_start` | `SELECT SUM(qty_delta) FROM stock_entry` | **consistent with the corrected count** |

5. **⭐ THE COUNT CHECK.** Re-run the parent's probe (`probe_pick3.py`) after the change and confirm it prints **`PASS: 8 FAIL: 0`** — **the same count as the baseline.** ⭐ **A re-run that prints FEWER checks means something crashed silently** — the probe's check count is the load-bearing signal, not its exit code alone.
6. **The three-numbers check.** After the rule, assert that the batch can never present two different prepared counts: `qty_start` vs `qty_remaining` vs `SUM(stock_entry.qty_delta)`. **The parent's measured pre-fix disagreement was 999 / 10 / −3.**
7. **The ticket check.** ⭐ **If a course correction is recorded rather than refused, assert the ORIGINAL course is still retrievable** and that the recorded change names it. **The LE31 quality bar is "reported, never repaired."**
8. **Regression** — features 374, 379, 421, 471, 483, 537, 430 must be unaffected. **Note for 421:** the `batch.qty_start` correction **routes through** 421's append-only write path — **this slice must not modify 421's path; it must use it.**
9. **End-to-end** — seat a party, order a main, fire it to the kitchen, and confirm the ticket carries the course as ordered; then attempt a course rewrite and confirm the attempt is refused or recorded with the original intact.

## Rollback / feature-removal path

- Remove the rule from `backend/app/models.py` (or the guard from the write path).
- Remove `backend/tests/test_order_line_course_immutability.py`.
- ⚠️ **Rolling back requires the same migration work as applying it** if a schema-level rule was chosen. **Record the prod-migration step in the PR description**, per §3.2's stated v1 policy.
- **No data loss** if the rule only refuses writes. ⭐ **If a recorded-correction mechanism was added, rolling back leaves recorded correction rows behind — record that.**
- **The ledger rows written by legitimate corrections are NOT rolled back** — they are append-only by design (feature **421**).

## What remains safe if removed

- The columns may again be rewritten silently — **which is the defect.** Do not describe the removal as neutral.
- **The order line's dish** (feature 537) and the ledger (feature 421) are unaffected by this slice's removal.

## Adjacent work (recorded, NOT picked)

- **`menu_item.photo_url` and `batch.photo_url`** — recorded in the contract's *Open questions* 4 as **excluded**: catalogue / preparation metadata, not a record of what was ordered or prepared. **Recorded so a later pass does not re-pick them.**
- **`menu_item.is_prepared`** — recorded in the contract's *Open questions* 2 as **excluded**: the value legitimately changes when the kitchen re-prepares. **Recorded so a later pass does not re-pick it.**
- **`batch.prepared_at`** — feature **543**'s *Open questions* 3 records it as equally rewritable and explicitly **not** owned by 543. **Not picked here:** a different column-pair, and the same *mechanism*; if a later pass wants it, it is a one-line extension of this slice's rule. **Recorded.**
- **`visit.opened_at`** — feature **542**'s *Open questions* 5 records it as equally rewritable and explicitly not owned. **Not picked here.**
- **`shift.opened_at`** — feature **544**'s *Open questions* 4, same shape. **Not picked here.**
- **`order_item.course` as a *course model*** — feature **430**'s recorded charter-silence decision, per 483's *Out of scope*. **Not picked, and not touched:** this slice makes the existing free-text column immutable-after-creation; **it does not introduce a course enum, a course table, or a sequencing model.**
- **A course correction path that reaches the cook** — recorded in *Verification protocol* step 7. **Not picked** as a separate slice; the implementer states the answer inside this one.
