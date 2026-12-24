# Feature 622 — The shift's three money columns agree with nothing: `variance` is a free-standing number that need not be `counted_cash − opening_float`, and the owner reads it as *"did we lose money?"*

> **Slug:** `le31-the-shift-s-three-money-columns-agree-with-nothing`  ·  **HANDOFF:** `specs/le31-the-shift-s-three-money-columns-agree-with-nothing-HANDOFF.md`
>
> **Pick A of Daily Brainstorm 2026-12-24.** **FIRST-PARTY — the defect is in LE31's own schema, and it is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-24 by the parent.**
>
> ⭐ **THIS IS A CARRY-OVER, NOT A FRESH FIND.** ⭐ **Feature 613 (the 2026-12-22 pass) recorded this defect and explicitly declined it** — verbatim: *"⭐ **The money relation `variance = counted_cash − opening_float`** — ⭐ **recorded as a first-party defect by the 2026-12-20 pass and NOT yet a feature contract.** ⭐ **It is a *different* mechanism from this slice's (a relation between columns, not the row's survival) and is recorded here so the next pass can pick it."* ⭐ **The corpus pointed at it; this pass takes it.**

`backend/app/models.py`, `class Shift`, verbatim (lines 181–191):

```python
class Shift(SQLModel, table=True):
    """For end-of-shift cash reconciliation."""
    __tablename__ = "shift"

    id: int | None = Field(default=None, primary_key=True)
    opened_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
    closed_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
    opening_float: Decimal = Field(max_digits=10, decimal_places=2)
    counted_cash: Decimal | None = Field(default=None, max_digits=10, decimal_places=2)
    variance: Decimal | None = Field(default=None, max_digits=10, decimal_places=2)
    by_user_id: int = Field(foreign_key="app_user.id")
```

**⭐ THE THREE COLUMNS ARE THREE INDEPENDENT NUMBERS.** The charter's own P1 acceptance criterion, verbatim (`PROJECT_CHARTER.md`, P1 row 48):

> | **P1** | End-of-shift cash reconciliation **computes expected vs counted cash and stores variance**. | `POST /api/shifts/{id}/close` returns variance; `Shift` row updated. |

⭐ **The criterion says *computes* … *and stores variance*.** It names an **arithmetic** and a **stored result**. ⭐ **The shipped schema stores the result and has no arithmetic anywhere** — and the two numbers it is supposed to be computed *from* (`opening_float`, `counted_cash`) are themselves free-standing columns that nothing ties to it.

## Goal

Make **one sentence** true that the charter's P1 row already asserts and the shipped schema does not:

> **A shift's recorded variance is the difference between the cash that was counted and the float it started with — and it cannot be anything else.**

Concretely, four outcomes:

1. **The relation is stated once, in one place.** A named constant or helper holds `variance = counted_cash − opening_float`, and every writer of `variance` calls it. ⭐ **Feature 391's own recorded default for the derived formula lives in one named constant** — this slice must not create a second one, and must not create a second formula.
2. **A variance that disagrees with its own columns is refused.** A write path that accepts `variance ≠ counted_cash − opening_float` is a path that lets the owner's answer to *"did we lose money?"* be wrong.
3. **The `NULL` case is decided.** ⭐ **`counted_cash` is nullable and `variance` is nullable, and the shipped schema allows a shift to carry a variance with no counted cash to compute it from.** The rule must say what a `NULL` counted cash means for the variance.
4. ⭐ **The re-expression is refused.** ⭐ **The same shift can be re-stated as a different shift with the opposite sign**: a €+400 variance against a €500 float is arithmetically identical to a €−400 variance against a €100 float. ⭐ **This is the corpus's own argument, recorded in the 2026-12-20 research report and it is reproduced in *Evidence* below.**

## Scope

**In scope (v1):**

- ⭐ **A rule that `variance` equals `counted_cash − opening_float`**, enforced **at the write path** (the single place a `Shift` is closed), exactly as the corpus's sibling money rules are enforced:
  - the shift-close route computes the variance from the two columns and **writes that value** — a caller-supplied variance is **overwritten or REFUSED**, never stored as given;
  - the refusal/overwrite decision is recorded in the contract's *Open questions*, because the corpus's own precedent (feature 585's HTTP-409 shape, feature 521's *"name the collision in the refusal"*) points at a refusal for a **supplied** value that disagrees.
- ⭐ **THE `NULL` CASE.** ⭐ **A shift whose `counted_cash` is `NULL` has no counted cash and therefore no variance.** The rule must decide whether such a shift may carry a variance at all, and must say so in one sentence. ⭐ **Feature 597 owns `counted_cash`'s *mutability*, not this.**
- ⭐ **THE RE-EXPRESSION RULE.** ⭐ **The sign of the variance is not a free choice.** A negative variance (money missing) and a positive one (money over) are **different facts about the same two columns**, and the rule must make the sign follow from the arithmetic rather than from the writer.
- ⭐ **The `Decimal` discipline.** ⭐ **The charter's §7 quality bar says *money sums use `Decimal` arithmetic* and *`float` never** — the relation is money arithmetic and must be `Decimal` end to end. ⭐ **Feature 411 owns the `Decimal` *precision* guard** (the `NUMERIC(10,2)` coercion) and must not be re-opened.
- **A regression test** that fails on today's schema and passes on the fixed one, and that asserts **all four** directions:
  1. a shift whose columns say `300.00 − 100.00` stores **`200.00`**;
  2. ⭐ **a writer that supplies `0.00` for a shift whose columns say `200.00` is REFUSED** (or overwritten — the recorded default decides);
  3. ⭐ **a shift whose columns say `100.00 − 500.00` stores **`−400.00`**, and a writer cannot supply `+400.00`;
  4. ⭐ **the `NULL` case**: a shift with `counted_cash = NULL` and a variance present is **refused** (or the variance is `NULL`ed — the recorded default decides).
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), **or the implementer must record why it cannot**.

## Out of scope

- ⭐ **THE DERIVATION OF *EXPECTED* CASH.** ⭐ **Feature 391 owns it** — *"Make LE31's **own charter P1 acceptance criterion** satisfiable, and make it satisfiable **from the data**"* — and it owns the `Payment` table, the `Payment.shift_id` edge and the derivation helper. ⭐ **This slice owns only the relation between the three money columns that already exist on `shift`.** ⭐ **Do not create a `Payment` table here; do not re-open 391's Open question 1** (the multi-batch case) **or 391's split-tender exclusions.**
- ⭐ **THE VARIANCE'S *REASON*.** ⭐ **Feature 528 owns it** — *"a nonzero cash variance must carry a reason"*. ⭐ **This slice adds no reason column, no reason enum and no reason code.**
- ⭐ **THE VARIANCE'S OWN MUTABILITY.** ⭐ **Feature 609 owns it** — *"the shift's verdict can be rewritten: `shift.variance` is freely rewritable in place, and nothing records what it was computed from"*. ⭐ **609 owns the *rewrite* of the value; this slice owns the *relation the value must satisfy*.** ⭐ **They are different properties of the same column and they are NOT merged.**
- ⭐ **THE OTHER FIVE COLUMNS' MUTABILITY.** ⭐ **`opened_at` (567), `closed_at` (578), `opening_float` (536), `counted_cash` (597), `by_user_id` (575)** — all owned. ⭐ **This slice does not re-open any of them** — ⭐ **in particular it does not own `opening_float`'s or `counted_cash`'s rewritability, which is precisely why the *relation* must be enforced rather than the columns being frozen.**
- ⭐ **THE SHIFT'S SPAN RULE** (`closed_at` before `opened_at`) — feature **544** owns it. Not re-picked.
- ⭐ **THE SHIFT-CLOSE LIFECYCLE, the close endpoint, the one-open-shift guard and the atomic write.** ⭐ **Feature 426 owns it** — *"the charter names `POST /api/shifts/{id}/close` as P1 and no feature owns it"*. ⭐ **This slice supplies the arithmetic that route calls; it does not build the route.**
- ⭐ **THE BLIND-COUNT ORDERING** (count before expected) — feature **513**. Not re-picked.
- ⭐ **THE SHIFT'S OWN DELETE GUARD.** ⭐ **Feature 613 owns it** (the 2026-12-22 pick). ⭐ **A sibling slice on the same table; not merged.**
- ⭐ **THE TILL'S DENOMINATIONS AND MID-SHIFT MOVEMENTS** — feature **504**. ⭐ **THE INVENTORY VARIANCE** — feature **15** — ⭐ **"cash variance and inventory variance are different subjects that share a word", verbatim from 528.**
- ⭐ **A "shift event" table, or any event mechanism for this rule.** ⭐ **The corpus already owns the event-mechanism family (features 523, 524, 535, 444); a second one for `shift` is a different, larger slice.**
- ⭐ **THE `Payment` TABLE'S OWN DELETE GUARD.** ⭐ **Feature 609 records it as *"the `Payment` table does not exist yet (feature 391 creates it), so there is nothing to guard today"*.** ⭐ **A recorded default; not pickable.**
- **Any endpoint, any router, any new table, any Python file beyond the service helper this slice names.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`; the prod-migration step is **recorded as known debt**.
- **`PROJECT_CHARTER.md`** — the owner's document.

## Description

⭐ **THE PARENT'S EXECUTION (2026-12-24).** Against LE31's real schema, built with `SQLModel.metadata.create_all` on a throwaway SQLite file (`/opt/data/le31-brainstorm-2026-12-24-scripts/probe_a_shift_variance.py`, **12 checks, 0 failures**, re-runnable, exit code load-bearing):

- The `shift` DDL, as created:
  ```
  CREATE TABLE shift (
    id INTEGER NOT NULL, opened_at DATETIME, closed_at DATETIME,
    opening_float NUMERIC(10, 2) NOT NULL,
    counted_cash NUMERIC(10, 2),
    variance NUMERIC(10, 2),
    by_user_id INTEGER NOT NULL,
    PRIMARY KEY (id), FOREIGN KEY(by_user_id) REFERENCES app_user (id))
  ```
  ⭐ **No `CHECK`. No trigger. `PRAGMA foreign_keys = 0`.**
- Seeded **three shifts, each on its own row** (⭐ **one INSERT per row, so a `UNIQUE` refusal cannot fire and lose rows**), then read back:

  | id | `opening_float` | `counted_cash` | `variance` | `counted − float` | relation holds? |
  |---|---|---|---|---|---|
  | 1 | 100.00 | 300.00 | **200.00** | 200.00 | ✅ yes |
  | 2 | 100.00 | 300.00 | **0.00** | 200.00 | ❌ **no** |
  | 3 | 500.00 | 100.00 | **400.00** | −400.00 | ❌ **no — sign-flipped** |

- ⭐ **SHIFT 2 IS THE FINDING IN ONE ROW.** ⭐ **Same float, same counted cash, `variance = 0.00`.** ⭐ **The two columns say the till was €200 up; the recorded verdict says the till was exactly right. Nothing refused it, because nothing is there to refuse it.**
- ⭐ **SHIFT 3 IS THE RE-EXPRESSION, MEASURED.** ⭐ **Shift 1 records `float 100 → counted 300 → variance +200`; shift 3 records `float 500 → counted 100 → variance +400`, where the columns say `−400`.** ⭐ **A €400 *short* is recorded as a €400 *over*, and no rule distinguishes them.**
- **`UPDATE shift SET variance = 999999.99 WHERE id = 1`** → ⭐ **ACCEPTED.** ⭐ **The probe asserts the value actually moved (it read 999999.99, not 200.00) — the "state moved" assertion, so this is a measurement and not a stub artefact.**
- ⭐ **`counted_cash IS NULL AND variance IS NOT NULL` → 1 row.** ⭐ **A shift can carry a €42.00 variance with no counted cash to compute it from.**
- ⭐ **SCHEMA CENSUS FROM THE CREATED DATABASE:** **10 tables**, **0 triggers**, **0 tables carrying a `CHECK`**, **0 unique indexes**.

⭐ **THE CORPUS-WIDE OWNERSHIP RE-DERIVATION (parent-run, 2026-12-24, over all 1,272 corpus files).** ⭐ **The unit is the RELATION, not the word *variance*** — ⭐ **feature 391 owns the *derivation*, 528 owns the *reason*, 609 owns the *mutability*, 426 owns the *close lifecycle*, 513 owns the *count ordering*, 536/567/575/578/597 own the *five other columns*, and 544 owns the *span*.** ⭐ **None of them owns the relation between the three money columns that already exist.** Two patterns are decisive:

- ⭐ *"`counted_cash` … minus … `opening_float`"* → **0 files.**
- ⭐ *"the relation … variance"* and *"variance relation"* → **0 files.**

⭐ **And the corpus's own hand-off, twice.** Feature 613's *Out of scope* and *Adjacent work* both carry the entry, and feature 613's text says explicitly that it *"does NOT adopt it, and it must not: the three columns are freely writable and independent, so the relation is a **separate** defect from the row's deletion."* ⭐ **The corpus deliberately left the relation open.**

⭐ **AND THE 2026-12-20 RESEARCH PASS ALREADY PROVED IT, AS A `defer`.** ⭐ **Pick B of the 2026-12-20 report, verbatim:** *"⭐ **So `variance` is a number a client may write. `variance` is not derived from `counted_cash − opening_float`; it is a third independent number that a writer supplies.**"* ⭐ **And, verbatim from the same report:** *"⭐ **None of the three owns the *relation* `variance = counted_cash − opening_float`**"* — where *the three* are features **504**, **15** and **557**.** ⭐ **This slice is that `defer`, now a contract.**

## Data model

**No schema change is required by this slice's core rule**, and that is deliberate. ⭐ **The rule is a *write-path* rule.**

⭐ **Why it cannot be a `CHECK`:** a `CHECK` on `shift` can compare a row's own columns to each other — and for THIS relation that is in fact expressible — ⭐ **but the corpus's sibling money rules established the pattern anyway, and the reason is the *NULL* case and the *writer-supplied* case:** ⭐ **a `CHECK` evaluates to `UNKNOWN` on a `NULL` and therefore PASSES** (⭐ **the SQL three-valued-logic trap, and the charter's own rule says *"check the NULL case of every SQL rule LE31 writes"*), ⭐ **and a `CHECK` cannot refuse a value that is *supplied* — it can only refuse a row that is *stored*.** ⭐ **So the `CHECK` is the wrong mechanism for the *writer-supplied* half, and this slice's rule is primarily about the writer.**

⭐ **The service helper this slice adds — at the path the existing HANDOFFs already name, `backend/app/services/shift_service.py`** (the directory **does not exist** and must be created; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape):

```python
# backend/app/services/shift_service.py
from decimal import Decimal

def compute_variance(opening_float: Decimal, counted_cash: Decimal | None) -> Decimal | None:
    """The charter's arithmetic, in one place. Decimal end to end (charter §7)."""
    if counted_cash is None:
        return None            # no counted cash -> no variance (see Open questions 3)
    return (counted_cash - opening_float).quantize(Decimal("0.01"))

def variance_is_permitted(opening_float: Decimal, counted_cash: Decimal | None,
                           supplied: Decimal | None) -> tuple[bool, str]:
    """Return (permitted, reason). The reason names the shift when refused."""
    expected = compute_variance(opening_float, counted_cash)
    if expected is None:
        if supplied is None:
            return True, ""
        return False, "no counted cash has been recorded, so this shift has no variance"
    if supplied is None:
        return False, "the shift has counted cash and therefore has a variance"
    if supplied != expected:
        return False, (
            f"variance {supplied} does not equal counted_cash - opening_float "
            f"({counted_cash} - {opening_float} = {expected})")
    return True, ""
```

⭐ **The arithmetic is the charter's, verbatim: `counted_cash − opening_float`** — ⭐ **and it is NOT the same arithmetic as feature 391's, which derives *expected cash* from `Payment` rows.** ⭐ **The two must live in different helpers with different names; the implementer must not conflate them, because 391's is a multi-table derivation and this one is a single-row subtraction.** ⭐ **Feature 391's recorded default — *"the formula lives in one named constant so the decision can be changed in one place"* — is about 391's formula and does not license this slice to write a second constant for a second formula.**

**Data model — what is NOT changed:**

- `shift` keeps its seven columns. ⭐ **No column is added, renamed or dropped.**
- ⭐ **No `CHECK` is added** — ⭐ **for the two reasons given above (the `NULL` case and the writer-supplied case), and because the corpus's sibling money rules are all write-path rules.**
- ⭐ **No trigger is added** — ⭐ **the schema has **0** triggers today and adding one would be a new mechanism, not a new rule** (⭐ **and feature 413 owns the trigger vocabulary and records the dev/prod divergence honestly**).

## Implementation steps

1. **Write the regression test first.** It must fail on today's schema and pass on the fixed one, and it must assert **all four** directions listed in *Scope*.
2. ⭐ **Supply the two helpers** at `backend/app/services/shift_service.py` — `compute_variance` and `variance_is_permitted`. ⭐ **One module, two functions, callable from the write path and from the test.**
3. ⭐ **DO NOT re-implement feature 426's shift-close route.** ⭐ **426 owns the route, the one-open-shift guard and the atomic write.** ⭐ **This slice supplies the arithmetic that route calls.** ⭐ **If 426 lands first, re-run this slice's test — 426 changes the same moment.**
4. ⭐ **DECIDE AND RECORD THE `NULL` CASE** (Open questions 3). ⭐ **Do not let a `NULL` `counted_cash` carry a variance, and do not let a non-`NULL` `counted_cash` carry no variance — pick one, write it down, and implement exactly that.** ⭐ **The default recorded in *Open questions* 3 is the first; the implementer must not widen the decision.**
5. ⭐ **THE SUPPLIED-VALUE HALF.** ⭐ **A writer that supplies a `variance` which disagrees with the columns is REFUSED, with the two numbers in the message** (⭐ **feature 521's *"name the collision in the refusal"* and feature 585's HTTP-409 shape are the precedents**). ⭐ **A writer that supplies the *correct* value is accepted — ⭐ **so the rule does not force every caller to compute the variance itself.**
6. ⭐ **THE SIGN IS NOT A CHOICE.** ⭐ **A negative variance must be storable and must be storable as a negative number** — ⭐ **the corpus's own `StockReason` sign rule (feature 432) and the `variance` vocabulary of feature 528 both presuppose that a nonzero variance can be either sign.** ⭐ **The implementer must not clamp a negative variance to zero, and must not refuse it.**
7. ⭐ **THE DECIMAL DISCIPLINE.** ⭐ **Use `Decimal` end to end; `float` never** (charter §7). ⭐ **Feature 411 owns the *precision* guard — read it, and record whether this slice's test can rely on it.**
8. ⭐ **RECORD THE INTERACTION WITH 391 IN THE COMMIT MESSAGE.** ⭐ **391 owns `expected cash` and the `Payment` table; this slice owns the single-row relation between two columns of `shift`.** ⭐ **When 391 lands, the shift-close route will have BOTH an expected-cash figure and a counted figure — and the implementer must record which one the variance is computed against.**
9. ⭐ **RECORD THE DECISION IN THE FEATURE AND THE HANDOFF** — the charter is the owner's document and is **not** edited by this slice.

## Telegram interaction

**None.** ⭐ **This is a schema-and-service-rule slice: no bot command, no waiter screen change, no owner surface.** ⭐ **The refusal message is produced by the service helper and reaches the owner through whatever surface closes the shift** — ⭐ **feature 426's close route is the caller, and this slice does not build it.**

## Dependencies

- ⭐ **Feature 613** (`le31-a-shift-can-be-deleted-and-the-cash-reconciliation-goes-with-it`) — ⭐ **the feature that RECORDED this defect and declined it.** ⭐ **Read it FIRST.** ⭐ **It names the relation verbatim in both its *Out of scope* and its *Adjacent work*, and its Out of scope says *"the three columns are freely writable and independent, so the relation is a **separate** defect from the row's deletion"* — ⭐ **that sentence is this slice's licence to exist.**
- ⭐ **Feature 391** — the *derivation* of expected cash, the `Payment` table and the `Payment.shift_id` edge. ⭐ **Must not be re-opened.** ⭐ **Its *Out of scope* says *"Removing `Shift.variance`. It is a legitimate **stored result** — the charter says … **stores variance** … The defect is not that it is stored; the defect is that **nothing computes it and nothing says what it was computed from**."* ⭐ **This slice answers the second half of 391's sentence: it says what it was computed from.**
- ⭐ **Feature 609** — `shift.variance`'s own mutability. ⭐ **Must not be re-opened.** ⭐ **This slice owns the *relation the value must satisfy*; 609 owns the *rewrite of the value*.**
- ⭐ **Feature 528** — the variance's reason. ⭐ **Must not be re-opened.**
- ⭐ **Feature 426** — the shift-close route, the one-open-shift guard, the atomic write. ⭐ **This slice supplies the arithmetic it calls.**
- ⭐ **Feature 597** (`counted_cash`) and **536** (`opening_float`) — the two columns' own mutability. ⭐ **Read them; do not re-open them.**
- ⭐ **Feature 411** — the `Decimal` precision guard. ⭐ **Read it.**
- ⭐ **Feature 432** — the ledger's reason/sign coherence rule, as the precedent for *a sign that follows from the arithmetic*.
- ⭐ **Feature 521** and **585** — the refusal shape and the HTTP-409 precedent.
- ⭐ **Feature 544** — the shift's span rule. ⭐ **Read it; do not re-open it.**
- ⭐ **THE 2026-12-20 RESEARCH REPORT** (`/opt/data/le31-daily-research-2026-12-20.md`, Pick B) — ⭐ **the first-party proof this slice carries forward, quoted verbatim in *Description*.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. ⭐ **Should a caller-supplied `variance` be REFUSED when it disagrees, or OVERWRITTEN with the computed value?** ⭐ **Recorded default: REFUSED, with the numbers in the message.** ⭐ **The reason is feature 521's discipline (*"the operator must be told what is missing"*) and feature 585's HTTP-409 shape — ⭐ **a silent overwrite would leave the owner believing a number the system disagreed with, which is the very defect this slice removes.** ⭐ **The implementer must implement the refusal, not the overwrite.**
2. ⭐ **Should `variance` be REMOVED and derived on read, the way feature 374 removes `Batch.qty_remaining`?** ⭐ **Recorded default: NO — keep the stored column.** ⭐ **The reason is feature 391's own words, verbatim: *"Removing `Shift.variance`. It is a legitimate **stored result** — the charter says … **stores variance**."* ⭐ **This slice makes the stored result *true*; it does not remove it.**
3. ⭐ **What does a `NULL` `counted_cash` mean for the variance?** ⭐ **Recorded default: a shift with no counted cash has NO variance — `variance` is `NULL` alongside it, and a supplied variance in that state is REFUSED.** ⭐ **The reason is the charter's own arithmetic — *you cannot subtract from a number that was never counted* — and the corpus's SQL three-valued-logic rule: a `CHECK` comparing a `NULL` would evaluate to `UNKNOWN` and **PASS**, so the `NULL` case must be handled in the write path explicitly.** ⭐ **Feature 597 owns `counted_cash`'s *mutability*; it does not own this decision.**
4. ⭐ **Should the shift-close route WRITE the variance, or should the caller pass it?** ⭐ **Recorded default: the route writes it, from the two columns; a caller-supplied value is a *check*, not the source.** ⭐ **The reason is feature 391's *"one transaction, same arithmetic"* discipline and the corpus's *"a derived value that can be typed is a manual value"*.** ⭐ **The implementer must not let two code paths compute the variance.**
5. ⭐ **Does the rule apply to a shift that is still open (`closed_at IS NULL`)?** ⭐ **Recorded default: NO — the relation is checked **at close**, when the cash is counted.** ⭐ **The reason is feature 426's close lifecycle: an open shift has no counted cash yet, and feature 513's blind-count ordering.** ⭐ **An open shift may carry a `NULL` `counted_cash` and a `NULL` `variance` — that is not a violation.**
6. ⭐ **Should this become a corpus-wide "every stored derived value is checked against its inputs" policy?** ⭐ **Recorded default: NO — this slice is the `shift` table's three money columns only.** ⭐ **The reason is feature 613's own recorded default — *"the three columns are freely writable and independent, so the relation is a **separate** defect from the row's deletion"* — ⭐ **and the corpus's sibling slices (613 for the row's deletion, and this pass's picks B and C for the ledger row's own pointers) each carry the same recorded default, and the three must AGREE on the shape.**

## Why this matters

⭐ **THE CHART'S OWN ACCEPTANCE CRITERION IS THE THING THAT DOES NOT HOLD.** The charter's P1 row says *"End-of-shift cash reconciliation **computes expected vs counted cash and stores variance**"* and the acceptance criterion is *"`POST /api/shifts/{id}/close` returns variance; `Shift` row updated."* ⭐ **The criterion is satisfied by the *shape* — a `variance` column exists and a `Shift` row is updated — while the *substance* — that the number is the difference between two counted numbers — holds for nothing.**

⭐ **THE OWNER'S ONLY QUESTION ABOUT A SHIFT IS ABOUT MONEY.** A manager opening the shift record asks one thing: *"did we lose money?"* ⭐ **The answer is `variance`.** ⭐ **But `variance` is a free-standing column: the same shift, with the same float and the same counted cash, can carry `200.00` or `0.00`, and nothing in the schema knows which is true.** ⭐ **The two numbers that would make the answer trustworthy are right there in the row, and they are not compared to it.**

⭐ **THE FAILURE IS THE EXPENSIVE KIND: IT IS INVISIBLE AND IT IS ABOUT MONEY.** ⭐ **A wrong price shows up on the till. A wrong stock count is caught by the next count. ⭐ **A wrong variance is caught by nothing at all — because the two columns that would expose it are also free-standing, and the owner has no independent figure to compare against.** ⭐ **The shift's whole purpose is to be the *record* that the till was reconciled; when the verdict is a free-standing number, the shift records a claim, not a reconciliation.**

⭐ **AND THE RE-EXPRESSION IS THE SHARP END.** ⭐ **A €400 *short* recorded as a €400 *over* is not a rounding error; it is the difference between a theft investigation and a nothing-burger.** ⭐ **And because `opening_float` and `counted_cash` are themselves rewritable (features 536 and 597), the same shift can be re-stated as a different shift with the opposite sign — ⭐ **which is exactly what the 2026-12-20 pass measured and recorded as a `defer`, and exactly what the corpus's own feature 544 already did for the *timestamps*.**

⭐ **THIS IS THE SECOND TIME THE CORPUS HAS CIRCLED THIS EXACT SHAPE.** ⭐ **The 2026-12-20 pass found it and filed it as a `defer` in a research report; ⭐ **the 2026-12-22 pass (feature 613) found the same defect again, proved it by execution, and deliberately declined it because it was a *different* mechanism from its own slice. ⭐ **It has now been recorded twice, proved twice, and filed zero times.** ⭐ **A defect that the corpus can name, prove, and hand over — and does — is a defect whose absence of a contract is a bookkeeping failure, not a discovery problem.** ⭐ **This slice closes it.**

## Evidence

- ⭐ **THE EXECUTION:** `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_a_shift_variance.py`, run against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file. ⭐ **12 checks, 0 failures.** ⭐ **The probe is re-runnable and its exit code is load-bearing.**
- ⭐ **A PROBE BUG WAS FOUND AND FIXED IN THE PROBE, NOT IN THE FINDING:** ⭐ **the first run compared a `Decimal` against the `float` that `sqlite3` returns for a `NUMERIC` column, and reported a FAIL for an UPDATE that had in fact been ACCEPTED.** ⭐ **The fix compares numerically and adds an explicit *"the UPDATE actually changed the row"* assertion — the *"the state moved"* guard, so the verdict cannot be a type artefact.** ⭐ **After the fix the check count is **12** and the failure count is **0** — the same shape of probe repair the corpus records elsewhere.**
- ⭐ **THE RAW FETCHES:** `/tmp/le31-brainstorm-2026-12-24/` (70 files / 6,051,545 bytes, re-derived by the parent from disk: `gh/` 50 / 5,176,167 B, `openalex/` 6 / 757,534 B, `hn/` 12 / 58,152 B, `ph/` 1 / 43,957 B, ROOT 1 / 15,735 B; **helper scripts live OUTSIDE the raw tree** at `/opt/data/le31-brainstorm-2026-12-24-scripts/`). ⭐ **The anti-fabrication canary returns 0 non-zero matches over every raw file.** ⭐ **ScienceDirect was NOT attempted (blocked on this VPS).**
- ⭐ **THE CORPUS'S OWN PROOF, CARRIED FORWARD:** the 2026-12-20 research report (`/opt/data/le31-daily-research-2026-12-20.md`, Pick B) quotes `aryadwiputra/point-of-sales` for the *cashier-shift reconciliation* pattern and records the first-party gap verbatim: *"⭐ **So `variance` is a number a client may write. `variance` is not derived from `counted_cash − opening_float`; it is a third independent number that a writer supplies.**"* ⭐ **This contract uses that measurement as corroboration and re-proves it independently on 2026-12-24 against the shipped schema.**
- **The corpus reads:** feature **613** (the hand-off, and the row's delete guard), **391** (the derivation), **609** (the variance's mutability), **528** (the reason), **426** (the close lifecycle), **513** (the blind-count ordering), **536 / 567 / 575 / 578 / 597** (the five other columns), **544** (the span), **411** (the `Decimal` precision), **432** (the sign-coherence precedent), **521 / 585** (the refusal shape), **504 / 15** (the other two variances).
- ⭐ **THE PARENT'S OWN OWNERSHIP RE-DERIVATION** on 2026-12-24, over the whole corpus (**1,272 files**): ⭐ *"the relation … variance"* → **0 files**; ⭐ *"`counted_cash` … minus … `opening_float`"* → **0 files**; ⭐ *"variance relation"* → **0 files**. ⭐ **The 39 files matching a looser *variance must/should/always* pattern are every one of them a *neighbour's* mention of a *different* rule** — 391's derivation, 528's reason, 609's mutability, 544's span, 597's counted cash, 536/567/578's other columns, 450/517's bill-side money, 513's ordering — ⭐ **not one of them is about the relation.**
- ⚠️ **POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in `/opt/data/le31-verify-venv-2026-12-10`) — ⭐ **every Postgres row is proved from the DDL rendering and dialect behaviour, not a live round trip, and this contract says so rather than implying a live test.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The derivation of *expected* cash** — feature **391** owns it (the `Payment` table, the `Payment.shift_id` edge, the derivation helper). ⭐ **Not re-picked.**
- ⭐ **The variance's *reason*** — feature **528** owns it. ⭐ **Not re-picked.**
- ⭐ **The variance's own mutability** — feature **609** owns it. ⭐ **Not re-picked.** ⭐ **This slice owns the *relation*, not the *rewrite*.**
- ⭐ **The shift-close lifecycle, the close endpoint, the one-open-shift guard, the atomic write** — feature **426** owns it. ⭐ **Not re-picked.**
- ⭐ **The blind-count ordering** — feature **513** owns it. ⭐ **Not re-picked.**
- ⭐ **`shift.opened_at` / `closed_at` / `opening_float` / `counted_cash` / `by_user_id`** — features **567 / 578 / 536 / 597 / 575** own them. ⭐ **All owned; recorded here so a later pass does not re-derive them.**
- ⭐ **The shift's span rule** — feature **544** owns it. ⭐ **Not re-picked.**
- ⭐ **The shift's own delete guard** — ⭐ **feature 613** owns it (the 2026-12-22 pick). ⭐ **A sibling slice on the same table; not merged.**
- ⭐ **The till's denominations and mid-shift movements** — feature **504**. ⭐ **The inventory variance** — feature **15**. ⭐ **Not re-picked.**
- ⭐ **The `Payment` table's own delete guard** — ⭐ **feature 609 records it as *"the `Payment` table does not exist yet (feature 391 creates it), so there is nothing to guard today"*.** ⭐ **A recorded default; not pickable.**
- ⭐ **The `Decimal` precision guard** — feature **411**. ⭐ **Not re-picked.**
- ⭐ **THE LEDGER ROW'S OWN POINTERS** — ⭐ **THIS PASS'S PICK B (feature 623) and PICK C (feature 624).** ⭐ **Sibling slices on a different table; not merged.**
