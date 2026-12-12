# Feature 589 — The tip's formula version is free text: `derived_tip.formula_version` accepts `'v1'`, `''`, `'v99-EXPERIMENTAL'` and a 300-character string, and the corpus named this slice twice and never wrote it

> **Slug:** `le31-the-tip-s-formula-version-is-free-text`  ·  **HANDOFF:** `specs/le31-the-tip-s-formula-version-is-free-text-HANDOFF.md`
>
> **Pick C of Daily Brainstorm 2026-12-12.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-12 by the parent.**
>
> `backend/app/models.py`, `class DerivedTip`, verbatim (lines 172–179):
>
> ```python
> class DerivedTip(SQLModel, table=True):
>     """Computed on bill close: tip = total_paid − (subtotal_items + subtotal_tax)."""
>     __tablename__ = "derived_tip"
>
>     bill_id: int = Field(foreign_key="bill.id", primary_key=True)
>     amount: Decimal = Field(max_digits=10, decimal_places=2)
>     formula_version: str = "v1"
> ```
>
> **⭐ THE FINDING, AS OBSERVED BY EXECUTION ON 2026-12-12** (parent-run probe, `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_three.py`, against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file):
>
> ```
> B1  INSERT derived_tip (bill_id=1, ...)  -- a SECOND tip row for a bill that
>     already has one                              ->  REFUSED (UNIQUE, PRIMARY KEY(bill_id))
> B3  INSERT derived_tip (bill_id=2, amount=1.00, formula_version='v99-EXPERIMENTAL')  ->  ACCEPTED
> B4  INSERT derived_tip (bill_id=3, amount=1.00, formula_version='')                   ->  ACCEPTED
> B5  UPDATE derived_tip SET formula_version='v42-typo' WHERE bill_id=1                 ->  ACCEPTED
> B7  the distinct version strings now stored:
>        ["", "v1", "v42-typo", "v99-EXPERIMENTAL"]
> B8  INSERT derived_tip (..., formula_version=NULL)   ->  REFUSED (NOT NULL)
> B9  INSERT derived_tip (..., formula_version='x'*300) ->  ACCEPTED
> B10 the DDL, verbatim:
>     CREATE TABLE derived_tip (
>       bill_id INTEGER NOT NULL,
>       amount NUMERIC(10, 2) NOT NULL,
>       formula_version VARCHAR NOT NULL,
>       PRIMARY KEY (bill_id),
>       FOREIGN KEY(bill_id) REFERENCES bill (id)
>     )
> ```
>
> **⭐ THE COLUMN THAT RECORDS *WHICH FORMULA PRODUCED THIS NUMBER* CAN NAME A FORMULA THAT DOES NOT EXIST.** The tip row is, by the class docstring, *"Computed on bill close"* — and `formula_version` is the one field that says *which* computation. Executed: the database now holds **four** version strings, of which **three** (`''`, `'v99-EXPERIMENTAL'`, `'v42-typo'`) name no formula, no derivation and no code, and **a 300-character string was accepted** because `VARCHAR` carries no length in SQLite.
>
> **⭐ THE CORPUS NAMED THIS SLICE TWICE, BY NUMBER, AND NEVER WROTE IT.** Feature **586** (*"A paid bill can exist with no tip at all"*, filed 2026-12-10) records it in *Adjacent work (recorded, NOT picked)*, verbatim:
>
> > *"⭐ **`DerivedTip.formula_version`'s membership constraint** — the version string is a free-text `VARCHAR` with a known set. ⭐ **THIS PASS'S PICK B** (feature 587). **Not picked here.**"*
>
> and in its *Scope*, verbatim: *"**`DerivedTip.formula_version`'s membership constraint** (the version string is free text). That is **this pass's Pick B**, a separate slice. ⭐ **Not bundled.**"*
>
> **⭐ NEITHER `features/587-*` NOR `features/588-*` WAS EVER WRITTEN.** Feature **586** names features **587** and **588** as its own picks; the 2026-12-10 pass then wrote **589** and **590** instead, and **features 587 and 588 have never existed**. ⭐ **This pass therefore re-uses those numbers, because the numbers they named were never taken — and the corpus's own queue rule says a carry-over is worth MORE than a fresh find, because it is already ownership-verified.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for the demand (no shipped code writes a `DerivedTip` today — `backend/app/routers/` holds only `__init__.py` and `tables.py` — so the defect is **latent, not corrupting**).

## Goal

Make the **formula version on a tip row** mean one thing: *a tip row names a formula that exists, and the tip row can never claim a formula version that no derivation produced.*

Concretely, four outcomes:

1. **The set of formula versions is closed and stated.** A tip row's `formula_version` is one of the versions LE31 actually implements, not free text — and the empty string is not one of them.
2. **The version a tip row carries is the version its derivation wrote.** ⭐ **A version string that a caller supplies is a claim about a computation the caller did not perform.**
3. **The version cannot be swapped after the fact** to one that names a different computation — or, if it can, the swap is **recorded** and the old version is recoverable. ⭐ **This is feature **535**'s column, and 535 owns the *mutability*; this slice owns the *membership*, and the two must agree and must not be merged.**
4. **The rule is written down**, in one place, so the next implementer does not have to infer it.

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, P0 row 47):

> | **P0** | Waiter can close a bill; tip is **derived** as `total_paid − subtotal_items − subtotal_tax`. | `tip` field appears on `DerivedTip` row; never manually entered. |

**⭐ AND THE ACCEPTANCE CRITERION IS WHAT MAKES THE VERSION COLUMN MATTER.** The charter's own criterion is that the tip is **derived** and **never manually entered**. ⭐ **The version field is the field that says *which* derivation — and a column that records a derivation's identity must not accept a string that names no derivation.** ⭐ **Feature **457** already made this argument about the neighbouring column: *"The version column is a **label on a number**, which is the same failure as feature **448**'s *'a bill has no human-facing identity'* — **a name that does not refer to anything checkable.**"*

## Scope

**In scope (v1):**

- **A closed membership constraint on `derived_tip.formula_version`** — the set of versions LE31 implements is declared once, in code, as the single named constant the derivation reads, and a write naming a version outside that set is **refused**. ⭐ **The set today is `('v1',)` — one version — because one formula exists. The constraint must be generated from the declaration so that adding a formula adds a version and not a second place to edit.**
- **A rule that the version is written by the derivation, not by the caller.** ⭐ **This is feature **457**'s rule — *"**`formula_version` is written by the derivation**, not by the caller"* — and this slice makes it enforceable at the database boundary.**
- **A length bound.** ⭐ **A 300-character version string was ACCEPTED** (`B9`). The implementer states the bound and where it lives. ⭐ **Note the corpus's own precedent for a width that must follow a set: feature **442**'s *Open questions* 2 records that `Bill.payment_method`'s `VARCHAR(4)` *"fits 'cash' and 'card' exactly"* and that a longer member is *"accepted in dev and refused in prod"* — ⭐ **a version set whose width is not derived from its members repeats exactly that dev/prod divergence.**
- **A regression test** that fails on today's schema and passes on the fixed one, asserting:
  - a tip row whose `formula_version` is outside the set is **refused** (and `''` is **refused**);
  - a tip row whose `formula_version` is in the set is **accepted**;
  - a `NULL` version is still **refused** (the existing `NOT NULL` must survive);
  - the **negative control** — a **second** tip row for a bill that already has one is **still refused** by the primary key, and the new constraint must not change that.
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), **or the implementer must record why it cannot**.

## Out of scope

- **`derived_tip.formula_version`'s *mutability* — the change event.** ⭐ **Feature **535** owns it** (*"The tip's formula version can be rewritten after the tip is computed, and nothing records it"*), and its own *Scope* names the mechanism. ⭐ **This slice owns the *membership*; 535 owns the *move*.** ⭐ **The two are siblings on the same row and must NOT be merged, and each must name the other.** ⭐ **This slice must land before or with 535's rule landing, or the two must at least agree.**
- **The tip's *amount* vs its formula** — feature **457** owns it (*"The row that is documented as computed is a free-standing number"*). ⭐ **Not re-implemented here.**
- **The tip's *bill membership*** — feature **577** owns `derived_tip.bill_id`'s mutability; feature **586** owns the `bill` → `derived_tip` edge. ⭐ **Not re-implemented here.**
- **The `bill` → `derived_tip` edge's completeness** — feature **586**. ⭐ **This slice does not touch the edge.**
- **The tip formula's *meaning*** (`total_paid` as tendered vs received) — features **420** (the semantics), **415** (the bill-close write), **05** (the rule). ⭐ **This slice does not change what the tip is.**
- **`Bill`'s own money columns' guards** — features **404** / **411** / **532**. ⭐ **Not touched.**
- **A `DerivedTip` *event table* for versions.** ⭐ **Feature **535** owns the version-change event table. ⭐ **A second event mechanism for the same row is not authorised here.**
- **A general "the tip row is immutable" rule.** ⭐ **Feature **577**'s *Open questions* 5 forbids it explicitly: *"the recorded default is NO — four narrow slices, not one generic mechanism."* ⭐ **One column, one owner.**
- **The enum columns** (`StockEntry.reason`, `OrderItem.status`, `AppUser.role`, `Bill.payment_method`, `TableStatus`) — feature **442** owns all five. ⭐ **Not touched.** ⭐ **Feature 442's own *Open questions* 4 is the question this slice answers, and this slice must say so.**
- **Any Python file beyond the one write path**, any endpoint the charter does not name, any migration beyond this column's guard.

## Description

### The defect, as observed in LE31's own schema on 2026-12-12

`formula_version` is declared:

```python
formula_version: str = "v1"
```

**A bare string with a default, and no `CHECK`.** Executed on 2026-12-12, against LE31's real schema:

| write | verdict |
|---|---|
| `INSERT derived_tip (bill_id=2, amount=1.00, formula_version='v99-EXPERIMENTAL')` | **ACCEPTED** |
| `INSERT derived_tip (bill_id=3, amount=1.00, formula_version='')` | **ACCEPTED** |
| `UPDATE derived_tip SET formula_version='v42-typo' WHERE bill_id=1` | **ACCEPTED** |
| `INSERT derived_tip (bill_id=4, amount=1.00, formula_version=NULL)` | **REFUSED** — `NOT NULL constraint failed: derived_tip.formula_version` |
| `INSERT derived_tip (bill_id=5, amount=1.00, formula_version='x'×300)` | **ACCEPTED** |
| `INSERT derived_tip (bill_id=1, amount=9.99, formula_version='v1')` — a **second** row for a bill that already has one | **REFUSED** — `UNIQUE constraint failed: derived_tip.bill_id` |

**The distinct version strings the database then held: `["", "v1", "v42-typo", "v99-EXPERIMENTAL"]`.** ⭐ **One of those four names a formula LE31 implements. The other three name nothing.**

### Why the version column is not optional metadata

**It is the only field that survives the formula changing.** The charter's P0 row says the tip is derived, and the class docstring gives the formula. ⭐ **When the formula changes — and feature **415**'s own acceptance criteria write the tip, so a v2 formula is a foreseeable event — the only thing that tells you which formula produced a stored number is this column.** ⭐ **A column that can say `'v99-EXPERIMENTAL'` cannot do that job.**

**And the corpus has already said so, about the neighbouring column.** Feature **457**, verbatim:

> *"**4. `formula_version` is a version string with no referent.** `formula_version: str = "v1"` exists so that a later formula can be told apart from this one. **But there is nothing in the database that says what `v1` computes, and no rule that ties `amount` to it.** The version column is a **label on a number**, which is the same failure as feature **448**'s *"a bill has no human-facing identity"* — **a name that does not refer to anything checkable.**"*

**⭐ 457 SOLVED THE "WHAT DOES `v1` COMPUTE" HALF BY CONVENTION. IT DID NOT SOLVE THE "MAY A ROW NAME SOMETHING ELSE" HALF.** Feature **457**'s *Open questions* 4 records, verbatim:

> *"**What does `formula_version = "v1"` refer to, and where is it defined?** *Recorded default: **the implementer must define it in code as the single named constant the derivation uses**, and the stored value is that constant's value. **Today `formula_version` is a bare literal default and nothing in the database or the code refers to it.** **Recorded because a version string with no referent is exactly feature 448's shape, and this slice should not reproduce it.**"*

**⭐ THAT RECORDED DEFAULT IS A CONVENTION, NOT A CONSTRAINT.** It says the implementer must define `v1` as a named constant — and a named constant that a `str` column does not check is a convention. ⭐ **The database accepts `'v99-EXPERIMENTAL'` today, and it will accept it tomorrow with the constant in place.** ⭐ **This slice is the constraint that makes the constant binding.**

### Why this is not an enum-column slice, and why that distinction matters

Feature **442** owns the five columns that *say* they are enums and are not. ⭐ **`formula_version` is not one of them** — feature **442** says so explicitly, in its own *Open questions* 4:

> *"**Should `DerivedTip.formula_version` be constrained too?** It is a free-text `VARCHAR` with a known set (`'v1'`), and the parent confirmed **no** constraint exists on it. **It is not an enum column** — it is a version string, and **the set of future versions is open**. **Recorded; not in scope.** Feature **420** (the tendered-vs-received tip semantics) and feature **415** (which writes `formula_version='v1'`) are the features that own it."*

**⭐ THE CORPUS'S OWN WORDS SAY TWO THINGS, AND THIS SLICE MUST HANDLE BOTH.**

1. **"The set of future versions is open."** ⭐ **That is a design position, and it is why 442 correctly declined to add an enum-style `CHECK`.** ⭐ **An open set cannot be a `CHECK (formula_version IN ('v1'))` — the moment a v2 formula exists, that `CHECK` refuses the very write the corpus needs.** ⭐ **So the mechanism must be *generated from a declaration the owner edits*, not hand-written** — exactly feature **442**'s argument: *"because the constraint is GENERATED from the enum, feature 421's forthcoming reversal member cannot break it. A hand-written `CHECK` would have created a conflict between this feature and 421 within the same week."** ⭐ **This slice applies that argument to a set that is open by design.**
2. **"Feature 420 and feature 415 are the features that own it."** ⭐ **Neither owns it.** Feature **420** owns what `total_paid` *means* (tendered vs received) — it changes what the formula yields. Feature **415** owns the bill-close write path and *writes* `"v1"`. ⭐ **Neither is about which strings the column may hold.** ⭐ **A pointer that names two features, neither of which owns the rule, is a pointer that names nothing — and the corpus's own rule applies: *resolve an owning feature by SUBJECT, from the file's own Title*.**

## Data model

**Today's DDL, verbatim** (from the parent's probe, `SQLModel.metadata.create_all` on SQLite):

```sql
CREATE TABLE derived_tip (
	bill_id INTEGER NOT NULL,
	amount NUMERIC(10, 2) NOT NULL,
	formula_version VARCHAR NOT NULL,
	PRIMARY KEY (bill_id),
	FOREIGN KEY(bill_id) REFERENCES bill (id)
)
```

**The target shape — the implementer chooses, and records the choice:**

**Option A — a generated `CHECK` from a declared version set (feature 442's mechanism).** A single declaration — the named constant feature **457** already requires — and a `CHECK (formula_version IN (<generated>))` generated from it. ⭐ **Advantage: adding a v2 formula is one edit, and the constraint follows. A hand-written `CHECK (formula_version IN ('v1'))` would break the day a v2 formula lands — which is the exact conflict feature 442 warns about.** ⭐ **This is the recommended shape, and it is the corpus's own precedent.**

**Option B — the write path only.** The derivation writes the version and the write path refuses anything else. ⭐ **Disadvantage, and it is the one that matters: a raw SQL write or a direct ORM insert bypasses it — exactly the reason feature **442** gives for preferring the `CHECK` (*"option (b) does not protect against a raw SQL write"*). ⭐ **This slice's defect was found by a raw SQL write, so a write-path-only fix would not have caught it.**

**⭐ IN EITHER CASE THE WIDTH MUST BE DERIVED FROM THE SET.** The measured `B9` acceptance of a 300-character version string means the column carries no length. ⭐ **The implementer states the bound, and — following feature **442**'s *Open questions* 2 — records that a longer version must widen the column in the same change, so dev and prod cannot diverge.**

## Implementation steps

1. **Write the failing regression test FIRST.** ⭐ **Assert that `INSERT derived_tip (..., formula_version='v99-EXPERIMENTAL')` and `(... formula_version='')` are refused, and that `(... formula_version='v1')` is accepted. The parent's measured baseline on 2026-12-12: **the first two ACCEPTED, the third ACCEPTED.****
2. **Read feature 457 first** and use **its** named constant — ⭐ **not a new one.** ⭐ **If 457 has not landed, the implementer must record where the declaration lives and must not create a second declaration.**
3. **Declare the version set once**, as the single source both the derivation and the constraint read. ⭐ **The set is `('v1',)` today and must grow by editing that one declaration.**
4. **Attach the generated `CHECK`**, or the write-path guard, and **record the choice and its portability**. ⭐ **Feature **427** owns SQLite's unenforced foreign keys — the implementer must say whether the constraint is enforced in dev, and must not re-implement 427.**
5. **State the length bound** and where it lives, and record the dev/prod position.
6. **State the ordering against feature 535** — ⭐ **the membership constraint and the change event must agree: if 535's rule lands first, the recorded event must carry the new constraint's set; if this slice lands first, 535 must read it.**
7. **Keep the negative control alive** — the primary key must still refuse a second tip row for the same bill, and the new constraint must not change that.

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message.

## Dependencies

- **Feature 457 (`le31-derived-tip-amount-is-not-constrained-to-its-own-formula`)** — ⭐ **THE NAMED CONSTANT THIS SLICE MUST USE.** Its *Open questions* 4 already records the default: *"the implementer must define it in code as the single named constant the derivation uses"*. ⭐ **This slice turns that convention into a constraint. The implementer must read 457 first, and must not create a second declaration.**
- **Feature 535 (`le31-the-tip-s-formula-version-can-be-rewritten-after-the-tip-is-computed`)** — ⭐ **THE SIBLING ON THE SAME COLUMN.** 535 owns the *mutability* and the change-event mechanism; this slice owns the *membership*. ⭐ **They must not be merged, and each must name the other.** ⭐ **The corpus's own rule: *one column, one owner* — and feature **577**'s *Open questions* 5 forbids consolidating these narrow slices into one generic mechanism.**
- **Feature 442 (`le31-enum-columns-are-varchar-with-no-membership-constraint`)** — ⭐ **THE MECHANISM, AND THE QUESTION THIS SLICE ANSWERS.** 442's *Open questions* 4 is the recorded question; this slice is the answer. ⭐ **This slice must follow 442's *generated* mechanism, not a hand-written `CHECK`, because the set of future versions is open by design.**
- **Feature 420 (`le31-total-paid-means-tendered-not-received`)** — owns the tip formula's *meaning*. ⭐ **Not touched.**
- **Feature 415 (`le31-bill-closes-visit`)** — owns the bill-close write path and **writes `formula_version="v1"`**. ⭐ **This slice's constraint lands in that path; if 415 has not landed, the write path does not exist and this slice must introduce it or wait — the implementer states which.**
- **Feature 586 (`le31-a-paid-bill-can-exist-with-no-tip-at-all`)** — ⭐ **THE FEATURE THAT NAMED THIS SLICE.** Its *Adjacent work* says *"THIS PASS'S PICK B (feature 587)"* and *"the version string is a free-text `VARCHAR` with a known set."* ⭐ **This slice is that pick, written.**
- **Feature 577 (`le31-a-tip-can-be-re-pointed-at-another-bill`)** — owns `derived_tip.bill_id`'s mutability. ⭐ **Not touched.** ⭐ **Its *Open questions* 5 is the rule this slice must not violate.**
- **Feature 427 (`le31-sqlite-never-enables-pragma-foreign-keys`)** — owns the unenforced FK in dev. ⭐ **Cited, not re-implemented.**
- **Features 588 / 587 (this pass's Picks B / A)** — the batch's dish and the menu item's unit. ⭐ **Different tables; not merged.**

## Open questions

1. **Is the version set closed or open?** ⭐ **Recorded default: **open by design, but *declared* — a single declaration the owner edits, with the constraint generated from it.**** ⭐ **This is feature **442**'s own position on `formula_version` (*"the set of future versions is open"*) combined with its own mechanism (*"the constraint is GENERATED from the enum"*). ⭐ **A hand-written `IN ('v1')` would refuse the v2 write the corpus will need — that is the whole reason the generated form is used.**
2. **Should the version be a `CHECK`, a write-path guard, or both?** ⭐ **Recorded default: **the generated `CHECK`, plus the write path reading the same declaration.**** ⭐ **The defect was found by a raw SQL write, so a write-path-only fix would not have caught it.**
3. **Does the emptiness (`''`) count as outside the set?** ⭐ **Recorded default: **YES — `''` is refused.**** ⭐ **A tip row that says it was produced by *no formula* is precisely the row this slice exists to prevent, and the `NOT NULL` constraint does not catch it.**
4. **What length?** ⭐ **Recorded default: **the width is derived from the declared set's longest member, exactly as feature **442** derived `VARCHAR(4)` from `PaymentMethod` — and a longer version widens the column in the same change.**** ⭐ **Recorded so the implementer does not hand-write a width that dev and prod can disagree on.**
5. **Is this upstream of filed work?** ⭐ **YES — and the ordering must be stated in the contract: **feature 415's bill-close write path writes `formula_version="v1"`, and feature 535's change-event mechanism moves the version.**** ⭐ **Both must read this slice's declaration, and this slice must say which lands first.**

## Why this matters

**The tip is the one number LE31 promises is derived.** The charter's pitch is that the tip is computed, not typed. ⭐ **The version column is the only evidence of *which* computation, and the version column can name a computation that does not exist.** ⭐ **A restaurant that later changes its tip formula — and the corpus has already established that the current formula books *change* as tip (feature **420**) — would then be unable to tell which of its stored tips came from which formula.** ⭐ **That is not a theoretical loss: feature 420's measured scenario is exactly the case where the distinction matters.**

**And the loss is silent and permanent.** The tip row is written once, by the close path, in a transaction with the bill and the visit (feature **415**). ⭐ **Nothing re-reads it to check it, and — unlike the money columns — nothing recomputes it.** ⭐ **The version's whole job is to be read later, by a human or a report asking "which formula produced this?", and a set of arbitrary strings cannot answer that question.**

**The cost of getting it right.** One declaration of the version set, one generated `CHECK`, one test file. Roughly **1–2 hours**, fully reversible (drop the constraint). ⭐ **The second-order payoff: the day a v2 formula exists, the corpus adds one line to one declaration and the constraint, the derivation and the writer all move together — which is the whole argument of feature **442**, applied to the one column 442 deliberately left out.**

## Evidence

**All numbers in this section were produced by the parent's own probe on 2026-12-12**, run against LE31's real schema built from `backend/app/models.py` (`SQLModel.metadata.create_all` on a throwaway SQLite file). The probe is at `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_three.py` and its output at `/opt/data/le31-brainstorm-2026-12-12-scripts/probe_three.json`. ⭐ **Every write was COMMITTED and every read used the SAME connection.**

| # | write | verdict |
|---|---|---|
| B1 | a **second** `derived_tip` row for bill 1 (the primary key's job) | **REFUSED** — `UNIQUE constraint failed: derived_tip.bill_id` — ⭐ **the negative control** |
| B3 | `INSERT (bill_id=2, amount=1.00, formula_version='v99-EXPERIMENTAL')` | **ACCEPTED** |
| B4 | `INSERT (bill_id=3, amount=1.00, formula_version='')` | **ACCEPTED** |
| B5 | `UPDATE derived_tip SET formula_version='v42-typo' WHERE bill_id=1` | **ACCEPTED** |
| B8 | `INSERT (bill_id=4, amount=1.00, formula_version=NULL)` | **REFUSED** — `NOT NULL constraint failed: derived_tip.formula_version` |
| B9 | `INSERT (bill_id=5, amount=1.00, formula_version='x'×300)` | **ACCEPTED** |

- `B7` — the distinct version strings stored: **`["", "v1", "v42-typo", "v99-EXPERIMENTAL"]`**. ⭐ **One of the four names a formula LE31 implements.**
- `B10` — the `derived_tip` DDL, quoted verbatim in *Data model*.

**Ownership, measured by the parent over `features/` + `specs/` on 2026-12-12:** the sweep for `formula_version` together with a membership term (`constraint|enforce|check|allowed|set of|free.text`) returns **6 features** — 457, 535, 577, 576, 586, 442 — and **each owns a different question**: 457 owns the *amount vs its formula*; 535 owns the *mutability and the change event*; 577 owns the *bill membership*; 576 owns the *bill's own visit membership*; 442 owns the five *enum* columns and recorded this column as excluded; 586 *named this slice* and did not write it. ⭐ **Feature **415** *writes* `formula_version="v1"` but owns the bill-close route, not the set. ⭐ **No feature's Title or Goal claims the membership constraint.**

**Demand: unevidenced, and stated as such.** No shipped code writes a `DerivedTip` today — `backend/app/routers/` holds only `__init__.py` and `tables.py`. **The defect is real and machine-checkable; the frequency of a bogus version write is not evidenced.** ⭐ **The corpus's own rule applies: *"a zero-hit result is a candidate, not a licence"* — but a *proven* defect, ownership-verified against the corpus's own text, is ready to file.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The tip's *amount* vs its formula** — feature **457**, filed. ⭐ **Owned; not re-picked.**
- ⭐ **The tip's *version*'s mutability and its change event** — feature **535**, filed. ⭐ **Owned; not re-picked.** ⭐ **The sibling on this column.**
- ⭐ **The tip's *bill membership*'s mutability** — feature **577**, filed. ⭐ **Owned; not re-picked.**
- ⭐ **The `bill` → `derived_tip` edge's completeness** — feature **586**, filed. ⭐ **Owned; not re-picked.**
- ⭐ **The five enum columns' membership constraints** — feature **442**, filed. ⭐ **Owned; not re-picked.** ⭐ **This slice follows its mechanism.**
- ⭐ **`menu_item.unit`'s mutability** — ⭐ **THIS PASS'S PICK A** (feature **587**). **Not picked here.**
- ⭐ **`batch.menu_item_id`'s mutability** — ⭐ **THIS PASS'S PICK B** (feature **588**). **Not picked here.**
- **The tip formula's *meaning*** — features **420** / **415** / **05**. ⭐ **Owned; not re-picked.**
- **The tip's correction path (a supersession marker)** — recorded by feature **457** and deliberately not picked there. ⭐ **Not re-picked.**
- **A `DerivedTip` event table** — feature **535** owns the version-change event table. ⭐ **A second event mechanism for the same row is not authorised here.**
