# le31-the-dish-s-category-can-be-rewritten-after-the-dish-is-on-the-menu — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/591-le31-the-dish-s-category-can-be-rewritten-after-the-dish-is-on-the-menu.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `591`
- Slug: `le31-the-dish-s-category-can-be-rewritten-after-the-dish-is-on-the-menu`
- Contract file: `features/591-le31-the-dish-s-category-can-be-rewritten-after-the-dish-is-on-the-menu.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The dish's category — the grouping the kitchen and the reports read — is freely rewritable, and the corpus named this slice twice and never wrote it.**

`menu_item.category` is a bare `str` with no `CHECK`. Executed on 2026-12-13, the database accepted `'main course'` (a dish re-grouped from `'dessert'`), `''`, and a 300-character category — and the schema carries **zero `CHECK` constraints on `menu_item`**.

**Executed on 2026-12-13 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_two_three.py`, section `P3`):

```
=== P3: menu_item.category ===
  seeded menu_item id=1 name='Tiramisu' category='dessert' unit_price=6.50
  D1  category BEFORE              = 'dessert'
  D1  UPDATE menu_item SET category='main course' -> ACCEPTED ; category AFTER = 'main course'
  D2  UPDATE menu_item SET category=''             -> ACCEPTED ; category AFTER = ''
  D3  UPDATE menu_item SET category='x'*300        -> ACCEPTED ; len = 300
  D4  DDL: CREATE TABLE menu_item (
         id INTEGER NOT NULL,
         name VARCHAR NOT NULL,
         category VARCHAR NOT NULL,
         unit_price NUMERIC(10, 2) NOT NULL,
         unit VARCHAR NOT NULL,
         is_prepared BOOLEAN NOT NULL,
         photo_url VARCHAR,
         PRIMARY KEY (id)
       )
  D5  CHECK constraints on menu_item              = 0
```

⭐ **THE CORPUS NAMED THIS SLICE TWICE, BY NAME, AND NEVER WROTE IT.** ⭐ **Feature **523**, *Open questions* 6, verbatim:**

> *"**What about the `MenuItem.unit` and `category`?** They are mutable in the same way the price is. **Recorded, not picked** — the same guard should cover them, and **the implementer should say whether it does**, rather than the price being special-cased alone."*

⭐ **And feature **587** (the 2026-12-12 pass, which took `MenuItem.unit`), *Adjacent work (recorded, NOT picked)*, verbatim:**

> *"⭐ **`menu_item.category`'s mutability** — feature **523** recorded it (*"They are mutable in the same way the price is"*), and feature **431** owns the category's **canonical stored value** while feature **434** owns the *read-time* normalisation. ⭐ **The mutability of `category` is a separate column and a separate slice; recorded here, not picked.**"*

⭐ **THE CORPUS'S OWN WORDS SAY EXACTLY WHAT THIS SLICE IS, AND NAME IT A SEPARATE SLICE TWICE.** ⭐ **And the queue rule applies: *"a carry-over is worth MORE than a fresh find — it is already ownership-verified, so it needs a PROOF and a contract, not a search."*** ⭐ **This slice had the proof by 2026-12-13; it needed the contract.**

⭐ **AND IT IS NOT FEATURE 431.** ⭐ **Feature 431's recommended constraint is `CHECK (category = lower(trim(category)))` — ⭐ **that says the value is in canonical form; it says nothing about *when* it may change.** ⭐ **A dish moved from `'dessert'` to `'main course'` satisfies 431's constraint perfectly.** ⭐ **431 owns the *value*; this slice owns the *move*.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_two_three.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code writes a `MenuItem` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`), so the defect is **LATENT, not corrupting**. ⭐ **But feature **431**'s canonicalisation and its constraint are coming, and feature **523**'s catalogue price write path is coming — ⭐ **the moment either lands, this column has a writer whose rule it can break.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — **the `MenuItem.category` column's declaration and its guard.** ⭐ **Read-only for everything else: this slice changes no other model, no other column and no table name.**
- ⭐ **A service helper for the guard** — ⭐ **there is no `MenuItem` write path today; the guard lands as a helper the future menu-write route will call.** ⭐ **This slice must NOT create that route.**
- ⭐ **The new change-event table** (option (b) only) — ⭐ **a new `SQLModel` table mirroring feature **523**'s price-change record.**
- ⭐ **The menu OCR flow's write site** — ⭐ **feature **431** owns the canonicalisation helper and the write path; this slice attaches its guard to it, and if 431 has not landed the implementer must say so rather than duplicate it.** ⭐ **The OCR flow's *initial* write must still be permitted — see the verification protocol.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE MODEL AND THE ONE WRITE PATH, AND ITS SCOPE IS ONE COLUMN.**

## Endpoints and contracts added

⭐ **NONE.** The charter names no menu-write endpoint and this slice does not add one. ⭐ **The guard attaches to feature **431**'s write path and to the OCR flow's write site.**

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message. ⭐ **The menu screen's grouping (`index.html`'s `renderMenu()` reads `m.category` and groups by it) is not changed — ⭐ **the grouping it renders becomes stable, which is the point.**

## Verification protocol (end-to-end acceptance path)

1. ⭐ **Build LE31's real schema** from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file — ⭐ **the parent's probe is the reference implementation and it is re-runnable:** `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_two_three.py`.
2. ⭐ **Seed**: one `menu_item` (`name='Tiramisu'`, `category='dessert'`, `unit_price=6.50`), one `app_user`, one `table_`, one `visit`, and one `order_item` naming that dish.
3. ⭐ **Assert the BASELINE first** (the parent measured these on 2026-12-13): `category = 'main course'` → **ACCEPTED**; `category = ''` → **ACCEPTED**; a 300-character category → **ACCEPTED**; `CHECK` constraints on `menu_item` → **0**. ⭐ **A regression test that never saw the baseline fail proves nothing.**
4. ⭐ **Assert the FIX**: a category write on a dish that **has been sold** is **refused** (or produces an event, per the branch the implementer records); a category write on a dish with **no** sale is **accepted**; a write of `category = ''` is **refused** (⭐ **after feature **431** lands — see below**).
5. ⭐ **Assert the OCR EXCEPTION explicitly** — ⭐ **the menu photo flow's *initial* write and the human's *pre-sale correction* must both still be ACCEPTED.** ⭐ **This is the check that catches a guard so broad that the OCR flow can never correct a dish — ⭐ **it is the failure mode this slice would create if it were implemented carelessly.**
6. ⭐ **Assert the NEGATIVE CONTROL**: a category write on a dish with **no** sale must still be **accepted** — ⭐ **same check as step 5, stated separately so a failure is unambiguous.**
7. ⭐ **Assert the RECOVERABILITY** (option (b) only): ⭐ **after a recorded category change, the old category must be readable from the change record.** ⭐ **This is the property that makes option (b) worth its extra table.**
8. ⭐ **Run the test suite on SQLite and state the Postgres position.** ⭐ **Feature **427** owns SQLite's unenforced foreign keys — cite it; do not re-implement it.**
9. ⭐ **Re-run the parent's probe against the fixed schema** and confirm the sold-dish write is REFUSED and the unsold-dish write is ACCEPTED.

## Rollback / feature-removal path

⭐ **Fully reversible, and cheaply so:** drop the guard (or the event table). ⭐ **No data is rewritten and no migration is destructive** — ⭐ **the guard is a rule, not a data transformation. ⭐ **Note the asymmetry: dropping the guard restores the defect, so the rollback is a *known-regression* rollback and must say so.**

## What remains safe if removed

- ⭐ **Everything else.** This slice adds a rule to **one column** on **one table**. ⭐ **Removing it leaves the menu, the batch, the order line and every money derivation exactly as they are today** — ⭐ **which is today's state, and today's state is the state in which a dish can be re-grouped with no record.**
- ⭐ **Feature 431's canonicalisation** — untouched and correct without this slice; ⭐ **this slice makes the *move* recordable, and does not change what the value is.**
- ⭐ **Feature 434's read-time normalisation** — untouched.
- ⭐ **Feature 523's price-change record** — untouched; ⭐ **the sibling on the neighbouring column.**
- ⭐ **Feature 587's `MenuItem.unit` mutability** — untouched; ⭐ **the sibling slice on the neighbouring column, filed the previous day.**

## Adjacent work (recorded, NOT picked)

- ⭐ **`menu_item.unit`'s mutability** — feature **587**, filed 2026-12-12, `build`. ⭐ **The neighbouring column on the same row; owned; not re-picked.**
- ⭐ **The category's canonical form and its vocabulary** — feature **431**, filed, `build**.
- ⭐ **The category's read-time normalisation** — feature **434**, filed, `build**.
- ⭐ **The category hierarchy / nesting** — feature **386**, recorded and not picked there. ⭐ **Recorded here and not decided.**
- ⭐ **`menu_item.unit_price`'s change history** — feature **523**, filed, `build**. ⭐ **The raiser of this queue item; owned; not re-picked.**
- ⭐ **`menu_item.name`** — feature **458**, filed, `build**.
- ⭐ **`menu_item.photo_url` / `menu_item.is_prepared`** — feature **550** and feature **398**, filed, `build**.
- ⭐ **The catalogue's delete / retire path** — feature **522**, filed, `build**.
- ⭐ **The tax question** (flat 10%? per-category? per-item?) — charter §3.3 Open Question 3; features **408 / 409**, filed. ⭐ **An owner decision, recorded here and not decided.**
- ⭐ **Menu ordering, menu publishing, the QR menu** — 431's own *Out of scope*. ⭐ **Recorded here and not decided.**
- ⭐ **The category's empty-string refusal** — feature **431**, Open question 4. ⭐ **A recorded default, not an open question; this slice agrees with it.**

## Linear status

⭐ **THE LINEAR MCP WRITE ENDPOINT WAS PROBED BY THE PARENT ON 2026-12-13 AND IS BLOCKED.** ⭐ **No issue was created for this slice and no project attachment occurred.** ⭐ **The fallback JSON records the probe's live `requestId`** — ⭐ **do not copy a requestId from a prior pass; read it from `/opt/data/le31-brainstorm-2026-12-13.linear-fallback.json`.**
