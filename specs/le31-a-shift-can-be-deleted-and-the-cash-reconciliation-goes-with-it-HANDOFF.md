# le31-a-shift-can-be-deleted-and-the-cash-reconciliation-goes-with-it — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/613-le31-a-shift-can-be-deleted-and-the-cash-reconciliation-goes-with-it.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `613`
- Slug: `le31-a-shift-can-be-deleted-and-the-cash-reconciliation-goes-with-it`
- Contract file: `features/613-le31-a-shift-can-be-deleted-and-the-cash-reconciliation-goes-with-it.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A shift can be deleted, and the cash reconciliation goes with it — so the record of what the till held, what was counted and what the difference was, simply is not there.**

`backend/app/models.py` says it in one line, verbatim:

```python
class Shift(SQLModel, table=True):
    """For end-of-shift cash reconciliation."""
```

**Executed on 2026-12-22 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_b_shift_delete.py`):

```
  shift DDL:
    CREATE TABLE shift (
      id INTEGER NOT NULL, opened_at DATETIME, closed_at DATETIME,
      opening_float NUMERIC, counted_cash NUMERIC, variance NUMERIC,
      by_user_id INTEGER NOT NULL,
      PRIMARY KEY (id),
      FOREIGN KEY(by_user_id) REFERENCES app_user (id)
    )
    -> NO CHECK constraint
    -> NO deleted_at / is_deleted column

  seeded: shift id=1  opening_float=100.00  counted_cash=300.00  variance=200.00
          -> a shift whose reconciliation shows a EUR 200 difference

  DELETE FROM shift WHERE id = 1   ->  ACCEPTED (rowcount=1)

  COMPARISON 1: the shift row is GONE (shifts_left = 0)
                -> the whole shift table is now empty
  COMPARISON 2: the three numbers that ARE the reconciliation are gone with it
                -> nothing in LE31 can say what the till held that evening

  CENSUS: shift columns = ['id', 'opened_at', 'closed_at', 'opening_float',
                            'counted_cash', 'variance', 'by_user_id']
  CENSUS: triggers across the whole schema = 0     -> nothing can refuse a delete

  CONTROL: PRAGMA foreign_keys = 0  -> the declared FK does not fire (feature 427 owns the pragma)
  CONTROL: a shift whose by_user_id points at a MISSING user is ALSO deletable
           (rowcount=1) -> the schema does not discriminate; it refuses nothing
```

⭐ **THE CORPUS NEVER DISCUSSES DELETING A SHIFT AT ALL.** ⭐ **The parent's corpus search (1,251 files) returns **0 files** for `shift.{0,50}(delete guard|must not be delet|cannot be delet|never delet)`, **0 files** for `(delete|DELETE) FROM shift`, and **0 files** for `shift row.{0,40}delet`.**

⭐ **THE CORPUS SAYS SO IN ITS OWN WORDS.** ⭐ **Feature 611** (2026-12-21), verbatim: *"the delete-guard concept is owned **per table** — `menu_item` (522), `stock_entry` (470), `app_user` (464), `visit` (579), `bill`/`derived_tip` (586), `order_item` (610, this pass) — ⭐ **and `batch` is not one of them.**"* ⭐ **After 610 and 611, the tables with no delete-guard owner were exactly three: `derived_tip` (the child row), `shift` and `table_`. This slice takes the second; its two siblings take the first and the third.**

⭐ **THE SIX COLUMNS ARE EACH OWNED FOR THEIR MUTABILITY — AND THE ROW IS NOT OWNED AT ALL.** Features **567** (`opened_at`), **578** (`closed_at`), **536** (`opening_float`), **597** (`counted_cash`), **575** (`by_user_id`) and **609** (`variance`) own the columns. ⭐ **Feature 609's own Adjacent work lists the other five as *"All owned; recorded here so a later pass does not re-derive them."*** ⭐ **Nobody owns the row's deletion.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_b_shift_delete.py`** (8 checks, 0 failures; it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **LOW for the demand — no shipped code deletes a `shift` today**, so the defect is **LATENT, not corrupting**.

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — ⭐ **read-only for every model, column and table name.** ⭐ **This slice adds NO column, NO constraint and NO trigger to `shift`.** ⭐ **The rule is a *write-path* rule, exactly as feature 586's own Implementation step 3 says of its helper.**
- ⭐ **A new service module** — `backend/app/services/shift_service.py` (⭐ **the directory does not exist and must be created**; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape). ⭐ **It holds ONE function: `shift_delete_is_permitted(shift)`.**
- ⭐ **The regression test** — one file, in the project's existing test location. ⭐ **It must fail on today's schema and pass on the fixed one.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE ONE SERVICE MODULE AND ITS TEST, AND ITS SCOPE IS ONE OPERATION — THE DELETE — ON ONE TABLE.**

## Endpoints and contracts added

**None.** ⭐ **No endpoint is added, changed or removed.** ⭐ **This slice adds no shift-close path and no shift-delete path.** ⭐ **Feature 05 owns the shift-close route and calls this slice's helper.**

## Telegram interaction

**None.** ⭐ **This slice touches no Telegram code.** ⭐ **The cook-side bot is unaffected.**

## Verification protocol reference

**Re-run the parent's probe and expect the same numbers** — `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_b_shift_delete.py` (it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**The regression tests this slice must add** (they fail on today's schema and pass on the fixed one):

1. ⭐ **Deleting a CLOSED shift is REFUSED**, and the refusal **names the shift and its three money numbers** (`opening_float`, `counted_cash`, `variance`).
2. ⭐ **⭐ THE LEGITIMATE DELETE STILL WORKS: an OPEN shift is deletable** — ⭐ **a guard that makes every shift undeletable would break legitimate cleanup** (⭐ **the same reasoning as feature 586's Open question 1**).
3. ⭐ **An `UPDATE` to a shift's other fields is accepted** — ⭐ **this slice is a delete guard, not an immutability rule.** ⭐ **567, 578, 536, 597, 575 and 609 each own their own column.**
4. ⭐ **NEGATIVE CONTROL: a duplicate PRIMARY KEY `id` is still refused.**
5. ⭐ **The three money columns are UNCHANGED by a refused delete** — ⭐ **the row and its numbers survive the refusal intact.**

**The environment the parent used:** `/opt/data/le31-verify-venv-2026-12-10/bin/python` (SQLModel 0.0.51). ⭐ **Reuse it — do not provision a new venv.**

⭐ **⚠️ POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in that venv) — ⭐ **every Postgres row in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip.** ⭐ **The implementer must record which dialect the shipped schema targets.**

⭐ **⚠️ THIS SLICE DOES NOT FIX THE `variance` RELATION.** ⭐ **`opening_float`, `counted_cash` and `variance` are three independent, freely-writable `Decimal` columns with no constraint tying them together** — ⭐ **a defect recorded by the 2026-12-20 pass and NOT yet a feature contract.** ⭐ **That is a *different* mechanism (a relation between columns) from this slice's (the row's survival), and the implementer must NOT silently widen this slice to cover it.**

⭐ **⚠️ THE INTERACTION WITH FEATURE 05 MUST BE RECORDED.** ⭐ **05 owns the bill router + derived tip + shift close.** ⭐ **This slice supplies the helper; 05 calls it. The implementer must not build the shift-close route.**

## Rollback path

⭐ **Fully reversible and local.** ⭐ **Rollback is: delete `backend/app/services/shift_service.py` and revert the test — the delete behaviour returns to exactly its pre-slice state.** ⭐ **No column is added, so no data migration is involved and no `Alembic` revision is needed.**

⭐ **⚠️ THE ROLLBACK RESTORES THE DEFECT, NOT A SAFE STATE.** ⭐ **After a rollback a closed shift can be deleted again, silently, and the cash reconciliation is gone with it.** ⭐ **Say that in the commit message.**

## Linear status

- **Parent research issue: NOT CREATED.** ⭐ **The Linear **write** endpoint returned HTTP 400 `USAGE_LIMIT_EXCEEDED` (*"You've exceeded the free issue limit for this workspace…"*) with **`data: null`** — ⭐ **so NO issue exists and NO project attachment actually occurred.** ⭐ **RequestId recorded in the parent's fallback payload for 2026-12-22 (the parent's own probe — not copied forward).**
- **Sub-issue: NOT CREATED.** ⭐ **The sub-issue write was **not** attempted separately: the first probe proves the workspace-wide quota, and the client auto-retries into a cooldown after 3 consecutive failures.**
- ⭐ **Read endpoints remain reachable and were re-verified on 2026-12-22:** `teams` → exactly one team, key **`HMM`**; `projects` → exactly **three** — `le31 v1 — Core MVP` **P-HMM-3**, `le31 Workflow** **P-HMM-2**, `le31 Research` **P-HMM-1** — ⭐ **and `le31 v2 owner-pains` / `le31 v2-AI` still DO NOT EXIST**; `list_issue_statuses` → **`Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`**; `list_issue_labels` → **`Feature` = `972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`**.
- ⭐ **Per `skills/le31-feature-pipeline/SKILL.md` line 33, all four issues are routed to `le31 Research` (P-HMM-1) in the fallback payload ONLY; the INTENDED project for this v1 sub-issue is `le31 v1 — Core MVP` (P-HMM-3).**
- ⭐ **Fallback payload: `/opt/data/le31-brainstorm-2026-12-22.linear-fallback.json`.**

## Boundary — what this slice must NOT do

- ⭐ **Do NOT touch `shift.opened_at`, `shift.closed_at`, `shift.opening_float`, `shift.counted_cash`, `shift.variance` or `shift.by_user_id`** — ⭐ **features 567, 578, 536, 597, 609 and 575 own them.**
- ⭐ **Do NOT implement `variance = counted_cash − opening_float`** — ⭐ **that is a separate, unfiled defect; it is recorded in the contract's *Adjacent work* so the next pass can pick it.**
- ⭐ **Do NOT touch the `bill` → `derived_tip` edge or the `derived_tip` row's delete** — ⭐ **feature 586** and ⭐ **feature 612** (this pass's Pick A) own them.
- ⭐ **Do NOT touch the `table_` row's delete guard** — ⭐ **that is feature 614**, a sibling slice.
- ⭐ **Do NOT re-implement the `visit` delete guard** — ⭐ **feature 579** owns it.
- ⭐ **Do NOT add a tombstone column or a `shift` event table** — ⭐ **feature 579** owns the tombstone precedent, and the corpus's event family (523, 524, 535, 444) is not this slice's to extend.
- ⭐ **Do NOT invent a `Payment` table delete guard** — ⭐ **feature 609 records that the table does not exist yet.**
