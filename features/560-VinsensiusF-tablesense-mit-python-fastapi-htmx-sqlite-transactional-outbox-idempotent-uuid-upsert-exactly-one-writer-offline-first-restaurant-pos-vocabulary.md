# Feature 560 — `VinsensiusF/tablesense` transactional-outbox-+-idempotent-upsert-for-offline-first (defer)

> **NEW observation (2026-12-02).** Documents in-window GitHub Search result `fastapi restaurant`: `VinsensiusF/tablesense` (**MIT ✓ §3.2 STRICTLY-COMPATIBLE — code-shape adoptable**, **★0 / 0⑂**, **4,583 KB modest**, **Python ✓ ON-STACK**, created 2026-11-30T23:27:24Z AND pushed 2026-12-01T10:13:38Z = **IN-WINDOW BY BOTH FIELDS** (~2-day-old repo with an in-window push), default branch `main`, **9 topics**: `claude` · `docker` · `fastapi` · `htmx` · `offline-first` · `point-of-sale` · `postgresql` · `restaurant` · `restaurant-management`). Description (verbatim, parent-verified via direct `GET /repos/` 2026-12-02): *"Offline-first, AI-assisted point-of-sale system for multi-branch restaurants, featuring HQ sync, QRIS payments, margin analytics and loss-prevention alerts. Built with FastAPI, HTMX and Claude."* **Fully reversible** (vocabulary-only artifact).

## Goal

Retain `VinsensiusF/tablesense` as the **canonical on-stack offline-sync reference** for LE31, documenting the **transactional outbox + idempotent UUID upsert** pair — the mechanism by which a branch keeps serving through an internet outage and reconnects **without duplicates and without a merge step**. No code today.

This is the **first candidate in this project's history to match LE31 on all four of language, web framework, template approach, and data store simultaneously** (Python ✓ FastAPI ✓ HTMX ✓ SQLite/Postgres ✓), which makes it the right artifact to hold when the offline question is finally asked.

## Scope

**In scope (defer artifact):**
- A written record: MIT, ★0/0⑂, 4,583 KB, Python ON-STACK, in-window by both fields, 9 topics.
- A decision record: verdict is `defer`, with the reason stated precisely — **LE31 v1 has no offline mode and no second device, so the outbox has no host today.**
- A named vocabulary: **transactional-outbox / idempotent-upsert / exactly-one-writer.**
- A cross-section reference with features 347 (`mdaedalus/tableflow`), 348 (`ninondev/stove`) and 353 (`FreeOpenSourcePOS/FloCafe`) — all three of which brush against offline operation without naming the write-path mechanism.

**Out of scope (defer artifact):**
- Any code change to LE31 today.
- Any outbox table, any idempotency key, any replay worker, any offline UI state. **None of these may be smuggled in as an implementation task.**
- **The source's Claude-powered assistant.** `tablesense` ships an AI assistant that *"answers questions about sales, stock and staff using read-only tools over the same service layer."* LE31 has **no AI surface at all**, §3.1 forbids customer-facing AI, and the source's assistant is a v2-AI element. **It is deliberately excluded from this pick** and recorded here only so a future reader does not think it was overlooked.

## Description

GitHub `VinsensiusF/tablesense` — *"Offline-first, AI-assisted point-of-sale system for multi-branch restaurants, featuring HQ sync, QRIS payments, margin analytics and loss-prevention alerts. Built with FastAPI, HTMX and Claude."*

**Stack match matrix:**

| `tablesense` component | LE31 charter §3.1 | Match? |
|---|---|---|
| Python | Python 3.13 | ✅ language matches |
| FastAPI | FastAPI | ✅ framework matches |
| HTMX | HTMX (waiter web UI) | ✅ **template approach matches** |
| SQLite (branch) / PostgreSQL (HQ) | Postgres in production | ✅ **both ends of LE31's own dev/prod split** |
| Branch node + HQ server | single venue, single server | ❌ **multi-branch — the shape does not match** |
| Claude assistant | no AI surface | ❌ **off-charter; excluded** |
| Outbox + idempotent upserts | no offline mode | ⚠️ **mechanism portable, host absent** |

**⭐ The mechanism, verbatim from the source's own README:**

> *"The internet drops mid-service"* — *"Each branch can run a node server with SQLite. A transactional outbox and idempotent uuid upserts push sales to HQ when the line is back, with no duplicates and nothing to merge, because every row has exactly one writer."*

**The load-bearing clause is the last one.** *"Every row has exactly one writer"* is what removes the need for a merge or conflict-resolution step: if the branch is the only writer to its own rows, the server can deduplicate on a client-supplied UUID and never has to reconcile two versions of the same row. **That is a sharper statement than "use idempotency keys", and it is the part worth keeping.**

**Two adjacent mechanisms from the same README, recorded but NOT picked** (both belong to other questions):

- **Per-sale unit-cost snapshotting:** *"Every sale snapshots its unit cost. Weighted-average cost updates on each purchase, and the margins page flags dishes that slipped past their target food-cost %."* **This is the price-variance mechanism** that feature 559 (`v1-price-quantity-variance-decomposition-of-raw-material-cost`) already owns from the OpenAlex paper `10.58784/cfabr.545`. **`tablesense` is a second, independent, on-stack reference for the same mechanism** — recorded here as a cross-section, **not** re-picked.
- **Loss prevention:** *"Voids, discounts, refunds, items removed after sending, and short cash drawers are audited. Staff whose rate is ≥2× the team's are flagged, and stock-count variance shows where ingredients disappear."* The **audit-log half** is transferable and LE31 already has `audit_logs`. The **staff-rate flagging half** is a judgement about people — under §3.7 and LE31's no-customer-facing-AI rule it is a much heavier lift, and it is **not** picked.

## Data model

**None today, and deliberately so.** The outbox mechanism implies at minimum: a business table carrying a client-generated idempotency key, an outbox table carrying the pending operation, and a replay path with a retention policy. **LE31 v1 has none of these, and adding them without a decision on offline operation would be building a feature that has no user.**

**The specific conflict to record:** LE31's §3.3 invariant is *"every prepared-item quantity change is a new `StockEntry`. Never update or delete ledger events."* An outbox does **not** violate this — it is a separate table of pending operations, not a mutation of ledger history. **But it does add a second write path**, and a second write path to a table whose current state is derived from an append-only ledger is exactly where idempotency becomes load-bearing rather than decorative. **That is the reason the mechanism is worth studying before the question is asked, and the reason it must not be built before it is asked.**

## Implementation steps

1. Do not implement, and do not add an outbox table, from this artifact.
2. If the owner ever reopens the offline question, this artifact is **the named on-stack reference** — read it *before* designing, so the design inherits *"every row has exactly one writer"* rather than rediscovering it.
3. If LE31 ever gains a second device, re-read this artifact together with feature 347 (`mdaedalus/tableflow`), feature 348 (`ninondev/stove`) and feature 353 (`FreeOpenSourcePOS/FloCafe`) — **all four brush against offline operation and none of them names the write-path mechanism.**
4. **Do not** pick up the source's per-sale unit-cost mechanism from here: feature 559 owns it, from the peer-reviewed side. Re-read that feature instead.

## Telegram interaction

None today. The outbox is a **server-side write-path** concern and has no cook-surface component. LE31's cook surface is aiogram v3 by charter (§3.1) and this artifact does not touch it.

**One adjacent note for the cook surface, recorded because it is the same failure mode:** the outbox exists because a *network* failure must not lose a write. LE31's cook bot has an equivalent exposure — a long handler can block the aiogram event loop. **The aiogram release in this window (`v4-baseline/3.x-optimised: Resolve magic filters on the event loop; add blocking() escape (#2112)`, 2026-11-28) is the same class of problem in the same framework.** These are different mechanisms, but they are the same *question*: what happens to an operation when the thing it depends on stops responding? **Recorded as a cross-section, not as a pick.**

## Dependencies

- **Unmade:** whether LE31 ever supports offline operation. This is **not** a question the current charter asks, and this artifact does not answer it.
- **Unmade:** whether LE31 ever has a second device. §3.1's two-role discipline (waiter web UI + cook Telegram bot) is the current answer.
- **Unmade:** the multi-branch question. LE31 is a single restaurant; `tablesense` is explicitly multi-branch, and its HQ sync has no LE31 counterpart.
- **Existing:** feature 559 (`v1-price-quantity-variance-decomposition-of-raw-material-cost`) owns the unit-cost-snapshot mechanism. **Do not re-pick it from this source.**

## Open questions

1. **Would LE31 ever need offline operation at all?** The honest answer today is no, and §3.1's smallest-useful-ops-system principle argues against building for a problem that has not happened. **This is the question the pick is parked on, and it has never been asked.**
2. **Is an outbox a write-path concern or a product feature?** It is a write-path concern. If it is ever built as a product feature (offline mode for the waiter), it must be gated on its own merits — **not** inherited from a research pick.
3. **Does "exactly one writer" survive a second surface?** If the cook surface ever writes to the same tables, the single-writer property breaks and the mechanism must be re-derived. **This is the sharpest unasked question in this artifact.**
4. **What is the idempotency key's lifetime?** A UUID per operation, or a UUID per business row with a sequence? The source says *"idempotent uuid upserts"* and does not say which. **The difference decides whether replay is safe.**

## Why this matters

Because it is the **only artifact in this project's history that matches LE31's stack on all four axes at once**, and because its central sentence is a precise answer to a question LE31 has not yet asked.

Almost every other restaurant-POS reference in this project's corpus is off-stack (TypeScript, PHP, Rust, C#) or licence-blocked (AGPL-3.0, NOASSERTION), and is therefore **vocabulary-only by §3.2**. `tablesense` is **MIT and on-stack**, so its mechanism is not merely readable — it is **adoptable**, should the question ever be asked.

And the mechanism is a good one. *"A transactional outbox and idempotent uuid upserts push sales to HQ when the line is back, with no duplicates and nothing to merge, because every row has exactly one writer"* is a two-sentence statement of how to survive a network failure without corrupting a ledger. LE31's §3.3 append-only ledger makes this problem **harder** than it is for a normal CRUD app, because "the last write wins" is not available as a repair strategy. **A reference that has already solved that for a multi-branch SQLite deployment, in Python, on FastAPI, with HTMX, is worth having on file — even though today it is worth having on file and nothing more.**

---
*Feature contract written 2026-12-02 by the LE31 daily-research cron. Source: `VinsensiusF/tablesense`, parent-verified 2026-12-02 via direct `GET /repos/`. Report: `/opt/data/le31-daily-research-2026-12-02.md`. Gate verdict: `defer`.*
