# Feature 612 — A tip can be deleted on its own, and a paid bill is left with no tip: the `derived_tip` row's own delete is guarded by nothing

> **Slug:** `le31-a-tip-can-be-deleted-on-its-own`  ·  **HANDOFF:** `specs/le31-a-tip-can-be-deleted-on-its-own-HANDOFF.md`
>
> **Pick A of Daily Brainstorm 2026-12-22.** **FIRST-PARTY — the defect is in LE31's own schema, and it is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-22 by the parent.**

`backend/app/models.py`, `class DerivedTip`, verbatim (lines 174–180):

```python
class DerivedTip(SQLModel, table=True):
    """Computed on bill close: tip = total_paid − (subtotal_items + subtotal_tax)."""
    __tablename__ = "derived_tip"

    bill_id: int = Field(foreign_key="bill.id", primary_key=True)
    amount: Decimal = Field(max_digits=10, decimal_places=2)
    formula_version: str = "v1"
```

**⭐ THE LAYER LENS: THE RULE EXISTS AT THE PARENT LAYER AND IS SILENT AT THE CHILD LAYER.**

Feature **586** (*"A paid bill can exist with no tip at all…"*, by subject — see *Adjacent work*) owns the **`bill` → `derived_tip` edge**. Its Goal, verbatim:

> *"Make the **`bill` → `derived_tip` edge mean one thing**: *a bill that has been paid has exactly one tip, that tip belongs to that bill, and that bill cannot be deleted while the tip points at it."*

⭐ **That sentence contains THREE rules.** Two of them are 586's. **The third — *"a bill that has been paid has exactly one tip"* — is a rule about the TIP's existence, and 586's own Scope never states how the tip row itself is protected.**

⭐ **THE CORPUS NAMED THE STATE AND NEVER GUARDED IT.** Feature **586**'s own outcome table, verbatim:

> | bill (paid, €22.00), **no** `derived_tip` | *nothing* — the absence is indistinguishable from "the tip was never computed" **and from "the tip was deleted"** |

⭐ **586 names *"the tip was deleted"* as one of the states a paid bill must not be in — and no rule in 586, and no rule anywhere in the corpus, prevents it.**

⭐ **AND 586 ITSELF SAYS THAT DESTROYING THE MONEY RECORD IS THE DEFECT — BUT ONLY AS A CONSEQUENCE OF THE PARENT'S DELETE.** 586's Scope, verbatim:

> *"a cascade would **silently delete the tip**, which is **the same defect as the surviving tip** — it destroys the money record instead of leaving it dangling."*

⭐ **So 586 already names *"destroys the money record"* as a defect to prevent. It does so for the CASCADE path. The tip row's OWN delete destroys the same money record, is not a cascade, and is unguarded.**

## Goal

Make the **`derived_tip` row's own deletion** mean one thing: **a tip row that records a paid bill's tip may not be deleted while its bill remains paid** — because deleting it recreates, by a second and independent route, the exact state feature 586 says must be impossible: *a paid bill with no tip.*

Concretely, four outcomes:

1. **A `derived_tip` row whose bill is paid may not be deleted.** The delete is **refused**, not cascaded and not ignored.
2. **A `derived_tip` row whose bill is unpaid may be deleted** — so an abandoned computation is not stuck forever. ⭐ **This mirrors 586's recorded default for the bill**, and the same trap applies: a rule that refuses *every* tip delete would make a tip row that was written in error undeletable.
3. **The tip is recomputable, not merely deletable.** ⭐ **Because the tip is *derived*, the right response to "the tip row is wrong" is to **recompute** it — but nothing in LE31 can recompute it today, and the corpus's vocabulary for recomputation does not exist.** ⭐ **`grep -rlE "recomput\w+ the tip" features/ specs/` returns **0 files**.**
4. **The rule is written down**, in one place, so the next implementer does not have to infer it.

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, P0 row 47):

> | **P0** | Waiter can close a bill; tip is **derived** as `total_paid − subtotal_items − subtotal_tax`. | `tip` field appears on `DerivedTip` row; never manually entered. |

⭐ **The acceptance criterion is *"never manually entered"* — and the tip row today can be removed by hand, silently, with no record and no refusal.** ⭐ **A derived value that can be deleted by hand is a manual value with extra steps.**

## Scope

**In scope (v1):**

- **A rule that the `derived_tip` row's own deletion is guarded**, mirroring the shape of the sibling guards the corpus already owns:
  - a `derived_tip` whose `bill` is **paid** (`total_paid > total_due`) → the delete is **REFUSED**;
  - a `derived_tip` whose `bill` is **not paid** → the delete is **ACCEPTED**;
  - the refusal **names the bill** it is protecting, ⭐ **exactly as 586's Open question 4 requires for its own refusal** (*"the operator … must be told *what is missing*, not merely that the operation failed"*).
- ⭐ **THE RECOMPUTATION PATH.** A refused delete must leave the operator with a way forward: **the tip is recomputed from the bill's own columns, by the same arithmetic the charter names**, and the recomputation is **idempotent** — running it twice produces the same row. ⭐ **This is the same *"one transaction, same arithmetic"* discipline 586's Open question 3 records** for the write path.
- **A regression test** that fails on today's schema and passes on the fixed one, and that asserts **all three** directions:
  - deleting the tip of a **paid** bill is **refused**;
  - deleting the tip of an **unpaid** bill is **accepted**;
  - a recomputation of a paid bill's tip produces **exactly one** row and the **same** amount.
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), **or the implementer must record why it cannot**.

## Out of scope

- ⭐ **The `bill` → `derived_tip` edge itself.** Feature **586** owns it — the bill's own delete guard, the edge's completeness, and the `ondelete` clause. ⭐ **This slice does not re-open 586 and must not re-implement its bill-side rule.** ⭐ **But see *Dependencies* — 586's rule and this one are the same shape at two tables, and they must agree.**
- **The tip's *amount* and the formula that produces it.** Feature **457** owns the amount's enforcement against its own formula; features **05 / 415 / 420** own what the tip *means* (tendered vs received). ⭐ **This slice owns the row's DELETION, not the arithmetic.**
- **`DerivedTip.bill_id`'s mutability** (re-pointing a tip at another bill). Feature **577** owns it. ⭐ **577 owns the column's *mutability*; this slice owns the row's *deletion*.** They are different properties of the same table and they are **not merged**.
- **`DerivedTip.formula_version`'s membership constraint.** Feature **589** owns the free-text version string; feature **535** owns the version's mutability and its change event. ⭐ **Not bundled.**
- ⭐ **The `visit` → `bill` edge, the `visit`'s delete guard, the `bill`'s own delete guard, and the `order_item`'s delete guard.** Features **579**, **586**, **579** and **610** respectively. ⭐ **Recorded here so a later pass does not re-derive them.**
- ⭐ **The `shift` table's own delete guard.** ⭐ **That is THIS PASS'S PICK B (feature 613)** — a sibling slice, a different table, and **not merged.**
- ⭐ **The `table_` table's own delete guard.** ⭐ **That is THIS PASS'S PICK C (feature 614)** — a sibling slice, a different table, and **not merged.**
- **A new "tip event" table, an audit table, or a tombstone column on `derived_tip`.** ⭐ **586 explicitly forbids a second event mechanism for this table** (feature 535 owns the version-change event table). ⭐ **The recomputation path in *Scope* is a SERVICE helper, not a new table.**
- **Any endpoint, any router, any new table, any Python file beyond the service helper this slice names.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`; the prod-migration step is **recorded as known debt**.
- **`PROJECT_CHARTER.md`** — the owner's document.

## Description

⭐ **THE PARENT'S EXECUTION (2026-12-22).** Against LE31's real schema, built with `SQLModel.metadata.create_all` on a throwaway SQLite file (`/opt/data/le31-brainstorm-2026-12-22-scripts/probe_a_tip_delete.py`, **11 checks, 0 failures**, re-runnable, exit code load-bearing):

- Seeded: a `bill` with `total_due = 48.00`, `total_paid = 52.00`, and a `derived_tip` of `4.00` — **exactly the charter's arithmetic** (`52.00 − 40.00 − 8.00 = 4.00`).
- `DELETE FROM derived_tip WHERE bill_id = 1` → **rowcount = 1 — ACCEPTED.**
- Read back on a **fresh connection**: `bill` **present**, `total_paid = 52.00`, `tip_rows = 0`, `bill_rows = 1`.
- ⭐ **THE DEFECT: a PAID bill now has NO tip** — the state 586's own outcome table says must be impossible, and 586's own Outcome table lists as *"nothing"* what happens.

⭐ **THE MEASUREMENT IN THE OTHER DIRECTION.** The same probe also deleted the **bill** that had a tip → **rowcount = 1, ACCEPTED.** ⭐ **This is not a criticism of 586: 586 is a CONTRACT, and the shipped schema carries no guard in either direction.** ⭐ **The probe therefore measures a *shipped-schema* fact, and it shows that the CHILD row's delete is unguarded in the same way the parent's is — but the parent's is *owned by a contract that says it must be fixed*, and the child's is owned by nothing.**

⭐ **THE SCHEMA CENSUS (same probe):**

- `derived_tip` columns: `['bill_id', 'amount', 'formula_version']` — ⭐ **no `deleted_at`, no `is_deleted`, no `voided_at`.**
- ⭐ **Triggers across the whole schema: `0`.** ⭐ **Nothing in LE31's schema can refuse a delete.**
- ⭐ **Tables containing a `CHECK`: `0`.** ⭐ **And a `CHECK` could not express this rule anyway — it must compare a row against a row in another table** (586's Implementation step 6 says so for the same edge).
- ⭐ **NEGATIVE CONTROL: `PRAGMA foreign_keys` = `0`** in the default engine — the declared foreign key on `derived_tip.bill_id` does **not** fire. ⭐ **Feature 427 owns the pragma.**

⭐ **THE CORPUS-WIDE OWNERSHIP RE-DERIVATION (parent-run, 2026-12-22, over 1,251 corpus files).** The delete-guard concept is owned **per table**: `menu_item` (522), `stock_entry` (470), `app_user` (464), `visit` (579), `bill`/`derived_tip` (586), `order_item` (610, 2026-12-21), `batch` (611, 2026-12-21).

⭐ **⭐ BUT THE CLAIM MUST BE READ BY SUBJECT, NOT BY NUMBER — AND WHEN IT IS, IT NAMES A GAP.**

- Feature **610**'s and **611**'s own text, verbatim: *"the delete-guard concept is owned **per table** — `menu_item` (522), `stock_entry` (470), `app_user` (464), `visit` (579), `bill`/`derived_tip` (586) — ⭐ **and `order_item` is not one of them.**"*
- ⭐ **Read 586's Subject, and `bill`/`derived_tip` splits in two: 586 owns the *bill's* delete guard and the *edge*. It does not own the *tip row's* delete guard.**
- The parent's own seven-pattern corpus search for a tip-ROW deletion rule returns: *"tip row (delet|remov|void)"* → **0 files**; *"recomput\w+ the tip"* → **0 files**; *"tip.{0,25}is (a )?(derived|computed).{0,60}(delet|recomput|rebuild)"* → **0 files**.
- ⭐ **The one file that matches *"cannot be deleted … tip"* is 586 itself — and the match is its bill-side rule.**

⭐ **AND 586 ITSELF RECORDS THE SCOPE LIMIT THAT MAKES THIS SLICE LEGITIMATE.** 586's Open question 5, verbatim:

> *"⭐ **Should this become a corpus-wide 'every parent-child edge is complete' policy?** ⭐ **Recorded default: NO — this slice is the `bill` → `derived_tip` edge only.** ⭐ **Three sibling delete guards already exist (522 for `menu_item`, 470 for `stock_entry`, 464 for `app_user`) and 579 owns the `visit`; each was filed as its own feature with its own evidence. ⭐ **This slice records the pattern's instance at the tip and does not consolidate it.**"*

⭐ **Read against its own Outcome table, "the pattern's instance at the tip" is the tip as the CHILD of the bill. The tip as the OWNER of its own row — the one instance where the tip is deleted first — is not covered by that sentence, and by no other sentence in the corpus.**

## Data model

**No schema change is required by this slice's core rule**, and that is deliberate. ⭐ **The rule is a *write-path* rule, exactly as 586's own Implementation step 3 says of its helper** (feature 586: *"a `CHECK` constraint cannot compare a row against a row in another table"*).

The service helper this slice adds — ⭐ **at the path the existing HANDOFFs already name, `backend/app/services/bill_service.py`** (the directory **does not exist** and must be created; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape):

```python
# backend/app/services/bill_service.py
def tip_delete_is_permitted(bill: Bill, tip: DerivedTip) -> tuple[bool, str]:
    """Return (permitted, reason). The reason names the bill when the delete is refused."""
    if bill.total_paid > bill.total_due:      # the bill is PAID
        return False, (
            f"bill {bill.id} is paid (total_paid={bill.total_paid} > "
            f"total_due={bill.total_due}); its tip may not be deleted"
        )
    return True, ""

def recompute_tip(bill: Bill) -> DerivedTip:
    """Recompute the tip from the bill's own columns, by the charter's arithmetic.
    Idempotent: two calls produce the same row."""
    amount = bill.total_paid - (bill.subtotal_items + bill.subtotal_tax)
    return DerivedTip(bill_id=bill.id, amount=amount.quantize(Decimal("0.01")),
                      formula_version="v1")
```

⭐ **The arithmetic is the charter's, verbatim: `total_paid − (subtotal_items + subtotal_tax)`** — and it is the SAME arithmetic 586's Open question 3 records for the write path, ⭐ **so the two slices must call the SAME helper and must not each write their own.**

**Data model — what is NOT changed:**

- `derived_tip` keeps its three columns. ⭐ **No `deleted_at` column is added** — ⭐ **a tombstone would make the tip row permanent, which is a *different* design (the corpus's own `visit` precedent uses a tombstone; feature 579 owns it) and it is not this slice's decision to take.**
- ⭐ **No `CHECK` is added** — 586's Implementation step 6 forbids it for this edge, and the same reasoning applies here.
- ⭐ **No trigger is added** — ⭐ **the schema has **0** triggers today and adding one would be a new mechanism, not a new rule.**

## Implementation steps

1. **Write the regression test first.** It must fail on today's schema and pass on the fixed one, and it must assert **all three** directions:
   - deleting the tip of a **paid** bill is **REFUSED**, and the refusal **names the bill**;
   - deleting the tip of an **unpaid** bill is **ACCEPTED**;
   - **recomputing** a paid bill's tip yields **exactly one** row and the **same** amount as the deleted one.
   ⭐ **The second assertion's half is load-bearing**, and the reason is 586's own recorded trap: *"the schema-level `NO ACTION`/`RESTRICT` refuses *every* parent delete, including a childless one"* — ⭐ **the same trap applies to the tip, and a rule that refuses *every* tip delete would make a wrongly-written tip permanently stuck.** ⭐ **Read 586's Open question 1 first and do not repeat its mistake.**
2. **Supply the two helpers** at `backend/app/services/bill_service.py` — `tip_delete_is_permitted` and `recompute_tip`. ⭐ **One module, two functions, callable from the write path and from the test.**
3. ⭐ **DO NOT re-implement 586's bill-side rule and DO NOT re-implement 415's bill-close route.** ⭐ **586 owns the *edge*; feature 415 owns the *bill-close route*.** ⭐ **This slice supplies the helper; 415 and 586 call it.** ⭐ **If 415 lands first, re-run this slice's test — 415 changes the same moment.**
4. ⭐ **Make the recomputation IDEMPOTENT, and prove it.** ⭐ **Run `recompute_tip` twice and assert the table holds exactly ONE row for that bill and the same amount.** ⭐ **The `derived_tip.bill_id` is the PRIMARY KEY, so a second insert is refused by the schema** — ⭐ **but the helper must be written as an UPSERT-or-replace, not as a plain insert, or the recomputation will fail on the very row it is meant to repair.** ⭐ **Feature 586's `C1` control already proved the duplicate tip is refused.**
5. **Enforce the declared foreign key in dev.** ⭐ **Feature 427 owns the pragma** — read it, and record whether this slice's test can rely on it. ⭐ **If 427 has not landed, the test must set the pragma itself and the contract must say so**, or the test will pass on the schema clause alone and prove nothing about the write path.
6. ⭐ **The refusal must be a REFUSAL, not a warning.** ⭐ **The corpus's precedent is feature 585's HTTP-409 shape and feature 521's *"name the collision in the refusal"* discipline.** ⭐ **A delete that logs and proceeds is the same defect as no delete guard.**
7. **Record the decision in the feature and the HANDOFF** — the charter is the owner's document and is **not** edited by this slice.

## Telegram interaction

**None.** ⭐ **This is a schema-and-service-rule slice: no bot command, no waiter screen change, no owner surface.** ⭐ **The refusal message is produced by the service helper and reaches the operator through whatever surface calls it** — ⭐ **feature 415's bill-close route is the caller, and this slice does not build it.**

## Dependencies

- ⭐ **Feature 586** (`le31-a-paid-bill-can-exist-with-no-tip-at-all`) — **the `bill` → `derived_tip` edge, the bill-side delete guard, and the `ondelete` clause.** ⭐ **Read it FIRST; do not merge with it.** ⭐ **Its Open question 3's *"one transaction, same arithmetic"* and Open question 4's *"name the bill in the refusal"* are this slice's precedents, and its Implementation step 3 names the SAME service path.**
- ⭐ **Feature 415** (the bill-close route) — ⭐ **owns the write path that creates the tip; this slice supplies the helper that path calls.**
- ⭐ **Feature 457** — the tip's amount vs its own formula. ⭐ **Must not be re-opened.**
- ⭐ **Feature 577** — `derived_tip.bill_id`'s mutability. ⭐ **Must not be re-opened.**
- ⭐ **Feature 589** — `derived_tip.formula_version`'s free text. ⭐ **Must not be re-opened.**
- ⭐ **Feature 535** — the version-change event table. ⭐ **The reason this slice may not add a second event mechanism.**
- ⭐ **Feature 427** — the `PRAGMA foreign_keys` gap in dev. ⭐ **Read it; the test may need to set the pragma itself.**
- ⭐ **Feature 404 / 446** — the `CHECK` family. ⭐ **Read them; this slice adds no `CHECK`.**
- ⭐ **Feature 579** — the `visit` delete guard, and the corpus's tombstone precedent. ⭐ **Read it; this slice adds no tombstone.**
- ⭐ **Feature 05 / 420** — what the tip *means* (tendered vs received). ⭐ **Not re-opened.**
- ⭐ **THIS PASS'S SIBLINGS:** feature **613** (the `shift` row's own delete) and feature **614** (the `table_` row's own delete) — ⭐ **the same shape at two other tables, filed separately, and they must AGREE on the refusal wording.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. ⭐ **May the tip of a paid bill ever be deleted — for a voided bill, a correction, or a refund?** ⭐ **Recorded default: NO, not by DELETE.** ⭐ **The tip is *derived*; a wrong tip is repaired by **recomputing** it, not by removing it.** ⭐ **The reason is 586's own recorded default — *"a cascade would silently delete the tip … it destroys the money record instead of leaving it dangling"* — and the tip row's own delete destroys the same money record.** ⭐ **The implementer must implement the recomputation path, because a refusal with no way forward is a rule operators route around** (feature 521's discipline).
2. ⭐ **May the tip of an UNPAID bill be deleted?** ⭐ **Recorded default: YES — a tip attached to a bill that was never paid is an abandoned computation, and it may be removed.** ⭐ **The reason is 586's Open question 1 and its own mirror: a rule that refuses *every* delete makes a wrongly-written row permanently stuck.** ⭐ **The implementer must distinguish "paid" from "not paid" at the write path, exactly as 586's write path distinguishes "has a tip" from "has no tip".**
3. ⭐ **`RESTRICT` on the tip, or a write-path refusal?** ⭐ **Recorded default: a WRITE-PATH refusal, not a schema clause.** ⭐ **The reason is 586's Implementation step 3 — *"a `CHECK` constraint cannot compare a row against a row in another table"* — and the same applies to a `DELETE` guard on the child, which must compare the tip's bill's `total_paid` against its `total_due`.** ⭐ **The implementer must record that the guard is a service rule and that the schema alone does not enforce it.**
4. ⭐ **Should the refusal name the bill, the amount, or both?** ⭐ **Recorded default: name the bill AND the numbers that make it paid** (the bill id, `total_paid` and `total_due`). ⭐ **The reason is 586's Open question 4 — *"the operator … must be told *what is missing*"* — and a bill id alone does not tell an operator what to recompute.**
5. ⭐ **Does the recomputation rewrite the tip's `formula_version`, or keep the existing one?** ⭐ **Recorded default: the recomputation writes the CURRENT version and records the change.** ⭐ **The reason is feature 535, which owns the version-change EVENT — ⭐ **so if 535 has not landed, this slice must NOT silently rewrite the version, and must record the debt instead.**
6. ⭐ **Should this become a corpus-wide "every derived row's delete is guarded" policy?** ⭐ **Recorded default: NO — this slice is the `derived_tip` row only.** ⭐ **The reason is 586's Open question 5, verbatim: *"this slice is the `bill` → `derived_tip` edge only … This slice records the pattern's instance at the tip and does not consolidate it."** ⭐ **The sibling slices (613 for `shift`, 614 for `table_`) each carry the same recorded default, and the three must AGREE on the shape.**

## Why this matters

⭐ **THE CHART'S ACCEPTANCE CRITERION IS THE THING THAT DOES NOT HOLD.** The charter's own criterion for P0 row 47 is *"**`tip` field appears on `DerivedTip` row; never manually entered**"*, and the tip row today can be **removed by hand, silently, with no record and no refusal**.

⭐ **A DERIVED VALUE THAT CAN BE DELETED BY HAND IS A MANUAL VALUE WITH EXTRA STEPS.** The entire reason the tip lives in its own table with its own `formula_version` is that it is **computed**, not typed. The moment a row can be removed by hand, the derivation's guarantee — *"the recorded tip is always what the formula says"* — is **void**, and no code path notices.

⭐ **THE FAILURE IS SILENT AND IT IS THE EXPENSIVE KIND.** Compare the two failure modes the corpus already knows:

- A **surviving** tip on a deleted bill (586's case) — the tip is visible, the bill is missing, and **a human can see the dangling record**.
- ⭐ **A deleted tip on a paid bill (this slice's case)** — the bill is intact, `total_paid = 52.00` against `total_due = 48.00`, and the tip that explains the €4.00 difference **is simply not there**. ⭐ **The bill is *internally consistent and wrong*, and the one number that made the difference has vanished.** ⭐ **That is the hardest kind of wrong to see, and it is the reason the tip is a table row at all.**

⭐ **AND IT IS THE SECOND, INDEPENDENT ROUTE TO A STATE 586 BELIEVED IT HAD CLOSED.** 586 spends its whole contract making *"a paid bill with no tip"* impossible — by refusing to write such a bill, by refusing a tip that names a missing bill, and by refusing to delete a bill that has a tip. ⭐ **All three are about the EDGE. None of them is about the tip row's own existence.** ⭐ **586 is right that its three rules are necessary; it is incomplete, and this slice is the missing fourth door.**

⭐ **THE MONEY IS THE POINT.** The charter calls the tip *derived* precisely because a tip that is typed can be typed wrong. ⭐ **The corpus already owns the sibling danger — feature 420 records that `total_paid` may mean *tendered* rather than *received*, and feature 457 records that the tip's *amount* is not constrained to its own formula.** ⭐ **This slice removes a THIRD way for the money to stop making sense — not a wrong number, but a missing one.**

⭐ **THE PATTERN IS THE POINT, TOO.** ⭐ **The corpus now owns five delete guards — `menu_item` (522), `stock_entry` (470), `app_user` (464), `visit` (579) — and two more landed on the two previous days (`order_item` on 610, `batch` on 611).** ⭐ **Each was filed as its own slice with its own evidence, exactly as 586's Open question 5 requires. This slice is the next instance of the same shape, at the table the corpus had not yet covered.** ⭐ **And the three siblings filed today — 612 (`derived_tip`), 613 (`shift`), 614 (`table_`) — are the LAST three tables in LE31's shipped schema with no delete-guard owner.**

## Evidence

- ⭐ **THE EXECUTION:** `/opt/data/le31-brainstorm-2026-12-22-scripts/probe_a_tip_delete.py`, run against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file. ⭐ **11 checks, 0 failures.** ⭐ **The probe is re-runnable and its exit code is load-bearing.**
- ⭐ **THE RAW FETCHES:** `/tmp/le31-brainstorm-2026-12-22/` (36 files / 5,197,432 bytes, re-derived by the parent from disk) — GitHub Search 17/17 dated queries + 4 qualifier probes, all HTTP 200; HN Algolia 6/6 HTTP 200; OpenAlex 3/3 + 1 nonsense control, all HTTP 200; ProductHunt HTTP 200. ⭐ **The anti-fabrication canary returns 0 non-zero matches over every raw file.** ⭐ **ScienceDirect was NOT attempted (blocked on this VPS).**
- **The corpus reads:** feature **586** (the `bill` → `derived_tip` edge, by subject), feature **457** (the tip's amount), feature **577** (the tip's `bill_id` mutability), feature **589** (the version string), feature **535** (the version-change event), feature **427** (the pragma), feature **579** (the `visit` delete guard and the tombstone precedent), feature **521** (naming the collision in the refusal), feature **585** (the HTTP-409 shape), feature **610** and **611** (the per-table delete-guard ownership map, re-derived 2026-12-21).
- ⭐ **THE PARENT'S OWN OWNERSHIP RE-DERIVATION** on 2026-12-22, over the whole corpus (**1,251 files**): seven patterns searched; *"tip row (delet|remov|void)"* → **0 files**; *"recomput\w+ the tip"* → **0 files**; ⭐ **and the ONE file matching *"cannot be deleted … tip"* is 586 itself, whose match is its bill-side rule.**
- ⚠️ **POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in the verification venv) — ⭐ **every Postgres claim is proved from the DDL rendering and dialect behaviour, not a live round trip, and this contract says so rather than implying a live test.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The `bill` → `derived_tip` edge** — feature **586** owns it. ⭐ **Recorded here so a later pass does not re-derive it.**
- ⭐ **The `visit` delete guard** — feature **579** owns it.
- ⭐ **The `bill`'s own delete guard** — feature **586** owns it.
- ⭐ **The `order_item` delete guard** — feature **610** owns it.
- ⭐ **The `batch` delete guard** — feature **611** owns it.
- ⭐ **The `stock_entry` delete guard** — feature **470** owns it.
- ⭐ **The `menu_item` delete guard** — feature **522** owns it.
- ⭐ **The `app_user` delete guard** — feature **464** owns it.
- ⭐ **The `shift` table's own delete guard** — ⭐ **THIS PASS'S PICK B (feature 613).** ⭐ **A sibling slice at a different table; not merged.**
- ⭐ **The `table_` table's own delete guard** — ⭐ **THIS PASS'S PICK C (feature 614).** ⭐ **A sibling slice at a different table; not merged.**
- ⭐ **The `Payment` table's own delete guard** — ⭐ **feature 609 records it as *"the `Payment` table does not exist yet (feature 391 creates it), so there is nothing to guard today."** ⭐ **A recorded default; not pickable.**
- ⭐ **`derived_tip.amount`'s formula enforcement** — feature **457** owns it. Not re-picked.
- ⭐ **`derived_tip.bill_id`'s mutability** — feature **577** owns it. Not re-picked.
- ⭐ **`derived_tip.formula_version`'s membership** — feature **589** owns it. Not re-picked.
