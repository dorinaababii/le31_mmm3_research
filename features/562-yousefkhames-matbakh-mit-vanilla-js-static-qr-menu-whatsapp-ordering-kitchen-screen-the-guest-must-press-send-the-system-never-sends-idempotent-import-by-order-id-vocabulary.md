# Feature 562 — `yousefkhames/matbakh` the-guest-must-send-+-idempotent-kitchen-import-+-named-ticket-states (defer)

> **NEW observation (2026-12-02).** Documents in-window GitHub Search result `restaurant-pos`: `yousefkhames/matbakh` (**MIT ✓ §3.2 STRICTLY-COMPATIBLE — code-shape adoptable**, **★0 / 0⑂**, **2,467 KB tiny**, JavaScript (vanilla, no build) — **OFF-STACK**, created 2026-11-26T07:13:20Z AND pushed 2026-11-30T16:42:46Z = **IN-WINDOW BY BOTH FIELDS** (~6-day-old repo with an in-window push), default branch `main`, **1 open issue**, live demo at `https://yousefkhames.github.io/matbakh/`, **10 topics**: `arabic` · `github-pages` · `kitchen-display` · `pwa` · `qr-menu` · `restaurant` · `rtl` · `vanilla-js` · `whatsapp-ordering` · `white-label`). Description (verbatim, parent-verified via direct `GET /repos/` 2026-12-02): *"Free white-label QR menu, kitchen screen and WhatsApp ordering for restaurants and cafes. Arabic/English, static, no server."* **Fully reversible** (vocabulary-only artifact).

## Goal

Retain `yousefkhames/matbakh` as the **canonical statement of the human hand-off boundary**, in the project's own language: **the system prepares an order and never sends it; the human sends it; and the import that follows is idempotent so the hand-off is safe to repeat.**

**This is the strongest of the 2026-12-02 picks, and its strength is that it is not a feature at all — it is a rule that LE31 already obeys, arrived at independently by a stranger in a different domain.** No code today.

## Scope

**In scope (defer artifact):**
- A written record: MIT, ★0/0⑂, 2,467 KB, JavaScript off-stack, in-window by both fields, 10 topics, 1 open issue.
- A decision record: verdict is `defer`, with the reason stated precisely — **LE31 has no guest-facing surface in v1, so the rule has nothing to attach to; and the rule is already satisfied by construction.**
- A named vocabulary: **the-guest-must-send / the-system-never-sends / idempotent-import-by-order-id / elapsed-from-import-not-from-order.**
- A cross-section reference with feature 561 (`net1o/FoodFlow-Alibaba-` — the accept/reject-with-audit-reason mechanism, which is the **server-side** counterpart of this pick's **client-side** rule) and with feature 348 (`ninondev/stove` — the ESC/POS kitchen-ticket side).

**Out of scope (defer artifact):**
- Any code change to LE31 today.
- **Any guest-facing surface.** LE31 v1 has a waiter web UI and a cook Telegram bot; it has **no guest surface at all**. Building one is a §3.1 product decision (a third client), **not** something this artifact can authorise.
- **QR table ordering, WhatsApp as a transport, Arabic RTL, white-label theming, static hosting.** These are the source's product. **Only the *rule* transfers.**

## Description

GitHub `yousefkhames/matbakh` — *"Free white-label QR menu, kitchen screen and WhatsApp ordering for restaurants and cafes. Arabic/English, static, no server."*

**⭐ The rule, verbatim from the source's README:**

> *"The guest must press send. Opening a draft is not sending, and the order is not confirmed until the venue replies."*

**And the mechanism that makes the hand-off safe, verbatim:**

> *"The same order id imports only once."*

**And the states, verbatim:**

> *"Tickets move through new → preparing → ready → served, with minutes since import shown from recorded timestamps."*

**And the honesty, verbatim:**

> *"No server: orders do not arrive automatically. Someone must paste each order into the kitchen screen. This is a hand-off aid, not an order-management system."*
> *"Elapsed minutes count from the moment of import, not from when the guest ordered, and use the device clock."*
> *"An order code can be edited by anyone who knows the format; staff should treat orders like any WhatsApp message and check item names."*
> *"The app stores no customer name or phone number. The WhatsApp message goes through the guest's own WhatsApp account."*

**⭐ Why this is the most important artifact of the pass.** LE31's charter, §3.4, says: *"State: operational transitions are explicit user actions. Do not silently send, serve, close, or reconcile an order."* **`matbakh` says, in a restaurant kitchen, in a different language, in a different country, about a different transport: *"The guest must press send. Opening a draft is not sending."*** **The same rule, independently arrived at, by a project with no relationship to LE31.**

**That convergence is the finding.** It says LE31's §3.4 invariant is not an idiosyncratic house style — it is what a careful implementer converges on when the question is forced. **A charter rule confirmed from the outside is worth more than a charter rule asserted from the inside**, and this artifact is the external confirmation.

**The idempotent-import rule is the transferable engineering half.** *"The same order id imports only once"* is the rule that makes a hand-off system safe to retry, and it maps onto LE31's §3.3 ledger discipline exactly: **an idempotency key is how an append-only system distinguishes a retry from a second event.** LE31's `StockEntry` has **no idempotency key today** (recorded in the 2026-10-29 pass), and this artifact is a second, independent statement of the same need — arrived at by someone solving it with a WhatsApp paste and a QR code.

**The privacy posture also converges.** *"The app stores no customer name or phone number"* matches §3.7's *"v1 guest demographics are counts, not identity or contact data."* **Two of LE31's invariants, confirmed from outside, in one artifact.**

## Data model

**None today, and deliberately so.** The mechanism implies a small table: an import record keyed by a stable order id, with an idempotent insert, and a ticket state machine with named states and recorded timestamps.

**The specific LE31 gap this names:** an order identifier that is **stable across a hand-off** and **unique enough to deduplicate on**, and a ticket state machine whose transitions are explicit. LE31 has explicit transitions (§3.4) but **no idempotency key anywhere**, so a retried operation would be a second event rather than a repeat. **That is the concrete thing on file — and it is recorded, not fixed.**

**One caveat worth stating plainly, because it cuts against the artifact:** *"An order code can be edited by anyone who knows the format."* The source's order code is **a human-readable format, not a cryptographic identifier** — so its idempotency key is **trust-based**. LE31 would need a real key, not a code someone can type. **The mechanism transfers; the key's construction must be replaced.**

## Implementation steps

1. Do not implement, and do not add a guest surface, from this artifact.
2. **Before any LE31 surface is built that could act on the restaurant's behalf — an external integration, a delivery platform, a webhook, a guest-facing page — read this artifact.** The rule it states is the rule LE31 must not violate, and it is much cheaper to honour a rule in design than to retrofit it.
3. **If an idempotency key is ever added to LE31's write path, this artifact is one of the named references for it** — alongside the 2026-10-29 pass's `StockEntry.by_user_id` finding and feature 348's append-only discipline.
4. **Do not copy the source's order-code construction.** Use a real key. The source says so itself.

## Telegram interaction

**None today, and this is the point of the pick.** `matbakh` has **no server and no Telegram surface** — the hand-off happens through WhatsApp, which the guest owns. LE31's cook surface is an aiogram Telegram bot (§3.1).

**The cross-section is worth stating explicitly, because it is the one place where this artifact and LE31's actual stack meet.** LE31's cook bot **does** act on the restaurant's behalf: it receives an order and puts it in front of the cook. Under §3.4, that is legitimate — **the order was explicitly created by the waiter**, so the bot is relaying a confirmed event, not originating one. **`matbakh`'s rule marks exactly the line between those two cases**: a bot relaying a confirmed order is fine; a bot that *creates* an order from something a guest merely started is not.

**That is the concrete application of this artifact to LE31's existing surface, and it requires no code — only the rule being known.**

## Dependencies

- **Existing:** LE31's §3.4 explicit-state invariant and §3.3 append-only ledger — this artifact confirms both rather than depending on them.
- **Existing:** LE31's cook Telegram bot (§3.1) — the surface where the rule is already, informally, honoured.
- **Unmade:** whether LE31 ever gains a guest-facing surface or any external integration. **This is the trigger.**
- **Unmade:** whether LE31's write path gains an idempotency key. **The 2026-10-29 pass recorded that `StockEntry` has none**; this artifact is an independent statement of the same gap.

## Open questions

1. **Is "the system never sends" too strong for LE31's own surfaces?** The cook bot *does* push a ticket to the cook — but it relays an order the waiter explicitly created. **The precise rule is therefore not "the system never sends" but "the system never originates an operational event."** **This refinement is worth more than the original phrasing and should be carried forward.**
2. **What makes an order id trustworthy?** The source's is human-typed and editable. LE31's must not be. **Open.**
3. **Does the hand-off rule apply to the waiter too?** §3.4 says *"Do not silently send, serve, close, or reconcile an order."* A waiter who taps "send" is making it explicit. **Does a single tap suffice, or does the rule demand a confirmation step?** The source's own answer — *"Opening a draft is not sending"* — implies that **preparing is not sending**, and that the distinction is between *preparing an action* and *committing to it*. **LE31's surfaces should be checked against that distinction.**
4. **What is the ticket-state vocabulary?** `matbakh` names four states: *new → preparing → ready → served*. LE31's cook surface has its own vocabulary, and **the two lists have never been compared.** Feature 561 (the accept/reject-with-reason mechanism) is the server-side counterpart and should be read alongside this artifact.
5. **Is "elapsed from import" a latency measurement?** The source is honest that it is not: *"Elapsed minutes count from the moment of import, not from when the guest ordered, and use the device clock."* **Any LE31 timer must decide which it is, and say so.**

## Why this matters

Because it is **the cheapest possible insurance against the most expensive class of defect LE31 could ship.**

LE31's hardest-to-detect failure is not a crash. It is an order that the system acts on when a human never meant it to. That defect is invisible in the happy path, invisible in the logs, and **expensive exactly when the restaurant is busiest** — because the whole point of the system is to work when hands are full and attention is short. §3.4 exists to prevent it. **This artifact is the outside confirmation that the rule is real, and it states the rule in a sentence that can be used as an acceptance criterion.**

And the engineering half is small and exact: **idempotent import by order id.** That is how a hand-off system is made safe to repeat, and it is the same primitive LE31's append-only ledger will need the moment any write path can be retried. **The rule is worth having before the guest surface exists, because the cheapest moment to adopt a rule is before the code that could break it.**

**The honest limits, stated plainly:** ★0/⑂0 with 1 open issue, a self-described *"demo / portfolio project"*, vanilla JavaScript with no server, and a transport (WhatsApp) LE31 does not use. **Nothing about the project's quality or adoption is claimed here.** The value is a 2,467 KB artifact whose README states the right rule clearly, admits every limitation of its own approach, and — notably — **tells the reader what not to trust** (*"An order code can be edited by anyone who knows the format"*). **That last quality is the one that earns it the same trust LE31's own no-fabrication rule asks for.**

---
*Feature contract written 2026-12-02 by the LE31 daily-research cron. Source: `yousefkhames/matbakh`, parent-verified 2026-12-02 via direct `GET /repos/`. Report: `/opt/data/le31-daily-research-2026-12-02.md`. Gate verdict: `defer`.*
