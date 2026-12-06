# Feature 580 — The kitchen instruction on an order line can be rewritten after the dish was fired: `order_item.notes` is freely rewritable in place, and it is the only place a safety-critical instruction can live

> **Slug:** `le31-an-order-line-s-kitchen-note-can-be-rewritten-after-the-dish-was-fired`  ·  **HANDOFF:** `specs/le31-an-order-line-s-kitchen-note-can-be-rewritten-after-the-dish-was-fired-HANDOFF.md`
>
> **Pick C of Daily Research 2026-12-06 (the daily research cron's 7-day pass).** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-06 by the parent.**
>
> `backend/app/models.py`, `class OrderItem`, verbatim (lines 142–155):
>
> ```python
> class OrderItem(SQLModel, table=True):
>     __tablename__ = "order_item"
>
>     id: int | None = Field(default=None, primary_key=True)
>     visit_id: int = Field(foreign_key="visit.id", index=True)
>     menu_item_id: int = Field(foreign_key="menu_item.id")
>     qty: int = 1
>     unit_price: Decimal = Field(max_digits=10, decimal_places=2)
>     course: str | None = None  # appetizer / main / dessert
>     status: ItemStatus = ItemStatus.new
>     notes: str | None = None
>     fired_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
>     ready_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
>     served_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
> ```
>
> **⭐ THE CORPUS RECORDED THIS EXACTLY, IN ITS OWN WORDS, FIVE TIMES — AND PICKED IT ZERO TIMES.**
>
> - `specs/le31-an-order-line-s-dish-can-be-swapped-after-the-line-exists-HANDOFF.md`, line 130, verbatim: *"- **`order_item.notes`** — likewise rewritable, **0** corpus hits, **not taken**."*
> - `features/572-…-order-line-kitchen-timestamp-immutability.md`, line 100, verbatim: *"**`order_item.notes`** — likewise rewritable, **0** corpus hits, **not taken**."*
> - `features/572-…`, line 197, verbatim: *"**537 also records `order_item.notes` as rewritable and not taken.**"*
> - `features/572-…`, line 271, verbatim: *"| `order_item.notes` mutability | ⭐ **RECORDED, NOT PICKED** (537's HANDOFF) — **still unowned, but weaker than this pick**: a note is a kitchen instruction, not a measured instant. **Recorded here so the next pass does not re-probe it.** |"*
> - `specs/le31-an-order-line-s-kitchen-timestamps-can-be-rewritten-after-the-fact-HANDOFF.md`, line 149, verbatim: *"**`order_item.notes`' mutability** — ⭐ **NOT taken.** Feature 537's HANDOFF records it as rewritable with "0 corpus hits". **It is weaker than this pick: a note is a kitchen instruction, not a measured instant.**"*
>
> ⭐ **THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY** on 2026-12-06 over the whole corpus (**1,173 files**): `order_item.notes` appears in **14 files**, and **0 features** match it in a Title or Goal. ⭐ **Every feature that mentions it owns a *different concept* about it** — feature **439** owns the line-level *allergen column*, **386** owns menu-item *options/variants*, **392** owns the `MenuItem.unit` vocabulary, **380** owns the *allergen declaration* vocabulary, **434** owns the *free-text normalisation* scope, **445**/**550** own `Batch.notes` (the preparer's note, a **different table and a different column**). See *Evidence*.
>
> ⭐ **AND THE CORPUS'S OWN HESITATION IS RECORDED HERE RATHER THAN GLOSSED OVER.** The corpus twice calls this pick *"weaker than this pick"* because *"a note is a kitchen instruction, not a measured instant"*. ⭐ **That objection is about the *shape* of the evidence, and it is correct — but it is answered by the parent: a note is not a measured instant, and it is therefore not subject to the *reconstruction* argument that makes the measured instants worth guarding. It is subject to a different argument, which is stronger in this one case: the note is the only free-text channel to the kitchen, and the corpus's own features 380/386/439 already treat free-text on the line as the place where an allergen lives.** See *Why this matters*.
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for demand (no shipped code writes or updates an `OrderItem` row today — the defect is **latent, not corrupting**).

## Goal

Make the kitchen instruction on an order line mean **one thing**: what the cook was told, stated once and never rewritten afterwards.

Concretely, three outcomes:

1. **An order line's note cannot be changed or erased after the line exists.** The write that sets `notes` is the only one.
2. **The rule is written down**, in one place, so the next implementer does not have to infer it.
3. **A regression test** that fails on today's schema and passes on the fixed one — and that **does not break the legitimate paths**.

## Scope

**In scope (v1):**

- **An immutability rule on `order_item.notes`** — the note on an order line is fixed at the moment the line is written. ⭐ **The implementer picks the mechanism and records the choice in *Implementation steps*.**
- **An explicit statement of the rule** — *"the note on an order line does not change"* — recorded as a named rule, and noted in `PROJECT_CHARTER.md` §4.
- **A regression test** that asserts:
  - a line's `notes` cannot be changed by an `UPDATE` that changes it;
  - a line's `notes` cannot be erased (set to `NULL`) by such an `UPDATE`;
  - an `UPDATE` that does **not** touch `notes` is **ACCEPTED** (⭐ this is the kitchen-timestamp path — see *Open questions* 2);
  - the write that creates the line sets `notes` and is accepted, **including with no note at all** (⭐ `notes` is nullable — see *Open questions* 3).
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), or the implementer must record why it cannot.

## Out of scope

- **`order_item.fired_at` / `ready_at` / `served_at`.** Feature **572** — filed 2026-12-05. ⭐ **This is the sibling slice on the same row and it was filed the previous day. Read 572 first; do not merge with it.**
- **`order_item.qty`.** Features **531** / **518**. **Not touched.**
- **`order_item.unit_price`.** Feature **444**. **Not touched.**
- **`order_item.visit_id`.** Feature **564**. **Not touched.**
- **`order_item.menu_item_id`.** Feature **537** — ⭐ **537's HANDOFF is where this gap was first recorded. Read 537 first.**
- **`order_item.course`.** Feature **550**. **Not touched.**
- **`order_item.status`.** Feature **452**. **Not touched.**
- **`Batch.notes`.** Features **445** / **550** — ⭐ **a different table and a different column**: the preparer's note on a batch, not the kitchen instruction on a line. ⭐ **The two must not be merged**, and this slice's rule must not be extended to `batch.notes` by analogy.
- **The line-level *allergen* column.** Feature **439** — ⭐ **a different concept and, on the corpus's own account, a different (stronger) piece of work.** ⭐ **This slice does not create an allergen column and must not become one**; see *Open questions* 4.
- **Free-text normalisation of the note.** Feature **434** — ⭐ **a different question: what the note *means*. This slice is about whether it may *change*.** ⭐ **Do not merge.**
- **Any change to `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py` or `index.html`.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`.

## Description

### The defect, as observed on 2026-12-06

**Shape (a) — a free-text field on the row the kitchen acts on, with no history.** `notes` is nullable, carries no foreign key, and — unlike every measured instant on this row — holds **text that a person reads and acts on**.

- **The note can be rewritten.** The parent changed `notes` from `'NO WALNUTS - allergy'` to `'serve after dessert'` → **ACCEPTED**. ⭐ **The line still says the same dish, the same quantity and the same price; only the instruction the cook was given changed.**
- **⭐ AND THE NOTE CAN BE ERASED ENTIRELY.** `UPDATE order_item SET notes = NULL` → **ACCEPTED**, and the row now carries no note at all. ⭐ **There is no tombstone, no event and no trace: the row simply never had a note.**
- **⭐ THE READ-BACK ROW IS UNCHANGED ON EVERY OTHER FIELD.** `id`, `status`, `qty`, `visit_id`, `menu_item_id` are all exactly as before. ⭐ **The defect is invisible to every consistency check that does not specifically compare the note against what it used to be** — and nothing in LE31 does that, because no shipped code writes the row at all.

### The executed proof

Parent-run on 2026-12-06 against a throwaway SQLite database built from LE31's **real** `backend/app/models.py` via `SQLModel.metadata.create_all`, on its **own fresh database** so that no other probe could contaminate it (re-runnable: `/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK C"):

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

⭐ **THE CONTROL IS THE POINT.** N3 shows the *same table* accepts a rewrite of `qty` — a column **531/518** owns. ⭐ **Those columns have owners; this one does not.** The control's purpose is to prove the table carries **no guard on any column**, so this slice's rule must be **narrow (`notes` only)** and must not grow into a generic "order lines are immutable" rule — which would break the kitchen-timestamp path that feature **572** is about to write.

### Why this column and not another

- **572** owns the kitchen timestamps — *when the dish was fired, readied, served*.
- **531**/**518** own `qty`.
- **444** owns `unit_price`.
- **564** owns `visit_id`.
- **537** owns `menu_item_id`.
- **550** owns `course`.
- ⭐ **This slice owns `notes`** — *what the cook was told*.

⭐ **THE BOUNDARY WITH 572 IS THE SHARPEST, BECAUSE 572 WAS FILED THE PREVIOUS DAY AND IT NAMES THIS COLUMN TWICE.** 572's *Adjacent work* row reads, verbatim: *"**RECORDED, NOT PICKED** (537's HANDOFF) — **still unowned, but weaker than this pick**: a note is a kitchen instruction, not a measured instant. **Recorded here so the next pass does not re-probe it.**"* ⭐ **572 left a deliberate breadcrumb, and this pass is the pass that follows it.**

## Data model

**No column is added, renamed, retyped or removed.** The change is a *rule* about one existing column.

```python
# backend/app/models.py — class OrderItem — the ONLY line the implementer adds is the rule.
# The rule's mechanism is the implementer's choice; the choices are enumerated in
# *Implementation steps* and the choice must be recorded in the commit message.
#
# notes: str | None = None
#         ^^^^^^^^^^ unchanged. The column keeps its type, its nullability
#         (NULLABLE — most lines carry no note) and its index behaviour.
```

⭐ **THE MECHANISM IS NOT FREE, AND THE IMPLEMENTER MUST SAY SO.** A plain SQL `CHECK` evaluates a row's **own** values and **cannot compare against the row's previous value** — so *"unchanged since insert"* is generally **NOT** expressible as a `CHECK`. ⭐ **The implementer must therefore read feature **413** (the trigger vocabulary) and features **572**/**573**/**574**/**575** (the sibling slices, all of which face the same choice) and pick accordingly — and must **not** attempt a `CHECK` that cannot express the rule and then weaken it into something that does.** ⭐ **This is the single most important implementation note in this contract.**

**For the reference implementation (the one this contract recommends), the rule is a `BEFORE UPDATE` trigger that raises when the NEW `notes` differs from the OLD one.** Written in the portable subset, or in the trigger dialect already chosen by feature **413**.

⭐ **THE NULLABILITY IS THE CORPUS'S OWN RECORDED RULE AND MUST NOT BE CHANGED.** `notes` is nullable **by design** — most order lines carry no note. ⭐ **A rule that required `notes` to be non-null would make every line carry a note**, and a rule that depends on non-nullness is vacuously true for a null (feature **91**'s shape). ⭐ **The trigger must compare with null-safe semantics** (`IS NOT` rather than `<>`), so that a line created with `notes = NULL` is a legal row, and a later `NULL → 'text'` or `'text' → NULL` is refused.

### The three states the rule must allow

| operation | verdict | why |
|---|---|---|
| `INSERT` a line with `notes = NULL` (the common case) | ⭐ **ACCEPTED** | most lines carry no note |
| `INSERT` a line with `notes = 'no walnuts'` | ⭐ **ACCEPTED** | the instruction is recorded at creation |
| `UPDATE order_item SET fired_at=..., ready_at=... WHERE id=1` (does **not** touch `notes`) | ⭐ **ACCEPTED** | ⭐ **this is feature 572's path** — the kitchen timestamps |
| `UPDATE order_item SET notes = 'other text' WHERE id=1` | ⭐ **REFUSED** | the defect |

## Implementation steps

1. **Read first, in this order:** feature **413** (triggers), features **572**/**573**/**574**/**575** (the sibling immutability slices and the mechanism each chose), feature **537** (⭐ **the slice whose HANDOFF first recorded this gap**), features **439**/**386**/**380**/**434** (⭐ **the four features that mention `notes` and own a *different* concept about it — read them so this slice does not re-file theirs**), feature **445** (the `Batch.notes` distinction).
2. **Choose the mechanism and record it.** ⭐ The recommended mechanism is a **`BEFORE UPDATE` trigger** on `order_item` that raises when `NEW.notes IS NOT OLD.notes`. ⭐ **The implementer must state the chosen mechanism in the commit message**, and must not attempt a `CHECK` (see *Data model*). ⭐ **The comparison must be null-safe.**
3. **Write the rule into `PROJECT_CHARTER.md` §4** — one sentence: *"The note on an order line is what the kitchen was told; it is recorded once and does not change."* ⭐ **Append, do not rewrite** the charter.
4. **Add the trigger** to the schema-creation path. ⭐ Per charter §3.2, v1 uses `init_db()` — the trigger must be created on every fresh dev database. ⭐ **The trigger's creation must be idempotent** (`CREATE TRIGGER IF NOT EXISTS`), or `init_db()` will fail on the second run. ⭐ **Read feature **446** first** — it records that `create_all()` cannot add a constraint to an **existing** table, so the trigger must be created explicitly, not via `create_all()`. ⭐ **The implementer must record the dev-migration step** (drop and re-create the dev database; v1 data is not precious) — per §3.2, **no Alembic**.
5. **Write the regression test** (the four cases, from the table in *Data model*). ⭐ **The third case — an `UPDATE` that does not touch `notes` — is the one that matters**, because a trigger written as *"reject every UPDATE on order_item"* would pass the corpus's older checks and still break feature **572**'s kitchen-timestamp path. ⭐ **The test must assert that case explicitly.**
6. **Verify against the real schema**, not a hand-written one: build a throwaway SQLite database from `backend/app/models.py` with `SQLModel.metadata.create_all`, apply the trigger, and re-run the parent's probes from `/opt/data/le31-verify-2026-12-06/proof_fixed.py` (section "PICK C"). ⭐ **N1 and N2 must now be REFUSED, and N3's control must still be ACCEPTED** (because N3 is a *different column*, and the rule must not generalise).
7. ⭐ **Postgres was not exercised by the parent** — `psycopg` is not importable in the verification venv (`/opt/data/le31-verify-2026-11-11/.venv`). **Every Postgres claim in this contract is proved from the DDL rendering and the dialect's documented behaviour, not a live round trip.** ⭐ **The implementer must run the trigger against Postgres before shipping, and must say so in the PR description.**
8. ⭐ **Demand is unevidenced.** No shipped code writes an `OrderItem` row today: `backend/app/routers/` holds only `__init__.py` and `tables.py`, and neither constructs an `OrderItem`. ⭐ **The defect is LATENT, not corrupting.** ⭐ **The rule must land BEFORE the kitchen-timestamp path (feature 572) and the dish-swap path (feature 537) are written** — both of those write columns of this exact row, and a guard added after live lines exist is a guard added to a table that already has history.

## Telegram interaction

**None.** This slice adds no command, changes no command, and changes no FSM state. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched.**

⭐ **AND THIS IS WORTH SAYING EXPLICITLY, BECAUSE THE NOTE IS THE ONE FIELD THE KITCHEN READS.** The cook bot will eventually *display* this note on a ticket. ⭐ **This slice does not add that display** — but the rule's whole purpose is that whatever the ticket shows is what the cook was told. ⭐ **The implementer must not add the display here** (that is a separate surface, and feature **525** records the inert-bot-buttons question), and must not let the temptation to "just let the kitchen correct the note" justify a loophole. ⭐ **See *Open questions* 2.**

## Dependencies

- **Feature 413** — the trigger vocabulary this slice must reuse rather than reinvent.
- **Feature 446** — the `create_all()`-cannot-alter-an-existing-table finding; governs step 4.
- **Feature 572** — ⭐ **the sibling slice on the same row, filed 2026-12-05, and the slice that left this breadcrumb. Read it first.**
- **Feature 537** — ⭐ **its HANDOFF is where this gap was first recorded. Read it first.**
- **Features 439, 386, 380, 434** — ⭐ **the four features that mention `order_item.notes` and own a *different* concept about it (allergen column, options, allergen vocabulary, free-text normalisation). Read them so this slice does not re-file theirs.**
- **Feature 445** — `Batch.notes`; ⭐ **the table/column distinction this slice must not blur.**
- **Features 531/518, 444, 564, 550, 452** — the other columns of this row. ⭐ **Read, do not re-implement.**
- **Feature 525** — the inert cook-bot buttons; ⭐ **relevant because the kitchen display of this note is a separate, later surface.**
- **Feature 427** — the SQLite `PRAGMA foreign_keys` switch. ⭐ **Not a blocker** — `notes` carries no foreign key and this rule is about a *value change*, not a value's existence.

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should a line's note be immutable, or merely "settable while the line is `new`"?** ⭐ **Recorded default: immutable.** ⭐ **The reason is in *Description*: the note can be **erased**, not merely changed** — and a rule that permits editing "while the line is `new`" would still permit the erasure of an allergy note after the dish was fired, which is the executed defect. ⭐ **The trigger must compare the value, not the row's status.**
2. **Should the kitchen be allowed to correct a note it was given?** ⭐ **Recorded default: no in-place correction.** ⭐ **If the cook needs to change an instruction, that is a *recorded amendment*, not an in-place update** — and it would need its own feature. ⭐ **The implementer must not build the amendment mechanism here, and must not leave a loophole.** ⭐ **This is the question the corpus's own "weaker than this pick" objection points at, and it is recorded here rather than left implicit: the rule is deliberately narrow, and the legitimate need it anticipates is a *future feature*, not an exception to this one.**
3. **Should the column stay nullable?** ⭐ **Recorded default: YES — it stays nullable.** ⭐ **Most lines carry no note, and the rule must therefore compare null-safely** so that a line created with `NULL` is legal and `NULL → 'text'` is refused. ⭐ **Do not change the nullability.**
4. **Should the note become a structured allergen field instead?** ⭐ **Recorded default: NO — that is feature **439**'s question and not this slice's.** ⭐ **This slice must not create an allergen column, must not parse the note into one, and must not change what the note means.** ⭐ **A structured allergen field is a *better* answer to the safety argument below, and it is already filed as a separate piece of work; this slice is the smaller, orthogonal rule that the note does not move.**
5. **Should the rule be a trigger, an application-layer guard, or both?** ⭐ **Recorded default: the implementer's choice, recorded in the commit message** — but see *Data model*: a plain `CHECK` cannot express the rule, and a rule that cannot express it must not be shipped weakened.

## Why this matters

**Because the note is the only thing the kitchen is told, and LE31 keeps it in a field that can be quietly emptied.**

Consider what a note on an order line actually carries in a small restaurant. It is *"allergy: NUTS"*. It is *"no onion"*. It is *"serve after dessert"*. It is *"customer is in a hurry"*. ⭐ **In LE31's schema today, that text is the only channel from the waiter to the cook** — there is no structured allergy column (feature **439** records that gap), no allergen declaration (feature **380**), and no modifier model (feature **386**). **The corpus already treats this field as where safety-critical information lives**: 380, 386 and 439 are all about the free-text on the line.

⭐ **AND THE FAILURE MODE IS WORSE THAN A REWRITTEN INSTANT, NOT BETTER.** A rewritten `fired_at` (feature **572**) makes a *timestamp* disagree with the world. ⭐ **A rewritten or erased `notes` removes an instruction from a ticket that has already been fired** — and the kitchen does not re-read the row, it acts on what it was shown. ⭐ **So the practical sequence is: the waiter writes *"allergy: NUTS"*, the cook sees it, the dish is fired, the note is then erased or rewritten, and the kitchen's record of what it was told now says something else.** Nothing in the kitchen's memory is changed — **the change is in the record**, and the record is the only thing anyone can check afterwards.

⭐ **The corpus's objection is worth answering directly, because it is the reason this gap has survived five recordings.** The corpus says *"a note is a kitchen instruction, not a measured instant"*. ⭐ **That is exactly right, and it is the reason the note is not guarded the way a measured instant is.** A measured instant can be *reconstructed* — if `fired_at` disagrees with the kitchen's own memory, the reconstruction says one of them is wrong. ⭐ **A free-text instruction has no reconstruction: there is no second copy to compare it against.** The corpus's objection is real, and its conclusion — that this pick is *weaker* — follows from the reconstruction argument, which does not apply here.

⭐ **AND IT IS CHEAP NOW, FOR THE SAME REASON THE SIBLING SLICES ARE CHEAP NOW.** Nothing writes an `OrderItem` row today. The rule is free to install now and expensive to retrofit: once live tickets exist, the question *"what was the cook told about this dish?"* becomes unanswerable, because the rows no longer record it.

## Evidence

**First-party, executed on 2026-12-06 by the parent** (`/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK C", re-runnable; each probe ran on its own fresh database):

- The shipped file read at the exact line: `backend/app/models.py:142–155` (`class OrderItem`, including the `notes` declaration at line 152).
- The mutation executed against a throwaway SQLite database built from the **real** `backend/app/models.py` via `SQLModel.metadata.create_all`:
  - `UPDATE order_item SET notes='serve after dessert'` (from `'NO WALNUTS - allergy'`) → **ACCEPTED**, read back verbatim.
  - `UPDATE order_item SET notes=NULL` → **ACCEPTED**, read back as `None`. ⭐ **The note can be erased entirely.**
- **The control:** `UPDATE order_item SET qty=99` → **ACCEPTED** — ⭐ **the same table has no guard on any column**, which is why this slice's rule must be narrow.
- **The schema's own enforcement, for contrast:** a second bill for `visit_id=1` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`). ⭐ **The schema does bite on exactly one constraint, so the missing guards are genuine gaps and not an artefact of a mis-seeded database.**
- **The constraint census, read back from the created database:** **10 tables, 0 `CHECK`, 1 `UNIQUE` (`bill.visit_id`), 0 `TRIGGER`.**

**The corpus's own record, read (not paraphrased):**

- `specs/le31-an-order-line-s-dish-can-be-swapped-after-the-line-exists-HANDOFF.md`, line 130 — *"`order_item.notes` — likewise rewritable, **0** corpus hits, **not taken**."*
- `features/572-…-order-line-kitchen-timestamp-immutability.md`, lines 100, 197 and 271 — the three sentences quoted verbatim above, including *"**RECORDED, NOT PICKED** … **Recorded here so the next pass does not re-probe it.**"*
- `specs/le31-an-order-line-s-kitchen-timestamps-can-be-rewritten-after-the-fact-HANDOFF.md`, line 149 — *"NOT taken."*
- ⭐ **The parent re-derived the ownership distinction independently**, over the whole `features/` + `specs/` corpus (**1,173 files**, re-measured on 2026-12-06) with a Title/Goal-vs-mention distinction: `order_item.notes` → **14 files mention it**; **0** match the concept in a Title or Goal. ⭐ **Every mention resolves to a different concept — 439 (allergen column), 386 (options/variants), 392 (the `unit` vocabulary), 380 (allergen declaration), 434 (free-text normalisation), 445/550 (`Batch.notes`, a different table).**
- ⭐ **The parent also ran an independent near-duplicate sweep** over the note vocabulary — *kitchen instruction, cook note, line note, special request, order remark, ticket text, modifier, preparation note, kitchen remark* — and **no feature claims the mutability of the line's instruction under any of these names.** ⭐ **The one Owner-hit ("special request") is feature 11, the QR menu, which is a different surface entirely.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py:142–155` — the `OrderItem` class, verbatim.
- `backend/app/routers/` — the parent's grep returned exactly one file (`tables.py`), and it constructs no `OrderItem`. ⭐ **No shipped code writes an `OrderItem` row: the defect is latent, not corrupting.**
- ⭐ **The corpus's own boundary statements, quoted verbatim above:** 572's three sentences; 537's HANDOFF; the four features that own a different concept about `notes`.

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
