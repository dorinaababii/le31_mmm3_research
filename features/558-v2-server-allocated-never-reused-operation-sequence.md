# Feature 558 — `v2-server-allocated-never-reused-operation-sequence`

> **Pick B of Daily Research 2026-12-01.** **Bucket: v2** (architecture reference). **Verdict: `defer` — reference contract, no code authorised.**
>
> **Source artifact:** `taqnix/odoo-restaurant-waiter-kds-flutter-app` — licence **NOASSERTION** (no licence grant → §3.2 reference-only by construction; **nothing may be imported**), ★0 / ⑂0, **Dart / Flutter**, 12,705 KB, **created 2026-11-30T18:41:09Z and pushed 2026-11-30T18:41:18Z = in-window by both fields**, and the **second-freshest domain repository of the pass**. Parent-verified direct repository GET: `/tmp/le31-daily-2026-12-01/gh/repos/taqnix__odoo-restaurant-waiter-kds-flutter-app.json`; README: `/tmp/le31-daily-2026-12-01/gh/readmes/taqnix__odoo-restaurant-waiter-kds-flutter-app.md`; source URL: https://github.com/taqnix/odoo-restaurant-waiter-kds-flutter-app.
>
> **Description (verbatim, from the direct GET):** *"Flutter waiter app and kitchen display (KDS) for Odoo: table-side ordering, courses, split bills, QR payment"*.
>
> **Why this pick:** the source states one rule with unusual precision, and it is the **only** rule in today's pool whose subject is the *allocation of a number* rather than the *content of a record*. Everything else in the window is about what a screen shows.
>
> **Topics (verbatim):** `outbox`, `sync`, `idempotency`, `local_seq`, `KDS`, `waiter`, `Flutter`, `Odoo`.
>
> **Why it is net-new:** the parent ran a targeted dedup sweep across all **1,180 feature and spec files** (590 contracts + 590 HANDOFFs). `last_local_seq` → **0 hits**. `per.device.{0,25}(counter|sequence)|server.allocated|never reused|monotonic.{0,20}sequence` → 2 hits, **both false positives** (feature 429, the `created_at` convention; feature 430, the missing order-item insertion time). `sequence gap|gap.{0,20}sequence|out of order` → 3 hits, all different defects (531, 441, 425). **The corpus contains outboxes, idempotency keys, offline-first references and conflict rules — but no rule about how a sequence number is *allocated*.**
>
> **First-party corroboration, proved by EXECUTION** (parent-run probe `/opt/data/le31-daily-2026-12-01-scripts/le31_firstparty_2026_12_01.py`, against LE31's real schema): the parent swept **every column of all 10 tables** for `seq|counter|no|number|serial` and got exactly two results — `('batch','notes')` and `('order_item','notes')` — **both false positives from the substring `no` inside `notes`**. There is **no sequence-like column, no `device_id`, and no outbox table** anywhere in LE31's schema. The mechanism has nothing to attach to.
>
> **Project constraint:** the workspace contains only `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2), and `le31 Research` (P-HMM-1). `le31 v2 owner-pains` and `le31 v2-AI` **DO NOT EXIST**. Per `le31-feature-pipeline/SKILL.md` line 33, a v2-bucket pick is attached to **`le31 Research`** (where the parent research issue lives), and **this is stated in the report** — no project was invented.

## Goal

Record the source's **sequence-allocation rule** as the reference design for any future LE31 client-generated or device-generated identifier, so that the *rule* is written down in LE31's own terms before LE31 has a second device, an offline client, or an outbox.

Three things this contract makes true:

1. **A sequence is allocated by the server, not by the client.** The client's counter has a **floor set by the server**, so a client that loses its state and starts over cannot reissue numbers it already used.
2. **A number is never reused.** Not after a reinstall, not after a reset, not after a factory wipe. **Reuse is what makes an ordering untrustworthy.**
3. **The sequence and the row it numbers are written in the same transaction.** A number that exists without its row, or a row that exists without its number, is a corrupted log.

**The single sentence this feature exists to make true:** *a client can propose a number, but the server decides whether that number is new.*

No sequence column, no outbox table, no `device_id`, and no sync engine are built by this feature.

## Scope

**In scope (defer artifact):**

- The verbatim source rules (the `local_seq` allocation, the ordering guarantee, the uuid idempotency, the `rejected`/`conflict` taxonomy, the "never optimistic about a payment" rule) and the three-point mechanism summary above.
- The dedup result establishing that **sequence *allocation*** is net-new to the corpus, even though outboxes and idempotency are not.
- The explicit **boundary with feature 518** (the atomic increment and the logical identity — a *different* concern) and **feature 373** (offline-first as vocabulary, not as a mechanism LE31 owns), stated in both directions.
- The explicit statement that the source's **Dart/Flutter + Odoo stack is not adoptable** and that only the *rule* transfers.
- The requirement that a future sequence be **server-allocated** and **never reused**, and that the allocation and the row commit together.
- A future-project attachment decision: `le31 Research` (v2 bucket; no v2 project exists).

## Out of scope

- **No Dart, no Flutter, no Odoo, no Dio, no `SharedPreferences`, no `WebSocket`, no Postgres outbox-pattern port.** LE31's stack is Python 3.13 / FastAPI / SQLModel / aiogram v3 / Postgres (§3.1) and **a stack change requires an explicit charter decision**. **Nothing is importable** (NOASSERTION), and nothing would be imported anyway.
- **No offline client. No outbox. No sync engine. No `device_id` column. No `local_seq` column.**
- **No WebSocket push.** §3.2 lists *"Real-time WebSocket push (waiter UI polls; v2 can add WebSockets)"* as an explicit v1 non-goal, and **this contract is v2**, so it may *discuss* it — but it does not build it.
- **No changes to `StockEntry`, `OrderItem`, `Bill`, `Visit` or `Batch`.**
- **No replacement of LE31's existing idempotency story.** Features **518**, **476**, **242** and **269** own the idempotency shapes; this contract records a *different* subject (the allocation of a number) and does not restate or supersede them.
- **No `uuid` work.** The source uses a uuid for *request* identity and a `local_seq` for *ordering*. LE31's uuid-vs-logical-identity question is feature 518's.
- **No `rejected`/`conflict` error taxonomy.** The source's rejection reasons (`sold_out`, `invalid_option`, `invalid_combo`, `table_not_found`, `not_allowed`) are its own domain vocabulary and are recorded here as evidence, not adopted.
- **No "Settings > Sync issues" surface** — a sync-issue inbox is a client feature, and LE31 has no sync to have issues about.

## Description

### The mechanism, as read on 2026-12-01

The source states the rule in one sentence, in its "Offline rules and conflicts" section. Verbatim:

> *"**Outbox**: every operation has a `local_seq` (immutable, increasing per device, starts at the `last_local_seq` of the login answer, **never reused**, written in the same transaction as the row)"*

And the ordering guarantee that depends on it. Verbatim:

> *"**Order and retries**: operations are sent in `local_seq` order, up to 100 per request. A network failure stops the run and keeps everything pending without counting an attempt; a server error schedules a retry with …"*

And the idempotency property that sits beside it. Verbatim:

> *"The server never applies the same uuid twice, so repeating a request after a lost answer is harmless."*

The schema line that carries it, verbatim from the source's architecture section:

> `outbox (local_seq, uuid, type, payload, status)` — with `status` ∈ (`pending`, `sending`, `applied`, `rejected`, `conflict`).

### Why "starts at the `last_local_seq` of the login answer" is the load-bearing clause

**Read the parenthetical carefully. It contains four properties, and three of them are ordinary:**

1. *"immutable"* — ordinary.
2. *"increasing per device"* — ordinary.
3. *"written in the same transaction as the row"* — ordinary, and a good idea, but many systems do this.
4. *"**starts at the `last_local_seq` of the login answer**"* — **this is the one that is not ordinary.**

A device-local counter starts wherever the device's local storage says. If the device reinstalls, wipes its storage, restores a backup, or is cloned to a second handset, its counter **restarts at 1** — and it will then propose numbers it has already used. The source removes that possibility by having the **server** tell the device where its sequence begins: *"the login answer"* carries the floor, and the device starts there.

**So the transferable primitive is not "use a sequence". It is "the sequence's floor comes from the server".**

**Why that matters more than the sequence itself.** LE31's existing answers to "what identifies this request?" are: a uuid (feature 518's *logical identity*), and an auto-increment `id` on a table. A uuid survives duplication but **carries no order**; an `id` carries order but is **server-assigned, so a client cannot propose one**. The source's `local_seq` is the third thing: **client-proposed, but server-floored.** That combination — *the client may propose; the server decides whether the proposal is new* — is what makes an offline log replayable without a central clock, and **it is absent from the corpus**.

### What is actually transferable, and what is not

**Transfers (three properties):**

- **Server-floored allocation.** The sequence's starting point comes from the server.
- **Never reused.** A number, once issued, is never issued again — across reinstalls, restores and clones.
- **Atomic with the row.** The number and the row it numbers commit together or neither does.

**Does not transfer (everything else):**

- The Dart/Flutter client, the Odoo backend, the `Dio` HTTP client, the websocket event applier, the `last_local_seq` *login-answer transport*, the polling fallback, the reconnect banner.
- **The outbox itself.** §3.2 excludes the offline story and LE31 v1 is single-device and online. **An outbox built for a single online device is a queue with one producer and no consumer.**
- **The `rejected`/`conflict` taxonomy.** LE31's rejection vocabulary is its own (sold-out, invalid transition — features 394, 476).

**The honest framing of this pick:** it is **one sentence of allocation policy**, lifted out of a 12.7 MB Flutter application. The lift is legitimate — the sentence is self-contained and states its own invariant — but the sentence is **not** the feature. **The feature would be LE31's own answer to "how does a client propose a number safely", and LE31 has no client to ask.**

### What the source does not specify, and this contract therefore does not guess

- **How the server issues the floor.** *"the `last_local_seq` of the login answer"* implies the server tracks a per-device high-water mark. **The source does not say where that mark is stored**, whether it is per device or per user, or what happens when a device is decommissioned. **Without a durable high-water mark, "never reused" is not enforceable** — it is a client promise.
- **Whether the floor is a floor or a reservation.** *"starts at the `last_local_seq`"* says the device begins at the server's last value. **It does not say whether the server has already reserved the next block**, and the two readings differ in whether two devices can ever collide.
- **Whether `local_seq` is unique per device or globally unique.** The source says *"increasing per device"* — which reads as **per-device**, not global. **Two devices can therefore both emit `local_seq = 7`.** The source disambiguates with the **uuid** (globally unique) — **so `local_seq` orders and `uuid` identifies, and the two are not interchangeable.** LE31 must not read "never reused" as "globally unique".
- **What a gap in the sequence means.** The source says operations are sent in `local_seq` order. **It does not say what a missing number implies** — a dropped operation, a rejected operation, or a device that started over.
- **How the sequence interacts with the server's own row ids.** Two independent counters (the device's `local_seq` and the server's `id`) exist in the same table. **The source does not say which one a query orders by**, and getting that wrong is how an outbox log becomes non-deterministic.
- **Whether the rule survives a server migration.** *"never reused"* is a property of a store, not of a table. **A sequence that resets when the table is recreated has silently broken the invariant** — and this is the failure mode feature 429 and feature 430 both describe for LE31's own timestamps.

## Data model

**None is created by this feature.** The following is a *reference shape* recorded for a future implementation, and it is deliberately not a schema:

```
DeviceSequenceHighWater      — the server's durable record of the floor
  device_ref            which device (or actor) this floor belongs to
  last_issued_seq       the highest number this device has ever been given
  issued_at             when it was issued
  retired_at            NULL while the device is live

OperationSequence           — the per-device ordering number
  device_ref            which device proposed it
  local_seq             the client's proposed number, server-floored
  op_ref                the row this number names
  allocated_at          when the server accepted it as new
```

**The three rules, stated once each, as the contract's load-bearing sentences:**

1. *The floor comes from the server.* **A client proposes; the server decides whether the proposal is new.**
2. *A number, once issued, is never issued again* — across reinstalls, restores and clones. **"Never reused" means never reused *by that device*, and is made possible only by a durable server-side high-water mark.**
3. *The number and the row it names are written in the same transaction.* **A number without its row, or a row without its number, is a corrupted log.**

**The reference shape is deliberately incomplete**, and the gaps are named rather than guessed: **where the high-water mark lives** is unspecified; **whether the floor is a floor or a block reservation** is unspecified; **the gap semantics** are unspecified; **the relationship to the server's own row id** is unspecified; **whether the invariant survives a restore** is unspecified; and **what the device identity is** is unspecified (a device id, a user id, or a session id are three different answers). An implementer must decide all six and record the decisions.

## Implementation

**No implementation is authorised by this feature.** It is a `defer` reference.

If a future feature is separately approved, the plausible touch points would be:

- `backend/app/models.py` — a future high-water table (**not** a column on `StockEntry`; the floor is per-device, not per-ledger);
- `backend/app/services/sequence.py` — future allocation, returning the next floor at login/session start;
- `backend/app/routers/` — a future endpoint returning the floor;
- `backend/app/models.py` — if and only if a future offline write path exists, a future `local_seq` column **on that path's table**, never on the stock ledger;
- tests — a device that resets its counter cannot reissue a number; two devices may hold the same `local_seq` without colliding (the uuid disambiguates); the number and the row commit together; a restored database does not silently reset the floor.

**Ordering constraint.** A future implementation must land **after** §3.2's *"Real-time WebSocket push"* exclusion is explicitly revisited by the owner, **and with** feature **518**'s logical-identity rule — **because a sequence orders and an identity deduplicates, and a log with only one of the two is either unordered or unbounded.**

**The trap this contract exists to prevent.** A sequence is the kind of thing an implementer adds *casually*, because it looks like a `SERIAL` column. **But a `SERIAL` column is server-assigned and therefore does not solve the problem the rule solves** — the problem is that a *client* needs to propose a number the server will accept as new. **Adding `local_seq` as a `SERIAL` column would produce the vocabulary of this feature with none of its substance**, and would look done.

## Telegram interaction

**None.** The cook Telegram bot is not a consumer of a device sequence, and no bot command is added.

**One adjacent question, recorded rather than answered:** aiogram v3 **does** have a per-chat message identifier, and a Telegram bot *is* a client that proposes updates. **If LE31's bot ever needed to number its own outbound operations — for example to make a retry of a stock write idempotent — the `local_seq` rule would be the shape of the answer, and the bot's `chat_id` would be the device identity.** **But LE31's bot writes to the server directly and synchronously; it has no outbox and no lost answers.** **The question is recorded, not answered.**

## Dependencies

**Existing LE31 features this pick depends on or is adjacent to:**

- **Feature 518** (`le31-an-order-line-quantity-is-a-read-modify-write`) — **adjacent, and the one most easily confused with this pick.** Its Scope says *"This slice is the server half only"* and *"it does not build an offline client, and it must not be read as authorising one"*. **It is about the atomic increment and the logical identity — not about how a number is allocated.**
- **Feature 373** (`offline-first-derive-never-store-integer-money`) — **adjacent.** LE31's canonical offline-first *vocabulary* record, including uuidv7 outbox and idempotent sync. **It is a reference, not a mechanism LE31 owns.**
- **Feature 476** (`le31-the-shipped-waiter-screen-adds-a-dish-to-a-line-the-kitchen-has-already-served`) — **adjacent.** Cites a third-party for the symptom *"last write wins silently loses a quantity"* — **a symptom this contract's ordering property is the structural answer to**, but at a layer that does not exist in LE31.
- **Feature 242** (`shayangolmezerji-menu-events`, append-only event store, idempotent commands, replayable projections) — **adjacent.** The event-store vocabulary a sequence would plug into.
- **Feature 429** (`le31-created-at-convention-violated-by-every-table`) and **Feature 430** (`le31-order-item-has-no-insertion-time`) — **adjacent, and the cautionary pair.** Both are about LE31's *own* ordering fields being unusable; **"never reused" is the property those two features lack, and this contract is the statement of it.**
- **Feature 269** (`D-L-Narayana-stockline`, optimistic locking, idempotent orders) — **adjacent.** The concurrency vocabulary a future outbox would sit beside.
- **Feature 451** (`le31-a-visit-may-name-a-cook-as-its-server`) — **adjacent.** LE31's actor-resolution seam. **The "device identity" of this contract is not the same as an actor**, and the corpus has no device concept at all.
- **Feature 403** (`role-carrying-bot-chat-table`) — **adjacent.** The only "client identity" LE31 has, and it is a chat.

**External dependency:** none. The source is NOASSERTION-licensed and off-stack; **nothing is imported and no dependency is added.**

## Open questions

1. **Where does the server's high-water mark live?** *"never reused"* is only enforceable if the server durably remembers the highest number it ever issued to a device. **The source does not say.** **Blocking**: without it, "never reused" is a client promise, and a device that resets its counter silently breaks the invariant.
2. **Is the floor a floor or a block reservation?** *"starts at the `last_local_seq` of the login answer"* reads as a floor. **The source does not say whether the server reserves a block.** Two devices reading the same floor and both proposing the same numbers is only prevented by the uuid, not by the sequence.
3. **What is a "device" in LE31?** A handset? a browser session? a user? **LE31 v1 has none of these** — §3.2 explicitly defers *"Per-user PIN auth in v1"* and LE31 is a single-surface system. **This is the question that decides whether the mechanism is even nameable today.**
4. **Is `local_seq` per-device or globally unique?** The source's *"increasing per device"* reads as per-device. **Two devices may both emit `7`.** **Any LE31 implementation that treats the sequence as a global identity would be wrong**, and the corpus's feature 518 exists precisely because "the same logical thing sent twice" is the hard case.
5. **What does a gap mean?** A missing number could be a dropped operation, a rejected operation, or a device that started over. **The source does not say, and a sync engine that cannot distinguish them cannot report on them.**
6. **Does the invariant survive a database restore?** A high-water mark that lives in a restored table and resets to its backup value has silently broken *"never reused"*. **This is the same class of defect as feature 429 and 430** and the source does not address it.
7. **Which counter does a query order by?** The source's table carries both a `local_seq` and a server row id. **The source does not say.** Getting this wrong makes the log non-deterministic.
8. **Is §3.2's "Real-time WebSocket push" non-goal revisited, and is that a precondition for ever having an outbox?** **An outbox exists to survive a lost connection. If LE31's clients are always online, there is nothing to survive.** This is the deepest question in the pick and it is a charter question.

## Why this matters

**This pick is a single sentence, and that is exactly why it is worth writing down.**

The corpus has 31 files mentioning a transactional outbox, 88 mentioning idempotency, and a large family on offline-first. **Not one of them says how the number is allocated.** They all assume the number exists. This one says where the number comes from — *"starts at the `last_local_seq` of the login answer"* — and that clause carries the entire safety property, because **a client that allocates its own numbers can reissue them, and a reissued number silently corrupts every ordering the log was supposed to provide.**

**LE31's own corpus already shows what happens when the allocation is missing.** Feature **429** finds that *"the module docstring says all tables have `created_at` and not one table does"*. Feature **430** finds that five identical order lines are *"indistinguishable except by a surrogate key"*. **Both are the same defect this sentence fixes: an ordering field that nobody allocates.** The difference is that 429 and 430 describe the *symptom* — no usable time, no usable order — while this sentence describes the *cure*, in a form that has survived one real implementation.

**And the sentence survives a stack that LE31 does not have.** Dart, Flutter, Odoo, `Dio`, websockets — none of it transfers, and none of it needs to. **A sentence about allocating a number is stack-independent**, which is the same reason LE31's own §3.3 ("every prepared-item quantity change is a new `StockEntry`") survives from a Django codebase to a SQLModel one.

**The honest counter-argument is recorded in the open questions rather than hidden.** The source is ★0, ⑂0, **NOASSERTION**, Dart, Odoo, created ~13 hours before the window closed. **LE31 v1 has no second device, no offline client, no outbox, and no `device_id`** — and §3.2 excludes the realtime push that an outbox would exist to buffer. **The single most important question in this contract — "is the floor a floor or a reservation?" — is one the source does not answer**, and the second — "where does the high-water mark live?" — is the question that determines whether the rule is enforceable at all.

**A legitimate outcome of this feature is that it is deleted at review.** It showed that the corpus has an ordering problem it had never named, that the fix is one sentence, and that the sentence currently has no home in LE31 because LE31 has no client to protect. **That is a better use of the pass than a contract that pretends the need was demonstrated.**
