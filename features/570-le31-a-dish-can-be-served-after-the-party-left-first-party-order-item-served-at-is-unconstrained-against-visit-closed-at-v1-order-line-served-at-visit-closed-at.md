# Feature 570 — A dish can be served after the party left: `OrderItem.served_at` is unconstrained against `Visit.closed_at`, and the dish was carried to a table that was already paid for

> **Pick B of Daily Brainstorm 2026-12-04.** **FIRST-PARTY — the defect is in LE31's own schema, and it is proven by EXECUTION against LE31's real schema, not by reading.**
>
> **⭐ THIS IS THE LAYER LENS, AND IT IS THE SECOND HALF OF A RULE THAT IS ALREADY OWNED.**
> Feature **556** owns *"an order line cannot predate its visit"* — `order_item.fired_at` against `visit.opened_at`. ⭐ **That is the line's START against the visit's START.** This contract is the line's **END** against the visit's **END**.
>
> ⭐ **Feature 556's own *Out of scope* enumerates the sibling pairs it did NOT take, verbatim:**
> > *"**`Visit.closed_at` vs `Visit.opened_at`.** That is **feature 542**. **`Batch.expires_at` vs `Batch.prepared_at`.** That is **feature 543**. **`Bill.paid_at` vs the visit's span.** That is **feature 554**. **Do not bundle any of them.**"*
>
> ⭐ **Three pairs are enumerated. `OrderItem.served_at` vs `Visit.closed_at` is not among them — and it is the fourth member of the same family, on the table the family started on.**

## Goal

**Make it impossible for a dish to be served after the party it belonged to left.**

Concretely:

1. **A database-level rule** on `order_item` that refuses a row whose `served_at` is later than the `closed_at` of the visit it references.
2. **The rule stated once**, in a form that behaves identically on SQLite (charter §3.1 dev) and Postgres (prod).
3. **One regression test** that fails on today's schema and passes on the fixed one.

## Scope

- **A portable database-level rule** on `order_item` that refuses a row whose `served_at` is after its visit's `closed_at`.
- **The three nullable-instant cases** — `fired_at`, `ready_at` and `served_at` are independently nullable, and a line may legitimately carry only some of them — **each handled explicitly**, not by accident.
- **One regression test** that fails on today's schema and passes on the fixed one.
- **One documented note** in `PROJECT_CHARTER.md` §4 recording that a dish cannot be served after its party left.

## Out of scope

- **The intra-line coherence rule** (`status` ↔ timestamps, and `fired_at ≤ ready_at ≤ served_at`). That is **feature 452**, and it owns it completely — 556's *Out of scope* records that 452's three proposed `CHECK` constraints were executed by the parent and confirmed to reject all six out-of-order mutations. ⭐ **This slice does not add, modify or re-implement 452's rule, and does not change 452's constraint names.**
- **The timestamps' own mutability** — whether `fired_at` / `ready_at` / `served_at` can be rewritten after the line exists. Feature **452**'s HANDOFF records it as *"a separate question … Not taken."* **This slice does not own it.** ⭐ **See *Open questions* 3 — this is the sharpest edge of this contract's scope.**
- **`order_item.fired_at` vs `visit.opened_at`.** That is **feature 556** — filed. ⭐ **Do not bundle. 556 is the line's start against the visit's start; this is the line's end against the visit's end.**
- **`visit.closed_at` vs `visit.opened_at`.** Feature **542**. **`batch.expires_at` vs `batch.prepared_at`.** Feature **543**. **`bill.paid_at` vs the visit's span.** Feature **554**. ⭐ **All three are separate slices on separate tables with separate owners.**
- **`visit.opened_at`'s mutability.** Feature **566** — filed 2026-12-04, the same day. **Not touched.**
- **`visit.closed_at`'s mutability.** ⭐ **No feature owns it — see *Open questions* 4.** This contract does not own it either; **this contract constrains a line against the visit's close, and says nothing about whether the close itself may move.**
- **The order line's dish.** Feature **537**. **The order line's course.** Feature **550**. **The order line's quantity.** Feature **531**. **The status transition log and the actor.** Feature **379**. **Not touched.**
- **`OrderItem` has no `by_user_id`.** Feature **379** records it. **This slice does not add an actor column.**
- **An order line added to a closed, already-paid visit.** Feature **436** owns the active-visit write guard. ⭐ **This is a different rule: 436 refuses the *act of adding* the line; this contract constrains a line's *instant* against the visit's *closing*.**
- **Ticket aging.** Feature **09** owns it. **This slice does not change what the kitchen board displays.**
- **Any `StockEntry` change, any `Batch` change, any `Bill` change.**
- **Any Telegram command, any new dependency, any migration framework, any change to `backend/app/routers/`.**

## Description

### What the schema actually is

`OrderItem` carries three instants — `fired_at`, `ready_at`, `served_at` — **all three independently nullable**:

```python
class OrderItem(SQLModel, table=True):
    __tablename__ = "order_item"
    id: int | None = Field(default=None, primary_key=True)
    visit_id: int = Field(foreign_key="visit.id", index=True)
    menu_item_id: int = Field(foreign_key="menu_item.id")
    qty: int = 1
    unit_price: Decimal = Field(max_digits=10, decimal_places=2)
    course: str | None = None
    status: ItemStatus = ItemStatus.new
    notes: str | None = None
    fired_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
    ready_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
    served_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
```

`Visit` carries `opened_at` and `closed_at` — `closed_at` is **nullable** (the visit is open until it is closed).

⭐ **And the schema has ZERO `CHECK` constraints across all ten tables** — the parent verified this by reading `sqlite_master` from a database built from `models.py` verbatim: `tables with a CHECK constraint: 0 of 10`. ⭐ **There is no mechanism of any kind that can carry this rule.**

### The defect, executed

**Executed on 2026-12-04 by the parent** — LE31's real schema (`SQLModel.metadata.create_all` on a throwaway SQLite file, `backend/app/models.py` verbatim), then:

```
=== C: a line served AFTER the visit was closed ===
  visit.closed_at = 2026-12-04 07:04:43.151866
  line.served_at  = 2026-12-04 12:04:43.151866  (5 h AFTER the visit closed)
  ==> ACCEPTED. The dish was 'served' 5 hours after the party left.
  The row's own sequence (fired<=ready<=served) still holds -- the gap is to the VISIT.
```

⭐ **The intra-line sequence is intact and the row is still a legal `order_item` by every rule that exists.** The line was fired, cooked and carried — **five hours after the party left and the bill was paid.** The kitchen's ledger (feature 374's derivation) decrements for it. The bill does not charge for it. ⭐ **The row's own coherence and its relation to its visit are two different questions, and only the first one has an owner.**

### The shape of the defect: a covered concept, an uncovered INSTANCE

⭐ **This is the seventh finding shape, and it is worth being precise about which concept is covered.**

- **The CONCEPT** — *"an order line's instants must be consistent with the visit they belong to"* — **is covered**: feature 556 exists, and it owns a rule of exactly this form.
- **The INSTANCE** — *the line's **last** instant against the visit's **last** instant* — **is not covered**, and feature 556's own *Out of scope* enumerates three sibling pairs without naming it.

⭐ **And the corpus-wide grep agrees.** The parent swept all **1,155** `features/` + `specs/` files:

| grep | hits | reading |
|---|---|---|
| `a line served after the guest left` | **0** | **the instance is unowned** |
| `served_at[^.]{0,60}(rewrit\|mutab\|immutab\|chang)` | 3 | 425's *"do not change `served_at`'s meaning"* (a disclaimer), 537's HANDOFF's *"likewise rewritable, 0 corpus hits, not taken"* (a hand-off), 425's HANDOFF (a disclaimer) |
| `served_at[^.]{0,80}(closed_at\|visit)` | 16 | **all of them are feature 556** (the `fired_at` vs `opened_at` rule) |
| `fired_at[^.]{0,80}(closed\|visit)` | 21 | 556, 566, 554, 555, 429 — **all the START-side pairings** |
| `ready_at before served_at` / the trio together | 90 / 86 | **feature 452's intra-line rule and its many readers** |

⭐ **Read the second row carefully: the corpus has ALREADY recorded that `served_at` is "likewise rewritable" with "0 corpus hits, not taken."** That is a **second hand-off**, in feature 537's HANDOFF, about the *mutability* question. ⭐ **This contract does not take the mutability question** (see *Out of scope*) — but it must say so explicitly, or the two hand-offs will be confused for each other.

### Why it matters: three consequences, in order of severity

1. **⭐ The kitchen's ledger and the money disagree, silently and in both directions.** A dish served after the party left decrements the batch's stock (feature 374's `SUM(qty_delta)`) and appears in the kitchen's movement log — but it is on no bill, so it is in no revenue figure. ⭐ **This is the exact harm feature 436 named for the write path, reproduced at the instant layer: *"the stock ledger and the money disagree, and the disagreement is silent in both directions."***
2. **⭐ The kitchen's aging lies.** Feature **566** already made this point about `fired_at`: *"The kitchen's aging lies… a dish's 'how long has this been waiting' number is computed from an instant that can be moved."* ⭐ **The same applies at the other end**: a dish "served" five hours after the party left makes the kitchen's service-time figure read as **five hours**, or — if the instant is moved — as nothing at all.
3. **⭐ The guest can dispute a bill correctly, again.** *"You charged me for the tiramisu and it never came"* — and LE31's answer is that the line's `served_at` says it was served. That is true. It is not an answer. ⭐ **The defect is not that the line exists; it is that its instant is unconstrained.**

### The third-party instrument

`FreeOpenSourcePOS/FloCafe` (**MIT ✓ §3.2 STRICTLY-COMPATIBLE**, ★220/⑂110, TypeScript + Electron, SQLite, **created 2026-05-07 = created_before_window_start; pushed 2026-12-03T07:07:32Z = IN-WINDOW BY PUSH ONLY**, 46,380 KB, `archived=false`, 43 open issues; **all fields parent-verified via direct `GET /repos/`**; README read in full, 37,556 B).

Its README, verbatim:

> *"**Keep kitchen staff and baristas in sync with a digital ticket board. Drag orders from waiting to preparing to ready, track prep times, and eliminate lost paper tickets.**"*
>
> *"**Record stock deliveries, waste, and manual adjustments, track unit costs, and review complete movement audit logs.**"*
>
> *"**end-of-shift cash drawer reconciliations**"*
>
> *"**Offline-first architecture:** Local SQLite storage with auto-migrating schema and fail-closed safety."*

⭐ **The transferable primitive is the phrase *"track prep times"* combined with *"complete movement audit logs"* — and the fact that the two sit in a system that also keeps *end-of-shift cash drawer reconciliations*.** A ticket board that tracks a dish's prep time, a movement log that records every stock movement, and a shift that reconciles the drawer — ⭐ **those three are the same accountability chain.** The dish's instant, the stock's movement, and the shift's closing account.

**⭐ And the "fail-closed safety" phrase is the mechanism this contract wants.** A POS whose schema *fails closed* refuses a write that would make its state impossible. LE31's schema **fails open**: an impossible order line is accepted, silently, and the corruption is absorbed by the system's own derivations.

**What does NOT transfer:** `FloCafe` is an **Electron desktop application with a multi-counter LAN architecture, a KDS served on its own port, split payments, multi-tender, loyalty points, thermal receipt and kitchen printing, and multi-currency with per-country tax tables (SEK, EUR, …)**. LE31 has **one waiter screen, one kitchen bot, one manager report, one currency, and `method = cash | card` only** (charter §3.2 excludes payment-gateway integration). ⭐ **The architecture does not transfer; the *shape* does: a state machine that refuses impossible transitions, and a log that records every movement against a named accountability window.**

## Data model

### The rule, written once

> **A dish cannot be served after the party left.** An `order_item` whose `served_at` is later than the `closed_at` of the visit it references is **refused**.

### The three nullable instants — the rule must handle each explicitly

⭐ **This is the part that is easy to get wrong, and feature 556's own text names the trap.** The three instants are **independently nullable**, and a line may legitimately carry only `served_at`, or only `ready_at`, or none. So:

- **`served_at IS NULL`** → the dish was not served. **No rule applies.** This is the common case (a line that is still `new`).
- **`served_at IS NOT NULL` and the visit's `closed_at IS NULL`** → the visit is still open. **No rule applies.** ⭐ **The visit may close later — and a line served before the close is fine.**
- **`served_at IS NOT NULL` and the visit's `closed_at IS NOT NULL`** → ⭐ **the rule fires: `served_at ≤ closed_at` must hold.**

⭐ **AND THE NULL-SEMANTICS TRAP (feature 91's shape, re-stated because it will bite here).** In SQL three-valued logic, a `CHECK` that evaluates to `UNKNOWN` **PASSES**. So a `CHECK` written as `served_at <= (SELECT closed_at FROM visit WHERE id = visit_id)` would, for a line whose visit has `closed_at IS NULL`, evaluate to `UNKNOWN` and **pass** — which happens to be correct here, but **by accident, not by decision.** ⭐ **And it is NOT portable**: a `CHECK` constraint in SQLite **cannot reference another table** at all. ⭐ **This rule therefore cannot be a `CHECK`; it must be a trigger (Postgres) plus a regression test (both engines) — exactly the recommendation feature 436 made for the same class of rule.**

### The portable enforcement

⭐ **Read feature 556's implementation before writing this one.** It is the same family, on the same table, and it already solved the portability problem for the start-side pairing:

- **Postgres**: a `BEFORE INSERT OR UPDATE` trigger on `order_item` that reads the visit's `closed_at` and raises.
- **SQLite**: ⭐ **a `CHECK` cannot reference another table, so SQLite gets the same behaviour through a trigger — which SQLite *does* support** — or through the application guard plus a test. ⭐ **The portable guarantee is the BEHAVIOUR, not the mechanism.** The behaviour is: *the write is refused, on both engines.*

### The application-layer guard

⭐ **The database is the belt; the application is the braces.** The rule must also be expressible in Python — `backend/app/services/` — so that a write path which forgets the trigger still refuses. ⭐ **There is no order-taking write path today** (the parent verified: `backend/app/routers/` holds only `__init__.py` and `tables.py`, and `backend/app/services/` does not exist), so **this slice supplies the rule and the tests, and does not build a router.** Feature **02** owns the route; feature **452** owns the status↔timestamp primitive.

## Implementation steps

1. **Read `features/556-…` and `features/452-…` first.** Two neighbouring owners of two neighbouring rules on the same table. **Do not write a second, competing rule.**
2. **Write the regression tests FIRST and watch them fail on the unfixed code:**
   - `test_a_line_cannot_be_served_after_its_visit_closed` — the load-bearing one. **This test must fail on the unfixed code.** ⭐ **Assert it by the write being REFUSED and the `order_item` count being unchanged** — not by an exception type, which is mechanism-specific.
   - `test_a_line_served_before_its_visit_closed_is_accepted` — the positive case.
   - `test_a_line_served_while_its_visit_is_still_open_is_accepted` — ⭐ **the visit's `closed_at` is NULL. This must pass.** ⭐ **This is the test that stops the rule being written as "every served line must have a closed visit", which would be wrong.**
   - `test_a_line_with_no_served_at_is_accepted` — ⭐ **the nullable case.**
   - ⭐ **`test_a_line_with_only_ready_at_is_accepted`** — a line that was ready but not served, with a **closed** visit. ⭐ **This is the case a naive implementation breaks, and it is the one that must be right: a line ready-but-not-served at close is a real kitchen state (the guest left before the dessert was plated).**
3. **Implement the rule** in the portable form 556 established — trigger on Postgres, equivalent behaviour plus a test on SQLite. ⭐ **Assert the same behaviour on both engines; do not assert the same mechanism.**
4. **Record the rule in `PROJECT_CHARTER.md` §4**, one line, quoted in the commit message.
5. **Do not** add a `CHECK` on `served_at` against the row's own instants (452 owns that), do not touch `fired_at` vs `opened_at` (556), do not add a `by_user_id` (379), do not build an orders router (02), do not touch `Visit` or `Bill` (542, 554).

## Telegram interaction

**None.** There is no `/serve` command and none is proposed.

**This is stated explicitly because the Telegram surface is where most of LE31's features land, and a reader should not expect one here.** ⭐ **One consequence is worth naming: the cook's bot has no serve command today** — the kitchen's side of a dish's lifecycle is entirely in the waiter screen's `bumpStatus` (the shipped `index.html` walks `STATUS_FLOW = ['new','preparing','ready','served']`). ⭐ **So when the serve write path is eventually built, this rule must be in it — exactly as feature 436 recorded for its own guard.** ⭐ **Record the ordering explicitly: this rule lands with, or before, the write path that sets `served_at`.**

## Dependencies

- **Charter P0 row 43** — *"Waiter can browse today's menu and add items to the active visit."*
- **Charter P0 row 47** — the bill close, which is what sets the visit's `closed_at`.
- **Charter §3.1** — SQLite (dev) / Postgres (prod). ⭐ **The rule must behave identically on both.**
- **Charter §7** — *"End-to-end before commit."*
- **Feature 556** — **`order_item.fired_at` vs `visit.opened_at`.** ⭐ **ORDERING: this slice must not re-implement or extend 556's rule. 556 is the START side; this is the END side.** Read 556's implementation first — it solved the same portability problem on the same table.
- **Feature 452** — the intra-line coherence rule and the status↔timestamp primitive. ⭐ **Read it so this slice does not build a second, competing transition mechanism.**
- **Feature 542** — `visit.closed_at` vs `visit.opened_at`. **Do not bundle.**
- **Feature 543** — `batch.expires_at` vs `batch.prepared_at`. **Do not bundle.**
- **Feature 554** — `bill.paid_at` vs the visit's span. **Do not bundle.**
- **Feature 566** — `visit.opened_at`'s mutability. **Not touched.**
- **Feature 436** — the active-visit write guard. ⭐ **A different rule; do not bundle.**
- **Feature 379** — the status transition log and the actor. **Not touched.**
- **Feature 02** — the order-taking route, which will write lines. ⭐ **ORDERING: the guard goes into 02's implementation, or 02 must not ship without it.**
- **`le31-conventions`**, **`le31-v1-feature-pattern`**, **`le31-handoff-spec`** — the mandatory skill list for the coding agent.

**Nearest siblings — read these so this slice does not open them:**

- **`features/556-…`** — the nearest sibling. **Read first.**
- **`features/452-…`** — the intra-line rule.
- **`features/542-…`** / **`features/554-…`** — the other two timestamp pairs 556 enumerated.
- **`features/566-…`** — the visit's open instant.
- **`features/436-…`** — the write guard.

## Open questions

1. **Should a dish that was `ready` but never `served` be allowed on a closed visit?** ⭐ **Recorded default: yes — the line is accepted and remains visible to the kitchen as un-served.** ⭐ **This is the honest answer** (the guest left before the dessert was plated; the food was made and then wasted), and it is why the rule is written on `served_at` alone and not on "the line has any instant". ⭐ **But the operational consequence must be recorded: a `ready` line on a closed visit is a WASTE event that LE31 does not record** — the ledger's `waste` reason (charter P2 row 51) is written against a **batch**, not a line. ⭐ **That gap is a real one, and it is recorded here rather than solved here.**
2. **Should the rule be a hard refusal or a warning?** ⭐ **Recorded default: a hard refusal**, matching feature 436's 409 and feature 542's 554's posture. ⭐ **The reason is the same as 436's: a warning that a later write path ignores is not a rule.** ⭐ **But the ordering matters: 436's guard refuses the *act* of adding a line to a dead visit; this refuses an *instant* that says the dish went out after the guest did. ⭐ **The second is easier to hit by accident** — a stale client, a retried request, a timezone bug — so the refusal must carry a *reason* the operator can act on, not a bare 409.
3. **Should `served_at` (and `ready_at`, and `fired_at`) be immutable once written?** ⭐ **Recorded default: not owned here.** Feature **452**'s HANDOFF records this as *"a separate question … Not taken"*, and feature 537's HANDOFF records the same for the trio: *"likewise rewritable, 0 corpus hits, not taken."* ⭐ **This contract constrains a line against its visit; it says nothing about whether the line's own instants may move.** ⭐ **The two questions interact and the interaction is recorded: if `served_at` is freely rewritable, then a rule that says "`served_at ≤ closed_at`" can be satisfied by rewriting `served_at` backwards — so this contract's rule is a floor, not a guarantee.** ⭐ **A later pass must pick up the mutability question; this one does not take it, and says so here so the two are not confused.**
4. **Should `visit.closed_at` itself be immutable?** ⭐ **Recorded default: not owned here.** ⭐ **No feature owns `visit.closed_at`'s mutability** — features **542** (the span's order), **556** (the line's start), **554** (the bill's paid instant) and **566** (`opened_at`) all touch a *different* column. ⭐ **This is the honest boundary of this contract: it makes the rule checkable, but the value it checks against is itself writable.** ⭐ **Recorded, not picked — and it is the strongest candidate for a future pass.**
5. **What about a line whose visit is closed and whose `served_at` is exactly equal to `closed_at`?** ⭐ **Recorded default: accepted** (`≤`, not `<`). The same instant for "the guest left" and "the last dish went out" is a boundary case, not an error.
6. **Does the rule apply to `fired_at` and `ready_at` too?** ⭐ **Recorded default: no, not in this slice.** A dish can legitimately be *fired* during the service and the visit closed a moment later; ⭐ **the asymmetric case — fired before the close, served after it — is exactly the defect, and it is caught by the `served_at` rule alone.** ⭐ **Adding the other two would be a second rule on the same table and would land as a second slice.**

## Why this matters

**⭐ Because the corpus owns half of a rule and not the other half, and the half it owns makes the unowned half invisible.** Feature 556's title says *"An order line can be served before its visit opened"* — and it is entirely correct. ⭐ **But a reader who has read 556 has every reason to believe the line-vs-visit question is settled. It is not.** It is settled for the start and open for the end. ⭐ **That is the most dangerous shape a gap can have: not an absence, but a presence that implies more than it delivers.**

**⭐ Because a dish that arrives after the guest left is the single most expensive thing a restaurant can get wrong, and LE31's schema accepts it.** Executed: **five hours after the party left**, with the intra-line sequence intact and every existing rule satisfied. The kitchen's ledger moves; the money does not. ⭐ **The guest can dispute the bill correctly and LE31's answer is a timestamp that was written by a client and never checked.**

**⭐ Because the kitchen's own numbers become unreadable.** A dish "served" five hours after the party left gives the kitchen a service time of five hours. ⭐ **And a service time computed from a rewritable instant is a number the owner cannot trust** — feature 566 already made that point for the kitchen's *waiting* number, and it applies with equal force to the *served* number.

**⭐ Because the failure is silent in both directions at once, which is the signature of the worst failures.** Feature 436 named the shape exactly: *"a defect that leaves two subsystems disagreeing, with no surface where the disagreement can appear, is not a bug that gets noticed — it is a bug that gets believed."* ⭐ **The stock ledger says the dish was sold. The bill says it was not. Neither is wrong. Nothing reconciles them, because there is no reconciliation surface.** And the schema has **zero `CHECK` constraints across all ten tables** — so there is no mechanism that could have carried the rule even if someone had written it.

**⭐ And because the fix is small, portable, and testable.** One rule, in one place, in the same form 556 already established. ⭐ **It is the cheapest kind of defect to close and the most expensive kind to leave open.**

## Evidence

**First-party, proven by EXECUTION** (parent-run probes, against LE31's real schema built from `backend/app/models.py` verbatim, `SQLModel.metadata.create_all` on a throwaway SQLite file):

- **The defect itself** — a line whose `served_at` is **five hours after** its visit's `closed_at` was **ACCEPTED**, with the intra-line sequence (`fired ≤ ready ≤ served`) intact.
- **`PRAGMA table_info(order_item)`** — the three instants are **independently nullable** (`NOT NULL=0` for each, default None).
- **`tables with a CHECK constraint: 0 of 10`** — read from `sqlite_master` on the live database. ⭐ **There is no mechanism in LE31's schema that could carry this rule.**
- **The FK graph** — `order_item.visit_id → visit.id` exists; `visit.closed_at` is a plain nullable column.

**Third-party, parent-verified:**

| source | licence | §3.2 | stars/forks | created | pushed | in-window | size | verified by |
|---|---|---|---|---|---|---|---|---|
| `FreeOpenSourcePOS/FloCafe` | MIT | ✓ STRICTLY-COMPATIBLE | ★220 / ⑂110 | 2026-05-07 | 2026-12-03T07:07:32Z | **by PUSH ONLY** (`created_before_window_start`) | 46,380 KB | direct `GET /repos/` + README (37,556 B) |

⭐ **`FloCafe` is in-window by push only and its creation predates the window — that must be said plainly, not glossed.** It is a vocabulary reference for the *shape* (a ticket board that tracks prep times, a movement log, an end-of-shift drawer reconciliation, and a schema that fails closed). ⭐ **No line of its code is adopted**, and none is needed: the rule is a `CREATE TRIGGER`.

**Recorded, not picked (each verified by a corpus-wide grep over all 1,155 `features/` + `specs/` files, not by memory):**

| rule / concept | LE31 analogue | disposition |
|---|---|---|
| *"track prep times"* + *"complete movement audit logs"* + *"end-of-shift cash drawer reconciliations"* + *"fail-closed safety"* (`FloCafe`) | a served-at-after-close rule on a named shift | **PICKED (as the shape of the rule)** |
| `order_item.fired_at` vs `visit.opened_at` | the line's START vs the visit's START | **OWNED — feature 556** |
| `fired_at ≤ ready_at ≤ served_at`, `status` ↔ timestamps | the line's intra-row coherence | **OWNED — feature 452** |
| `visit.closed_at` vs `visit.opened_at` | the visit's own span | **OWNED — feature 542** |
| `bill.paid_at` vs the visit's span | the bill's instant | **OWNED — feature 554** |
| the trio's own mutability | *"likewise rewritable… 0 corpus hits, not taken"* (537's HANDOFF) | **RECORDED, NOT PICKED — see *Open questions* 3** |
| `visit.closed_at`'s own mutability | — | **⭐ RECORDED, NOT PICKED — no feature owns it. See *Open questions* 4.** |
| multi-counter LAN, KDS on its own port, split payments, loyalty, thermal printing, multi-currency (`FloCafe`) | — | **§3.2 / architecture — not adopted** |

**Anti-fabrication canary.** `grep -rlF 'LE31'` over every raw third-party payload fetched this pass returns **0 hits**. The check was run by the parent over the raw files on disk, not over a summary. ⭐ **No external artifact mentions LE31; a "verbatim" quote that did would be invented.**

**The dedup, done as a corpus-wide grep on the SUBJECT, not as a filename check and not from memory.** ⭐ **The decisive number: `a line served after the guest left` → 0 hits across 1,155 files.** The nearest hits are feature 556's own start-side rule and feature 452's intra-line rule — **and 556's *Out of scope* enumerates three sibling pairs without naming this one.** ⭐ **Five greps, each pointing at a *different* rule, and none at this one.** That is the layer lens finding an instance that a concept-level sweep would have reported as covered.

**Adjacent evidence — the shipped surface.** ⭐ **The shipped `index.html` advances a line's status through `STATUS_FLOW = ['new','preparing','ready','served']` via `bumpStatus`, and sets **no timestamps at all** — it never writes `fired_at`, `ready_at` or `served_at`.** ⭐ **So the defect is latent in the shipped surface**: no shipped code writes the column this rule constrains. ⭐ **This is stated plainly, and it is why the fix is a schema rule plus tests rather than a UI change** — and why the ordering note in *Telegram interaction* matters: the write path that sets `served_at` does not exist yet, so the rule must be in place **before** it is built, not after.

## Evidence — the boundary of this contract

**Fully reversible.** The rule is a trigger plus tests. **Removing the trigger restores today's behaviour exactly.**

**The one non-reversible element** is the *refusal* — once a served-after-close line cannot be written, any code that relied on writing one must change. ⭐ **That is the point, and it is why the ordering note is load-bearing: the write path does not exist yet, so nothing has to be rewritten today.**

**What this contract does NOT own:** the line's start against the visit's start (556), the line's intra-row coherence (452), the visit's own span (542), the bill's instant (554), the visit's open instant (566), the write guard (436), the status transition log and the actor (379), the ticket board's display (09).
