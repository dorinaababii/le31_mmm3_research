# Feature 625 — `ankit-gm/Qr-restaurant-order-system`: a payment that arrives after the session is FLAGGED, not applied — and the session is left exactly as it was

> **Slug:** `ankit-gm-qr-restaurant-order-system-late-online-payments-are-flagged-refund-required-without-closing-the-session-or-creating-a-second-invoice-v1-late-arrival-flag-vocabulary`  ·  **HANDOFF:** `specs/ankit-gm-qr-restaurant-order-system-late-online-payments-are-flagged-refund-required-without-closing-the-session-or-creating-a-second-invoice-v1-late-arrival-flag-vocabulary-HANDOFF.md`
>
> **Pick A of Daily Research 2026-12-26.** **FIRST-PARTY on the LE31 side — the gap is in LE31's own schema and is PROVED BY EXECUTION against the real `backend/app/models.py`.** ⭐ **The cross-section artifact is `ankit-gm/Qr-restaurant-order-system` (★0/⑂0, TypeScript, created 2026-12-23 AND pushed 2026-12-23 = IN-WINDOW BY BOTH FIELDS).**
>
> ⭐ **⚠️ THE LICENCE IS NOT PERMISSIVE AND THIS IS NOT A FOOTNOTE.** ⭐ **The GitHub API returns NO `license` object for this repository — the SPDX id is absent, which is NOASSERTION.** ⭐ **Per the corpus's own `github-spdx-case-sensitive-license-filter` rule, an absent SPDX id is NOT a permissive licence, so this artifact is VOCABULARY ONLY and NO CODE MAY EVER BE TAKEN FROM IT.** ⭐ **The mechanism is read from the README and nothing else.**
>
> ⭐ **THE FINDING, AS READ FROM THE ARTIFACT.** README, *Security & GST Highlights*, verbatim:
>
> > *"**Late online payments:** Captured Razorpay payments arriving after a session is reopened, closed, settled by cash, or failed are flagged `refund_required` **without closing the session or creating a second invoice**."*
>
> ⭐ **THE CORPUS OWNS THE *BOUNDING* OF A REFUND AND THE *MATCHING* OF A PAYMENT. IT OWNS NEITHER THE *TIMING* NOR THE *ORDERING*.** ⭐ **The parent's sweep ran **six independent phrasings** over all **1,280** corpus files and returned **0** for `late payment`, **0** for `refund required`, **0** for `(payment|capture).{0,60}(after|once).{0,30}(closed|settled|reopened|failed)`, **0** for `payment intent`, and **0** for `double-settle`.** ⭐ **The only two hits for `second invoice` are NEIGHBOURS, not owners: feature **584** (*"unique keys on runs, sales and invoices"* — the retry is a no-op) and feature **118** (*"Duplicate invoices caught fuzzily"*).**
>
> **Bucket: v1** (architecture vocabulary). **Gate verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; the LE31-side gap is proved by execution). **Confidence: high** for the mechanism; ⭐ **medium** for the demand — ⭐ **the pain is INFERRED, not observed.**
>
> ⭐ **This slice produces NO code and changes NO behaviour. Its deliverable is this document plus the handoff contract beside it. A coding agent must not implement it — see the HANDOFF.**

## Goal

Make **one sentence** true that LE31's corpus has never written down:

> **When a payment arrives after the thing it describes was already settled, the owner wants to see that the money has landed and be told what to do about it, but struggles because the system has no place for a payment that arrives late — so that the late arrival would land in the only number it has, and silently change a fact that was already closed.**

Concretely, four outcomes:

1. ⭐ **THE LATE-ARRIVAL RULE IS WRITTEN DOWN AS A RULE.** ⭐ **Not as a table, not as a column — as a sentence that says what happens to a fact that arrives after its moment has passed.**
2. ⭐ **THE RESPONSE IS NAMED AS A FLAG, NOT AS AN APPLICATION AND NOT AS A REFUSAL.** ⭐ *"are flagged `refund_required`"* — ⭐ **the late payment is recorded as something a human must deal with; it is not applied to the bill and it is not silently dropped.**
3. ⭐ **THE THING IT DESCRIBES IS LEFT EXACTLY AS IT WAS.** ⭐ *"**without closing the session**"* — ⭐ **a late arrival can move nothing. ⭐ **It cannot close a session that was reopened, cannot re-close one that was closed, cannot undo one that was settled by cash, and cannot resurrect one that failed.**
4. ⭐ **NO SECOND DOCUMENT IS CREATED, AND THAT IS STATED AS A CONSEQUENCE.** ⭐ *"or creating a second invoice"* — ⭐ **the duplicate-suppression is part of the flag, not a separate rule with its own rationale. ⭐ **One payment, one document, forever.**

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, §3.1, *"Explicit state transitions"*):

> - **Operational transitions are explicit user actions.** Do not silently send, serve, close, or reconcile an order.

⭐ **And the charter's §3.1 ledger invariant** — *"every prepared-item quantity change is a new `StockEntry`. Never update or delete ledger events"* — ⭐ **is NOT touched by this slice, and the reason is load-bearing: ⭐ **a late arrival is NOT a movement, so it must not become a ledger row.**

## Scope

**In scope (v1):**

- ⭐ **THE LATE-ARRIVAL RULE, stated in one place:** *a fact that arrives after the moment it describes has passed is flagged for a human; the thing it describes is left unchanged; and no second document is produced for it.*
- ⭐ **THE FOUR TERMINAL STATES NAMED, because the rule is only meaningful against them:** ⭐ **the session was **reopened**, **closed**, **settled by cash**, or **failed**.** ⭐ **Each is a state in which the arriving payment no longer has a slot.**
- ⭐ **THE FLAG'S SHAPE, stated as a rule even though the surface does not exist:** ⭐ **a flag is a *pending obligation on a human*, not a movement, not a correction, and not a second document.**
- ⭐ **AN EXPLICIT BOUNDARY AGAINST THE TWO NEAREST OWNERS**, so a future implementer does not re-file them:
  - ⭐ **Feature 450** (`le31-a-refund-has-no-payment-to-be-capped-against`) owns *"a refund is a bounded, recorded event — a row that points at the payment it reverses, and it is refused if it exceeds that payment."* ⭐ **That is the BOUNDING half. ⭐ **This slice is about the TIMING and the ORDERING, and it must not restate the bound.**
  - ⭐ **Feature 514** (`v2-payment-reconciliation-queue-a-payment-made-in-the-world-is-not-money-until-it-is-matched`) owns *"a payment made in the world is not money until it is matched"* — ⭐ **the MATCHING half. ⭐ **The corpus's own words say the one near-miss is feature 294, *"about confirming a payment with a provider — a provider integration"*.** ⭐ **This slice is about a payment arriving after its session, which is neither.**
- ⭐ **A vocabulary note that says plainly what LE31 does NOT have**, so the next implementer does not assume it: ⭐ **there is no payment record, no payment state, no external transaction reference, and no place for a late arrival to land — ⭐ **proved by execution, see *Description*.**

**Out of scope:**

- ⭐ **Any payment table, payment row, or payment state.** ⭐ **That is feature **450**'s territory and it is already filed as a `build`.** ⭐ **This slice adds no table, no column and no enum.**
- ⭐ **The refund's BOUNDING and its shape.** ⭐ **Feature 450 owns it.** ⭐ **A flag is not a refund row, and this slice must not be read as proposing one.**
- ⭐ **The payment's MATCHING to a bill.** ⭐ **Feature 514 owns it.**
- ⭐ **The bill-close route.** ⭐ **Feature 415 owns it.**
- ⭐ **The tip formula, `total_paid`'s meaning, and the tendered-vs-received split.** ⭐ **Features 391, 420 and 457 own those.**
- ⭐ **Any Razorpay, Stripe, or other provider integration.** ⭐ **§3.2 commits LE31 to a single online server-authoritative VPS with no provider dependency.**
- ⭐ **Any webhook, callback, polling, or outbox.** ⭐ **Feature 412 owns the transactional outbox; feature 400 owns the client-minted idempotency key.**
- ⭐ **The `StockEntry` ledger and every rule about it.** ⭐ **Features 03, 421, 432/461 and 419 own it. ⭐ **A late arrival must never become a `StockEntry`.**
- ⭐ **Any Telegram command, endpoint, router, model, table, column or migration.**
- ⭐ **Alembic, a migration framework, or a new dependency.**
- ⭐ **`PROJECT_CHARTER.md`** — the owner's document.

## Description

⭐ **THE CROSS-SECTION ARTIFACT.** `ankit-gm/Qr-restaurant-order-system` — ⭐ **NO `license` object in the GitHub API response (NOASSERTION) — vocabulary only, no code may ever be taken**, ★**0**/⑂**0**, TypeScript, **219 KB** repo size, `default_branch=main`, `archived=false`, `fork=false`, created **2026-12-23T12:25:00Z** AND pushed **2026-12-23T12:26:42Z** = ⭐ **IN-WINDOW BY BOTH `created_at` AND `pushed_at`**. ⭐ **Its description, verbatim from the GitHub API:** *"Mobile-first restaurant QR table-ordering web app built with Next.js (App Router), TypeScript, Tailwind CSS, Supabase (PostgreSQL, Auth, Realtime, Storage), Razorpay (test mode), and qrcode. Includes GST billing (CGST/SGST), hardened RLS/RPCs, kitchen/waiter/billing/admin consoles, and IST sales reports."*

⭐ **Its README states the mechanism as a single named bullet under *Security & GST Highlights*,** quoted verbatim in *Goal*. ⭐ **The surrounding bullets establish that the artifact is a security-and-billing document, not a product description:** *"RLS on all 10 tables"*, *"Zero `anon` privileges"*, *"Hardened `SECURITY DEFINER` RPCs"*, *"No direct order/session updates"*, *"Invoice numbers ≤ 16 chars"*.

⭐ **THE PARENT'S EXECUTION (2026-12-26).** Against LE31's real schema, built with `SQLModel.metadata.create_all` on a throwaway SQLite file (`/opt/data/le31_parent_execute_2026-12-26.py`, ⭐ **re-runnable, exit code load-bearing**):

```
=== SHIPPED SCHEMA: 10 tables ===
  app_user       ['id','name','pin_hash','role']
  batch          ['id','menu_item_id','qty_start','qty_remaining','prepared_at','expires_at','photo_url','notes']
  bill           ['id','visit_id','subtotal_items','subtotal_tax','total_due','total_paid','payment_method','paid_at','closed_by']
  derived_tip    ['bill_id','amount','formula_version']
  menu_item      ['id','name','category','unit_price','unit','is_prepared','photo_url']
  order_item     ['id','visit_id','menu_item_id','qty','unit_price','course','status','notes','fired_at','ready_at','served_at']
  shift          ['id','opened_at','closed_at','opening_float','counted_cash','variance','by_user_id']
  stock_entry    ['id','batch_id','qty_delta','reason','ref_order_item_id','by_user_id','at']
  table_         ['id','label','section','seats','x','y']
  visit          ['id','table_id','server_id','opened_at','closed_at','party_size','adults','children']

=== ASSERTION SET B: is there an IDENTIFIER-ALLOCATION concept? ===
  columns matching invoice_no|invoice_number|sequence|serial|counter|next_number|doc_number|receipt_no -> []
  bill columns: ['id','visit_id','subtotal_items','subtotal_tax','total_due','total_paid','payment_method','paid_at','closed_by']

=== ASSERTION SET D: is there a PAYMENT-STATE concept? ===
  enums: TableStatus ['free','seated','ordered','billed','dirty'] | ItemStatus ['new','preparing','ready','served','cancelled']
         PaymentMethod ['cash','card'] | UserRole ['server','cook','manager'] | StockReason ['initial','sale','waste','restock','sold_out']
  an enum with a 'paid'/'refund'/'pending' payment state -> NONE

=== ASSERTION SET E: is there a PAYMENT/IDEMPOTENCY concept? ===
  columns matching idempot|payment_intent|provider|gateway|external_id|txn|transaction|webhook -> []

=== ASSERTION SET G: does a LATE-ARRIVING PAYMENT have anywhere to land? ===
  bill records who closed it (closed_by) -> PRESENT
  there is no row that could carry a 'refund required' flag -> NONE

=== ASSERTION SET I: shipped-code census (grep over backend/) ===
  reconcil -> 2 files (README.md, models.py) | invoice -> 0 | sequence -> 0 | payment -> 2 | refund -> 0
  idempot -> 0 | expected -> 0 | difference -> 0 | per_capita -> 0 | allocated -> 0
  shipped backend line count: 483 total
```

⭐ **THE OBSERVATION, IN ORDER OF HOW SHARPLY IT CUTS:**

1. ⭐ **THERE IS NO PAYMENT.** ⭐ **Not a payment table, not a payment state, not a payment reference. ⭐ **`PaymentMethod` is `['cash','card']` — a METHOD, not a state — and `Bill` carries `total_paid` as one number.**
2. ⭐ **THERE IS NOWHERE FOR A LATE ARRIVAL TO LAND.** ⭐ **No `refund` column, no `pending`/`captured` state, no external transaction id, no webhook concept. ⭐ **A late payment in LE31 today would have exactly one home: `Bill.total_paid` — and it would land there SILENTLY, against a bill that was already closed.**
3. ⭐ **THE BILL'S CLOSURE IS ALREADY A RECORDED FACT.** ⭐ **`bill.closed_by` is a non-null FK to `app_user` — ⭐ **the parent's probe proved it by hitting `NOT NULL constraint failed: bill.closed_by` on its first run — and `bill.paid_at` is a non-null default. ⭐ **A bill already carries the moment it was closed and who closed it, so a late arrival would arrive against a fact that is already written down.**
4. ⭐ **THE CORPUS'S OWN LEDGER DISCIPLINE IMPLIES THE ALTERNATIVE.** ⭐ **`StockEntry` is append-only, so a SECOND sale of the same dish is a second row — ⭐ **because the ledger's purpose is to record every movement. ⭐ **The artifact's rule is the opposite discipline applied to a document: one payment, one document, and the second arrival is a FLAG rather than a document.**
5. ⭐ **THE DEFECT IS LATENT, NOT CORRUPTING.** ⭐ **The shipped backend is **483 lines across 9 files**: one router (`tables.py`: `GET /`, `POST /{table_id}/seat`) and one bot (`cook_bot.py`: `start_today`, `help`). ⭐ **There is no payment route, no bill route, no order route — so nothing writes a payment today, and the late-arrival case cannot yet corrupt anything. ⭐ **The defect is real and it is not yet reachable.**

⭐ **THE CORPUS-WIDE OWNERSHIP RE-DERIVATION (parent-run, 2026-12-26, over 1,280 corpus files).**

| phrasing | files | what they are |
|---|---|---|
| `late payment` | ⭐ **0** | — |
| `refund required` / `refund_required` | ⭐ **0** | — |
| `(payment\|capture).{0,60}(after\|once).{0,30}(closed\|settled\|reopened\|failed)` | ⭐ **0** | — |
| `payment intent` / `payment_intent` / `capture attempt` / `payment attempt` | ⭐ **0** | — |
| `double.?settle` / `double.?capture` / `settle twice` / `capture twice` | ⭐ **0** | — |
| `second invoice` / `duplicate invoice` / `another invoice` / `two invoices` | **2** | ⭐ **feature 584** (unique keys ⇒ no second invoice) and ⭐ **feature 118** (fuzzy duplicate detection) — **neighbours, not owners** |
| `arriv\w+ (after\|later)` / `late arrival` | 6 | ⭐ **feature 373** (an offline sale arrives late — a *sync* fact), ⭐ **feature 552** (a waiter arrives late — a *shift* fact), ⭐ **feature 53** (the order arrives late — a *network* fact) — **all three are about something else arriving late, and none is about a PAYMENT arriving after its SESSION** |

⭐ **THE NAME CHECK:** `ankit-gm` → **0 files**; `Qr-restaurant-order-system` → **0 files**; `Razorpay` → **0 files**; `razorpay` → **0 files**. ⭐ **The artifact has never been in the corpus.**

## Data model

⭐ **NO SCHEMA CHANGE. NO COLUMN. NO TABLE. NO MIGRATION. NO ENUM. This slice is a vocabulary reference and nothing else.**

That is deliberate, and it is why the slice is cheap. The corpus's own precedent for this shape is feature 618 (the 2026-12-23 brainstorm), which changed no column either.

⭐ **WHAT THE CONTRACT RECORDS INSTEAD, so that a future implementer does not re-derive it:**

| thing | status today | what a future build would need | who owns that |
|---|---|---|---|
| a **payment record** | ⭐ **DOES NOT EXIST** | a table, or a set of rows on the bill | ⭐ **feature 450 (the refund's bound) — NOT this slice** |
| a **payment state** (`pending`/`captured`/`failed`) | ⭐ **DOES NOT EXIST** | a state vocabulary | ⭐ **nobody — but 450 owns the payment table this would sit on** |
| a **pending human obligation** (a flag) | ⭐ **DOES NOT EXIST** | a flag a human must resolve | ⭐ **nobody — THIS IS THE GAP** |
| an **external transaction reference** | ⭐ **DOES NOT EXIST** | a provider id | ⭐ **nobody** |
| a **terminal state on the bill** (`closed_by`, `paid_at`) | ⭐ **EXISTS** | — | ⭐ **the schema's own; feature 443 owns `closed_by`'s accountability role** |
| a **bill route** | ⭐ **DOES NOT EXIST** | the route that closes a bill | ⭐ **feature 415** |

⭐ **DATA MODEL — WHAT IS NOT CHANGED:**

- ⭐ **`bill` is NOT restructured.** ⭐ **`total_paid`, `payment_method`, `paid_at` and `closed_by` stay exactly as they are.**
- ⭐ **`stock_entry` is NOT restructured.** ⭐ **A late arrival must never become a ledger row.**
- ⭐ **`shift` is NOT restructured.** ⭐ **Feature 613 owns the shift row's deletion and features 536/567/575/578/597 own its other columns.**
- ⭐ **No `audit_logs` change.** ⭐ **Feature 134 owns the auditable memory plane.**

## Implementation steps

⭐ **THERE ARE NO IMPLEMENTATION STEPS. THIS IS A `defer` VOCABULARY CONTRACT, AND THE HANDOFF SAYS SO IN THESE WORDS SO THAT A CODING AGENT CANNOT MISTAKE IT FOR A TICKET.**

For completeness, and only so the future implementer knows the order:

1. ⭐ **READ THE CONTRACT AND STOP.** ⭐ **There is no payment, no payment state, no flag surface and no provider. ⭐ **Nothing can be built on top of a shape with no payment.**
2. ⭐ **IF AND ONLY IF the owner decides LE31 wants a payment record,** the order is: **payment table → payment state → bill-close route → flag surface.** ⭐ **And the flag's shape must be decided in the same breath as feature 450's refund shape, because a flag is not a refund row.**
3. ⭐ **THE TIMING QUESTION MUST BE ANSWERED BEFORE THE SHAPE IS DRAWN.** ⭐ **Feature 450's own Open question 2 asks *"May a refund be issued after the bill is closed?"* and records the answer as *"yes … a closed bill is not a reason to refuse a refund."* ⭐ **This slice says the *late arrival* is a flag, not a refund — and that distinction has to be made explicitly, because the corpus has not made it.**
4. ⭐ **DO NOT ADD A SURFACE.** ⭐ **The waiter's screen and the cook's bot are the only two surfaces the charter names, and this slice adds neither.**
5. ⭐ **DO NOT TAKE ANY CODE FROM THE ARTIFACT.** ⭐ **Its licence is NOASSERTION. ⭐ **The rule is copied as prose; the implementation, if it ever happens, is LE31's own.**

## Telegram interaction

**None.** ⭐ **This is a vocabulary slice: no bot command, no waiter screen change, no owner surface.** ⭐ **A payment cannot be recorded today — ⭐ **the cook bot registers exactly two commands (`help`, `start_today`) — ⭐ **so this slice changes no interface.** ⭐ **If the owner later wants a cook-visible "a payment arrived late" notice, that is a separate slice and it must cite this one.**

## Dependencies

- ⭐ **Feature 450** — the refund's bound and the payment table. ⭐ **HARD dependency for any future build: the late arrival needs a payment to be late against. ⭐ **Read it; do not restate it.**
- ⭐ **Feature 514** — the payment reconciliation queue. ⭐ **The MATCHING neighbour; read it and do not merge the two.**
- ⭐ **Feature 415** — the bill-close route. ⭐ **The moment a bill is closed is the moment a payment can be late against.**
- ⭐ **Feature 443** — `bill.closed_by`'s accountability role. ⭐ **The nearest first-party feature on the bill's closure.**
- ⭐ **Feature 391 / 420 / 457** — the expected-cash derivation, `total_paid`'s meaning, and the tip's unconstrained formula. ⭐ **Read them if a payment table is ever built.**
- ⭐ **Feature 584** — the exactly-once action claim, the unique keys and the stale-order rejection. ⭐ **The nearest corpus feature to *"no second invoice"*; read it and do not duplicate it.**
- ⭐ **Feature 118** — the fuzzy duplicate-invoice detection. ⭐ **A neighbour; read it.**
- ⭐ **Feature 03 / 421 / 432 / 461 / 419** — the `StockEntry` write path, the append-only linter, the reason-sign matrix, the reversal and the sold-out semantics. ⭐ **Read them if a flag surface is ever built; a flag is not a ledger row.**
- ⭐ **Feature 400 / 412** — the client-minted idempotency key and the transactional outbox. ⭐ **Read them if a provider is ever integrated.**
- ⭐ **Charter §3.1** — explicit operational transitions; the append-only `StockEntry` invariant. **Constraint.**
- ⭐ **Charter §3.2** — the fixed stack; a single online server-authoritative VPS. **Constraint on any provider integration.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. ⭐ **Does LE31 want a payment record at all?** ⭐ **Recorded default: THE RULE IS WRITTEN DOWN; THE PAYMENT IS NOT BUILT.** ⭐ **The reason is the charter's silence — §3.1 names the ledger and the transitions and says nothing about payments — ⭐ **and feature 450 already owns the payment table as a `build`, so this slice must not pre-empt it.**
2. ⭐ **Is a late arrival a FLAG or a REFUND ROW?** ⭐ **Recorded default: A FLAG — NOT A REFUND ROW.** ⭐ **The reason is the artifact's own words: the late payment *"is flagged `refund_required` **without closing the session or creating a second invoice**"* — ⭐ **so it is recorded as a pending obligation, and the document it would have been is NOT created.** ⭐ **This is the boundary against feature 450 and it is the single most important sentence in this contract.**
3. ⭐ **Can a late arrival ever be APPLIED, or only flagged?** ⭐ **Recorded default: NEVER APPLIED.** ⭐ **The reason is the artifact's wording — *"without closing the session"* — ⭐ **and it agrees with the charter's §3.1 (*"Do not silently send, serve, close, or reconcile an order"*).**
4. ⭐ **What are the terminal states a payment can arrive after?** ⭐ **Recorded default: THE FOUR NAMED BY THE ARTIFACT — **reopened, closed, settled by cash, failed** — ⭐ **because they are the states in which the arriving payment has no slot, and LE31 has no others to name.**
5. ⭐ **Who resolves the flag?** ⭐ **Recorded default: NOT DECIDED HERE.** ⭐ **The reason is that LE31's role vocabulary is a closed 3-value enum (`server`/`cook`/`manager`) and ⭐ **feature 403 records that `app_user.role` has ZERO read sites — ⭐ **so there is no role that is currently authorised to do anything, let alone to resolve a money flag.** ⭐ **That is an owner-level decision and this contract does not make it.**
6. ⭐ **Should this become a corpus-wide "a late arrival is flagged" policy?** ⭐ **Recorded default: NO — this slice is the payment-late case only.** ⭐ **The reason is the corpus's own convention: each instance of a pattern is filed as its own slice with its own evidence, ⭐ **and the corpus already has a *late-arrival* family (features 373, 53, 552) covering a late SALE and a late ORDER, none of which is a late PAYMENT.**

## Why this matters

⭐ **THE CORPUS HAS AUDITED WHAT THE SYSTEM STORES FOR SIX HUNDRED FEATURES AND HAS BARELY AUDITED WHAT IT REFUSES TO APPLY.** ⭐ **Features 586–614 are almost all of one shape: *"a column can be rewritten in place"*. ⭐ **That is an audit of *mutation*.** ⭐ **This is an audit of the other direction: ⭐ **a fact that arrives late and is therefore NOT applied — ⭐ **which the corpus has never filed, because a refused late arrival looks, from the storage side, like simply not having the fact.**

⭐ **THE COST OF GETTING IT WRONG IS THE FAILURE THAT LOOKS LIKE SUCCESS.** ⭐ **A card payment that lands after the table has paid in cash. ⭐ **Nothing crashes. ⭐ **The bill says the guest paid €48 in cash, the card reader says €48 arrived, and the till is €48 up with no explanation. ⭐ **The number is right and the story is wrong, and the owner's only way to find out is to compare two systems by hand.**

⭐ **AND THIS IS THE FIRST-PARTY CASE THE CORPUS'S OWN INSTRUMENT FINDS.** ⭐ **Feature 374 records the generalisable practice verbatim: ⭐ *"when an external artifact states an invariant you already claim to hold, the first thing to do is check whether your own implementation holds it, and file what you find."* ⭐ **This pass did exactly that, ⭐ **and what it found is that LE31 has no place to put a fact that arrives late — ⭐ **not because that is hard, but because LE31 has no payment for anything to be late against.**

## Evidence

- ⭐ **THE EXECUTION:** `/opt/data/le31_parent_execute_2026-12-26.py`, run against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file. ⭐ **Re-runnable; its exit code is load-bearing.** ⭐ **27 checks, 23 passed, 4 failures — and the 4 failures ARE the findings** (no identifier-allocation concept, no reconciliation/difference concept, no payment state, no external payment reference).
- ⭐ **THE OWNERSHIP SWEEPS:** `/opt/data/le31_parent_sweep_2026-12-26.py` (32 targeted sweeps over 1,296 corpus files) and `/opt/data/le31_parent_sweep2_2026-12-26.py` (the decisive per-candidate adjudication, with every hit's matching line printed for reading).
- ⭐ **THE RAW FETCHES:** `/tmp/le31-daily-2026-12-26/` — ⭐ **324 body records, 0 orphans, 0 phantoms, 0 byte mismatches, 98,759,022 bytes.** ⭐ **The anti-fabrication canary returns 0 token matches over every raw file.**
- ⭐ **THE ARTIFACT:** `ankit-gm/Qr-restaurant-order-system`, direct-GET'd by the parent — ⭐ **detail body `/tmp/le31-daily-2026-12-26/gh/repos/ankit-gm__Qr-restaurant-order-system.json`, README `/tmp/le31-daily-2026-12-26/gh/readmes/ankit-gm__Qr-restaurant-order-system.md` (8,480 B).** ⭐ **NO `license` object (NOASSERTION), ★0/⑂0, TypeScript, created 2026-12-23 AND pushed 2026-12-23.**
- **The corpus reads:** features **450** (the refund's bound), **514** (the payment's matching), **415** (the bill-close route), **443** (`closed_by`'s accountability), **391 / 420 / 457** (the money derivations), **584** (exactly-once action claims), **118** (fuzzy duplicate invoices), **03 / 421 / 432 / 461 / 419** (the ledger), **400 / 412** (idempotency key, outbox), **403** (the unread role), **134** (the auditable memory plane).
- ⭐ **THE PARENT'S OWN OWNERSHIP RE-DERIVATION** on 2026-12-26, over the whole corpus (**1,280 files**): ⭐ *"late payment"* → **0**; ⭐ *"refund required"* → **0**; ⭐ *"payment intent"* → **0**; ⭐ *"double-settle"* → **0**; ⭐ *"second invoice"* → **2, both neighbours**; ⭐ **the name `ankit-gm` → 0 files.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The refusal to mutate an order or session directly** — ⭐ **feature 149** (the authorisation chokepoint), **402** (the guard below the UI), **421** (the ledger linter). ⭐ **This artifact's second security bullet was REJECTED as owned.**
- ⭐ **The invoice-number allocation with a format and a cap** — ⭐ **features 448 and 529**, and features **499**/**500** explicitly excluded *"the source's number-series format"*. ⭐ **This artifact's third security bullet was REJECTED as owned.**
- ⭐ **The refund's bound** — feature **450**.
- ⭐ **The payment's matching** — feature **514**.
- ⭐ **The bill-close route** — feature **415**.
- ⭐ **The exactly-once action claim** — feature **584**.
- ⭐ **The late SALE (a sync fact)** — feature **373**; ⭐ **the late ORDER (a network fact)** — feature **53**; ⭐ **the late WAITER (a shift fact)** — feature **552**.

⭐ **The other two picks of this pass** — ⭐ **feature 626 (the valid-set refusal and the alias)** and ⭐ **feature 627 (the comparison baseline and its source).**
