# Feature 566 — A visit's open instant can be rewritten after the fact: `visit.opened_at` is freely rewritable in place, and it is the anchor of three filed ordering rules

> **Slug:** `le31-a-visit-s-open-instant-can-be-rewritten-after-the-fact` · **HANDOFF:** `specs/le31-a-visit-s-open-instant-can-be-rewritten-after-the-fact-HANDOFF.md`

> **Pick A of Daily Research 2026-12-04.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-04 by the parent.**
>
> `backend/app/models.py:135` — verbatim:
>
> ```python
> opened_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
> ```
>
> **⭐ THE SCHEMA HAS NO IMMUTABILITY MECHANISM OF ANY KIND.** Read back from the created database:
>
> ```
> total CHECK clauses across all tables: 0
> total UNIQUE clauses across all tables: 1
> ```
>
> `grep -c 'CheckConstraint|check_constraint' models.py` → **0**; `grep -c 'TRIGGER|trigger'` → **0**; `grep -c 'event.listen|before_update|after_update'` → **0**.
>
> **Executed on 2026-12-04** (the real `backend/app/models.py`, `SQLModel.metadata.create_all` on a throwaway SQLite file; the re-runnable parent script is `/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py`):
>
> ```
> STEP 1 create Visit(id=1, opened_at=2026-12-04 06:43:54.668801)
> STEP 1 READBACK opened_at = 2026-12-04 06:43:54.668801
> STEP 2 UPDATE visit SET opened_at='2020-01-01T00:00:00Z' -> rowcount=1
> STEP 2 RESULT  ACCEPTED — the UPDATE was persisted
> STEP 2 READBACK opened_at = 2020-01-01 00:00:00+00:00   (was 2026-12-04 06:43:54.668801)
> STEP 2 READBACK the visit now claims it opened 2530 days in the PAST
> ```
>
> **⭐ AND THE CONTROL PROVES THE GAP IS REAL, NOT AN ARTEFACT.** Executed on 2026-12-04 with the complete `Bill` payload:
>
> ```
> STEP 1 first Bill for visit_id=1 -> ACCEPTED
> STEP 2 second Bill for the SAME visit_id -> REJECTED: IntegrityError: UNIQUE constraint failed: bill.visit_id
> ```
>
> **So the schema DOES enforce constraints — exactly one of them — and the immutability guards are genuine gaps.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped file read at the exact line; the mutation executed against the real schema; the result read back; the corpus ownership sweep re-derived by the parent over 1,149 files).

## Goal

Make it impossible to rewrite `visit.opened_at` after the visit has been created, so that the three filed ordering rules that read this column — **542**, **554** and **556** — cannot be silently voided by a later `UPDATE`.

## Scope

**In scope (v1):**

- **One rule: `visit.opened_at` is written once, at insert, and never rewritten.** The legitimate insert (`default_factory=utcnow`) must keep working.
- **A mechanism** that refuses a later `UPDATE` of `visit.opened_at` while leaving every other column's update behaviour untouched.
- **A regression check** that fails on today's `models.py` and passes on the fixed one — ⭐ **executed against the real schema, the same way the parent proved the defect.**
- **A charter note** recording that a visit's open instant is fixed for the life of the visit.

## Out of scope

- ⭐ **Any change to `visit.closed_at`.** Feature **542** owns the *ordering* of the pair (`closed_at` must not precede `opened_at`); **this slice owns the immutability of `opened_at` alone.** The two are different rules and **must not be merged.** ⭐ **542's own *Out of scope* says the span rule is a `CHECK` on `visit` — that check remains 542's.**
- ⭐ **Any change to `visit.table_id`, `visit.server_id`, `visit.party_size`, `visit.adults` or `visit.children`.** Features **538**, **539** and **533** own those columns' mutability, and feature **563** owns the party triple's `CHECK`. **This slice touches none of them.**
- **Any change to feature 542's `CHECK`, feature 554's guard or feature 556's guard.** Those are the *readers* of this column; this slice changes what they read, not what they are.
- ⭐ **Any copy of `opened_at` onto another table** (e.g. onto `order_item` or `bill`) to make the ordering checks independent of the visit. Features **471** and **435** filed against exactly that denormalisation, and feature **555**'s body rejects it for the ledger. **The premise of this slice is that the visit's own column is the single source of truth and must be made trustworthy — not duplicated.**
- **Any generic "immutable once written" framework across all tables.** ⭐ **The recorded default is a narrow slice, not a generic mechanism** — see *Open questions* 5.
- **Any change to `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**
- **Any change to `index.html`** (feature **08**'s scope — a thirteen-way collision zone: 465/466/467/474/475/476/484/487/489/509/511/516/565).

## Description

### The defect, as observed on 2026-12-04

**Shape (b) — omission, combined with shape (d) — undefined term.** The schema defines `opened_at` as a *default* value, not as a *fact*. A `default_factory` says "if the caller does not supply one, use this" — **it does not say "and only this".** Nothing anywhere says the visit's open instant is a fact about the past rather than a field, and **so it is a field.**

### Why this matters more than "a timestamp can be edited"

`visit.opened_at` is **not one timestamp among many — it is the anchor of three filed features**, each of which implements an ordering rule over it:

| feature | the rule it implements | the column it reads |
|---|---|---|
| **542** | `visit.closed_at` must not precede `visit.opened_at` | `visit.opened_at` |
| **554** | `bill.paid_at` must not precede the visit's opening | `visit.opened_at` |
| **556** | `order_item.fired_at` must not precede the visit's opening | `visit.opened_at` |

⭐ **All three put their rule on the OTHER column of the comparison — and leave the anchor writable.** So each rule is enforced at the moment of the write, **and is silently voided by the next write.**

⭐ **The consequence is a rewrite of the *business day*, not merely of a clock reading.** A visit rewritten to 2020 stops counting toward tonight's revenue; a visit rewritten forward stops counting toward last night's. LE31's charter renders business dates in `Europe/Paris` and features **410** / **405** own the business-day helper — **so the wrong day is exactly the wrongness that the owner's daily report is built on.**

### The gap this slice is closing, in the corpus's own words

⭐ **The corpus did not overlook this — it recorded it and deliberately declined to take it.** Feature **542**'s *Open questions* 5, verbatim:

> *"Does the same rule apply to `visit.opened_at` itself being rewritten? `opened_at` is equally rewritable, and features **538**/**539**/**533** each own a *different* column of the same table and each explicitly disclaim the others. **This slice does not own `opened_at`'s mutability** — that is a different question, and it is recorded here so the next pass files it or discards it deliberately. **It is NOT taken by this slice.**"*

**And the same disclaimer appears in feature 554, in feature 556, and in `specs/le31-a-visit-can-close-before-it-opened-HANDOFF.md`:**

> *"`visit.opened_at` itself — equally rewritable, and no feature owns its mutability. **Recorded in the contract's *Open questions* 5. It is NOT taken by this slice.** The same question applies to `batch.prepared_at` and `shift.opened_at`."*

⭐ **That last sentence is the audit chain**: the corpus named all three columns on 2026-11-30, in the open, in the question that asked for them. **This pass answers it for one of the three.**

### The parent-re-derived ownership sweep

Swept by the parent over **1,149 files** (599 `features/*.md` + 550 `specs/*.md`):

| pattern | files | reading |
|---|---|---|
| `visit.{0,40}opened_at` | **24** | ⭐ **0 files claim ownership of the column's mutability**; every hit is a disclaimer |
| disclaimer markers across the corpus | — | **22** × *"It is NOT taken by this slice"*, **13** × *"This slice does not own"*, **29** × *"not taken"* |

⭐ **The distinction between "mentioned" and "owned" is what makes this sweep trustworthy, and the corpus's own consistent discipline is what makes it possible.** A pass that searched only for the column name would have wrongly concluded the area was covered.

### Why this is worth a slice at all, when nothing writes `visit` today

**Because the write paths are coming, and they will not know this column was supposed to be permanent.**

**⭐ The honest statement, which must travel with this contract: no shipped code writes `visit` today.** There is no orders router; the seat path is `backend/app/routers/tables.py` with a `# TODO: from auth token` on `server_id`. **So the defect is LATENT, not corrupting — no visit row has been corrupted, because no visit row has ever been written by shipped code.** ⭐ **Any contract that implied otherwise would be overstating.**

**But the neighbours that *do* depend on this column are already filed and specify their mechanisms** — **542** (the `CHECK`), **554** (the payment-instant guard), **556** (the order-line-instant guard). ⭐ **Each of them will implement a rule that reads `visit.opened_at`, and none of them will notice that the anchor is mutable — because that is a different question, and each one said so.**

## Data model

**None.** ⭐ **This slice changes no column, no table and no type.** It adds a *rule* about an existing column.

| column | type | change |
|---|---|---|
| `visit.opened_at` | `DATETIME` (nullable in the DDL — see *Open questions* 4) | ⭐ **no type change**; a rule is added |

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

⭐ **Note that `opened_at` renders as nullable `DATETIME` even though `default_factory=utcnow` always supplies a value.** That is a real observation from the created schema, and it is *Open questions* 4.

## Implementation steps

1. **Extract the defect into a test first.** ⭐ **The regression check must be written so that it fails on today's `models.py`.** The parent proved the defect by executing the mutation against the real schema — **the test should do the same, so that the test and the proof are the same artefact.** ⭐ **A test that greps `models.py` for a string is not enough — the defect is *behavioural*.**
2. **Add the rule.** The mechanism is the implementer's choice and must be recorded:
   - a **`CHECK` constraint** on `visit` — ⭐ **but read *Open questions* 2 first: a `CHECK` cannot compare against the row's previous value, so a `CHECK` alone may not be able to express "unchanged since insert".**
   - a **trigger** (`BEFORE UPDATE`) — ⭐ **feature 413 is the corpus's mechanism authority for triggers; read it first and use whatever convention it establishes, and do not create a second one.**
   - a **write-path guard** — ⭐ **only if the implementer can show it covers every write path. Today there is no `visit` write path at all, so a write-path guard would be guarding a door that does not exist — ⭐ and it would leave the direct-`UPDATE` hole open.**
3. ⭐ **THE INSERT MUST KEEP WORKING.** The `default_factory=utcnow` write at insert time is legitimate and must not be refused. ⭐ **This is the single most likely way to implement this slice wrong**, and it is why assertion 2 in the verification protocol exists.
4. **The rule must be narrow.** An `UPDATE` that does **not** touch `opened_at` must be **ACCEPTED** — so that features 538 (the table rewrite), 539 (the server rewrite) and 533 (the party-size rewrite) keep working.
5. **Do NOT copy `opened_at` onto any other table.** See *Out of scope*.
6. **Do NOT touch `visit.closed_at`, or the party triple, or `models.py`'s other classes.**

**Files touched:** `backend/app/models.py` (`class Visit` only — the `__table_args__` entry, if a `CHECK` is chosen), **OR** a trigger module (if 413 establishes the convention), the tests, and `PROJECT_CHARTER.md` (one sentence).

**NOT touched:** `class Shift`, `class Batch`, `class StockEntry`, `class Bill`, `class OrderItem`, `class MenuItem`, `class Table`, `class AppUser`, `class DerivedTip`, `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `index.html`, and every file outside the list above.

⭐ **Features 567 and 568, filed by the same pass, touch `shift.opened_at` and `batch.prepared_at` respectively. Two slices, two tables, two rules — they must not be merged, and neither depends on the other.**

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A visit's open instant is a fact about the floor, not a kitchen instruction** — the cook does not need to know when table 4 was seated.

## Dependencies

| feature | relationship |
|---|---|
| **542** (the visit's span) | ⭐ **THE DIRECT NEIGHBOUR — and the READER of this column.** 542 owns the *ordering* of the pair; **this slice owns the immutability of the anchor.** ⭐ **542's *Open questions* 5 is the source of this pick, verbatim.** ⭐ **If 542 has landed, this slice must extend 542's mechanism rather than create a second one — and must record that 542's `CHECK` and this slice's rule are different rules.** |
| **554** (the bill's payment instant) | ⭐ **A READER.** 554's rule compares `bill.paid_at` against `visit.opened_at`. ⭐ **554's *Open questions* 5 says verbatim that `visit.opened_at` "**no feature owns its mutability**" and "**This slice does not own it**" — so 554 depends on this slice and must not duplicate it.** |
| **556** (the order line's instant) | ⭐ **A READER.** Same shape, same column, same disclaimer in 556's *Open questions* 5. |
| **538 / 539 / 533** (the visit's other columns) | ⭐ **SIBLINGS — different columns of the SAME table.** Each owns one column's mutability; **each explicitly disclaims the others.** ⭐ **This slice owns `opened_at` only and must not touch `table_id`, `server_id` or `party_size`.** |
| **563** (the party triple, same pass) | ⭐ **SIBLING — the same table, a different rule.** 563 owns the party triple's `CHECK`; this slice owns `opened_at`'s immutability. ⭐ **They may land in the same PR; they must not be merged, and this slice must not touch the party columns.** |
| **541 / 415** (the bill→visit edge and writing `closed_at`) | Different questions. **Not touched.** |
| **428** (the open-visit population) | Adjacent in spirit — a rule that reads the visit's timestamps. **Not the same rule; not touched.** |
| **410 / 405** (the business day) | ⭐ **THE CONSEQUENCE LIVES HERE.** The business-day helper reads the timestamps to name the day; **this slice protects what it reads.** Not touched. |
| **453** (SQLite drops the UTC offset) | ⭐ **ADJACENT, AND THE IMPLEMENTER MUST KNOW IT.** The parent's own probe hit the naive/aware `TypeError` when subtracting the rewritten instant. **That is 453's shape, not this slice's rule** — and this slice must not fix 453. ⭐ **But it means a Postgres round trip may see a *different* Python type for `opened_at` than SQLite does, and the implementer must record which they tested.** |
| **413** (database triggers) | ⭐ **THE MECHANISM AUTHORITY if a trigger is chosen.** Read it first. |
| **08** (`features/08-index-mockup.md`) | ⭐ **Not changed** — no UI change. |

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should the visit's open instant be immutable, or merely monotonic (never later than now)?** ⭐ **Recorded default: immutable.** The reason is in *Description* — the column is an **anchor** for three filed rules, and an anchor that can move is not an anchor. ⭐ **A monotonic bound would still permit a rewrite to 2020**, which is exactly the executed defect, so a bound does not solve it.
2. **What mechanism — `CHECK`, trigger, or write-path guard?** ⭐ **Recorded default: the mechanism is the implementer's choice, and it must be recorded in the commit message.** ⭐ **The constraint on the choice is this: a plain SQL `CHECK` evaluates a row's own values and **cannot compare against the row's previous value** — so "unchanged since insert" is generally **not** expressible as a `CHECK`.** ⭐ **The implementer must therefore read feature 413's trigger conventions (or 404's / 446's `CHECK`-family conventions) and pick accordingly, and must not attempt a `CHECK` that cannot express the rule and then weaken it.** ⭐ **This is the most important open question in this contract, and the answer is not "whatever is simplest".**
3. **Should a deliberate correction be possible at all?** ⭐ **Recorded default: no in-place correction. A correction is a new fact, and the mechanism for recording it is out of scope for this slice.** ⭐ **If the owner later decides that a visit's open instant may be corrected (e.g. the waiter seated the party at 19:30 and recorded 20:15), that is a **recorded amendment**, not an in-place update** — and it would need its own feature. ⭐ **The implementer must not build the amendment mechanism here, and must not leave a loophole.**
4. **What about `opened_at` being nullable in the DDL?** ⭐ **Recorded default: not decided here, and the implementer must record it.** The created schema renders `opened_at DATETIME` (nullable) even though `default_factory=utcnow` always supplies a value. ⭐ **A rule that depends on the column being non-null would be vacuously true for a null** (feature **91**'s shape, and the same trap the 564 HANDOFF records for `order_item.visit_id`). ⭐ **The implementer must state whether the rule depends on `opened_at` remaining non-null, and must not leave that unstated.**
5. **Should this be one generic "immutable once written" mechanism across all tables?** ⭐ **Recorded default: NO — three narrow slices, not one generic mechanism.** Features **567** and **568**, filed by the same pass, are the other two narrow slices. ⭐ **The reason is the corpus's own history: the generic paths are where the risk concentrates** — feature **446** recorded that `create_all()` cannot add a column to an existing table, and feature **453** recorded that the storage layer does not enforce what the model declares. ⭐ **The implementer must NOT widen this slice into a generic immutability framework, and must not touch `shift` or `batch`.** ⭐ **If a generic mechanism is ever wanted, it is a separate feature with its own gate.**
6. **Does the rule fire on every `UPDATE`, or only on an `UPDATE` that changes `opened_at`?** ⭐ **Recorded default: only on an update that changes `opened_at`.** A rule that rejects every `UPDATE visit` would break features **538**, **539** and **533**, which are all legitimate updates to other columns of the same row. ⭐ **This is the second most likely way to implement this slice wrong.**

## Why this matters

**Because the visit's open instant is the fact every other time-based fact in LE31 is measured against, and it currently is a field rather than a fact.**

The failure mode is not a crash and it is not visible in the moment. It is **visible a week later, in a number nobody can explain**: last night's revenue is short by four hundred euros and the visits are all there, they just say they happened on Tuesday.

⭐ **And the consequence reaches further than the visit's own row, because three already-filed features read this column.**

- ⭐ **The floor map lies.** Features **542** and **388** derive the floor's `free`/`seated` state from the visit. A visit whose open instant is rewritten changes which service day its presence belongs to, so **the floor card for that evening stops matching the visits that made it.**
- ⭐ **The kitchen's aging lies.** Feature **556** compares `order_item.fired_at` against `visit.opened_at` — so a dish's "how long has this been waiting" reading depends on a column that can be rewritten.
- ⭐ **The money lands in the wrong day.** Feature **554** compares `bill.paid_at` against `visit.opened_at` — so the revenue attribution rule reads a column that can be rewritten.
- ⭐ **The owner's ledger stops being auditable.** LE31's charter makes the stock ledger append-only precisely so that it can be trusted later. **A visit whose open instant can move is the same class of problem: an authoritative fact that quietly stops being authoritative.**

⭐ **And the corpus has already seen this exact failure once.** Feature **538** exists because *"a seated visit's table can be rewritten, and the table it left reads free while its order is still outstanding"* — **the same shape, one column over.** Feature **539** is the server. Feature **533** is the party size. ⭐ **The corpus owns every one of those columns' mutability — and each of them, in its own *Open questions*, wrote down that `opened_at` was *not* taken.** **This slice is the one the chain was pointing at.**

## Evidence

**First-party, executed on 2026-12-04 by the parent** (`/opt/data/le31-daily-2026-12-04-scripts/parent_reverify.py`, re-runnable; the control is `/opt/data/le31-daily-2026-12-04-scripts/parent_control.py`):

- The shipped file read at the exact line: `backend/app/models.py:135`.
- The mutation executed against a throwaway SQLite DB built from the **real** `backend/app/models.py` via `SQLModel.metadata.create_all` — `UPDATE visit SET opened_at='2020-01-01T00:00:00Z'` → **rowcount=1, ACCEPTED**, read back as `2020-01-01 00:00:00+00:00`, **2,530 days in the past.**
- The control: duplicate `bill.visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`) — with the **complete** `Bill` payload. ⭐ *(Two earlier control attempts were rejected for the wrong reason — `NOT NULL` on `bill.total_paid`, then on `bill.closed_by` — and were re-run; the corrected control is the one recorded above.)*
- The constraint census, read back from the created database: **10 tables, 0 `CHECK`, 1 `UNIQUE`.**
- `grep -c 'CheckConstraint|check_constraint' backend/app/models.py` → **0**; `grep -c 'TRIGGER|trigger'` → **0**; `grep -c 'event.listen|before_update|after_update'` → **0**.

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py:129-140` — the `Visit` class, verbatim, including the `opened_at` declaration at line 135.
- `backend/app/models.py:10` — the module docstring: *"All tables have created_at; only mutable ones get updated_at."* ⭐ **Note: no table has `created_at` — that is feature 429's subject, not this slice's.** The docstring is quoted here only because it shows the author *intended* a temporal discipline that the schema does not express.

**The corpus sweep (parent-re-derived, 1,149 files: 599 feature contracts + 550 HANDOFFs):**

| pattern | files | reading |
|---|---|---|
| `visit.{0,40}opened_at` | **24** | ⭐ **0 files claim ownership of the column's mutability**; every hit is a disclaimer |
| `visit.{0,40}opened_at.{0,80}(immutab\|rewrit\|mutab)` | 10 | the disclaimers, verbatim, quoted above |
| `no feature owns its mutability` | 8 files | 542, 543, 544, 554, 555, 556 + 3 HANDOFFs |

**⭐ THE NEIGHBOURS' OWN WORDS, READ BEFORE PICKING:**

- **542's *Open questions* 5** and **554's** and **556's** — quoted in full above.
- **542's *Out of scope*:** the span rule is a `CHECK` on `visit` — **it does not claim the anchor's immutability.**
- **538's, 539's and 533's** disclaimers: each owns a different column of the same table.
- **`specs/le31-a-visit-can-close-before-it-opened-HANDOFF.md`:** *"`visit.opened_at` itself — equally rewritable, and no feature owns its mutability. … The same question applies to `batch.prepared_at` and `shift.opened_at`."* ⭐ **This is the sentence that named all three of today's picks.**

**⭐ THE CANDIDATES THIS PASS REJECTED, AND WHY (recorded so the next pass does not re-probe them):**

| candidate | rejected because |
|---|---|
| `visit.closed_at`'s ordering against `opened_at` | ⭐ **OWNED** — feature **542**, titled for it. |
| `visit.closed_at`'s mutability | ⭐ **OWNED by 542's `CHECK` in spirit, and the ordering is 542's rule.** A separate mutability question for `closed_at` is recorded but **not taken here** — see *Open questions* 4's neighbourhood. |
| `visit.table_id` / `server_id` / `party_size` mutability | ⭐ **OWNED** — features **538**, **539**, **533**. |
| the party triple's `CHECK` | ⭐ **OWNED** — feature **563**. |
| `shift.opened_at` and `batch.prepared_at` mutability | ⭐ **FILED BY THIS SAME PASS** as features **567** and **568**. Different tables. |
| `visit`'s delete guard | ⭐ **recorded, not taken** — feature **564**'s *Open questions* 4 records it and declines it. |
| `stock_entry`'s instant bound / the ledger's order | ⭐ **the 2026-12-03 picks; still unowned, but today's three are stronger and the quota is three.** Recorded so the next pass does not re-probe them. |
| a generic "immutable once written" mechanism | ⭐ **DEFERRED BY RECORDED DEFAULT** — see *Open questions* 5. |
