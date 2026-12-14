# le31-a-table-s-floor-map-position-can-be-rewritten-after-the-table-is-placed — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/592-le31-a-table-s-floor-map-position-can-be-rewritten-after-the-table-is-placed.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `592`
- Slug: `le31-a-table-s-floor-map-position-can-be-rewritten-after-the-table-is-placed`
- Contract file: `features/592-le31-a-table-s-floor-map-position-can-be-rewritten-after-the-table-is-placed.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The floor map's position — the pair of columns the map is made of — is freely rewritable, and the schema can be made to break feature 520's future constraint using only its own ordinary writes.**

`table_.x` and `table_.y` are two bare `INTEGER NOT NULL DEFAULT 0` columns. `table_` carries **zero `CHECK` occurrences** and **no index at all** (`PRAGMA index_list(table_)` → `[]`).

**Executed on 2026-12-14 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK A`):

```
  seed: [(1, 'T1', 3, 7), (2, 'T2', 9, 9)]

  A1: UPDATE table_ SET x=40, y=40 WHERE id=1   (the table is dragged)
      -> ACCEPTED (rowcount=1)
      now: [(1, 'T1', 40, 40), (2, 'T2', 9, 9)]

  A2: UPDATE table_ SET x=3, y=7 WHERE id=2   (a second table onto T1's ORIGINAL point)
      -> ACCEPTED (rowcount=1)
      now: [(1, 'T1', 40, 40), (2, 'T2', 3, 7)]

  A3: UPDATE table_ SET x=40, y=40 WHERE id=2   (T2 moves onto T1's NEW point)
      -> ACCEPTED (rowcount=1)
      now: [(1, 'T1', 40, 40), (2, 'T2', 40, 40)]

  CONSEQUENCE: two tables at one coordinate -> [(40, 40, 2)]
      <-- the state feature 520 exists to forbid, manufactured by the schema itself

  CONTROL (a constraint that DOES bite on this same table):
      INSERT a duplicate PRIMARY KEY id -> REJECTED (IntegrityError: (sqlite3.IntegrityError) UNIQUE constraint failed: table_.id)
      => the harness reports rejections faithfully; table_ enforces NOTHING about x/y.
```

⭐ **THE ORDERING FACT THAT DECIDES THIS SLICE'S PRIORITY:** **when 520's `UniqueConstraint` lands, it will refuse a legitimate future move — on a database that already contains the collision the schema itself created.** ⭐ **520's fix is not merely incomplete without this slice; it is positively dangerous until this slice lands.**

⭐ **THE CORPUS NAMED THIS SLICE AND NEVER WROTE IT.** ⭐ Feature **460**, *Out of scope*, verbatim:

> *"**`Table.x` / `Table.y` uniqueness.** The floor-map coordinates are **also unconstrained** — two tables may sit at the same `(x, y)` (executed: `SELECT COUNT(*) FROM table_ WHERE x=3 AND y=7` → **2**). **That is a *different* rule with a *different* mechanism** (a `UniqueConstraint` over a coordinate pair, not a spelling rule), and **it is not owned by any feature either.** **It is recorded here so a later pass can file it — it is NOT taken by this slice**…"*

⭐ **And the corpus later claimed only half of it** — feature **520**'s Goal is exclusively about *uniqueness* (*"Two tables cannot share a coordinate"*), and its *Out of scope* refuses to move a table: *"**Deleting, renumbering or moving an existing table** to make a constraint apply."* ⭐ **Nobody's slice owns the *move*.**

⭐ **AND IT IS NOT FEATURE 520.** ⭐ 520 owns the *collision* — *"two tables cannot share a coordinate"*. ⭐ **This slice owns the *move* — *"the table that was at (3,7) is now at (40,40), and there is no record that it moved"*.** ⭐ **Two different sentences about the same pair of columns; one owner each.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK A`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **LOW for the demand — and the reason is specific and must not be glossed: no shipped code writes a `Table` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`; `tables.py` has a `GET` and a `seat` route and **no table create or update route**), so the defect is **LATENT, not corrupting**. ⭐ **And the shipped `index.html` never reads `t.x` or `t.y`** — `renderFloor()` iterates `MOCK_TABLES` and groups by `section`. ⭐ **So the columns are served by `GET /api/tables` and consumed by nothing shipped.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — ⭐ **the `Table` class's declaration, if the implementer adds nothing.** ⭐ **On the recommended branch (a), this file is NOT modified at all** — the guard is a database trigger, not a model change. ⭐ **Read-only for every other model, column and table name.**
- ⭐ **The trigger** — ⭐ **a new Postgres trigger on `table_`, following feature **470**'s trigger pattern (which is the corpus's existing precedent for a `BEFORE UPDATE` guard).**
- ⭐ **The new change-event table** (option (b) only) — ⭐ **a new `SQLModel` table mirroring feature **523**'s price-change record and feature **533**'s visit-composition change event.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE MODEL (option (b) only) AND THE ONE TRIGGER, AND ITS SCOPE IS TWO COLUMNS.**

## Endpoints and contracts added

⭐ **NONE.** ⭐ The charter names no table-write endpoint and this slice does not add one. ⭐ **There is no `Table` write path today, and the trigger guards every write regardless of who issues it — which is precisely why the trigger, not a service helper, is the mechanism here.**

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** ⭐ The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message. ⭐ **The cook bot does not read `table_.x` or `table_.y` today, and this slice does not change that.**

## Verification protocol reference

⭐ **The probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`.** ⭐ **Run it before and after the change and compare the outputs.** ⭐ **It uses the repo's own `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file, one fresh database per probe, and it already contains the controls.**

**The probe must show, after the fix:**

| assertion | expected |
|---|---|
| A1 — `UPDATE table_ SET x=40, y=40 WHERE id=1` on a placed table | **REJECTED** |
| A2 — `UPDATE table_ SET x=3, y=7 WHERE id=2` on a placed table | **REJECTED** |
| A3 — `UPDATE table_ SET x=40, y=40 WHERE id=2` on a placed table | **REJECTED** |
| ⭐ **first placement** — `UPDATE table_ SET x=5, y=6` on a row still at `(0, 0)` | **ACCEPTED** |
| ⭐ **no-op** — `UPDATE table_ SET seats=6` (no coordinate change) | **ACCEPTED** |
| ⭐ **control** — `INSERT` a duplicate PRIMARY KEY `id` | **REJECTED** (proves the harness reports rejections faithfully) |
| ⭐ **520 interaction** — a move onto an occupied coordinate | **REJECTED by 520's rule** — ⭐ **assert only after 520 lands, and the test must name which feature closes it** |

⭐ **AND THE IMPLEMENTER MUST ALSO RUN THE TRIGGER AGAINST POSTGRES BEFORE SHIPPING.** ⭐ **The 2026-12-14 probe ran on SQLite (LE31's dev database per charter §3.1) — `psycopg` was not importable and Postgres was not exercised.** ⭐ **The defect is engine-independent (`table_` carries zero `CHECK` occurrences and no index on `x`/`y`), but the error strings are SQLite's and the trigger is Postgres-specific.**

⭐ **THE IMPLEMENTER MUST ALSO STATE, IN THE COMMIT MESSAGE:**
1. **the branch chosen** — refuse (a) or record (b);
2. **the mechanism chosen** — the trigger's exact shape, and ⭐ **a note that a plain `CHECK` was considered and rejected because a `CHECK` cannot compare a row against its previous value** (feature 413's vocabulary);
3. **how the first-placement exception is detected** — the `(0, 0)` shortcut or a new column (and, if a column, the dependency on feature 446);
4. **which rule fires first when 520 has not landed** — ⭐ **a move onto an occupied coordinate is permitted by this slice's rule and by the schema, so the answer must be stated explicitly.**

## Rollback path

⭐ **Fully reversible.** ⭐ **Drop the trigger; remove the constraint sentence; remove the test.** ⭐ **No row becomes invalid**, because the rule never rejected a legal write and the trigger never altered data. ⭐ **On option (b), also drop the `table_position_change` table** — ⭐ **it holds only rows the new write path creates, so removing it after the write path is removed loses nothing that existed before this slice.** ⭐ **No migration is needed to undo it on branch (a).**

⭐ **STOP EVIDENCE — the signal that this slice should be closed rather than finished:** ⭐ **a floor-map authoring route lands** (feature 24's forbidden editor, or a tables-admin route) **and the rule is still absent.** ⭐ **At that point the write path exists, the demand becomes real, and the rule must be in place before the first authored layout — or this slice has failed at its purpose.** ⭐ **Also stop and re-scope if 520 lands first and the implementer concludes the move is already constrained** — in that case this slice is `defer`, not `build`.

## Linear status

- **Parent research issue:** ⭐ **NOT CREATED.** ⭐ **The Linear MCP write endpoint is blocked by the workspace free-issue limit** — HTTP 400 `invalid_request` (*"You've exceeded the free issue limit for this workspace."*), requestId `a69b38ef2836dcac`, **the 74th consecutive day.** ⭐ **The probe failed BEFORE any write; no issue exists and no project attachment actually occurred.**
- **Sub-issue:** ⭐ **NOT CREATED** — same reason. ⭐ **The intended issue is recorded in `/opt/data/le31-daily-research-2026-12-14.linear-fallback.json`** with the full body, so it can be filed verbatim once the quota lifts.
- **Intended project:** `le31 v1 — Core MVP` (P-HMM-3). ⭐ **Routed to `le31 Research` (P-HMM-1) in the fallback payload only**, per `le31-feature-pipeline/SKILL.md` line 33.
- **Label:** `Feature` (`972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`). **Status:** `Done` for the research issue (`449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`).
- **Durable identifier for this slice until the issue exists:** ⭐ **`features/592-…md` + this HANDOFF + the commit sha.** ⭐ **Do not invent a Linear ID.**

## Boundary — what this slice must NOT do

- ⭐ **Do not add the coordinate uniqueness constraint** — ⭐ **feature **520** owns it.** ⭐ **Its *Out of scope* even refuses to move a table; this slice is the slice that owns the move.**
- ⭐ **Do not touch `table_.label`** — ⭐ **feature 594 of the same pass owns it.**
- ⭐ **Do not touch `table_.section`** — ⭐ **feature 460 owns the area's spelling; the area's *mutability* is unowned and is deliberately not taken here.**
- ⭐ **Do not touch `table_.seats`** — ⭐ **feature 590 owns it.**
- ⭐ **Do not touch `visit.table_id`** — ⭐ **feature 538 owns which table a party is seated at. That is a different question from where the table *is*.**
- ⭐ **Do not build a drag-and-drop editor** — ⭐ **feature 24 explicitly forbids it** (*"explicitly forbidden by charter §3.2"*). ⭐ **"Admin-only" is not an enforcement mechanism and this slice does not add an admin role.**
- ⭐ **Do not create a table CRUD route** — ⭐ **none exists today and this slice must not create one.**
- ⭐ **Do not add a `CHECK` and then weaken it to fit.** ⭐ **A plain `CHECK` cannot express "unchanged since insert".** ⭐ **Feature **404** owns the `CHECK` family; feature **413** owns the trigger mechanism.**
- ⭐ **Do not generalise to "the row is immutable."** ⭐ **This slice guards two columns. An `UPDATE` that touches no coordinate must keep working, and the regression test asserts it.**
