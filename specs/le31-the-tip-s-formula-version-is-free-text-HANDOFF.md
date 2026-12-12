# le31-the-tip-s-formula-version-is-free-text — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/589-le31-the-tip-s-formula-version-is-free-text.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `589`
- Slug: `le31-the-tip-s-formula-version-is-free-text`
- Contract file: `features/589-le31-the-tip-s-formula-version-is-free-text.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The column that records *which formula produced this tip* accepts a string that names no formula.**

`derived_tip.formula_version` is a bare `str = "v1"` with no `CHECK`. Executed on 2026-12-12, the database accepted `'v99-EXPERIMENTAL'`, `''`, `'v42-typo'` and a 300-character string — and then held **four** distinct version strings, of which **one** names a formula LE31 implements.

**Executed on 2026-12-12 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_three.py`, section `B`):

```
B1  INSERT a SECOND derived_tip row for bill 1 (a bill that already has one)
        -> REFUSED   (UNIQUE constraint failed: derived_tip.bill_id)   <-- the NEGATIVE CONTROL
B3  INSERT (bill_id=2, amount=1.00, formula_version='v99-EXPERIMENTAL')  -> ACCEPTED
B4  INSERT (bill_id=3, amount=1.00, formula_version='')                   -> ACCEPTED
B5  UPDATE derived_tip SET formula_version='v42-typo' WHERE bill_id=1     -> ACCEPTED
B7  the distinct version strings now stored:  ["", "v1", "v42-typo", "v99-EXPERIMENTAL"]
B8  INSERT (bill_id=4, amount=1.00, formula_version=NULL)                 -> REFUSED (NOT NULL)
B9  INSERT (bill_id=5, amount=1.00, formula_version='x' x 300)            -> ACCEPTED
```

⭐ **THE CONTROL IS THE POINT.** `B1` shows the primary key doing its job — the tip row is one row per bill. ⭐ **That is an argument about *adding* a row; it says nothing about the *content* of the row.** `B8` shows `NOT NULL` is the only other guard. ⭐ **So the ONLY things standing between LE31 and an arbitrary version string are a uniqueness constraint and a null check — and neither of them knows what a formula version is.**

⭐ **AND THE VERSION COLUMN IS NOT OPTIONAL METADATA — IT IS THE ONLY SURVIVOR OF A FORMULA CHANGE.** The charter's P0 row 47 says the tip is **derived** as `total_paid − subtotal_items − subtotal_tax`. ⭐ **When that formula changes, this column is the only thing that says which computation produced a stored number** — and a set of arbitrary strings cannot answer that question. ⭐ **The corpus already made this argument about the neighbouring column, in feature **457**: *"**a name that does not refer to anything checkable.**"*

⭐ **THE CORPUS NAMED THIS SLICE TWICE AND NEVER WROTE IT.** Feature **586**, verbatim:

> *"⭐ **`DerivedTip.formula_version`'s membership constraint** — the version string is a free-text `VARCHAR` with a known set. ⭐ **THIS PASS'S PICK B** (feature 587). **Not picked here.**"*

⭐ **NEITHER `features/587-*` NOR `features/588-*` WAS EVER WRITTEN.** The 2026-12-10 pass named 587/588 and then wrote **589/590** instead. ⭐ **This pass therefore writes **589**, because 586's own text reserves the number for this rule and no file ever took it.**

⭐ **THE CORPUS'S OWN POINTER IS AMBIGUOUS, AND THE AMBIGUITY IS THE FINDING.** Feature **442**'s *Open questions* 4, verbatim:

> *"**Should `DerivedTip.formula_version` be constrained too?** It is a free-text `VARCHAR` with a known set (`'v1'`), and the parent confirmed **no** constraint exists on it. **It is not an enum column** — it is a version string, and **the set of future versions is open**. **Recorded; not in scope.** Feature **420** … and feature **415** … are the features that own it."*

⭐ **TWO THINGS FOLLOW, AND THIS SLICE MUST HANDLE BOTH:**

1. **"The set of future versions is open."** ⭐ **That is why 442 correctly declined to add an enum-style `CHECK`, and it is why a hand-written `CHECK (formula_version IN ('v1'))` is WRONG here: the day a v2 formula exists, it refuses the very write the corpus needs.** ⭐ **The constraint must be GENERATED from a declaration the owner edits — exactly 442's own argument: *"because the constraint is GENERATED from the enum, feature 421's forthcoming reversal member cannot break it. A hand-written `CHECK` would have created a conflict between this feature and 421 within the same week."***
2. **"Feature 420 and feature 415 are the features that own it."** ⭐ **Neither owns it.** **420** owns what `total_paid` *means* (tendered vs received); **415** owns the bill-close write path and *writes* `"v1"`. ⭐ **Neither is about which strings the column may hold.** ⭐ **A pointer that names two features, neither of which owns the rule, names nothing.**

⭐ **AND THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY** over the whole corpus: the sweep for `formula_version` together with a membership term returns **6 features** — **457** (the *amount* vs its formula), **535** (the *mutability* and the change event), **577** (the *bill membership*), **576** (the *bill's* visit membership), **442** (the five *enum* columns), **586** (named this slice and did not write it). ⭐ **No feature's Title or Goal claims the membership constraint.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_three.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code writes a `DerivedTip` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`), so the defect is **LATENT, not corrupting**. ⭐ **But feature **415**'s bill-close write path is coming, and it writes `formula_version="v1"` — ⭐ **the moment it lands, the guard has a real writer to protect.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — **the `DerivedTip.formula_version` column's declaration and its guard.** ⭐ **Read-only for everything else: this slice changes no other model, no other column and no table name.**
- ⭐ **The named-constant module for the formula version** — ⭐ **feature **457** already requires *"the implementer must define it in code as the single named constant the derivation uses"*, and this slice must USE that declaration, **not create a second one**.**
- ⭐ **The bill-close write path** — ⭐ **feature **415** owns it; this slice attaches its guard to it, and if 415 has not landed the implementer must say so rather than duplicate the route.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE ONE WRITE PATH, AND ITS SCOPE IS ONE COLUMN.**

## Endpoints and contracts added

⭐ **NONE.** The charter names no tip-write endpoint and this slice does not add one. ⭐ **The guard attaches to feature **415**'s bill-close write path.**

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message.

## Verification protocol (end-to-end acceptance path)

1. ⭐ **Build LE31's real schema** from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file — ⭐ **the parent's probe is the reference implementation and it is re-runnable:** `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_three.py`.
2. ⭐ **Seed**: one `bill` (and the `visit` and `app_user` it needs), and one `derived_tip` row with `formula_version='v1'`.
3. ⭐ **Assert the BASELINE first** (the parent measured these on 2026-12-12): `'v99-EXPERIMENTAL'` → **ACCEPTED**; `''` → **ACCEPTED**; a 300-character string → **ACCEPTED**; `NULL` → **REFUSED**. ⭐ **A regression test that never saw the baseline fail proves nothing.**
4. ⭐ **Assert the FIX**: a version outside the declared set is **refused**; **`''` is refused**; a version inside the set is **accepted**; `NULL` is **still refused**.
5. ⭐ **Assert the NEGATIVE CONTROL**: a **second** `derived_tip` row for a bill that already has one is **still refused** by the primary key, and the new constraint **must not change that**. ⭐ **This is the check that catches a constraint added with the wrong primary key.**
6. ⭐ **Assert the GENERATED form, not a hand-written one**: ⭐ **the test must show that adding a version to the declaration and writing it is accepted — a hand-written `CHECK (formula_version IN ('v1'))` FAILS this test the moment a v2 exists.** ⭐ **This is the check that catches the "open set" trap feature 442 recorded.**
7. ⭐ **Run the test suite on SQLite and state the Postgres position.** ⭐ **Feature **427** owns SQLite's unenforced foreign keys — cite it; do not re-implement it.**

## Rollback / feature-removal path

⭐ **Fully reversible, and cheaply so:** drop the `CHECK` (or the guard). ⭐ **No data is rewritten and no migration is destructive** — ⭐ **the guard is a rule, not a data transformation. ⭐ **Note the asymmetry: dropping the guard restores the defect, so the rollback is a *known-regression* rollback and must say so.**

## What remains safe if removed

- ⭐ **Everything else.** This slice adds a rule to **one column** on **one table**. ⭐ **Removing it leaves the tip, the bill, the visit and every money derivation exactly as they are today** — ⭐ **which is today's state, and today's state is the state in which a tip row may claim a formula that does not exist.**
- ⭐ **Feature 457's tip derivation** — untouched and correct without this slice; ⭐ **this slice makes the version *checkable*, and does not change what the tip is.**
- ⭐ **Feature 535's version change event** — untouched; ⭐ **the sibling on this column.**
- ⭐ **Feature 577's bill-membership immutability** — untouched.
- ⭐ **Feature 415's bill-close write path** — untouched; ⭐ **it writes `formula_version="v1"`, which this slice's constraint accepts.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The tip's *amount* vs its formula** — feature **457**, filed. ⭐ **Owned; not re-picked.**
- ⭐ **The tip's *version*'s mutability and its change event** — feature **535**, filed. ⭐ **Owned; not re-picked.** ⭐ **The sibling on this column.**
- ⭐ **The tip's *bill membership*'s mutability** — feature **577**, filed. ⭐ **Owned; not re-picked.**
- ⭐ **The `bill` → `derived_tip` edge's completeness** — feature **586**, filed. ⭐ **Owned; not re-picked.** ⭐ **This slice answers the question 586's *Adjacent work* raised by name.**
- ⭐ **The five enum columns' membership constraints** — feature **442**, filed. ⭐ **Owned; not re-picked.** ⭐ **This slice follows its mechanism and answers its *Open questions* 4.**
- ⭐ **`menu_item.unit`'s mutability** — ⭐ **THIS PASS'S PICK A** (feature **587**). **Not picked here.**
- ⭐ **`batch.menu_item_id`'s mutability** — ⭐ **THIS PASS'S PICK B** (feature **588**). **Not picked here.**
- **The tip's correction path (a supersession marker)** — recorded by feature **457** and deliberately not picked there. ⭐ **Not re-picked.**
- **A `DerivedTip` event table** — feature **535** owns the version-change event table. ⭐ **A second event mechanism for the same row is not authorised here.**

## Linear status

⭐ **THE LINEAR MCP WRITE ENDPOINT WAS PROBED BY THE PARENT ON 2026-12-12 AND IS BLOCKED.** ⭐ **No issue was created for this slice and no project attachment occurred.** ⭐ **The fallback JSON records the probe's live `requestId`** — ⭐ **do not copy a requestId from a prior pass; read it from `/opt/data/le31-brainstorm-2026-12-12.linear-fallback.json`.**
