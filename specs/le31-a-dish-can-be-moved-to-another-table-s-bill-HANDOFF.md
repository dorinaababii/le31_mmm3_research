# le31-a-dish-can-be-moved-to-another-table-s-bill — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/564-le31-a-dish-can-be-moved-to-another-table-s-bill-the-order-line-s-own-visit-is-a-rewritable-column-with-no-owner.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `564`
- Slug: `le31-a-dish-can-be-moved-to-another-table-s-bill`
- Contract file: `features/564-le31-a-dish-can-be-moved-to-another-table-s-bill-the-order-line-s-own-visit-is-a-rewritable-column-with-no-owner.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; project `le31 Research` (P-HMM-1).**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A dish ordered on table T1 can be re-pointed at table T2's visit — and the kitchen is never told.**

`order_item.visit_id` is the edge that says **whose table this dish was ordered on**. It is a plain writable column with no constraint, and **no feature in the corpus owns it.**

**Executed on 2026-12-02** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with two visits on two tables and two order lines, one per visit):

```
  Before: order_item 1 -> visit 1 (table T1), order_item 2 -> visit 2 (table T2)

  UPDATE order_item SET visit_id = 2 WHERE id = 1
    -> rowcount=1  err=None          ACCEPTED

  order_item 1 now points at visit 2
  visit 1's lines: 0     visit 2's lines: 2
  the line keeps its own unit_price (14)  -> the money moved with it
  the line keeps its status: new
```

**⭐ THE LINE KEEPS ITS OWN `unit_price`, because the line's price is a SNAPSHOT** (feature **444**: *"the line's price is a snapshot"*; feature **537** re-affirms it). **So the money moves with the line — and it is the right money for the wrong table.** **And the line's `status` is untouched, so a line that was `new` stays `new`: ⭐ no Telegram message was sent, and the dish is on two tables' worth of paper and in neither kitchen's queue.**

**⭐ THE CORPUS'S OWN LIST PROVES THE GAP.** Feature **537**'s *Out of scope* is a careful enumeration of every `order_item` column and every neighbouring feature — `qty` (456/531), the price (444/523), the status log (379/452), the ledger coherence rule (441), `ref_order_item_id` (426), `MenuItem.name`/`category`/`unit` (431/458) — **and it never names `visit_id`.** Feature **430** mentions `order_item.visit_id` **8** times, but only as the **parent** of the line it is timing. Feature **435** mentions it **7** times, but only as the **filter** that selects a bill's lines. ⭐ **22 uses across the corpus, 0 owners.** **Every mention is a use; none is an ownership.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**: `SQLModel.metadata.create_all` on a throwaway SQLite file, seeded with two tables, two servers, two visits and two order lines. The mutation was **ACCEPTED** and the resulting rows were read back.

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-02-scripts/probe3.py` (the C-B section).**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). **INFERRED for priority** — **no code writes `order_item` today** (there is no orders router), so the defect is **LATENT, not corrupting**. ⭐ **But the write paths are about to multiply**: feature **430** creates the insertion-time helper for a future orders router, feature **379** creates the transition writer, feature **421** creates the ledger's write path. **None of them is a router that would know this edge was supposed to be permanent.**

**The finding shapes present:** the **missing inverse edge** shape (c) — written by the ORM, read by every "which table is this on?" query, and **no constraint edge connecting the two**; **omission** (shape b); ⭐ **feature 91's fifth shape — *a written rule and a mechanism that cannot carry it*** — because the rule (*"a dish belongs to the table it was ordered on"*) is carried by **nothing at all**; and **upstream-of-filed-work** (435 reads this edge).

**⭐ WHY THIS IS A `CHECK` AND NOT AN EVENT TABLE — this is the decision that separates it from its neighbours.** Features 537 / 538 / 539 own **events**, because a change to a line's dish, a visit's table or a visit's server is a **legitimate event** worth recording. ⭐ **A line's `visit_id` is different: re-pointing it is a MISTAKE, not a legitimate event.** The premise is that there is **never an "after"** — so there is nothing to record, and the right mechanism is a rule that makes the change **impossible**.

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the actor convention and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/537-le31-an-order-line-s-dish-can-be-swapped-…md` BEFORE implementing** — it is the corpus's authority on the order-line's own columns, on the *snapshot* rule for `unit_price`, and on the event-table shape this slice deliberately does **not** use. **And read `features/413-le31-database-triggers-…md`** — it is the corpus's authority on database triggers, **and it is the mechanism authority if this slice chooses a trigger**. **And read `features/435-le31-bill-records-no-which-lines-it-charged-…md`** — it is the reader of this edge.

## Files the slice touches

- **`backend/app/models.py`** — `class OrderItem` only: the `__table_args__` entry, **if the implementer chooses a `CHECK`**. ⭐ **The mechanism is the implementer's choice and it is recorded in the contract's *Data model*.**
- **OR a new trigger module** — ⭐ **if the implementer chooses a trigger. Read feature 413 first for where the project puts its trigger DDL; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that an order line belongs to the visit it was ordered on, for its whole life.

**⚠️ Do NOT touch `class Visit` in this slice.** ⭐ **Feature 563, filed by this same pass, adds the party-triple constraint on `visit`.** Two slices, two tables, two rules — **they must not be merged**, and neither depends on the other.

**⚠️ Do NOT change `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**

**NOT touched:** `index.html` (feature **08**'s scope; a thirteen-way collision zone — features 465/466/467/474/475/476/484/487/489/509/511/516, and **feature 565, filed by this same pass**), every other model class, `class Visit`, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **This is deliberate and is worth stating: a line that moved visits would NOT produce a Telegram message today, because the ticket is fired by the line's *status transition*, not by its visit.** **The absence of a message is precisely why the defect is silent.**

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-brainstorm-2026-12-02-scripts/probe3.py` (the C-B section). **Before the fix it prints `UPDATE order_item SET visit_id = 2 WHERE id = 1 -> rowcount=1 err=None` and `visit 1's lines: 0   visit 2's lines: 2`.** After the fix, the same probe must show the re-pointing **REFUSED** and both lines still on their own visits.

**The negative control is load-bearing.** A test that asserts *"a line cannot be re-pointed at another visit"* **must fail** when the rule is removed — comment out the trigger (or the guard) and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. `UPDATE order_item SET visit_id = <other visit> WHERE id = 1` → **REJECTED**.
2. An `order_item` inserted with a valid `visit_id` → **ACCEPTED**.
3. ⭐ **An `UPDATE` that does NOT change `visit_id`** — e.g. `UPDATE order_item SET qty = 3 WHERE id = 1` → **ACCEPTED**. ⭐ **This assertion is essential: a trigger that fires on every `UPDATE` instead of on `UPDATE OF visit_id` would reject ordinary changes to `qty` and `status` and break features 531 and 379.**
4. ⭐ **An `UPDATE` that changes `status`** (e.g. `new` → `preparing`) → **ACCEPTED** — feature **379**'s transition writer must keep working.
5. An `order_item` whose `visit_id` points at a **non-existent** visit → **REFUSED by the foreign key** (and the rule is **vacuously true** for such a row).
6. ⭐ **The rule read back** from the created database (a constraint in `__table_args__`, or a trigger in `sqlite_master`) → **present**.
7. **No file outside the scope list changed**: `git diff --stat` shows the mechanism file, the tests and `PROJECT_CHARTER.md` only.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venvs on this VPS (sqlmodel 0.0.48 / SQLAlchemy 2.1.8). **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip. Do not report the Postgres behaviour as tested.**

**⭐ THE MECHANISM IS DIALECT-SENSITIVE AND THE CONTRACT NAMES IT.** `OLD.` is **Postgres-specific** and is **not available inside a SQLite `CHECK` constraint** (SQLite forbids subqueries and non-deterministic references there). **The contract fixes the RULE and leaves the MECHANISM to the implementer, who must record the choice.** ⭐ **If the implementer chooses a trigger, `RAISE(ABORT, ...)` is SQLite syntax and Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body — write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⭐ THE NULL-SEMANTICS TRAP.** `visit_id` is a **required, `NOT NULL`** column, so the rule is never vacuously true through a NULL. ⭐ **The implementer must record in the commit message that the rule depends on `visit_id` remaining `NOT NULL`** — if a future feature makes it nullable, a `CHECK` evaluating to `UNKNOWN` **passes** (feature **91**'s shape) and the rule would silently stop firing.

## Rollback / feature-removal path

1. Remove the rule (the constraint or the trigger).
2. Remove the tests.
3. Remove the charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. **The one caveat: a line that has been re-pointed cannot exist while the rule is in place, so dropping it cannot lose data** — but dropping it re-opens the defect, and any line written in the meantime may have moved.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **Feature 537's dish-change event keeps working** — a dish may still be corrected on a `new` line, and that correction is still recorded.
- **Features 456 / 531 keep working** — the quantity's sign, size and timing are unaffected.
- **Features 444 / 523 keep working** — the line's price remains a snapshot.
- **Features 379 / 452 keep working** — the status transition log is unaffected, and a line may still be fired, readied and served.
- **Feature 435 keeps working** — a bill's line membership is still computed from `order_item.visit_id`; it will again be able to move a line between bills.
- **Feature 441 keeps working** — the ledger coherence rule reads `order_item.menu_item_id`, a different column.
- **Features 502 and 459 keep working** — a cancelled line is still not a billable line, and cancelling is still the answer to "the line is on the wrong visit".
- **Feature 563's party triple is unaffected** — a different table.

## Adjacent work (recorded, NOT picked)

- **`visit`'s delete guard** — ⭐ **no feature owns it.** Executed on 2026-12-02: `DELETE FROM visit WHERE id = 1` was **ACCEPTED**, leaving `order_item` rows pointing at nothing (SQLite's foreign keys are off by default — feature **427**'s subject). **Recorded in the contract's *Open questions* 4. It is NOT taken by this slice.**
- **Whether a line may be INSERTED against a closed visit** — ⭐ **the contract's *Open questions* 2 records that this slice's rule is about *changing* the edge, not about the edge being well-formed, and that the gap must be stated.** Feature **415** owns the bill-closes-visit edge and feature **554** owns `Bill.paid_at` against the visit's span. **Not taken.**
- **`order_item.id` reuse** — not this slice.
- **`visit`'s party triple** — filed by this same pass as **feature 563**. A different table.
- **The shipped screen's party arithmetic** — filed by this same pass as **feature 565**. A different layer.
