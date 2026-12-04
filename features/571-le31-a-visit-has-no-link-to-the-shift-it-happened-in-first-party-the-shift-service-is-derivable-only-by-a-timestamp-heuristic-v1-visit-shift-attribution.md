# Feature 571 — A visit has no link to the shift it happened in: the shift's service is derivable only by a timestamp heuristic, and three reasonable heuristics disagree on the same visit

> **Pick C of Daily Brainstorm 2026-12-04.** **FIRST-PARTY — the defect is in LE31's own schema, and it is proven by EXECUTION against LE31's real schema, not by reading.**
>
> **⭐ THE SHIFT IS LE31'S ACCOUNTABILITY UNIT AND IT CANNOT SEE ITS OWN SERVICE.** The `Shift` row holds `opening_float`, `counted_cash` and `variance` — a money verdict about a window of time. The `Visit` row holds the party, the lines and the bill — the service that happened. **Nothing relates them.**
>
> **⭐ AND THE CORPUS ALREADY NAMED THE ADJACENT GAP, IN FEATURE 391'S OWN WORDS, AND DID NOT CLOSE IT.** Feature **391** (*the `Payment` table and the `Shift`↔`Payment` money edge*), line 61, verbatim:
> > *"**2. Nothing links a bill or a payment to a shift — in either direction.** The string `shift_id` appears **nowhere** in `backend/app/models.py`."*
>
> ⭐ **391 names the BILL and the PAYMENT. It does not name the VISIT.** The visit is the third case, and it is the one the shift's service count actually needs.

## Goal

**Make a visit name the shift it happened in, so that "what did this shift serve" is a question with one answer instead of three.**

Concretely:

1. **`Visit` names the shift it belongs to** — one nullable FK column, `shift_id`, with the semantics stated once.
2. **The membership rule is written down** — including the case that makes every heuristic wrong: **a visit that spans a shift boundary.**

## Scope

- **`Visit.shift_id`** — a nullable foreign key to `shift.id`, indexed, with the exact semantics stated in *Data model*.
- **The membership rule** — written down in one place: which shift a visit belongs to, and what happens when a visit straddles two shifts.
- **The portable enforcement** — a formulation that behaves identically on SQLite (charter §3.1 dev) and Postgres (prod).
- **A regression test** that fails on today's schema and passes on the fixed one.
- **A documented note** in `PROJECT_CHARTER.md` §4 recording that a visit belongs to a shift.

## Out of scope

- **`Batch.shift_id`** — the batch's owning shift. That is **feature 569**, this pass's pick A. ⭐ **Two tables, two columns, two owners, one shared rule. Deliberately landed as two slices.**
- **The `Payment` table and the `Shift`↔`Payment` money edge.** Feature **391** — filed. ⭐ **391 owns the shift's *cash* membership. This contract owns the shift's *service* membership.** Different tables, different owners. **Do not bundle.**
- **`Shift.opened_at`'s mutability.** Feature **567** — filed 2026-12-04. **Not touched.**
- **`visit.opened_at`'s mutability.** Feature **566** — filed 2026-12-04, the same day. **Not touched.**
- **`visit.closed_at`'s mutability.** ⭐ **No feature owns it — see *Open questions* 4.** **This contract does not own it either.**
- **`visit.closed_at` vs `visit.opened_at`.** Feature **542**. **Not touched.**
- **`bill.paid_at` vs the visit's span.** Feature **554**. **Not touched.**
- **`order_item.served_at` vs `visit.closed_at`.** Feature **570**, this pass's pick B. ⭐ **Two slices on the same day, same family, separate owners.**
- **`bill.paid_at` vs `visit.opened_at`.** Feature **554**. **Not touched.**
- **The business-day boundary.** Feature **405** owns the business date. ⭐ **This slice does not redefine the service day** — but it must not contradict it. See *Open questions* 3.**
- **`Shift`'s own columns** (`opening_float`, `counted_cash`, `variance`, `by_user_id`). Features **536**, **426**, **567**. **Not touched.**
- **The shift close route and the variance derivation.** Feature **426**. **Not touched.**
- **`avg dwell`'s population rule.** Feature **428**. **Not touched.**
- **The owner-facing shift recap surface.** Feature **69**. **Not touched.**
- **Any Telegram command, any new dependency, any migration framework, any change to `backend/app/routers/`.**

## Description

### What the schema actually is

`Visit` has eight columns: `id`, `table_id`, `server_id`, `opened_at`, `closed_at`, `party_size`, `adults`, `children`.

**There is no `shift_id`.** The only foreign keys are `server_id → app_user.id` and `table_id → table_.id`.

`Shift` has seven columns: `id`, `opened_at`, `closed_at`, `opening_float`, `counted_cash`, `variance`, `by_user_id`.

⭐ **Executed on 2026-12-04 by the parent** — the FK graph read out of a live database built from `backend/app/models.py` verbatim (`SQLModel.metadata.create_all` on a throwaway SQLite file):

```
  visit columns: ['id', 'table_id', 'server_id', 'opened_at', 'closed_at',
                  'party_size', 'adults', 'children']
  a column naming the shift: NONE
  visit's FKs: [('server_id', 'app_user', 'id'), ('table_id', 'table_', 'id')]
  ==> visit reaches shift: NO EDGE. Only via opened_at/closed_at (mutable timestamps).

  shift columns: ['id', 'opened_at', 'closed_at', 'opening_float',
                  'counted_cash', 'variance', 'by_user_id']
  shift's FKs: [('by_user_id', 'app_user', 'id')]
  ==> shift reaches only app_user. It reaches no service entity at all.
```

⭐ **`shift` is the only table in LE31's schema with a money verdict and no relation to any table that records work.** `batch` relates to `menu_item`; `stock_entry` relates to `batch`; `order_item` relates to `visit` and `menu_item`; `bill` relates to `visit`; `derived_tip` relates to `bill`. ⭐ **`shift` relates to nothing but the user who opened it.**

### The defect, executed: three reasonable heuristics, three different answers

The rule in use today is implicitly *"a visit belongs to the shift whose window contains it"*. ⭐ **But "contains" has three defensible readings, and they disagree.**

**Executed on 2026-12-04 by the parent** — a day shift, a night shift that begins exactly when the day shift ends, and one visit that straddles the boundary:

```
  day shift   1: 2026-12-03 08:00:00 .. 2026-12-03 16:00:00
  night shift 2: 2026-12-03 16:00:00 .. 2026-12-04 07:00:00
  visit       1: 2026-12-03 15:30:00 .. 2026-12-03 16:30:00

  --- the two numbers that should agree ---
   day shift: by_close=0  by_open=1  by_overlap=1
   night shift: by_close=1  by_open=0  by_overlap=1
```

⭐ **READ THAT TABLE AGAIN. It is the whole finding.**

| heuristic | day shift | night shift |
|---|---|---|
| **by the visit's OPEN instant** | 1 visit | 0 visits |
| **by the visit's CLOSE instant** | 0 visits | 1 visit |
| **by OVERLAP** | 1 visit | 1 visit |

**Three defensible readings of one sentence, and they assign the same visit to the day shift, to the night shift, or to both.** ⭐ **None of them is wrong. That is what makes it dangerous: there is no error to find, no exception to raise, no row that looks broken.** The shift's service count is a *choice*, and the choice is made implicitly, per query, by whoever wrote the query.

**And the consequence, executed:**

```
  day shift: opening_float=100.00 counted_cash=120.00 variance=20.00
  The owner asks: 'which tables did we serve in this shift?'
     day shift / by_close    -> 0 visits
     day shift / by_open     -> 1 visits
     day shift / by_overlap  -> 1 visits
     night shift / by_close    -> 1 visits
     night shift / by_open     -> 0 visits
     night shift / by_overlap  -> 1 visits
```

⭐ **A shift with a €20.00 variance cannot explain its own variance.** The owner's next question after *"the drawer is €20 short"* is always *"which tables did we serve?"* — and **the schema's answer depends on which of three heuristics the reader happened to implement.**

### Why it matters: four consequences, in order of severity

1. **⭐ The shift's variance cannot be explained, and it cannot be audited.** Feature **391** made the shift's expected cash *computable* by giving it a set of `Payment` rows. ⭐ **But a payment says money moved; it does not say what was served.** The reconciliation the owner performs is *"we served these tables, we took this money, and the drawer says this"* — and one third of that sentence is a heuristic. ⭐ **The 91st-pass lesson applies exactly: *"the dangerous corruption is the one the system's own derivations absorb."*** A wrong service count is not reported anywhere, because nothing compares two derivations.
2. **⭐ The shift's covers are not derivable, and the charter asks for them.** Charter **P1 row 48** — *"Manager dashboard shows covers today, sales, tips, avg dwell, top items"* — and charter **P1 row 49** — the end-of-shift reconciliation. ⭐ **"Covers today" is a count of visits; "this shift's covers" is the same count over a window.** The second has no source. Feature **428** owns the *open-visit* exclusion from `AVG` — ⭐ **it is about which visits to EXCLUDE, not about which shift they belong to.**
3. **⭐ The business-day rule and the shift rule will disagree.** Feature **405** owns the business date and records that *"A `Visit` opened at 23:30 belongs to Friday, but a `Shift` spanning midnight belongs to …"*. ⭐ **That sentence is this contract's existence**: the corpus already knows the two windows disagree, and the disagreement has to be *resolved by a named edge*, not by a heuristic applied to each side separately.
4. **⭐ The inputs are mutable.** Features **566** (`visit.opened_at`) and **567** (`shift.opened_at`) make both ends of the heuristic **freely rewritable in place**. ⭐ **So the shift a visit belongs to can change without any visit row changing** — the same class as the 91st-pass finding, one level up.

### The third-party instrument

`IliasJf/retail-pos` (**MIT ✓ §3.2 STRICTLY-COMPATIBLE**, ★0/⑂0 — **no traction evidence in either direction**, Python + PySide6, SQLite, **created 2026-12-03T17:22:18Z and pushed 2026-12-03T17:33:26Z = IN-WINDOW BY BOTH FIELDS**, 908 KB, `archived=false`, 8 open issues; **all fields parent-verified via direct `GET /repos/`**; README read in full, 2,227 B).

Its README, verbatim:

> *"**Stock, batches and expiry (FEFO), stocktaking, purchases, suppliers, promotions and coupons**"*
>
> *"**Cash shifts, returns with supervisor approval, Z report, backups**"*

⭐ **The transferable primitive is the concept of a Z REPORT itself.** A Z report is the end-of-shift account: **what was sold, what was taken, and what the drawer held.** ⭐ **It is a single artefact that joins goods and money for one shift — and it is only possible because the system can say which transactions belong to the shift.** LE31 has the shift and the service and no way to join them.

**A second, independent instrument — the roast-domain one:** `artisan-roaster-scope/artisan` (**AGPL-3.0 — §3.2 STRICTLY-INCOMPATIBLE → vocabulary reference only**, ★1252/⑂372, Python, **created 2015-03-13 = created_before_window_start; pushed 2026-12-03T15:12:49Z = IN-WINDOW BY PUSH ONLY**, 1,088,309 KB, `archived=false`; **all fields parent-verified via direct `GET /repos/`**; README read in full, 32,252 B). Its release notes record **"roast scheduling"** (v3.0.0) and a **"batch manager"** (v3.2.0) as *separate features* — ⭐ **a domain where the session and the batch are distinct objects and the software needed an explicit manager to relate them.** Same gap, one domain over.

**What does NOT transfer:** `retail-pos` is a **Python + PySide6 desktop supermarket POS with barcodes, a weighing scale, TVA (Moroccan tax), multi-currency, suppliers, promotions and coupons**; `artisan` is **desktop roast-profile control with thermocouples, MODBUS and MQTT**. LE31 has **one waiter screen, one kitchen bot, one manager report, one currency, and `method = cash | card` only** (charter §3.2 excludes online ordering, delivery, reservations and payment-gateway integration). ⭐ **Neither architecture transfers. The vocabulary does — and the vocabulary is a single word: an accountability unit that can see its own service.**

## Data model

### The column

```python
class Visit(SQLModel, table=True):
    ...
    # The shift this visit happened in.
    # NULL = the visit happened outside any shift (legitimate: the party was
    # seated before the first shift opened, or after the last one closed).
    # When set, it is the ONLY authority on membership -- opened_at and
    # closed_at are evidence, not identity.
    shift_id: int | None = Field(default=None, foreign_key="shift.id", index=True)
```

### The membership rule, written once

> **A visit belongs to the shift it names.** A visit with `shift_id IS NULL` belongs to no shift and is reported as *served outside any shift*. The shift's window (`opened_at`, `closed_at`) is **never** used to determine membership, because it is mutable (features 566 and 567) and because **two shifts may abut and a visit may straddle the boundary.**

⭐ **The straddling case is the reason the rule is a name and not a window test.** The parent executed it: a visit opened at 15:30 and closed at 16:30 across a day shift ending at 16:00 and a night shift beginning at 16:00. ⭐ **The rule "the visit belongs to the shift it was OPENED in" is the one to write, and it must be written because nothing else is defensible** — but it is a *choice*, so the choice is made explicitly and recorded.

### The portable enforcement

⭐ **Read feature 569's implementation before writing this one** — it is the same kind of column, added by the same pass, and it establishes the pattern for a nullable FK that names a shift.**

```sql
-- the edge.  SQLite needs PRAGMA foreign_keys=ON to enforce it --
-- feature 427 owns that pragma and must land first, or in the same PR.
ALTER TABLE visit ADD COLUMN shift_id INTEGER REFERENCES shift(id);
```

⭐ **THE NULL-SEMANTICS TRAP (feature 91's shape, re-stated because it bites here).** In SQL three-valued logic, a `CHECK` evaluating to `UNKNOWN` **PASSES**. ⭐ **And a `CHECK` in SQLite cannot reference another table at all.** So the edge is a `FOREIGN KEY` (with feature 427's pragma), and **the rule about which shift is a business rule carried by the write path and a test** — exactly as feature 436 concluded for the same class of rule.

## Implementation steps

1. **Read `features/569-…` first.** It is this pass's pick A: the same kind of column, on the sibling table, and it establishes the nullable-FK pattern. **Do not build a second, competing pattern.**
2. **Write the regression tests FIRST and watch them fail on the unfixed code:**
   - `test_a_visit_names_its_shift` — a visit written with `shift_id` round-trips; **must fail on the unfixed code** (the column does not exist).
   - `test_a_visit_may_name_no_shift` — `shift_id = NULL` is **ACCEPTED** and reads back as NULL. ⭐ **This test must pass on the fixed code, and it is the one that stops a later implementer tightening the rule into "every visit belongs to a shift".**
   - ⭐ **`test_the_owning_shift_is_not_derived_from_the_timestamps`** — **the load-bearing one.** Two shifts that abut, one visit that straddles the boundary, `shift_id` naming the day shift: the read-back returns **the named** shift. **This test must fail if the implementation derives membership from `opened_at` or `closed_at`.**
   - `test_a_visit_named_against_its_window_is_honoured` — the visit's `opened_at` says 15:30 and its `shift_id` says the night shift. The membership is the **named** shift. ⭐ **This is the "the timestamp is evidence, not identity" test.**
   - `test_a_visit_opened_before_any_shift_may_name_a_shift` — a visit opened at 06:00 with `shift_id` naming the 09:00 shift is **ACCEPTED.** ⭐ **This test stops the fix from becoming the bound rule that features 542/554/556 already own.**
3. **Add the column** to `backend/app/models.py`, `Visit`, with the docstring above.
4. **Add the write path.** ⭐ **There is no visit write path today** — the parent verified that `backend/app/services/` does not exist and `backend/app/routers/` holds only `__init__.py` and `tables.py`. **This slice supplies the column, the rule and the tests, and does NOT build a seat route.** Feature **02** and feature **538** own the write paths.
5. **Record the rule in `PROJECT_CHARTER.md` §4**, one line, quoted in the commit message.
6. **Do not** add `Batch.shift_id` (feature 569 owns that), do not touch `Shift` (536, 426, 567), do not touch `visit.opened_at` (566), do not add a Telegram command, do not touch any router.

## Telegram interaction

**None.** There is no `/seat_in_shift` command and none is proposed.

**This is stated explicitly because the Telegram surface is where most of LE31's features land, and a reader should not expect one here.** ⭐ **One consequence is worth naming: the cook's `/start_today` flow (charter P0 row 44) and the waiter's seat flow (charter P0 row 42) both create or open the entities this column links.** ⭐ **When those write paths are built, the shift must be named at write time** — because the window heuristic is not available to a writer who does not know which shift is open, and because the window is mutable.

⭐ **Record this explicitly so a later pass does not mistake "the column exists" for "the column is populated".**

## Dependencies

- **Charter P0 row 42** — *"Waiter can seat a party at any free table and capture `party_size`, `adults`, `children`."* ⭐ **The write path that will populate `shift_id`.**
- **Charter P1 row 48** — *"Manager dashboard shows covers today, sales, tips, avg dwell, top items."*
- **Charter P1 row 49** — *"End-of-shift cash reconciliation computes expected vs counted cash and stores variance."* ⭐ **The shift is the accountability unit; this contract makes its *service* half nameable.**
- **Charter §3.1** — SQLite (dev) / Postgres (prod). ⭐ **The rule must behave identically on both.**
- **Charter §7** — *"End-to-end before commit."*
- **Feature 569** — **`Batch.shift_id`, this pass's pick A.** ⭐ **ORDERING: this slice must not re-implement 569's column or its pattern. Read 569 first.**
- **Feature 391** — the `Payment` table and the `Shift`↔`Payment` money edge. ⭐ **391 owns the shift's *cash* membership; this contract owns the shift's *service* membership. Different tables, different owners.**
- **Feature 405** — the business-day boundary. ⭐ **Not redefined here; see *Open questions* 3.**
- **Feature 567** — `shift.opened_at`'s mutability. **Not touched.**
- **Feature 566** — `visit.opened_at`'s mutability. **Not touched.**
- **Feature 542** — `visit.closed_at` vs `visit.opened_at`. **Not touched.**
- **Feature 554** — `bill.paid_at` vs the visit's span. **Not touched.**
- **Feature 570** — `order_item.served_at` vs `visit.closed_at`, this pass's pick B. ⭐ **A separate slice, a separate owner.**
- **Feature 426** — the shift close route and the variance derivation. **Not touched.**
- **Feature 428** — `avg dwell`'s population rule. **Not touched.**
- **Feature 427** — `PRAGMA foreign_keys` on SQLite. ⭐ **ORDERING: 427 must land FIRST, or in the same PR, or the FK is declared but unenforced.**
- **`le31-conventions`**, **`le31-v1-feature-pattern`**, **`le31-handoff-spec`** — the mandatory skill list for the coding agent.

**Nearest siblings — read these so this slice does not open them:**

- **`features/569-…`** — this pass's pick A, the same pattern on the sibling table. **Read first.**
- **`features/391-…`** — the shift's *cash* edge, and the sentence that names this gap.
- **`features/405-…`** — the business day.
- **`features/566-…`** / **`features/567-…`** — the two mutable window ends.
- **`features/427-…`** — the pragma.

## Open questions

1. **When a visit straddles a shift boundary, which shift does it belong to?** ⭐ **Recorded default: the shift it was OPENED in.** ⭐ **The alternatives were executed and they disagree** — *by open* → the day shift; *by close* → the night shift; *by overlap* → **both**, which double-counts. ⭐ **"The shift it was opened in" is the default because the party's service began then, and because the count that matters — covers — is a count of parties *seated*.** ⭐ **But the cost is stated plainly: a party seated at 15:30 and served a dessert at 16:30 is counted in the day shift while the dessert's revenue may land in the night shift's payments.** ⭐ **That is a real mismatch and it is the honest reason the owner may prefer a different rule.**
2. **Should `shift_id` be nullable?** ⭐ **Recorded default: yes.** A party seated before the first shift opens (the owner serves a walk-in at 07:00) is legitimate. ⭐ **And the NULL state must be REPORTED, not merely permitted** — a visit outside any shift is exactly the kind of state that, once invisible, is lost forever.
3. **How does this interact with the business day (feature 405)?** ⭐ **Recorded default: this slice does not redefine the service day, and 405 does not need to know about this column.** ⭐ **A visit's business date comes from 405's rule; a visit's shift comes from its name.** ⭐ **Where they disagree — a visit opened at 23:30 on Friday, in the shift that opened at 20:00 Friday — both are right: Friday's service, Friday's shift.** ⭐ **The one case to watch is the shift that *spans* midnight; 405 owns that decision and this contract must not preempt it.**
4. **Should `visit.closed_at` be immutable?** ⭐ **Recorded default: not owned here.** ⭐ **No feature owns `visit.closed_at`'s mutability** — 542 (the span's order), 554 (the bill's instant), 556 (the line's start) and 566 (`opened_at`) all touch a *different* column. ⭐ **This is the honest boundary of this contract: it makes the rule checkable, but the value it checks against is itself writable.** ⭐ **Recorded, not picked — and it is the strongest candidate for a future pass.**
5. **Should the shift's service count be a stored number or a derived one?** ⭐ **Recorded default: derived.** ⭐ **This is feature 374's lesson applied to a new field** — *"derive, never store"* — and feature 553's: *"the derive-never-store discipline as `batch.qty_remaining`, applied to a different dimension."* ⭐ **A stored count would be wrong the moment a visit's `shift_id` is corrected, and there is no event to catch it.** ⭐ **But the derivation is a `COUNT` over `Visit` where `shift_id = X`, and that is only cheap because the column is indexed.**
6. **Does adding this column change `Visit`'s construction sites?** Today there are none (verified by execution: `backend/app/services/` does not exist). ⭐ **Recorded default: no construction site changes; the column defaults to NULL and the write paths populate it when they are built.** ⭐ **A later implementer must not read "the column exists" as "the column is populated".**

## Why this matters

**⭐ Because the shift is the only accountability unit LE31 has, and it is blind to the work it is accountable for.** The shift holds `opening_float`, `counted_cash` and `variance`. ⭐ **Executed: `shift` reaches exactly one table — `app_user`. It reaches no service entity at all.** Every other table in LE31's schema reaches its neighbours; the shift reaches nobody.

**⭐ Because three reasonable implementations of one sentence give three different answers, and none of them is wrong.** Executed: a visit straddling a shift boundary is counted by the day shift under one heuristic, by the night shift under a second, and by **both** under a third. ⭐ **There is no exception, no broken row, no failed write — and therefore no signal anywhere that the answer is arbitrary.** ⭐ **This is the purest form of the 91st-pass failure: a number the system derives and never checks.**

**⭐ Because the charter asks for the number twice and the schema cannot produce it.** Charter P1 row 48 asks for **covers**; charter P1 row 49 asks for the end-of-shift reconciliation. ⭐ **Covers today is a count over a business day (feature 405); covers this shift is a count over a window, and the window is a guess.**

**⭐ Because the corpus already knows the two windows disagree.** Feature 405 records that *"A `Visit` opened at 23:30 belongs to Friday, but a `Shift` spanning midnight belongs to …"* — ⭐ **a sentence that is a deferred question about exactly this relationship.** A deferred question that is never closed becomes a permanent ambiguity in the schema.

**⭐ And because the fix is one nullable column and one written rule — and because the NULL state it creates is a state the operator needs to SEE.** *"A party we served that is in no shift"* is exactly the kind of thing a restaurant owner would want on a report, and exactly the kind of thing that, once invisible, is lost forever. ⭐ **One nullable column, one written rule, one report line — the same shape as feature 569, on the sibling table, for the same reason.**

## Evidence

**First-party, proven by EXECUTION** (parent-run probes, against LE31's real schema built from `backend/app/models.py` verbatim, `SQLModel.metadata.create_all` on a throwaway SQLite file):

- **The three-heuristic table** — day shift `by_close=0, by_open=1, by_overlap=1`; night shift `by_close=1, by_open=0, by_overlap=1`. ⭐ **The same visit, three answers.**
- **`PRAGMA table_info(visit)`** — 8 columns, **none naming a shift**.
- **`PRAGMA foreign_key_list(visit)`** — `server_id → app_user.id`, `table_id → table_.id`. **No shift.**
- **The FK graph, all ten tables** — `shift`'s only outgoing edge is to `app_user`; **`shift` reaches no service entity.**
- **The variance with no explanation** — a day shift with `opening_float=100.00`, `counted_cash=120.00`, `variance=20.00`, and three different answers to *"which tables did we serve?"*.
- **`tables with a CHECK constraint: 0 of 10`** — read from `sqlite_master` on the live database. ⭐ **There is no mechanism in LE31's schema that could carry this rule.**

**Third-party, parent-verified:**

| source | licence | §3.2 | stars/forks | created | pushed | in-window | size | verified by |
|---|---|---|---|---|---|---|---|---|
| `IliasJf/retail-pos` | MIT | ✓ STRICTLY-COMPATIBLE | ★0 / ⑂0 | 2026-12-03T17:22:18Z | 2026-12-03T17:33:26Z | **by BOTH fields** | 908 KB | direct `GET /repos/` + README (2,227 B) |
| `artisan-roaster-scope/artisan` | AGPL-3.0 | ✗ **STRICTLY-INCOMPATIBLE → vocabulary reference only** | ★1252 / ⑂372 | 2015-03-13 | 2026-12-03T15:12:49Z | **by PUSH ONLY** (`created_before_window_start`) | 1,088,309 KB | direct `GET /repos/` + README (32,252 B) |

⭐ **`retail-pos` is the Z-REPORT instrument** — a shift's closing account of goods *and* money, which is only possible if the system can say which transactions belong to the shift. ⭐ **`artisan` is AGPL-3.0: §3.2 strictly-incompatible, so no line of its code may be adopted; its value is entirely its vocabulary** (a domain that needed an explicit batch manager to relate a batch to a schedule). ⭐ **Neither contributes code; both contribute the NAME of the edge.**

**Recorded, not picked (each verified by a corpus-wide grep over all 1,157 `features/` + `specs/` files, not by memory):**

| rule / concept | LE31 analogue | disposition |
|---|---|---|
| a Z report joining goods and money for one shift (`retail-pos`) | the shift's service count | **PICKED (as the shape of the edge)** |
| "roast scheduling" + "batch manager" as separate features (`artisan`) | the session↔batch relation | **PICKED (corroborating the shape)** |
| the `Shift`↔`Payment` money edge | `expected_cash` | **OWNED — feature 391** |
| *"Nothing links a bill or a payment to a shift — in either direction"* | **391's own words — the gap this contract closes for the VISIT** | **OWNED by 391 for bill/payment; the VISIT is this contract** |
| the business date / business day | service-day boundary | **OWNED — feature 405** |
| `visit.opened_at`'s mutability | — | **OWNED — feature 566** |
| `shift.opened_at`'s mutability | — | **OWNED — feature 567** |
| `visit.closed_at` vs `visit.opened_at` | the visit's span | **OWNED — feature 542** |
| `bill.paid_at` vs the visit's span | the bill's instant | **OWNED — feature 554** |
| `batch.shift_id` | the batch's owning shift | **PICKED as feature 569 — this pass's pick A** |
| `visit.closed_at`'s own mutability | — | **⭐ RECORDED, NOT PICKED — no feature owns it. See *Open questions* 4.** |
| barcode / scale / TVA / multi-currency / suppliers (`retail-pos`); thermocouples / MODBUS (`artisan`) | — | **§3.2 / architecture — not adopted** |

**Anti-fabrication canary.** `grep -rlF 'LE31'` over every raw third-party payload fetched this pass returns **0 hits**. The check was run by the parent over the raw files on disk, not over a summary. ⭐ **No external artifact mentions LE31; a "verbatim" quote that did would be invented.**

**The dedup, done as a corpus-wide grep on the SUBJECT, not as a filename check and not from memory:**

| grep | hits | reading |
|---|---|---|
| `shift's (visits\|parties\|covers)` | **0** | **no feature owns this rule** |
| `covers counted per shift` | **0** | no feature asks the question |
| `dwell[^.]{0,50}shift` | **0** | no feature computes a per-shift dwell |
| `visit[^.]{0,50}(belongs to\|is part of\|in\|during)[^.]{0,30}shift` | 2 | **both are feature 405** — the business-day rule, a *different* table's rule |
| `visit[^.]{0,40}shift_id\|shift_id[^.]{0,40}visit` | 1 | **feature 391's own statement that nothing links anything to a shift** |
| `visits?[^.]{0,40}(during\|in\|within)[^.]{0,30}(the \|this )?shift` | 1 | feature 405's HANDOFF, listing the tables that need a business date |

⭐ **Three greps return zero, and the three that do return hits return them for OTHER rules — 405's business day and 391's money edge.** ⭐ **That is the "many uses, and an exhaustive neighbours' list that omits it" signature: 405 enumerates `Batch`, `Visit`, `Bill` and `Shift` as the tables that need a business date — and the *relation between two of them* is nowhere in the corpus.**

**Adjacent evidence — the shipped surface.** ⭐ **The shipped `index.html` contains no notion of a shift at all** — the parent grepped the whole file: no `shift`, no `Shift`, no `variance`, no `opening_float`, no `counted_cash`. ⭐ **So the defect is latent in the shipped surface**: no shipped code writes a visit or a shift, so nothing is corrupted today. ⭐ **This is stated plainly, and it is why the fix is a schema rule plus tests rather than a UI change** — and why the ordering note in *Telegram interaction* matters: the write paths do not exist yet, so the rule must be in place **before** they are built.

## Evidence — the boundary of this contract

**Fully reversible.** The column is one nullable field; the rule is one sentence; the tests are additive. **Removing them restores today's behaviour exactly.**

**The one non-reversible element** is the *discipline* the column imposes: once visits name their shift, a visit that names the wrong shift is a **recordable error** rather than an invisible one. ⭐ **That is the point of the change — and it is why the reconciliation (a shift's named visits vs its cash) becomes worth building after this lands.**

**What this contract does NOT own:** the shift's cash membership (391), the batch's owning shift (569), the line's served-at against the visit's close (570), the business day (405), the visit's open instant (566), the shift's open instant (567), the visit's own span (542), the bill's instant (554), the shift close route and variance (426), the dwell population rule (428), the pragma (427), the seat and menu write paths (02, 538).
