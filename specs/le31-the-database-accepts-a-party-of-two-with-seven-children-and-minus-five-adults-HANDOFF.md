# le31-the-database-accepts-a-party-of-two-with-seven-children-and-minus-five-adults — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/563-le31-the-database-accepts-a-party-of-two-with-seven-children-and-minus-five-adults-the-schemas-own-party-triple-is-not-constrained.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `563`
- Slug: `le31-the-database-accepts-a-party-of-two-with-seven-children-and-minus-five-adults`
- Contract file: `features/563-le31-the-database-accepts-a-party-of-two-with-seven-children-and-minus-five-adults-the-schemas-own-party-triple-is-not-constrained.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; project `le31 Research` (P-HMM-1).**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The database accepts a party of two with seven children, a party of two with nine adults, and a party of two with minus five children. Nothing in the schema says the three numbers must agree.**

`visit` carries three columns describing one party — `party_size`, `adults`, `children` — and the obvious relation between them is `party_size == adults + children`. The schema does not say it, the database does not enforce it, and **the constraint census read back from the created database reads 0 `CHECK` constraints across all ten tables.**

**Executed on 2026-12-02** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file). All seven mutations **ACCEPTED**, rowcount=1 each:

```
consistent             -> (2, 3, 1)
adults exceed size     -> (2, 9, 0)     nine adults at a two-top
children exceed size   -> (2, 0, 7)     seven children at a two-top
size exceeds a+c       -> (2, 1, 0)
children NEGATIVE      -> (2, 2, -5)    a negative count of people
adults NEGATIVE        -> (2, -1, 0)
all three zero         -> (2, 0, 0)     no people at all
```

**⭐ BOTH CLAUSES ARE REQUIRED. THE EQUALITY RULE ALONE IS NOT ENOUGH.**

| clause | what it forbids | why the other clause alone is not enough |
|---|---|---|
| `adults + children = party_size` | a party whose size and composition disagree | ⭐ **does NOT forbid `adults=4, children=-2, party_size=2`** — which sums correctly and describes **four adults** at a table for **two** |
| `adults >= 0 AND children >= 0` | a negative count of people | ⭐ **does NOT forbid `party_size=2, adults=2, children=7`** — two adults and seven children at a table for two |

**⭐ THE CORPUS NAMED BOTH HALVES AND DECLINED TO PICK EITHER.** Feature **423**'s *Open questions* 2, verbatim:

> *"**Should the database also enforce it (`CHECK (adults + children = party_size)` on `visit`)?** **Recorded default: no — not in this feature.** The parent proved the database accepts `party_size=99, adults=1, children=0`, so a router-only rule leaves the *other* write paths unprotected … **If the owner wants the constraint, that is a separate, separately-gated feature** — and it should land **after** 404, because LE31's storage layer does not enforce CHECK constraints today."*

And feature **423**'s *Open questions* 1, verbatim:

> *"**a negative `children` is the only way to construct a contradictory triple that passes an equality rule** … **A negative count is not a count.**"*

**⭐ THE SCREEN ALREADY PRINTS ALL THREE SIDE BY SIDE** — `index.html:491` (the floor card) and `index.html:545` (the visit header). **The guest at the table can see that `2 (2A · 7C)` does not add up.** ⭐ **The shipped screen's own version of this rule is feature 565, filed by this same pass — a different layer, a different owner, the same rule.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**: `SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with one table, one server, one menu item and one visit. The **full constraint census read back from the created database**: **10 tables, 0 `CHECK` constraints, 1 `UNIQUE` constraint — `bill.visit_id`** (the same census feature 470 recorded).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-02-scripts/probe3.py` (the C-A section).**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). **INFERRED for priority** — the router is the only writer today, and the router's rule (423) holds. **The defect is LATENT, not corrupting.** ⭐ **But 423's own text says why it will not stay latent: a router-only rule *"leaves the other write paths unprotected"*, and LE31's write paths are about to multiply — 430 (the insertion helper), 379 (the transition writer), 421 (the ledger write path). None of them is `seat_party`.**

**The finding shapes present:** omission (no rule where one is needed), the **seventh shape** (a covered concept — 423's router rule — with an uncovered **instance**, the schema's own copy), the **"written rule and a mechanism that cannot carry it"** shape (feature 91), the **two-numbers-that-must-agree** family (here, three), and **upstream-of-filed-work** (404 must land first or with this slice).

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/423-le31-party-composition-…md` BEFORE implementing** — it is the neighbour that owns the *router* rule, and its *Open questions* 1 and 2 are the source of both halves of this constraint. **And read `features/404-le31-sqlite-tables-not-strict-…md`** — it is the corpus's authority on CHECK constraints and on where LE31's storage layer does and does not enforce them. **And read `features/533-le31-a-seated-visit-s-party-size-can-be-rewritten-…md`** — it owns `party_size`'s mutability, which this slice's constraint interacts with.

## Files the slice touches

- **`backend/app/models.py`** — `class Visit` only: add the two `CheckConstraint`s via `__table_args__`. ⭐ **No column changes, no new column, no new table, no type change, no nullability change.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that the party's composition is stored as one fact.
- **`features/423-…md`** — a **note** (a comment, not a change to its scope) recording that the database now enforces the same rule the router enforces.

**⚠️ Do NOT enable `PRAGMA foreign_keys` in this slice.** That is feature **427**, and it is a different mechanism.

**⚠️ Do NOT change `backend/app/routers/tables.py`.** Feature **423** owns the router rule; it is correct; this slice adds the layer underneath it.

**NOT touched:** `index.html` (feature **08**'s scope; a thirteen-way collision zone — features 465/466/467/474/475/476/484/487/489/509/511/516, and **feature 565, filed by this same pass**), `backend/app/bot/cook_bot.py`, every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses. **⚠️ Do not add a writer to produce it** — feature **423** owns the seating route, and 423 must land first or in the same PR.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched — a party's composition is a fact about the visit, not a cook-side command.

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-brainstorm-2026-12-02-scripts/probe3.py` (the C-A section). **Before the fix it prints `children NEGATIVE -> rowcount=1 err=None visit=(2, 2, -5)` and `children exceed size -> rowcount=1 err=None visit=(2, 0, 7)`.** After the fix, the same probe must show those two **REFUSED**.

**The negative control is load-bearing.** A test that asserts *"a contradictory party triple is rejected by the database"* **must fail** when the constraints are removed — comment them out and watch the test go red. **A test that passes both with and without the constraint proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path** — materialise one body string and use it for both, or the control proves nothing.

The assertions, in order:

1. `UPDATE visit SET adults=2, children=-5` → **REJECTED** (non-negativity).
2. `UPDATE visit SET adults=9, children=0` → **REJECTED** (equality).
3. `UPDATE visit SET adults=0, children=7` → **REJECTED** (equality).
4. `UPDATE visit SET adults=3, children=1` (with `party_size=4`) → **ACCEPTED** (the well-formed case).
5. ⭐ **`UPDATE visit SET adults=4, children=-2` with `party_size=2`** → **REJECTED** ⭐ **— this is the case that PASSES the equality rule alone and is the whole reason both clauses are required.** ⭐ **This assertion must be present; it is the slice's reason for existing.**
6. A `visit` inserted with `party_size=2, adults=2, children=0` → **ACCEPTED**.
7. ⭐ **The constraint census read back from the created database** now shows the constraint(s) present on `visit` — **1 if one combined constraint was chosen, 2 if two were.** ⭐ **This read-back is the acceptance evidence**: a constraint that is declared but not created is not a constraint.
8. **No file outside the scope list changed**: `git diff --stat` shows `backend/app/models.py`, the tests and `PROJECT_CHARTER.md` only.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venvs on this VPS (sqlmodel 0.0.48 / SQLAlchemy 2.1.8). **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip. Do not report the Postgres behaviour as tested.**

**⚠️ The comparison must be a PLAIN ARITHMETIC COMPARISON** — `adults + children = party_size`. **Do not** use a `strftime`/`typeof` expression: that is SQLite-only and therefore a dev/prod divergence (feature **453**'s subject).

**⭐ THE NULL-SEMANTICS TRAP IS THE IMPLEMENTER'S TRAP.** A `CHECK` that evaluates to `UNKNOWN` **passes** in SQL's three-valued logic (feature **91**'s shape). `adults` and `children` are `NOT NULL` in the shipped schema, so the rule holds today — **but the implementer must state in the commit message that the rule depends on both columns remaining `NOT NULL`, and must name the feature that would change their nullability if one is proposed.**

**⭐ THE INTERACTION WITH 533 MUST BE RECORDED.** This constraint fires on **UPDATE** as well as INSERT. So **a `party_size` rewrite that breaks the triple is refused** — a *new* interaction that does not exist today. **The implementer must say in the commit message whether that interaction is intended.** Feature 533 owns `party_size`'s mutability; this slice does not widen into it.

## Rollback / feature-removal path

1. Remove the constraints from `class Visit`.
2. Remove the tests.
3. Remove the charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. **The one caveat: a row that violates the rule cannot exist while it is in place, so dropping it cannot lose data** — but dropping it re-opens the defect, and any row written in the meantime may violate it.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **Feature 423's router rule keeps working** — it will again be able to accept a contradictory party from any writer that bypasses the router.
- **Features 414 (capacity), 466 (the form's bounds), 486 (the screen's capacity guard), 533 (`party_size`'s mutability) keep working** — a different rule, a different surface, a different column.
- **Features 06 and 29 keep working** — the KPI formulas do not change; only the input's possible values narrow.
- **Feature 563's sibling `order_item` rule (564) is unaffected** — a different table, a different edge.
- **Feature 565's shipped-screen rule is unaffected** — a different layer.

## Adjacent work (recorded, NOT picked)

- **`order_item.visit_id`'s mutability** — filed by this same pass as **feature 564**. A different table, a different edge.
- **The shipped seat form's party arithmetic** — filed by this same pass as **feature 565**. A different layer (the browser, not the database).
- **The `visit`'s delete guard** — ⭐ **no feature owns it.** Executed on 2026-12-02: `DELETE FROM visit WHERE id = 1` was **ACCEPTED**, leaving `order_item` rows pointing at nothing (SQLite's foreign keys are off by default — feature **427**'s subject). Feature **522** owns the *catalogue's* delete guard for `menu_item`, **not** the visit's. **Recorded in the contract's *Open questions* 4. It is NOT taken by this slice.**
- **Whether `party_size` should be *derived* from `adults + children`** — feature **423**'s *Open questions* 3. **This slice does not reopen 423's question**; it adds the database layer under whichever answer wins.
- **Whether an empty party (`party_size = 0`) is legitimate** — feature **423**'s *Open questions* 6. **Not taken.** ⭐ **This slice deliberately does NOT add a `party_size >= 1` clause**, because that would decide 423's open question by side effect.
- **A repair path for already-stored contradictory triples** — the contract's *Open questions* 3 requires the implementer to **CHECK and REPORT the count**, and **forbids rewriting a row to make the count zero.** **Not taken.**
