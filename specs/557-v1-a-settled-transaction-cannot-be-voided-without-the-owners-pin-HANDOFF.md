# HANDOFF — Feature 557: v1 a settled transaction cannot be voided without the owner's PIN

## Active feature path

`features/557-v1-a-settled-transaction-cannot-be-voided-without-the-owners-pin.md`

**Disposition:** `defer` — v1 reference contract. **A coding agent must not implement this feature from this handoff.** The handoff records the second-authority gate *as stated at the operator level*, the two competing owner-PIN mechanisms already in the corpus, and the binding §3.2 conflict that a gate requiring the owner's credential collides with *"Per-user PIN auth in v1"*.

## Seven-check gate verdict

| Check | Verdict |
|---|---|
| 1. Raison d'être / JTBD | **FAIL — INFERRED, low confidence.** The pain comes from a third party's product decision (a ★0 Rust POS created ~13 hours before the window closed). **No LE31 owner, waiter or cook was observed wanting this.** LE31 has no void path, no refund path and no payment path, so there is no transaction for a gate to guard. |
| 2. Viability | **PASS** — one credential check on one route is operable by a non-technical owner; nothing hidden, no recurring specialist. |
| 3. Practicability / confidence | **PASS on the mechanism, FAIL on the substrate.** LE31's `AppUser.pin_hash` is declared but **read by nothing, hashed by nothing and verified by nothing** (feature 463: `AppUser(pin_hash='')` is **ACCEPTED**; `AppUser(pin_hash='1234')` — a plaintext PIN — is **ACCEPTED**). The shipped backend has **one router** (`tables.py`) and **one bot** (`cook_bot.py`): **no void endpoint, no refund entity, no session, no login route.** The gate has nothing to attach to. |
| 4. Conflict | **PASS on payments, FAIL on authentication.** §3.2 excludes *"Payment gateway integration"* — a void is not a capture, so that is fine. **But §3.2 also excludes *"Per-user PIN auth in v1 (we'll use a hardcoded `server_id = 1` … wire proper auth later)"*, and a gate that requires the owner's PIN *is* per-user PIN auth.** This is the binding conflict and it is a **charter** question, not a technical one. |
| 5. Outcome, appetite, scope | **DEFER, with a routing caveat** — the scope is empty until a void path and a verified credential exist. The §3.2 answer also decides v1-vs-v2, which would change the project attachment from `le31 v1 — Core MVP` to `le31 Research`. |
| 6. Cost to operational value | **PASS on cost, UNMEASURED on frequency** — the implementation is one boolean check plus a session; **how often an LE31 owner voids a settled transaction is not measured, and may be monthly or never.** |
| 7. Circuit breaker / reversibility | **PASS** — documentation only, fully reversible, no code authorised, no dependency added. |

## Files to touch

**None in this disposition.** The only repository files for this slice are the feature contract above and this HANDOFF.

If a future void-gate feature is separately approved, likely touch points are:

- `backend/app/models.py` — a future reversal record (**not** a column on `Bill`; §3.3 forbids rewriting the bill, so a reversal is an **event**);
- `backend/app/services/authorisation.py` — future gate evaluation, reading the actor model feature **451** establishes;
- `backend/app/routers/bills.py` — a future void endpoint (**which does not exist today**);
- `backend/app/bot/cook_bot.py` — a future owner-side approval path, **only** once feature **403**'s chat→role mapping resolves a chat to an **actor** (not merely to a capability);
- tests — the requester cannot satisfy their own gate; a reversal with no reason is rejected; a reversal records both actors; the ledger consequence matches feature **461**'s reversal member.

**Ordering constraints (not optional):**

1. A future implementation must land **after** feature **463** (a credential that is actually verified). **A void gate that lands before the credential is verified is a gate anyone can open** — and a no-op gate is *worse* than no gate, because it teaches the owner that the system protects them.
2. A future implementation must land **after** feature **451** (the actor-resolution seam exists) and **after** feature **461** (a `StockReason` reversal member exists to carry the ledger consequence).
3. **The gate must be satisfied by an actor distinct from the requester.** A second confirmation from the same actor is not a second authorisation. **If an implementation lets the requester satisfy their own gate, it has failed — regardless of how many tests pass.**
4. **The reason, the refund method and the authorisation are captured in one record.** A reversal without a reason is not a reversal; it is an erasure.
5. **Do not add a second actor model.** The corpus already has feature 451's seam and feature 403's chat→role table; a third mechanism is a defect.
6. **Do not build the device-revocation or idle-self-lock controls.** They depend on a device and a session that LE31 v1 does not have (§3.2 defers per-user auth).

## Verification protocol reference

For this defer disposition, verification is documentary:

1. Read `features/557-v1-a-settled-transaction-cannot-be-voided-without-the-owners-pin.md`.
2. Re-read the source evidence at `/tmp/le31-daily-2026-12-01/gh/readmes/hanifp62__pesan-mandiri.md` — the security-table row (*"pembatalan transaksi lunas wajib PIN Pemilik"*), the void walkthrough (*"Batalkan Pesanan … masukkan PIN Pemilik"*), the device-revocation line (*"Keluarkan Semua Perangkat (wajib PIN Pemilik)"*) — and the repository metadata at `/tmp/le31-daily-2026-12-01/gh/repos/hanifp62__pesan-mandiri.json`.
3. Confirm the parent report at `/opt/data/le31-daily-research-2026-12-01.md` records the pick as `defer` and the project attachment as `le31 v1 — Core MVP`.
4. Confirm the dedup result by re-running the corpus sweep over `features/` and `specs/`: `grep -rilE 'void.{0,40}(pin|authoris|owner)' features/ specs/` → 10 files, **none of which is a second-authority gate**; `grep -rilE 'cancel.{0,40}owner.{0,30}(approv|pin|confirm)' features/ specs/` → **0 files**; `grep -rilE 'two.person|dual control|four.eyes|second approv|co.sign|differential access' features/ specs/` → 2 files, both unrelated.
5. Confirm the boundaries hold: feature **463** states the credential is unverified, feature **451** states it does not build authentication or a session, feature **450** states *"who authorised it"* as a **field on a refund record** rather than a gate, and feature **32** owns the competing config-level `OWNER_PIN_HASH`.
6. Confirm the first-party finding by re-running `/opt/data/le31-daily-2026-12-01-scripts/le31_firstparty_2026_12_01.py` under `/opt/data/le31-verify-2026-11-11/.venv/bin/python`: the schema census is **10 tables**, and `backend/app/routers/` contains **only** `tables.py` and `backend/app/bot/` **only** `cook_bot.py`.

For a future implementation, required verification includes a test proving **the requester cannot satisfy their own gate**, a test proving **a reversal with no reason is rejected**, a test proving **both actors are recorded**, and a test proving **the ledger consequence matches feature 461's reversal member**. The repository currently has **no test harness, no `pyproject.toml`, no `pytest`/`conftest.py` and no test directory** — the implementer must establish the harness as part of the slice, and must not assume one exists.

**Nothing was executed against Postgres during this research pass** (`psycopg` is not importable in the verification venv). The schema findings are from SQLite behaviour and the DDL rendering, not from a live Postgres round trip. A future implementation must verify against a live database.

## Rollback path

- Delete `features/557-v1-a-settled-transaction-cannot-be-voided-without-the-owners-pin.md`.
- Delete `specs/557-v1-a-settled-transaction-cannot-be-voided-without-the-owners-pin-HANDOFF.md`.
- Remove the feature-557 row from `/opt/data/INDEX.md`.
- No application rollback is needed because this slice changes no runtime code.

## Mandatory LE31 skill list

Before any future implementation, load and follow:

- `le31-conventions` — charter §3.1 the stack and scope invariants, §3.2 the explicit non-goals (**including the per-user-PIN exclusion this feature collides with**), §3.3 the append-only ledger, the truth invariant, and the **seven-check feature gate**;
- `le31-research-workflow` — signed-delta and source-evidence discipline;
- `le31-v1-feature-pattern` — contract conventions, slicing rules, and the *Definition of Done*;
- `le31-handoff-spec` — frozen-contract and HANDOFF discipline;
- `le31-coding-agent-brief` — paste-in prompt generation from this slice contract;
- `pre-merge-review` — independent review before merge.

## Trigger to promote

Promote only when **all** of the following hold:

1. **The owner-absent question has an owner answer.** The source states no fallback, no pending-approval state and no delegated authority. **For a single-owner restaurant, "the owner is elsewhere" is the normal case, and a gate that fails in the normal case is not a gate.** This is the blocking question.
2. **The refusal-vs-deferral question has an owner answer.** *"wajib PIN Pemilik"* says the PIN is required; it does not say whether the void is refused outright or held pending authorisation. **A refusal needs a synchronous check; a deferral needs a pending state, a request queue, an approver surface and a clock.** These are different features.
3. **The credential conflict is resolved** — feature 32's shared config `OWNER_PIN_HASH` or feature 463's per-user `pin_hash`. The source's semantics is specifically *"the Owner"*, which favours a per-user credential and **collides with §3.2**.
4. **§3.2's "Per-user PIN auth in v1" exclusion is explicitly revisited by the owner** — if it is not, this feature is v2 by exclusion and the project attachment changes from `le31 v1 — Core MVP` to `le31 Research`.
5. **An LE31 owner has asked for a void or refund path at all** — the check-1 failure is the blocking one. Nothing in LE31's evidence shows a settled transaction is ever voided.
6. **The refund-tender question has an answer** — the source's *"pilih cara pengembalian dana"* implies the refund method is a *choice* and may differ from the original tender, and **LE31 records `method = cash | card` only (§3.2) with no refund entity at all**.
7. Features **463**, **451** and **461** are closed, and a separate feature is scoped and gated.

**Recorded as a legitimate outcome: this feature is deleted at review.** The vocabulary's standing value survives deletion — the observation that **LE31's entire authority story is textual, while the one feature that would need a real credential collides with an explicit charter non-goal**, and that the corpus already contains **two competing owner-PIN mechanisms** — is worth having written down whether or not a void gate is ever built.
