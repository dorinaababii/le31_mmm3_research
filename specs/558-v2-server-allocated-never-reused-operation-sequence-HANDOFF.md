# HANDOFF — Feature 558: v2 server-allocated never-reused operation sequence

## Active feature path

`features/558-v2-server-allocated-never-reused-operation-sequence.md`

**Disposition:** `defer` — v2 architecture reference. **A coding agent must not implement this feature from this handoff.** The handoff records the sequence-*allocation* rule (as distinct from the outbox, the idempotency key and the conflict taxonomy the corpus already owns), the three properties that transfer, and the §3.2 conflict that an outbox exists to serve a lost connection — which LE31 v1, single-device and online, does not have.

**Routing note:** this is a **v2**-bucket pick. The workspace contains only `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2) and `le31 Research` (P-HMM-1); **`le31 v2 owner-pains` and `le31 v2-AI` do not exist.** Per `le31-feature-pipeline/SKILL.md` line 33, the matching Linear sub-issue is attached to **`le31 Research`**, where the parent research issue lives. **No project was invented.**

## Seven-check gate verdict

| Check | Verdict |
|---|---|
| 1. Raison d'être / JTBD | **FAIL — INFERRED, low confidence.** The pain comes from an offline-first client's internal design (★0, NOASSERTION, Dart/Flutter, created ~13 hours before the window closed). **No LE31 operator was observed asking for an operation sequence.** The sequence exists in the source to order *offline* operations, and LE31 has no offline operations. |
| 2. Viability | **FAIL for v1.** A per-device sequence implies multiple devices and an outbox — **hidden administration** for a one-restaurant, one-tablet system, and LE31 v1 has no session to lock and no PIN to authenticate (feature 463). |
| 3. Practicability / confidence | **FAIL.** The source is **Dart/Flutter + Odoo — off-stack**; LE31 is Python 3.13 / FastAPI / SQLModel / aiogram v3 / Postgres (§3.1), and **a stack change requires an explicit charter decision**. The parent's first-party probe proves there is **no sequence-like column, no `device_id` and no outbox table** anywhere in the 10 tables — the mechanism has nothing to attach to. |
| 4. Conflict | **HARD CONFLICT for v1.** §3.2 lists *"Real-time WebSocket push (waiter UI polls; v2 can add WebSockets)"* as an explicit non-goal, and LE31 v1 is single-device and online. **An outbox exists to survive a lost connection; if the client is always online there is nothing to survive.** This is the blocking check. |
| 5. Outcome, appetite, scope | **FAIL for v1, PASS for v2.** This is a v2 control-plane concern and is routed to `le31 Research` accordingly. |
| 6. Cost to operational value | **FAIL today.** Zero value to a single online tablet; high value the day a second device appears — which is exactly the day §3.2 must be revisited. |
| 7. Circuit breaker / reversibility | **PASS** — documentation only, fully reversible, no code authorised, no dependency added. |

## Files to touch

**None in this disposition.** The only repository files for this slice are the feature contract above and this HANDOFF.

If a future sequence feature is separately approved, likely touch points are:

- `backend/app/models.py` — a future **high-water-mark** table (**not** a column on `StockEntry`; the floor is per-device, not per-ledger);
- `backend/app/services/sequence.py` — future allocation, returning the next floor at session start;
- `backend/app/routers/` — a future endpoint returning the floor;
- `backend/app/models.py` — **only if a future offline write path exists**, a future `local_seq` column **on that path's table**, never on the stock ledger;
- tests — a device that resets its counter cannot reissue a number; two devices may hold the same `local_seq` without colliding; the number and the row commit together; a restored database does not silently reset the floor.

**Ordering constraints (not optional):**

1. A future implementation must land **after** §3.2's *"Real-time WebSocket push"* exclusion is explicitly revisited by the owner, **and with** feature **518**'s logical-identity rule — **because a sequence orders and an identity deduplicates, and a log with only one of the two is either unordered or unbounded.**
2. **A `SERIAL`/`AUTOINCREMENT` column is not the feature.** A `SERIAL` column is server-assigned, so it does **not** solve the problem the rule solves: the problem is that a *client* must propose a number the server will accept as new. **Adding `local_seq` as a `SERIAL` column would produce the vocabulary of this feature with none of its substance, and would look done.** This is the specific, likely failure this contract exists to prevent.
3. **"Never reused" must be enforced by a durable server-side high-water mark**, not promised by the client. Without the mark, a device that resets its counter silently breaks the invariant.
4. **Do not treat the sequence as a global identity.** The source's *"increasing per device"* reads as per-device; two devices may both emit `7`, and the **uuid** is what disambiguates. The corpus's feature 518 exists precisely because *"the same logical thing sent twice"* is the hard case.
5. **Do not build the outbox, the sync engine, the polling fallback, the reconnect banner or the `rejected`/`conflict` taxonomy.** They belong to the source's own domain vocabulary and LE31 has no sync to have issues about.

## Verification protocol reference

For this defer disposition, verification is documentary:

1. Read `features/558-v2-server-allocated-never-reused-operation-sequence.md`.
2. Re-read the source evidence at `/tmp/le31-daily-2026-12-01/gh/readmes/taqnix__odoo-restaurant-waiter-kds-flutter-app.md` — the *"Offline rules and conflicts"* bullet (*"every operation has a `local_seq` (immutable, increasing per device, starts at the `last_local_seq` of the login answer, never reused, written in the same transaction as the row)"*), the ordering bullet, the uuid-idempotency bullet, and the `outbox (local_seq, uuid, type, payload, status)` schema line — and the repository metadata at `/tmp/le31-daily-2026-12-01/gh/repos/taqnix__odoo-restaurant-waiter-kds-flutter-app.json`.
3. Confirm the parent report at `/opt/data/le31-daily-research-2026-12-01.md` records the pick as `defer` and the project attachment as `le31 Research`.
4. Confirm the dedup result by re-running the corpus sweep over `features/` and `specs/`: `grep -rn 'last_local_seq' features/ specs/` → **0 hits**; `grep -rilE 'per.device.{0,25}(counter|sequence)|server.allocated|never reused|monotonic.{0,20}sequence' features/ specs/` → 2 files, **both false positives** (429, 430).
5. Confirm the boundaries hold: feature **518** states *"This slice is the server half only"* and *"it does not build an offline client"*; feature **373** is an offline-first **vocabulary** record, not a mechanism LE31 owns; feature **476** cites a third party for the *symptom* (*"last write wins silently loses a quantity"*).
6. Confirm the first-party finding by re-running `/opt/data/le31-daily-2026-12-01-scripts/le31_firstparty_2026_12_01.py` under `/opt/data/le31-verify-2026-11-11/.venv/bin/python`: the sweep for `seq|counter|no|number|serial` across every column of all 10 tables returns exactly `('batch','notes')` and `('order_item','notes')` — **both false positives from the substring `no` inside `notes`** — and there is no `device_id` and no outbox table.

For a future implementation, required verification includes a test proving **a device that resets its counter cannot reissue a number**, a test proving **the number and the row commit together**, a test proving **two devices may share a `local_seq` without colliding**, and a test proving **a restored database does not reset the floor silently**. The repository currently has **no test harness, no `pyproject.toml`, no `pytest`/`conftest.py` and no test directory** — the implementer must establish the harness as part of the slice, and must not assume one exists.

**Nothing was executed against Postgres during this research pass** (`psycopg` is not importable in the verification venv). The schema findings are from SQLite behaviour and the DDL rendering, not from a live Postgres round trip. A future implementation must verify against a live database.

## Rollback path

- Delete `features/558-v2-server-allocated-never-reused-operation-sequence.md`.
- Delete `specs/558-v2-server-allocated-never-reused-operation-sequence-HANDOFF.md`.
- Remove the feature-558 row from `/opt/data/INDEX.md`.
- No application rollback is needed because this slice changes no runtime code.

## Mandatory LE31 skill list

Before any future implementation, load and follow:

- `le31-conventions` — charter §3.1 the stack and scope invariants, §3.2 the explicit non-goals (**including the WebSocket-push exclusion that blocks this feature for v1**), the truth invariant, and the **seven-check feature gate**;
- `le31-research-workflow` — signed-delta and source-evidence discipline;
- `le31-v1-feature-pattern` — contract conventions, slicing rules, and the *Definition of Done* (**note: this is a v2 reference; the v1 pattern's scope discipline still applies to what may be built, if anything**);
- `le31-handoff-spec` — frozen-contract and HANDOFF discipline;
- `le31-coding-agent-brief` — paste-in prompt generation from this slice contract;
- `pre-merge-review` — independent review before merge.

## Trigger to promote

Promote only when **all** of the following hold:

1. **A second device exists, or is planned.** The check-4 failure is the blocking one: §3.2's realtime-push exclusion must be revisited, and LE31 must have a client that can lose a connection — otherwise there is nothing for a sequence to order.
2. **The high-water-mark question has an answer.** Where does the server durably remember the highest number it ever issued to a device? **Without it, "never reused" is a client promise.**
3. **The floor-vs-reservation question has an answer.** *"starts at the `last_local_seq` of the login answer"* reads as a floor; **the source does not say whether the server reserves a block.**
4. **"Device" is defined in LE31's terms** — a handset, a browser session, a user. **LE31 v1 has none of these**, and this is the question that decides whether the mechanism is even nameable today.
5. **The gap semantics are defined** — a missing number could be a dropped operation, a rejected operation, or a device that started over. A sync engine that cannot distinguish them cannot report on them.
6. **The restore behaviour is decided** — a high-water mark that resets on restore has silently broken *"never reused"*. This is the same defect class as features 429 and 430.
7. **Feature 518's logical-identity rule is closed**, so the sequence and the identity are designed together rather than separately.

**Recorded as a legitimate outcome: this feature is deleted at review.** The vocabulary's standing value survives deletion — the observation that **the corpus has an ordering problem it had never named** (features 429 and 430 are its symptoms), and that **the fix is one sentence** which currently has no home in LE31 because LE31 has no client to protect — is worth having written down whether or not a sequence is ever built.
