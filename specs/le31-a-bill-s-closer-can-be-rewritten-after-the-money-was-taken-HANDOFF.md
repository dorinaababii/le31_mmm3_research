# le31-a-bill-s-closer-can-be-rewritten-after-the-money-was-taken — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/574-le31-a-bill-s-closer-can-be-rewritten-after-the-money-was-taken-first-party-bill-closed-by-is-freely-rewritable-in-place-and-nothing-records-it-v1-bill-closer-immutability.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `574`
- Slug: `le31-a-bill-s-closer-can-be-rewritten-after-the-money-was-taken`
- Contract file: `features/574-le31-a-bill-s-closer-can-be-rewritten-after-the-money-was-taken-first-party-bill-closed-by-is-freely-rewritable-in-place-and-nothing-records-it-v1-bill-closer-immutability.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**A bill's closer can be rewritten after the money was taken — and the foreign key cannot see it.**

`bill.closed_by` is a plain writable column. **The schema has zero `CHECK` constraints across all ten tables, exactly one `UNIQUE`, and zero triggers.**

**Executed on 2026-12-05 by the parent** (LE31's real schema, `SQLModel.metadata.create_all` on a throwaway SQLite file):

```
STEP 1 create Bill(closed_by=1, paid_at=22:05) -> ACCEPTED id=2
STEP 1 READBACK the bill's closer == the visit's server? -> True

STEP 2 REWRITE closed_by from user 1 (Ana) to user 2 (Bo)
STEP 2 RESULT  ACCEPTED — rowcount=1
STEP 2 READBACK closed_by=2 (now Bo, was Ana)
STEP 2 READBACK the bill now names a DIFFERENT person as the one who took the money
STEP 2 READBACK feature 443's comparison (closed_by vs visit.server_id) is now True — and nothing records the change
```

**⭐ AND THE TWO CONTROLS PROVE THE GAP IS REAL, AND PIN DOWN EXACTLY WHAT IT IS:**

```
CONTROL 1 — the schema DOES enforce one constraint, so the gap is real:
STEP 4 first Bill for visit_id=1 -> ACCEPTED
STEP 4 second Bill for the SAME visit_id -> REJECTED: IntegrityError: UNIQUE constraint failed: bill.visit_id

CONTROL 2 — the declared FK really does bite, when the engine is asked to enforce it:
Bill(closed_by=9999) -> ACCEPTED; app_user 9999 exists? -> False      [PRAGMA foreign_keys OFF — the SQLite default]
UPDATE bill SET closed_by=9999 (PRAGMA foreign_keys=ON) -> REJECTED: IntegrityError: FOREIGN KEY constraint failed
```

⭐ **So the two controls say something precise: the FK is real and it is *not* the defect. The defect is that a foreign key constrains the *value*, not the *history* — and the rewrite above was between two perfectly valid users, which no FK anywhere can object to.**

⭐ **THE FILED RULE THAT READS THIS COLUMN — and it is defeated by the rewrite:**

| feature | the rule it implements | reads |
|---|---|---|
| **443** | the bill's closer need not be the visit's server — and who may close | `bill.closed_by` |

**⭐ AND THE CORPUS RECORDED THIS AND DELIBERATELY DECLINED IT — in three places.** Feature **538**'s HANDOFF, verbatim: *"**`bill.closed_by`** — the bill's closer can be rewritten, **0** corpus hits for the mutation. **Feature **443** owns the comparison against `visit.server_id`; its own mutability is a separate question, recorded here, not taken.**"* ⭐ **Feature 539's HANDOFF carries the same sentence word for word, and so does feature 537's.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own schema**, re-run by the parent (not taken on the subagent's account).

**The re-runnable probe is `/opt/data/le31-verify-2026-12-05/proof_picks.py` (the PICK C section).**

**Confidence: high** for the defect (re-runnable; the numbers are in the contract). ⭐ **INFERRED for priority — no shipped code writes `bill` today** (there is no bills router), so the defect is **LATENT, not corrupting**. ⭐ **But the write paths are coming: 443, 415, 532 and 403 all specify rules over this column, and none of them will notice that the actor can be swapped afterwards — because that is a different question, and each one said so.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions, **the actor convention** and the decimal rules.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/443-le31-bill-closed-by-need-not-be-the-visits-server-…md` BEFORE implementing** — it is the corpus's authority on the bill's closer, and its *Adjacent work* is the source of this pick. **And read `features/403-le31-role-based-bot-allowlist-…md`** — it owns the role policy, and **this slice must NOT become a role check.** **And read `features/417-le31-stockentry-actor-foreign-key-…md`** — it owns the actor FK on the *ledger*, and it names `bill.closed_by` as one of its three already-correct siblings. ⭐ **And read `features/413-le31-database-triggers-…md` if the implementer chooses a trigger** — it is the corpus's mechanism authority.

## Files the slice touches

- **`backend/app/models.py`** — `class Bill` only: the `__table_args__` entry, **if the implementer chooses a `CHECK`**.
- **OR a new trigger module** — ⭐ **if the implementer chooses a trigger. Read feature 413 first for where the project puts its trigger DDL; if 413 has not landed, this slice must state where it puts the trigger and must not create a second convention.** ⭐ **Features 556, 570, 566, 567 and 568 have all used triggers — read them.**
- **Tests** — the regression tests listed below, including the **negative control**.
- **`PROJECT_CHARTER.md`** — one sentence recording that the bill's closer is fixed at the moment the money was taken.

**⚠️ Do NOT touch `bill.paid_at`, `bill.total_paid`, `bill.total_due`, `bill.subtotal_items`, `bill.subtotal_tax`, `bill.payment_method` or `bill.visit_id`.** Features **554**, **532**, **408**, **534** and **435** own those.

**⚠️ Do NOT touch `visit.server_id`.** Feature **539** owns it.

**⚠️ Do NOT touch `stock_entry.by_user_id` or `shift.by_user_id`.** ⭐ **Feature 417 owns the ledger's actor FK; `shift.by_user_id` is a different column on a different table and is recorded, not taken.**

**⚠️ Do NOT add a role check.** ⭐ **That is feature 403's subject and 443's rule. This slice changes nothing about *who* may close a bill — only about whether that name can change afterwards.**

**⚠️ Do NOT change `backend/app/routers/tables.py` or `backend/app/bot/cook_bot.py`.**

**NOT touched:** `index.html` (feature **08**'s scope), every other model class, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a database-level rule and a test.

**The refusal is part of the contract even though there is no route:** the database's own constraint-violation error must surface, wrapped by whatever error shape LE31 uses.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **The bill's closer is an accountability fact about the money, not a kitchen instruction.**

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-verify-2026-12-05/proof_picks.py` (the PICK C section). **Before the fix it prints `STEP 2 RESULT  ACCEPTED` and `STEP 2 READBACK closed_by=2 (now Bo, was Ana)`.** After the fix, the same probe must show the rewrite **REFUSED** and the bill still naming its original closer.

**The negative control is load-bearing.** A test that asserts *"a bill's closer cannot be rewritten"* **must fail** when the rule is removed — remove the rule and watch the test go red. **A test that passes both with and without the rule proves nothing.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. `UPDATE bill SET closed_by = <other user id> WHERE id = 1` → **REJECTED**. ⭐ **The other user id MUST be a real, existing staff member — the executed defect was a rewrite between two valid users, and a test that used a non-existent id would be testing the foreign key, not this slice.**
2. ⭐ **A `Bill` INSERTED with a valid `closed_by`** → **ACCEPTED**. ⭐ **This assertion is load-bearing: the close stamps the actor, and a rule that refuses the insert breaks every close path.**
3. ⭐ **An `UPDATE` that does NOT change `closed_by`** — e.g. `UPDATE bill SET notes = '…' WHERE id = 1` → **ACCEPTED**. ⭐ **Essential: a rule that fires on every `UPDATE bill` would break features 532, 534 and 435.**
4. ⭐ **An `UPDATE` that changes `bill.total_paid`** → **ACCEPTED** — feature **532**'s rewrite must keep working.
5. ⭐ **An `UPDATE` that changes `bill.payment_method`** → **ACCEPTED** — feature **534**'s rewrite must keep working.
6. ⭐ **The rule read back** from the created database (a constraint in `__table_args__`, or a trigger in `sqlite_master`) → **present**.
7. ⭐ **The neighbouring rule still holds:** the bill's closer and the visit's server may legitimately differ (feature **443**'s rule) — **the rule must not make the two equal, and must not refuse a close by a different person than the server.**
8. ⭐ **The rule does NOT depend on the FK being enforced.** With `PRAGMA foreign_keys=OFF` (the SQLite default), the rewrite in assertion 1 must still be **REFUSED** — because the rule must stand on its own. ⭐ **Feature 427 owns the `PRAGMA` switch; this slice must not depend on it.**
9. **No file outside the scope list changed**: `git diff --stat` shows the mechanism file, the tests and `PROJECT_CHARTER.md` only.

**⚠️ Postgres was NOT exercised** — `psycopg` is not importable in the verification venv on this VPS. **Every Postgres claim in the contract is proved from the DDL rendering and dialect behaviour, not a live round trip. Do not report the Postgres behaviour as tested.** ⭐ **And the migration story must be recorded** — feature **446** recorded that `create_all()` cannot add a constraint to an existing table.**

**⭐ THE MECHANISM IS DIALECT-SENSITIVE AND THE CONTRACT NAMES IT.** ⭐ **A plain SQL `CHECK` evaluates a row's own values and CANNOT compare against the row's previous value — so "unchanged since it was written" is generally NOT expressible as a `CHECK`.** The implementer must read feature 413 (triggers) and features 404/446 (the `CHECK` family) and record the choice. ⭐ **If the implementer chooses a trigger, `RAISE(ABORT, ...)` is SQLite syntax and Postgres uses `RAISE EXCEPTION` in a PL/pgSQL body — write both, or use whatever dialect-agnostic facility feature 413 establishes, and run the regression test on both engines if both are available.**

**⭐ THE FOREIGN-KEY RED HERRING — THE IMPLEMENTER MUST NOT MISTAKE IT FOR THE FIX.** ⭐ **The `FOREIGN KEY(closed_by) REFERENCES app_user (id)` clause already exists in the DDL and is already correct (feature 417 lists `bill.closed_by` as one of its three already-correct siblings).** ⭐ **The executed rewrite was between two *valid* users, so the FK cannot see it, and a rewrite to a *non-existent* user is a *different* defect (and, on SQLite, one that feature 427's `PRAGMA` switch covers).** ⭐ **The implementer must NOT answer this slice by adding or strengthening a foreign key — that would be re-filing feature 417 and would not fix the executed defect.**

## Rollback / feature-removal path

1. Remove the rule (the constraint or the trigger).
2. Remove the tests.
3. Remove the charter note.

**The rollback is safe because the slice is subtractive.** It adds a rule and **changes no column, no route and no table** — so removing it cannot leave a half-migrated database. ⭐ **The one caveat: because §3.3 forbids editing ledger rows, a bill whose closer was rewritten while the rule was absent is permanently misattributed — the rollback does not undo the rewrite.** Dropping the rule re-opens the defect; it does not repair history.

## What remains safe if removed

- **Every existing behaviour is unchanged.** No route, no request shape and no response shape is touched, so no client can notice the removal.
- **Feature 443 keeps working** — the bill's closer may still differ from the visit's server, and the discrepancy is still visible.
- **Feature 415 keeps working** — the bill→visit edge is untouched.
- **Feature 403 keeps working** — the role policy is untouched; who may close a bill has not changed.
- **Feature 417 keeps working** — the ledger's actor FK is untouched, and `bill.closed_by` keeps its existing FK.
- **Features 532 and 534 keep working** — the bill's money columns and its tender method remain rewritable.
- **Feature 539 keeps working** — the visit's server remains rewritable.
- **Features 410 / 405 keep working** — the business-day helper is untouched.

## Adjacent work (recorded, NOT picked)

- **The *comparison* `closed_by` vs `visit.server_id`** — ⭐ **OWNED** — feature **443**, titled for it.
- **The *role policy* — who may close a bill** — ⭐ **OWNED** — feature **403**.
- **`stock_entry.by_user_id`'s missing FK** — ⭐ **OWNED** — feature **417**.
- **`bill.payment_method`'s rewrite** — ⭐ **OWNED** — feature **534**.
- **`bill.total_paid` / `total_due` / `subtotal_*`'s rewrite** — ⭐ **OWNED** — feature **532**.
- **`visit.server_id`'s mutability** — ⭐ **OWNED** — feature **539**.
- **`shift.by_user_id`'s mutability** — ⭐ **RECORDED, NOT PICKED** — a different column on a different table. **Recorded here so the next pass does not re-probe it.**
- **`order_item`'s trio mutability** — ⭐ **filed by this same pass as feature 572.** A different table.
- **`visit.closed_at`'s mutability** — ⭐ **filed by this same pass as feature 573.** A different table.
- **A generic "immutable once written" mechanism / a generic change-event framework** — ⭐ **deferred by recorded default** (contract *Open questions* 5).
