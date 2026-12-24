# le31-the-shift-s-three-money-columns-agree-with-nothing — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/622-le31-the-shift-s-three-money-columns-agree-with-nothing.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `622`
- Slug: `le31-the-shift-s-three-money-columns-agree-with-nothing`
- Contract file: `features/622-le31-the-shift-s-three-money-columns-agree-with-nothing.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The shift's recorded variance is a free-standing number. The two columns it is supposed to be the difference of sit right there in the same row, and nothing compares them.**

**Executed on 2026-12-24 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file on its **own fresh database**; the re-runnable probe is `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_a_shift_variance.py`):

```
  shift DDL:
    CREATE TABLE shift (
      id INTEGER NOT NULL, opened_at DATETIME, closed_at DATETIME,
      opening_float NUMERIC(10, 2) NOT NULL,
      counted_cash NUMERIC(10, 2),
      variance NUMERIC(10, 2),
      by_user_id INTEGER NOT NULL,
      PRIMARY KEY (id), FOREIGN KEY(by_user_id) REFERENCES app_user (id))
    -> NO CHECK constraint
    -> NO trigger
    -> PRAGMA foreign_keys = 0

  seeded three shifts, one INSERT per row:
    id  opening_float  counted_cash  variance   counted-open  relation-holds
    1   100            300           200.00     200.00        True
    2   100            300             0.00     200.00        FALSE   <== the finding
    3   500            100           400.00    -400.00        FALSE   <== sign-flipped

  MEASUREMENT: UPDATE shift SET variance = 999999.99 WHERE id = 1 -> ACCEPTED
                the probe asserts the value MOVED (999999.99, not 200.00)

  MEASUREMENT: shifts with counted_cash IS NULL but a variance present: 1 of 4
                -> a shift can carry a €42.00 variance with NO counted cash

  CENSUS: 10 tables | triggers = 0 | tables with a CHECK = 0 | unique indexes = 0
```

⭐ **THE TWO ROWS THAT MATTER.** ⭐ **Row 2 has the SAME float and the SAME counted cash as row 1 and a variance of `0.00`** — the two columns say the till was €200 up, the recorded verdict says it was exactly right, and nothing refused it. ⭐ **Row 3 records `+400.00` where the columns say `−400.00`** — a €400 *short* recorded as a €400 *over*.

⭐ **THE CORPUS HANDED THIS OVER, TWICE.** ⭐ **Feature 613 (the 2026-12-22 pass) recorded this defect and explicitly declined it** — verbatim: *"⭐ **The money relation `variance = counted_cash − opening_float`** — ⭐ **recorded as a first-party defect by the 2026-12-20 pass and NOT yet a feature contract.**"* ⭐ **And the 2026-12-20 research report (Pick B) already quoted it verbatim: *"⭐ **So `variance` is a number a client may write. `variance` is not derived from `counted_cash − opening_float`; it is a third independent number that a writer supplies.**"*

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_a_shift_variance.py`** (12 checks, 0 failures; it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **LOW for the demand — no shipped code writes a `Shift` today** (`backend/app/routers/` holds only `__init__.py` and `tables.py`), so the defect is **LATENT, not corrupting**.

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-feature-pipeline/SKILL.md` — the slice contract and HANDOFF conventions this file follows.

## Files the slice touches

- `backend/app/models.py` — ⭐ **read-only for every model, column and table name.** ⭐ **This slice adds NO column, NO constraint and NO trigger to `shift`.** ⭐ **The rule is a *write-path* rule.**
- ⭐ **A new service module** — `backend/app/services/shift_service.py` (⭐ **the directory does not exist and must be created**; features **26**, **34**, **371**, **372**, **471** all reference service paths of this shape). ⭐ **It holds TWO functions: `compute_variance(opening_float, counted_cash)` and `variance_is_permitted(opening_float, counted_cash, supplied)`.**
- ⭐ **The regression test** — one file, in the project's existing test location. ⭐ **It must fail on today's schema and pass on the fixed one.**

⭐ **THIS SLICE TOUCHES NO PYTHON FILE BEYOND THE ONE SERVICE MODULE AND ITS TEST, AND ITS SCOPE IS ONE RELATION — BETWEEN THREE COLUMNS OF ONE TABLE.**

## Endpoints and contracts added

**None.** ⭐ **No endpoint is added, changed or removed.** ⭐ **This slice adds no shift-close route.** ⭐ **Feature 426 owns the shift-close lifecycle, the close endpoint, the one-open-shift guard and the atomic write; it calls this slice's helper.**

## Telegram interaction

**None.** ⭐ **This slice touches no Telegram code.** ⭐ **The cook-side bot is unaffected.**

## Verification protocol reference

**Re-run the parent's probe and expect the same numbers** — `/opt/data/le31-brainstorm-2026-12-24-scripts/probe_a_shift_variance.py` (it prints `PASS`/`FAIL` per assertion and exits non-zero on any failure).

**The regression tests this slice must add** (they fail on today's schema and pass on the fixed one):

1. ⭐ **A shift whose columns say `300.00 − 100.00` stores **`200.00`** — the charter's arithmetic, once.
2. ⭐ **A writer that supplies `0.00` for a shift whose columns say `200.00` is REFUSED** — ⭐ **and the refusal names the two numbers** (⭐ **feature 521's *"name the collision in the refusal"* and feature 585's HTTP-409 shape are the precedents**).
3. ⭐ **A shift whose columns say `100.00 − 500.00` stores **`−400.00`**, and a writer **cannot** supply `+400.00` — ⭐ **the sign follows from the arithmetic, not from the writer.**
4. ⭐ **THE `NULL` CASE: a shift with `counted_cash = NULL` may not carry a variance, and a shift with a counted cash may not carry no variance.** ⭐ **Decided in the contract's *Open questions* 3; implement exactly that default.**
5. ⭐ **NEGATIVE CONTROL: the same shift with a *different* `opening_float` produces a *different* expected variance** — ⭐ **so the test proves the rule reads the two columns and does not compare against a constant.**

**The environment the parent used:** `/opt/data/le31-verify-venv-2026-12-10/bin/python` (SQLModel 0.0.51). ⭐ **Reuse it — do not provision a new venv.**

⭐ **⚠️ POSTGRES WAS NOT EXERCISED** (`psycopg` not importable in that venv) — ⭐ **every Postgres row in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip.** ⭐ **The implementer must record which dialect the shipped schema targets.**

⭐ **⚠️ THE `Decimal` DISCIPLINE IS LOAD-BEARING.** ⭐ **The charter's §7 says money sums use `Decimal` arithmetic and `float` never.** ⭐ **The relation is money arithmetic.** ⭐ **The implementer must not compute it in `float`, and must not compare a `Decimal` to a `float` — ⭐ **the parent's own probe hit exactly that bug on its first run and had to compare numerically.**

⭐ **⚠️ THE INTERACTION WITH FEATURE 391 MUST BE RECORDED.** ⭐ **391 owns *expected cash* and the `Payment` table; this slice owns the single-row relation between two columns of `shift`.** ⭐ **They are different formulas with different names — ⭐ **the implementer must NOT write a second, different tip formula or reuse 391's helper for this relation.** ⭐ **When 391 lands, the shift-close route will have BOTH an expected-cash figure and a counted figure: record which one the variance is computed against.**

## Rollback path

⭐ **Fully reversible and local.** ⭐ **Rollback is: delete `backend/app/services/shift_service.py` and revert the test — the variance behaviour returns to exactly its pre-slice state.** ⭐ **No column is added, so no data migration is involved and no `Alembic` revision is needed.**

⭐ **⚠️ THE ROLLBACK RESTORES THE DEFECT, NOT A SAFE STATE.** ⭐ **After a rollback a shift's variance can be any number again, and the owner's answer to *"did we lose money?"* can disagree with the two columns that would prove it.** ⭐ **Say that in the commit message.**

## Linear status

- **Parent research issue: NOT CREATED.** ⭐ **The Linear **write** endpoint returned HTTP 400 `USAGE_LIMIT_EXCEEDED` (*"You've exceeded the free issue limit for this workspace…"*) with **`data: null`** — ⭐ **so NO issue exists and NO project attachment actually occurred.** ⭐ **RequestId recorded in the parent's fallback payload for 2026-12-24 (the parent's own probe — not copied forward).**
- **Sub-issue: NOT CREATED.** ⭐ **The sub-issue write was **not** attempted separately: the first probe proves the workspace-wide quota, and the client auto-retries into a cooldown after 3 consecutive failures.**
- ⭐ **Read endpoints remain reachable and were re-verified on 2026-12-24:** `teams` → exactly one team, key **`HMM`**; `projects` → exactly **three** — `le31 v1 — Core MVP` **P-HMM-3**, `le31 Workflow` **P-HMM-2**, `le31 Research` **P-HMM-1** — ⭐ **and `le31 v2 owner-pains` / `le31 v2-AI` still DO NOT EXIST**; `list_issue_statuses` → **`Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc`**; `list_issue_labels` → **`Feature` = `972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`**.
- ⭐ **Per `skills/le31-feature-pipeline/SKILL.md` line 33, all four issues are routed to `le31 Research` (P-HMM-1) in the fallback payload ONLY; the INTENDED project for this v1 sub-issue is `le31 v1 — Core MVP` (P-HMM-3).**
- ⭐ **Fallback payload: `/opt/data/le31-brainstorm-2026-12-24.linear-fallback.json`.**

## Boundary — what this slice must NOT do

- ⭐ **Do NOT derive expected cash, and do NOT create a `Payment` table** — ⭐ **feature 391** owns those.
- ⭐ **Do NOT touch the variance's *reason*** — ⭐ **feature 528** owns it. ⭐ **No reason column, no reason enum, no reason code.**
- ⭐ **Do NOT re-open `shift.variance`'s *mutability*** — ⭐ **feature 609** owns it. ⭐ **This slice owns the *relation the value must satisfy*, which is a different property of the same column.**
- ⭐ **Do NOT touch `shift.opened_at` / `closed_at` / `opening_float` / `counted_cash` / `by_user_id`** — ⭐ **features 567 / 578 / 536 / 597 / 575** own them.
- ⭐ **Do NOT re-implement the shift-close route, the one-open-shift guard or the atomic write** — ⭐ **feature 426** owns them. ⭐ **This slice supplies the arithmetic they call.**
- ⭐ **Do NOT touch the blind-count ordering** — ⭐ **feature 513**.
- ⭐ **Do NOT touch the shift's span rule** — ⭐ **feature 544**.
- ⭐ **Do NOT touch the shift's own delete guard** — ⭐ **feature 613**, a sibling slice.
- ⭐ **Do NOT touch the till's denominations** — ⭐ **feature 504**. ⭐ **Do NOT confuse cash variance with inventory variance** — ⭐ **feature 15**; ⭐ **feature 528's own words: *"Cash variance and inventory variance are different subjects that share a word."***
- ⭐ **Do NOT add a `CHECK`** — ⭐ **for the `NULL` case and the writer-supplied case; and because feature 555 established the write-path shape for the sibling ordering.**
- ⭐ **Do NOT add a trigger** — ⭐ **the schema has **0** triggers today; ⭐ **feature 413** owns the trigger vocabulary and records the dev/prod divergence.**
- ⭐ **Do NOT add a "shift event" table** — ⭐ **the corpus already owns the event-mechanism family (523, 524, 535, 444).**
- ⭐ **Do NOT remove `Shift.variance`** — ⭐ **feature 391's recorded default: it is a legitimate *stored result*; the charter says *"stores variance"*.**
- ⭐ **Do NOT touch the ledger row's pointers** — ⭐ **this pass's picks 623 and 624**; ⭐ **and do NOT create a second `Payment` table.**
