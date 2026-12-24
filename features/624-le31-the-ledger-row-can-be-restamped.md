# Feature 624 — The ledger row can be restamped: `stock_entry.at` is freely rewritable, so a sale made at lunchtime can be made to read as having happened before its own batch existed

> **Slug:** `le31-the-ledger-row-can-be-restamped`  ·  **HANDOFF:** `specs/le31-the-ledger-row-can-be-restamped-HANDOFF.md`
>
> **Pick C of Daily Brainstorm 2026-12-24.** **FIRST-PARTY — the defect is in LE31's own schema, and it is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-24 by the parent.**
>
> ⭐ **THE LAYER LENS AGAIN, ONE COLUMN ALONG.** ⭐ **Feature 555 owns the rule that a ledger row's instant may not precede its batch's preparation — enforced **at the write path**.** ⭐ **It says nothing about the row's instant moving afterwards.** ⭐ **A row written today can be restamped to a moment before its own batch existed — the exact state 555 forbids — by a rewrite that 555's rule never sees.**

`backend/app/models.py`, `class StockEntry`, verbatim (lines 113–126):

```python
class StockEntry(SQLModel, table=True):
    """Append-only ledger. Never UPDATE or DELETE rows.

    Current stock for a batch = SUM(qty_delta) WHERE batch_id = X.
    """
    __tablename__ = "stock_entry"

    id: int | None = Field(default=None, primary_key=True)
    batch_id: int = Field(foreign_key="batch.id", index=True)
    qty_delta: int              # positive = added, negative = consumed
    reason: StockReason
    ref_order_item_id: int | None = None
    by_user_id: int | None = None
    at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
```

⭐ **`at` IS THE ROW'S ONLY TIME.** ⭐ **There is no `created_at` on any table in LE31 — the module docstring claims *"All tables have created_at"* and **not one table has it** (⭐ **feature 429 owns that contradiction**), ⭐ **so for a ledger row, `at` is the only record of *when* the movement happened.**

## Goal

Make **one sentence** true that the ledger's own design implies and the schema does not:

> **A ledger row's instant is the instant it was written — and it cannot be restamped to a moment the row's own batch did not yet exist.**

Concretely, four outcomes:

1. **The instant is fixed at construction**, exactly as the row's batch is (⭐ **feature 623, this pass's pick B** — ⭐ **a sibling slice on the same table, filed separately, and the two must AGREE on the mechanism**).
2. ⭐ **THE STATE FEATURE 555 FORBIDS IS UNREACHABLE BY REWRITE.** ⭐ **Feature 555's rule is that a ledger row may not be stamped before the `prepared_at` of the batch it records.** ⭐ **That rule is enforced when the row is written. This slice makes it unreachable afterwards too — by any path.**
3. ⭐ **THE ORDERING IS TOTAL, NOT PARTIAL.** ⭐ **A row stamped *after* its batch has expired, or *after* the service day ended, is a different question** — ⭐ **feature 447 owns the refusal to sell from an expired batch, and feature 555 owns the *preparation* ordering** — ⭐ **and this slice owns only the *"the instant does not move"* half.**
4. **The correction path is an append**, reusing feature 421's reversal member — ⭐ **never an edit.**

## Scope

**In scope (v1):**

- ⭐ **A rule that a ledger row's `at` is fixed at construction**, enforced at the write path:
  - the row is stamped **once**, when it is written, and never re-stamped;
  - ⭐ **the stamp is the *server's* clock, not a caller's** — ⭐ **feature 453 owns the *UTC-offset* defect (the charter says *"Time is UTC"* and SQLite does not enforce it), and this slice's stamp must not inherit that defect.**
- ⭐ **THE REWRITE MUST NOT REACH 555'S FORBIDDEN STATE.** ⭐ **The rule must guarantee, for every row, that `at >= batch.prepared_at` — the state feature 555's write-path rule forbids — and the regression test must assert it by *querying the whole table*, not by asserting on one row.**
- ⭐ **THE SIBLING MECHANISM.** ⭐ **The same constructor that fixes `batch_id` (feature 623) fixes `at`**, so a ledger row's identity is fixed in one place — ⭐ **the two slices must not each write their own constructor.**
- **A regression test** that fails on today's schema and passes on the fixed one, and that asserts **all three** directions:
  1. ⭐ **restamping a row to a moment before its batch's `prepared_at` is REFUSED**, and the test asserts the row's `at` **did not move** (⭐ **the *"the state did not move"* assertion);
  2. ⭐ **restamping a row to any other moment is REFUSED** — ⭐ **the rule is about the instant being fixed, not about 555's particular ordering**;
  3. ⭐ **after both attempts, a table-wide query finds **zero** rows where `at < prepared_at`** — ⭐ **the invariant is a property of the table, not of the one row the test happened to touch.**
- **The portable formulation** — the mechanism must behave identically on SQLite (charter §3.1 dev) and Postgres (charter §3.1 prod), **or the implementer must record why it cannot**.

## Out of scope

- ⭐ **THE ORDERING RULE ITSELF** (`at >= batch.prepared_at`). ⭐ **Feature 555 owns it** — *"a ledger row can be stamped before the batch it records was prepared"*. ⭐ **This slice does not re-implement it, does not re-open it, and must not bundle it.** ⭐ **But 555's rule is the *state* this slice makes unreachable by rewrite, and the two must agree on the ordering's wording.**
- ⭐ **THE LEDGER ROW'S OWN BATCH POINTER.** ⭐ **THIS PASS'S PICK B (feature 623)** — ⭐ **a sibling slice on the same table; not merged.**
- ⭐ **THE APPEND-ONLY LINTER RULE AND THE SINGLE WRITE PATH** — feature **421** owns them. ⭐ **This slice adds no lint rule, no write path, no lint configuration and no pre-commit hook.**
- ⭐ **THE UTC-OFFSET DEFECT** — feature **453** owns it (⭐ *"SQLite silently drops the UTC offset: time is UTC is not enforced, and dev and prod disagree"*). ⭐ **This slice must not re-open it; it must record whether its stamp inherits it.**
- ⭐ **THE LEDGER ROW'S ACTOR** (`by_user_id`) — feature **417**. ⭐ **The `ref_order_item_id` FK** — feature **426**. ⭐ **The reason/sign rule** — feature **432**. ⭐ **The `qty_remaining` derivation** — feature **374**. ⭐ **The sold-out inverse** — feature **419**. ⭐ **The null-safe active-batch predicate** — feature **404**. ⭐ **The quantity-type constraint** — feature **437**.
- ⭐ **THE LEDGER ROW'S OWN DELETE GUARD** — feature **470**. ⭐ **THE BATCH'S OWN DELETE GUARD** — feature **611**. ⭐ **THE BATCH'S OWN PREPARATION INSTANT** — feature **568**. ⭐ **THE BATCH'S EXPIRY INSTANT** — feature **582**. ⭐ **THE BATCH'S WINDOW RULE** — feature **543**. ⭐ **THE REFUSAL TO SELL FROM AN EXPIRED BATCH** — feature **447**.
- ⭐ **THE `created_at` CONVENTION CONTRADICTION** — feature **429** owns it. ⭐ **This slice adds no `created_at` column.**
- ⭐ **THE ORDER LINE'S OWN TIMESTAMPS** (`fired_at`, `ready_at`, `served_at`) — feature **572** owns them. ⭐ **The ledger's instant and the kitchen's timestamps are different instants on a different table.**
- ⭐ **ANY TRIGGER.** ⭐ **Feature 413 owns the trigger vocabulary and records the dev/prod divergence honestly.** ⭐ **Recorded, not adopted.**
- ⭐ **ANY NEW TABLE** — ⭐ **including a "timestamp change" event table.** ⭐ **The ledger row is the fact; a fact that moved has to be replaced, not annotated.**
- **Any endpoint, any router, any new Python file beyond the service helper this slice names.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`; the prod-migration step is **recorded as known debt**.
- **`PROJECT_CHARTER.md`** — the owner's document.

## Description

⭐ **THE PARENT'S EXECUTION (2026-12-24).** Against LE31's real schema, built with `SQLModel.metadata.create_all` on a throwaway SQLite file (`/opt/data/le31-brainstorm-2026-12-24-scripts/probe_b_c_ledger.py`, **12 checks, 0 failures**, re-runnable, exit code load-bearing):

- Seeded a batch with `prepared_at = 2026-12-24 08:00:00` and one ledger row stamped `2026-12-24 12:00:00`.
- ⭐ **THE RESTAMP:**
  ```
  UPDATE stock_entry SET at = '2019-01-01 00:00:00' WHERE id = 1   ->  ACCEPTED
  ledger row 'at' after restamp: 2019-01-01 00:00:00   (was 2026-12-24 12:00:00)
  batch 2 prepared_at:           2026-12-24 08:00:00
  ```
- ⭐ **THE STATE 555 FORBIDS, REACHED BY A REWRITE:**
  ```
  ledger rows whose 'at' precedes their batch's prepared_at:  1
  ```
  ⭐ **A row written at lunchtime now claims to have happened **seven years before the batch it records existed** — and the row is, by every other measure, a perfectly well-formed ledger row.**
- ⭐ **THE INSTANT IS THE ROW'S ONLY TIME.** ⭐ **LE31's schema has **no** `created_at` on **any** table** — the module docstring claims *"All tables have created_at; only mutable ones get updated_at"* and **not one table has it** (⭐ **feature 429 owns that contradiction**), ⭐ **so for a ledger row `at` is the only record of when the movement happened, and there is nothing to cross-check it against.**
- ⭐ **Schema census from the created database:** ⭐ **0 triggers**, ⭐ **0 tables carrying a `CHECK`**, ⭐ **`PRAGMA foreign_keys = 0`** (⭐ **feature 427 owns the pragma**).

⭐ **THE CORPUS-WIDE OWNERSHIP RE-DERIVATION (parent-run, 2026-12-24, over all 1,272 corpus files).** ⭐ **The unit is the ledger row's **own instant moving**, not the word *timestamp***:

- ⭐ *"`stock_entry` … `at` … (rewrit|restamp|revis|mutab)"* → **0 files.**
- ⭐ *"ledger row … (instant|timestamp) … (rewrit|restamp)"* → **1 file** — ⭐ **and it is not a rule: it is feature 555's own *Description*, describing the moment its rule fires.**
- ⭐ *"restamp"* → **0 files.**

⭐ **And the corpus's own texts state the neighbours' boundaries exactly:** ⭐ **555 owns *"the ledger's **instant constraint**"*, stated as a *database-level rule on `stock_entry` that refuses a row whose `at` precedes the `prepared_at` of the batch it references"* — ⭐ **that is a rule about the *value*, enforced *at the write*, and it says nothing about the value *changing* afterwards**; ⭐ **568 owns *"the batch's own preparation instant"*; ⭐ **572 owns *"the order line's kitchen timestamps"*** — ⭐ **a different table's instants entirely.**

## Data model

**No schema change is required by this slice's core rule**, and that is deliberate. ⭐ **The rule is a *write-path* rule.**

⭐ **Why not a `CHECK`:** ⭐ **the ordering `at >= batch.prepared_at` **is** expressible as a `CHECK` only by joining to another table — and SQLite's `CHECK` cannot reference another table at all**, ⭐ **so feature 555 already had to put it at the write path for the same reason.** ⭐ **But this slice's rule is different in kind: it is about a value **not changing**, and ⭐ **no single-row predicate can see a row's own history.** ⭐ **That is why the sibling batch pointer (feature 623) is the same shape and the same mechanism.**

⭐ **The service helper this slice adds — at the path the existing HANDOFFs already name, `backend/app/services/stock_service.py`** (the directory **does not exist** and must be created; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape):

```python
# backend/app/services/stock_service.py
from datetime import datetime, timezone

def ledger_row_instant_is_fixed(row_at: datetime, proposed_at: datetime) -> tuple[bool, str]:
    """Return (permitted, reason). The reason names the batch when refused.

    A ledger row's instant is when the movement happened. It is the row's
    only time: LE31 has no `created_at` on any table (feature 429), so a
    restamped row has nothing left to cross-check against.
    """
    if row_at != proposed_at:
        return False, (
            f"ledger row is stamped {row_at.isoformat()}; it may not be restamped to "
            f"{proposed_at.isoformat()} — the instant is part of the row's identity")
    return True, ""

def stamp_now() -> datetime:
    """The server's clock, once, at construction. UTC (charter §4)."""
    return datetime.now(timezone.utc)
```

⭐ **⭐ AND THE CONSTRUCTOR-SIDE RULE — THE ONE THAT ACTUALLY PREVENTS THE RESTAMP:**

```python
def new_ledger_row(*, batch_id: int, qty_delta: int, reason: StockReason,
                   ref_order_item_id: int | None = None,
                   by_user_id: int | None = None) -> StockEntry:
    """The ONLY constructor for a ledger row (feature 421's single write path).

    The instant is stamped here, once, from the server's clock. It is never
    re-derived and never accepted from a caller.
    """
    ...
```

⭐ **This slice adds **no** second constructor** — ⭐ **feature 623 (this pass's pick B) already states the constructor-side rule for the row's batch, ⭐ **and the two MUST be the same constructor: a ledger row's identity is fixed in one place, and two constructors would let a caller pick which half of the identity to honour.**

**Data model — what is NOT changed:**

- `stock_entry` keeps its seven columns. ⭐ **No column is added, renamed or dropped.**
- ⭐ **No `CHECK`, no trigger, no FK change, no index change.**
- ⭐ **No `created_at`** — ⭐ **feature 429 owns that convention and this slice does not add a column to fix it.**

## Implementation steps

1. **Write the regression test first.** It must fail on today's schema and pass on the fixed one, and it must assert **all three** directions listed in *Scope* — ⭐ **including the *"the state did not move"* assertion, and the **table-wide** invariant query (⭐ **asserting on one row would pass even if the invariant is violated on another**).
2. ⭐ **Supply the helpers** at `backend/app/services/stock_service.py` — `ledger_row_instant_is_fixed` and `stamp_now` — ⭐ **in the SAME module and the SAME constructor as feature 623's rule.**
3. ⭐ **DO NOT re-implement feature 555's ordering rule.** ⭐ **555 owns the `at >= prepared_at` constraint; this slice owns the *fixedness* of `at`.** ⭐ **Read 555 first; its rule must still fire, and this slice must not make it redundant or contradict it.**
4. ⭐ **THE STAMP IS THE SERVER'S, NOT THE CALLER'S.** ⭐ **A caller-supplied `at` is REFUSED.** ⭐ **The reason is feature 453's own defect — *"SQLite silently drops the UTC offset: time is UTC is not enforced, and dev and prod disagree"* — ⭐ **a caller-supplied instant inherits every timezone ambiguity the system already has; the server's clock has one.**
5. ⭐ **DO NOT ADD AN EVENT TABLE OR A `previous_at` COLUMN.** ⭐ **The ledger row is the fact; a fact that moved has to be replaced.** ⭐ **The corpus settled this shape twice** (features **523** and **537**) **and feature 421's reversal member is the correction mechanism.** ⭐ **A `previous_at` column would preserve one change and lose the second — and a restamped ledger row's whole problem is that the change is the point.**
6. ⭐ **THE ORDERING WITH THE SIBLING SLICE MUST BE EXPLICIT.** ⭐ **623 and 624 must land together or in the same PR** — ⭐ **two constructors, or two rules in two places, would let a caller honour one half of the row's identity and ignore the other.**
7. ⭐ **LAND WITH OR BEFORE FEATURE 421's WRITE PATH.** ⭐ **A guard with no write path constrains nothing.**
8. ⭐ **RECORD THE INTERACTION WITH 555 EXPLICITLY.** ⭐ **555's rule is the state this slice makes unreachable by rewrite; the two must AGREE on the ordering's wording** (⭐ **555 names `prepared_at`; this slice names the same column**).
9. ⭐ **RECORD THE DECISION IN THE FEATURE AND THE HANDOFF** — the charter is the owner's document and is **not** edited by this slice.

## Telegram interaction

**None.** ⭐ **This is a schema-and-service-rule slice: no bot command, no waiter screen change, no owner surface.** ⭐ **The `/sold_out` and `/leftover` paths write ledger rows and are therefore *affected* by this rule** — ⭐ **but this slice adds no bot command and changes no bot code.**

## Dependencies

- ⭐ **Feature 555** (`le31-a-ledger-row-can-be-stamped-before-the-batch-it-records-was-prepared`) — ⭐ **the ledger row's instant CONSTRAINT.** ⭐ **Read it FIRST.** ⭐ **This slice owns the *fixedness* of the instant; 555 owns the *ordering* the instant must satisfy.**
- ⭐ **Feature 421** (`le31-stockentry-append-only-linter-rule`) — ⭐ **the single write path and the append-only linter.** ⭐ **Read it FIRST.** ⭐ **Its *Out of scope* says verbatim: *"Writing the ledger itself. Nothing writes `StockEntry` today; this feature provides the **guard rails** for that future writer, not the writer."***
- ⭐ **THIS PASS'S SIBLING: feature 623** (`le31-the-ledger-row-can-be-re-pointed-at-another-batch`) — ⭐ **the ledger row's own batch pointer.** ⭐ **⭐ THE TWO MUST SHARE ONE CONSTRUCTOR** — ⭐ **a ledger row's identity is fixed in one place.**
- ⭐ **Feature 453** — the UTC-offset defect. ⭐ **Read it; this slice's stamp must not inherit it.**
- ⭐ **Feature 429** — the `created_at` convention contradiction. ⭐ **Read it; this slice adds no `created_at`.**
- ⭐ **Feature 568** — the batch's own preparation instant. ⭐ **Feature 582** — the batch's expiry instant. ⭐ **Feature 543** — the batch's window rule. ⭐ **Feature 447** — the refusal to sell from an expired batch. ⭐ **Feature 572** — the order line's kitchen timestamps.**
- ⭐ **Feature 470** — the ledger's delete guard. ⭐ **Feature 611** — the batch's delete guard. ⭐ **Feature 426** / **417** — the two FKs. ⭐ **Feature 432** — the reason/sign rule. ⭐ **Feature 374** — the derivation. ⭐ **Feature 419** — the sold-out inverse. ⭐ **Feature 404** — the active-batch predicate. ⭐ **Feature 437** — the quantity type. ⭐ **Feature 413** — the trigger vocabulary.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. ⭐ **Should a restamp be REFUSED, or accepted and corrected by an appended reversal row?** ⭐ **Recorded default: REFUSED at the write path, with the *appended reversal* as the operator's way forward.** ⭐ **The reason is feature 421's reversal member — *"a ledger that cannot be corrected is a ledger people are tempted to edit"* — ⭐ **and feature 521's discipline (*"the operator must be told what is missing, not merely that the operation failed"*): a refusal with no way forward is a rule operators route around.**
2. ⭐ **May the caller supply the instant at all?** ⭐ **Recorded default: NO — the server stamps it.** ⭐ **The reason is feature 453's own defect (the charter says *"Time is UTC"* and SQLite silently drops the offset) — ⭐ **a caller-supplied instant inherits that ambiguity; ⭐ **and the ledger's whole claim is that it records what happened, which is a fact about the world, not a parameter.** ⭐ **The implementer must refuse a caller-supplied `at` rather than merely ignoring it, so the refusal is visible.**
3. ⭐ **Should the row's instant be allowed to *precede* its batch's `prepared_at` in any case — e.g. a stock correction recorded before the morning's prep was logged?** ⭐ **Recorded default: NO — feature 555's ordering stands unchanged.** ⭐ **The reason is 555's own reasoning and the ledger's semantics: a movement cannot predate the thing it moved.** ⭐ **This slice does not re-open 555's ordering; it only makes it unreachable by rewrite.**
4. ⭐ **Should the rule cover the *other* direction — a row stamped after its batch expired, or after the service day ended?** ⭐ **Recorded default: NO — that is a different question.** ⭐ **The reason is the corpus's neighbours: feature **447** owns the refusal to sell from an expired batch, and feature **582** owns the batch's expiry instant's mutability.** ⭐ **A row stamped late is a *late sale*; a row stamped early is a *row that lies about its own batch*.** ⭐ **They are different facts and this slice is the second one.**
5. ⭐ **Should the ledger row's identity be one rule (batch **and** instant together) rather than two?** ⭐ **Recorded default: ONE constructor, two named helpers.** ⭐ **The reason is the sibling slice's shape: ⭐ **623 owns the batch, this slice owns the instant, and ⭐ **the two must be the same constructor so a caller cannot honour one half and ignore the other.** ⭐ **The implementer must not write a second constructor.**
6. ⭐ **Should this become a corpus-wide "every ledger row's identity is fixed" policy?** ⭐ **Recorded default: NO — this slice is the `at` column only.** ⭐ **The reason is the corpus's sibling slices (421 for the append-only mechanism, 441 for the coherence rule, 623 for the row's batch) each carry the same recorded default, and the three must AGREE on the shape — ⭐ **but they are **not** merged, because each is a different column with a different failure mode.**

## Why this matters

⭐ **THE LEDGER ROW'S INSTANT IS THE ONLY THING THAT SAYS *WHEN*.** ⭐ **LE31's schema has no `created_at` on any table** — ⭐ **the module docstring claims it, and **not one table has it** (⭐ **feature 429 owns that contradiction**) — ⭐ **so for a ledger row, `at` is the sole record of when the movement happened, and there is nothing to cross-check it against.** ⭐ **Restamp it and the row has no second witness.**

⭐ **THE STATE THIS SLICE CLOSES IS ONE THE CORPUS SPECIFICALLY BANNED, IN A SPECIFIC CONTRACT, FOR A SPECIFIC REASON.** ⭐ **Feature 555 exists because *"a sale is of food that was not yet made"* is not a real thing** — ⭐ **a row stamped before its own batch's preparation describes a movement out of a batch that did not exist.** ⭐ **555 closed that door at the *write*.** ⭐ **This slice closes the same door against the *rewrite*.** ⭐ **A rule that only guards the entrance of a building does not stop someone from rearranging the furniture inside it.**

⭐ **THE FAILURE IS SILENT, AND IT IS ABOUT THE ONE FACT THE LEDGER EXISTS TO HOLD.** ⭐ **A ledger is a record of movements, and a movement has two parts: **what** moved, and **when**.** ⭐ **This slice is about the *when*.** ⭐ **And the *when* is what the owner reads the ledger *for* — ⭐ **which dish went out before the dinner rush, which stock was consumed before the batch expired, which movements fall inside the service day that the shift is being reconciled against.** ⭐ **A ledger whose timestamps can be rearranged cannot answer a single one of those questions.**

⭐ **AND IT COMPOUNDS WITH THE CORPUS'S OTHER INSTANT RULES.** ⭐ **The corpus has already built a whole family of instant rules** — ⭐ **feature 542 (`visit` span), 544 (`shift` span), 543 (batch window), 555 (ledger row vs batch), 556 (order line vs visit), 570 (served vs visit closed), 572 (the line's kitchen timestamps), 568 (the batch's preparation instant), 582 (the batch's expiry instant).** ⭐ **Every one of them reads a timestamp that is freely rewritable in the shipped schema, and every one of them is enforced *at the write*.** ⭐ **This slice is the one that says the timestamps are not rewritable at all — ⭐ **and without it, the other nine are all rules about values that can be changed after they were checked.**

⭐ **THE TRUTHFUL LIMIT OF THIS SLICE, STATED PLAINLY.** ⭐ **No shipped code writes a `StockEntry` today** (⭐ **feature 421 records it verbatim**) ⭐ **so this defect is **LATENT, not corrupting**.** ⭐ **The defect is execution-proven against the real schema; the frequency is not evidenced, and this contract keeps the two claims apart.** ⭐ **But the schema is what every future writer will read, and the writer is what feature 421 is building — ⭐ **this slice is the guard rail that writer needs, and it must land with or before it.**

## Evidence

- ⭐ **THE EXECUTION:** `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_b_c_ledger.py`, run against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file. ⭐ **12 checks, 0 failures** (⭐ **the file also proves THIS PASS'S PICK B — see feature 623's Evidence**). ⭐ **The probe is re-runnable and its exit code is load-bearing.**
- ⭐ **THE PROBE'S OWN DISCIPLINE, STATED SO A REVIEWER CAN CHECK IT:** ⭐ **one INSERT per row**, ⭐ **one connection per phase**, ⭐ **every write committed explicitly**, ⭐ **read-backs on a **fresh** connection.**
- ⭐ **THE RAW FETCHES:** `/tmp/le31-brainstorm-2026-12-24/` (70 files / 6,051,545 bytes, re-derived by the parent from disk: `gh/` 50 / 5,176,167 B, `openalex/` 6 / 757,534 B, `hn/` 12 / 58,152 B, `ph/` 1 / 43,957 B, ROOT 1 / 15,735 B; **helper scripts live OUTSIDE the raw tree** at `/opt/data/le31-brainstorm-2026-12-24-scripts/`). ⭐ **The anti-fabrication canary returns 0 non-zero matches over every raw file.** ⭐ **ScienceDirect was NOT attempted (blocked on this VPS).**
- **The corpus reads:** feature **555** (the instant constraint), **421** (the write path and the linter), **623** (this pass's sibling), **453** (the UTC-offset defect), **429** (the `created_at` contradiction), **568** / **582** / **543** / **447** (the batch's instants and window), **572** (the order line's timestamps), **470** / **611** (the delete guards), **426** / **417** (the two FKs), **432** (the reason/sign rule), **374** (the derivation), **419** (the sold-out inverse), **404** (the active-batch predicate), **437** (the quantity type), **413** (the trigger vocabulary), **523** / **537** (the event-not-column precedent), **521** (the refusal shape).
- ⭐ **THE PARENT'S OWN OWNERSHIP RE-DERIVATION** on 2026-12-24, over the whole corpus (**1,272 files**): ⭐ *"`stock_entry` … `at` … (rewrit|restamp|revis|mutab)"* → **0 files**; ⭐ *"ledger row … (instant|timestamp) … (rewrit|restamp)"* → **1 file**, ⭐ **which is feature 555's own *Description*, describing the moment its rule fires — not a rule about the instant moving**; ⭐ *"restamp"* → **0 files.**
- ⚠️ **POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in `/opt/data/le31-verify-venv-2026-12-10`) — ⭐ **every Postgres row is proved from the DDL rendering and dialect behaviour, not a live round trip, and this contract says so rather than implying a live test.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The ordering rule** (`at >= batch.prepared_at`) — feature **555** owns it. ⭐ **Recorded here so a later pass does not re-derive it.**
- ⭐ **The ledger row's own batch pointer** — ⭐ **THIS PASS'S PICK B (feature 623).** ⭐ **A sibling slice on the same table; not merged.** ⭐ **The two must share one constructor.**
- ⭐ **The append-only linter rule and the single write path** — feature **421** owns it. ⭐ **Recorded here so a later pass does not re-derive it.**
- ⭐ **The UTC-offset defect** — feature **453** owns it. ⭐ **The `created_at` convention contradiction** — feature **429** owns it.
- ⭐ **`batch.prepared_at`** — feature **568**. ⭐ **`batch.expires_at`** — feature **582**. ⭐ **The batch's window rule** — feature **543**. ⭐ **The refusal to sell from an expired batch** — feature **447**.
- ⭐ **The order line's kitchen timestamps** (`fired_at`, `ready_at`, `served_at`) — feature **572** owns them. ⭐ **Not re-picked.**
- ⭐ **The ledger row's own delete guard** — feature **470**. ⭐ **The batch's own delete guard** — feature **611**.
- ⭐ **The `ref_order_item_id` FK** — feature **426**. ⭐ **The `by_user_id` FK** — feature **417**. ⭐ **The reason/sign rule** — feature **432**. ⭐ **The `qty_remaining` derivation** — feature **374**. ⭐ **The sold-out inverse** — feature **419**. ⭐ **The active-batch predicate** — feature **404**. ⭐ **The quantity-type constraint** — feature **437**.
- ⭐ **THE SHIFT'S THREE MONEY COLUMNS** — ⭐ **THIS PASS'S PICK A (feature 622).** ⭐ **A sibling slice on a different table; not merged.**
