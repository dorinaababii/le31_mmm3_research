# Feature 572 — An order line's kitchen timestamps can be rewritten after the fact: `fired_at`, `ready_at` and `served_at` are all freely rewritable in place

> **Slug:** `le31-an-order-line-s-kitchen-timestamps-can-be-rewritten-after-the-fact` · **HANDOFF:** `specs/le31-an-order-line-s-kitchen-timestamps-can-be-rewritten-after-the-fact-HANDOFF.md`

> **Pick A of Daily Research 2026-12-05.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-05 by the parent.**
>
> `backend/app/models.py:153-155`, verbatim:
>
> ```python
> fired_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
> ready_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
> served_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
> ```
>
> **⭐ THE SCHEMA HAS NO IMMUTABILITY MECHANISM OF ANY KIND.** Read back from the created database:
>
> ```
> CONSTRAINT CENSUS read back from sqlite_master: tables_total=10  CHECK=0  UNIQUE=1  TRIGGER=0
> ```
>
> `grep -c 'CheckConstraint|check_constraint' models.py` → **0**; `grep -c 'TRIGGER|trigger'` → **0**; `grep -c 'event.listen|before_update|after_update'` → **0**.
>
> **Executed on 2026-12-05** (the real `backend/app/models.py`, `SQLModel.metadata.create_all` on a throwaway SQLite file; the re-runnable parent script is `/opt/data/le31-verify-2026-12-05/proof_picks.py`):
>
> ```
> STEP 1 create OrderItem(status=served, fired=19:00, ready=19:30, served=19:45) -> ACCEPTED id=1
> STEP 1 READBACK fired_at=19:00:00 ready_at=19:30:00 served_at=19:45:00
>
> STEP 2 REWRITE the whole ladder — put 'ready' BEFORE 'fired' (2 hours inverted)
> STEP 2 RESULT  ACCEPTED — rowcount=1, the inverted ladder was persisted
> STEP 2 READBACK fired_at=19:00:00 ready_at=17:00:00 served_at=16:30:00
> STEP 2 READBACK the line now says it was SERVED at 16:30 and READY at 17:00 — 150 minutes BEFORE it was fired
> STEP 2 READBACK status still says: served
>
> STEP 3 REWRITE to the FUTURE — a dish 'ready' five days after service
> STEP 3 RESULT  ACCEPTED — ready_at=2026-12-10 12:00:00 served_at=2026-12-10 12:30:00
> STEP 3 READBACK a visit that opened 18:00:00 has a line served on 2026-12-10
> ```
>
> **⭐ AND THE CONTROL PROVES THE GAP IS REAL, NOT AN ARTEFACT.** Executed on 2026-12-05 with the complete `Bill` payload:
>
> ```
> STEP 4 first Bill for visit_id=1 -> ACCEPTED
> STEP 4 second Bill for the SAME visit_id -> REJECTED: IntegrityError: UNIQUE constraint failed: bill.visit_id
> ```
>
> **So the schema DOES enforce constraints — exactly one of them — and the immutability guards are genuine gaps.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped file read at the exact line; the mutation executed against the real schema; the result read back; the corpus ownership sweep re-derived by the parent over 1,161 files).

## Goal

Make it impossible to rewrite `order_item.fired_at`, `order_item.ready_at` or `order_item.served_at` after the line exists, so that the three filed rules that read them — **452**, **556** and **570** — cannot be silently voided by a later `UPDATE`.

## Scope

**In scope (v1):**

- **One rule: the kitchen timestamps are written once, when their transition happens, and never rewritten.** The legitimate writes (`fired_at` on `new → preparing`, `ready_at` on `preparing → ready`, `served_at` on `ready → served`) must keep working.
- **A mechanism** that refuses a later `UPDATE` of any of the three timestamps while leaving every other column's update behaviour untouched.
- **A regression check** that fails on today's `models.py` and passes on the fixed one — ⭐ **executed against the real schema, the same way the parent proved the defect.**
- **A charter note** recording that a kitchen milestone, once stamped, is a fact.

## Out of scope

- ⭐ **Any change to feature 452's rule.** Feature **452** owns the *ordering* of the trio (`fired_at ≤ ready_at ≤ served_at`, via `ck_order_item_ready_after_fired` and `ck_order_item_served_after_ready`). **This slice owns the immutability of the three columns alone.** The two are different rules and **must not be merged.**
- ⭐ **Any change to `order_item.status`.** Feature **452** owns the status-versus-timestamps rule; feature **379** owns transition actor attribution; feature **394** owns the guarded state transition. **This slice touches none of them.**
- ⭐ **Any change to `order_item.visit_id`, `menu_item_id`, `qty`, `unit_price`, `course` or `notes`.** Features **564**, **385**, **531**, **456**, **449**, **550** and **537** own those columns' questions. **This slice touches none of them.**
- **Any change to `visit.opened_at` / `visit.closed_at` or `bill.paid_at` / `bill.closed_by`.** Feature **566** owns the first, **573** this same pass owns the second, **554** owns the third, and **574** this same pass owns the fourth. **Four separate slices, four separate columns, four separate owners.**
- **Any generic "immutable once written" mechanism across all tables.** ⭐ **The recorded default is a narrow slice, not a generic mechanism** — see *Open questions* 5.
- **Any change to `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**
- **Any change to `index.html`** (feature **08**'s scope).

## Description

### The defect, as observed on 2026-12-05

**Shape (b) — omission, combined with shape (d) — undefined term.** The schema defines the three timestamps as *nullable fields*. Nothing says a kitchen milestone, once stamped, is a fact rather than a value — **so it is a value.**

### Why this matters more than "a timestamp can be edited"

The trio is not three timestamps among many. **It is the kitchen's entire account of what happened, and three filed rules read it.**

| feature | the rule it implements | the columns it reads |
|---|---|---|
| **452** | `fired_at ≤ ready_at ≤ served_at` (the intra-line ladder) | all three |
| **556** | `order_item.fired_at` must not precede the visit's opening | `fired_at` |
| **570** | `order_item.served_at` must not precede the visit's close | `served_at` |

⭐ **All three put their rule on the *comparison*, and leave the operands writable.** So each rule is enforced at the moment of the write, **and is silently voided by the next write.**

⭐ **The consequence is a rewrite of the kitchen's history, not merely of a clock reading.** The executed proof is unambiguous: a line that was fired at 19:00 and served at 19:45 now reads **served at 16:30 — 150 minutes before it was fired** — and `status` still says `served`.

### The gap this slice is closing, in the corpus's own words

⭐ **The corpus did not overlook this — it recorded it, in five separate places, and deliberately declined to take it.**

Feature **537**'s HANDOFF, verbatim:

> *"**`order_item.notes`** — likewise rewritable, **0** corpus hits, **not taken**. ****`order_item.fired_at` / `ready_at` / `served_at`** — likewise rewritable, **0** corpus hits, **not taken**."*

Feature **542**'s HANDOFF, verbatim:

> *"**`order_item`'s `fired_at` / `ready_at` / `served_at`** — the same class on the order line. Feature **452** owns the *status ↔ timestamps* rule; **the timestamps' own ordering and mutability is a separate question**, recorded in 452's *Adjacent evidence*. **Not taken**."*

Feature **570**'s HANDOFF, verbatim:

> *"**The timestamps' own mutability** — whether `fired_at` / `ready_at` / `served_at` can be rewritten after the line exists. Feature **452**'s HANDOFF records it as **"a separate question … Not taken."** **This slice does not own it.**"*

⭐ **And feature 570's HANDOFF says in plain words what this slice is:** the trio's own mutability is *"RECORDED, NOT PICKED — **NO FEATURE OWNS IT**."*

**This pass answers it.**

### The parent-re-derived ownership sweep

Swept by the parent over **1,161 files** (605 `features/*.md` + 556 `specs/*.md`):

| sweep | files | reading |
|---|---|---|
| a feature **title** whose subject is the trio's **mutability** | **0** | ⭐ **no feature claims it** |
| `ready_at.{0,90}(must not\|after\|>=\|later than\|follow\|precede)` | 3 | all three are *452/556/570's own ordering rules*, not a mutability rule |
| `ready_at.{0,200}(not taken\|recorded, not picked\|not owned\|no feature owns)` | 3 | the disclaimers quoted above |
| `a trigger on order_item` | 9 | all belong to 449 / 470 / 556 / 570 — **none to this trio's mutability** |

⭐ **The distinction between "mentioned" and "owned" is what makes this sweep trustworthy.** A pass that searched only for the column name would have wrongly concluded the area was covered — 41 files mention `ready_at`, and **zero** of them owns its rewritability.

### Why this is worth a slice at all, when nothing writes `order_item` today

**Because the write paths are coming, and they will not know this column was supposed to be permanent.**

**⭐ The honest statement, which must travel with this contract: no shipped code writes `order_item` today.** There is no orders router; `backend/app/routers/` holds only `__init__.py` and `tables.py`. **So the defect is LATENT, not corrupting — no order line has been corrupted, because no order line has ever been written by shipped code.** ⭐ **Any contract that implied otherwise would be overstating.**

**But the neighbours that *do* depend on these columns are already filed and specify their mechanisms** — **452** (three `CHECK` constraints), **556** (the firing-instant guard), **570** (the serving-instant guard). ⭐ **Each of them will implement a rule that reads these timestamps, and none of them will notice that the operands are mutable — because that is a different question, and each one said so.**

## Data model

**None.** ⭐ **This slice changes no column, no table and no type.** It adds a *rule* about three existing columns.

| column | type | change |
|---|---|---|
| `order_item.fired_at` | `DATETIME` (nullable in the DDL — see *Open questions* 4) | ⭐ **no type change**; a rule is added |
| `order_item.ready_at` | `DATETIME` (nullable) | ⭐ **no type change**; a rule is added |
| `order_item.served_at` | `DATETIME` (nullable) | ⭐ **no type change**; a rule is added |

**The DDL read back from the created database (verbatim) — no `CHECK`, no `TRIGGER`, no immutability mechanism:**

```sql
CREATE TABLE order_item (
    id INTEGER NOT NULL,
    visit_id INTEGER NOT NULL,
    menu_item_id INTEGER NOT NULL,
    qty INTEGER NOT NULL,
    unit_price NUMERIC(10, 2) NOT NULL,
    course VARCHAR,
    status VARCHAR(9) NOT NULL,
    notes VARCHAR,
    fired_at DATETIME,
    ready_at DATETIME,
    served_at DATETIME,
    PRIMARY KEY (id),
    FOREIGN KEY(visit_id) REFERENCES visit (id),
    FOREIGN KEY(menu_item_id) REFERENCES menu_item (id)
)
```

⭐ **Note that all three render as nullable `DATETIME`.** That is a real observation from the created schema, and it is *Open questions* 4.

## Implementation steps

1. **Extract the defect into a test first.** ⭐ **The regression check must be written so that it fails on today's `models.py`.** The parent proved the defect by executing the mutation against the real schema — **the test should do the same, so that the test and the proof are the same artefact.** ⭐ **A test that greps `models.py` for a string is not enough — the defect is *behavioural*.**
2. **Add the rule.** The mechanism is the implementer's choice and must be recorded:
   - a **`CHECK` constraint** on `order_item` — ⭐ **but read *Open questions* 2 first: a `CHECK` cannot compare against the row's previous value, so a `CHECK` alone may not be able to express "unchanged since it was written".**
   - a **trigger** (`BEFORE UPDATE`) — ⭐ **feature 413 is the corpus's mechanism authority for triggers; read it first and use whatever convention it establishes, and do not create a second one.** ⭐ **Feature 556 and feature 570 have both already used a trigger on this exact table — read them before choosing.**
   - a **write-path guard** — ⭐ **only if the implementer can show it covers every write path. Today there is no `order_item` write path at all, so a write-path guard would be guarding a door that does not exist — ⭐ and it would leave the direct-`UPDATE` hole open.**
3. ⭐ **THE LEGITIMATE WRITES MUST KEEP WORKING.** The three transitions each stamp one timestamp at their own moment. ⭐ **This is the single most likely way to implement this slice wrong**, and it is why assertion 2 in the verification protocol exists.
4. **The rule must be narrow.** An `UPDATE` that does **not** touch the three timestamps must be **ACCEPTED** — so that features 531 (quantity), 537 (dish), 550 (course), 456 (quantity rule), 449 (price), 564 (visit) and 385 (batch) keep working.
5. **Do NOT touch `order_item.status`, `visit_id`, `menu_item_id`, `qty`, `unit_price`, `course` or `notes`.**
6. **Do NOT touch `visit.opened_at` / `visit.closed_at`, `bill.paid_at` / `bill.closed_by`, `batch.prepared_at` or `shift.opened_at`.**

**Files touched:** `backend/app/models.py` (`class OrderItem` only — the `__table_args__` entry, if a `CHECK` is chosen), **OR** a trigger module (if 413 establishes the convention), the tests, and `PROJECT_CHARTER.md` (one sentence).

**NOT touched:** `class Visit`, `class Bill`, `class Batch`, `class Shift`, `class StockEntry`, `class MenuItem`, `class Table`, `class AppUser`, `class DerivedTip`, `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `index.html`, and every file outside the list above.

⭐ **Features 573 and 574, filed by the same pass, touch `visit.closed_at` and `bill.closed_by` respectively. Three slices, three tables, three rules — they must not be merged, and none depends on the other.**

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A kitchen milestone is a fact about the kitchen, not a kitchen instruction** — the cook does not need to be told that a dish was fired two hours after it was served.

## Dependencies

| feature | relationship |
|---|---|
| **452** (the line's status ladder) | ⭐ **THE DIRECT NEIGHBOUR — and the READER of these columns.** 452 owns the *ordering* of the trio; **this slice owns their immutability.** ⭐ **452's HANDOFF is the source of this pick, verbatim.** ⭐ **If 452 has landed, this slice must extend 452's mechanism rather than create a second one — and must record that 452's `CHECK`s and this slice's rule are different rules.** |
| **556** (the firing-instant guard) | ⭐ **A READER.** 556's rule compares `order_item.fired_at` against `visit.opened_at`. ⭐ **556's *Out of scope* explicitly disclaims the trio's mutability.** |
| **570** (the serving-instant guard) | ⭐ **A READER, and the nearest sibling.** 570's rule compares `order_item.served_at` against `visit.closed_at`. ⭐ **570's HANDOFF says verbatim that the trio's own mutability is "RECORDED, NOT PICKED — NO FEATURE OWNS IT."** ⭐ **570 also records that 452 owns the intra-line ordering — and must not be changed by this slice.** |
| **537** (the dish swap) | ⭐ **A SIBLING — the same table, a different column.** 537's HANDOFF is one of the five places the trio's mutability was recorded and declined. ⭐ **537 also records `order_item.notes` as rewritable and not taken.** |
| **531 / 550 / 456 / 449 / 564 / 385** | ⭐ **SIBLINGS — other columns of the SAME table.** Each owns one column's question and each explicitly disclaims the others. **This slice owns the three timestamps only.** |
| **379** (transition actor attribution) | A different question — *who* moved the line, not *when*. **Not touched.** |
| **394** (the guarded state transition) | A different question — the write path's guard. **Not touched.** |
| **566 / 567 / 568** (the other three instants) | ⭐ **THE SAME SHAPE, THREE OTHER TABLES.** 566 owns `visit.opened_at`, 567 owns `shift.opened_at`, 568 owns `batch.prepared_at`. ⭐ **Four narrow slices, four tables — they must not be merged into a generic framework.** |
| **541 / 415** (the bill→visit edge) | Different questions. **Not touched.** |
| **410 / 405** (the business day) | ⭐ **THE CONSEQUENCE LIVES HERE.** The business-day helper reads the timestamps to name the day; **this slice protects what it reads.** Not touched. |
| **453** (SQLite drops the UTC offset) | ⭐ **ADJACENT, AND THE IMPLEMENTER MUST KNOW IT.** ⭐ **The implementer must record which engine they tested, because a Postgres round trip may see a *different* Python type for these columns than SQLite does.** |
| **413** (database triggers) | ⭐ **THE MECHANISM AUTHORITY if a trigger is chosen.** Read it first. |
| **08** (`features/08-index-mockup.md`) | ⭐ **Not changed** — no UI change. |

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should the three timestamps be immutable, or merely monotonic (never later than now)?** ⭐ **Recorded default: immutable.** The reason is in *Description* — the columns are the *operands* of three filed rules, and an operand that can move is not an operand. ⭐ **A monotonic bound would still permit a rewrite to 2020-01-01, which is exactly the executed defect, so a bound does not solve it.**
2. **What mechanism — `CHECK`, trigger, or write-path guard?** ⭐ **Recorded default: the mechanism is the implementer's choice, and it must be recorded in the commit message.** ⭐ **The constraint on the choice is this: a plain SQL `CHECK` evaluates a row's own values and **cannot compare against the row's previous value** — so "unchanged since it was written" is generally **not** expressible as a `CHECK`.** ⭐ **The implementer must therefore read feature 413's trigger conventions and features 556's and 570's (both of which already use a trigger on this table) and pick accordingly, and must not attempt a `CHECK` that cannot express the rule and then weaken it.** ⭐ **This is the most important open question in this contract, and the answer is not "whatever is simplest".**
3. **Should a deliberate correction be possible at all?** ⭐ **Recorded default: no in-place correction. A correction is a new fact, and the mechanism for recording it is out of scope for this slice.** ⭐ **If the owner later decides a milestone may be corrected (e.g. the cook fired the dish at 19:00 but recorded 19:30), that is a **recorded amendment**, not an in-place update** — and it would need its own feature. ⭐ **The implementer must not build the amendment mechanism here, and must not leave a loophole.**
4. **What about the three columns being nullable in the DDL?** ⭐ **Recorded default: not decided here, and the implementer must record it.** The created schema renders all three as nullable `DATETIME`. ⭐ **A rule that depends on a column being non-null would be vacuously true for a null** (feature **91**'s shape, and the same trap the 564 HANDOFF records for `order_item.visit_id`). ⭐ **The implementer must state whether the rule depends on the columns remaining non-null, and must not leave that unstated.**
5. **Should this be one generic "immutable once written" mechanism across all tables?** ⭐ **Recorded default: NO — four narrow slices, not one generic mechanism.** Features **573** and **574**, filed by the same pass, are two of the other narrow slices, and features **566**/**567**/**568** are the three before them. ⭐ **The reason is the corpus's own history: the generic paths are where the risk concentrates** — feature **446** recorded that `create_all()` cannot add a constraint to an existing table, and feature **453** recorded that the storage layer does not enforce what the model declares. ⭐ **The implementer must NOT widen this slice into a generic immutability framework.**
6. **Does the rule fire on every `UPDATE`, or only on an `UPDATE` that changes one of the three timestamps?** ⭐ **Recorded default: only on an update that changes one of the three.** A rule that rejects every `UPDATE order_item` would break features **531**, **537**, **550**, **456**, **449**, **564** and **385**, which are all legitimate updates to other columns of the same row. ⭐ **This is the second most likely way to implement this slice wrong.**

## Why this matters

**Because the kitchen's history is the only account of what happened, and it currently is a field rather than a fact.**

The failure mode is not a crash and it is not visible in the moment. It is **visible a week later, in a number nobody can explain**: the cook says the escalations are late, the prep-time report says the average is four minutes, and both are true — because the timestamps were rewritten after the fact.

⭐ **And the consequence reaches further than the order line's own row, because three already-filed features read these columns.**

- ⭐ **The kitchen board lies.** Feature **556** compares `order_item.fired_at` against `visit.opened_at` — so a dish's "how long has this been waiting" reading depends on a column that can be rewritten.
- ⭐ **The floor's view of service lies.** Feature **570** compares `order_item.served_at` against `visit.closed_at` — so "was this dish served before the party left" is decided by a writable column.
- ⭐ **The prep-time report lies.** Feature **09** computes `prep_seconds = ready_at - fired_at`. **A negative prep time is not a rounding artefact** — it is the executed defect, and the report has no way to tell it apart from a bug in the report.
- ⭐ **The owner's ledger stops being auditable.** LE31's charter makes the stock ledger append-only precisely so that it can be trusted later. **A kitchen milestone that can move is the same class of problem: an authoritative fact that quietly stops being authoritative.**

⭐ **And the corpus has already seen this exact failure on the sibling columns.** Features **566**, **567** and **568** exist because *"an instant can be rewritten after the fact"* — **the same shape, on three other tables.** ⭐ **The corpus owns every one of those columns' mutability — and each of them, in its own *Open questions*, wrote down that the order line's trio was *not* taken.** **This slice is the one the chain was pointing at.**

## Evidence

**First-party, executed on 2026-12-05 by the parent** (`/opt/data/le31-verify-2026-12-05/proof_picks.py`, re-runnable):

- The shipped file read at the exact line: `backend/app/models.py:153-155`.
- The mutation executed against a throwaway SQLite DB built from the **real** `backend/app/models.py` via `SQLModel.metadata.create_all`.
  - The inverted ladder (`fired_at=19:00, ready_at=17:00, served_at=16:30`) → **ACCEPTED**, read back verbatim.
  - The future ladder (`ready_at=2026-12-10 12:00, served_at=2026-12-10 12:30`) → **ACCEPTED**.
- The control: duplicate `bill.visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`) — with the **complete** `Bill` payload.
- The constraint census, read back from the created database: **10 tables, 0 `CHECK`, 1 `UNIQUE`, 0 `TRIGGER`.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py:142-155` — the `OrderItem` class, verbatim, including the three timestamp declarations at lines 153-155.
- `backend/app/models.py:10` — the module docstring: *"All tables have created_at; only mutable ones get updated_at."* ⭐ **The docstring is quoted here only because it shows the author *intended* a temporal discipline that the schema does not express.**

**The corpus sweep (parent-re-derived, 1,161 files: 605 feature contracts + 556 HANDOFFs):**

| sweep | files | reading |
|---|---|---|
| a feature **title** whose subject is the trio's **mutability** | **0** | ⭐ **no feature claims it** |
| `ready_at.{0,90}(must not\|after\|>=\|later than\|follow\|precede)` | 3 | 452's, 556's and 570's own ordering rules |
| `ready_at.{0,200}(not taken\|recorded, not picked\|not owned\|no feature owns)` | 3 | the disclaimers quoted above |
| `a trigger on order_item` | 9 | 449 / 470 / 556 / 570 — **none to this trio** |

**⭐ THE NEIGHBOURS' OWN WORDS, READ BEFORE PICKING:**

- **537's HANDOFF** — *"**`order_item.fired_at` / `ready_at` / `served_at`** — likewise rewritable, **0** corpus hits, **not taken**."*
- **542's HANDOFF** — *"the timestamps' own ordering and mutability is a separate question … **Not taken**."*
- **570's HANDOFF** — *"**RECORDED, NOT PICKED — NO FEATURE OWNS IT.**"*

**⭐ THE CANDIDATES THIS PASS REJECTED, AND WHY (recorded so the next pass does not re-probe them):**

| candidate | rejected because |
|---|---|
| the trio's *ordering* (`fired_at ≤ ready_at ≤ served_at`) | ⭐ **OWNED** — feature **452**, with named `CHECK` constraints. |
| `order_item.status` vs the timestamps | ⭐ **OWNED** — feature **452**; the guarded transition is **394**; the actor is **379**. |
| `order_item.notes` mutability | ⭐ **RECORDED, NOT PICKED** (537's HANDOFF) — **still unowned, but weaker than this pick**: a note is a kitchen instruction, not a measured instant. **Recorded here so the next pass does not re-probe it.** |
| `order_item.course` mutability | ⭐ **OWNED** — feature **550**. |
| `order_item.visit_id` mutability | ⭐ **OWNED** — feature **564**. |
| `visit.closed_at`'s mutability | ⭐ **FILED BY THIS SAME PASS** as feature **573**. Different table. |
| `bill.closed_by`'s mutability | ⭐ **FILED BY THIS SAME PASS** as feature **574**. Different table. |
| `order_item`'s insertion time | ⭐ **OWNED** — feature **430**. |
| a generic "immutable once written" mechanism | ⭐ **DEFERRED BY RECORDED DEFAULT** — see *Open questions* 5. |
