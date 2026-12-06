# le31-an-order-line-s-kitchen-note-can-be-rewritten-after-the-dish-was-fired — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/580-le31-an-order-line-s-kitchen-note-can-be-rewritten-after-the-dish-was-fired-first-party-order-item-notes-is-freely-rewritable-in-place-and-the-instruction-the-cook-was-told-can-be-erased-v1-order-line-note-immutability.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `580`
- Slug: `le31-an-order-line-s-kitchen-note-can-be-rewritten-after-the-dish-was-fired`
- Contract file: `features/580-le31-an-order-line-s-kitchen-note-can-be-rewritten-after-the-dish-was-fired-first-party-order-item-notes-is-freely-rewritable-in-place-and-the-instruction-the-cook-was-told-can-be-erased-v1-order-line-note-immutability.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The instruction the cook was told can be rewritten — or erased entirely — after the dish was fired.**

`order_item.notes` is a plain writable column. **The schema has zero `CHECK` constraints across all ten tables, exactly one `UNIQUE`, and zero triggers.**

**Executed on 2026-12-06 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database** so no other probe could contaminate it; the re-runnable probe is `/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK C"):

```
BEFORE: (1, 'served', 'NO WALNUTS - allergy')

=== N1 rewrite the note: 'NO WALNUTS - allergy' -> 'serve after dessert' ===
  UPDATE order_item SET notes = 'serve after dessert' WHERE id = 1
      -> ACCEPTED (rowcount=1)
    row now: (1, 'served', 'serve after dessert')

=== N2 ERASE the note entirely ===
  UPDATE order_item SET notes = NULL WHERE id = 1
      -> ACCEPTED (rowcount=1)
    row now: (1, 'served', None)
    => the kitchen ticket's meaning can be changed AND erased, with no trace.

=== N3 CONTROL — the SAME table's other columns are equally unguarded ===
  UPDATE order_item SET qty = 99 WHERE id = 1
      -> ACCEPTED (rowcount=1)
    row now: (1, 99, None)
    => qty is equally rewritable (feature 531/518 owns it — NOT this slice).
    => the control's purpose: the table has NO guard on ANY column, so this
       slice's rule must be narrow (notes only) and must not generalise.
```

⭐ **THE CONTROL IS THE POINT.** N3 shows the *same table* accepts a rewrite of `qty` — a column **531/518** owns. ⭐ **Those columns have owners; this one does not.** The control's purpose is to prove the table carries **no guard on any column**, so this slice's rule must be **narrow (`notes` only)** and must not grow into a generic *"order lines are immutable"* rule — which would break feature **572**'s kitchen-timestamp path.

⭐ **AND N2 IS THE SHARP END: THE NOTE CAN BE ERASED, NOT MERELY CHANGED.** There is no tombstone and no event: the row simply never had a note.

⭐ **THE CORPUS RECORDED THIS FIVE TIMES AND PICKED IT ZERO TIMES — and it left a deliberate breadcrumb:**

| who | what it says, verbatim |
|---|---|
| **HANDOFF 537** | *"**`order_item.notes`** — likewise rewritable, **0** corpus hits, **not taken**."* |
| **572** | *"**`order_item.notes`** — likewise rewritable, **0** corpus hits, **not taken**."* |
| **572** | *"**537 also records `order_item.notes` as rewritable and not taken.**"* |
| **572** | *"\| `order_item.notes` mutability \| ⭐ **RECORDED, NOT PICKED** (537's HANDOFF) — **still unowned, but weaker than this pick**: a note is a kitchen instruction, not a measured instant. **Recorded here so the next pass does not re-probe it.** \|"* |
| **HANDOFF 572** | *"**`order_item.notes`' mutability** — ⭐ **NOT taken.** … **It is weaker than this pick: a note is a kitchen instruction, not a measured instant.**"* |

⭐ **THE CORPUS'S OBJECTION IS RECORDED HERE RATHER THAN GLOSSED OVER — AND IT IS ANSWERED IN THE CONTRACT.** *"A note is a kitchen instruction, not a measured instant"* is **correct**, and it is **why the note is not guarded the way a measured instant is**: a measured instant can be *reconstructed* against a second copy, and a free-text instruction has no second copy. ⭐ **The note is therefore guarded on the only ground that does not need a reconstruction: the row must keep saying what it said.** ⭐ **Read the contract's *Why this matters* before implementing — it is the argument this slice rests on.**

⭐ **AND THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY** over all **1,173** corpus files: `order_item.notes` appears in **14 files** and **0 features** match it in a Title or Goal. ⭐ **Every feature that mentions it owns a *different concept* about it — 439 (the line-level allergen column), 386 (options/variants), 392 (the `unit` vocabulary), 380 (allergen declaration), 434 (free-text normalisation), 445/550 (`Batch.notes`, a different table).**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-verify-2026-12-06/proof_fixed.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code writes an `OrderItem` today**, so the defect is **LATENT, not corrupting**. ⭐ **But the write paths are coming: feature 572's kitchen timestamps and feature 537's dish swap both write columns of this exact row.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions and the table conventions.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

⭐ **Read `features/572-le31-an-order-line-s-kitchen-timestamps-can-be-rewritten-after-the-fact-…md` BEFORE implementing** — it is the sibling slice on the same row, filed the previous day, and ⭐ **its *Adjacent work* row is where the invitation to this pick is written down.** ⭐ **Read `features/537-…` — its HANDOFF is where this gap was first recorded.** ⭐ **And read features 439/386/380/434 — they mention `order_item.notes` and own a *different* concept about it; this slice must not re-file theirs.** ⭐ **And read `features/413-le31-database-triggers-…md`** — it is the corpus's mechanism authority. ⭐ **And read features 566/567/572/573/574/575 — sibling immutability slices that each faced the same `CHECK`-cannot-do-this problem.**

## Files the slice touches

- **`backend/app/models.py`** — `class OrderItem` only: the rule, **if the implementer chooses a `CHECK`**.
- **OR a new trigger module** — ⭐ **if the implementer chooses a trigger. Read feature 413 first for where the project puts its trigger DDL; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.** ⭐ **Features 556, 566, 567, 568, 570, 572, 573, 574 and 575 have all used triggers — read them.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that the note on an order line does not change.

**⚠️ Do NOT touch `order_item.fired_at`, `ready_at` or `served_at`.** Feature **572** owns them — filed 2026-12-05, the same row, the same mechanism. ⭐ **572 is the sibling slice; the two must not be merged.**

**⚠️ Do NOT touch `order_item.qty`.** Features **531** / **518** own it.

**⚠️ Do NOT touch `order_item.unit_price`.** Feature **444** owns it.

**⚠️ Do NOT touch `order_item.visit_id`.** Feature **564** owns it.

**⚠️ Do NOT touch `order_item.menu_item_id`.** Feature **537** owns it.

**⚠️ Do NOT touch `order_item.course`.** Feature **550** owns it.

**⚠️ Do NOT touch `order_item.status`.** Feature **452** owns it.

**⚠️ Do NOT touch `Batch.notes`.** Features **445** / **550** own it. ⭐ **A different table and a different column — the preparer's note on a batch, not the kitchen instruction on a line.** ⭐ **The two must not be merged, and this slice's rule must not be extended to `batch.notes` by analogy.**

**⚠️ Do NOT create an allergen column, parse the note into one, or change what the note means.** ⭐ **That is feature 439's question. A structured allergen field is a *better* answer to the safety argument, and it is already filed as separate work; this slice is the smaller, orthogonal rule that the note does not move.**

**⚠️ Do NOT do free-text normalisation of the note.** Feature **434** owns that question (what the note means). ⭐ **This slice is about whether it may change.**

**⚠️ Do NOT change the nullability of `notes`.** ⭐ **It is nullable by design — most lines carry no note.** A rule that required it to be non-null would make every line carry one.

**⚠️ Do NOT change `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.** ⭐ **And the cook bot's ticket display is a separate surface — feature 525 records the inert-bot-buttons question. This slice adds no display.**

**NOT touched:** `index.html` (feature **08**'s scope), every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **And this is worth saying explicitly, because the note is the one field the kitchen reads: the bot will eventually *display* this note on a ticket — but that display is a separate surface, and this slice must not add it.** ⭐ **The implementer must not let "the kitchen needs to be able to correct the note" justify a loophole; the recorded default is no in-place correction, and a legitimate correction is a *recorded amendment* that would need its own feature.**

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK C". **Before the fix it prints `N1 … ACCEPTED` and `row now: (1, 'served', 'serve after dessert')`, then `N2 … ACCEPTED` and `row now: (1, 'served', None)`.** After the fix, the same probe must show both **REFUSED**.

**The negative control is load-bearing.** A test that asserts *"a line's note cannot be rewritten"* **must fail** when the rule is removed — remove the rule and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. **`INSERT` a line with `notes = NULL` → ACCEPTED.** ⭐ **This is the positive path and the common case; a rule that refuses it breaks every write path.**
2. **`INSERT` a line with `notes = 'no walnuts'` → ACCEPTED.**
3. **`UPDATE order_item SET fired_at=…, ready_at=… WHERE id=1` (NOT touching `notes`) → ACCEPTED.** ⭐ **THIS IS THE ASSERTION THAT MATTERS.** ⭐ **This is feature 572's path.** ⭐ **A trigger written as *"reject every UPDATE on order_item"* passes the corpus's older checks and still breaks feature 572's kitchen-timestamp path.** ⭐ **This test must exist, explicitly.**
4. **`UPDATE order_item SET notes = 'other text' WHERE id=1` → REFUSED**, and the row still reads its original note.
5. **`UPDATE order_item SET notes = NULL WHERE id=1` on a row that **has** a note → REFUSED.** ⭐ **The erasure case, and it is the sharp end of the defect.**
6. **The null-safety check:** ⭐ **the comparison must be `IS NOT`, not `<>` — a `<>` comparison against a NULL is NULL, which in SQL is not true, so a `<>` trigger would let the erasure through.** ⭐ **This assertion is what catches that bug.**
7. **The control:** ⭐ **`UPDATE order_item SET qty = 99` → still ACCEPTED.** ⭐ **This is the proof that the rule did not generalise.** Feature 531/518 owns `qty`; this slice must not have touched it.
8. **The schema's own enforcement, for contrast:** a second `Bill` for the same `visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`).
9. **The constraint census**, read back from the created database: **10 tables, 0 `CHECK`, 1 `UNIQUE`, and — after this slice — ≥1 `TRIGGER`.**

**Postgres.** ⭐ **The parent did NOT exercise Postgres** (`psycopg` is not importable in `/opt/data/le31-verify-2026-11-11/.venv`). ⭐ **The implementer MUST run the trigger against Postgres before shipping and MUST say so in the PR description** — every Postgres claim in the contract is proved from the DDL rendering and the dialect's documented behaviour, not a live round trip.

## Rollback / feature-removal path

- **Drop the trigger** (`DROP TRIGGER IF EXISTS …`). ⭐ **No column is added, renamed or retyped, so there is nothing to migrate back.**
- **Remove the one charter sentence.**
- **Remove the test.**
- ⭐ **The rollback is clean because the slice is subtractive: it adds a rule and changes no data.** ⭐ **A line written while the rule was live keeps its note — and no row is invalid either way, because the rule never rejected a legal write.**

## What remains safe if removed

- **Every other column of `order_item`** is untouched and stays writable — including `qty`, which feature 531/518 owns.
- **The kitchen-timestamp path** (feature 572) and the dish-swap path (feature 537) keep working; they are *not* blocked by this slice.
- **`Batch.notes`** (features 445/550) is a different column and unaffected.
- ⭐ **The only thing lost is the *guarantee* that a line keeps saying what the kitchen was told. Nothing else changes.**

## Adjacent work (recorded, NOT picked)

- **`order_item.fired_at` / `ready_at` / `served_at`'s mutability** — feature **572**, filed 2026-12-05. ⭐ **The sibling on the same row; not re-picked.**
- **`order_item.qty`'s mutability** — features **531** / **518**. **Owned; not re-picked.**
- **`order_item.unit_price`'s mutability** — feature **444**. **Owned; not re-picked.**
- **`order_item.visit_id`'s mutability** — feature **564**. **Owned; not re-picked.**
- **`order_item.menu_item_id`'s mutability** — feature **537**. **Owned; not re-picked.**
- **`order_item.course`'s mutability** — feature **550**. **Owned; not re-picked.**
- **`Batch.notes`' mutability** — features **445** / **550**. ⭐ **A different table and a different column; not re-picked.**
- **The line-level allergen column** — feature **439**. ⭐ **A different and stronger question; not re-picked, and not to be smuggled in here.**
- **The allergen declaration vocabulary** — feature **380**. **Owned; not re-picked.**
- **Menu-item options and variants** — feature **386**. **Owned; not re-picked.**
- **Free-text normalisation of the note** — feature **434**. ⭐ **A different question (what it means, not whether it may change); not re-picked.**
- **The kitchen's display of the note on a ticket** — feature **525** records the inert-bot-buttons question. ⭐ **A separate surface; not re-picked.**
- **`order_item`'s insertion time** — feature **430**. **Owned; not re-picked.**
