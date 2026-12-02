# HANDOFF — 560-VinsensiusF-tablesense-transactional-outbox-idempotent-upsert

**Status**: defer (parking-lot, watch-list, mechanism reference, no build today)
**Date**: 2026-12-02
**Active feature path**: `/opt/data/le31_mmm3_research/features/560-VinsensiusF-tablesense-mit-python-fastapi-htmx-sqlite-transactional-outbox-idempotent-uuid-upsert-exactly-one-writer-offline-first-restaurant-pos-vocabulary.md`
**LE31 feature gate verdict**: **defer** — the mechanism is portable and on-stack, but **LE31 v1 has no offline mode and no second device, so the outbox has no host today.** Filed as the project's **first all-four-axes on-stack restaurant-POS reference** (Python ✓ FastAPI ✓ HTMX ✓ SQLite/Postgres ✓).

## Gate verdict (seven checks)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | **UNRESOLVED** — *"When the internet drops mid-service, the owner wants to keep taking orders, but struggles because the order and its sync record are written to two different places, so that service continues without duplicates."* Evidence class: **inferred** (medium on the mechanism, **low** on the need). No existing LE31 feature owns it — **but LE31 v1 is single-venue and always-connected, so the JTBD's premise is not LE31's product today.** |
| 2 | Viability | **PARTIAL** — the mechanism is legible to an owner, but it implies a second device and an offline mode, which §3.1's two-surface discipline does not obviously allow. |
| 3 | Practicability and confidence | **PASS on the mechanism** — FastAPI + SQLModel + Postgres + aiogram v3 all present; no new infrastructure. **Rabbit hole:** an outbox is easy to add and hard to make correct (replay ordering, duplicate suppression, retention, offline UI states). Confidence **medium** mechanism / **low** demand. |
| 4 | Conflict | ⚠️ **LIVE SCOPE CONFLICT, not a hard violation** — the outbox has no host until offline operation is decided. §3.3's append-only invariant is **not** violated (an outbox is a separate table of pending operations, not a mutation of ledger history) — **but it adds a second write path**, and idempotency becomes load-bearing there. **Recorded, not resolved.** |
| 5 | Outcome, appetite, scope | v1 outcome. Appetite today is **zero** — no observed outage, no owner request, no incident on file. **Scope cut to the vocabulary.** |
| 6 | Cost to operational value | **FAVOURS DEFERRAL** — cost is non-trivial (outbox table, replay worker, idempotency keys on every write path, offline UI states); value today is **zero observed**. |
| 7 | Circuit breaker | **N/A for a defer.** Fully reversible: delete two files, nothing depends on them. Stop evidence: a recorded outage-driven incident, or an explicit owner decision to support offline operation. |

**Decision: defer.** Check 1 is unresolved (the pain is not established for LE31) and check 4 is a live scope question. **No code, no build time.**

## Trigger policy

This is a **defer artifact (parking-lot)** — a mechanism reference. It does not start a build.

It does **not** wait for LE31 to want what the pick offers. It waits for the **offline question itself** to be asked:

> **If the owner ever reopens whether LE31 should support offline operation** — or if any incident is recorded where an internet outage stopped service — this artifact is **the named on-stack reference**, and it should be read **before** a design is drawn, so the design inherits *"every row has exactly one writer"* rather than rediscovering it.

Secondary trigger: **if LE31 ever gains a second device**, re-read this artifact together with feature 347 (`mdaedalus/tableflow`), feature 348 (`ninondev/stove`) and feature 353 (`FreeOpenSourcePOS/FloCafe`). **All four brush against offline operation and none of them names the write-path mechanism** — this one does.

If neither trigger fires, do nothing.

## Files to touch

**None today, and none under this artifact.** An outbox must never be smuggled in as an implementation task; it is a consequence of an offline decision, not a feature in its own right.

**Explicitly not to be picked up from this source:**
- The **per-sale unit-cost snapshot** mechanism — **feature 559** (`v1-price-quantity-variance-decomposition-of-raw-material-cost`) owns it, from the peer-reviewed side. `tablesense` is a *second, independent* reference for the same mechanism; that is a cross-section, **not** a re-pick.
- The **Claude-powered assistant** — LE31 has no AI surface, §3.1 forbids customer-facing AI, and the source's assistant is a v2-AI element. **Out of scope today.**
- The **staff-rate loss-prevention flag** — a judgement about people, which §3.7 and LE31's no-customer-facing-AI rule make a much heavier lift than an audit log. LE31 already has `audit_logs`.

## Verification protocol reference

- **Parent-verified direct GET**: `https://api.github.com/repos/VinsensiusF/tablesense` → **HTTP 200**, 2026-12-02. Confirms `stargazers_count=0`, `forks_count=0`, `open_issues_count=0`, `size=4583`, `language=Python`, `license.spdx_id=MIT`, `created_at=2026-11-30T23:27:24Z`, `pushed_at=2026-12-01T10:13:38Z`, `archived=false`, `fork=false`, `default_branch=main`, **9 topics** (`claude`, `docker`, `fastapi`, `htmx`, `offline-first`, `point-of-sale`, `postgresql`, `restaurant`, `restaurant-management`). **Read from `/repos/`, NOT from search-result numbers.**
- **Traction disclosure**: ★0/0⑂ with 0 open issues — **no traction evidence in either direction.** The pick is about the *mechanism*, not the project's adoption.
- **Raw fetch**: `/tmp/le31-daily-2026-12-02/gh/repos/VinsensiusF__tablesense.json` · README at `/tmp/le31-daily-2026-12-02/gh/readmes/VinsensiusF__tablesense.json`
- **Anti-fabrication canary**: the literal token returns **0 matches across all 1,063 raw files** on disk (parent-run, strict and case-insensitive), with a **load-bearing negative control**.
- **Manifest integrity**: 1,023 records vs. disk, **0 phantoms, 0 byte mismatches**, manifest byte sum 51,892,299 == disk byte sum over manifest-covered files.
- **Distinct-from-features**: verified **0 matches** against all 367 pre-existing files in `features/`. (`FreeOpenSourcePOS/FloCafe` → feature 353 and `dollyzn/react-menu` → feature 359 were found among the strongest candidates and **excluded as duplicates**.)

## Rollback path

Fully reversible. Vocabulary-only artifact — delete `features/560-*.md` and this HANDOFF, revert the commit. No runtime dependency, no schema, no migration, no retained data.

**Rollback asymmetry note:** this pick carries no safety property, so no rollback would be mistaken for discarding one. (Recorded so it is not conflated with feature 562, where reverting *does* discard a safety property — see that HANDOFF.)

## Mandatory LE31 skill list

- `le31-conventions` — seven-check gate, hard invariants (§3.1 two-role discipline **and the fixed-stack rule**, §3.3 append-only ledger, §3.4 explicit state, §3.5 market scope, §3.7 privacy).
- `le31-research` — GitHub-as-source-of-truth discipline, no-fabrication rule.
- `le31-v1-feature-pattern` — canonical contract shape.
- Do NOT load `le31-feature-pipeline` until this defer is promoted by the owner. Note `le31 v2 owner-pains` / `le31 v2-AI` **do not exist** in the workspace; per `le31-feature-pipeline/SKILL.md` line 33 a sub-issue would attach to `le31 Research` (P-HMM-1).
