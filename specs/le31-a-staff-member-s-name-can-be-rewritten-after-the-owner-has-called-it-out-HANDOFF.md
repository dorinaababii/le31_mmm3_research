# le31-a-staff-member-s-name-can-be-rewritten-after-the-owner-has-called-it-out — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/593-le31-a-staff-member-s-name-can-be-rewritten-after-the-owner-has-called-it-out.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `593`
- Slug: `le31-a-staff-member-s-name-can-be-rewritten-after-the-owner-has-called-it-out`
- Contract file: `features/593-le31-a-staff-member-s-name-can-be-rewritten-after-the-owner-has-called-it-out.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The name the owner calls across the room can be rewritten — into a duplicate, or into nothing — and the two features that exist to forbid those states have not landed.**

`app_user.name` is a bare `str` — `VARCHAR NOT NULL`, no `CHECK`, **no index at all** (`PRAGMA index_list(app_user)` → `[]`), and therefore **no UNIQUE constraint** (feature 462 has not landed). The DDL census reads **0 `CHECK` occurrences on all ten tables**.

**Executed on 2026-12-14 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK B`):

```
  seed: [(1, 'Marco', <UserRole.server: 'server'>), (2, 'Sofia', <UserRole.cook: 'cook'>)]

  B1: UPDATE app_user SET name='Sofia' WHERE id=1   (two staff, one spoken name)
      -> ACCEPTED (rowcount=1)
      now: [(1, 'Sofia', <UserRole.server: 'server'>), (2, 'Sofia', <UserRole.cook: 'cook'>)]

  B2: UPDATE app_user SET name='' WHERE id=2   (the spoken name becomes empty)
      -> ACCEPTED (rowcount=1)
      now: [(1, 'Sofia', <UserRole.server: 'server'>), (2, '', <UserRole.cook: 'cook'>)]

  CONSEQUENCE: feature 462 owns UNIQUENESS, feature 526 owns PRESENCE.
             Neither owns the REWRITE — and one UPDATE reaches BOTH forbidden states.

  CONTROL (a constraint that DOES bite on this same table):
      INSERT a duplicate PRIMARY KEY id -> REJECTED (IntegrityError: (sqlite3.IntegrityError) UNIQUE constraint failed: app_user.id)

  CONTROL 2 — the DECLARED rule (uniqueness) does NOT exist yet either:
      PRAGMA index_list(app_user) -> []
      => no UNIQUE index on app_user.name today; feature 462 has NOT landed.
```

⭐ **THE ORDERING FACT THAT SHAPES THIS SLICE: NEITHER 462 NOR 526 HAS LANDED.** ⭐ **So the duplicate in B1 is not a hole in a rule — it is currently the *only* reachable state.** ⭐ **This slice must therefore be buildable and testable on its own, without assuming 462's or 526's constraint exists.**

⭐ **THE CORPUS NAMED THIS SLICE TWICE AND NEVER WROTE IT.** ⭐ Feature **539**'s HANDOFF, verbatim:

> *"**`app_user.name`** — rewritable, and features **526**, **527** and **458** own the *spoken-name* family (presence, spelling, uniqueness) on other entities. **The staff name's own mutability is a separate question, recorded here, not taken.**"*

⭐ And feature **470**'s *Out of scope*, verbatim:

> *"**`UPDATE app_user.role server->manager` was ACCEPTED**, and `UPDATE app_user.name` was ACCEPTED. The corpus sweep for `appuser.{0,30}role.{0,30}(update|change|mutable)` returns **0 hits** — **no feature owns the staff-role change event.** Recorded, not filed."*

⭐ **AND THE CORPUS'S OWN WORD FOR THE HARM IS ALREADY WRITTEN DOWN** — feature **462**'s framing: *"**the staff roster cannot say who Marco is.**"*

⭐ **AND IT IS NOT FEATURE 462.** ⭐ 462 owns the *value* — a `UniqueConstraint` — and its *Out of scope* says, verbatim: *"**Any change to `AppUser` other than the `name` constraint.** No new column, no new table, no change to `pin_hash`, `role` or `id`."* ⭐ **This slice owns the *move*.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK B`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **LOW for the demand — no shipped code writes an `AppUser` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`; `tables.py` writes only `Visit`), so the defect is **LATENT, not corrupting**. ⭐ **And the 2026-12-14 probe confirmed 0 matches for `app_user` / `AppUser` / `.name` in `backend/app/bot/cook_bot.py` — the cook bot does not read the staff name today.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — ⭐ **the `AppUser` class's declaration, if the implementer adds nothing.** ⭐ **On the recommended branch (a), this file is NOT modified at all** — the guard is a database trigger, not a model change. ⭐ **Read-only for every other model, column and table name.**
- ⭐ **The trigger** — ⭐ **a new Postgres trigger on `app_user`, following feature **470**'s trigger pattern (the corpus's existing precedent for a `BEFORE UPDATE` guard).**
- ⭐ **The new change-event table** (option (b) only) — ⭐ **a new `SQLModel` table mirroring feature **523**'s price-change record and feature **533**'s visit-composition change event.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE MODEL (option (b) only) AND THE ONE TRIGGER, AND ITS SCOPE IS ONE COLUMN.**

## Endpoints and contracts added

⭐ **NONE.** ⭐ The charter names no roster-write endpoint and this slice does not add one. ⭐ **There is no `AppUser` write path today, and the trigger guards every write regardless of who issues it — which is precisely why the trigger, not a service helper, is the mechanism here.**

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** ⭐ The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message. ⭐ **The cook bot does not read `app_user.name` today — confirmed by the 2026-12-14 probe — and this slice does not change that.** ⭐ **If a future bot message begins to greet staff by name, this slice's rule is what makes that name trustworthy.**

## Verification protocol reference

⭐ **The probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`.** ⭐ **Run it before and after the change and compare the outputs.** ⭐ **It uses the repo's own `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file, one fresh database per probe, and it already contains the controls.**

**The probe must show, after the fix:**

| assertion | expected |
|---|---|
| B1 — `UPDATE app_user SET name='Sofia' WHERE id=1` | **REJECTED** |
| B2 — `UPDATE app_user SET name='' WHERE id=2` | **REJECTED** |
| ⭐ **create** — `INSERT` a staff member with any name, including a duplicate | **ACCEPTED** |
| ⭐ **no-op** — `UPDATE app_user SET pin_hash=…` (no name change) | **ACCEPTED** |
| ⭐ **role** — `UPDATE app_user SET role=…` | **ACCEPTED** — ⭐ **524 owns that path; this slice must not freeze `role` as a side effect** |
| ⭐ **control** — `INSERT` a duplicate PRIMARY KEY `id` | **REJECTED** (proves the harness reports rejections faithfully) |
| ⭐ **462 interaction** — a rename onto an existing name | **REJECTED** — ⭐ **assert only after 462 lands, and the test must name which feature closes it** |
| ⭐ **526 interaction** — a rename to `''` or to whitespace | **REJECTED** — ⭐ **assert only after 526 lands, and the test must name which feature closes it** |

⭐ **AND THE IMPLEMENTER MUST ALSO RUN THE TRIGGER AGAINST POSTGRES BEFORE SHIPPING.** ⭐ **The 2026-12-14 probe ran on SQLite (LE31's dev database per charter §3.1) — `psycopg` was not importable and Postgres was not exercised.** ⭐ **The defect is engine-independent (`app_user` carries zero `CHECK` occurrences and no index on `name`), but the error strings are SQLite's and the trigger is Postgres-specific.**

⭐ **THE IMPLEMENTER MUST ALSO STATE, IN THE COMMIT MESSAGE:**
1. **the branch chosen** — refuse (a) or record (b);
2. **the mechanism chosen** — the trigger's exact shape, and ⭐ **a note that a plain `CHECK` was considered and rejected because a `CHECK` cannot compare a row against its previous value** (feature 413's vocabulary);
3. **⭐ WHICH OF B1 AND B2 SURVIVES 462 AND 526** — ⭐ **the implementer must read both features and state, after 462 lands, exactly which of the two forbidden states it closes and which it leaves open** (the empty name and a silent rename to a *new* unique name both survive a pure uniqueness constraint);
4. **⭐ WHETHER A PERSON MAY EVER BE RENAMED** — ⭐ **and if so, which branch permits it.** ⭐ **A staff member may change their name; option (a) forbids the rename outright and option (b) permits and records it.** ⭐ **The corpus owns no "rename a staff member" feature, so this slice is deciding whether to create one or refuse one — and must say which.**

## Rollback path

⭐ **Fully reversible.** ⭐ **Drop the trigger; remove the constraint sentence; remove the test.** ⭐ **No row becomes invalid**, because the rule never rejected a legal write and the trigger never altered data. ⭐ **On option (b), also drop the `app_user_name_change` table** — ⭐ **it holds only rows the new write path creates, so removing it after the write path is removed loses nothing that existed before this slice.** ⭐ **No migration is needed to undo it on branch (a).**

⭐ **STOP EVIDENCE — the signal that this slice should be closed rather than finished:** ⭐ **a staff-roster write path lands** (a roster admin route, or the owner-management surface) **and the rule is still absent.** ⭐ **At that point the write path exists, the demand becomes real, and the rule must be in place before the first roster edit — or this slice has failed at its purpose.** ⭐ **Also stop and re-scope if 462 lands first and the implementer concludes the rewrite is already constrained — in that case this slice is `defer`, not `build`.**

## Linear status

- **Parent research issue:** ⭐ **NOT CREATED.** ⭐ **The Linear MCP write endpoint is blocked by the workspace free-issue limit** — HTTP 400 `invalid_request` (*"You've exceeded the free issue limit for this workspace."*), requestId `a69b38ef2836dcac`, **the 74th consecutive day.** ⭐ **The probe failed BEFORE any write; no issue exists and no project attachment actually occurred.**
- **Sub-issue:** ⭐ **NOT CREATED** — same reason. ⭐ **The intended issue is recorded in `/opt/data/le31-daily-research-2026-12-14.linear-fallback.json`** with the full body, so it can be filed verbatim once the quota lifts.
- **Intended project:** `le31 v1 — Core MVP` (P-HMM-3). ⭐ **Routed to `le31 Research` (P-HMM-1) in the fallback payload only**, per `le31-feature-pipeline/SKILL.md` line 33.
- **Label:** `Feature` (`972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`). **Status:** `Done` for the research issue (`449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`).
- **Durable identifier for this slice until the issue exists:** ⭐ **`features/593-…md` + this HANDOFF + the commit sha.** ⭐ **Do not invent a Linear ID.**

## Boundary — what this slice must NOT do

- ⭐ **Do not add the uniqueness constraint** — ⭐ **feature **462** owns it.** ⭐ **Do not add a presence `CHECK`** — ⭐ **feature **526** owns it.** ⭐ **Do not add a spelling rule** — ⭐ **feature 527** owns it.**
- ⭐ **Do not touch `app_user.role`** — ⭐ **feature 442 owns the enum membership and feature 524 owns the role-change event.** ⭐ **The 2026-12-14 probe observed `role='wizard'` being accepted; that is 442's finding and is deliberately not re-picked here.**
- ⭐ **Do not touch `app_user.pin_hash`** — ⭐ **feature 463 owns the credential.**
- ⭐ **Do not touch `app_user`'s deactivation or deletion** — ⭐ **feature 464 owns it.**
- ⭐ **Do not touch `visit.server_id`** — ⭐ **feature 539 owns the server-change event.**
- ⭐ **Do not generalise to the spoken-name family** — ⭐ **`table_.label` is feature 594 of the same pass; `menu_item.name` is 458; `batch.notes` is 445/550.** ⭐ **Same shape, different entities — one owner each.**
- ⭐ **Do not add a `CHECK` and then weaken it to fit.** ⭐ **A plain `CHECK` cannot express "unchanged since insert".** ⭐ **Feature **404** owns the `CHECK` family; feature **413** owns the trigger mechanism.**
- ⭐ **Do not generalise to "the row is immutable."** ⭐ **This slice guards one column. An `UPDATE` that touches no name must keep working, and the regression test asserts it.**
- ⭐ **Do not add an administrator role or an authorization boundary.** ⭐ **None exists in LE31 today; recording *who renamed whom* is not the same as deciding *whether they may*, and the contract says so.**
