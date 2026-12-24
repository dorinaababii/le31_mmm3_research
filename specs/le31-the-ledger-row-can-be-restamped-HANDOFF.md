# le31-the-ledger-row-can-be-restamped — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/624-le31-the-ledger-row-can-be-restamped.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `624`
- Slug: `le31-the-ledger-row-can-be-restamped`
- Contract file: `features/624-le31-the-ledger-row-can-be-restamped.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A ledger row's instant is the only record of when the movement happened — LE31 has no `created_at` on any table — and it can be rewritten. Restamp a lunchtime sale to 2019 and it claims to have happened before its own batch existed: the exact state feature 555 forbids, reached by a path 555 never sees.**

**Executed on 2026-12-24 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_b_c_ledger.py`):

```
  stock_entry DDL:
    CREATE TABLE stock_entry (
      id INTEGER NOT NULL, batch_id INTEGER NOT NULL, qty_delta INTEGER NOT NULL,
      reason VARCHAR(8) NOT NULL, ref_order_item_id INTEGER, by_user_id INTEGER,
      at DATETIME, PRIMARY KEY (id),
      FOREIGN KEY(batch_id) REFERENCES batch (id))
    -> NO CHECK | NO trigger | PRAGMA foreign_keys = 0

  seeded: batch 2 prepared_at = 2026-12-24 08:00:00
          ledger row 'at' = 2026-12-24 12:00:00

  RESTAMP:
    UPDATE stock_entry SET at = '2019-01-01 00:00:00' WHERE id = 1  ->  ACCEPTED
    ledger row 'at' after restamp: 2019-01-01 00:00:00   (was 2026-12-24 12:00:00)
    batch 2 prepared_at:            2026-12-24 08:00:00

  THE STATE 555 FORBIDS, REACHED BY A REWRITE:
    ledger rows whose 'at' precedes their batch's prepared_at:  1

  CENSUS: 10 tables | triggers = 0 | tables with a CHECK = 0
```

⭐ **AND THE ROW HAS NO SECOND WITNESS.** ⭐ **LE31's schema has **no** `created_at` on **any** table** — the module docstring claims *"All tables have created_at"* and **not one table has it** (⭐ **feature 429 owns that contradiction**) — ⭐ **so `at` is the ledger row's only record of when it happened.**

⭐ **THE CORPUS ALREADY SAW THE GAP IN ITS OWN WORDS.** ⭐ **Feature 555 owns the rule that a row may not be stamped before its batch's preparation — **enforced at the write path**.** ⭐ **It says nothing about the stamp moving afterwards.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_b_c_ledger.py`** (12 checks, 0 failures; it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **LOW for the demand — no shipped code writes a `StockEntry` today** (⭐ **feature 421 records it verbatim: *"Nothing writes `StockEntry` today"***), so the defect is **LATENT, not corrupting**.

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — ⭐ **read-only for every model, column and table name.** ⭐ **This slice adds NO column, NO constraint and NO trigger to `stock_entry`.** ⭐ **In particular it adds no `created_at` — feature 429 owns that convention.**
- ⭐ **A new service module** — `backend/app/services/stock_service.py` (⭐ **the directory does not exist and must be created**; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape). ⭐ **⭐ IT MUST BE THE SAME MODULE AND THE SAME CONSTRUCTOR AS THIS PASS'S SIBLING SLICE (feature 623).**
- ⭐ **The regression test** — one file, in the project's existing test location. ⭐ **It must fail on today's schema and pass on the fixed one.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE ONE SERVICE MODULE AND ITS TEST, AND ITS SCOPE IS ONE COLUMN OF ONE TABLE.**

## Endpoints and contracts added

**None.** ⭐ **No endpoint is added, changed or removed.** ⭐ **This slice adds no `StockEntry` write path** — ⭐ **feature 421 owns that**; ⭐ **this slice states what the write path must accept.**

## Telegram interaction

**None.** ⭐ **This slice touches no bot code.** ⭐ **The `/sold_out` and `/leftover` paths write ledger rows and are therefore *affected* by this rule, but this slice changes no bot command.**

## Verification protocol reference

**Re-run the parent's probe and expect the same numbers** — `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_b_c_ledger.py` (it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**The regression tests this slice must add** (they fail on today's schema and pass on the fixed one):

1. ⭐ **Restamping a row to a moment before its batch's `prepared_at` is REFUSED**, and the test asserts the row's `at` **did not move** (⭐ **the *"the state did not move"* assertion**).
2. ⭐ **Restamping a row to ANY other moment is REFUSED** — ⭐ **the rule is that the instant is fixed, not merely that 555's ordering holds.**
3. ⭐ **⭐ THE INVARIANT IS A PROPERTY OF THE TABLE, NOT OF THE ROW THE TEST TOUCHED.** ⭐ **After both attempts, a **table-wide** query must find **zero** rows where `at < prepared_at`.** ⭐ **Asserting on one row would pass even if the invariant is violated on another.**
4. ⭐ **NEGATIVE CONTROL: a ledger row legitimately stamped now is accepted** — ⭐ **a rule that refuses every stamp would break the ledger entirely** (⭐ **the same reasoning as feature 586's Open question 1**).

**The environment the parent used:** `/opt/data/le31-verify-venv-2026-12-10/bin/python` (SQLModel 0.0.51). ⭐ **Reuse it — do not provision a new venv.**

⭐ **⚠️ POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in that venv) — ⭐ **every Postgres row in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip.** ⭐ **The implementer must record which dialect the shipped schema targets.**

⭐ **⚠️ THE STAMP IS THE SERVER'S, NOT THE CALLER'S — AND THIS IS WHERE THE UTC DEFECT LIVES.** ⭐ **Feature 453 owns it: *"SQLite silently drops the UTC offset: time is UTC is not enforced, and dev and prod disagree."*** ⭐ **A caller-supplied `at` inherits that ambiguity; the server's clock does not.** ⭐ **Refuse a caller-supplied `at` rather than ignoring it, so the refusal is visible.**

⭐ **⚠️ THE ORDERING WITH THE SIBLING SLICE MUST BE EXPLICIT.** ⭐ **623 and 624 must land together or in the same PR** — ⭐ **two constructors, or two rules in two places, would let a caller honour one half of the row's identity and ignore the other.** ⭐ **A ledger row's identity is fixed in ONE place.**

⭐ **⚠️ LAND WITH OR BEFORE FEATURE 421's WRITE PATH.** ⭐ **A guard with no write path constrains nothing.**

⭐ **⚠️ DO NOT ADD AN EVENT TABLE OR A `previous_at` COLUMN.** ⭐ **The ledger row is the fact; a fact that moved has to be replaced, not annotated.** ⭐ **The corpus settled this shape twice (features 523 and 537) — a `previous_*` column preserves one change and loses the second, and here the change IS the point.** ⭐ **Feature 421's reversal member is the correction mechanism.**

## Rollback path

⭐ **Fully reversible and local.** ⭐ **Rollback is: delete `backend/app/services/stock_service.py` and revert the test — the ledger behaviour returns to exactly its pre-slice state.** ⭐ **No column is added, so no data migration is involved and no `Alembic` revision is needed.**

⭐ **⚠️ THE ROLLBACK RESTORES THE DEFECT, NOT A SAFE STATE.** ⭐ **After a rollback a ledger row's instant can be restamped, and the row can be made to claim it happened before its own batch existed.** ⭐ **Say that in the commit message.**

## Linear status

- **Parent research issue: NOT CREATED.** ⭐ **The Linear **write** endpoint returned HTTP 400 `USAGE_LIMIT_EXCEEDED` (*"You've exceeded the free issue limit for this workspace…"*) with **`data: null`** — ⭐ **so NO issue exists and NO project attachment actually occurred.** ⭐ **RequestId recorded in the parent's fallback payload for 2026-12-24 (the parent's own probe — not copied forward).**
- **Sub-issue: NOT CREATED.** ⭐ **The sub-issue write was **not** attempted separately: the first probe proves the workspace-wide quota, and the client auto-retries into a cooldown after 3 consecutive failures.**
- ⭐ **Read endpoints remain reachable and were re-verified on 2026-12-24:** `teams` → exactly one team, key **`HMM`**; `projects` → exactly **three** — `le31 v1 — Core MVP` **P-HMM-3**, `le31 Workflow` **P-HMM-2**, `le31 Research` **P-HMM-1** — ⭐ **and `le31 v2 owner-pains` / `le31 v2-AI` still DO NOT EXIST**; `list_issue_statuses` → **`Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`**; `list_issue_labels` → **`Feature` = `972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`**.
- ⭐ **Per `skills/le31-feature-pipeline/SKILL.md` line 33, all four issues are routed to `le31 Research` (P-HMM-1) in the fallback payload ONLY; the INTENDED project for this v1 sub-issue is `le31 v1 — Core MVP` (P-HMM-3).**
- ⭐ **Fallback payload: `/opt/data/le31-brainstorm-2026-12-24.linear-fallback.json`.**

## Boundary — what this slice must NOT do

- ⭐ **Do NOT re-implement the ordering rule** (`at >= batch.prepared_at`) — ⭐ **feature 555** owns it. ⭐ **This slice owns the *fixedness* of the instant.**
- ⭐ **Do NOT touch `stock_entry.batch_id`** — ⭐ **feature 623** (this pass's pick B) owns it. ⭐ **The two must share ONE constructor.**
- ⭐ **Do NOT add the append-only linter rule, the write path, the lint configuration, the pre-commit hook or the CI step** — ⭐ **feature 421** owns all of them.
- ⭐ **Do NOT re-open the UTC-offset defect** — ⭐ **feature 453** owns it; ⭐ **read it and record whether your stamp inherits it.**
- ⭐ **Do NOT add a `created_at` column** — ⭐ **feature 429** owns that convention.
- ⭐ **Do NOT touch `batch.prepared_at`** — ⭐ **feature 568**. ⭐ **Do NOT touch `batch.expires_at`** — ⭐ **feature 582**. ⭐ **Do NOT touch the batch's window rule** — ⭐ **feature 543**. ⭐ **Do NOT touch the refusal to sell from an expired batch** — ⭐ **feature 447**. ⭐ **Do NOT touch the order line's kitchen timestamps** — ⭐ **feature 572**.
- ⭐ **Do NOT touch the ledger's delete guard** — ⭐ **feature 470**. ⭐ **Do NOT touch the batch's delete guard** — ⭐ **feature 611**.
- ⭐ **Do NOT touch `ref_order_item_id`'s FK** — ⭐ **feature 426**. ⭐ **Do NOT touch `by_user_id`'s FK** — ⭐ **feature 417**. ⭐ **Do NOT touch the reason/sign rule** — ⭐ **feature 432**. ⭐ **Do NOT touch the `qty_remaining` derivation** — ⭐ **feature 374**. ⭐ **Do NOT touch the sold-out inverse** — ⭐ **feature 419**. ⭐ **Do NOT touch the active-batch predicate** — ⭐ **feature 404**. ⭐ **Do NOT touch the quantity-type constraint** — ⭐ **feature 437**.
- ⭐ **Do NOT add a trigger** — ⭐ **feature 413** owns the trigger vocabulary.
- ⭐ **Do NOT add a "timestamp change" event table, and do NOT add a `previous_at` column.**
- ⭐ **Do NOT touch the shift's money columns** — ⭐ **this pass's pick 622**.
