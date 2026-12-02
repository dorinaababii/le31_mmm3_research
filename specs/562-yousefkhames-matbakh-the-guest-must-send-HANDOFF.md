# HANDOFF — 562-yousefkhames-matbakh-the-guest-must-send

**Status**: defer (parking-lot, watch-list, **safety-property record**, no build today)
**Date**: 2026-12-02
**Active feature path**: `/opt/data/le31_mmm3_research/features/562-yousefkhames-matbakh-mit-vanilla-js-static-qr-menu-whatsapp-ordering-kitchen-screen-the-guest-must-press-send-the-system-never-sends-idempotent-import-by-order-id-vocabulary.md`
**LE31 feature gate verdict**: **defer** — and the reason is favourable: **the rule is already LE31's own §3.4 invariant, independently confirmed from outside, so there is nothing left to build.**

## Gate verdict (seven checks)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | **RESOLVED, and externally confirmed** — *"When a guest's order is ready to be transmitted, the waiter wants the venue to decide whether it is actually sent, but struggles because the system would otherwise send on the guest's behalf, so that the restaurant is never committed without a human act."* LE31's §3.4 says *"Do not silently send, serve, close, or reconcile an order."* **The source says: *"The guest must press send. Opening a draft is not sending."*** Same rule, independently arrived at, unrelated project. Evidence class: **observed**, confidence **high** on the rule, **medium** on its value as a new artifact. |
| 2 | Viability | **PASS, strongly** — the rule needs no training, no administration, no specialist help. It is a *refusal to automate*, and refusals are the cheapest thing to operate. |
| 3 | Practicability and confidence | **PASS** — the rule needs **no stack change at all**. The companion half (an idempotency key on the import) is a small, well-understood addition. Confidence **high**. |
| 4 | Conflict | **NO CONFLICT — the rule *is* the charter.** §3.2 money, §3.3 stock, §3.4 explicit state and §3.7 privacy are all *strengthened* by it. The source's own privacy posture — *"The app stores no customer name or phone number"* — matches §3.7's *"v1 guest demographics are counts, not identity or contact data."* **Two invariants confirmed from outside, in one artifact.** |
| 5 | Outcome, appetite, scope | v1 outcome. Appetite **low as a feature** — **LE31 has no guest-facing surface in v1, so there is nothing to attach the rule to.** The rule is already satisfied by construction. Scope is **vocabulary only**. |
| 6 | Cost to operational value | Implementation cost is **near zero for the rule** and **small for the idempotency key**; value is **insurance** against a class of defect (a system acting on an order nobody confirmed) that is expensive and hard to detect. **High confidence, low impact, near-zero cost — a cheap thing to keep, not a thing to build.** |
| 7 | Circuit breaker | **N/A for a defer.** Fully reversible as an artifact — **but see the rollback asymmetry note below, which is the important part.** |

**Decision: defer.** No code, and the *reason* is favourable: **the rule is already satisfied by LE31's existing design.**

## Trigger policy

This is a **defer artifact (parking-lot)**, and it is the **most operationally important of the three** despite being the smallest and having the fewest stars.

It does **not** wait for LE31 to want what the pick offers — **LE31 already has it.** It waits for the moment the rule could be broken:

> **Before any LE31 surface is built that could act on the restaurant's behalf** — an external integration, a delivery platform, a webhook, an outbound message, or a guest-facing page — **this artifact must be read.** The rule it states is the rule LE31 must not violate, and **it is much cheaper to honour a rule in design than to retrofit it.**

Secondary trigger: **if an idempotency key is ever added to LE31's write path**, this artifact is one of the named references for it — alongside the 2026-10-29 pass's `StockEntry.by_user_id` finding (no idempotency key on the ledger) and feature 348's append-only discipline.

Third trigger: **if LE31's cook-side ticket vocabulary is ever revised**, read this artifact together with feature 561 (`net1o/FoodFlow-Alibaba-` — the server-side accept/reject-with-audit-reason counterpart) — the client-side rule and the server-side trail are one slice.

If none of these fires, do nothing.

## Files to touch

**None today, and none under this artifact.**

**Explicitly not to be picked up from this source:**
- **Any guest-facing surface.** LE31 v1 has a waiter web UI and a cook Telegram bot; it has **no guest surface at all**. Building one is a §3.1 product decision (a third client) and **is not authorised here.**
- **QR table ordering, WhatsApp as a transport, Arabic RTL, white-label theming, static hosting, GitHub Pages deployment.** These are the source's product. **Only the rule transfers.**
- **The source's order-code construction.** Verbatim: *"An order code can be edited by anyone who knows the format."* The source's idempotency key is **trust-based and human-typed**. LE31 would need a real key. **The mechanism transfers; the key must be replaced.**

## Verification protocol reference

- **Parent-verified direct GET**: `https://api.github.com/repos/yousefkhames/matbakh` → **HTTP 200**, 2026-12-02. Confirms `stargazers_count=0`, `forks_count=0`, `open_issues_count=1`, `size=2467`, `language=JavaScript`, `license.spdx_id=MIT`, `created_at=2026-11-26T07:13:20Z`, `pushed_at=2026-11-30T16:42:46Z`, `archived=false`, `fork=false`, `default_branch=main`, `homepage=https://yousefkhames.github.io/matbakh/`, **10 topics** (`arabic`, `github-pages`, `kitchen-display`, `pwa`, `qr-menu`, `restaurant`, `rtl`, `vanilla-js`, `whatsapp-ordering`, `white-label`). **Read from `/repos/`, NOT from search-result numbers.**
- **Traction disclosure**: ★0/0⑂ with 1 open issue — **no traction evidence in either direction.** The source describes itself as a *"demo / portfolio project."* **Nothing about its quality or adoption is claimed.**
- **Raw fetch**: `/tmp/le31-daily-2026-12-02/gh/repos/yousefkhames__matbakh.json` · README at `/tmp/le31-daily-2026-12-02/gh/readmes/yousefkhames__matbakh.json`
- **Anti-fabrication canary**: **0 matches across all 1,063 raw files**, with a load-bearing negative control.
- **Manifest integrity**: 1,023 records vs. disk, **0 phantoms, 0 byte mismatches**.
- **Distinct-from-features**: verified **0 matches** against all 367 pre-existing files in `features/`.

## Rollback path

Fully reversible. Vocabulary-only artifact — delete `features/562-*.md` and this HANDOFF, revert the commit. No runtime dependency, no schema, no migration, no retained data.

**⚠️ Rollback asymmetry note — this one IS different, and the difference is the point.** Features 365 and 366 carry **no safety property**, so no rollback could be mistaken for discarding one. **This artifact does carry a safety property**: it is the recorded statement of a rule that protects against the system acting on an order nobody confirmed. **Reverting it does not make the rule false — §3.4 still says it — but it removes the external confirmation, the concrete wording, and the trigger that would make a future implementer read it before building an outbound surface.** **If this artifact is ever deleted, the §3.4 rule has lost its witness and its trigger.** That is worth knowing before anyone tidies it away.

## Mandatory LE31 skill list

- `le31-conventions` — seven-check gate, hard invariants (§3.1 two-role discipline, §3.3 append-only ledger, **§3.4 explicit state — the central invariant of this pick**, §3.5 market scope, §3.7 privacy).
- `le31-research` — GitHub-as-source-of-truth discipline, no-fabrication rule.
- `le31-v1-feature-pattern` — canonical contract shape.
- Do NOT load `le31-feature-pipeline` until this defer is promoted by the owner. Note `le31 v2 owner-pains` / `le31 v2-AI` **do not exist** in the workspace; per `le31-feature-pipeline/SKILL.md` line 33 a sub-issue would attach to `le31 Research` (P-HMM-1).
