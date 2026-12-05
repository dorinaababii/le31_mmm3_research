# Feature 573 — A visit's close instant can be rewritten after the fact: `visit.closed_at` is freely rewritable in place, and four filed rules read it

> **Slug:** `le31-a-visit-s-close-instant-can-be-rewritten-after-the-fact` · **HANDOFF:** `specs/le31-a-visit-s-close-instant-can-be-rewritten-after-the-fact-HANDOFF.md`

> **Pick B of Daily Research 2026-12-05.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-05 by the parent.**
>
> `backend/app/models.py:136`, verbatim:
>
> ```python
> closed_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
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
> STEP 1 create Visit(opened_at=18:00, closed_at=22:00) -> ACCEPTED id=2
> STEP 1 READBACK opened_at=18:00:00 closed_at=22:00:00
>
> STEP 2 REWRITE closed_at to 12:00 — the visit now claims it closed SIX HOURS BEFORE it opened
> STEP 2 RESULT  ACCEPTED — rowcount=1
> STEP 2 READBACK opened_at=18:00:00 closed_at=12:00:00
> STEP 2 READBACK the visit now claims a NEGATIVE duration of -360 minutes
> STEP 2 READBACK feature 542's rule (closed_at >= opened_at) is now DEFEATED on this row
> STEP 2 READBACK feature 570's rule (served_at <= closed_at) is now DEFEATED on this row
>
> STEP 3 REWRITE closed_at backwards across the visit's whole service — the visit claims it closed before it opened
> STEP 3 RESULT  ACCEPTED — closed_at=17:00:00 opened_at=18:00:00
> STEP 3 READBACK the visit closed 60 minutes BEFORE it opened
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

Make it impossible to rewrite `visit.closed_at` after the visit has been closed, so that the four filed rules that read this column — **542**, **428**, **554** and **570** — cannot be silently voided by a later `UPDATE`.

## Scope

**In scope (v1):**

- **One rule: `visit.closed_at` is written once, when the visit closes, and never rewritten.** The legitimate write (the close) must keep working.
- **A mechanism** that refuses a later `UPDATE` of `visit.closed_at` while leaving every other column's update behaviour untouched.
- **A regression check** that fails on today's `models.py` and passes on the fixed one — ⭐ **executed against the real schema, the same way the parent proved the defect.**
- **A charter note** recording that a visit's close instant is fixed for the life of the visit.

## Out of scope

- ⭐ **Any change to `visit.opened_at`.** Feature **566** owns its immutability — **filed 2026-12-04, one day before this one.** ⭐ **542's `CHECK` governs the *pair's ordering*; 566 governs the *anchor's immutability*; this slice governs the *close's immutability*. Three rules, three owners, and they must not be merged.**
- ⭐ **Any change to the *ordering* rule `closed_at >= opened_at`.** That is feature **542**'s `CHECK`, and **this slice must not re-implement it or change its constraint name.** ⭐ **542's *Out of scope* says the span rule is a `CHECK` on `visit` — that check remains 542's.**
- ⭐ **Any change to `visit.table_id`, `visit.server_id`, `visit.party_size`, `visit.adults` or `visit.children`.** Features **538**, **539**, **533** and **563** own those columns' questions. **This slice touches none of them.**
- **Any change to `bill.paid_at`, `bill.closed_by` or `bill.total_paid`.** Features **554**, **574** and **532** own those. **This slice touches none of them.**
- **Any change to `order_item.served_at` / `fired_at` / `ready_at`.** Feature **572**, this same pass, owns the trio's immutability. ⭐ **A different table, a different rule.**
- ⭐ **Any copy of `closed_at` onto another table** (e.g. onto `bill` or `order_item`) to make the checks independent of the visit. Features **471** and **435** filed against exactly that denormalisation, and feature **555**'s body rejects it for the ledger. **The premise of this slice is that the visit's own column is the single source of truth and must be made trustworthy — not duplicated.**
- **Any generic "immutable once written" mechanism across all tables.** ⭐ **The recorded default is a narrow slice, not a generic mechanism** — see *Open questions* 5.
- **Any change to `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**
- **Any change to `index.html`** (feature **08**'s scope).

## Description

### The defect, as observed on 2026-12-05

**Shape (b) — omission, combined with shape (d) — undefined term.** The schema defines `closed_at` as a *nullable field*. Nothing says a visit's close instant is a fact about the past rather than a value — **so it is a value.**

⭐ **The executed proof is stronger than the sibling cases: the rewrite does not merely produce a wrong number, it produces a *negative* duration.** The visit read back `opened_at=18:00, closed_at=12:00` — **a visit that claims it closed six hours before the party sat down.**

### Why this matters more than "a timestamp can be edited"

`visit.closed_at` is **not one timestamp among many — it is the anchor of four filed features**, each of which implements a rule over it:

| feature | the rule it implements | the column it reads |
|---|---|---|
| **542** | `visit.closed_at` must not precede `visit.opened_at` | `visit.closed_at` |
| **428** | the open-visit population — a `closed_at IS NULL` row is dropped from the dwell average | `visit.closed_at` |
| **554** | the bill's payment instant must not precede the visit's close | `visit.closed_at` |
| **570** | `order_item.served_at` must not precede the visit's close | `visit.closed_at` |

⭐ **All four put their rule on the *comparison* or the *predicate*, and leave the operand writable.** So each rule is enforced at the moment of the write, **and is silently voided by the next write.**

⭐ **The consequence is a rewrite of the *business day*, not merely of a clock reading.** LE31's charter renders business dates in `Europe/Paris` and features **410** / **405** own the business-day helper — **so the wrong day is exactly the wrongness that the owner's daily report is built on.**

### The gap this slice is closing, in the corpus's own words

⭐ **The corpus did not overlook this — it recorded it, in four separate places, and deliberately declined to take it.**

Feature **542**'s *Open questions* 5, verbatim:

> *"Does the same rule apply to `visit.opened_at` itself being rewritten? `opened_at` is equally rewritable, and features **538**/**539**/**533** each own a *different* column of the same table and each explicitly disclaim the others. **This slice does not own `opened_at`'s mutability** — that is a different question, and it is recorded here so the next pass files it or discards it deliberately. **It is NOT taken by this slice.**"*

⭐ **And on `closed_at` itself, feature 542's *Open questions* neighbourhood records the same question — and feature 566's *Adjacent work* names it explicitly:**

> *"`visit.closed_at`'s mutability. ⭐ **OWNED by 542's `CHECK` in spirit, and the ordering is 542's rule.** A separate mutability question for `closed_at` is recorded but **not taken here**."*

Feature **570**'s HANDOFF, verbatim:

> *"**`visit.closed_at`'s own mutability** | — | ⭐ **RECORDED, NOT PICKED — NO FEATURE OWNS IT. Features 542, 554, 556 and 566 all touch a *different* column. **The strongest candidate for a future pass.**"*

Feature **571**'s HANDOFF, verbatim:

> *"**`visit.closed_at`'s own mutability** | — | ⭐ **RECORDED, NOT PICKED — NO FEATURE OWNS IT. The strongest candidate for a future pass.**"*

⭐ **Two independent HANDOFFs, filed on consecutive days, both naming this exact slice as "the strongest candidate for a future pass." This pass is that future pass.**

### The parent-re-derived ownership sweep

Swept by the parent over **1,161 files** (605 `features/*.md` + 556 `specs/*.md`):

| sweep | files | reading |
|---|---|---|
| `visit.{0,40}closed_at.{0,80}(rewrit\|mutab\|immutab\|freely)` | 9 | ⭐ **0 of them claim ownership of `closed_at`'s mutability**; every hit is a disclaimer or a *different* question |
| `closed_at.{0,300}no feature owns` | 4 | the two HANDOFFs quoted above, plus 570 and 571's contracts |
| `visit.{0,40}closed_at.{0,60}(before\|ordering\|constraint)` | the 542/570 rules | the *ordering*, not the *mutability* |

⭐ **The distinction between "mentioned" and "owned" is what makes this sweep trustworthy, and the corpus's own consistent discipline is what makes it possible.**

### Why this is worth a slice at all, when nothing writes `visit` today

**Because the write paths are coming, and they will not know this column was supposed to be permanent.**

**⭐ The honest statement, which must travel with this contract: no shipped code closes a visit today.** There is no orders router and no bills router; `backend/app/routers/` holds only `__init__.py` and `tables.py`. **So the defect is LATENT, not corrupting — no visit row has been corrupted, because no visit row has ever been closed by shipped code.** ⭐ **Any contract that implied otherwise would be overstating.**

**But the neighbours that *do* depend on this column are already filed and specify their mechanisms** — **542** (the `CHECK`), **428** (the open-visit population), **554** (the payment-instant guard), **570** (the serving-instant guard). ⭐ **Each of them will implement a rule that reads `visit.closed_at`, and none of them will notice that the operand is mutable — because that is a different question, and each one said so.**

## Data model

**None.** ⭐ **This slice changes no column, no table and no type.** It adds a *rule* about an existing column.

| column | type | change |
|---|---|---|
| `visit.closed_at` | `DATETIME` (nullable in the DDL — see *Open questions* 4) | ⭐ **no type change**; a rule is added |

**The DDL read back from the created database (verbatim) — no `CHECK`, no `TRIGGER`, no immutability mechanism:**

```sql
CREATE TABLE visit (
    id INTEGER NOT NULL,
    table_id INTEGER NOT NULL,
    server_id INTEGER NOT NULL,
    opened_at DATETIME,
    closed_at DATETIME,
    party_size INTEGER NOT NULL,
    adults INTEGER NOT NULL,
    children INTEGER NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY(table_id) REFERENCES table_ (id),
    FOREIGN KEY(server_id) REFERENCES app_user (id)
)
```

⭐ **Note that `closed_at` renders as nullable `DATETIME` — which is *correct*, because a visit is open until it is closed.** ⭐ **That nullability is load-bearing for feature 428's predicate, and this slice must preserve it: a rule that requires `closed_at` to be non-null would break every open visit.** See *Open questions* 4.

## Implementation steps

1. **Extract the defect into a test first.** ⭐ **The regression check must be written so that it fails on today's `models.py`.** The parent proved the defect by executing the mutation against the real schema — **the test should do the same, so that the test and the proof are the same artefact.** ⭐ **A test that greps `models.py` for a string is not enough — the defect is *behavioural*.**
2. **Add the rule.** The mechanism is the implementer's choice and must be recorded:
   - a **`CHECK` constraint** on `visit` — ⭐ **but read *Open questions* 2 first: a `CHECK` cannot compare against the row's previous value, so a `CHECK` alone may not be able to express "unchanged since it was closed".**
   - a **trigger** (`BEFORE UPDATE`) — ⭐ **feature 413 is the corpus's mechanism authority for triggers; read it first and use whatever convention it establishes, and do not create a second one.** ⭐ **Features 556, 570 and 573's sibling 566 have all used triggers; read them before choosing.**
   - a **write-path guard** — ⭐ **only if the implementer can show it covers every write path. Today there is no `visit` write path at all, so a write-path guard would be guarding a door that does not exist — ⭐ and it would leave the direct-`UPDATE` hole open.**
3. ⭐ **THE CLOSE MUST KEEP WORKING.** Setting `closed_at` from `NULL` to an instant, exactly once, is the legitimate write. ⭐ **This is the single most likely way to implement this slice wrong**, and it is why assertion 2 in the verification protocol exists. ⭐ **A rule that refuses to set `closed_at` at all would make every visit permanently open — and feature 428's open-visit population would be every visit, forever.**
4. **The rule must be narrow.** An `UPDATE` that does **not** touch `closed_at` must be **ACCEPTED** — so that features 538 (the table rewrite), 539 (the server rewrite) and 533 (the party-size rewrite) keep working.
5. **Do NOT copy `closed_at` onto any other table.** See *Out of scope*.
6. **Do NOT touch `visit.opened_at`, the party triple, `bill.*`, `order_item.*` or `models.py`'s other classes.**

**Files touched:** `backend/app/models.py` (`class Visit` only — the `__table_args__` entry, if a `CHECK` is chosen), **OR** a trigger module (if 413 establishes the convention), the tests, and `PROJECT_CHARTER.md` (one sentence).

**NOT touched:** `class OrderItem`, `class Bill`, `class Batch`, `class StockEntry`, `class MenuItem`, `class Table`, `class AppUser`, `class DerivedTip`, `class Shift`, `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `index.html`, and every file outside the list above.

⭐ **Feature 572, filed by the same pass, owns `order_item`'s three kitchen timestamps. Feature 574, filed by the same pass, owns `bill.closed_by`. Three slices, three tables, three rules — they must not be merged, and none depends on the other.**

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A visit's close instant is a fact about the floor, not a kitchen instruction.**

## Dependencies

| feature | relationship |
|---|---|
| **542** (the visit's span) | ⭐ **THE DIRECT NEIGHBOUR — and the READER of this column.** 542 owns the *ordering* of the pair; **this slice owns the immutability of the close.** ⭐ **542's *Open questions* 5 is the source of this pick, verbatim.** ⭐ **If 542 has landed, this slice must extend 542's mechanism rather than create a second one — and must record that 542's `CHECK` and this slice's rule are different rules.** |
| **566** (the visit's open instant) | ⭐ **THE SIBLING ON THE SAME TABLE — filed 2026-12-04.** 566 owns `visit.opened_at`'s immutability; **this slice owns `visit.closed_at`'s.** ⭐ **Two columns of one table, two rules, two owners — they must not be merged.** ⭐ **Both must be compatible: 566's rule forbids rewriting the open, this slice forbids rewriting the close, and neither may block the other's legitimate write.** |
| **428** (the open-visit population) | ⭐ **A READER.** 428's rule reads `closed_at IS NULL` to decide which visits to drop from the dwell average. ⭐ **A rewrite of `closed_at` changes which population that is — so 428 depends on this slice and must not duplicate it.** |
| **554** (the bill's payment instant) | ⭐ **A READER.** 554's rule compares `bill.paid_at` against the visit's span. ⭐ **554's *Out of scope* disclaims `closed_at`'s mutability.** |
| **570** (the serving-instant guard) | ⭐ **A READER, and the nearest sibling.** 570's rule compares `order_item.served_at` against `visit.closed_at`. ⭐ **570's HANDOFF is one of the two that named this slice "the strongest candidate for a future pass".** |
| **538 / 539 / 533** (the visit's other columns) | ⭐ **SIBLINGS — different columns of the SAME table.** Each owns one column's question; **each explicitly disclaims the others.** ⭐ **This slice owns `closed_at` only.** |
| **563** (the party triple) | ⭐ **SIBLING — the same table, a different rule.** 563 owns the party triple's `CHECK`. ⭐ **They may land in the same PR; they must not be merged, and this slice must not touch the party columns.** |
| **415** (the bill→visit edge) | A different question — the *close* itself, not its instant. **Not touched.** |
| **541** (the bill→visit edge) | A different question. **Not touched.** |
| **410 / 405** (the business day) | ⭐ **THE CONSEQUENCE LIVES HERE.** The business-day helper reads the timestamps to name the day; **this slice protects what it reads.** Not touched. |
| **453** (SQLite drops the UTC offset) | ⭐ **ADJACENT, AND THE IMPLEMENTER MUST KNOW IT.** ⭐ **The implementer must record which engine they tested.** |
| **413** (database triggers) | ⭐ **THE MECHANISM AUTHORITY if a trigger is chosen.** Read it first. |
| **08** (`features/08-index-mockup.md`) | ⭐ **Not changed** — no UI change. |

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should the visit's close instant be immutable, or merely monotonic (never later than now)?** ⭐ **Recorded default: immutable.** The reason is in *Description* — the column is an *operand* for four filed rules, and an operand that can move is not an operand. ⭐ **A monotonic bound would still permit a rewrite to 2020-01-01, which is exactly the executed defect, so a bound does not solve it.**
2. **What mechanism — `CHECK`, trigger, or write-path guard?** ⭐ **Recorded default: the mechanism is the implementer's choice, and it must be recorded in the commit message.** ⭐ **The constraint on the choice is this: a plain SQL `CHECK` evaluates a row's own values and **cannot compare against the row's previous value** — so "unchanged since it was closed" is generally **not** expressible as a `CHECK`.** ⭐ **The implementer must therefore read feature 413's trigger conventions (or 404's / 446's `CHECK`-family conventions) and pick accordingly, and must not attempt a `CHECK` that cannot express the rule and then weaken it.** ⭐ **This is the most important open question in this contract, and the answer is not "whatever is simplest".**
3. **Should a deliberate correction be possible at all?** ⭐ **Recorded default: no in-place correction. A correction is a new fact, and the mechanism for recording it is out of scope for this slice.** ⭐ **If the owner later decides a visit's close may be corrected (e.g. the waiter closed the table at 21:30 but recorded 23:00), that is a **recorded amendment**, not an in-place update** — and it would need its own feature. ⭐ **The implementer must not build the amendment mechanism here, and must not leave a loophole.**
4. **What about `closed_at` being nullable?** ⭐ **Recorded default: the nullability is correct and must be preserved; the implementer must record it.** The created schema renders `closed_at DATETIME` (nullable), and **that is right** — an open visit has no close instant. ⭐ **The rule must be written so that it constrains a *change* from one non-null value to another, and does not require the column to be non-null** (feature **91**'s shape: a rule that depends on the column being non-null is vacuously true for a null, and here it would be *wrong* for a null). ⭐ **The implementer must state this explicitly and must not leave it unstated.**
5. **Should this be one generic "immutable once written" mechanism across all tables?** ⭐ **Recorded default: NO — four narrow slices, not one generic mechanism.** Features **572** and **574**, filed by the same pass, are two of the other narrow slices, and features **566**/**567**/**568** are the three before them. ⭐ **The implementer must NOT widen this slice into a generic immutability framework, and must not touch `order_item`, `bill`, `shift` or `batch`.**
6. **Does the rule fire on every `UPDATE`, or only on an `UPDATE` that changes `closed_at`?** ⭐ **Recorded default: only on an update that changes `closed_at`.** A rule that rejects every `UPDATE visit` would break features **538**, **539** and **533**, which are all legitimate updates to other columns of the same row. ⭐ **This is the second most likely way to implement this slice wrong.**

## Why this matters

**Because the visit's close instant is the fact the floor's accounting is measured against, and it currently is a field rather than a fact.**

The failure mode is not a crash and it is not visible in the moment. It is **visible a week later, in a number nobody can explain**: last night's covers are short, and the visits are all there — they just say they closed before the party arrived.

⭐ **And the consequence reaches further than the visit's own row, because four already-filed features read this column.**

- ⭐ **The floor map lies.** Feature **388** derives the floor's `free`/`seated` state from the visit, and feature **542**'s span check is the rule that makes a visit's duration meaningful. A visit whose close instant is rewritten changes which service day its presence belongs to, **so the floor card for that evening stops matching the visits that made it.**
- ⭐ **The kitchen's service window lies.** Feature **570** compares `order_item.served_at` against `visit.closed_at` — so "was this dish served before the party left" is decided by a writable column.
- ⭐ **The money lands in the wrong day.** Feature **554** compares `bill.paid_at` against the visit's span — so the revenue attribution rule reads a column that can be rewritten.
- ⭐ **The average dwell time stops being an average of anything.** Feature **428** drops the visits whose `closed_at` is `NULL` from the dwell average — **and a rewritten `closed_at` moves rows in and out of that population.**
- ⭐ **The owner's ledger stops being auditable.** LE31's charter makes the stock ledger append-only precisely so that it can be trusted later. **A visit whose close instant can move is the same class of problem: an authoritative fact that quietly stops being authoritative.**

⭐ **And the corpus has already seen this exact failure once on the other end of the same table.** Feature **566** exists because *"a visit's open instant can be rewritten after the fact"* — **the same shape, one column over, filed the day before.** ⭐ **The corpus owns `visit.opened_at`'s mutability — and in its own *Adjacent work* it wrote down that `visit.closed_at` was *not* taken. This slice is the one the chain was pointing at.**

## Evidence

**First-party, executed on 2026-12-05 by the parent** (`/opt/data/le31-verify-2026-12-05/proof_picks.py`, re-runnable):

- The shipped file read at the exact line: `backend/app/models.py:136`.
- The mutation executed against a throwaway SQLite DB built from the **real** `backend/app/models.py` via `SQLModel.metadata.create_all`.
  - `closed_at` rewritten to 12:00 against an 18:00 opening → **ACCEPTED**, read back as a **−360-minute duration**.
  - `closed_at` rewritten to 17:00 against an 18:00 opening → **ACCEPTED**, read back as a visit that **closed 60 minutes before it opened**.
- The control: duplicate `bill.visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`) — with the **complete** `Bill` payload.
- The constraint census, read back from the created database: **10 tables, 0 `CHECK`, 1 `UNIQUE`, 0 `TRIGGER`.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py:129-140` — the `Visit` class, verbatim, including the `closed_at` declaration at line 136.
- `backend/app/models.py:10` — the module docstring: *"All tables have created_at; only mutable ones get updated_at."* ⭐ **The docstring is quoted here only because it shows the author *intended* a temporal discipline that the schema does not express.**

**The corpus sweep (parent-re-derived, 1,161 files: 605 feature contracts + 556 HANDOFFs):**

| sweep | files | reading |
|---|---|---|
| `visit.{0,40}closed_at.{0,80}(rewrit\|mutab\|immutab\|freely)` | 9 | ⭐ **0 claim ownership of `closed_at`'s mutability** |
| `closed_at.{0,300}no feature owns` | 4 | 570's and 571's HANDOFFs, plus their contracts |
| `visit.{0,40}closed_at.{0,60}(before\|ordering\|constraint)` | 542 / 570 | the *ordering*, not the *mutability* |

**⭐ THE NEIGHBOURS' OWN WORDS, READ BEFORE PICKING:**

- **542's *Open questions* 5** — quoted in full above; the source of the `opened_at` sibling, and the template this slice follows.
- **570's HANDOFF** — *"**`visit.closed_at`'s own mutability** … ⭐ **RECORDED, NOT PICKED — NO FEATURE OWNS IT. Features 542, 554, 556 and 566 all touch a *different* column. **The strongest candidate for a future pass.**"*
- **571's HANDOFF** — *"⭐ **RECORDED, NOT PICKED — NO FEATURE OWNS IT. The strongest candidate for a future pass.**"*

**⭐ THE CANDIDATES THIS PASS REJECTED, AND WHY (recorded so the next pass does not re-probe them):**

| candidate | rejected because |
|---|---|
| `visit.closed_at`'s *ordering* against `opened_at` | ⭐ **OWNED** — feature **542**, titled for it. |
| `visit.opened_at`'s mutability | ⭐ **OWNED** — feature **566**, filed 2026-12-04. |
| `visit.table_id` / `server_id` / `party_size` mutability | ⭐ **OWNED** — features **538**, **539**, **533**. |
| the party triple's `CHECK` | ⭐ **OWNED** — feature **563**. |
| `visit`'s delete guard | ⭐ **recorded, not taken** — feature **564**'s *Open questions* 4 records it and declines it. |
| `bill.closed_by`'s mutability | ⭐ **FILED BY THIS SAME PASS** as feature **574**. Different table. |
| `order_item`'s trio mutability | ⭐ **FILED BY THIS SAME PASS** as feature **572**. Different table. |
| a generic "immutable once written" mechanism | ⭐ **DEFERRED BY RECORDED DEFAULT** — see *Open questions* 5. |
