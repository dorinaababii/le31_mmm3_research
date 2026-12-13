# le31-the-table-s-seat-count-can-be-rewritten-after-the-party-is-seated — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/590-le31-the-table-s-seat-count-can-be-rewritten-after-the-party-is-seated.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `590`
- Slug: `le31-the-table-s-seat-count-can-be-rewritten-after-the-party-is-seated`
- Contract file: `features/590-le31-the-table-s-seat-count-can-be-rewritten-after-the-party-is-seated.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A table's seat count is the denominator of the capacity rule, and it is freely rewritable.**

`table_.seats` is a bare `int = 4` with no `CHECK`. Executed on 2026-12-13, the database accepted `seats = 40`, then `seats = 1` (below a seated party of four), then `seats = -3` — and the schema carries **zero `CHECK` constraints across all ten tables**.

**Executed on 2026-12-13 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probes are `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_seats.py` and `probe_two_three.py`):

```
=== P1: Table.seats rewritten after a party is seated ===
  B1  table_.seats BEFORE                    = 4
  B1  UPDATE table_ SET seats=40              -> ACCEPTED
  B1  table_.seats AFTER                     = 40
  B3  UPDATE table_ SET seats=1  (below party_size=4) -> ACCEPTED  seats=1
  B4  UPDATE table_ SET seats=-3               -> ACCEPTED  seats=-3
  B5  CHECK constraints on table_             = 0
  B6  tables in the database                  = 10
  B6  CHECK constraints across all tables     = 0
  B8  plain SELECT id,label,seats FROM table_ -> [(1, 'T1', -3)]
  B8  cross-check: SUM(seats) over 1 row(s) = -3

=== P2: shrink Table.seats below a SEATED party (the violation direction) ===
  C1  BEFORE: table_.seats=4  visit.party_size=4  -> rule (party<=seats): HOLDS
  C2  UPDATE table_ SET seats=1                 -> ACCEPTED
  C2  AFTER : table_.seats=1  visit.party_size=4  -> rule (party<=seats): *** VIOLATED ***
  C2  a party of 4 is seated at a 1-seat table
  C3  plain SELECT id,label,seats FROM table_  -> [(1, 'T1', 1)]
  C3  cross-check SUM(seats) over 1 row(s)   -> 1
  C3  cross-check MAX(seats) over 1 row(s)   -> 1
  C4  visits whose party EXCEEDS its table's seats -> [(1, 4, 1)]
  C4  count = 1
```

⭐ **THE CONTROL IS THE POINT.** `C1` shows the rule **holds** before the write, and `C2` shows it **violated** after it — ⭐ **the same pair of numbers, before and after one accepted `UPDATE`.** ⭐ **And `C4` counts the bad rows: after the fix, that count must be **0** — ⭐ **it is a property, not a report of one bad row.**

⭐ **THE CORPUS OWNS THE NUMERATOR AND NOBODY OWNS THE DENOMINATOR.** ⭐ **Feature **533** owns the mutability of `visit.party_size` — the *numerator* of `party_size <= Table.seats`. ⭐ **Feature **414** owns the comparison. ⭐ **Feature **501** owns the lower bound. ⭐ **Feature **486** owns the browser-side guard. ⭐ **No feature owns the mutability of `table_.seats` — the *denominator*.**

⭐ **AND THE SHIPPED SCREEN PRINTS THE VALUE.** `index.html`, `renderFloor()`, verbatim:

```js
<div class="label">${t.label} <span style="color:var(--fg-muted);font-weight:400;font-size:12px;">· ${t.seats} seats</span></div>
```

⭐ **The waiter reads the seat count on the floor card; feature 486's guard compares against it; and it is the one number nobody may not quietly replace.**

⭐ **FEATURE 533 ALREADY WROTE THE GENERAL FORM OF THIS DEFECT — FOR THE OTHER HALF OF THE COMPARISON.** Verbatim:

> *"**Feature 414's rule was satisfied at the moment of seating and is now silently violated afterwards.** … **The rule holds on entry and evaporates on the stored value.**"*

⭐ **533 fixed that for the numerator. The denominator was left.** ⭐ **A comparison has two inputs; the corpus protected one.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probes are `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_seats.py` and `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_two_three.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code writes a `Table` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`), so the defect is **LATENT, not corrupting**. ⭐ **But feature **414**'s seating write site and feature **486**'s browser guard both read this column, and both are coming — ⭐ **the moment either lands, this value has a reader whose rule it can break.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — **the `Table.seats` column's declaration and its guard.** ⭐ **Read-only for everything else: this slice changes no other model, no other column and no table name.**
- ⭐ **A service helper for the guard** — ⭐ **there is no `Table` write path today; the guard lands as a helper the future table-create / re-plate route will call.** ⭐ **This slice must NOT create that route.**
- ⭐ **The new change-event table** (option (b) only) — ⭐ **a new `SQLModel` table mirroring feature **533**'s visit-composition change event and feature **532**'s bill-money change event.**
- ⭐ **The seating write site** — ⭐ **feature **414** owns it; this slice attaches its guard to it, and if 414 has not landed the implementer must say so rather than duplicate the route.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE MODEL AND THE ONE WRITE PATH, AND ITS SCOPE IS ONE COLUMN.**

## Endpoints and contracts added

⭐ **NONE.** The charter names no table-write endpoint and this slice does not add one. ⭐ **The guard attaches to feature **414**'s seating write site and to the table-creation route that does not exist yet.**

## Telegram interaction

None. ⭐ **This slice adds no Telegram surface.** The corpus's telegram rule is about the **kitchen side** (`backend/app/bot/cook_bot.py`) and this slice touches no bot command, no notification, and no message. ⭐ **The floor card's `· ${t.seats} seats` rendering is not changed — ⭐ **the value it prints becomes stable, which is the point.**

## Verification protocol (end-to-end acceptance path)

1. ⭐ **Build LE31's real schema** from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file — ⭐ **the parent's probes are the reference implementation and they are re-runnable:** `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_seats.py` and `probe_two_three.py`.
2. ⭐ **Seed**: one `app_user` (role `server`), one `table_` (`seats = 4`), and one `visit` at that table with `party_size = 4, adults = 4, children = 0`.
3. ⭐ **Assert the BASELINE first** (the parent measured these on 2026-12-13): `seats = 40` → **ACCEPTED**; `seats = 1` → **ACCEPTED**; `seats = -3` → **ACCEPTED**; `CHECK` constraints on `table_` → **0**. ⭐ **A regression test that never saw the baseline fail proves nothing.**
4. ⭐ **Assert the FIX**: a seat-count write while a visit is open is **refused** (or produces an event, per the branch the implementer records); a seat-count write while **no** visit is open is **accepted**; a write of `seats = -3` is **refused** (⭐ **after feature **501** lands — see below**).
5. ⭐ **Assert the INVARIANT, not just the guard**: ⭐ **after the fix, `SELECT COUNT(*) FROM visit v JOIN table_ t ON t.id = v.table_id WHERE v.party_size > t.seats` must be **0**.** ⭐ **This is the property `C4` measured as a count of bad rows; after the fix it is asserted as a property.** ⭐ **A test that only checks "the UPDATE was refused" does not check the rule.**
6. ⭐ **Assert the NEGATIVE CONTROL**: a seat-count write on a table with **no** open visit must still be **accepted** — ⭐ **this is the check that catches a guard written so broadly that a table can never be re-plated.**
7. ⭐ **Run the test suite on SQLite and state the Postgres position.** ⭐ **Feature **427** owns SQLite's unenforced foreign keys — cite it; do not re-implement it.**
8. ⭐ **Re-run the parent's probes against the fixed schema** and confirm the `C4` count is 0 and the `B4` write is REFUSED.

## Rollback / feature-removal path

⭐ **Fully reversible, and cheaply so:** drop the guard (or the event table). ⭐ **No data is rewritten and no migration is destructive** — ⭐ **the guard is a rule, not a data transformation. ⭐ **Note the asymmetry: dropping the guard restores the defect, so the rollback is a *known-regression* rollback and must say so.**

## What remains safe if removed

- ⭐ **Everything else.** This slice adds a rule to **one column** on **one table**. ⭐ **Removing it leaves the table, the visit, the bill and every money derivation exactly as they are today** — ⭐ **which is today's state, and today's state is the state in which a party of four can sit at a one-seat table.**
- ⭐ **Feature 414's capacity comparison** — untouched and correct without this slice; ⭐ **this slice makes the value it compares *stable*, and does not change the comparison.**
- ⭐ **Feature 501's lower bound** — untouched; ⭐ **501's `CHECK (seats >= 1)` must survive this slice and must still refuse `seats = -3`.**
- ⭐ **Feature 486's browser-side guard** — untouched.
- ⭐ **Feature 533's visit-composition change event** — untouched; ⭐ **the sibling on the numerator.**

## Adjacent work (recorded, NOT picked)

- ⭐ **`visit.party_size`'s mutability** — feature **533**, filed, `build`. ⭐ **The numerator of the same comparison. Owned; not re-picked.**
- ⭐ **The capacity comparison itself** — feature **414**, filed, `build`.
- ⭐ **The browser-side capacity guard** — feature **486**, filed, `build`.
- ⭐ **`Table.seats`' lower bound** — feature **501**, filed, `build**.
- ⭐ **`Table.label`'s uniqueness** — feature **455**, filed, `build**.
- ⭐ **`Table.section`'s spelling rule** — feature **460**, filed, `build`.
- ⭐ **`Table.(x, y)`'s uniqueness** — feature **520**, filed, `build**. ⭐ **520's own *Out of scope* explicitly disclaims `Table.seats`.**
- ⭐ **`Table.status` and the seat idempotency** — feature **388**, filed, `build**.
- ⭐ **The peak party count** — feature **416**, filed as `defer`. ⭐ **Parked; not revived.**
- ⭐ **The party-composition comparison** (`party_size` vs `adults + children`) — feature **423**, filed.
- ⭐ **`children <= adults`** — feature **584**, filed.
- ⭐ **The shipped seat form's `min`/`max` attributes** — feature **466**, filed.
- ⭐ **The `Table.seats` upper bound** — 414's Open Question 2. ⭐ **An owner decision, recorded here and not decided.**
- ⭐ **The `Table.seats` default of `4`** — an owner decision (414's own words). ⭐ **Untouched.**
- ⭐ **The "one party per table" model and divisible tables** — 414's Open Question 3. ⭐ **Recorded here and not decided.**

## Linear status

⭐ **THE LINEAR MCP WRITE ENDPOINT WAS PROBED BY THE PARENT ON 2026-12-13 AND IS BLOCKED.** ⭐ **No issue was created for this slice and no project attachment occurred.** ⭐ **The fallback JSON records the probe's live `requestId`** — ⭐ **do not copy a requestId from a prior pass; read it from `/opt/data/le31-brainstorm-2026-12-13.linear-fallback.json`.**
