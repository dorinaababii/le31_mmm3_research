# le31-a-tip-can-be-deleted-on-its-own — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/612-le31-a-tip-can-be-deleted-on-its-own.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `612`
- Slug: `le31-a-tip-can-be-deleted-on-its-own`
- Contract file: `features/612-le31-a-tip-can-be-deleted-on-its-own.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A tip can be deleted on its own, and a paid bill is left with no tip — so the one number that explained the bill is gone, and the bill still looks paid.**

Feature **586** already made the `bill` → `derived_tip` edge a rule. This slice is about the **tip row's own deletion** — a different property of the same table, which the corpus does not own.

**Executed on 2026-12-22 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_a_tip_delete.py`):

```
  derived_tip DDL:
    CREATE TABLE derived_tip (
      bill_id INTEGER NOT NULL,
      amount NUMERIC, formula_version VARCHAR,
      PRIMARY KEY (bill_id),
      FOREIGN KEY(bill_id) REFERENCES bill (id)
    )
    -> NO CHECK constraint
    -> NO deleted_at / is_deleted column

  seeded: bill id=1  total_due=48.00  total_paid=52.00  subtotal_items=40.00 subtotal_tax=8.00
          derived_tip bill_id=1 amount=4.00
          -> exactly the charter's arithmetic: 52.00 - (40.00 + 8.00) = 4.00

  DELETE FROM derived_tip WHERE bill_id = 1   ->  ACCEPTED (rowcount=1)

  COMPARISON 1: the bill SURVIVED the tip's deletion
                total_paid is still 52.00, total_due still 48.00
                -> the bill is still PAID
  COMPARISON 2: the tip row is GONE (tip_rows = 0)
                -> a PAID BILL WITH NO TIP

  MEASUREMENT: DELETE FROM bill WHERE id = 1 (bill that HAS a tip) -> ACCEPTED (rowcount=1)
                -> the shipped schema carries NO guard in either direction;
                   586 is a CONTRACT, not shipped code

  CENSUS: derived_tip columns = ['bill_id', 'amount', 'formula_version']
  CENSUS: triggers across the whole schema = 0     -> nothing can refuse a delete
  CENSUS: tables containing a CHECK = 0

  CONTROL: PRAGMA foreign_keys = 0  -> the declared FK does not fire (feature 427 owns the pragma)
  CONTROL: the bill row is still present and still PAID after the tip's deletion
```

⭐ **THE CORPUS NAMED THE STATE AND NEVER GUARDED IT.** ⭐ **Feature 586**'s own outcome table, verbatim: *"bill (paid, €22.00), **no** `derived_tip` — *nothing* — the absence is indistinguishable from 'the tip was never computed' **and from 'the tip was deleted'**"* — ⭐ **and no rule in 586, and no rule anywhere in the corpus, prevents the tip row from being deleted.** ⭐ **586's Scope covers the EDGE; 586's Open question 5 records the default: *"this slice is the `bill` → `derived_tip` edge only."***

⭐ **AND 586 ITSELF SAYS THAT DESTROYING THE MONEY RECORD IS THE DEFECT — BUT ONLY AS A CONSEQUENCE OF THE PARENT'S DELETE.** ⭐ **586's Scope, verbatim: *"a cascade would **silently delete the tip**, which is **the same defect as the surviving tip** — it destroys the money record instead of leaving it dangling."* ⭐ **The tip row's OWN delete destroys the same money record, is not a cascade, and is unguarded.**

⭐ **THE OWNERSHIP WAS RE-DERIVED BY THE PARENT on 2026-12-22** over the whole corpus (**1,251 files**): seven patterns searched; *"tip row (delet|remov|void)"* → **0 files**; *"recomput\w+ the tip"* → **0 files**; ⭐ **and the ONE file matching *"cannot be deleted … tip"* is 586 itself, whose match is its bill-side rule.**

⭐ **THE CORPUS HANDED THIS OVER.** ⭐ **Features 583, 585 and 579 all recorded the `derived_tip` ↔ `bill` edge as *"recorded, NOT picked"* — and 586 took the EDGE. ⭐ **The tip row's own deletion is the instance that survived the handover.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_a_tip_delete.py`** (11 checks, 0 failures; it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **LOW for the demand — no shipped code deletes a `derived_tip` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`), so the defect is **LATENT, not corrupting**.

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — ⭐ **read-only for every model, column and table name.** ⭐ **This slice adds NO column, NO constraint and NO trigger to `derived_tip`.** ⭐ **The rule is a *write-path* rule, exactly as feature 586's own Implementation step 3 says of its helper.**
- ⭐ **A new service module** — `backend/app/services/bill_service.py` (⭐ **the directory does not exist and must be created**; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape). ⭐ **It holds TWO functions: `tip_delete_is_permitted(bill, tip)` and `recompute_tip(bill)`.**
- ⭐ **The regression test** — one file, in the project's existing test location. ⭐ **It must fail on today's schema and pass on the fixed one.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE ONE SERVICE MODULE AND ITS TEST, AND ITS SCOPE IS ONE OPERATION — THE DELETE — ON ONE TABLE.**

## Endpoints and contracts added

**None.** ⭐ **No endpoint is added, changed or removed.** ⭐ **This slice adds no bill-close path, no tip-computation path and no tip-delete path.** ⭐ **Feature 415 owns the bill-close route and calls this slice's helper; feature 586 owns the edge's own helper.**

## Telegram interaction

**None.** ⭐ **This slice touches no Telegram code.** ⭐ **The cook-side bot is unaffected.**

## Verification protocol reference

**Re-run the parent's probe and expect the same numbers** — `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_a_tip_delete.py` (it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**The regression tests this slice must add** (they fail on today's schema and pass on the fixed one):

1. ⭐ **Deleting the tip of a PAID bill is REFUSED**, and the refusal **names the bill and the numbers that make it paid**.
2. ⭐ **⭐ THE LEGITIMATE DELETE STILL WORKS: the tip of an UNPAID bill is deletable** — ⭐ **a guard that makes every tip undeletable would break legitimate cleanup** (⭐ **the same reasoning as feature 586's Open question 1**).
3. ⭐ **RECOMPUTATION IS IDEMPOTENT: recomputing a paid bill's tip produces EXACTLY ONE row and the SAME amount.** ⭐ **Two calls, one row.**
4. ⭐ **NEGATIVE CONTROL: a duplicate `bill_id` on `derived_tip` is still refused** (⭐ **the PRIMARY KEY still holds — feature 586's `C1` control already proved it**).
5. ⭐ **The recomputation uses the charter's arithmetic** — `total_paid − (subtotal_items + subtotal_tax)` — and NOT a second, different formula.

**The environment the parent used:** `/opt/data/le31-verify-venv-2026-12-10/bin/python` (SQLModel 0.0.51). ⭐ **Reuse it — do not provision a new venv.**

⭐ **⚠️ POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in that venv) — ⭐ **every Postgres row in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip.** ⭐ **The implementer must record which dialect the shipped schema targets.**

⭐ **⚠️ THE RECOMPUTATION MUST BE AN UPSERT, NOT A PLAIN INSERT.** ⭐ **`derived_tip.bill_id` is the PRIMARY KEY, so a plain second insert is refused by the schema** — ⭐ **and the recomputation's whole purpose is to repair a row that is already there. The helper must replace, not insert.**

⭐ **⚠️ THE INTERACTION WITH FEATURE 586 MUST BE RECORDED.** ⭐ **586 owns the *edge*; this slice owns the *child row's deletion*.** ⭐ **The two must agree on the arithmetic, on the refusal wording and on the service path — 586's Open question 3's *"one transaction, same arithmetic"* is the shared rule. The implementer must NOT write a second, different tip formula.**

## Rollback path

⭐ **Fully reversible and local.** ⭐ **Rollback is: delete `backend/app/services/bill_service.py` and revert the test — the delete behaviour returns to exactly its pre-slice state.** ⭐ **No column is added, so no data migration is involved and no `Alembic` revision is needed.**

⭐ **⚠️ THE ROLLBACK RESTORES THE DEFECT, NOT A SAFE STATE.** ⭐ **After a rollback a paid bill's tip can be deleted again, silently, and the bill will be left with no tip.** ⭐ **Say that in the commit message.**

## Linear status

- **Parent research issue: NOT CREATED.** ⭐ **The Linear **write** endpoint returned HTTP 400 `USAGE_LIMIT_EXCEEDED` (*"You've exceeded the free issue limit for this workspace…"*) with **`data: null`** — ⭐ **so NO issue exists and NO project attachment actually occurred.** ⭐ **RequestId recorded in the parent's fallback payload for 2026-12-22 (the parent's own probe — not copied forward).**
- **Sub-issue: NOT CREATED.** ⭐ **The sub-issue write was **not** attempted separately: the first probe proves the workspace-wide quota, and the client auto-retries into a cooldown after 3 consecutive failures.**
- ⭐ **Read endpoints remain reachable and were re-verified on 2026-12-22:** `teams` → exactly one team, key **`HMM`**; `projects` → exactly **three** — `le31 v1 — Core MVP` **P-HMM-3**, `le31 Workflow` **P-HMM-2**, `le31 Research` **P-HMM-1** — ⭐ **and `le31 v2 owner-pains` / `le31 v2-AI` still DO NOT EXIST**; `list_issue_statuses` → **`Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`**; `list_issue_labels` → **`Feature` = `972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`**.
- ⭐ **Per `skills/le31-feature-pipeline/SKILL.md` line 33, all four issues are routed to `le31 Research` (P-HMM-1) in the fallback payload ONLY; the INTENDED project for this v1 sub-issue is `le31 v1 — Core MVP` (P-HMM-3).**
- ⭐ **Fallback payload: `/opt/data/le31-brainstorm-2026-12-22.linear-fallback.json`.**

## Boundary — what this slice must NOT do

- ⭐ **Do NOT touch the `bill` → `derived_tip` edge, the bill-side delete guard, or the `ondelete` clause** — ⭐ **feature 586** owns them. ⭐ **586 owns the EDGE; this slice owns the CHILD ROW's deletion. Do not merge them.**
- ⭐ **Do NOT touch `derived_tip.amount` or its formula** — ⭐ **feature 457** owns the amount's enforcement against its own formula.
- ⭐ **Do NOT touch `derived_tip.bill_id`'s mutability** — ⭐ **feature 577** owns it.
- ⭐ **Do NOT touch `derived_tip.formula_version`** — ⭐ **feature 589** owns the free-text string and **feature 535** owns the version-change event. ⭐ **Do NOT add a second event mechanism for this table.**
- ⭐ **Do NOT add a tombstone column** — ⭐ **feature 579** owns the corpus's tombstone precedent; the tombstone decision is not this slice's to take.
- ⭐ **Do NOT add a `CHECK`** — ⭐ **a cross-table rule is not expressible as a `CHECK` in any case** (feature 586's Implementation step 6 says so for the same edge).
- ⭐ **Do NOT touch the `shift` row's delete guard** — ⭐ **that is feature 613**, a sibling slice. ⭐ **Do NOT touch the `table_` row's delete guard** — ⭐ **that is feature 614**, a sibling slice.
- ⭐ **Do NOT re-implement the `visit` delete guard** — ⭐ **feature 579** owns it.
