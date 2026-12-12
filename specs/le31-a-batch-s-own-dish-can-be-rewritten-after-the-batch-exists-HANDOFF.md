# le31-a-batch-s-own-dish-can-be-rewritten-after-the-batch-exists — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/588-le31-a-batch-s-own-dish-can-be-rewritten-after-the-batch-exists.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `588`
- Slug: `le31-a-batch-s-own-dish-can-be-rewritten-after-the-batch-exists`
- Contract file: `features/588-le31-a-batch-s-own-dish-can-be-rewritten-after-the-batch-exists.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A batch's own dish can be rewritten after the batch exists — and it silently breaks a rule the corpus already filed.**

`batch.menu_item_id` is a plain writable foreign key. Feature **441** specifies the rule *"**`batch.menu_item_id == order_item.menu_item_id`**"*. Executed on 2026-12-12, that rule **no longer holds** after a bare `UPDATE`.

**Executed on 2026-12-12 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_c_recheck.py`):

```
C1 BEFORE   batch 1 -> menu_item_id = 1   (Lasagne)
            order line 1 -> menu_item_id = 1, qty 1, status 'new'
            ledger row: qty_delta -1, reason 'sale', ref_order_item_id 1
            batch_vs_line_same_dish: true

C2  === rewrite the batch's own dish ===
    UPDATE batch SET menu_item_id = 2 WHERE id = 1
        -> ACCEPTED

C3  AFTER    batch 1 -> menu_item_id = 2   (Salad)
            order line 1 -> menu_item_id = 1, qty 1, status 'new'   (UNCHANGED)
            ledger row: qty_delta -1, reason 'sale', ref_order_item_id 1  (UNCHANGED)
            batch_vs_line_same_dish: false

C4  feature 441's rule, read AFTER the rewrite:   holds_now: false
C6  UPDATE batch SET menu_item_id = NULL WHERE id = 1   -> REFUSED (NOT NULL)
C7  UPDATE batch SET menu_item_id = 777 WHERE id = 1   -> ACCEPTED  (a dish that does not exist)
C10 the table keeps only the LAST value; the earlier dish names are gone
```

⭐ **THE CONTROL IS THE POINT.** `C6` shows the `NOT NULL` constraint is the only thing holding, and `C7` shows a batch may name **a dish that does not exist** — ⭐ **but that is NOT this slice's defect: it is feature **427**'s gap** (SQLite never enables `PRAGMA foreign_keys`, so every declared FK is unenforced in dev while Postgres enforces it in prod). ⭐ **The control's purpose is to stop a reviewer blaming this rule for 427's gap, and to stop this slice re-implementing 427.**

⭐ **AND THE CORPUS'S OWN POINTER TO THIS RULE IS WRONG.** Three contracts record *"`batch.menu_item_id`'s mutability"* as owned:

| who | what it says, verbatim | what 539 actually owns |
|---|---|---|
| **582** (*Adjacent work*) | *"**`batch.menu_item_id`'s mutability** — feature **539**. ⭐ **Owned; not re-picked.**"* | ⭐ **nothing about this column** |
| **569** (*Out of scope*) | *"**`Batch.menu_item_id`'s mutability.** Feature **539**. **Not touched.**"* | ⭐ **nothing about this column** |
| **586** (*Adjacent work*) | *"⭐ **`Batch.menu_item_id`'s mutability** … ⭐ **THIS PASS'S PICK C** (feature 588). **Not picked here.**"* | ⭐ **it names this slice** |

⭐ **FEATURE 539 IS *"A seated visit's server can be rewritten, and the bill's closer stops being the person whose table it was"*.** Its *Scope* is **entirely a new `VisitServerChange` table** — *"One new table — `VisitServerChange` — recording `visit_id`, `from_server_id`, `to_server_id`, `by_user_id`, `at`"* — and a server-handover write rule. ⭐ **It mentions `menu_item_id` once, incidentally, in an order-line fixture.** ⭐ **THE CORPUS HAS BEEN RECORDING THIS RULE AS OWNED SINCE AT LEAST FEATURE 582, ON THE STRENGTH OF A NUMBER THAT POINTS AT THE WRONG CONTRACT.** ⭐ **The corpus's own rule applies: ⭐ **resolve an owning feature by SUBJECT, from the file's own Title — never by number.**

⭐ **AND THE MIRROR OF THIS DEFECT WAS ALREADY FILED.** Feature **537** (*"An order line's dish can be swapped after the line exists"*), verbatim:

> *"⭐ **AND THE REWRITE DEFEATS A FILED FEATURE'S OWN RULE.** Feature **441** … specifies the rule *"`batch.menu_item_id == order_item.menu_item_id`"* … That rule is enforced **at the write path, at the moment the ledger row is written** — so it was true when the row was written. **It is not true afterwards.** … the ledger is append-only by charter, so the wrong row can never be corrected: **feature 441's coherence check becomes a check of a value that has since moved.**"*

⭐ **THAT IS THE *MIRROR IMAGE* OF THIS DEFECT — the rewrite of the *order line's* dish. This slice is the rewrite of the *batch's* dish. Both make 441's rule false afterwards, and only one of the two was filed.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_c_recheck.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code writes a `Batch` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`), so the defect is **LATENT, not corrupting**. ⭐ **But the ledger's append-only rule (421) is what makes the consequence permanent, and the catalogue write paths are coming.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — **the `Batch.menu_item_id` column's guard.** ⭐ **Read-only for everything else: this slice changes no other model, no other column and no table name.**
- ⭐ **A new event table** (`BatchDishChange` or the implementer's chosen name) — **only if the implementer chooses the recorded-event mechanism**, which is the contract's recorded default and which **feature 537** already uses for the order-line end.
- ⭐ **A new module or an existing write-path module** for the batch write path.

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE ONE WRITE PATH, AND ITS SCOPE IS ONE COLUMN.**

⭐ **⭐ READ FEATURE 537 FIRST AND MATCH ITS MECHANISM.** The two ends of one coherence rule must look the same, or a reviewer will find two different answers to the same question.

## Endpoints and contracts added

⭐ **NONE.** The charter names no batch-write endpoint and this slice does not add one. ⭐ **The guard attaches to the write path that the batch-preparation slice introduces; if that path does not exist, the implementer must say so in *Implementation steps* rather than invent an endpoint.**

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message.

## Verification protocol (end-to-end acceptance path)

1. ⭐ **Build LE31's real schema** from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file — ⭐ **the parent's probe is the reference implementation and it is re-runnable:** `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_c_recheck.py`.
2. ⭐ **Seed**: one `menu_item` (id 1), one `batch` pointing at it, one `order_item` pointing at the same dish, and **one `stock_entry` with `ref_order_item_id` set** — ⭐ **the ledger row is what makes 441's rule observable; a batch with no ledger rows proves nothing.**
3. ⭐ **Assert the BASELINE first** (the parent measured these on 2026-12-12): `UPDATE batch SET menu_item_id = 2` → **ACCEPTED**, and 441's rule then reads **`holds_now: false`**. ⭐ **A regression test that never saw the baseline fail proves nothing.**
4. ⭐ **Assert the FIX**: a dish swap on a batch that has ledger rows is **refused (or recorded)**; and ⭐ **after the fix, feature 441's rule `batch.menu_item_id == order_item.menu_item_id` still holds for every ledger row.**
5. ⭐ **Assert the COHERENCE MECHANISM EXPLICITLY** — ⭐ **if the implementer chooses the recorded event, the test must show that 441's check can *see* the record. ⭐ **A recorded swap that 441's check cannot see leaves 441's rule false and the ledger incoherent, with only a paper trail — that is not a fix.****
6. ⭐ **Assert the NEGATIVE CONTROL**: a batch with **no** ledger rows may still have its dish corrected — ⭐ **the guard must not be over-broad.**
7. ⭐ **Run the test suite on SQLite and state the Postgres position.** ⭐ **Feature **427** owns the unenforced FK in dev and must be cited — ⭐ **the observed `menu_item_id = 777` acceptance is 427's gap, not this rule's.**

## Rollback / feature-removal path

⭐ **Fully reversible, and cheaply so:** drop the guard, drop the event table if one was added. ⭐ **No data is rewritten and no migration is destructive** — ⭐ **the guard is a rule, not a data transformation. ⭐ **Note the asymmetry: dropping the guard restores the defect, so the rollback is a *known-regression* rollback and must say so.**

## What remains safe if removed

- ⭐ **Everything else.** This slice adds a rule to **one column** on **one table**. ⭐ **Removing it leaves the batch, the ledger, the order lines and every derivation exactly as they are today** — ⭐ **which is today's state, and today's state is the state in which 441's rule is defeatable.**
- ⭐ **Feature 441's coherence rule** — untouched and correct without this slice; ⭐ **this slice makes it *stay* true and does not re-implement it.**
- ⭐ **Feature 537's order-line dish change event** — untouched; ⭐ **the two are siblings on one rule and neither depends on the other's landing.**
- ⭐ **Feature 550's six-column immutability slice** (`batch.qty_start`, `batch.notes`, `batch.photo_url`, `menu_item.photo_url`, `menu_item.is_prepared`, `order_item.course`) — ⭐ **disjoint columns; unaffected.**
- ⭐ **The ledger's append-only rule** — feature **421** — untouched and correct without this slice.

## Adjacent work (recorded, NOT picked)

- ⭐ **The corpus's wrong pointer** — features **582** and **569** record *"`batch.menu_item_id`'s mutability — feature 539. Owned; not re-picked."* ⭐ **Feature 539 owns the *visit's server*.** ⭐ **Recorded here so the next pass does not inherit the pointer and skip the rule.** ⭐ **This slice does not edit those contracts — their rows are their record.**
- ⭐ **`derived_tip.formula_version`'s membership constraint** — ⭐ **THIS PASS'S PICK C** (feature **589**). **Not picked here.**
- ⭐ **`menu_item.unit`'s mutability** — ⭐ **THIS PASS'S PICK A** (feature **587**). **Not picked here.** ⭐ **Same table family, different layer.**
- **The order line's dish change event** — feature **537**. ⭐ **Owned; the mirror of this slice; not re-picked.**
- **The ledger's coherence rule** — feature **441**. ⭐ **Owned; not re-picked.**
- **The ledger's append-only enforcement** — features **421** / **470**. ⭐ **Owned; not re-picked.**
- **The batch's shift attribution / expiry / preparation instant / metadata immutability / stored-vs-derived quantity** — features **569** / **582** / **568** / **550** / **471**. ⭐ **Owned; not re-picked.**
- **The unenforced foreign key in dev** — feature **427**. ⭐ **Cited, not re-picked.**

## Linear status

⭐ **THE LINEAR MCP WRITE ENDPOINT WAS PROBED BY THE PARENT ON 2026-12-12 AND IS BLOCKED.** ⭐ **No issue was created for this slice and no project attachment occurred.** ⭐ **The fallback JSON records the probe's live `requestId`** — ⭐ **do not copy a requestId from a prior pass; read it from `/opt/data/le31-brainstorm-2026-12-12.linear-fallback.json`.**
