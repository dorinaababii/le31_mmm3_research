# le31-a-dining-table-can-be-deleted-while-a-party-is-still-seated-on-it — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/614-le31-a-dining-table-can-be-deleted-while-a-party-is-still-seated-on-it.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `614`
- Slug: `le31-a-dining-table-can-be-deleted-while-a-party-is-still-seated-on-it`
- Contract file: `features/614-le31-a-dining-table-can-be-deleted-while-a-party-is-still-seated-on-it.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A dining table can be deleted while a party is still seated on it — so the floor map loses the table and the order panel keeps showing the visit, and the operator cannot tell which surface is lying.**

`Visit` points at it, verbatim:

```python
class Visit(SQLModel, table=True):
    __tablename__ = "visit"
    ...
    table_id: int = Field(foreign_key="table_.id")
```

**Executed on 2026-12-22 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_c_table_delete.py`):

```
  table_ DDL:
    CREATE TABLE table_ (
      id INTEGER NOT NULL, label VARCHAR, section VARCHAR,
      seats INTEGER NOT NULL, x INTEGER NOT NULL, y INTEGER NOT NULL,
      PRIMARY KEY (id), UNIQUE (label)
    )
    -> NO CHECK constraint
    -> NO deleted_at / is_deleted column

  seeded: table_ id=1 label='T3' status=seated seats=4 x=10 y=20 section='Main'
          visit id=1 table_id=1 party_size=2

  DELETE FROM table_ WHERE id = 1   ->  ACCEPTED (rowcount=1)

  COMPARISON 1: the table_ row is GONE (tables_left = 0)
                -> the floor map has no card for T3 any more
  COMPARISON 2: the VISIT SURVIVES and still points at the deleted table
                visit.table_id is still 1
                -> the party is still seated at a table that no longer exists

  ORPHAN COUNT (LEFT JOIN):
    SELECT count(*) FROM visit v LEFT JOIN table_ t ON t.id = v.table_id
      WHERE t.id IS NULL   ->  1

  CENSUS: table_ columns = ['id', 'label', 'section', 'seats', 'x', 'y']
  CENSUS: triggers across the whole schema = 0     -> nothing can refuse a delete

  CONTROL: PRAGMA foreign_keys = 0  -> the declared FK does not fire (feature 427 owns the pragma)
  CONTROL: a table_ with NO visit is ALSO deletable (rowcount=1)
           -> the schema does not discriminate between a table in use and a free one
```

⭐ **THE CORPUS NEVER DISCUSSES DELETING A DINING TABLE.** ⭐ **Six patterns searched over 1,251 corpus files: five return **0 files**, and the sixth (*`table.{0,25}delete guard`*) returns **2 files — both of them other features' own text about the `visit` guard**, ⭐ **neither about the `table_` row.**

⭐ **THE CORPUS SAYS SO IN ITS OWN WORDS.** ⭐ **Feature 611** (2026-12-21), verbatim: *"the delete-guard concept is owned **per table** — `menu_item` (522), `stock_entry` (470), `app_user` (464), `visit` (579), `bill`/`derived_tip` (586), `order_item` (610, this pass) — ⭐ **and `batch` is not one of them.**"* ⭐ **After 610 and 611, the tables with no delete-guard owner were exactly three: `derived_tip` (the child row), `shift` and `table_`. This slice takes the third; its two siblings take the first and the second.**

⭐ **THE FIVE COLUMNS ARE EACH OWNED FOR THEIR MUTABILITY — AND THE ROW IS NOT OWNED AT ALL.** Features **590** (`seats`), **592** (`x`/`y`), **594** (`label`), **595** (`section`) and **388** (`status`) own the columns. ⭐ **Nobody owns the row's deletion.**

⭐ **THE FLOOR MAP AND THE ORDER PANEL DISAGREE, AND BOTH ARE SHIPPED.** ⭐ **The floor card reads `table_`; the order panel reads `visit`.** ⭐ **Features 602, 603 and 604 are all about the shipped `index.html`'s floor card and order panel — ⭐ **604 is the same "one surface updated, another not" shape, filed for the billed visit. This slice is the floor-map half for a deleted table.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_c_table_delete.py`** (9 checks, 0 failures; it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **LOW for the demand — no shipped code deletes a `table_` today**, so the defect is **LATENT, not corrupting**.

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — ⭐ **read-only for every model, column and table name.** ⭐ **This slice adds NO column, NO constraint and NO trigger to `table_`.** ⭐ **The rule is a *write-path* rule, exactly as feature 586's own Implementation step 3 says of its helper.**
- ⭐ **A new service module** — `backend/app/services/table_service.py` (⭐ **the directory does not exist and must be created**; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape). ⭐ **It holds ONE function: `table_delete_is_permitted(session, table)`.**
- ⭐ **The regression test** — one file, in the project's existing test location. ⭐ **It must fail on today's schema and pass on the fixed one.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE ONE SERVICE MODULE AND ITS TEST, AND ITS SCOPE IS ONE OPERATION — THE DELETE — ON ONE TABLE.** ⭐ **IT TOUCHES NO HTML: the floor card and the order panel are owned by features 602, 603 and 604.**

## Endpoints and contracts added

**None.** ⭐ **No endpoint is added, changed or removed.** ⭐ **This slice adds no table-creation path and no table-delete path.** ⭐ **Feature 02 owns the seat write and feature 486 owns the shipped seat handler's capacity check; neither is affected.**

## Telegram interaction

**None.** ⭐ **This slice touches no Telegram code.** ⭐ **The cook-side bot is unaffected.**

## Verification protocol reference

**Re-run the parent's probe and expect the same numbers** — `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_c_table_delete.py` (it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**The regression tests this slice must add** (they fail on today's schema and pass on the fixed one):

1. ⭐ **Deleting a table that HAS a visit is REFUSED**, and the refusal **names the table, its label, the visit id and the party size**.
2. ⭐ **⭐ THE LEGITIMATE DELETE STILL WORKS: a table with NO visit is deletable** — ⭐ **a guard that makes every table undeletable would break legitimate setup cleanup** (⭐ **the same reasoning as feature 586's Open question 1**).
3. ⭐ **An `UPDATE` to a table's other fields is accepted** — ⭐ **this slice is a delete guard, not an immutability rule.** ⭐ **590, 592, 594, 595 and 388 each own their own column.**
4. ⭐ **NEGATIVE CONTROL: a duplicate PRIMARY KEY `id` is still refused**, and the `label` UNIQUE constraint still holds.
5. ⭐ **After a refused delete, the table AND its visit are both still present and readable** — ⭐ **the refusal changes nothing.**
6. ⭐ **The orphan is countable** — ⭐ **a `LEFT JOIN` from `visit` to `table_` returns zero orphan rows after the fix.**

**The environment the parent used:** `/opt/data/le31-verify-venv-2026-12-10/bin/python` (SQLModel 0.0.51). ⭐ **Reuse it — do not provision a new venv.**

⭐ **⚠️ POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in that venv) — ⭐ **every Postgres row in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip.** ⭐ **The implementer must record which dialect the shipped schema targets.**

⭐ **⚠️ THIS SLICE ADDS NO UNIQUENESS CONSTRAINT.** ⭐ **Feature 520 already records that `table_` carries **zero** unique constraints beyond `label` and that the two-tables-at-one-coordinate rule is **not** expressible as a `CHECK`.** ⭐ **The implementer must not widen this slice to cover the coordinate rule.**

⭐ **⚠️ THE INTERACTION WITH FEATURE 538 MUST BE RECORDED.** ⭐ **538 owns `visit.table_id`'s mutability (*"A seated visit's table can be rewritten after the party is seated"*).** ⭐ **This slice owns the table's DELETION — a different mechanism on the other end of the same edge.** ⭐ **The two must not be merged, and the implementer must record the interaction.**

## Rollback path

⭐ **Fully reversible and local.** ⭐ **Rollback is: delete `backend/app/services/table_service.py` and revert the test — the delete behaviour returns to exactly its pre-slice state.** ⭐ **No column is added, so no data migration is involved and no `Alembic` revision is needed.**

⭐ **⚠️ THE ROLLBACK RESTORES THE DEFECT, NOT A SAFE STATE.** ⭐ **After a rollback a table with a seated party can be deleted again, silently, and the floor map and the order panel will disagree with no way for the operator to tell which is wrong.** ⭐ **Say that in the commit message.**

## Linear status

- **Parent research issue: NOT CREATED.** ⭐ **The Linear **write** endpoint returned HTTP 400 `USAGE_LIMIT_EXCEEDED` (*"You've exceeded the free issue limit for this workspace…"*) with **`data: null`** — ⭐ **so NO issue exists and NO project attachment actually occurred.** ⭐ **RequestId recorded in the parent's fallback payload for 2026-12-22 (the parent's own probe — not copied forward).**
- **Sub-issue: NOT CREATED.** ⭐ **The sub-issue write was **not** attempted separately: the first probe proves the workspace-wide quota, and the client auto-retries into a cooldown after 3 consecutive failures.**
- ⭐ **Read endpoints remain reachable and were re-verified on 2026-12-22:** `teams` → exactly one team, key **`HMM`**; `projects` → exactly **three** — `le31 v1 — Core MVP` **P-HMM-3**, `le31 Workflow` **P-HMM-2**, `le31 Research` **P-HMM-1** — ⭐ **and `le31 v2 owner-pains` / `le31 v2-AI` still DO NOT EXIST**; `list_issue_statuses` → **`Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`**; `list_issue_labels` → **`Feature` = `972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`**.
- ⭐ **Per `skills/le31-feature-pipeline/SKILL.md` line 33, all four issues are routed to `le31 Research` (P-HMM-1) in the fallback payload ONLY; the INTENDED project for this v1 sub-issue is `le31 v1 — Core MVP` (P-HMM-3).**
- ⭐ **Fallback payload: `/opt/data/le31-brainstorm-2026-12-22.linear-fallback.json`.**

## Boundary — what this slice must NOT do

- ⭐ **Do NOT touch `table_.seats`, `table_.x`, `table_.y`, `table_.label`, `table_.section` or `table_.status`** — ⭐ **features 590, 592, 594, 595 and 388 own them.**
- ⭐ **Do NOT touch the capacity rule** (`party_size <= table_.seats`) — ⭐ **features 533, 501, 414, 486 and 590 own it.**
- ⭐ **Do NOT touch `visit.table_id`'s mutability** — ⭐ **feature 538** owns it. ⭐ **This slice is the table's DELETION, not the visit's rewrite.**
- ⭐ **Do NOT re-implement the `visit` delete guard** — ⭐ **feature 579** owns it.
- ⭐ **Do NOT touch the floor card or the order panel** — ⭐ **features 602, 603 and 604** own them. ⭐ **This slice adds no HTML.**
- ⭐ **Do NOT add a uniqueness constraint on the floor coordinates** — ⭐ **feature 520** owns that rule.
- ⭐ **Do NOT touch the `derived_tip` row's delete or the `shift` row's delete** — ⭐ **feature 612** (this pass's Pick A) and ⭐ **feature 613** (this pass's Pick B) own them.
- ⭐ **Do NOT add a tombstone column** — ⭐ **feature 579** owns the corpus's tombstone precedent; the tombstone decision is not this slice's to take.
