# le31-a-visit-can-be-deleted-while-its-lines-and-its-money-still-point-at-it — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/579-le31-a-visit-can-be-deleted-while-its-lines-and-its-money-still-point-at-it-first-party-visit-has-no-delete-guard-and-deleting-it-orphans-the-lines-the-bill-and-the-tip-v1-visit-delete-guard.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `579`
- Slug: `le31-a-visit-can-be-deleted-while-its-lines-and-its-money-still-point-at-it`
- Contract file: `features/579-le31-a-visit-can-be-deleted-while-its-lines-and-its-money-still-point-at-it-first-party-visit-has-no-delete-guard-and-deleting-it-orphans-the-lines-the-bill-and-the-tip-v1-visit-delete-guard.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A visit can be deleted while its order lines, its bill and its tip still point at it — and the money still adds up.**

`visit` has **no delete guard at all**. The schema has zero `CHECK` constraints across all ten tables, exactly one `UNIQUE`, and zero triggers. ⭐ **And every one of LE31's ten foreign keys declares `on_delete = NO ACTION`** — the deferred default.

⭐ **THE PARENT'S EXECUTION FOUND THE DEFECT HAS TWO SIDES, AND THE CORPUS'S 2026-12-02 PROBE ONLY SAW ONE. THIS IS THE MOST IMPORTANT THING IN THIS HANDOFF.**

**Executed on 2026-12-06 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on throwaway SQLite files; the re-runnable probe is `/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK B"; each probe ran on its **own fresh database** so no probe could contaminate another):

```
BEFORE order_item: [(1, 1), (2, 2)]
BEFORE bill      : [(1, 1, 6)]

=== B1. PRAGMA foreign_keys = OFF  (the shipped dev default) ===
    pragma: (0,)
  DELETE FROM visit WHERE id = 1   (a visit that HAS a line and a bill)
      -> ACCEPTED (rowcount=1)
    orphaned order_item rows: [(1, 1)]
    orphaned bill rows      : [(1, 1, 6)]
    derived_tip rows        : [(1, 1)]
    => the money record AND the tip now hang off a visit that no longer exists.

=== B2. PRAGMA foreign_keys = ON  (what Postgres does) ===
    pragma: (1,)
  DELETE FROM visit WHERE id = 1   (a visit that HAS a line and a bill)
      -> REJECTED -> IntegrityError: FOREIGN KEY constraint failed
    => ON the pragma, the FK's NO ACTION finally objects.
    => OFF in dev, so the guard must ALSO live at the write path (feature 464's lesson).

=== B3. PRAGMA foreign_keys = ON — the corrected reading (a CHILDLESS visit) ===
  DELETE FROM visit WHERE id = 2   (no lines, no bill)
      -> REJECTED -> IntegrityError: FOREIGN KEY constraint failed
    => CORRECTED READING: NO ACTION refuses ANY parent delete, childless or not.
    => so the schema-level clause is STRICTER than the business rule, and the write
       path is where "a visit with nothing attached may still be deleted" lives.

=== B4. CONTROL — the schema DOES bite on duplication ===
  INSERT a SECOND bill for visit_id=1
      -> REJECTED -> IntegrityError: UNIQUE constraint failed: bill.visit_id
    => the schema is not uniformly loose; there IS enforcement, and it is exactly this.
```

⭐ **THE CONSEQUENCE FOR THE IMPLEMENTER: THE SCHEMA CLAUSE ALONE IS NOT THE FIX.** Feature **427** records that SQLite **never** enables `PRAGMA foreign_keys` on this project's dev connection — ⭐ **so the schema-level clause protects Postgres in production and does nothing in development.** ⭐ **The write-path guard is the half that actually protects the dev database, and the implementer must ship BOTH.** ⭐ **This is feature **464**'s lesson for `app_user`, generalised, and feature **522**'s lesson for `menu_item`.

⭐ **AND B3 CORRECTS THE PARENT'S OWN FIRST READING.** The parent's initial control deleted a *childless* visit and recorded ACCEPTED; re-run against a visit **with** children, the same statement is **REJECTED**. ⭐ **The corrected reading is the one in this contract, and the corrected result is the one the implementer gets.** ⭐ **It matters for the rule's shape: `NO ACTION` refuses *every* parent delete, so the schema clause is stricter than the business rule, and the write path is where *"a visit with nothing attached may still be deleted"* must live.**

⭐ **THE CORPUS RECORDED THIS FOUR FEATURES AND FOUR HANDOFFS AND PICKED IT ZERO TIMES — this slice is the one the chain was pointing at:**

| who | what it says, verbatim |
|---|---|
| **564** | *"4. **What happens to a line whose visit was deleted out from under it?** ⭐ **Recorded default: not decided here.** Executed on 2026-12-02: `DELETE FROM visit WHERE id = 1` was **ACCEPTED** (SQLite's foreign keys are off by default — feature **427**'s subject), leaving `order_item` rows pointing at nothing. … **but no feature owns the *visit's* delete guard**, and **this slice does not open it.** … ⭐ **The implementer must not widen this slice into the delete path.**"* |
| **566** | *"\| `visit`'s delete guard \| ⭐ **recorded, not taken** — feature **564**'s *Open questions* 4 records it and declines it. \|"* |
| **573** | *"\| `visit`'s delete guard \| ⭐ **recorded, not taken** — feature **564**'s *Open questions* 4 records it and declines it. \|"* |
| **4 HANDOFFs** | *"**`visit`'s delete guard** — ⭐ **no feature owns it.**"* |

⭐ **AND THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY** over all **1,173** corpus files: the delete-guard concept appears in **30 files** and **0 features** match it in a Title or Goal. ⭐ **The concept is owned *per table*, and three tables are covered — `menu_item` (522), `stock_entry` (470), `app_user` (464) — and `visit` is not one of them.** ⭐ **There is no generic all-tables ON DELETE policy feature anywhere in the corpus.**

⭐ **AND THE `visit` IS THE STRONGEST OF THE FOUR TABLES.** A deleted `menu_item` orphans its batches and lines; a deleted `app_user` orphans the ledger's actor; ⭐ **a deleted `visit` orphans the customer's order lines AND the money record AND the tip. The visit is the parent of the money.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-verify-2026-12-06/proof_fixed.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code deletes a `visit` today**, so the defect is **LATENT, not corrupting**. ⭐ **But the write path is coming: feature 415's close route and feature 454's walk-out path both act on visits — and a close path that might have wanted to delete a visit is exactly the path that must instead close it.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions and the table conventions.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

⭐ **Read `features/522-le31-a-menu-item-can-be-deleted-while-its-batches-and-its-order-lines-still-point-at-it-…md` AND `features/464-le31-app-user-cannot-be-deactivated-…md` BEFORE implementing.** ⭐ **They are the corpus's TWO prior instances of this exact pattern — the catalogue's delete guard and the staff deactivation — and between them they hold the answer to both halves of this slice: 522 is the schema clause and 464 is the write-path guard.** ⭐ **Read `features/427-…` for the pragma asymmetry (⭐ **it is the reason the write-path half exists**), `features/446-…` for the `create_all()` limitation, `features/564-…` for the sentence that recorded this gap, `features/470-…` for the ledger's delete guard, and `features/438-…` for the *"retire, don't delete"* precedent on the catalogue.**

## Files the slice touches

- **`backend/app/models.py`** — the two **child** foreign keys that point at `visit`: `OrderItem.visit_id` and `Bill.visit_id`. ⭐ **The guard is expressed on the EDGE, so the change lands on the children, not on `class Visit`.**
- **OR a new trigger module** — ⭐ **if the implementer needs a `BEFORE DELETE` trigger to express *"a visit with children may not be deleted"* while still permitting a childless visit to be deleted (⭐ **the schema-level clause cannot express that distinction — see B3 — so a trigger or the write path is required**). Read feature 413 first for where the project puts its trigger DDL.**
- **The write path** — ⭐ **every code path that can delete a visit must refuse when the visit carries lines or a bill.** ⭐ **Read feature 464 for the precedent and follow its shape rather than inventing a second convention.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that a visit that carries lines or money is never deleted.

**⚠️ Do NOT touch `visit.opened_at`.** Feature **566** owns it — filed 2026-12-04.

**⚠️ Do NOT touch `visit.closed_at`.** Feature **573** owns it — filed 2026-12-05, the same row.

**⚠️ Do NOT touch `visit.table_id`, `visit.server_id`, `visit.party_size`, `visit.adults` or `visit.children`.** Features **538**, **539**, **533**, **423**, **563** own those.

**⚠️ Do NOT touch `order_item.visit_id`'s mutability.** Feature **564** owns that column. ⭐ **564 recorded this gap; 564 owns the *column*, this slice owns the *deletion*.**

**⚠️ Do NOT touch `bill.visit_id`'s mutability.** Feature **576** owns that column. ⭐ **576 owns the column, this slice owns the deletion.**

**⚠️ Do NOT add a tombstone / soft-delete column on `visit`.** ⭐ **The recorded default is a refusal.** Features **438** and **522** own the catalogue's retire and availability shapes; ⭐ **a new tombstone on `visit` would be a third shape and would need its own feature.**

**⚠️ Do NOT guard the deletion of an `order_item` in this slice.** ⭐ **It is also unowned, and it is deliberately left for a future pass** (see *Adjacent work*).

**⚠️ Do NOT consolidate the three existing delete guards (522, 470, 464) into a corpus-wide policy.** ⭐ **Each was filed as its own feature with its own evidence. This slice records the pattern's third instance; consolidation is a future pass's job.**

**⚠️ Do NOT change `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.** ⭐ **And the cook bot must never grow a command that deletes a visit — a deletion is an owner action, not a kitchen action.**

**NOT touched:** `index.html` (feature **08**'s scope), every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule, a write-path guard and a test.

**The refusal is part of the contract even though there is no route:** the refusal message must name **what** is still attached (how many lines, whether a bill exists) — ⭐ **the difference between a guard an owner can act on and a guard they route around.**

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched.

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK B". **Before the fix it prints `B1 … ACCEPTED`, `orphaned order_item rows: [(1, 1)]` and `orphaned bill rows: [(1, 1, 6)]`.** After the fix, the same probe must show the delete **REFUSED** and the message naming what was attached.

**The negative control is load-bearing.** A test that asserts *"a visit with a bill cannot be deleted"* **must fail** when the rule is removed — remove the rule and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. **`DELETE FROM visit` for a visit with **no** `order_item` and **no** `bill` → ACCEPTED.** ⭐ **THIS IS THE ASSERTION THAT MATTERS.** ⭐ **This is the legitimate path, and the schema-level clause alone would FAIL it** (B3: `NO ACTION` refuses every parent delete). ⭐ **This test must exist, explicitly.**
2. **`DELETE FROM visit` for a visit **with** an `order_item` → REFUSED**, and the message names the line.
3. **`DELETE FROM visit` for a visit **with** a `bill` → REFUSED**, and the message names the bill. ⭐ **This is the money case — the strongest one.**
4. **⭐ THE SAME delete refused with `PRAGMA foreign_keys` OFF.** ⭐ **THIS IS THE ASSERTION THAT PROVES THE WRITE-PATH GUARD EXISTS.** ⭐ **A test suite that runs with the pragma ON would pass on the schema clause alone and would prove nothing about the write path.**
5. **The tip case:** a visit with a `bill` that has a `derived_tip` → REFUSED. ⭐ **The tip is the third orphan and must be covered.**
6. **The control:** a second `Bill` for the same `visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`). ⭐ **This proves the schema does bite on exactly one constraint, so the missing guard is a genuine gap.**
7. **The constraint census**, read back from the created database: **10 tables, 0 `CHECK`, 1 `UNIQUE`, and — after this slice — ≥1 `TRIGGER` *or* the declared `ondelete` clauses.**

**Postgres.** ⭐ **The parent did NOT exercise Postgres** (`psycopg` is not importable in `/opt/data/le31-verify-2026-11-11/.venv`). ⭐ **The implementer MUST run the guard against Postgres before shipping and MUST say so in the PR description** — every Postgres claim in the contract is proved from the DDL rendering and the dialect's documented behaviour, not a live round trip.

## Rollback / feature-removal path

- **Revert the `ondelete` clauses** (or drop the trigger) and remove the write-path guard.
- **Remove the one charter sentence.**
- **Remove the test.**
- ⭐ **The rollback is clean because the slice is subtractive: it adds a rule and changes no data.** ⭐ **No visit written while the rule was live becomes invalid, because the rule never rejected a legal write.**

## What remains safe if removed

- **Every other column of `visit`** is untouched and stays writable.
- **The visit close route** (feature 415) and the walk-out path (feature 454) keep working; they are *not* blocked by this slice.
- **The catalogue's delete guard** (522), the staff deactivation (464) and the ledger's delete guard (470) are on other tables and unaffected.
- ⭐ **The only thing lost is the *guarantee* that a visit carrying lines or money cannot be removed. Nothing else changes.**

## Adjacent work (recorded, NOT picked)

- **Deleting an `order_item`** — ⭐ **also unowned, and deliberately not taken by this slice.** A line has no children of its own, so the shape is materially weaker than a visit's. ⭐ **Recorded here so the next pass does not re-probe it.**
- **A tombstone / soft-delete on `visit`** — ⭐ **not taken by this slice.** Features **438** and **522** own the catalogue's equivalents.
- **A corpus-wide ON DELETE policy** — ⭐ **not taken by this slice.** Features **522**, **470**, **464** own the three existing guards.
- **`visit.opened_at`'s mutability** — feature **566**, filed 2026-12-04. **Owned; not re-picked.**
- **`visit.closed_at`'s mutability** — feature **573**, filed 2026-12-05. **Owned; not re-picked.**
- **`visit.table_id`'s mutability** — feature **538**, filed. **Owned; not re-picked.**
- **`visit.server_id`'s mutability** — feature **539**, filed. **Owned; not re-picked.**
- **`visit.party_size` / `adults` / `children`** — features **533**, **423**, **563**. **Owned; not re-picked.**
- **`order_item.visit_id`'s mutability** — feature **564**, filed. **Owned; not re-picked.**
- **`bill.visit_id`'s mutability** — feature **576**, filed. **Owned; not re-picked.**
- **The `menu_item` delete guard** — feature **522**, filed. **Owned; not re-picked.**
- **The `app_user` delete guard / staff deactivation** — feature **464**, filed. **Owned; not re-picked.**
- **The `stock_entry` delete guard / the append-only ledger** — feature **470**, filed. **Owned; not re-picked.**
- **The visit close route** — feature **415**, filed.
- **The walk-out (a visit closed with lines and no bill)** — feature **454**, filed. ⭐ **This rule must land before it is written.**
