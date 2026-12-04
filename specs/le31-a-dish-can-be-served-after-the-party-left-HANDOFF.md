# le31-a-dish-can-be-served-after-the-party-left — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/570-le31-a-dish-can-be-served-after-the-party-left-first-party-order-item-served-at-is-unconstrained-against-visit-closed-at-v1-order-line-served-at-visit-closed-at.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `570`
- Slug: `le31-a-dish-can-be-served-after-the-party-left`
- Contract file: `features/570-le31-a-dish-can-be-served-after-the-party-left-first-party-order-item-served-at-is-unconstrained-against-visit-closed-at-v1-order-line-served-at-visit-closed-at.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A dish can be served after the party left. `OrderItem.served_at` is unconstrained against `Visit.closed_at`.**

**Executed on 2026-12-04 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file, `backend/app/models.py` verbatim):

```
=== C: a line served AFTER the visit was closed ===
  visit.closed_at = 2026-12-04 07:04:43.151866
  line.served_at  = 2026-12-04 12:04:43.151866  (5 h AFTER the visit closed)
  ==> ACCEPTED. The dish was 'served' 5 hours after the party left.
  The row's own sequence (fired<=ready<=served) still holds -- the gap is to the VISIT.

  tables with a CHECK constraint: 0 of 10
```

⭐ **THE SCHEMA HAS ZERO `CHECK` CONSTRAINTS ACROSS ALL TEN TABLES.** There is no mechanism of any kind that could carry this rule.

⭐ **AND THE CORPUS OWNS HALF OF A RULE AND NOT THE OTHER HALF.** Feature **556** owns *"an order line cannot predate its visit"* — `order_item.fired_at` against `visit.opened_at`. ⭐ **That is the line's START against the visit's START. This slice is the line's END against the visit's END.**

⭐ **And feature 556's own *Out of scope* enumerates the sibling pairs it did NOT take, verbatim:**

> *"**`Visit.closed_at` vs `Visit.opened_at`.** That is **feature 542**. **`Batch.expires_at` vs `Batch.prepared_at`.** That is **feature 543**. **`Bill.paid_at` vs the visit's span.** That is **feature 554**. **Do not bundle any of them.**"*

**Three pairs are enumerated. `OrderItem.served_at` vs `Visit.closed_at` is not among them — and it is the fourth member of the same family, on the table the family started on.**

**The dedup, as a corpus-wide grep over all 1,155 `features/` + `specs/` files:**

| grep | hits | reading |
|---|---|---|
| `a line served after the guest left` | **0** | **the instance is unowned** |
| `served_at[^.]{0,60}(rewrit\|mutab\|immutab\|chang)` | 3 | 425's disclaimer, 537's HANDOFF hand-off, 425's HANDOFF |
| `served_at[^.]{0,80}(closed_at\|visit)` | 16 | **all feature 556** (the start-side rule) |
| `ready_at before served_at` | 90 | **feature 452's intra-line rule and its readers** |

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
| `backend/app/db.py` (or the migration point the repo uses) | **ADD** the portable rule — a Postgres `BEFORE INSERT OR UPDATE` trigger on `order_item` that reads the visit's `closed_at` and raises. ⭐ **Read feature 556's implementation first — it already solved this portability problem on this table.** |
| `backend/tests/test_order_line_served_at_visit_closed_at.py` | **NEW** — the five regression tests in the contract's *Implementation steps*. |
| `PROJECT_CHARTER.md` | **ONE LINE** in §4 recording that a dish cannot be served after its party left. Quote it in the commit message. |

⭐ **DO NOT TOUCH** `backend/app/routers/` (there is no order-taking route and this slice does not build one — feature 02 owns it), `backend/app/services/` (it does not exist), `backend/app/bot/`, `index.html`, `requirements.txt`.

## Endpoints and contracts added

**None.** This slice adds a rule and tests. It builds **no route and no command**.

⭐ **The write path that sets `served_at` does not exist yet.** The shipped `index.html` advances a line's status through `STATUS_FLOW = ['new','preparing','ready','served']` via `bumpStatus` and sets **no timestamps at all**. ⭐ **So the rule must be in place BEFORE that write path is built, not after.** Record that ordering in the commit message.

## Telegram interaction

**None.** No `/serve` command and none is proposed. ⭐ **The cook's bot has no serve command today** — the kitchen's side of a dish's lifecycle is entirely in the waiter screen's `bumpStatus`.

## Verification protocol (end-to-end acceptance path)

**Follow `le31-conventions`' verification protocol.** The acceptance path for this slice is:

1. ⭐ **Write the five tests FIRST and watch them FAIL on the unfixed code.** The load-bearing one is `test_a_line_cannot_be_served_after_its_visit_closed`. ⭐ **Assert it by the write being REFUSED and the `order_item` count being unchanged** — not by an exception type, which is mechanism-specific.
2. ⭐ `test_a_line_served_while_its_visit_is_still_open_is_accepted` must **PASS** on the fixed code — the visit's `closed_at` is NULL. ⭐ **This is the test that stops the rule being written as "every served line must have a closed visit", which would be wrong.**
3. ⭐ `test_a_line_with_no_served_at_is_accepted` must **PASS** on the fixed code — the nullable case.
4. ⭐ **`test_a_line_with_only_ready_at_is_accepted`** must **PASS** on the fixed code — a line that was ready but not served, with a **closed** visit. ⭐ **This is the case a naive implementation breaks, and it is the one that must be right: a line ready-but-not-served at close is a real kitchen state (the guest left before the dessert was plated).**
5. ⭐ **THE NEGATIVE CONTROL IS LOAD-BEARING.** Remove the trigger and confirm the suite flips from green to red. ⭐ **A test that cannot fail proves nothing.**
6. ⭐ **BOTH ENGINES.** The rule must behave identically on SQLite (dev, charter §3.1) and Postgres (prod). ⭐ **Assert the same BEHAVIOUR on both; do not assert the same mechanism.**

### ⭐ THE NULL-SEMANTICS TRAP (feature 91's shape — re-stated because it will bite)

In SQL three-valued logic, a `CHECK` evaluating to `UNKNOWN` **PASSES**. ⭐ **And a `CHECK` in SQLite cannot reference another table at all** — so this rule **cannot be a `CHECK`**. It must be a **trigger** (Postgres) plus the same behaviour plus a test on SQLite. ⭐ **The portable guarantee is the BEHAVIOUR, not the mechanism.**

## Rollback / feature-removal path

- **Drop the trigger.** One `DROP TRIGGER` on Postgres; on SQLite, drop the trigger from the schema bootstrap.
- **Fully reversible.**
- ⭐ **The one non-reversible element is the REFUSAL** — once a served-after-close line cannot be written, any code that relied on writing one must change. ⭐ **That is the point. Nothing relies on it today, because no shipped code writes `served_at`.**

## What remains safe if removed

- Everything. Today's behaviour is exactly restored.
- ⭐ **The defect is LATENT in the shipped surface** — the shipped `index.html` never writes `fired_at`, `ready_at` or `served_at`. Nothing is corrupted; this closes a hole before the write path is built.

## Adjacent work (recorded, NOT picked)

| rule | owner | disposition |
|---|---|---|
| `order_item.fired_at` vs `visit.opened_at` | **feature 556** | ⭐ **OWNED — the START side. Do not bundle. Read its implementation first.** |
| `fired_at ≤ ready_at ≤ served_at`, `status` ↔ timestamps | feature **452** | ⭐ **OWNED — the intra-line rule. Do not re-implement it or change its constraint names.** |
| **the trio's own MUTABILITY** (`fired_at`/`ready_at`/`served_at` rewritable) | — | ⭐ **RECORDED, NOT PICKED. Feature 452's HANDOFF: *"a separate question … Not taken"*; feature 537's HANDOFF: *"likewise rewritable, 0 corpus hits, not taken."* ⚠️ **This slice does NOT own it — but see the warning below.** |
| **`visit.closed_at`'s own mutability** | — | ⭐ **RECORDED, NOT PICKED — NO FEATURE OWNS IT. Features 542, 554, 556 and 566 all touch a *different* column. The strongest candidate for a future pass.** |
| `visit.closed_at` vs `visit.opened_at` | feature **542** | OWNED |
| `bill.paid_at` vs the visit's span | feature **554** | OWNED |
| `batch.expires_at` vs `batch.prepared_at` | feature **543** | OWNED |
| `visit.opened_at`'s mutability | feature **566** | OWNED |
| a line added to a closed, already-paid visit | feature **436** | OWNED — a different rule (the *act* of adding, not the *instant*) |
| the status transition log and the actor | feature **379** | OWNED |
| ticket aging / the kitchen board's display | feature **09** | OWNED |
| **a dish served after its party left** | — | **⭐ PICKED — this slice** |

⭐ **WARNING — the two recorded items interact.** If `served_at` is freely rewritable (unowned today), then this slice's rule is a **floor, not a guarantee**: it can be satisfied by rewriting `served_at` backwards. ⭐ **A later pass must pick up the mutability question. This one does not take it, and says so here so the two are not confused.**
