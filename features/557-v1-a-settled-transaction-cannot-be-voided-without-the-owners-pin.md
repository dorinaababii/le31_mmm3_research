# Feature 557 — `v1-a-settled-transaction-cannot-be-voided-without-the-owners-pin`

> **Pick A of Daily Research 2026-12-01.** **Bucket: v1.** **Verdict: `defer` — reference contract, no code authorised.**
>
> **Source artifact:** `hanifp62/pesan-mandiri` — licence **Apache-2.0 ✓ §3.2 strictly-compatible**, ★0 / ⑂0, **Rust**, 2,339 KB, **created 2026-11-30T17:10:09Z and pushed 2026-11-30T17:32:26Z = in-window by both fields**, and the **freshest domain repository of the pass** (created ~13 hours before the window's end). Parent-verified direct repository GET: `/tmp/le31-daily-2026-12-01/gh/repos/hanifp62__pesan-mandiri.json`; README: `/tmp/le31-daily-2026-12-01/gh/readmes/hanifp62__pesan-mandiri.md`; source URL: https://github.com/hanifp62/pesan-mandiri.
>
> **Description (verbatim, from the direct GET):** *"Aplikasi kasir (POS) dan pesan mandiri QR meja dalam 1 biner Rust + SQLite untuk UMKM, kantin, dan warung makan (QRIS/tunai, dapur, monitor TV bersuara)."*
>
> **Why this pick:** the source is the only in-window repository in the pass that proposes a **governance shape rather than a surface**. Every other in-window repo proposes a screen (a KDS, a queue board, a printer, an offline app). This one proposes **who is allowed to do an irreversible thing to money that has already changed hands** — and it states that rule three separate times.
>
> **Topics (verbatim):** `POS`, `QR`, `QRIS`, `kitchen`, `SQLite`, `Rust`, `audit`, `PIN`, `owner`.
>
> **Why it is net-new:** the parent ran a targeted dedup sweep across all **1,180 feature and spec files** (590 contracts + 590 HANDOFFs). `void.{0,40}(pin|authoris|owner)` → 10 files, but **every one is a different primitive** — feature 37 (a *rationale string* on a negative `StockEntry`), feature 450 (a *refund* that has no payment to be capped against), feature 528 (a *reason* on a non-zero shift variance), feature 532 (a bill-money-change *event*), feature 463 (the `pin_hash` column is never verified). `cancel.{0,40}owner.{0,30}(approv|pin|confirm)` → **0 hits**. `two.person|dual control|four.eyes|second approv|co.sign|differential access` → **2 hits**, both unrelated (feature 401, a third-party vocabulary feature; feature 462, staff-name uniqueness). **Nothing in the corpus refuses an action on the grounds that a second, more-authorised person has not approved it.**
>
> **First-party corroboration, proved by EXECUTION** (parent-run probe `/opt/data/le31-daily-2026-12-01-scripts/le31_firstparty_2026_12_01.py`, against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file): the schema census read back **from the created database** is **10 tables** — `app_user, batch, bill, derived_tip, menu_item, order_item, shift, stock_entry, table_, visit` — and **the shipped backend contains exactly one router** (`backend/app/routers/tables.py`, holding `list_tables` and `seat_party`) **and one bot** (`backend/app/bot/cook_bot.py`, with `cmd_start_today`, `on_photo`, `cmd_help`). **There is no void path, no refund path, no payment path and no session in the shipped code at all.** The gate this contract describes has nothing to attach to yet — exactly the situation feature 463 found for `pin_hash`.
>
> **Project constraint:** the workspace contains only `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2), and `le31 Research` (P-HMM-1). The matching Linear sub-issue is attached to **`le31 v1 — Core MVP`** — this is v1-bucket work, so no v2 project was invented.

## Goal

Record the source's **second-authority gate** as the reference design for any future LE31 destructive money operation, so that the *rule* is written down in LE31's own terms before a credential, a session, a void path or a payment path exists.

Three things this contract makes true:

1. **An irreversible operation on settled money is refused by default.** It is not available to the person who performed it. **A void of a settled transaction is a different act from a void of an unsettled one**, and the difference is visible to the staff member making the request.
2. **The authorisation is a second actor, not a second click.** The staff member who asks for the void cannot satisfy the gate alone. **The gate is a person, not a confirmation.**
3. **The reason and the refund method are captured at the same moment as the authorisation.** The three facts are one record, not three optional fields.

**The single sentence this feature exists to make true:** *a settled transaction can only be undone by someone other than the person who took the money.*

No PIN check, no credential, no session, no void endpoint, and no schema change are built by this feature.

## Scope

**In scope (defer artifact):**

- The verbatim source rules (the owner-PIN void gate, the device-revocation gate, the idle self-lock, the audit-integrity command, the 30-day guest-data purge) and the three-point mechanism summary above.
- The dedup result establishing that **a second-authority gate on a money movement** is net-new to the corpus.
- The **explicit boundary with feature 463** (the credential is not verified by anything) and **feature 451** (the actor-resolution seam exists, the credential does not), stated in both directions.
- The requirement that a future gate be satisfied by an **actor distinct from the requester**, and not by a second confirmation from the same actor.
- The requirement that the reason, the refund method and the authorisation be captured together.
- A future-project attachment decision: `le31 v1 — Core MVP`.

## Out of scope

- **No Rust, no SQLite-as-the-LE31-store, no QRIS, no QR self-ordering, no TV queue monitor, no payroll, no attendance calendar, no multi-outlet, no Stripe/Connect.** LE31's stack is Python 3.13 / FastAPI / SQLModel / Postgres (§3.1), and **a stack change requires an explicit charter decision**. Only the *rules* transfer from this source.
- **No authentication, no session, no token, no login route.** Feature **463** owns the credential; feature **451** states in its own words that it *"does not build authentication and does not build a session, a token, or a login"*. **This contract does not build them either.**
- No void, refund, credit-note or payment endpoint. LE31 has none of these today and this contract does not add one.
- **No change to `Bill`, `PaymentMethod`, `Shift` or `StockEntry`**, and no change to the append-only guard (feature 470).
- **No new "second actor" concept in `AppUser`.** The corpus's actor model is feature 451's; this contract must not fork it.
- **No device-management surface** — the source's *"Keluarkan Semua Perangkat"* (revoke all devices) is a **device** concept that LE31 v1 does not have, and §3.2 makes the waiter UI a single-surface system.
- **No idle self-lock on the waiter web UI.** The source's *"kasir otomatis terkunci setelah 15 menit tidak digunakan"* is a POS-terminal session rule; LE31 v1 has no session to lock (§3.2 excludes per-user PIN auth from v1).
- **No guest-data retention policy.** The source's *"Nama panggilan pembeli … otomatis dihapus setelah 30 hari"* concerns a **guest nickname**, a field LE31 does not have and §3.1 explicitly excludes (*"No gender, no name, no phone"*; guest data is counts only). The *principle* is noted; the field is out of scope.
- **No audit hash-chain.** The source's `pesan-mandiri audit verify` is a self-verification command over its own hash chain; the corpus owns that family at feature 49 (tamper-evident hash) and feature 61 (approval ledger). This contract does not rebuild it.

## Description

### The mechanism, as read on 2026-12-01

The source's security posture is stated as one dense table row, and that row is the whole pick. Verbatim:

> *"**Aman dari manipulasi & ramah privasi** | Akses dibedakan per peran (Pemilik, Manajer, Kasir, Dapur), **pembatalan transaksi lunas wajib PIN Pemilik**, riwayat audit tidak bisa dihapus, dan data nama panggilan pembeli terhapus otomatis setelah 30 hari"*
>
> — *"Safe from manipulation and privacy-friendly | Access is separated by role (Owner, Manager, Cashier, Kitchen), **voiding a settled transaction requires the Owner's PIN**, the audit history cannot be deleted, and the guest's nickname data is automatically deleted after 30 days."*

The operational walkthrough states it as a procedure, and **the procedure is the valuable part** — it shows the three facts captured in one step. Verbatim:

> *"**Pembatalan pesanan lunas (void):** buka **Laporan**, pilih pesanan, tekan **Batalkan Pesanan**, tulis alasan, pilih cara pengembalian dana, dan masukkan **PIN Pemilik**."*
>
> — *"**Voiding a paid order:** open **Reports**, select the order, press **Cancel Order**, write a reason, choose the refund method, and enter the **Owner's PIN**."*

And the same rule applied to a second, non-money destructive operation. Verbatim:

> *"**Jika tablet kasir hilang / PIN bocor:** buka **Pengaturan** bagian Keamanan, tekan **Keluarkan Semua Perangkat** (wajib PIN Pemilik), lalu ikuti [`docs/ops/insiden-data.md`](docs/ops/insiden-data.md)."*
>
> — *"**If the cashier tablet is lost / the PIN leaks:** open **Settings** → Security, press **Revoke All Devices** (Owner's PIN required), then follow the incident-data runbook."*

### Why "PIN Pemilik" is load-bearing and "transaksi lunas" is load-bearinger

Read the phrase carefully: it is **not** *"a PIN is required to cancel"*, and it is **not** *"the owner can cancel"*. It is **"voiding a **settled** transaction requires the Owner's PIN."**

**Two qualifiers, and both carry the mechanism:**

- **`transaksi lunas` — a *settled* transaction.** The gate is scoped to money that has already changed hands. An *unsettled* order (a draft, a held order, a table that has not been paid) is presumably cancellable by the cashier alone — **the source does not say so explicitly, but the qualifier's presence implies a distinction**, and LE31 must not invent the other half of it. **What the source states is the settled case; the unsettled case is unstated, not implied.**
- **`PIN Pemilik` — the *owner's* credential, not *a* credential.** Not "a manager PIN", not "a supervisor PIN". **The specific person who owns the restaurant.**

**The transferable primitive is therefore narrow and sharp:** *for one class of irreversible operation — the one where money has already moved — the actor who has the authority to perform it is explicitly not the actor who may authorise its reversal.*

This is **not** a confirmation dialog. A confirmation dialog asks the same person twice. **This asks a different person.** The source's own UI shows why: the void is reached from the **Owner's** admin section (`/staff/laporan` is listed under *"Admin Pemilik/Manajer"*), and the cashier's PIN (`222222`) and the owner's PIN (`111111`) are **different credentials in the same system**. A cashier who holds their own PIN cannot satisfy the owner's gate.

### Why this is not a §3.2 violation, and where it *does* collide with §3.2

**No conflict with the payment non-goal.** §3.2 excludes *"Payment gateway integration (Stripe, SumUp, etc.). We record `method = cash | card` only."* **This gate governs a *void*, not a capture.** LE31 can refuse to void a settled bill without ever integrating a gateway. **A void is a local operation on a row LE31 already owns.**

**No conflict with the role model.** §3.1 requires *"One Telegram bot, role-based via chat_id allowlist"* and `AppUser.role` exists. The gate is a *second* check on top of role, not a replacement for it.

**But it collides with §3.2's *"Per-user PIN auth in v1"* exclusion.** Read that line again: *"Per-user PIN auth in v1 (we'll use a hardcoded `server_id = 1` in the tables router — wire proper auth later)."* **A gate that requires the owner's PIN is per-user PIN auth.** This contract therefore **cannot be implemented inside v1 without a charter decision** — which is the single most important sentence in this document, and the reason the verdict is `defer` rather than `build`.

**That is a real finding, not a technicality.** The corpus already contains the seeds of this contradiction:
- **Feature 463** — `pin_hash` is declared with the comment *"bcrypt-hashed"* and is **read by nothing, hashed by nothing, verified by nothing, and checked by nothing**; `AppUser(pin_hash='')` is **ACCEPTED**, and `AppUser(pin_hash='1234')` — **a plaintext PIN** — is **ACCEPTED**.
- **Feature 32** (`solo-operator-floor-pin`) owns a **config-level** `OWNER_PIN_HASH` — one shared PIN, bcrypt, its own route and cookie session — and explicitly puts *"per-user PIN (per role)"* out of scope.

**So the corpus already has an owner PIN (feature 32) and a per-user PIN column (feature 463), and they are two different mechanisms for the same idea.** A void gate needs the *owner* specifically. Which one it uses — feature 32's shared config PIN, or feature 463's per-user column — **is the decision this contract cannot make**, and it is recorded as an open question rather than guessed.

### What the source does not specify, and this contract therefore does not guess

- **What happens when the owner is not present.** The gate has no stated fallback, no "pending approval" state, no delegated-authority path. **LE31's owner is a single person who is often the person on the floor.** **If the gate has no answer for "the owner is not here", it is not a usable gate.** This is the pick's largest gap.
- **Whether the gate is a *refusal* or a *prompt*.** *"wajib PIN Pemilik"* says the PIN is required. It does not say whether the void is *blocked* or *deferred*. **Blocked-and-refused and deferred-until-authorised are different features with different data models.**
- **Whether the PIN is re-entered for each void or cached for a session.** The source's *"kasir otomatis terkunci setelah 15 menit tidak digunakan"* implies a session with an idle timeout, but the relationship between the cashier's session and the owner's authorisation is **not stated**.
- **Whether the reason is mandatory.** The walkthrough says *"tulis alasan"* (write a reason) as a step in the procedure, and the source's admin section lists *"daftar void/refund"*. **Whether the reason is enforced or merely prompted is unstated.**
- **Whether the refund method can differ from the original tender.** The walkthrough says *"pilih cara pengembalian dana"* (choose the refund method) — **which implies the method is a choice, and therefore that it may differ from the original.** LE31 records `method = cash | card` only (§3.2), so a refund that changes the tender **has no representation in LE31's schema today**.
- **What happens to the ledger when a settled sale is voided.** The source is a POS, not a stock ledger; LE31's §3.3 says every quantity change is a new `StockEntry`. **A void of a settled transaction has a stock consequence in LE31 and none in the source.** Feature 461 owns the *reversal member* of `StockReason` — **a void gate that produces a reversal is downstream of 461, not a substitute for it.**

## Data model

**None is created by this feature.** The following is a *reference shape* recorded for a future implementation, and it is deliberately not a schema:

```
SettlementReversal        — the record of a settled transaction being undone
  bill_ref            which bill is being reversed
  reversal_kind       which class of irreversible act this is
  reason              why — captured at the same moment as the authorisation
  refund_method       how the money goes back — may differ from the original tender
  requested_by        the staff member who asked for the reversal
  authorised_by       a DIFFERENT actor — the one who satisfied the gate
  authorised_at       when that actor satisfied it
  original_tender     the tender that is being reversed

ReversalConstraint       — the gate itself, expressed as a rule
  applies_to          the class of operation the gate governs
  requires_distinct_actor   the requester may not authorise their own request
  requires_credential which credential satisfies it
  timeout_behaviour   what happens when the gate cannot be satisfied
```

**The two rules, stated once each, as the contract's load-bearing sentences:**

1. *The actor who requested the reversal may not be the actor who authorised it.* **A second confirmation from the same actor is not a second authorisation.**
2. *The reason, the refund method and the authorisation are captured in one record.* **A reversal without a reason is not a reversal; it is an erasure.**

**The reference shape is deliberately incomplete**, and the gaps are named rather than guessed: **what happens when the owner is absent** is unspecified (and is the largest gap); **refusal-versus-deferral** is unspecified; **credential lifetime** is unspecified; **whether the reason is mandatory** is unspecified; **whether a refund may change the tender** is unspecified in LE31's schema; and **the stock consequence** is unspecified in the source. An implementer must decide all six and record the decisions.

## Implementation

**No implementation is authorised by this feature.** It is a `defer` reference.

If a future feature is separately approved, the plausible touch points would be:

- `backend/app/models.py` — a future reversal record (**not** a column on `Bill`; a reversal is an event, and §3.3 forbids rewriting the bill);
- `backend/app/services/authorisation.py` — future gate evaluation, reading the actor model feature **451** establishes;
- `backend/app/routers/bills.py` — a future void endpoint (**which does not exist today**);
- `backend/app/bot/cook_bot.py` — a future owner-side approval path, **only** if feature **403**'s chat→role mapping is in place;
- tests — the requester cannot satisfy their own gate; a reversal with no reason is rejected; a reversal records both actors; the ledger consequence matches feature **461**'s reversal member.

**Ordering constraint.** A future implementation must land **after** feature **463** (a credential that is actually verified) **and with** feature **451**'s actor-resolution seam, **and after** feature **461** (a reversal member exists for `StockReason`). **If a void gate lands before the credential is verified, it is a gate that anyone can open** — and a no-op gate is worse than no gate, because it teaches the owner that the system protects them.

**Charter constraint, stated explicitly because it is binding.** §3.2 excludes *"Per-user PIN auth in v1"*. **This feature cannot land in v1 without an explicit charter decision to revisit that exclusion.** That decision belongs to the owner and is not this contract's to make.

## Telegram interaction

**None.** No bot command is added by this contract.

**Note recorded explicitly, because it is a real §3.4 question that this contract does not answer:** a future owner-side approval request sent to Telegram is a message that reaches a chat. §3.1 requires role-based access via chat_id allowlist, and feature **403** owns that mapping — **but feature 403 also says in its own Goal that it is *"a pure capability check"*.** A capability check answers *"may this chat void a bill?"*; it does not answer *"is the person in this chat the owner?"*. **If the gate is enforced from Telegram, the chat's role must be *resolved to an actor*, not merely to a capability** — and that is a stronger requirement than 403 states. **The question is recorded, not answered.**

## Dependencies

**Existing LE31 features this pick depends on or is adjacent to:**

- **Feature 463** (`le31-pin-hash-is-not-verified`) — **prerequisite, and the blocker.** The `pin_hash` column is **read by nothing and verified by nothing**, and a plaintext PIN is accepted. Its own words: *"451 named the seam and left the credential alone — that is exactly where this pick starts."*
- **Feature 451** (`le31-a-visit-may-name-a-cook-as-its-server`) — **prerequisite.** It builds the actor-resolution seam and states verbatim: *"This contract does not build authentication and does not build a session, a token, or a login."*
- **Feature 32** (`solo-operator-floor-pin`) — **the competing credential.** It owns a config-level `OWNER_PIN_HASH` — **one shared owner PIN**, bcrypt, its own route and cookie session — and explicitly puts *"per-user PIN (per role)"* out of scope. **This contract needs the *owner's* credential specifically; 32's shared PIN may satisfy it, and 463's per-user column may not.**
- **Feature 403** (`role-carrying-bot-chat-table`) — **adjacent.** Owns the chat→role mapping; **not** sufficient on its own for an owner-specific gate.
- **Feature 461** (`le31-a-cancelled-sale-leaves-its-minus-one-in-the-ledger-stockreason-has-no-reversal-member`) — **prerequisite for the ledger side.** A void of a settled sale has a stock consequence, and 461 owns the `StockReason` member that carries it.
- **Feature 450** (`le31-a-refund-has-no-payment-to-be-capped-against`) — **adjacent, and distinct.** Its Goal asks that a refund record *"says which bill it came from, which payment it reverses, **who authorised it**, and when"* — **that is a field on a refund record, not a gate that refuses the action.** This pick is the **enforcement point**; 450 is the **record shape**.
- **Feature 528** (`v1-shift-variance-reason`) — **adjacent.** A required reason on a cash variance. The *"tulis alasan"* step of the source's void procedure is the same discipline applied to a different event.
- **Feature 37** (`void-rationale-ledger-field`) — **adjacent.** A rationale on a negative `StockEntry`; the same discipline on the stock side.
- **Feature 470** (`le31-ledger-delete-guard`) — **adjacent.** The append-only guard a reversal must not weaken — **a void adds an entry; it never edits one.**

**External dependency:** none. **Nothing is imported from the source**; Apache-2.0 would permit it, but the source is Rust and LE31 is Python, so only the rules travel.

## Open questions

1. **What happens when the owner is not present?** The source states no fallback, no pending-approval state, and no delegated authority. **LE31's owner is often the person on the floor.** **Blocking**: a gate with no answer for "the owner is elsewhere" will either be bypassed or will deadlock the floor. **A legitimate outcome of this feature is that it is deleted at review.**
2. **Is the gate a refusal or a deferral?** *"wajib PIN Pemilik"* says the PIN is required; it does not say whether the void is blocked outright or held pending authorisation. **Blocking**: a refusal needs a synchronous check; a deferral needs a pending state, a request queue, an approver surface and a clock. **These are different features.**
3. **Which credential satisfies the gate — feature 32's shared `OWNER_PIN_HASH`, or feature 463's per-user `pin_hash`?** The corpus contains both, they are different mechanisms, and **the source's semantics is specifically "the owner"**, which favours a per-user credential but collides with §3.2's *"Per-user PIN auth in v1"* exclusion. **Blocking**: the answer determines whether this is v1 work at all.
4. **Does §3.2's "Per-user PIN auth in v1" exclusion get revisited?** If not, this feature is v2 by exclusion and its project attachment changes. **Unresolved, and it is the one question whose answer changes this contract's routing.**
5. **Can a refund change the tender?** The source says *"pilih cara pengembalian dana"* — a *choice*. LE31 records `method = cash | card` only (§3.2), and there is **no refund entity at all** in the 10-table schema. **A cash sale refunded to card has no representation today.**
6. **What is the ledger consequence of voiding a settled sale, and in which order do the two writes commit?** Feature 461 owns the reversal member; **this contract does not specify the transaction boundary**, and a void that writes the bill and the ledger in two transactions is exactly the failure mode the corpus keeps recording.
7. **Is the reason mandatory or merely prompted?** The walkthrough lists it as a step; enforcement is unstated.
8. **Should the audit chain and the guest-data purge travel with the gate?** The source bundles four controls. The audit chain is the corpus's (features 49, 61); the guest-nickname purge concerns a field LE31 does not have and §3.1 excludes. **Both are deliberately excluded above** — but they are the source's actual *bundle*, and a gate extracted from a bundle is a partial adoption that should be acknowledged as such.

## Why this matters

**The pass's real finding is not the gate. It is that LE31's §3.2 excludes the only thing this gate needs.**

§3.2 says: *"Per-user PIN auth in v1 (we'll use a hardcoded `server_id = 1` in the tables router — wire proper auth later)."* That is a sensible call for a one-restaurant system and this contract does not dispute it. But it means that **any LE31 feature requiring "the owner specifically did this" is not a v1 feature** — and the corpus has been accumulating exactly that requirement for months without noticing, because features that *record* an actor (450: *"who authorised it"*, 528: a reason, 37: a rationale) are all satisfiable by a free-text field, while only a feature that *refuses* an action needs the credential to be real.

**A refusal is the first thing in this family that cannot be satisfied by a text column.** Every prior authority-related feature in the corpus writes down *who* did something. **This one asks that someone else not be able to do it** — and "someone else" requires an identity, and LE31 has no verified identity to offer.

**And the source demonstrates that the pattern is buildable in one binary.** `pesan-mandiri` is a single Rust executable with SQLite, Apache-2.0, and it ships the gate as a first-class rule — *"pembatalan transaksi lunas wajib PIN Pemilik"* — stated in a feature table, a procedure, and a security section. **A restaurant with one owner and one till implemented this because the alternative is a cashier who can quietly reverse a payment.** LE31 is a smaller restaurant than that one. **The rule is not exotic. It is the minimum.**

**The honest counter-argument is recorded in the open questions rather than hidden.** The source is ★0, ⑂0, created ~13 hours before the window closed, and its README is an operator document rather than a field report. **No LE31 owner has asked for a void gate.** LE31 has no void path, no refund path, no payment path and no session. The gate as described has **no fallback when the owner is not present**, which for a single-owner restaurant is the *normal* case — and **a gate that fails in the normal case is not a gate.** The §3.2 conflict is real and unresolved.

**A legitimate outcome of this feature is that it is deleted at review.** It showed that LE31's authority story is entirely textual, that the one feature which would need a real credential collides with an explicit charter non-goal, and that the corpus contains two competing owner-PIN mechanisms. **That is a better use of the pass than a contract that pretends the need was demonstrated.**
