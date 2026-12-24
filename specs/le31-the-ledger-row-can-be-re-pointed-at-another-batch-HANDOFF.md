# le31-the-ledger-row-can-be-re-pointed-at-another-batch — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/623-le31-the-ledger-row-can-be-re-pointed-at-another-batch.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `623`
- Slug: `le31-the-ledger-row-can-be-re-pointed-at-another-batch`
- Contract file: `features/623-le31-the-ledger-row-can-be-re-pointed-at-another-batch.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A ledger row names the batch it is about, and nothing stops that name from being changed afterwards. Move it, and the sale is charged to a different batch's stock — and if the new batch is the SAME dish, every coherence rule in the corpus still passes.**

**Executed on 2026-12-24 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_b_c_ledger.py`):

```
  stock_entry DDL:
    CREATE TABLE stock_entry (
      id INTEGER NOT NULL, batch_id INTEGER NOT NULL, qty_delta INTEGER NOT NULL,
      reason VARCHAR(8) NOT NULL, ref_order_item_id INTEGER, by_user_id INTEGER,
      at DATETIME, PRIMARY KEY (id),
      FOREIGN KEY(batch_id) REFERENCES batch (id))
    -> NO CHECK | NO trigger | PRAGMA foreign_keys = 0

  seeded: batch 1 = Cake, batch 2 = Cake (SAME dish), batch 3 = Pie
          one order line for a Cake
  ledger row: batch_id=1, qty_delta=-1, reason='sale', ref_order_item_id=1

  MOVE 1 -> batch 3 (a DIFFERENT DISH):
    UPDATE stock_entry SET batch_id = 3 WHERE id = 1   ->  ACCEPTED
    per-batch sums: {3: -1}          (batch 1's ledger now says 0 sold)
    441's rule: order line dish = 1 | ledger batch dish = 2  -> rule holds? FALSE

  MOVE 2 -> batch 2 (the SAME DISH)  <== THE FINDING:
    UPDATE stock_entry SET batch_id = 2 WHERE id = 1   ->  ACCEPTED
    per-batch sums: {2: -1}          (batch 1 says 0 sold; batch 2 says -1)
    441's rule: order line dish = 1 | ledger batch dish = 1  -> rule holds? TRUE

  CENSUS: 10 tables | triggers = 0 | tables with a CHECK = 0
```

⭐ **THE SHARP CASE IS MOVE 2.** ⭐ **Every dish check passes and the sale has still moved to the wrong batch of the same cake — a different preparation, made at a different time, for a different service.** ⭐ **The batch that actually sold the cake now reports a ledger of zero.**

⭐ **THE CORPUS ALREADY SAW THE GAP IN ITS OWN WORDS.** ⭐ **Feature 537: *"That rule is enforced **at the write path, at the moment the ledger row is written** — so it was true when the row was written. **It is not true afterwards.**"* ⭐ **That sentence is about the order line's dish; this slice applies it one layer down, to the ledger row's batch.**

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

- `backend/app/models.py` — ⭐ **read-only for every model, column and table name.** ⭐ **This slice adds NO column, NO constraint and NO trigger to `stock_entry`.**
- ⭐ **A new service module** — `backend/app/services/stock_service.py` (⭐ **the directory does not exist and must be created**; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape). ⭐ **⭐ IT MUST BE THE SAME MODULE AS THIS PASS'S SIBLING SLICE (feature 624) — one module, one constructor, two named helpers.**
- ⭐ **The regression test** — one file, in the project's existing test location. ⭐ **It must fail on today's schema and pass on the fixed one.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE ONE SERVICE MODULE AND ITS TEST, AND ITS SCOPE IS ONE COLUMN OF ONE TABLE.**

## Endpoints and contracts added

**None.** ⭐ **No endpoint is added, changed or removed.** ⭐ **This slice adds no `StockEntry` write path** — ⭐ **feature 421 owns that**; ⭐ **this slice states what the write path must accept.**

## Telegram interaction

**None.** ⭐ **This slice touches no bot code.** ⭐ **The `/sold_out` and `/leftover` paths write ledger rows and are therefore *affected* by this rule, but this slice changes no bot command.**

## Verification protocol reference

**Re-run the parent's probe and expect the same numbers** — `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_b_c_ledger.py` (it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**The regression tests this slice must add** (they fail on today's schema and pass on the fixed one):

1. ⭐ **A ledger row written against batch 1 stays against batch 1**, and the per-batch sums are unchanged — ⭐ **the *"the state did not move"* assertion, so a test that passes because the UPDATE was never issued cannot pass.**
2. ⭐ **Moving the row to batch 2 (SAME dish) is REFUSED** — ⭐ **the case no coherence rule can see.** ⭐ **The test asserts the row's `batch_id` did not move.**
3. ⭐ **Moving the row to batch 3 (a DIFFERENT dish) is REFUSED**, and afterwards feature 441's coherence rule (read *through* the order line) is **still satisfied** — ⭐ **because 441's rule would be defeated by the move, this slice must not leave it defeated.**
4. ⭐ **NEGATIVE CONTROL: a ledger row legitimately written against batch 2 is accepted** — ⭐ **a rule that refuses every batch would break the ledger entirely** (⭐ **the same reasoning as feature 586's Open question 1**).

**The environment the parent used:** `/opt/data/le31-verify-venv-2026-12-10/bin/python` (SQLModel 0.0.51). ⭐ **Reuse it — do not provision a new venv.**

⭐ **⚠️ POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in that venv) — ⭐ **every Postgres row in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip.** ⭐ **The implementer must record which dialect the shipped schema targets.**

⭐ **⚠️ THE ORDERING IS LOAD-BEARING AND MUST BE STATED IN THE COMMIT MESSAGE.** ⭐ **This slice lands **with or before** feature 421's write path, and **with or before** feature 441's coherence rule.** ⭐ **A guard with no write path constrains nothing; a coherence rule that can be defeated after the fact is not a guard.**

⭐ **⚠️ THE CORRECTION PATH IS AN APPEND, NEVER AN EDIT.** ⭐ **Feature 421's `StockReason` reversal member is the mechanism — reuse it.** ⭐ **Do NOT add a "batch change" event table and do NOT add a `previous_batch_id` column** (⭐ **the corpus settled that shape twice: features 523 and 537 — *"a `previous_*` column preserves one change and loses the second"***).

⭐ **⚠️ DO NOT WRITE A DISH TEST HERE.** ⭐ **Feature 441 owns the dish coherence.** ⭐ **A dish test in this slice would duplicate 441's rule AND still be defeated by the same-dish move measured above.**

## Rollback path

⭐ **Fully reversible and local.** ⭐ **Rollback is: delete `backend/app/services/stock_service.py` and revert the test — the ledger behaviour returns to exactly its pre-slice state.** ⭐ **No column is added, so no data migration is involved and no `Alembic` revision is needed.**

⭐ **⚠️ THE ROLLBACK RESTORES THE DEFECT, NOT A SAFE STATE.** ⭐ **After a rollback a ledger row's batch can be re-pointed, and the stock derivation will re-partition itself around the moved row.** ⭐ **Say that in the commit message.**

## Linear status

- **Parent research issue: NOT CREATED.** ⭐ **The Linear **write** endpoint returned HTTP 400 `USAGE_LIMIT_EXCEEDED` (*"You've exceeded the free issue limit for this workspace…"*) with **`data: null`** — ⭐ **so NO issue exists and NO project attachment actually occurred.** ⭐ **RequestId recorded in the parent's fallback payload for 2026-12-24 (the parent's own probe — not copied forward).**
- **Sub-issue: NOT CREATED.** ⭐ **The sub-issue write was **not** attempted separately: the first probe proves the workspace-wide quota, and the client auto-retries into a cooldown after 3 consecutive failures.**
- ⭐ **Read endpoints remain reachable and were re-verified on 2026-12-24:** `teams` → exactly one team, key **`HMM`**; `projects` → exactly **three** — `le31 v1 — Core MVP` **P-HMM-3**, `le31 Workflow` **P-HMM-2**, `le31 Research` **P-HMM-1** — ⭐ **and `le31 v2 owner-pains` / `le31 v2-AI` still DO NOT EXIST**; `list_issue_statuses` → **`Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`**; `list_issue_labels` → **`Feature` = `972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`**.
- ⭐ **Per `skills/le31-feature-pipeline/SKILL.md` line 33, all four issues are routed to `le31 Research` (P-HMM-1) in the fallback payload ONLY; the INTENDED project for this v1 sub-issue is `le31 v1 — Core MVP` (P-HMM-3).**
- ⭐ **Fallback payload: `/opt/data/le31-brainstorm-2026-12-24.linear-fallback.json`.**

## Boundary — what this slice must NOT do

- ⭐ **Do NOT add the ledger coherence rule** (`batch.menu_item_id == order_item.menu_item_id`) — ⭐ **feature 441** owns it. ⭐ **But do not let the pointer move in a way that defeats it.**
- ⭐ **Do NOT touch `OrderItem.batch_id` or the batch selection** — ⭐ **feature 385** owns them.
- ⭐ **Do NOT add the append-only linter rule, the write path, the lint configuration, the pre-commit hook or the CI step** — ⭐ **feature 421** owns all of them.
- ⭐ **Do NOT touch `stock_entry.at`** — ⭐ **feature 624** (this pass's pick C) owns it. ⭐ **The two must share ONE constructor.**
- ⭐ **Do NOT touch `ref_order_item_id`'s FK** — ⭐ **feature 426**. ⭐ **Do NOT touch `by_user_id`'s FK** — ⭐ **feature 417**. ⭐ **Do NOT touch the reason/sign rule** — ⭐ **feature 432**. ⭐ **Do NOT touch the `qty_remaining` derivation** — ⭐ **feature 374**. ⭐ **Do NOT touch the sold-out inverse** — ⭐ **feature 419**. ⭐ **Do NOT touch the active-batch predicate** — ⭐ **feature 404**. ⭐ **Do NOT touch the quantity-type constraint** — ⭐ **feature 437**.
- ⭐ **Do NOT touch the ledger's delete guard** — ⭐ **feature 470**. ⭐ **Do NOT touch the order line's delete guard** — ⭐ **feature 610**.
- ⭐ **Do NOT touch the order line's own dish swap** — ⭐ **feature 537** owns it (and its *Out of scope* already records the layer-lens gap this slice closes).
- ⭐ **Do NOT add a trigger** — ⭐ **feature 413** owns the trigger vocabulary.
- ⭐ **Do NOT add a "batch change" event table, and do NOT add a `previous_batch_id` column.**
- ⭐ **Do NOT touch the shift's money columns** — ⭐ **this pass's pick 622**.
