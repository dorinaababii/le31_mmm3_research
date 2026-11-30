# HANDOFF — Feature 551: v2-AI POS human-confirmation gate before any mutating action

## Active feature path

`features/551-v2-ai-pos-human-confirmation-gate-before-any-mutating-action.md`

**Disposition:** `defer` — v2-AI parking-lot vocabulary reference. **A coding agent must not implement this feature from this handoff.** The handoff records the confirmation-gate shape, the boundary with feature 369 (read-only adapter) and feature 306 (hold-then-confirm saga), and the trigger for a future, separately-gated owner-assistant scope.

## Seven-check gate verdict

| Check | Verdict |
|---|---|
| 1. Raison d'être / JTBD | **ASSUMED** — no LE31 owner has asked for an owner-facing assistant. The JTBD (*"the owner wants the agent to change something, but struggles because it has to be trusted with the write"*) is recorded as hypothetical. The **pattern** is observed and market-proven; the **LE31 need** is not. |
| 2. Viability | **PASS for the pattern, FAIL for v1** — the gate's whole design is that the owner is present to say yes. That fits a single owner and does not fit a waiter or a cook. |
| 3. Practicability / confidence | **FAIL** — the source's substrate is a *hosted cloud-browser* driving a vendor's signed-in Back Office. **LE31 has no such substrate and must not take a dependency on a third party's browser automation.** Only the gate transfers, not the mechanism. |
| 4. Conflict | **No hard conflict** — §3.4 forbids *customer-facing* AI, and this is owner-facing. The §State invariant is *reinforced* by the pattern rather than threatened. **The one thing not to copy is the write path** (add products / reorder stock / set prices) — a gated write is still a model changing operational state and still needs §3.4 + §State review. |
| 5. Outcome, appetite, scope | **DEFER** — v2-AI bucket, and `le31 v2-AI` **does not exist** in this workspace. Time worth spending: one document + one handoff. No code. |
| 6. Cost to operational value | **LOW now** (a document). The real cost is the *gate's* cost to the owner — one confirmation per mutating action — which is recorded as an open question rather than assumed away. |
| 7. Circuit breaker / reversibility | **PASS** — documentation only, fully reversible, no code authorised, no runtime dependency. |

## Files to touch

**None in this disposition.** The only repository files for this slice are the feature contract above and this HANDOFF.

If a future owner-assistant feature is separately approved, likely touch points are:

- `backend/app/models.py` — future `ConfirmationGate` table, **if** the gate is persisted;
- `backend/app/services/assistant.py` — future action-proposal and decision-recording service;
- `backend/app/routers/assistant.py` — future propose/decide endpoints;
- `backend/app/services/audit.py` — the future write path where an approved action and its effect are recorded **together**;
- tests — a proposed action has **no effect** until a decision is recorded; a read records **no** effect; a rejected action leaves no trace of a write; every write in the audit log has a matching decision.

**Ordering constraints (not optional):**

1. The **gate must land before the assistant**. An assistant that can write before a gate exists is the failure this contract names; adding the gate afterwards means retrofitting it onto a surface that already changes money.
2. A future implementation must **not** borrow feature 369's *"read-only therefore safe"* argument. This pick is the **gated mutator**; safety comes from the gate, not from the absence of writes.
3. A future implementation must **not** extend the write path to prices or stock without a separate §3.4 + §State review — features 420 and 427 own the money-side rules.
4. **The confirmation must be producible by a human who is not the model.** A gate the model itself can satisfy is not a gate. This is the single most load-bearing constraint in the contract.

## Verification protocol reference

For this defer disposition, verification is documentary:

1. Read `features/551-v2-ai-pos-human-confirmation-gate-before-any-mutating-action.md`.
2. Re-read the source evidence at `/tmp/le31-daily-2026-11-30/readme/readme_11_cotlet-connect__eposnow-mcp.md` (the gate sentence at line 32, the tool list at line 84, *"Nothing is added until you say yes"* at line 115, *"It only reads…"* at line 123) and the repository metadata at `/tmp/le31-daily-2026-11-30/repos/repo_11_cotlet-connect__eposnow-mcp.json`.
3. Confirm the four-repo family: `readme_10_cotlet-connect__clover-mcp.md`, `readme_11_cotlet-connect__eposnow-mcp.md`, `readme_21_cotlet-connect__spoton-mcp.md`, `readme_22_cotlet-connect__olo-mcp.md` — each carries the same 7-tool shape.
4. Confirm the parent report at `/opt/data/le31-daily-research-2026-11-30.md` records the pick as `defer` and the project attachment as `le31 Research`.
5. Confirm the dedup result by re-running the corpus sweep: `grep -rilE 'cotlet|eposnow|spoton|until you say yes' features/ specs/` → **0 files**.

For a future implementation, required verification includes a test proving **a proposed mutating action has no effect until a human decision is recorded**, a test proving **the read path records no effect**, a test proving **a rejected action leaves no write trace**, and a test proving **every write in the audit log has a matching decision**. The repository currently has **no test harness, no `pyproject.toml`, no `pytest`/`conftest.py` and no test directory** — the implementer must establish the harness as part of the slice, and must not assume one exists.

**Nothing was executed against Postgres during this research pass.** The findings are README- and metadata-level. A future implementation must verify against a live database, not only against the DDL rendering.

## Rollback path

- Delete `features/551-v2-ai-pos-human-confirmation-gate-before-any-mutating-action.md`.
- Delete `specs/551-v2-ai-pos-human-confirmation-gate-before-any-mutating-action-HANDOFF.md`.
- Remove the feature-551 row from `/opt/data/INDEX.md`.
- No application rollback is needed because this slice changes no runtime code.

## Mandatory LE31 skill list

Before any future implementation, load and follow:

- `le31-conventions` — charter §3.1 scope and §3.4 the AI invariant, the truth invariant, and the **seven-check feature gate**;
- `le31-research-workflow` — signed-delta and source-evidence discipline;
- `le31-v1-feature-pattern` — contract conventions, slicing rules, and the *Definition of Done*;
- `le31-handoff-spec` — frozen-contract and HANDOFF discipline;
- `le31-coding-agent-brief` — paste-in prompt generation from this slice contract;
- `pre-merge-review` — independent review before merge.

## Trigger to promote

Promote only when **all** of the following hold:

1. **An LE31 owner has actually asked for an owner-facing assistant.** This is the check-1 failure and it is the blocking one — a market-proven pattern is not an LE31 need.
2. The **§3.4 "non-AI fallback"** question has an owner answer: *what is the non-AI way to run a stock reorder from the owner's phone?* The charter requires it and the source family does not answer it.
3. The **confirmation-capture** question has an answer that does not let the model satisfy its own gate.
4. The **gate-before-assistant** ordering is accepted, and a separate feature is scoped and gated.
5. A new feature is separately scoped under a project that exists at that time — the workspace currently has only `le31 v1 — Core MVP`, `le31 Workflow` and `le31 Research`, and **no v2-AI project**.

**Recorded as a legitimate outcome: this feature is deleted at review** if an owner-facing assistant is never scoped. That is better than a contract that pretends the shape is needed.
