# Feature 552 — `v1-restaurant-table-service-timer-with-unattended-escalation`

> **Pick B of Daily Research 2026-11-30.** **Bucket: v1.** **Verdict: `defer` — parking-lot vocabulary reference.**
>
> **Source artifact:** `murtazamahboob/restaurant-table-monitor` — **MIT ✓ §3.2 STRICTLY-COMPATIBLE**, ★0 / ⑂0, 55 KB, **Python ✓ ON-STACK**, created 2026-11-25T16:43:28Z and pushed 2026-11-25T18:40:31Z — **in-window by both fields**, `archived=false`, `fork=false`. Parent-verified direct repository GET: `/tmp/le31-daily-2026-11-30/repos/repo_13_murtazamahboob__restaurant-table-monitor.json`; README: `/tmp/le31-daily-2026-11-30/readme/readme_13_murtazamahboob__restaurant-table-monitor.md`; source URL: https://github.com/murtazamahboob/restaurant-table-monitor.
>
> **Topics (verbatim):** `computer-vision, numpy, offline-ai, pos-integration, python, restaurant-table-monitor, restaurant-tech, service-timer, state-machine, table-monitoring`.
>
> **Why this pick:** the source states a **per-table service timer with a two-step escalation** and — more importantly — an **external event that cancels the timer**. Verbatim: *"a POS event `order opened for table N` cancels the timer exactly like a waiter visit (the blueprint's most accurate cancel signal)."* That last clause is the transferable part: it is the LE31-idiomatic direction of control (an explicit event from the operational system overriding an internal timer), and LE31's corpus has no timer at all.
>
> **Why it is net-new:** the parent ran a targeted dedup sweep across all **1,022 feature and spec files**: `service timer` / `service_timer` → **0 files**; `UNATTENDED_TABLE` → **0**; `unattended` → **0**; `EMPTY_CLEAN` / `OCCUPIED_WAITING` / `OCCUPIED_SERVED` → **0**; `clean-tables-now` → **0**; `escalat` → **0 files** containing an escalation ladder for a table wait. The word "timer" appears in the corpus only in unrelated senses (shift timers, idempotency leases, timer ticks). **The nearest neighbour is feature 388** (`Table` has no status column), which owns the *stored state* of a table — **not** a timer that runs against it.
>
> **Boundary with feature 388 (`le31-table-state-machine-first-party`):** 388 owns **one stored source of truth for table status** and the seat-transition guard (`POST /api/tables/{id}/seat` → HTTP 409 on a non-free table). **This pick owns the timer that runs while a table is occupied.** 388 is a *state machine*; this is a *clock with a deadline*. They must not be filed as two table state machines: **LE31 already has `TableStatus` (`free`, `seated`, `ordered`, `billed`, `dirty`) and feature 388 records that only `free → seated` and `seated → free` are wired.** This contract records the **timer-and-escalate ladder and the external cancellation path**, and explicitly does not record a second set of table states.
>
> **Boundary with the KDS family (feature 34 `stockout-prep-board-snapshot`, features 507/548 and the `kitchen_display_screen` cluster, 258 files / 25.1% of the corpus):** the source's KDS-adjacent artefact is a **waiter-phone push** plus a floor-map SVG, **not** a kitchen board. The source's KDS integration is *inbound* (a POS event arriving to cancel a timer), not a ticket board. **Adjacent, not owned.**
>
> **Project constraint:** the workspace contains only `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2), and `le31 Research` (P-HMM-1). The matching Linear sub-issue is attached to **`le31 v1 — Core MVP`** — this is v1-bucket work, so no v2 project was invented.

## Goal

Record the source's **service-timer ladder** as the reference design for any future LE31 "the waiter is not coming back to this table" signal, so that the shape — and its costs — are written down before the shape is built.

Three things this contract makes true:

1. **A seated table carries a deadline, and the deadline escalates.** The timer does not merely expire; it escalates to a second, more urgent state after a further interval. **One timer, two alarms.**
2. **An explicit operational event cancels the timer.** A POS event — *"order opened for table N"* — cancels the wait exactly as a waiter visit does. **The timer is not authoritative over the operational record; it is overruled by it.**
3. **The timer is per table and per context.** The deadline is configurable per table *or* per time of day — it is not a global constant.

**The single sentence this feature exists to make true:** *a wait nobody noticed is still a wait, and the only thing that ends it is something that actually happened.*

No timer, no scheduler, no alert channel, no camera, and no state column are built by this feature.

## Scope

**In scope (defer artifact):**

- Verbatim source evidence and the three-point mechanism summary above.
- The **two-step escalation** (expiry → critical after a further interval) recorded explicitly, because a single alarm and a two-step ladder are different designs.
- The **external cancellation** path, and the direction of control it establishes.
- The dedup result establishing the mechanism is net-new to the corpus.
- The explicit boundary with **feature 388** (stored table state) — stated in both directions — and with the KDS cluster.
- The explicit statement that the source's **sensing** half (camera, people detection, surface classification) is **not** transferred, and why.
- A future-project attachment decision: `le31 v1 — Core MVP`.

## Out of scope

- **No camera, no computer vision, no people detection, no surface classifier, no NumPy pipeline.** The source's sensing half is not LE31's problem and would be a §3.1 stack and scope decision to attempt.
- No timer, no scheduler, no background job, no ticker, no alert channel, no waiter-phone push, no Telegram push.
- **No new table states.** `EMPTY_CLEAN`, `OCCUPIED_WAITING`, `OCCUPIED_SERVED` are **not** proposed for LE31. LE31's `TableStatus` already exists (feature 388) and this contract does not extend it.
- No change to `Visit`, `OrderItem`, `StockEntry`, `Bill`, `Shift` or `MenuItem`.
- No change to feature 388's seat-transition guard (HTTP 409).
- No adoption of the source's replay harness, its 36-test suite, or its metrics.
- **No transfer of the source's numbers.** Its README states plainly: *"The bundled replay is synthetic: people are foot points and surface features are numbers, not pixels."* **Its measured figures describe its own script, not real restaurants, and this contract treats them as non-evidence.**

## Description

### The mechanism, as read on 2026-11-30

The state machine, verbatim from the source README:

> **Per-table state machine** — `EMPTY_CLEAN → OCCUPIED_WAITING → OCCUPIED_SERVED → EMPTY_DIRTY → EMPTY_CLEAN`, plus `ALERT_UNATTENDED`, exactly as specified in the blueprint: seating confirmed after 25 s in the zone (timer starts at first seat, not at confirmation), waiter visit is 3 s in the service zone, leaving needs 45 s with nobody in the zone, cleaning needs a clean surface for 10 s *and* staff present.

The timer, verbatim:

> **5-minute service timer, per table** — configurable per table or time of day (default 300 s). On expiry it raises `UNATTENDED_TABLE` with table number, seat time and wait length, and escalates to critical after a further 2 minutes.

The external cancellation, verbatim:

> **POS integration** — a POS event `"order opened for table N"` cancels the timer exactly like a waiter visit (the blueprint's most accurate cancel signal). Events arrive as plain JSON dicts; no vendor SDK.

And the crowd rule, verbatim:

> **Crowd rule** — occupancy ≥ 80% *and* ≥ 2 (or ≥ 20%) tables empty and dirty raises `CLEAN_TABLES_NOW`, repeated every 5 minutes until resolved.

### What is actually transferable, and what is not

**Transferable — the timer-with-escalation and the external cancellation.** These are pure state-and-clock logic. LE31 can express them exactly, in its own vocabulary, with no camera and no NumPy:

- A deadline that starts on an **explicit event** (the seat, per feature 388's `POST /api/tables/{id}/seat`), not on a detection.
- A **first alarm** at expiry, carrying the table, the seat time and the elapsed wait.
- A **second, more urgent alarm** after a further interval.
- An **external cancellation**: another explicit operational event ends the wait, exactly as a waiter visit would.
- **Per-table and per-time-of-day configuration**, because a lunch rush and a Tuesday evening have different patience.

**Not transferable — the sensing half.** The source determines occupancy by camera, foot-points in polygons, uniform-colour staff votes over 15 frames, and a clutter/spill/trash classifier. **LE31 has no camera, and §3.1 fixes two operational surfaces — a waiter web UI and a cook Telegram bot — with no sensing surface among them.** Adding one would be a §3.1 product decision, not an implementation detail.

**There is a cleaner path the source itself hints at, and it is the LE31-native one:** the timer needs to know *when a table was seated* and *whether anyone has attended it*. **Both facts are already explicit operational events in LE31** — the seat event is feature 388's endpoint, and the "order opened" event is the source's own cancellation signal. **So the timer can be driven entirely by LE31's existing explicit transitions, with no sensing at all** — and that is a stronger fit for the §State invariant than anything the source does.

**Why the escalation is the interesting half.** A single alarm is a notification. A **two-step ladder** is a *priority* — it distinguishes "this table has waited a bit" from "this table has waited and nobody came." That distinction is what makes the signal actionable rather than noisy, and it is exactly the kind of thing that gets lost when a timer is reduced to a boolean. Note also that the source's crowd rule (`CLEAN_TABLES_NOW`, **repeated every 5 minutes until resolved**) is a *persistent* condition, not a one-shot event — a different firing discipline from the table timer, and one LE31 would have to decide about separately.

### What the source does not specify, and this contract therefore does not guess

- **Whether the timer runs continuously or is evaluated on demand.** The source ticks once per second over all tables (`engine.tick(90.0)`), which implies a background loop. LE31 has no scheduler.
- **Whether the timer survives a restart.** A timer whose deadline is wall-clock survives; a timer held in memory does not. The source does not say, and the difference decides whether the feature needs durable state.
- **What "escalate to critical" means operationally** — a louder channel, a different recipient, a different state, or an acknowledgement obligation. **The source says `ALERT_UNATTENDED` escalates "to critical"; it does not say what changes.**
- **Whether the deadline resets.** If the waiter arrives late, does the timer restart? The source's state machine implies a new cycle (`EMPTY_CLEAN` → `OCCUPIED_WAITING`), but the README does not state the reset rule for a timer that fired.
- **Whether an escalation can be acknowledged without cancelling.** The source has no acknowledgement concept at all.

## Data model

**None is created by this feature.** The following is a *reference shape* recorded for a future implementation, and it is deliberately not a schema:

```
ServiceWait
  table_ref        which table is waiting
  seated_at        the instant the seat event happened
  deadline_at      seated_at + the configured interval
  escalated_at     deadline_at + the escalation interval — absent if not escalated
  cancelled_at     when an explicit operational event ended the wait — absent if still running
  cancelled_by     which event ended it (a waiter visit, an order-opened event, …)
  state            one of: running, escalated, cancelled
```

**The three rules, stated once each, as the contract's load-bearing sentences:**

1. *The wait is bounded by **explicit operational events** — it starts on a seat event and ends on an attendance event. **Nothing in LE31 infers occupancy.***
2. *An escalated wait is **not** the same as a running one, and the two must be distinguishable by any reader of the record.*
3. *A cancelled wait **retains** its `seated_at`, its `deadline_at` and, if it reached one, its `escalated_at`. **The record of how long the wait lasted survives the ending of the wait** — cancelling a wait does not erase that it happened.*

**The reference shape is deliberately incomplete**, and the gaps are named rather than guessed: **continuous vs on-demand evaluation** is unspecified; **restart survival** is unspecified; **what escalation changes operationally** is unspecified; **the timer-reset rule** is unspecified; and **acknowledgement** is unspecified (and absent from the source entirely). An implementer must decide all five and record the decisions.

## Implementation

**No implementation is authorised by this feature.** It is a `defer` reference.

If a future feature is separately approved, the plausible touch points would be:

- `backend/app/models.py` — future `ServiceWait` table, **if** the wait is persisted rather than computed;
- `backend/app/services/tables.py` — future call sites where the seat event (feature 388's `POST /api/tables/{id}/seat`) **starts** a wait, and where an attendance/order-opened event **cancels** one;
- `backend/app/services/alerts.py` — future escalation evaluation;
- `backend/app/routers/tables.py` — a future surface showing a table's wait state;
- `backend/app/telegram/` — **only** if the escalation is to reach the owner or the cook, and **only** after §3.4 review of who is allowed to see a diner's table wait;
- tests — a seat event starts a wait; an attendance event cancels it; the cancel records retain the original `seated_at` and `deadline_at`; escalation fires once and only once; a wait does not fire after it is cancelled.

**Ordering constraint.** A future implementation must land **after** feature 388's stored table status exists, and must **not** introduce a parallel table-state representation. **A timer that cannot read the table's stored status will drift from it**, and feature 388 already records what happens when two views of the same fact disagree.

## Telegram interaction

**None.** The cook Telegram bot is not a consumer of this wait in this disposition, and no bot command is added.

**Note recorded explicitly:** the source's escalation targets a **waiter-phone push and a manager Telegram channel** — and it says so verbatim: *"every alert is fanned out to a waiter-phone outbox and a manager Telegram channel as JSON messages; the outbox is the boundary a real sender reads from."* **That outbox boundary is the transferable detail** — a *queue the system writes to* and a *sender that reads from it*, so the alert cannot silently fail. LE31's §State invariant and the "observable evidence" rule both point the same way: an escalation that cannot be observed has not happened.

**If a future implementation routes a table wait to the cook bot, §3.4 review is required first**: a table wait reveals that a table is occupied and unattended — **operational data, not customer data**, but it is close to the line, and the diner is not present to consent to the cook being told they are waiting. **Whether that is acceptable is an unmade decision and is recorded as such rather than assumed.**

## Dependencies

**Existing LE31 features this pick depends on or is adjacent to:**

- **Feature 388** (`le31-table-state-machine-first-party`) — **prerequisite.** Owns the stored table status and the seat-transition guard this timer must read. **A wait that cannot read the stored status will drift from it.**
- **Feature 527** (`le31-floor-map-coverage`) — a table whose area is spelled differently is invisible on the floor map; a table that is *waiting* and invisible is the same class of defect. **Adjacent.**
- **Feature 428** (`le31-avg-dwell-silently-excludes-still-open-visits`) — LE31 already has a dwell aggregate that **drops** open visits. A wait timer is the same underlying fact with a deadline attached; the two must not be built so they disagree. **Adjacent, and load-bearing.**
- **Feature 34** (`stockout-prep-board-snapshot`) and the `kitchen_display_screen` cluster (258 files) — the KDS family. **Adjacent, not owned:** the source's KDS contact is an inbound POS event, not a ticket board.
- **Feature 403** (`role-carrying-bot-chat-table`) — the actor model for a future waiter/owner push. **Adjacent.**
- **Feature 496** (`audit-ready-daily-export-with-financial-reconciliation-identities`) — **adjacent in spirit only:** both are about making a service fact legible to a reader at the end of a service. **Not owned, not overlapping.**

**External dependency:** none. The source artifact is MIT-licensed, but **no code is imported**; nothing is added to LE31's dependency surface.

## Open questions

1. **Does LE31 have any observation of a wait at all, without sensing?** Feature 388 gives a seat event. **Is there an attendance event?** If LE31 has no explicit "waiter attended table N" event, then the cancellation signal does not exist and the timer would fire on tables that were served — **which would make the feature actively harmful.** **This is the blocking question.**
2. **Who is the recipient of an escalation?** The waiter? The owner? The cook? The source fans out to both a waiter phone and a manager channel. **LE31 has exactly one owner and two surfaces, and this feature cannot assume a second recipient exists.**
3. **What is the interval, and who sets it?** 300 s is the source's default, not a fact about restaurants. **A default nobody chose is a default nobody reviewed.** Does the owner set it, does LE31 derive it from service history, or does it come from a rule? Unanswered.
4. **Continuous loop or on-demand evaluation?** LE31 has no scheduler today, and a per-second tick over all tables is a new runtime surface. On-demand evaluation at read time is cheaper but changes what "escalated" means when nobody is looking.
5. **Does the escalation survive a restart, and does the wait?** An in-memory timer resets; a wall-clock deadline does not. This decides whether the feature needs durable state at all.
6. **Is a table wait even a v1 problem for a one-restaurant LE31?** The premise is that a single waiter can neglect a table. **LE31's own §3.1 promises one small restaurant with two surfaces, which is a very small operation** — a table timer may be solving a problem that a five-table restaurant does not have. **This question should be answered before the timer is.**
7. **What is the acknowledgment?** The source has none. An escalation that no one can acknowledge keeps escalating.

## Why this matters

LE31's corpus has **584 feature contracts** and **not one of them is a timer**. There is no "this table has been waiting too long" anywhere in LE31 — no field, no rule, no surface, no contract. Every existing table-related contract is about *state* (is it seated? is it dirty? is the party too big?), and none of them is about **time**.

That is a real gap, and it is a gap of a different kind from the ones the corpus has been filling. Almost every LE31 feature records a **defect**: a missing column, an unenforced constraint, a field that lies. Feature 552's subject is not a defect — it is a **capability that has never been asked for**, which is precisely why the corpus has none.

**The source's contribution is not the camera.** It is the observation that a wait has a **deadline and an escalation**, that a **real event ends it**, and — most valuable — that the source's own authors rated a POS event as *a more accurate cancellation signal than a human visit*. LE31's §State invariant already says operational transitions must be explicit user actions; **this pick applies that rule to a deadline**: a wait ends because something happened, not because a model decided it was over.

**But the honest counter-argument is recorded rather than hidden.** LE31 is one restaurant with two surfaces and one owner. The source's premise — that a seated customer waits too long for a waiter and that dirty tables block seating during rush — is **the author's premise, in the author's README, about an unspecified venue.** Its own numbers come from a synthetic replay the README explicitly flags as synthetic. **No LE31 operator has ever reported an unattended table.** And a table timer in a restaurant with five tables and one waiter may be solving a problem this restaurant does not have.

**A legitimate outcome of this feature is that it is deleted at review.** The vocabulary showed the shape is real and that the corpus gap is real, and that the gap may be a gap in *evidence* rather than in *capability*. That is a better use of the pass than a contract that pretends the need was demonstrated.
