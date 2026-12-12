# le31-the-unit-a-portion-is-sold-in-can-be-rewritten-after-the-portion-was-sold — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/587-le31-the-unit-a-portion-is-sold-in-can-be-rewritten-after-the-portion-was-sold.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `587`
- Slug: `le31-the-unit-a-portion-is-sold-in-can-be-rewritten-after-the-portion-was-sold`
- Contract file: `features/587-le31-the-unit-a-portion-is-sold-in-can-be-rewritten-after-the-portion-was-sold.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The unit a portion was sold in can be rewritten after the portion was sold — and the append-only ledger row that recorded the sale keeps the same number and means something else.**

`menu_item.unit` is a bare `str = "piece"`. The `StockEntry` ledger has **no `unit` column** and the `Batch` has **no `unit` column** — both verified by `PRAGMA table_info`. The unit lives at the far end of two joins, on a row that is freely writable, and the ledger row that depends on it **may never be corrected** (feature **421** owns the append-only rule).

**Executed on 2026-12-12 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_a_unit.py`):

```
A1 BEFORE   batch 1 -> menu_item 1 'Tiramisu' unit='portion'
            ledger row: qty_delta=-3 reason='sale'   => the row means "-3 portion"

A2  === rewrite the unit ===
    UPDATE menu_item SET unit = 'kg' WHERE id = 1
        -> ACCEPTED
A3  AFTER    batch 1 -> menu_item 1 'Tiramisu' unit='kg'
            ledger row: qty_delta=-3 reason='sale'   => the row means "-3 kg"

A4  the_ledger_row_is_the_same_row: true
    the_row_it_points_at_is_the_same_row: true
    => THE ROW DID NOT CHANGE. ITS MEANING DID.

A8  UPDATE menu_item SET unit = '' WHERE id = 1        -> ACCEPTED   => the row means "-3 "
A10 UPDATE menu_item SET unit = 'kilo-grammes (approx)' -> ACCEPTED   => "-3 kilo-grammes (approx)"
A7  UPDATE menu_item SET unit = NULL                    -> REFUSED   (NOT NULL — the only guard that holds)
```

⭐ **THE CONTROL IS THE POINT.** The `NOT NULL` constraint is the *whole* of LE31's protection today, and it protects against a **null** unit — not against the **wrong** unit, and not against a string that is not a unit at all. ⭐ **A `qty_delta` of `-3` looks perfectly right in every query; only the join to `MenuItem.unit` reveals that it now means kilograms.** ⭐ **And a stock report that reads `SUM(qty_delta)` will print a perfectly plausible number for a dish that was never weighed.**

⭐ **THE CHAIN, AND WHERE IT BREAKS:**

```
MenuItem.unit          <- the only place a unit is stored
    +-- Batch.menu_item_id -> Batch has NO unit column      (PRAGMA-verified)
            +-- StockEntry.batch_id -> StockEntry has NO unit column  (PRAGMA-verified)
```

**Two joins, and the denominator lives at the far end of both.**

⭐ **THE CORPUS ALREADY KNEW THE SHAPE AND STILL FILLED IT WITH A THIRD-PARTY REFERENCE:**

| who | what it says, verbatim |
|---|---|
| **427** | *"**1. `Batch` has no `unit` column.** … **The unit lives only on `MenuItem`** (`unit: str = "piece"`), so a batch inherits its unit indirectly through `menu_item_id`."* and *"**3. Two `MenuItem` rows named 'Tiramisu' can carry different units…**"* — ⭐ **but 427 is a `defer`, vocabulary-only third-party reference: *"no code is adopted"*, *"the demand is INFERRED, not reported"*.** |
| **392** | owns the **`MenuItem.unit` *vocabulary*** — *"the values are a **closed vocabulary** to be chosen by the owner, not free text"* — ⭐ **a documentation slice. It states the unit is a closed vocabulary; it does not make the database hold that.** |
| **523** | owns **`menu_item.unit_price`'s change history**; its *Open questions* 6 records *"**What about the `MenuItem.unit` and `category`?** They are mutable in the same way the price is. **Recorded, not picked**"* — ⭐ **a recorded default that points at an existing guard is not a new slice, so this slice does not take it.** |
| **550** | owns `menu_item.photo_url` and `menu_item.is_prepared` — ⭐ **its *Scope* names its six columns explicitly and `menu_item.unit` is NOT among them.** |

⭐ **THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY** over the whole corpus: the sweep for `menu_item`/`MenuItem` together with `unit` and a mutation term returns **4 files**, and each is a neighbour's mention of a *different* column or a *different* concept — **427** (the vocabulary gap, `defer`), **585** (the catalogue *price's* sign, quoting 523), **372** (a note that `menu_item.cost_per_unit` does not exist), **476** (the shipped UI's `addToOrder`). ⭐ **No feature's Title or Goal claims `menu_item.unit`'s mutability.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_a_unit.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code writes a `MenuItem` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`), so the defect is **LATENT, not corrupting**. ⭐ **But the catalogue write paths are coming, and the ledger's append-only rule (421) is what makes the consequence permanent the moment they land.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — **the `MenuItem.unit` column's declaration and its guard.** ⭐ **Read-only for everything else: this slice changes no other model, no other column and no table name.**
- ⭐ **A new event table** (`MenuItemUnitChange` or the implementer's chosen name) — **only if the implementer chooses the recorded-event mechanism**, which is the contract's recorded default.
- ⭐ **A new module or an existing write-path module** for the catalogue write path — ⭐ **the corpus's rule applies: ⭐ **the implementer must name the file, and a new file is fine.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE ONE WRITE PATH, AND ITS SCOPE IS ONE COLUMN.**

## Endpoints and contracts added

⭐ **NONE.** The charter names no catalogue-write endpoint and this slice does not add one. ⭐ **The write path the guard attaches to is the one that feature **415** / the catalogue slice introduces; if that path does not exist, the implementer must say so in *Implementation steps* rather than invent an endpoint.**

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message.

## Verification protocol (end-to-end acceptance path)

1. ⭐ **Build LE31's real schema** from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file — ⭐ **the parent's probe is the reference implementation and it is re-runnable:** `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_a_unit.py`.
2. ⭐ **Seed**: one `menu_item` with `unit='portion'`, one `batch` pointing at it, one `stock_entry` with `qty_delta=-3, reason='sale'`. ⭐ **The ledger row is what makes this slice's defect observable — a batch with no ledger rows proves nothing.**
3. ⭐ **Assert the BASELINE first** (the parent measured these on 2026-12-12): `UPDATE menu_item SET unit='kg'` → **ACCEPTED**; `unit=''` → **ACCEPTED**; `unit=NULL` → **REFUSED**. ⭐ **A regression test that never saw the baseline fail proves nothing.**
4. ⭐ **Assert the FIX**: a unit outside the declared set is **refused**; `unit=''` is **refused**; a unit inside the set is **accepted**; `NULL` is **still refused**.
5. ⭐ **Assert the ledger row's meaning is unchanged**: after any permitted write, the ledger row's `qty_delta` and `reason` are **unchanged**, and the unit it resolves to is **the same unit it resolved to before**.
6. ⭐ **Assert the NEGATIVE CONTROL**: a `menu_item` with **no** ledger rows may still have its unit corrected — ⭐ **the guard must not be over-broad.**
7. ⭐ **Assert the SECOND half separately**: the closed-vocabulary check and the immutability rule are **two different mechanisms** — ⭐ **the test must show that a rewrite from one *legal* unit to another (e.g. `piece` → `kg`) is refused or recorded, which a vocabulary check alone would NOT catch.**
8. ⭐ **Run the test suite on SQLite and state the Postgres position.** ⭐ **Feature **411** established that a dev/prod divergence here means *"the bug ships green and fails in production"*.** ⭐ **If Postgres was not exercised, say so plainly — do not claim it was.**

## Rollback / feature-removal path

⭐ **Fully reversible, and cheaply so:** drop the `CHECK` (or the guard), drop the event table if one was added. ⭐ **No data is rewritten and no migration is destructive** — ⭐ **the guard is a rule, not a data transformation. ⭐ **Note the asymmetry: dropping the guard restores the defect, so the rollback is a *known-regression* rollback and must say so.**

## What remains safe if removed

- ⭐ **Everything else.** This slice adds a rule to **one column** on **one table**. ⭐ **Removing it leaves the catalogue, the batch, the ledger and every derivation exactly as they are today** — ⭐ **which is today's state, and today's state is the state in which the defect exists.** ⭐ **No other slice depends on this one; the corpus's *Adjacent work* records the neighbours as independent.**
- ⭐ **The ledger's append-only rule** — feature **421** — is untouched and remains correct without this slice.
- ⭐ **The `Batch` ↔ `MenuItem` dish rule** — this pass's Pick B (feature **588**) — is a **different column on a different table** and is unaffected either way. ⭐ **The two must not be merged.**

## Adjacent work (recorded, NOT picked)

- ⭐ **`menu_item.category`'s mutability** — recorded by feature **523** (*"They are mutable in the same way the price is"*), with the canonical value owned by **431** and the read-time normalisation owned by **434**. ⭐ **A separate column and a separate slice; recorded here, not picked.**
- ⭐ **`batch.menu_item_id`'s mutability** — ⭐ **THIS PASS'S PICK B** (feature **588**). **Not picked here.**
- ⭐ **`derived_tip.formula_version`'s membership constraint** — ⭐ **THIS PASS'S PICK C** (feature **589**). **Not picked here.**
- **The `StockEntry` ledger's missing `unit` column** — recorded in the contract's *Open questions* 3 with a recorded default of **NO**. ⭐ **Recorded, not picked.**
- **The stock *valuation* question** — feature **372** records it. ⭐ **Recorded, not picked.**
- **Feature 392 / 427 / 421 / 442 / 550 / 523** — all owned or recorded; not re-picked.

## Linear status

⭐ **THE LINEAR MCP WRITE ENDPOINT WAS PROBED BY THE PARENT ON 2026-12-12 AND IS BLOCKED.** ⭐ **No issue was created for this slice and no project attachment occurred.** ⭐ **The fallback JSON records the probe's live `requestId`** — ⭐ **do not copy a requestId from a prior pass; read it from `/opt/data/le31-brainstorm-2026-12-12.linear-fallback.json`.**
