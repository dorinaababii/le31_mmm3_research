# Feature 593 — A staff member's name can be rewritten after the owner has called it out: `app_user.name` is the name the owner says across the room, and nobody owns its mutability

> **Slug:** `le31-a-staff-member-s-name-can-be-rewritten-after-the-owner-has-called-it-out`  ·  **HANDOFF:** `specs/le31-a-staff-member-s-name-can-be-rewritten-after-the-owner-has-called-it-out-HANDOFF.md`
>
> **Pick B of Daily Research 2026-12-14.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-14 by the parent.**
>
> `backend/app/models.py`, `class AppUser`, verbatim (lines 74–80):
>
> ```python
> class AppUser(SQLModel, table=True):
>     __tablename__ = "app_user"
>
>     id: int | None = Field(default=None, primary_key=True)
>     name: str
>     pin_hash: str     # bcrypt-hashed
>     role: UserRole
> ```
>
> **⭐ THE FINDING, AS OBSERVED BY EXECUTION ON 2026-12-14** (parent-run probe, `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK B`, against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file):
>
> ```
>   seed: [(1, 'Marco', <UserRole.server: 'server'>), (2, 'Sofia', <UserRole.cook: 'cook'>)]
>
>   B1: UPDATE app_user SET name='Sofia' WHERE id=1   (two staff, one spoken name)
>       -> ACCEPTED (rowcount=1)
>       now: [(1, 'Sofia', <UserRole.server: 'server'>), (2, 'Sofia', <UserRole.cook: 'cook'>)]
>
>   B2: UPDATE app_user SET name='' WHERE id=2   (the spoken name becomes empty)
>       -> ACCEPTED (rowcount=1)
>       now: [(1, 'Sofia', <UserRole.server: 'server'>), (2, '', <UserRole.cook: 'cook'>)]
>
>   CONSEQUENCE: feature 462 owns UNIQUENESS, feature 526 owns PRESENCE.
>              Neither owns the REWRITE — and one UPDATE reaches BOTH forbidden states.
>
>   CONTROL (a constraint that DOES bite on this same table):
>       INSERT a duplicate PRIMARY KEY id -> REJECTED (IntegrityError: (sqlite3.IntegrityError) UNIQUE constraint failed: app_user.id)
>
>   CONTROL 2 — the DECLARED rule (uniqueness) does NOT exist yet either:
>       PRAGMA index_list(app_user) -> []
>       => no UNIQUE index on app_user.name today; feature 462 has NOT landed.
> ```
>
> ⭐ **THE PARENT'S PROBE ALSO ESTABLISHES THE ORDERING FACT: NEITHER 462 NOR 526 HAS LANDED.** ⭐ `PRAGMA index_list(app_user)` returns **`[]`** — there is **no UNIQUE index on `app_user.name` today**, and the DDL census reads **0 `CHECK` occurrences on all ten tables**, including `app_user`. ⭐ **So the duplicate in B1 is not merely unguarded — it is currently the *only* reachable state.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for the demand — no shipped code writes an `AppUser` today (`backend/app/routers/` holds only `__init__.py` and `tables.py`, and `tables.py` writes only `Visit`), so the defect is **latent, not corrupting**.

## Goal

Make the **staff name** mean one thing: *the name the owner calls is the name on the roster, and it is not replaced in silence.*

Concretely, four outcomes:

1. **A staff member's name is not silently replaced.** ⭐ **Either the rewrite is refused, or the rewrite is recorded** — and the implementer picks one branch and records the choice in the commit message.
2. **The name a person was called by stays recoverable.** ⭐ **A person who was "Marco" last Tuesday and is "Miguel" today must not erase the fact that they were Marco last Tuesday** — because the bills and the ledger that name them were written under the old name.
3. **The two filed rules are not silently bypassed.** ⭐ **Feature 462 owns *uniqueness* and feature 526 owns *presence*; this slice owns the *rewrite*, and it must be compatible with both** — ⭐ **it must not re-decide either of them.**
4. **The rule is written down, in one place.**

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md` — the staff roster and the two operational roles):

> | **P0** | Cook uploads a menu photo via Telegram… | … |

⭐ **AND THE CHARTER'S OWN PRIVACY AND ROLES FRAMING BEARS DIRECTLY ON THIS COLUMN.** ⭐ `app_user.name` is the **only** personal identifier in the schema — there is no email, no phone, no address (⭐ **consistent with §3.7's "store only data needed for restaurant operations"**). ⭐ **So this column is simultaneously the most operationally load-bearing and the most privacy-sensitive field in the roster.**

⭐ **AND THE CORPUS'S OWN WORD FOR THE HARM IS ALREADY WRITTEN DOWN** — feature **462**'s framing, verbatim: *"**the staff roster cannot say who Marco is.**"*

## Scope

**In scope (v1):**

- **A guard on `app_user.name`** — a rewrite of a staff member's name on an existing row is **refused** (or **recorded**, per the chosen branch).
- ⭐ **The interaction with feature 462's uniqueness rule, stated explicitly: 462 owns the *value* (a `UniqueConstraint`); this slice owns the *move*.** ⭐ **And with 526's presence rule: 526 owns the *value* (non-empty after stripping whitespace); this slice owns the *move*.** ⭐ **One `UPDATE` can reach both forbidden states, so this slice must not be implemented as if only one of them existed.**
- ⭐ **The interaction with features 442 and 524, stated explicitly: 442 owns the *role enum's membership* and 524 owns the *role change event*.** ⭐ **This slice must not widen into the role** — ⭐ **the role's own rewrite is a filed feature, and the staff name's is not.**
- **A regression test** that fails on today's schema and passes on the fixed one, asserting:
  - a name rewrite on an existing staff member is **refused** (or produces a record, per the branch);
  - ⭐ **creating a staff member with any name is accepted** — ⭐ **the roster must be able to hire someone called anything, including a name that another person once had**;
  - ⭐ **an `UPDATE` that touches no name is accepted** — ⭐ **this slice guards one column, not the row**;
  - ⭐ **the role may still be changed by 524's path** — ⭐ **this slice must not freeze `role` as a side effect.**

## Out of scope

- **`app_user.name` uniqueness** — ⭐ **feature 462 owns it.** ⭐ **This slice does not add a `UniqueConstraint` and must not duplicate 462's work.**
- **`app_user.name` presence** — ⭐ **feature 526 owns it** (for the table-label family; 527 owns the spelling). ⭐ **This slice must not add a presence `CHECK` of its own.**
- **`app_user.role`** — ⭐ **feature 442 owns the enum membership and feature 524 owns the role-change event.** ⭐ **The 2026-12-14 probe observed `role='wizard'` (a value outside the `UserRole` enum) being accepted — ⭐ **that is 442's finding and is deliberately NOT re-picked here.**
- **`app_user.pin_hash`** — ⭐ **feature 463 owns the credential.**
- **`app_user` deactivation / deletion** — ⭐ **feature 464 owns it.**
- **`visit.server_id`** — ⭐ **feature 539 owns the server-change event.**
- **`table_.label` / `menu_item.name` / `batch.notes` rewrites** — ⭐ **these are the *spoken-name family* on other entities and are owned elsewhere (594, 458, 550).** ⭐ **This slice is `app_user.name` and nothing else.**
- **A `CHECK` constraint or `STRICT` tables** — ⭐ **feature 404 owns the first `CHECK`.** ⭐ **A plain `CHECK` cannot compare a row against its previous value, so "unchanged since insert" is generally not expressible as a `CHECK`** — ⭐ **the mechanism is a trigger, and the implementer must not weaken a `CHECK` to fit.**
- **Alembic / schema evolution** — feature **446** owns that. ⭐ **Option (a) adds no column, so it does not need 446.**
- **A general "the row is immutable" rule, or an append-only roster** — ⭐ **the roster is not a ledger.** ⭐ **`stock_entry` is append-only (feature 470); `app_user` is not, and this slice does not make it one.**

## Description

**The defect, as observed.** ⭐ **`app_user.name` is a bare `str` — `VARCHAR NOT NULL` with no `CHECK`, no index, and no uniqueness constraint.** ⭐ The parent's DDL census reads **0 `CHECK` occurrences on all ten tables**, and `PRAGMA index_list(app_user)` returns **`[]`** — ⭐ **so there is no UNIQUE index on `app_user.name` today, and feature 462 has not landed.**

⭐ **WHY THE REWRITE IS THE GAP AND NOT THE VALUE.** ⭐ Feature **462**'s Goal is *"**the database refuses a second table with an existing label**"* — no wait, that is 455; **462's** Goal is a `UniqueConstraint` on the staff name, and its *Out of scope* says, verbatim: *"**Any change to `AppUser` other than the `name` constraint.** No new column, no new table, no change to `pin_hash`, `role` or `id`."* ⭐ **So 462 constrains the value; it does not say what happens when the value is replaced.** ⭐ Feature **526**'s Goal is *"**A table's label is never empty**"* — ⭐ **the label's presence, and this slice is about the *staff* name.** ⭐ **Two features own a rule about a spoken name; neither owns the spoken name being rewritten.**

⭐ **AND THE CORPUS RECORDED THIS EXACT QUESTION TWICE AND DECLINED IT BOTH TIMES.** ⭐ Feature **539**'s HANDOFF, verbatim: *"**`app_user.name`** — rewritable, and features **526**, **527** and **458** own the *spoken-name* family (presence, spelling, uniqueness) on other entities. **The staff name's own mutability is a separate question, recorded here, not taken.**"* ⭐ And feature **470**'s *Out of scope*, verbatim: *"**`UPDATE app_user.role server->manager` was ACCEPTED**, and `UPDATE app_user.name` was ACCEPTED."* ⭐ **The corpus measured it, wrote it down, and moved on.**

⭐ **WHY IT MATTERS MORE THAN A DUPLICATE NAME.** ⭐ LE31's schema stores people by **`id`** but *names* them by **string** wherever a human reads them — ⭐ **the bill's `closed_by` is an id, but the waiter screen, the bot's messages and the owner's own memory are all strings.** ⭐ So when a name is rewritten: ⭐ **the roster can no longer say which of the two "Sofia"s took the order**, and ⭐ **any record that displays the name now displays a name that may belong to somebody else.**

⭐ **THE SHARP END IS THE EMPTY STRING.** ⭐ B2 sets the name to `''`. ⭐ A staff member with an empty name is invisible on the roster, and the corpus's own feature **462** frames the harm as *"**the staff roster cannot say who Marco is**"* — ⭐ **the empty string is that same sentence with the name missing entirely.**

⭐ **AND THE ORDERING FACT IS THE MOST IMPORTANT LINE IN THIS CONTRACT:** ⭐ **462 and 526 have not landed.** ⭐ **So the duplicate is not a hole in a rule — it is the only state the schema permits.** ⭐ **This slice must therefore be buildable *on its own*, without assuming 462's or 526's constraint exists**, ⭐ **and the implementer must say in the commit message which of 462/526 the chosen branch overlaps with.**

## Data model

**No new column. No new table, on the recommended branch.**

⭐ **Option (a) — refuse the rewrite once the row exists (recommended, smallest).**

```sql
-- The mechanism is a TRIGGER, not a CHECK.  A CHECK evaluates a row's own
-- values and cannot compare them against the row's previous value, so
-- "unchanged since insert" is not expressible as a CHECK.  Feature 413 owns
-- the trigger vocabulary this follows.
CREATE OR REPLACE FUNCTION le31_staff_name_immutable() RETURNS trigger AS $$
BEGIN
    IF NEW.name IS DISTINCT FROM OLD.name THEN
        RAISE EXCEPTION 'a staff member''s name is a fact: the name a person is called cannot be rewritten silently (LE31 charter §3.7 personal-data minimality)'
            USING ERRCODE = 'integrity_constraint_violation';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER staff_name_immutable
    BEFORE UPDATE ON app_user
    FOR EACH ROW EXECUTE FUNCTION le31_staff_name_immutable();
```

⭐ **Option (b) — record the rewrite.**

⭐ **A new append-only table**, mirroring feature **523**'s price-change record and feature **533**'s visit-composition change event:

```python
class AppUserNameChange(SQLModel, table=True):
    __tablename__ = "app_user_name_change"

    id: int | None = Field(default=None, primary_key=True)
    app_user_id: int = Field(foreign_key="app_user.id", index=True)
    old_name: str
    new_name: str
    by_user_id: int | None = Field(foreign_key="app_user.id")
    at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
```

⭐ **And a `CHECK (old_name <> new_name)`** — ⭐ **a "rename" that changes nothing is a noise row.**

⭐ **Option (b) costs more and buys what option (a) does not: the name a person was called by stays recoverable.** ⭐ **That is what lets a bill that says "Marco" still be traceable to the person who is now "Miguel" — and it is the only branch that satisfies the *second* outcome of the Goal.**

⭐ **THE IMPLEMENTER MUST PICK ONE AND RECORD IT** in the commit message and in this contract's *Open questions*.

## Implementation steps

1. **Read first** — `features/462-…` (the staff-name uniqueness), `features/526-…` and `features/527-…` (the spoken-name family's presence and spelling), `features/458-…` (the menu-item name), `features/539-…` (the server-change event — whose HANDOFF recorded this gap), `features/442-…` and `features/524-…` (the role), `features/463-…` (the PIN), `features/464-…` (deactivation), `features/413-…` (the trigger vocabulary), `features/404-…`, `features/446-…`.
2. **Decide the branch** — (a) refuse, or (b) record. ⭐ **Write the decision into this contract's *Open questions* and into the commit message.**
3. **Implement the guard** as a trigger (option (a)) or a trigger plus the change table (option (b)). ⭐ **There is no `AppUser` write path today** — ⭐ **the trigger guards every write regardless of who issues it, which is the point: there is no roster route to hang a service helper on, and the schema is the only place that sees every write.**
4. **⭐ ADD THE CREATE EXCEPTION, EXPLICITLY.** ⭐ **Inserting a staff member with any name — including a name another person once had — must remain possible.** ⭐ **The trigger is `BEFORE UPDATE` only; it must not fire on `INSERT`.** ⭐ **The implementer must state this rule, not just the trigger.**
5. **⭐ ADD THE NO-OP EXCEPTION, EXPLICITLY.** ⭐ **An `UPDATE` that touches no name must be accepted** — ⭐ **this slice guards one column, not the row.**
6. **⭐ ADD THE ROLE EXCEPTION, EXPLICITLY.** ⭐ **A role change must still be permitted** — ⭐ **524 owns that path, and this slice must not freeze `role` as a side effect.**
7. **Add the regression test** — the four assertions in *Scope*, ⭐ **including the 462 and 526 interactions, which must be attributed to those features and must be asserted only after they land** (see *Dependencies*).
8. **Add forward-pointer lines** — in `features/462-*.md` (the value's owner), in `features/539-*.md` (the pass that recorded the gap) and in `specs/le31-a-seated-visit-s-server-can-be-rewritten-after-the-party-is-seated-HANDOFF.md`. ⭐ **None of them may be rewritten; the pointers are appended.**
9. **Run the probe** `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py` against the fixed schema, and confirm B1 and B2 are now refused.
10. **Update `INDEX.md`** (both files) with the row.

## Telegram interaction

⭐ **None.** ⭐ **This slice adds no Telegram surface.** ⭐ The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`); ⭐ **the cook bot does not read `app_user.name` today — the 2026-12-14 probe confirmed 0 matches for `app_user`/`AppUser`/`.name` in `cook_bot.py` — and this slice does not change that.** ⭐ **If a future bot message begins to greet staff by name, this slice's rule is what makes that name trustworthy.**

## Dependencies

| feature | relationship | ordering |
|---|---|---|
| **462** (`app_user.name` uniqueness) | ⭐ **Owns the *value*.** 462's mechanism is a `UniqueConstraint`; its *Out of scope* disclaims every other change to `AppUser`. | ⭐ **May land in the same PR; must not be merged.** ⭐ **462 HAS NOT LANDED** (`PRAGMA index_list(app_user)` is `[]`), so ⭐ **this slice must be buildable and testable on its own** — ⭐ **and the implementer must state whether 462's constraint, once it lands, makes any part of this slice redundant.** |
| **526** (the spoken-name family's presence) | ⭐ **Owns the *presence* rule for the label family.** | ⭐ **Read, not changed.** ⭐ **If 526's rule is generalised to `app_user.name`, this slice must not contradict it — and the empty-string case in B2 is exactly the overlap.** |
| **527** (the spoken-name family's spelling) | Owns the spelling rule. | Read, not changed. |
| **458** (`menu_item.name`) | Owns the dish's name. | Read, not changed. ⭐ **Same family, different entity — the corpus's boundary discipline depends on them not being merged.** |
| **539** (`visit.server_id` change event) | ⭐ **The pass whose HANDOFF recorded this gap verbatim** (*"recorded here, not taken"*). | Read, not changed. ⭐ **The pointer is appended, not the file rewritten.** |
| **442** (the role enum's membership) | Owns the enum constraint. | Read, not changed. ⭐ **The probe observed `role='wizard'` accepted — that is 442's finding.** |
| **524** (the role-change event) | Owns the role rewrite. | Read, not changed. ⭐ **This slice must not widen into it.** |
| **463** (`app_user.pin_hash`) | Owns the credential. | Read, not changed. |
| **464** (`app_user` deactivation / deletion) | Owns the lifecycle. | Read, not changed. |
| **413** (the trigger mechanism) | Owns the mechanism vocabulary. | ⭐ **Read before choosing the mechanism.** |
| **404** (the first `CHECK`) / **446** (the migration path) | Own the constraint and evolution families. | ⭐ **Read so the implementer does not weaken a `CHECK` to fit; 446 is needed only if a column is added (option (b) needs none).** |

## Open questions

1. **⭐ WHICH BRANCH — refuse or record?** ⭐ **The implementer picks one and records it.** ⭐ **The deciding consideration, stated plainly: option (a) is smaller and cheaper; option (b) is the only branch under which a bill that says "Marco" is still traceable to the person who is now "Miguel".** ⭐ **Given that LE31's schema names people by string in every human-facing surface, option (b) is the stronger fit for the Goal's second outcome — but the implementer owns that call and must state it.**
2. **⭐ IS A PERSON EVER LEGITIMATELY RENAMED?** ⭐ **A staff member may change their name, be married, or prefer to be called something else.** ⭐ **Option (a) forbids the rename outright; option (b) permits it and records it.** ⭐ **The corpus owns no "rename a staff member" feature, and this slice must decide whether it is creating one or refusing one** — ⭐ **and must say which in the commit message.**
3. **⭐ DOES THE REWRITE NEED AN AUTHORIZATION BOUNDARY?** ⭐ **Today there is no auth on any route and no role on `Table`; on `app_user` there is a `role`, but it is a *staff* role, not an *administrator* role.** ⭐ **So option (b)'s `by_user_id` would record *who renamed whom*, but nothing would decide *whether they may*.** ⭐ **Recorded so the next pass does not assume an authorization model exists.**
4. **⭐ DOES 462 MAKE ANY OF THIS REDUNDANT?** ⭐ **462 has not landed.** ⭐ **If 462's `UniqueConstraint` lands first and its scope is extended to cover updates, then a *duplicate* becomes impossible — ⭐ **but an *empty* name and a *silent rename to a new unique name* would still be possible.** ⭐ **The implementer must state, after reading 462, exactly which of B1/B2 survives 462 and which does not.**
5. **⭐ SHOULD THIS SLICE BE MERGED WITH 594 (the table label)?** ⭐ **No.** ⭐ **They are the same *shape* on two different entities, and the corpus's one-owner-per-column discipline depends on them staying separate** — ⭐ **the two slices may share a mechanism, but they are two contracts.**
6. **⚠️ POSTGRES WAS NOT EXERCISED.** ⭐ **The probe ran on SQLite (LE31's dev database per charter §3.1).** ⭐ **The defect is engine-independent — `app_user` carries zero `CHECK` occurrences and no index on `name` — but the implementer must run the trigger against Postgres before shipping.**

## Why this matters

⭐ **The staff roster is the only place LE31 names a person, and the name is the only handle the kitchen has.** ⭐ LE31's schema stores the *id* everywhere it can, and the *string* everywhere a human reads it. ⭐ **That asymmetry is deliberate and good — but it means the string must be trustworthy, because it is the only thing that crosses from the database into the room.**

⭐ **And the specific harm is that the roster stops being able to answer "who was this?"** ⭐ The 2026-12-14 probe shows the two reachable states in one run: ⭐ **two people called Sofia, and then a person with no name at all.** ⭐ **Neither is a crash. Both are the roster quietly losing the ability to say which person is which — which is the exact sentence feature 462 already wrote down.**

⭐ **A reviewer who thinks this is low-value should read the two `PRAGMA` outputs before deciding.** ⭐ **There is no UNIQUE index on `app_user.name` today, and no `CHECK` anywhere in the schema.** ⭐ **So this is not a hole in a rule — it is the state the database is currently in, and it will be the state it is in on the day the roster is first written by something.**

## Evidence

**Proved by EXECUTION on 2026-12-14 by the parent** (not taken on the subagent's account). The re-runnable probe is `/opt/data/le31-daily-2026-12-14-scripts/parent_reverify.py`, section `PICK B`, run against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**.

⭐ **The numbers quoted in this contract are reproduced from that run.** ⭐ **The daily report at `/opt/data/le31-daily-research-2026-12-14.md` carries the same output verbatim in its *Three feature picks* section.**

**Corroboration from LE31's own corpus, quoted verbatim:**

- `specs/le31-a-seated-visit-s-server-can-be-rewritten-after-the-party-is-seated-HANDOFF.md:143`: *"**`app_user.name`** — rewritable, and features **526**, **527** and **458** own the *spoken-name* family (presence, spelling, uniqueness) on other entities. **The staff name's own mutability is a separate question, recorded here, not taken.**"*
- `features/470-…:248`: *"**`UPDATE app_user.role server->manager` was ACCEPTED**, and `UPDATE app_user.name` was ACCEPTED. The corpus sweep for `appuser.{0,30}role.{0,30}(update|change|mutable)` returns **0 hits** — **no feature owns the staff-role change event.** Recorded, not filed."*
- `features/462-…:83` (462's *Out of scope*): *"**Any change to `AppUser` other than the `name` constraint.** No new column, no new table, no change to `pin_hash`, `role` or `id`."*
- `features/462-…` (462's framing): *"**the staff roster cannot say who Marco is.**"*

⭐ **The ownership map** (all 70 columns of all 10 tables, screened against 625 feature contracts and 572 HANDOFFs, distinguishing a Title/Goal claim from a mere mention) is at `/opt/data/le31-daily-2026-12-14-scripts/OWNERSHIP_MAP_2026-12-14.md`. ⭐ **`app_user.name`: 19 files mention it, 0 claim it in a Title/Goal, and the two that own a rule about it — 462 (uniqueness) and 526 (presence) — own the *value*, not the *rewrite*.**

## Adjacent work (recorded, NOT picked)

- **`app_user.role`'s enum membership** — ⭐ **the probe observed `role='wizard'` (a value outside the `UserRole` enum) being accepted; feature 442 owns that rule. Not re-picked.**
- **`app_user.role`'s change event** — ⭐ **feature 524 owns it.**
- **`app_user`'s deactivation / deletion** — ⭐ **feature 464 owns it.**
- **`app_user.pin_hash`** — ⭐ **feature 463 owns it.**
- **`table_.label`'s rewrite** — ⭐ **feature 594 of the same pass.**
- **`menu_item.name`'s rewrite** — ⭐ **feature 458.**
- **`batch.notes`'s rewrite** — ⭐ **features 445/550.**
- **`stock_entry.batch_id` re-pointing** — ⭐ **proven ACCEPTED by the 2026-12-14 probe, but feature 470's Postgres trigger refuses ALL `UPDATE` on `stock_entry`, so it is already covered by a filed feature.** ⭐ **Not a clean gap; not taken.**
