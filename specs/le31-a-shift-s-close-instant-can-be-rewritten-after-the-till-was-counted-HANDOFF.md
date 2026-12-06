# le31-a-shift-s-close-instant-can-be-rewritten-after-the-till-was-counted — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/578-le31-a-shift-s-close-instant-can-be-rewritten-after-the-till-was-counted-first-party-shift-closed-at-is-freely-rewritable-in-place-and-the-reconciliation-window-moves-v1-shift-close-instant-immutability.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `578`
- Slug: `le31-a-shift-s-close-instant-can-be-rewritten-after-the-till-was-counted`
- Contract file: `features/578-le31-a-shift-s-close-instant-can-be-rewritten-after-the-till-was-counted-first-party-shift-closed-at-is-freely-rewritable-in-place-and-the-reconciliation-window-moves-v1-shift-close-instant-immutability.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A shift's close instant can be rewritten after the till was counted — and the money still adds up.**

`shift.closed_at` is a plain writable column. **The schema has zero `CHECK` constraints across all ten tables, exactly one `UNIQUE`, and zero triggers.** ⭐ **And the shift is the ONLY table in LE31 whose purpose is money** — its own docstring says *"For end-of-shift cash reconciliation."*

**Executed on 2026-12-06 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file; the re-runnable probe is `/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK A"):

```
BEFORE: (1, '2026-12-06 09:00:00.000000', '2026-12-06 23:00:00.000000', 120, 20)

=== A1: rewrite the close instant: 23:00 -> 09:30 (a 14-hour window becomes 30 minutes) ===
  UPDATE shift SET closed_at = '2026-12-06 09:30:00' WHERE id = 1
      -> ACCEPTED (rowcount=1)
    row now: (1, '2026-12-06 09:00:00.000000', '2026-12-06 09:30:00', 120, 20)
    => the MONEY is untouched (counted_cash 120, variance 20) and only the PERIOD moved.
    => a reader cannot tell: no event, no history, no trace.

=== A2: is feature 544's ordering rule ('closed_at >= opened_at') a DB constraint? ===
  SET shift.closed_at = NULL
      -> ACCEPTED (rowcount=1)
    row now: (1, '2026-12-06 09:00:00.000000', None)
  SET shift.opened_at = 2030-01-01 (far AFTER closed_at -> window INVERTED)
      -> ACCEPTED (rowcount=1)
    row now: (1, '2030-01-01 00:00:00', None)
    => NO: the ordering rule is a CONTRACT rule. The database accepts an inverted
       window, so the mutability above has nothing to fight.

=== A3: CONTROLS — the other shift columns, each owned elsewhere ===
  SET shift.by_user_id = 2 (Ana -> Bo)   [feature 575's column, NOT this slice]
      -> ACCEPTED (rowcount=1)
    row now: (1, 2, 120, 20)
  SET shift.opened_at = 18:00           [feature 567's column, NOT this slice]
      -> ACCEPTED (rowcount=1)
    row now: (1, '2026-12-06 18:00:00', None)
    => the shift row has NO guard on ANY of its columns. THIS slice is closed_at ONLY.
```

⭐ **THE CONTROL SAYS SOMETHING PRECISE: the shift row has no guard on ANY of its columns.** A2 shows the corpus's own ordering rule (feature **544**) is a *contract* rule, not a database rule — ⭐ **even a perfectly enforced ordering rule would not stop a rewrite that keeps the order valid.**

⭐ **THE CORPUS RECORDED THIS SIX TIMES AND PICKED IT ZERO TIMES — this slice is the one the chain was pointing at:**

| who | what it says, verbatim |
|---|---|
| **567** | *"**`shift.by_user_id` / `shift.opened_at` / `shift.closed_at` — rewritable, **0** corpus hits for the mutation. … The shift's own columns' mutability is a separate question, recorded here, not taken."* |
| **567** | *"**NOT TAKEN — see *Out of scope*.** … **Recorded as an adjacent open question, not taken.**"* |
| **575** | *"3. **Should `shift.closed_at`'s own mutability be taken here?** ⭐ **Recorded default: NO — it is not this slice.**"* |
| **575** | *"**not taken by this slice** … ⭐ **The strongest remaining candidate for a future pass**, and it is on the same table."* |
| **HANDOFF 575** | *"**not taken by this slice; the strongest remaining candidate for a future pass, on the same table.**"* |
| **HANDOFF 567** | *"**`shift.closed_at`'s mutability** — ⭐ **NOT taken.**"* |

⭐ **AND THE PARENT RE-DERIVED THE OWNERSHIP CLAIM INDEPENDENTLY** over all **1,173** corpus files: `shift.closed_at` appears in **95 files**; **7** match the concept in a Title or Goal — **426, 428, 454, 542, 544, 570, 573** — and **every one is a different concept**. ⭐ **Zero features claim `shift.closed_at`'s mutability.**

⭐ **THE SIBLING ON THE OTHER TABLE IS THE PROOF THAT THE GAP IS REAL: feature 573 filed `visit.closed_at`'s immutability on 2026-12-05.** ⭐ **The visit's close instant has an owner; the shift's does not.** Same column name, same nullable shape, same meaning ("when this stopped"), same defect — **one is owned, the other is not.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-verify-2026-12-06/proof_fixed.py`.**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code writes `shift` today** (there is no shifts router), so the defect is **LATENT, not corrupting**. ⭐ **But the write path is coming: feature 426's close endpoint writes `closed_at`, `counted_cash` and `variance` in one statement — and it will not notice that the close instant can be swapped afterwards, because that is a different question, and each of 567/575 said so.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, the datetime conventions and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/575-le31-a-shift-s-reconciler-can-be-rewritten-after-the-till-was-counted-…md` BEFORE implementing** — it is the corpus's authority on *this same table*, it owns `shift.by_user_id`, and ⭐ **its *Adjacent work* is where the invitation to this pick is written down.** ⭐ **And read `features/544-le31-a-shift-can-close-before-it-opened-…md`** — the *ordering* rule on the same two columns; ⭐ **the implementer must not re-implement it.** ⭐ **And read `features/573-le31-a-visit-s-close-instant-can-be-rewritten-after-the-fact-…md`** — the sibling on the other table, and the precedent for the exact shape of this defect. ⭐ **And read `features/413-le31-database-triggers-…md`** — it is the corpus's mechanism authority. ⭐ **And read features 566/567/568/572/573/574 — they are sibling immutability slices that each faced the same `CHECK`-cannot-do-this problem.**

## Files the slice touches

- **`backend/app/models.py`** — `class Shift` only: the rule, **if the implementer chooses a `CHECK`**.
- **OR a new trigger module** — ⭐ **if the implementer chooses a trigger. Read feature 413 first for where the project puts its trigger DDL; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.** ⭐ **Features 556, 566, 567, 568, 570, 572, 573, 574 and 575 have all used triggers — read them.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that a shift's close instant is fixed when it is written.

**⚠️ Do NOT touch `shift.opened_at`.** Feature **567** owns it — filed 2026-12-04, the same table, the same mechanism.

**⚠️ Do NOT touch `shift.by_user_id`.** Feature **575** owns it — filed 2026-12-05, the same row, the same mechanism. ⭐ **575 named this column as the strongest remaining candidate; the two must not be merged.**

**⚠️ Do NOT touch `shift.opening_float`.** Feature **536** owns it, and it owns the float's change-event table.

**⚠️ Do NOT touch `shift.counted_cash` or `shift.variance`.** Features **426** (the close endpoint), **391** (the derivation) and **544** (the span) own those. ⭐ **This slice touches no money column at all — its point is that the *period over which* the money was counted can move.**

**⚠️ Do NOT re-implement the ordering rule (`closed_at ≥ opened_at`).** Feature **544** owns it. ⭐ **The two are complementary: 544 says which windows are legal, this slice says the close instant never moves.**

**⚠️ Do NOT touch `visit.closed_at`.** Feature **573** — a sibling concept on a different table, filed the previous day.

**⚠️ Do NOT change the nullability of `closed_at`.** ⭐ **It is nullable by design — an open shift has no close instant, and feature 428's predicate depends on it.** A rule that required it to be non-null would make every shift permanently open.

**⚠️ Do NOT touch `bill.closed_by`, `visit.server_id` or `stock_entry.by_user_id`.** Features **574**, **539** and **417**/**379**.

**⚠️ Do NOT add a role check.** ⭐ **That is feature 403's subject. This slice changes nothing about *who* may open or close a shift — only about whether that instant can change afterwards.**

**⚠️ Do NOT change `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**

**NOT touched:** `index.html` (feature **08**'s scope), every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **The shift's close instant is a fact about the till's window, not a kitchen instruction.**

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-verify-2026-12-06/proof_fixed.py`, section "PICK A". **Before the fix it prints `A1 … ACCEPTED` and `row now: (1, '2026-12-06 09:00:00.000000', '2026-12-06 09:30:00', 120, 20)`.** After the fix, the same probe must show the rewrite **REFUSED** and the shift still naming its original close instant.

**The negative control is load-bearing.** A test that asserts *"a shift's close instant cannot be rewritten"* **must fail** when the rule is removed — remove the rule and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. **`INSERT` a shift with `closed_at = NULL` → ACCEPTED.** ⭐ **This is the positive path; a rule that refuses the insert breaks every write path.**
2. **`UPDATE shift SET closed_at='2026-12-06 23:00:00' WHERE id=1` (NULL → a value) → ACCEPTED.** ⭐ **THIS IS THE ASSERTION THAT MATTERS.** ⭐ **This is the close path.** ⭐ **A trigger written as *"reject every UPDATE on shift"* passes the corpus's older checks and still breaks feature 426's close endpoint, which writes `closed_at`, `counted_cash` and `variance` in one statement.** ⭐ **This test must exist, explicitly.**
3. **`UPDATE shift SET closed_at='2026-12-06 09:30:00' WHERE id=1` (value → a different value) → REFUSED**, and the row still reads its original `closed_at`.
4. **The two-numbers check:** after the refused rewrite, `counted_cash` is unchanged **and** `closed_at` is unchanged. ⭐ **This is the pair the charter's rule requires — the money and the period it covers must move together.**
5. **The null-safety check:** `UPDATE shift SET closed_at = NULL` on a row that **has** a close instant → **REFUSED**. ⭐ **The comparison must be `IS NOT`, not `<>` — a `<>` comparison against a NULL is NULL, which in SQL is not true, so a `<>` trigger would let the un-close through.** ⭐ **This assertion is what catches that bug.**
6. **The control:** a second `Bill` for the same `visit_id` → **REJECTED** (`UNIQUE constraint failed: bill.visit_id`). ⭐ **This proves the schema does bite on exactly one constraint, so the missing guards are genuine gaps.**
7. **The constraint census**, read back from the created database: **10 tables, 0 `CHECK`, 1 `UNIQUE`, and — after this slice — ≥1 `TRIGGER`.**

**Postgres.** ⭐ **The parent did NOT exercise Postgres** (`psycopg` is not importable in `/opt/data/le31-verify-2026-11-11/.venv`). ⭐ **The implementer MUST run the trigger against Postgres before shipping and MUST say so in the PR description** — every Postgres claim in the contract is proved from the DDL rendering and the dialect's documented behaviour, not a live round trip.

## Rollback / feature-removal path

- **Drop the trigger** (`DROP TRIGGER IF EXISTS …`). ⭐ **No column is added, renamed or retyped, so there is nothing to migrate back.**
- **Remove the one charter sentence.**
- **Remove the test.**
- ⭐ **The rollback is clean because the slice is subtractive: it adds a rule and changes no data.** ⭐ **A shift written while the rule was live keeps its close instant — and no row is invalid either way, because the rule never rejected a legal write.**

## What remains safe if removed

- **Every money column** — `opening_float`, `counted_cash`, `variance` — is untouched and stays writable.
- **The close path** (feature 426) and the span rule (feature 544) keep working; they are *not* blocked by this slice.
- **The float's change event** (feature 536) keeps working; this slice neither creates nor reads an event table.
- **The reconciler** (feature 575) and the open instant (feature 567) are on the same row and unaffected.
- ⭐ **The only thing lost is the *guarantee* that a shift names the window its till count covers. Nothing else changes.**

## Adjacent work (recorded, NOT picked)

- **`shift.opened_at`'s mutability** — feature **567**, filed 2026-12-04. **Owned; not re-picked.**
- **`shift.by_user_id`'s mutability** — feature **575**, filed 2026-12-05. **Owned; not re-picked.**
- **`shift.opening_float`'s mutability** — feature **536**, filed. **Owned; not re-picked.**
- **The shift span rule (`closed_at` vs `opened_at`)** — feature **544**, filed. ⭐ **A companion rule, not a competitor.**
- **`visit.closed_at`'s mutability** — feature **573**, filed 2026-12-05. ⭐ **The sibling on the other table, and the proof that this gap is real.**
- **The `Shift`↔`Payment` money edge** — feature **391**, filed.
- **The float's change event** — feature **536**, filed.
- **The shift close route** — feature **426**, filed.
- **The cash-variance derivation** — feature **391**, filed.
- **A non-zero variance must carry a reason** — feature **528**, filed.
- **A blind cash-up** — feature **513**, filed.
- **Denomination-level cash position** — feature **504**, filed.
