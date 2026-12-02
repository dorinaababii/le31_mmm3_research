# Feature 561 — `net1o/FoodFlow-Alibaba-` kitchen-board-+-countdown-timer-+-overdue-alert-+-accept-reject-with-audit-reason (defer)

> **NEW observation (2026-12-02).** Documents in-window GitHub Search result `restaurant-pos`: `net1o/FoodFlow-Alibaba-` (**MIT ✓ §3.2 STRICTLY-COMPATIBLE — code-shape adoptable**, **★0 / 0⑂**, **13,848 KB modest**, TypeScript — **framework OFF-STACK**, created 2026-11-30T19:55:53Z AND pushed 2026-11-30T19:56:31Z = **IN-WINDOW BY BOTH FIELDS** (~1.3-day-old repo), default branch `main`, **zero topics**, 0 open issues). Description (verbatim, parent-verified via direct `GET /repos/` 2026-12-02): *"Multi-branch restaurant ordering, kitchen display, smart dispatch, delivery tracking, inventory, and workforce settlement platform."* **Fully reversible** (vocabulary-only artifact).

## Goal

Retain `net1o/FoodFlow-Alibaba-` as the **canonical operator-review-with-a-reason reference** for LE31, documenting two mechanisms the charter's state discipline can use: a **kitchen board with countdown timers and overdue alerts**, and an **operator console that accepts or rejects an order only with an audit reason attached**. No code today.

The second mechanism is the more valuable of the two, and the reason this pick exists at all: LE31 has **no way to record that an order was refused, and why**. That is a trail question, and LE31's §3.3 audit philosophy has no answer for it.

## Scope

**In scope (defer artifact):**
- A written record: MIT, ★0/0⑂, 13,848 KB, TypeScript off-stack, in-window by both fields, zero topics.
- A decision record: verdict is `defer`, with the reason stated precisely — **the surfaces exist in LE31 already, but the requirement is unproven, and the undo window is a live tension with §3.1's state discipline.**
- A named vocabulary: **kitchen-board-as-a-queue / countdown-and-overdue / accept-or-reject-with-an-audit-reason.**
- A cross-section reference with feature 348 (`ninondev/stove` — ESC/POS kitchen ticket), feature 355 (`Haroon-World/RestaurantPOS_Android`) and feature 362 (`xenithpulse/xp-thermal-service`) — the persistent *kitchen-surface* cluster.

**Out of scope (defer artifact):**
- Any code change to LE31 today.
- **The delivery, dispatch and workforce-settlement subsystems.** The source covers rider dispatch, COD cash drawer, payroll, 21 executive HQ modules and a non-coder owner presentation. **None of that is LE31's shape** — LE31 is single-venue with no delivery and no payroll. Recorded as the reason the pick is a vocabulary reference and not a feature.
- **The Pakistani payment rails** (EasyPaisa, JazzCash, QRIS). **These are off-§3.5** — LE31's market scope is Italy and the euro. Not picked, not evaluated.

## Description

GitHub `net1o/FoodFlow-Alibaba-` — *"Multi-branch restaurant ordering, kitchen display, smart dispatch, delivery tracking, inventory, and workforce settlement platform."*

**Stack match matrix:**

| `FoodFlow-Alibaba-` component | LE31 charter §3.1 | Match? |
|---|---|---|
| TypeScript / Vite / PWA | Python 3.13 + FastAPI | ❌ **OFF-STACK** — but MIT, so the *shape* is adoptable per §3.2 |
| Supabase / Firestore | Postgres (SQLModel) | ❌ **OFF-STACK** — different data layer entirely |
| Live KDS prep board | cook Telegram bot | ⚠️ **surface overlaps**; delivery mechanism differs (PWA board vs. Telegram bot) |
| Branch Ops console (accept/reject) | waiter web UI | ⚠️ **surface overlaps**; LE31 has no reject step at all |
| Rider dispatch / COD / payroll | — | ❌ **no LE31 analogue** |
| QRIS / EasyPaisa / JazzCash | EUR, Italy | ❌ **off-§3.5 market scope** |

**⭐ The cook-surface mechanism, verbatim from the source's README:**

> *"Kitchen Display System (`Ops → Kitchen KDS`) — High-contrast live prep board with countdown timers, overdue alerts, item-level completion checkboxes, and delay reporting."*

**⭐ The operator-review mechanism, verbatim:**

> *"Branch Operations Console (`Ops → Branch Ops`) — Verify EasyPaisa/JazzCash Transaction IDs (TID), accept/reject orders with audit reasons, auto-dispatch riders, manage ingredient stock, and close the daily COD cash drawer."*

**The phrase that matters is *"with audit reasons"*.** In the source, the reason is not a free-text note attached to a rejection — it is a **required field of the rejection**. A rejection without a reason is not a state the console can represent. That is the mechanism: **the trail is a precondition of the transition, not a consequence of it.**

**Why this is a real gap for LE31.** LE31's state discipline says *"operational transitions are explicit user actions. Do not silently send, serve, close, or reconcile an order."* LE31 has **no transition for refusing an order**. A waiter who cannot take an order today has no vocabulary for it — no "rejected", no "unavailable", no reason. The order simply does not exist. **That is not a bug in LE31; it is a gap in the model**, and it is exactly the kind of gap §3.3's audit philosophy is designed to make visible.

**The academic cross-section.** The OpenAlex paper *"On-Demand Service Strategies of Restaurants Under Order Congestion and Platform Policies"* (DOI `10.3390/systems14121537`, OpenAlex `W7125683148`, published 2026-11-30, venue *Systems*) supplies the constraint underneath the countdown timer, verbatim:

> *"the increasing volume of orders continues to put pressure on limited kitchen capacity, leading to congestion and longer customer waiting times."*

**This is the first peer-reviewed in-window source this pass produced that names the constraint LE31's cook surface exists to expose.** Its limits are explicit and must travel with it: it is an **analytic model with parametric data and 0 citations** — evidence about *possibility of framing the problem*, **not** evidence that LE31's restaurant has it.

**A second, independent observation of the same constraint** comes from OpenAlex DOI `10.35870/ijsecs.v6i3.8325` (2026-12-01, a 25-table Indonesian venue): *"food fulfillment intervals frequently extend up to 40 minutes."* And from DOI `10.69533/informatech.volume3number2.633` (2026-12-01): *"ordering queues extended up to 25 minutes during peak meal intervals."* **Both are guest-self-ordering deployments and both are off-§3.1 scope — they are recorded as evidence that queue delay is a measurable restaurant cost, not as candidates.**

## Data model

**None today, and deliberately so.** The two mechanisms together imply: a per-ticket state with a timestamp that a countdown can be computed from, an overdue threshold, a per-item completion flag, a rejection transition, and a **required reason** attached to that rejection.

**The specific thing LE31 does not have:** a rejection transition with a required reason. LE31's `StockEntry` ledger (§3.3) is append-only and never updated — **and that is exactly why a rejection cannot be modelled as an update.** If a rejected order were to touch stock (an order that was confirmed and then refused), the correct expression is **another `StockEntry`**, not an edit — a reversal is a new event, never a mutation. **This mirrors the mechanism already recorded in feature 348 and in the 2026-11-19 report's `traust-ledger` work: append-only means a "cancel" is a positive event with a reason, and the reason has to live somewhere durable.**

**That is the transferable design idea, and it is worth stating plainly: the reason must be part of the event, not a comment on it.**

## Implementation steps

1. Do not implement, and do not add a rejection state, from this artifact.
2. If a v1 PR ever proposes a cook-side ticket state transition, **read this artifact first** — in particular, the rule that a rejection's reason is a **required field of the transition**, not an optional annotation.
3. If a v1 PR ever proposes anything touching order acceptance or refusal, **read feature 348's ESC/POS kitchen-ticket vocabulary and this artifact together** — the ticket-printing side and the state side are one slice, not two.
4. **The undo window is explicitly NOT authorised by this artifact.** If it is ever proposed, it requires its own gate, because it is the one part of this pick that touches the charter's state discipline (see below).

## Telegram interaction

**None today.** The source's KDS is a **PWA board**; LE31's cook surface is an **aiogram Telegram bot**. **The shapes differ and the difference is not incidental:** a web board can re-render a countdown every second for free, whereas a Telegram bot must push a message or edit one. **If the countdown mechanism is ever adopted, it will need a Telegram-native rendering strategy** — a message edited on a tick, or a digest pushed periodically — and **that is a real design question, not a port**. Recorded so a future implementer does not assume the board design transfers.

**The accept/reject mechanism, by contrast, transfers more cleanly:** the waiter surface is already a web UI, so a required-reason dialog is an ordinary form.

## Dependencies

- **Existing:** LE31's cook Telegram bot (§3.1) is the surface this pick's mechanism would land on.
- **Existing:** LE31's `StockEntry` append-only ledger (§3.3) constrains how a refusal could touch stock — a refusal that reverses stock is a **new** `StockEntry`, never an update.
- **Unmade:** whether a cook-side ticket may be **un-settled** — i.e. whether an undo window exists at all. See Open question 1.
- **Unmade:** whether LE31 ever records an order **refusal** at all. Today there is no such transition, so this pick names a gap rather than proposing a fix.
- **Watch:** the OpenAlex congestion paper is 0-cited. If it accrues citations, re-read it; the framing may firm up.

## Open questions

1. ⚠️ **May a settled cook-side ticket be un-settled?** This is the sharpest unmade decision in this artifact. The source's `matbakh`-adjacent sibling and the wider POS family offer an **undo window** — *"Urungkan 5 detik"* (a 5-second undo) in `poscraft-lite`, and `matbakh`'s named ticket states. **LE31's ledger philosophy is built on settled states being settled.** A KDS ticket is not a `StockEntry`, so §3.3 does not directly bind it — **but the spirit does, and the tension is recorded rather than resolved.**
2. **What is the overdue threshold, and who sets it?** Per-dish? Per-ticket? Shift-dependent? **A threshold nobody chose is a threshold that cries wolf on every slow dish.**
3. **Does "item-level completion" mean the ticket can be partially done?** The source's per-item checkboxes imply yes. LE31's ticket model is currently whole-order. **Partial completion changes what a "served" transition means.**
4. **Where does the rejection reason live?** It must be durable and append-only to satisfy §3.3 — which means it is part of an event, not a field on a mutable row. **This is the design question that makes the mechanism non-trivial.**
5. **Does the countdown measure from order time or from kitchen-accept time?** `matbakh` answers this explicitly and honestly: *"Elapsed minutes count from the moment of import, not from when the guest ordered, and use the device clock."* **The two answers are very different numbers, and one of them is not a latency measurement at all.**

## Why this matters

Because **LE31 has a cook surface with no way to say "no"**, and because the source that demonstrates the fix also demonstrates the discipline that makes the fix safe.

Most restaurant-POS references are about *doing more*. This one is about **refusing correctly**. A branch-ops console where a rejection carries a mandatory reason is a small, legible idea that a non-technical owner can operate and a developer cannot accidentally break — which is exactly check 2 of the gate, and exactly the property LE31's §3.3 ledger discipline is built on.

And the academic cross-section gives the mechanism a name in the literature for the first time in this project's corpus: **kitchen capacity is a finite resource that orders queue against**, and a board that shows the queue is a measurement instrument. That is the shape of LE31's cook surface in one sentence.

**The honest limit, stated plainly:** the source is a 1.3-day-old ★0 TypeScript project with zero topics, built for a multi-branch Pakistani delivery business with payroll and rider dispatch that LE31 will never have. **Its value is the two named mechanisms and the required-reason rule — not the project, and not its adoption.** The mechanism transfers; the system does not.

---
*Feature contract written 2026-12-02 by the LE31 daily-research cron. Source: `net1o/FoodFlow-Alibaba-`, parent-verified 2026-12-02 via direct `GET /repos/`. Academic cross-section: OpenAlex `W7125683148` / DOI `10.3390/systems14121537`. Report: `/opt/data/le31-daily-research-2026-12-02.md`. Gate verdict: `defer`.*
