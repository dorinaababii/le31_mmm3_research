# HANDOFF — 561-net1o-FoodFlow-Alibaba-kitchen-board-audit-reason

**Status**: defer (parking-lot, watch-list, mechanism reference, no build today)
**Date**: 2026-12-02
**Active feature path**: `/opt/data/le31_mmm3_research/features/561-net1o-FoodFlow-Alibaba-mit-kitchen-board-countdown-timer-overdue-alert-item-level-completion-accept-reject-orders-with-audit-reasons-branch-ops-console-vocabulary.md`
**LE31 feature gate verdict**: **defer** — the surfaces exist in LE31 already, but the requirement is unproven, **and the undo window is a live tension with §3.1's state discipline.**

## Gate verdict (seven checks)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | **PARTIALLY RESOLVED** — *"When the kitchen is backed up, the cook wants to know which ticket is oldest, but struggles because every ticket looks the same, so that the oldest order is not cooked last."* **This maps onto an existing LE31 feature** (the cook Telegram bot), which satisfies the "link to an existing feature" clause. The second half — *"the waiter needs to record why an order was not accepted, so that the trail is reconstructible"* — **maps onto nothing LE31 owns today.** Evidence class: **observed-by-proxy**, confidence **low-medium**. |
| 2 | Viability | **PASS** — a countdown timer and an overdue marker are directly legible to a cook and to an owner, need no hidden administration, and are exactly what a Telegram bot renders well. The accept/reject-with-reason step is legible to a waiter: *"why didn't you take this order?"* is a question an owner genuinely needs answered. |
| 3 | Practicability and confidence | **PASS** — aiogram v3 renders timers; SQLModel stores the state. **Rabbit hole: the undo window** (see check 4). Confidence **medium** on the mechanism. |
| 4 | Conflict | ⚠️ **LIVE TENSION, UNRESOLVED** — §3.1: *"operational transitions are explicit user actions. Do not silently send, serve, close, or reconcile an order."* An undo window is **not silent** (it is an explicit, user-initiated reversal) — **but it makes a settled transition reversible, and LE31's ledger philosophy (§3.3, append-only, never update or delete) is built on settled states being settled.** A KDS ticket is **not** a `StockEntry`, so §3.3 does not directly bind it — **but the spirit does.** The **accept/reject-with-reason half has NO conflict** and is the safer of the two mechanisms. **Recorded, not resolved.** |
| 5 | Outcome, appetite, scope | v1 outcome. Appetite **low** — the surface exists and works; this is an enhancement, not a gap. **Scope cut to the vocabulary.** |
| 6 | Cost to operational value | **FAVOURS DEFERRAL** — cost is moderate (a state machine on the ticket, a timer, a required audit-reason field); value is unproven but plausible. |
| 7 | Circuit breaker | **N/A for a defer.** Fully reversible as an artifact. The *feature* it names would need a defined rollback — a ticket state can be reverted by re-issuing a transition, **which is exactly why the undo window needs an owner decision before it is built.** |

**Decision: defer.** Check 4 is the live tension: the undo window is not authorised by this artifact.

## Trigger policy

This is a **defer artifact (parking-lot)** — a mechanism reference. It does not start a build.

> **If the first v1 PR that adds a cook-side ticket state transition** is proposed, this artifact must be read **first** — in particular the rule that a rejection's reason is a **required field of the transition**, not an optional annotation.

Secondary trigger: **if a v1 PR ever proposes anything touching order acceptance or refusal**, read this artifact **together with feature 348's ESC/POS kitchen-ticket vocabulary** — the ticket-printing side and the state side are **one slice, not two**.

Third trigger, and the sharpest: **if anyone proposes an undo window on a settled ticket**, this artifact does **not** authorise it. It requires **its own gate**, because it is the one part of this pick that touches the charter's state discipline.

If none of these fires, do nothing.

## Files to touch

**None today, and none under this artifact.**

**Explicitly not to be picked up from this source:**
- **Delivery, rider dispatch, COD cash drawer, workforce settlement, payroll, the 21-module HQ console, and the non-coder owner presentation.** LE31 is single-venue with no delivery and no payroll. **None of this is LE31's shape.**
- **QRIS / EasyPaisa / JazzCash.** **Off-§3.5** — LE31's market scope is Italy and the euro. Not evaluated.
- **The countdown/overdue mechanism as a build.** It is recorded; it is not authorised.

## Verification protocol reference

- **Parent-verified direct GET**: `https://api.github.com/repos/net1o/FoodFlow-Alibaba-` → **HTTP 200**, 2026-12-02. Confirms `stargazers_count=0`, `forks_count=0`, `open_issues_count=0`, `size=13848`, `language=TypeScript`, `license.spdx_id=MIT`, `created_at=2026-11-30T19:55:53Z`, `pushed_at=2026-11-30T19:56:31Z`, `archived=false`, `fork=false`, `default_branch=main`, **zero topics**. **Read from `/repos/`, NOT from search-result numbers.**
- **Traction disclosure**: ★0/0⑂ with **zero topics** — **no traction evidence in either direction.**
- **Academic cross-section, parent-verified**: OpenAlex `W7125683148` / DOI `10.3390/systems14121537`, *"On-Demand Service Strategies of Restaurants Under Order Congestion and Platform Policies"*, published **2026-11-30**, venue *Systems*, **0 citations**. Abstract reconstructed **parent-side** from `abstract_inverted_index`. **Caveats carried with it:** analytic model, parametric data, 0 citations — evidence about *possibility of framing*, **not** about LE31's restaurant.
- **Raw fetch**: `/tmp/le31-daily-2026-12-02/gh/repos/net1o__FoodFlow-Alibaba-.json` · README at `/tmp/le31-daily-2026-12-02/gh/readmes/net1o__FoodFlow-Alibaba-.json` · paper at `/tmp/le31-daily-2026-12-02/openalex/01_restaurant-operations.json`
- **Anti-fabrication canary**: **0 matches across all 1,063 raw files**, with a load-bearing negative control.
- **Distinct-from-features**: verified **0 matches** against all 367 pre-existing files in `features/`.

## Rollback path

Fully reversible. Vocabulary-only artifact — delete `features/561-*.md` and this HANDOFF, revert the commit. No runtime dependency, no schema, no migration, no retained data.

**Rollback asymmetry note:** this pick carries no safety property, so no rollback would be mistaken for discarding one. **It does, however, name a gap in LE31's order-refusal vocabulary** — and reverting the artifact does not close that gap, it only stops recording it. (Recorded so the difference from feature 562 is not blurred: there, reverting *does* discard a safety property.)

## Mandatory LE31 skill list

- `le31-conventions` — seven-check gate, hard invariants (§3.1 two-role discipline, §3.3 append-only ledger, §3.4 explicit state, §3.5 market scope, §3.7 privacy).
- `le31-research` — GitHub-as-source-of-truth discipline, no-fabrication rule.
- `le31-v1-feature-pattern` — canonical contract shape.
- Do NOT load `le31-feature-pipeline` until this defer is promoted by the owner. Note `le31 v2 owner-pains` / `le31 v2-AI` **do not exist** in the workspace; per `le31-feature-pipeline/SKILL.md` line 33 a sub-issue would attach to `le31 Research` (P-HMM-1).
