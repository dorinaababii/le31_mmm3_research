# HANDOFF — Feature 552: v1 restaurant table service timer with unattended escalation

## Active feature path

`features/552-v1-restaurant-table-service-timer-with-unattended-escalation.md`

**Disposition:** `defer` — v1 parking-lot vocabulary reference. **A coding agent must not implement this feature from this handoff.** The handoff records the timer-and-escalate ladder and the external cancellation path, the boundary with feature 388 (stored table state), and the blocking open question about whether LE31 has an attendance event at all.

## Seven-check gate verdict

| Check | Verdict |
|---|---|
| 1. Raison d'être / JTBD | **REPORTED, low confidence** — the pain is stated by the source's author (*"Restaurants lose money when a seated customer waits too long for a waiter and when dirty tables block seating during rush"*) and by the operator job tables in the `cotlet-connect` family. **No LE31 owner and no LE31 artifact reports it.** |
| 2. Viability | **PASS** — a push alert to a waiter phone and a floor map; the owner reads it without training. The source's own demo is a single command. |
| 3. Practicability / confidence | **FAIL on the sensing half, PASS on the state half** — the source's occupancy detection is camera + foot-point polygons + uniform-colour votes + a surface classifier. **LE31 has no camera and §3.1 fixes two surfaces, neither of them a sensing surface.** The transferable half (deadline, escalation, external cancellation) is plain state logic LE31 can express exactly. **The source's measured numbers are against a synthetic replay the README itself flags as synthetic — effect sizes are not transferable at all.** |
| 4. Conflict | **One soft conflict, surfaced not resolved** — LE31's `TableStatus` (`free`, `seated`, `ordered`, `billed`, `dirty`) is owned by feature 388, and only `free → seated` / `seated → free` are wired. The source's `EMPTY_CLEAN` / `OCCUPIED_WAITING` / `OCCUPIED_SERVED` states are **not** proposed for LE31. **No hard invariant violated; a second table-state machine would be.** |
| 5. Outcome, appetite, scope | **DEFER** — v1 bucket, but the demand is unevidenced and LE31 is a one-restaurant, two-surface, five-table operation. **A table timer may solve a problem this restaurant does not have.** |
| 6. Cost to operational value | **Cost not justified by unevidenced demand** — the implementation is small (a deadline plus a comparison), the problem is that nothing evidences LE31's owner has this failure. Recorded plainly, not dressed as a number. |
| 7. Circuit breaker / reversibility | **PASS** — documentation only, fully reversible, no code authorised. |

## Files to touch

**None in this disposition.** The only repository files for this slice are the feature contract above and this HANDOFF.

If a future table-wait feature is separately approved, likely touch points are:

- `backend/app/models.py` — future `ServiceWait` table, **if** the wait is persisted rather than computed;
- `backend/app/services/tables.py` — future call sites where the **seat event** (feature 388's `POST /api/tables/{id}/seat`) **starts** a wait, and where an **attendance / order-opened event cancels** one;
- `backend/app/services/alerts.py` — future escalation evaluation;
- `backend/app/routers/tables.py` — a future surface showing a table's wait state;
- `backend/app/telegram/` — **only** if the escalation reaches the owner or the cook, and **only** after §3.4 review of who may see a diner's table wait;
- tests — a seat event starts a wait; an attendance event cancels it; the cancel retains the original `seated_at` and `deadline_at`; escalation fires once and only once; a wait does not fire after it is cancelled.

**Ordering constraints (not optional):**

1. A future implementation must land **after** feature 388's stored table status exists, and must **not** introduce a parallel table-state representation. **A timer that cannot read the table's stored status will drift from it** — and feature 388 already records what happens when two views of the same fact disagree.
2. The wait must be driven **entirely by explicit operational events**. **No sensing.** LE31 has no camera and this slice must not create a reason to add one.
3. The wait's cancelling event must **exist**. **If LE31 has no explicit "waiter attended table N" event, the timer fires on tables that were served** — which makes the feature actively harmful, not merely useless. See the blocking open question below.
4. A cancelled wait must **retain** `seated_at`, `deadline_at` and any `escalated_at`. Cancelling a wait does not erase that it happened.

## Verification protocol reference

For this defer disposition, verification is documentary:

1. Read `features/552-v1-restaurant-table-service-timer-with-unattended-escalation.md`.
2. Re-read the source evidence at `/tmp/le31-daily-2026-11-30/readme/readme_13_murtazamahboob__restaurant-table-monitor.md` (the per-table state machine, the 5-minute service timer with escalation, the POS-event cancellation, and the crowd rule) and the repository metadata at `/tmp/le31-daily-2026-11-30/repos/repo_13_murtazamahboob__restaurant-table-monitor.json`.
3. Confirm the parent report at `/opt/data/le31-daily-research-2026-11-30.md` records the pick as `defer` and the project attachment as `le31 v1 — Core MVP`.
4. Confirm the dedup result by re-running the corpus sweep: `grep -rilE 'service.?timer|UNATTENDED_TABLE|unattended|EMPTY_CLEAN|OCCUPIED_WAITING|clean-tables-now' features/ specs/` → **0 files**.
5. Confirm the boundary holds by checking feature 388's own contract: `features/388-le31-table-state-machine-first-party-…md` owns the **stored** status and the seat guard; this pick owns the **clock**, not the states.

For a future implementation, required verification includes a test proving **a wait starts only on an explicit seat event**, a test proving **an attendance event cancels it and the cancel retains the original seat time and deadline**, a test proving **escalation fires exactly once**, a test proving **a cancelled wait never fires**, and a test proving **the wait reads the stored table status rather than a parallel copy**. The repository currently has **no test harness, no `pyproject.toml`, no `pytest`/`conftest.py` and no test directory** — the implementer must establish the harness as part of the slice, and must not assume one exists.

**Nothing was executed against Postgres during this research pass.** The findings are README- and metadata-level. A future implementation must verify against a live database, not only against the DDL rendering.

## Rollback path

- Delete `features/552-v1-restaurant-table-service-timer-with-unattended-escalation.md`.
- Delete `specs/552-v1-restaurant-table-service-timer-with-unattended-escalation-HANDOFF.md`.
- Remove the feature-552 row from `/opt/data/INDEX.md`.
- No application rollback is needed because this slice changes no runtime code.

## Mandatory LE31 skill list

Before any future implementation, load and follow:

- `le31-conventions` — charter §3.1 the two-surface discipline, the §State invariant (explicit operational transitions), and the **seven-check feature gate**;
- `le31-research-workflow` — signed-delta and source-evidence discipline;
- `le31-v1-feature-pattern` — contract conventions, slicing rules, and the *Definition of Done*;
- `le31-handoff-spec` — frozen-contract and HANDOFF discipline;
- `le31-coding-agent-brief` — paste-in prompt generation from this slice contract;
- `pre-merge-review` — independent review before merge.

## Trigger to promote

Promote only when **all** of the following hold:

1. **An LE31 owner reports an unattended table**, or a LE31 artifact records the wait as a real failure — the check-1 failure is the blocking one. **The source author's premise is not an LE31 observation.**
2. **LE31 has an explicit attendance event** that can cancel a wait. **Without it the feature is harmful** (it fires on served tables). This is not a preference; it is the difference between a feature and a false alarm.
3. The **escalation recipient** is decided — the source fans out to a waiter phone *and* a manager channel; LE31 has one owner and two surfaces and cannot assume a second recipient.
4. The **interval** has an owner answer (300 s is the source's default, not a fact about restaurants).
5. The continuous-vs-on-demand and restart-survival questions are decided.
6. **Feature 388's stored table status is closed**, and a separate feature is scoped and gated.

**Recorded as a legitimate outcome: this feature is deleted at review** if the unattended-table need never appears in LE31's own evidence. **A table timer in a five-table restaurant with one waiter may solve a problem this restaurant does not have.**
