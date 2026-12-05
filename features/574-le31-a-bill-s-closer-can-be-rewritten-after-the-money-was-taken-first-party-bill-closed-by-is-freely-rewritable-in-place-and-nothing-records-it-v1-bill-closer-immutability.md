# Feature 574 — A bill's closer can be rewritten after the money was taken: `bill.closed_by` is freely rewritable in place, and nothing records it

> **Slug:** `le31-a-bill-s-closer-can-be-rewritten-after-the-money-was-taken` · **HANDOFF:** `specs/le31-a-bill-s-closer-can-be-rewritten-after-the-money-was-taken-HANDOFF.md`

> **Pick C of Daily Research 2026-12-05.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-05 by the parent.**
>
> `backend/app/models.py:169`, verbatim:
>
> ```python
> closed_by: int = Field(foreign_key="app_user.id")
> ```
>
> **⭐ THE COLUMN IS DECLARED WITH A FOREIGN KEY — AND THAT IS NOT THE SAME AS BEING PROTECTED.** Read back from the created database:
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
> STEP 1 create Bill(closed_by=1, paid_at=22:05) -> ACCEPTED id=2
> STEP 1 READBACK the bill's closer == the visit's server? -> True
>
> STEP 2 REWRITE closed_by from user 1 (Ana) to user 2 (Bo)
> STEP 2 RESULT  ACCEPTED — rowcount=1
> STEP 2 READBACK closed_by=2 (now Bo, was Ana)
> STEP 2 READBACK the bill now names a DIFFERENT person as the one who took the money
> STEP 2 READBACK feature 443's comparison (closed_by vs visit.server_id) is now True — and nothing records the change
> ```
>
> **⭐ AND THE CONTROLS PROVE THE GAP IS REAL, NOT AN ARTEFACT.** Executed on 2026-12-05:
>
> ```
> CONTROL 1 — the schema DOES enforce one constraint, so the gap is real:
> STEP 4 first Bill for visit_id=1 -> ACCEPTED
> STEP 4 second Bill for the SAME visit_id -> REJECTED: IntegrityError: UNIQUE constraint failed: bill.visit_id
>
> CONTROL 2 — the declared FK really does bite, when the engine is asked to enforce it:
> Bill(closed_by=9999) -> ACCEPTED; app_user 9999 exists? -> False      [PRAGMA foreign_keys OFF — the default]
> UPDATE bill SET closed_by=9999 (PRAGMA foreign_keys=ON) -> REJECTED: IntegrityError: FOREIGN KEY constraint failed
> ```
>
> **⭐ SO THE TWO CONTROLS SAY SOMETHING PRECISE: the FK is real and it is *not* the defect. The defect is that the FK cannot see a *rewrite from one valid user to another valid user* — and that rewrite is exactly the one that matters.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped file read at the exact line; the mutation executed against the real schema; the result read back; the corpus ownership sweep re-derived by the parent over 1,161 files).

## Goal

Make it impossible to rewrite `bill.closed_by` after the bill has been paid, so that **the one person the bill names as having taken the money cannot be changed afterwards** — and so that feature **443**'s comparison against `visit.server_id` is not defeatable after the fact.

## Scope

**In scope (v1):**

- **One rule: `bill.closed_by` is written once, when the bill is paid, and never rewritten.**
- **A mechanism** that refuses a later `UPDATE` of `bill.closed_by` while leaving every other column's update behaviour untouched.
- **A regression check** that fails on today's `models.py` and passes on the fixed one — ⭐ **executed against the real schema, the same way the parent proved the defect.**
- **A charter note** recording that the bill's closer is fixed at the moment the money was taken.

## Out of scope

- ⭐ **Any change to the *comparison* between `bill.closed_by` and `visit.server_id`.** That is feature **443**'s rule, and **this slice must not re-implement it or change its mechanism.** ⭐ **443 owns *who may close a bill*; this slice owns *whether that name can be changed afterwards*.**
- ⭐ **Any change to the *role policy* — which roles may close a bill at all.** That is feature **403**'s subject (`le31-role-based-bot-allowlist`), and **403 explicitly does not touch `AppUser` or decide which roles may close a bill.** **This slice must not become a role check.**
- ⭐ **Any change to `bill.paid_at`, `bill.total_paid`, `bill.total_due`, `bill.subtotal_items` or `bill.subtotal_tax`.** Features **554**, **532**, **408** and **435** own those. **This slice touches none of them.**
- **Any change to `visit.server_id`.** Feature **539** owns it. **Not touched.**
- **Any change to `order_item.*`, `visit.*`, `batch.*` or `shift.*`.** Features **572**, **573**, **566**, **567**, **568**, **569**, **570** and **571** own those. **This slice touches none of them.**
- **Any new event table, and any general audit-log mechanism.** ⭐ **The recorded default is a narrow rule on one column, not a change-event framework** — see *Open questions* 5.
- **Any change to `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**
- **Any change to `index.html`** (feature **08**'s scope).

## Description

### The defect, as observed on 2026-12-05

**Shape (b) — omission, combined with shape (d) — undefined term.** The schema declares `closed_by` as a *writable column*. Nothing says the bill's closer is a *fact about the past* rather than a value — **so it is a value.**

⭐ **And this one is different from its siblings in a way that matters: the column HAS a foreign key, and the foreign key does not help.**

### Why the foreign key does not solve it

This is the part that makes the defect worth a slice rather than a note, and it is worth stating precisely because it is easy to get wrong:

- **A foreign key constrains the *value* — it does not constrain the *history*.** `FOREIGN KEY(closed_by) REFERENCES app_user (id)` says *"the closer must be a real user."* It says nothing about *"the closer must still be the same user as when the money was taken."*
- **The executed rewrite is between two perfectly valid users.** The parent rewrote `closed_by` from user 1 (Ana) to user 2 (Bo) — **both real, both staff.** No FK anywhere in the world can object to that, because there is nothing wrong with either value *on its own*.
- ⭐ **And the FK is not even enforced on the development database.** Executed: `Bill(closed_by=9999)` → **ACCEPTED**, with `app_user 9999` not existing. With `PRAGMA foreign_keys=ON` the same write is **REJECTED**. ⭐ **Feature 427** owns that switch — but the point stands either way: **the FK's scope is the wrong scope for this defect.** Even fully enforced, it cannot see a rewrite from one valid user to another.

### Why this matters more than "a field can be edited"

**⭐ `bill.closed_by` is the accountability record for the money.** Feature **443**'s own words, verbatim:

> *"**`Bill.closed_by` is the accountability record for the money.** It answers the only question that matters when money is disputed: *'who took this payment?'*"*

**And the executed proof shows exactly that answer being rewritten.** The bill said Ana took the payment; after the rewrite it says Bo took the payment. **Nothing records that it ever said Ana.**

| feature | the rule it implements | the column it reads |
|---|---|---|
| **443** | the bill's closer need not be the visit's server — and who may close | `bill.closed_by` |
| **415** | the bill→visit edge | `bill.closed_by` |
| **532** | the bill's money columns are rewritable after close | `bill.closed_by` (as a sibling) |

⭐ **443's rule is a comparison, evaluated at the moment of the write — and is silently voided by the next write.** Exactly the same shape as the two sibling slices, on an *actor* column rather than an *instant* column.

### The gap this slice is closing, in the corpus's own words

⭐ **The corpus did not overlook this — it recorded it, in three separate places, and deliberately declined to take it.**

Feature **538**'s HANDOFF, verbatim:

> *"**`bill.closed_by`** — the bill's closer can be rewritten, **0** corpus hits for the mutation. **Feature **443** owns the comparison against `visit.server_id`; its own mutability is a separate question, recorded here, not taken.**"*

Feature **539**'s HANDOFF carries the same sentence, verbatim, word for word.

Feature **537**'s HANDOFF, verbatim:

> *"**`bill.closed_by`** — the bill's closer can be rewritten, **0** corpus hits for the mutation. **Feature **443** owns the comparison between it and `visit.server_id`; its own mutability is a separate question, recorded here, not taken.**"*

⭐ **Three HANDOFFs, one sentence, three different feature families — and no feature has ever taken it.**

### The parent-re-derived ownership sweep

Swept by the parent over **1,161 files** (605 `features/*.md` + 556 `specs/*.md`):

| sweep | files | reading |
|---|---|---|
| `closed_by.{0,100}(rewrit\|mutab\|freely)` | 4 | ⭐ **0 of them claim ownership of the column's mutability**; every hit is a disclaimer |
| `closed_by.{0,120}(foreign key\|FK\|dangling\|does not exist\|unenforced)` | 4 | ⭐ **feature 417's own text — and it is the *actor FK* on the ledger, a DIFFERENT column and a DIFFERENT question** |
| a feature **title** whose subject is `closed_by`'s mutability | **0** | ⭐ **no feature claims it** |

⭐ **The distinction between "mentioned" and "owned" is what makes this sweep trustworthy.** A pass that searched only for `closed_by` would have found 57 files and wrongly concluded the area was covered.

### Why this is worth a slice at all, when nothing writes `bill` today

**Because the write paths are coming, and they will not know this column was supposed to be permanent.**

**⭐ The honest statement, which must travel with this contract: no shipped code writes `bill` today.** There is no bills router; `backend/app/routers/` holds only `__init__.py` and `tables.py`. **So the defect is LATENT, not corrupting — no bill row has been corrupted, because no bill row has ever been written by shipped code.** ⭐ **Any contract that implied otherwise would be overstating.**

**But the neighbours that *do* depend on this column are already filed** — **443** (who may close a bill), **415** (the bill→visit edge), **532** (the money columns' rewrite), **403** (the role policy). ⭐ **Each of them will implement a rule that reads `bill.closed_by`, and none of them will notice that the actor can be swapped afterwards — because that is a different question, and each one said so.**

## Data model

**None.** ⭐ **This slice changes no column, no table and no type.** It adds a *rule* about an existing column.

| column | type | change |
|---|---|---|
| `bill.closed_by` | `INTEGER NOT NULL` with a declared FK to `app_user.id` | ⭐ **no type change**; a rule is added |

**The DDL read back from the created database (verbatim) — no `CHECK`, no `TRIGGER`, no immutability mechanism:**

```sql
CREATE TABLE bill (
    id INTEGER NOT NULL,
    visit_id INTEGER NOT NULL,
    subtotal_items NUMERIC(10, 2) NOT NULL,
    subtotal_tax NUMERIC(10, 2) NOT NULL,
    total_due NUMERIC(10, 2) NOT NULL,
    total_paid NUMERIC(10, 2) NOT NULL,
    payment_method VARCHAR(4) NOT NULL,
    paid_at DATETIME,
    closed_by INTEGER NOT NULL,
    PRIMARY KEY (id),
    UNIQUE (visit_id),
    FOREIGN KEY(visit_id) REFERENCES visit (id),
    FOREIGN KEY(closed_by) REFERENCES app_user (id)
)
```

⭐ **Note what the DDL does and does not say.** It says the closer must be a real user (`FOREIGN KEY`). **It says nothing about the closer being the same user tomorrow.** That gap is the whole defect.

## Implementation steps

1. **Extract the defect into a test first.** ⭐ **The regression check must be written so that it fails on today's `models.py`.** The parent proved the defect by executing the mutation against the real schema — **the test should do the same, so that the test and the proof are the same artefact.** ⭐ **A test that greps `models.py` for a string is not enough — the defect is *behavioural*.**
2. **Add the rule.** The mechanism is the implementer's choice and must be recorded:
   - a **trigger** (`BEFORE UPDATE`) — ⭐ **feature 413 is the corpus's mechanism authority for triggers; read it first and use whatever convention it establishes, and do not create a second one.** ⭐ **Features 556, 570, 566, 567 and 568 have all used triggers; read them before choosing.**
   - a **`CHECK` constraint** — ⭐ **read *Open questions* 2 first: a `CHECK` cannot compare against the row's previous value, so a `CHECK` alone may not be able to express "unchanged since it was written".**
   - a **write-path guard** — ⭐ **only if the implementer can show it covers every write path. Today there is no `bill` write path at all, so a write-path guard would be guarding a door that does not exist — ⭐ and it would leave the direct-`UPDATE` hole open.**
3. ⭐ **THE CLOSE MUST KEEP WORKING.** Setting `closed_by` at insert, exactly once, is the legitimate write. ⭐ **This is the single most likely way to implement this slice wrong**, and it is why assertion 2 in the verification protocol exists.
4. **The rule must be narrow.** An `UPDATE` that does **not** touch `closed_by` must be **ACCEPTED** — so that features **532** (the money columns), **534** (the tender method) and **435** (the bill lines) keep working.
5. **Do NOT touch `bill.paid_at`, `bill.total_paid`, `bill.total_due`, `bill.subtotal_items`, `bill.subtotal_tax`, `bill.payment_method` or `bill.visit_id`.**
6. **Do NOT add a role check.** ⭐ **That is feature 403's subject and 443's rule.** This slice changes nothing about *who* may close a bill — only about whether that name can change afterwards.

**Files touched:** `backend/app/models.py` (`class Bill` only — the `__table_args__` entry, if a `CHECK` is chosen), **OR** a trigger module (if 413 establishes the convention), the tests, and `PROJECT_CHARTER.md` (one sentence).

**NOT touched:** `class Visit`, `class OrderItem`, `class Batch`, `class StockEntry`, `class MenuItem`, `class Table`, `class AppUser`, `class DerivedTip`, `class Shift`, `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `index.html`, and every file outside the list above.

⭐ **Features 572 and 573, filed by the same pass, own `order_item`'s kitchen timestamps and `visit.closed_at` respectively. Three slices, three tables, three rules — they must not be merged, and none depends on the other.**

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **The bill's closer is an accountability fact about the money, not a kitchen instruction.**

## Dependencies

| feature | relationship |
|---|---|
| **443** (who may close a bill) | ⭐ **THE DIRECT NEIGHBOUR — and the READER of this column.** 443 owns the *comparison* against `visit.server_id`; **this slice owns the column's immutability.** ⭐ **The three HANDOFFs quoted above are the source of this pick.** ⭐ **If 443 has landed, this slice must extend 443's mechanism rather than create a second one — and must record that the two are different rules.** |
| **415** (the bill→visit edge) | A different question — the *edge*, not the actor's immutability. **Not touched.** |
| **532** (the bill's money columns) | ⭐ **A SIBLING — the same table, different columns.** 532 owns `total_paid`/`total_due`/`subtotal_*`. **This slice owns `closed_by` alone, and must not touch 532's columns.** |
| **534** (the tender method) | ⭐ **A SIBLING — the same table, a different column.** 534 owns `bill.payment_method`'s rewrite. **Not touched.** |
| **435** (the bill lines) | A different question — *which* lines the bill charged. **Not touched.** |
| **417** (the actor FK) | ⭐ **ADJACENT, AND THE IMPLEMENTER MUST KNOW IT.** 417 owns the *missing foreign key* on `StockEntry.by_user_id`. ⭐ **`bill.closed_by` HAS that foreign key — it is one of 417's three "already correct" siblings. This slice must not touch `StockEntry`, and must not re-file what 417 owns.** |
| **403** (the role policy) | ⭐ **A DIFFERENT QUESTION.** 403 owns which chat id maps to which role and what a role may do. ⭐ **This slice must not become a role check.** |
| **554** (the bill's payment instant) | ⭐ **A READER.** 554's rule compares `bill.paid_at` against the visit's span. **Not touched.** |
| **572 / 573** | ⭐ **SIBLINGS FILED BY THIS SAME PASS** — `order_item`'s trio and `visit.closed_at`. **Three slices, three tables.** |
| **541** (the bill→visit edge) | A different question. **Not touched.** |
| **410 / 405** (the business day) | The business-day helper reads the timestamps; **this slice protects who took the money.** Not touched. |
| **427** (SQLite never enables `PRAGMA foreign_keys`) | ⭐ **ADJACENT, AND THE IMPLEMENTER MUST KNOW IT.** On the development database the declared FK is **not enforced** — the executed proof shows `Bill(closed_by=9999)` accepted. ⭐ **But this slice's rule does not depend on the FK being enforced; it must hold on its own.** |
| **413** (database triggers) | ⭐ **THE MECHANISM AUTHORITY if a trigger is chosen.** Read it first. |
| **08** (`features/08-index-mockup.md`) | ⭐ **Not changed** — no UI change. |

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should `bill.closed_by` be immutable, or merely constrained to a valid user?** ⭐ **Recorded default: immutable.** The reason is in *Description* — the executed rewrite was between two *valid* users, so the FK cannot help, and the column's whole purpose is to answer *"who took this payment?"* **after** the fact. ⭐ **The FK already provides the "valid user" half; it does not provide the "the same user" half.**
2. **What mechanism — trigger, `CHECK`, or write-path guard?** ⭐ **Recorded default: the mechanism is the implementer's choice, and it must be recorded in the commit message.** ⭐ **The constraint on the choice is this: a plain SQL `CHECK` evaluates a row's own values and **cannot compare against the row's previous value** — so "unchanged since it was written" is generally **not** expressible as a `CHECK`.** ⭐ **The implementer must read feature 413's trigger conventions and pick accordingly, and must not attempt a `CHECK` that cannot express the rule and then weaken it.**
3. **Should a deliberate correction be possible at all?** ⭐ **Recorded default: no in-place correction. A correction is a new fact, and the mechanism for recording it is out of scope for this slice.** ⭐ **If the owner later decides a bill's closer may be corrected (e.g. the manager took the payment but the waiter recorded it), that is a **recorded amendment**, not an in-place update** — and it would need its own feature. ⭐ **The implementer must not build the amendment mechanism here, and must not leave a loophole.**
4. **Should the rule also cover `stock_entry.by_user_id` and `shift.by_user_id`?** ⭐ **Recorded default: NO — this slice is one column.** ⭐ **`stock_entry.by_user_id` has no FK at all (feature **417** owns that), and `shift.by_user_id` is a different column on a different table. Neither is taken here, and both are recorded so the next pass does not re-probe them.**
5. **Should this be a change-event row rather than a refusal?** ⭐ **Recorded default: a refusal, not an event.** ⭐ **The corpus's own change-event features (538, 539, 531, 537, 550, 534, 536) are for columns whose *new* value is legitimate and must be recorded — a visit can genuinely move to another table, and a waiter can genuinely hand over a table. ⭐ **A bill's closer is different: there is one true answer to "who took this money", and a second one is a **correction**, not an event.** ⭐ **If the owner later wants corrections recorded, that is its own feature — it must not be smuggled in here.**
6. **Does the rule fire on every `UPDATE`, or only on an `UPDATE` that changes `closed_by`?** ⭐ **Recorded default: only on an update that changes `closed_by`.** A rule that rejects every `UPDATE bill` would break features **532**, **534** and **435**, which are all legitimate updates to other columns of the same row. ⭐ **This is the second most likely way to implement this slice wrong.**

## Why this matters

**Because the bill's closer is the only answer LE31 has to "who took this payment?", and it currently is a field rather than a fact.**

The failure mode is not a crash and it is not visible in the moment. It is **visible a week later, in a dispute nobody can settle**: a €140 bill was disputed, the card statement says the payment was taken, and the system names two different people over two weeks — because the name on the row was edited, and nothing recorded the edit.

⭐ **And the failure mode is worse here than in the two sibling slices, for one reason: an instant column can be wrong by a few minutes and nobody notices; an actor column can be wrong about a PERSON.**

- ⭐ **The money's accountability is a person, and it moves.** LE31's charter makes the stock ledger append-only precisely so that it can be trusted later. ⭐ **A bill whose closer can be swapped is the same class of problem, and it is the sharpest instance of it in the corpus: the ledger row at least has a `by_user_id` with no FK, which feature 417 has already named.**
- ⭐ **Feature 443's comparison becomes advisory.** 443's rule — *the bill's closer need not be the visit's server* — exists to make a *discrepancy visible*. **A discrepancy that can be manufactured after the fact is not a discrepancy; it is a number someone typed.**
- ⭐ **The two actor columns now disagree in the most damaging direction.** `visit.server_id` names who served the table; `bill.closed_by` names who took the money. ⭐ **When they disagree, feature 443 says the discrepancy is visible — but only if the disagreement survives.** A rewrite removes it.
- ⭐ **The owner's books stop being reconcilable.** The owner is a one-person operation; when a bill's closer changes and nothing records it, the person answering the customer's question and the person the system names are not the same, and there is no way to say which was true.

⭐ **And the corpus has already seen this exact failure shape on the neighbouring columns.** Features **538** (the visit's table), **539** (the visit's server) and **534** (the bill's tender method) all exist because *"an authoritative fact can be rewritten after the fact"*. ⭐ **Each of them, in its own HANDOFF, wrote down that `bill.closed_by` was *not* taken. This slice is the one the chain was pointing at.**

## Evidence

**First-party, executed on 2026-12-05 by the parent** (`/opt/data/le31-verify-2026-12-05/proof_picks.py`, re-runnable):

- The shipped file read at the exact line: `backend/app/models.py:169`.
- The mutation executed against a throwaway SQLite DB built from the **real** `backend/app/models.py` via `SQLModel.metadata.create_all`.
  - `closed_by` rewritten from user 1 to user 2 — **both real, both staff** → **ACCEPTED**, read back as `closed_by=2`.
- The controls:
  - duplicate `bill.visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`) — the schema does bite on one constraint.
  - `Bill(closed_by=9999)` with `PRAGMA foreign_keys` **OFF** (the SQLite default) → **ACCEPTED**, with `app_user 9999` not existing.
  - the same `UPDATE` with `PRAGMA foreign_keys=ON` → **REJECTED** (`FOREIGN KEY constraint failed`) — **so the FK is real, and its scope is the wrong scope.**
- The constraint census, read back from the created database: **10 tables, 0 `CHECK`, 1 `UNIQUE`, 0 `TRIGGER`.**

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py:158-169` — the `Bill` class, verbatim, including the `closed_by` declaration at line 169.
- `backend/app/models.py:10` — the module docstring: *"All tables have created_at; only mutable ones get updated_at."* ⭐ **The docstring is quoted here only because it shows the author *intended* a temporal discipline that the schema does not express.**

**The corpus sweep (parent-re-derived, 1,161 files: 605 feature contracts + 556 HANDOFFs):**

| sweep | files | reading |
|---|---|---|
| `closed_by.{0,100}(rewrit\|mutab\|freely)` | 4 | ⭐ **0 claim ownership of the column's mutability** |
| `closed_by.{0,120}(foreign key\|FK\|dangling\|does not exist\|unenforced)` | 4 | ⭐ **feature 417's own text — the actor FK on the *ledger*, a different column** |
| a feature **title** whose subject is `closed_by`'s mutability | **0** | ⭐ **no feature claims it** |

**⭐ THE NEIGHBOURS' OWN WORDS, READ BEFORE PICKING:**

- **538's HANDOFF** — *"**`bill.closed_by`** — the bill's closer can be rewritten, **0** corpus hits for the mutation. **Feature **443** owns the comparison against `visit.server_id`; its own mutability is a separate question, recorded here, not taken.**"*
- **539's HANDOFF** — the same sentence, verbatim.
- **537's HANDOFF** — *"its own mutability is a separate question, recorded here, not taken."*
- **443's own body** — *"**`Bill.closed_by` is the accountability record for the money.** It answers the only question that matters when money is disputed: *'who took this payment?'*"*

**⭐ THE CANDIDATES THIS PASS REJECTED, AND WHY (recorded so the next pass does not re-probe them):**

| candidate | rejected because |
|---|---|
| the *comparison* `closed_by` vs `visit.server_id` | ⭐ **OWNED** — feature **443**, titled for it. |
| the *role policy* — who may close a bill | ⭐ **OWNED** — feature **403**. |
| `stock_entry.by_user_id`'s missing FK | ⭐ **OWNED** — feature **417**. |
| `bill.payment_method`'s rewrite | ⭐ **OWNED** — feature **534**. |
| `bill.total_paid` / `total_due` / `subtotal_*`'s rewrite | ⭐ **OWNED** — feature **532**. |
| `visit.server_id`'s mutability | ⭐ **OWNED** — feature **539**. |
| `order_item`'s trio mutability | ⭐ **FILED BY THIS SAME PASS** as feature **572**. Different table. |
| `visit.closed_at`'s mutability | ⭐ **FILED BY THIS SAME PASS** as feature **573**. Different table. |
| `shift.by_user_id`'s mutability | ⭐ **RECORDED, NOT PICKED** — a different column on a different table. **Recorded here so the next pass does not re-probe it.** |
| a generic "immutable once written" mechanism / a generic change-event framework | ⭐ **DEFERRED BY RECORDED DEFAULT** — see *Open questions* 5. |
