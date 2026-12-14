# le31-a-table-s-name-can-be-rewritten-into-both-the-states-the-label-rules-forbid — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/594-le31-a-table-s-name-can-be-rewritten-into-both-the-states-the-label-rules-forbid.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `594`
- Slug: `le31-a-table-s-name-can-be-rewritten-into-both-the-states-the-label-rules-forbid`
- Contract file: `features/594-le31-a-table-s-name-can-be-rewritten-into-both-the-states-the-label-rules-forbid.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The name the waiter says out loud can be rewritten — into a duplicate *or* into nothing — and neither filed rule owns the rewrite.**

`table_.label` is a bare `str` — `VARCHAR NOT NULL`, no `CHECK`, **no index at all** (`PRAGMA index_list(table_)` → `[]`), and therefore **no UNIQUE constraint** (feature 455 has not landed). The DDL census reads **0 `CHECK` occurrences on all ten tables**.

**Executed on 2026-12-14 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK C`):

```
  seed: [(1, 'T1'), (2, 'T2')]

  C1: UPDATE table_ SET label='T2' WHERE id=1   (two tables, one spoken name)
      -> ACCEPTED (rowcount=1)
      now: [(1, 'T2'), (2, 'T2')]

  C2: UPDATE table_ SET label='' WHERE id=2   (the name the waiter says becomes empty)
      -> ACCEPTED (rowcount=1)
      now: [(1, 'T2'), (2, '')]

  CONSEQUENCE: feature 455 owns UNIQUENESS, feature 526 owns PRESENCE.
             NEITHER owns the REWRITE. A UNIQUE/CHECK constraint, once 455/526 land,
             fires on INSERT and on UPDATE — but the trigger/guard question is separate.

  CONTROL (a constraint that DOES bite on this same table):
      INSERT a duplicate PRIMARY KEY id -> REJECTED (IntegrityError: (sqlite3.IntegrityError) UNIQUE constraint failed: table_.id)
      PRAGMA index_list(table_) -> []
      => no UNIQUE index on table_.label today; feature 455 has NOT landed.
```

⭐ **THE ORDERING FACT THAT SHAPES THIS SLICE: NEITHER 455 NOR 526 HAS LANDED.** ⭐ **So both forbidden states in C1 and C2 are currently the *only* reachable states** — ⭐ **and this slice must be buildable and testable on its own.**

⭐ **⭐ THIS SLICE HAS A GATE THAT CAN END IT: read 455 and 526 FIRST.** ⭐ **Feature 455's Goal offers *two* mechanisms — *"a `UniqueConstraint` (or an equivalent index plus a guarded write path)"* — and **they are not equivalent**: ⭐ **a `UniqueConstraint` fires on `UPDATE` as well as `INSERT`, while a *guarded write path* fires only where the guard is called.** ⭐ **So the answer to "is the rewrite already covered?" depends on which branch of 455 lands. ⭐ **If 455's constraint has landed and fires on `UPDATE`, then C1 is already impossible and the honest outcome is `defer`, not a second implementation.** ⭐ **The implementer must determine this and record the answer before writing any code.**

⭐ **AND IT IS NOT FEATURE 455 OR 526.** ⭐ 455's Goal is *"Make the label **mean one thing**: **exactly one table per label**, so that when the waiter says *"table 4"* there is exactly one table 4"* — ⭐ **a rule about the *value*.** ⭐ 526's Goal is *"Make it impossible for a **table** to carry a label that is empty or only whitespace"* — ⭐ **also a rule about the *value*.** ⭐ **Neither says what happens to a table whose label is *replaced*.** ⭐ **This slice owns the *move*.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**. ⭐ **Subject to the gate in *Implementation steps* 1 — if 455 and 526 have already landed and cover the rewrite, the decision becomes `defer`.**

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK C`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **LOW for the demand — no shipped code writes a `Table` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`; `tables.py` has a `GET` and a `seat` route and **no table create or update route**), so the defect is **LATENT, not corrupting**.

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — ⭐ **the `Table` class's declaration, if the implementer adds nothing.** ⭐ **On the recommended branch (a), this file is NOT modified at all** — the guard is a database trigger, not a model change. ⭐ **Read-only for every other model, column and table name.**
- ⭐ **The trigger** — ⭐ **a new Postgres trigger on `table_`, following feature **470**'s trigger pattern (the corpus's existing precedent for a `BEFORE UPDATE` guard).**
- ⭐ **The new change-event table** (option (b) only) — ⭐ **a new `SQLModel` table mirroring feature **523**'s price-change record and feature **533**'s visit-composition change event.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE MODEL (option (b) only) AND THE ONE TRIGGER, AND ITS SCOPE IS ONE COLUMN.**

## Endpoints and contracts added

⭐ **NONE.** ⭐ The charter names no table-write endpoint and this slice does not add one. ⭐ **There is no `Table` write path today, and the trigger guards every write regardless of who issues it — which is precisely why the trigger, not a service helper, is the mechanism here.**

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** ⭐ The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message. ⭐ **The cook bot does not read `table_.label` today, and this slice does not change that.** ⭐ **If a future kitchen ticket begins to carry the table's name, this slice's rule is what makes that name trustworthy** — ⭐ **a ticket that says "T2" must mean one table.**

## Verification protocol reference

⭐ **The probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`.** ⭐ **Run it before and after the change and compare the outputs.** ⭐ **It uses the repo's own `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file, one fresh database per probe, and it already contains the controls.**

**The probe must show, after the fix:**

| assertion | expected |
|---|---|
| C1 — `UPDATE table_ SET label='T2' WHERE id=1` | **REJECTED** |
| C2 — `UPDATE table_ SET label='' WHERE id=2` | **REJECTED** |
| ⭐ **create** — `INSERT` a table with any label, including a duplicate | **ACCEPTED** |
| ⭐ **no-op** — `UPDATE table_ SET seats=6` (no label change) | **ACCEPTED** |
| ⭐ **sibling columns** — `UPDATE table_ SET x=5` or `SET y=6` | **ACCEPTED** — ⭐ **590 and 592 own those; this slice must not freeze them as a side effect** |
| ⭐ **control** — `INSERT` a duplicate PRIMARY KEY `id` | **REJECTED** (proves the harness reports rejections faithfully) |
| ⭐ **455 interaction** — a rename onto an existing label | **REJECTED** — ⭐ **assert only after 455 lands, and the test must name which feature closes it** |
| ⭐ **526 interaction** — a rename to `''` or to whitespace | **REJECTED** — ⭐ **assert only after 526 lands, and the test must name which feature closes it** |

⭐ **AND THE IMPLEMENTER MUST ALSO RUN THE TRIGGER AGAINST POSTGRES BEFORE SHIPPING.** ⭐ **The 2026-12-14 probe ran on SQLite (LE31's dev database per charter §3.1) — `psycopg` was not importable and Postgres was not exercised.** ⭐ **The defect is engine-independent (`table_` carries zero `CHECK` occurrences and no index on `label`), but the error strings are SQLite's and the trigger is Postgres-specific.**

⭐ **THE IMPLEMENTER MUST ALSO STATE, IN THE COMMIT MESSAGE:**
1. **⭐ THE GATE ANSWER** — ⭐ **which of 455's two mechanisms is or will be in place, and therefore whether C1 and C2 are already covered.** ⭐ **If both are covered, this slice is `defer` and must be closed as such — not implemented as a duplicate.**
2. **the branch chosen** — refuse (a) or record (b);
3. **the mechanism chosen** — the trigger's exact shape, and ⭐ **a note that a plain `CHECK` was considered and rejected because a `CHECK` cannot compare a row against its previous value** (feature 413's vocabulary);
4. **⭐ WHETHER A TABLE MAY EVER BE RENAMED, AND WHETHER A RENAME IS PERMITTED ONLY WHILE THE TABLE IS FREE.** ⭐ **Option (c) — permit a rename only while the table has no open visit — is the same "has it been used?" shape features 523 and 533 use; the implementer must either adopt it or explicitly reject it, with a reason.**

## Rollback path

⭐ **Fully reversible.** ⭐ **Drop the trigger; remove the constraint sentence; remove the test.** ⭐ **No row becomes invalid**, because the rule never rejected a legal write and the trigger never altered data. ⭐ **On option (b), also drop the `table_label_change` table** — ⭐ **it holds only rows the new write path creates, so removing it after the write path is removed loses nothing that existed before this slice.** ⭐ **No migration is needed to undo it on branch (a).**

⭐ **STOP EVIDENCE — the signal that this slice should be closed rather than finished:** ⭐ **a table-admin write path lands** (a table CRUD route, or the floor-plan authoring surface) **and the rule is still absent.** ⭐ **At that point the write path exists, the demand becomes real, and the rule must be in place before the first rename — or this slice has failed at its purpose.** ⭐ **Also stop and re-scope if 455 and 526 land and their mechanisms cover the rewrite — in that case this slice is `defer`, not `build`.**

## Linear status

- **Parent research issue:** ⭐ **NOT CREATED.** ⭐ **The Linear MCP write endpoint is blocked by the workspace free-issue limit** — HTTP 400 `invalid_request` (*"You've exceeded the free issue limit for this workspace."*), requestId `a69b38ef2836dcac`, **the 74th consecutive day.** ⭐ **The probe failed BEFORE any write; no issue exists and no project attachment actually occurred.**
- **Sub-issue:** ⭐ **NOT CREATED** — same reason. ⭐ **The intended issue is recorded in `/opt/data/le31-daily-research-2026-12-14.linear-fallback.json`** with the full body, so it can be filed verbatim once the quota lifts.
- **Intended project:** `le31 v1 — Core MVP` (P-HMM-3). ⭐ **Routed to `le31 Research` (P-HMM-1) in the fallback payload only**, per `le31-feature-pipeline/SKILL.md` line 33.
- **Label:** `Feature` (`972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`). **Status:** `Done` for the research issue (`449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`).
- **Durable identifier for this slice until the issue exists:** ⭐ **`features/594-…md` + this HANDOFF + the commit sha.** ⭐ **Do not invent a Linear ID.**

## Boundary — what this slice must NOT do

- ⭐ **Do not add the uniqueness constraint** — ⭐ **feature **455** owns it.** ⭐ **Do not add a presence `CHECK`** — ⭐ **feature 526** owns it.** ⭐ **Do not add a spelling rule** — ⭐ **feature 527** owns it.**
- ⭐ **Do not touch `table_.x` / `table_.y`** — ⭐ **feature 592 of the same pass owns the position's rewrite.**
- ⭐ **Do not touch `table_.section`** — ⭐ **feature 460 owns the area's spelling; the area's *mutability* is unowned and is deliberately not taken here.**
- ⭐ **Do not touch `table_.seats`** — ⭐ **feature 590 owns the seat count's mutability.**
- ⭐ **Do not touch `table_.status`** — ⭐ **feature 388 owns the status column and the double-seating guard.**
- ⭐ **Do not touch `visit.table_id`** — ⭐ **feature 538 owns which table a party is seated at.**
- ⭐ **Do not add a `CHECK` and then weaken it to fit.** ⭐ **A plain `CHECK` cannot express "unchanged since insert".** ⭐ **Feature **404** owns the `CHECK` family; feature **413** owns the trigger mechanism.**
- ⭐ **Do not generalise to "the row is immutable."** ⭐ **This slice guards one column. An `UPDATE` that touches no label must keep working, and the regression test asserts it.**
- ⭐ **Do not generalise to the spoken-name family.** ⭐ **`app_user.name` is feature 593 of the same pass; `menu_item.name` is 458; `batch.notes` is 445/550.** ⭐ **Same shape, different entities — one owner each.**
- ⭐ **Do not add an administrator role or an authorization boundary.** ⭐ **None exists in LE31 today; recording *who renamed what* is not the same as deciding *whether they may*, and the contract says so.**
