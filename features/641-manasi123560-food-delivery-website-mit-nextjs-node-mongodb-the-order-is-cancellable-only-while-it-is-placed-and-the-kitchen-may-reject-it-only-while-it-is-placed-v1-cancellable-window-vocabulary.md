# Feature 641 — `manasi123560-food-delivery-website-mit-nextjs-node-mongodb-the-order-is-cancellable-only-while-it-is-placed-and-the-kitchen-may-reject-it-only-while-it-is-placed-v1-cancellable-window-vocabulary` (defer)

> **Slug:** `manasi123560-food-delivery-website-mit-nextjs-node-mongodb-the-order-is-cancellable-only-while-it-is-placed-and-the-kitchen-may-reject-it-only-while-it-is-placed-v1-cancellable-window-vocabulary`  ·  **HANDOFF:** `specs/641-manasi123560-food-delivery-website-mit-nextjs-node-mongodb-the-order-is-cancellable-only-while-it-is-placed-and-the-kitchen-may-reject-it-only-while-it-is-placed-v1-cancellable-window-vocabulary-HANDOFF.md`
>
> **Pick B of Daily Research 2026-12-31.** ⭐ **THIRD-PARTY mechanism, FIRST-PARTY gap.** ⭐ **The mechanism is read verbatim from the in-window README of `manasi123560/food-delivery-website`; ⭐ **the LE31-side gap is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-31 by the parent.**
>
> ⭐ **⚠️ THIS IS A `defer` ARTIFACT — A CODING AGENT MUST NOT IMPLEMENT IT.** ⭐ **This contract authorises NO column, NO route, NO write path, NO migration. ⭐ **Its whole output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
>
> ⭐ **⚠️ THE LICENCE MUST NOT BE ROUNDED UP.** ⭐ **`manasi123560/food-delivery-website` returns NO `license` object — the GitHub API gives `license.spdx_id = None` — ⭐ **so it is NOASSERTION, and per the corpus's own `github-spdx-case-sensitive-license-filter` rule an absent SPDX id is NOT a permissive licence.** ⭐ **Nothing may be taken from it. Only its stated rule may be carried.**
>
> ⭐ **AND THE RULE IS NARROWER THAN THE MECHANISM ON PURPOSE.** ⭐ **The artifact is a whole Next.js/Node/MongoDB delivery platform with orders, menus, delivery-partner dashboards, JWT auth and a dozen endpoints. ⭐ **Only ONE sentence of it is taken — the sentence about the *cancellable window*.** ⭐ **The corpus owns the surrounding ground (feature 379 the transition actor, feature 394 the guarded transition primitive, feature 430 the line's insertion time, feature 502 the shipped screen's line-removal) and none of it owns the window.**

## Goal

Make **one sentence** true that LE31's storage layer cannot deliver:

> **An order may be cancelled by the customer, and rejected by the kitchen, only while it is still `placed`. The moment it leaves that state, the decision is closed — and the rule says *who* may act, not only *when*.**

Concretely, four outcomes:

1. ⭐ **The rule is stated in the artifact's own words**, so it can be checked against its source: ⭐ **cancellation and rejection are bounded by the same window, and the window is a property of the order's state, not of the caller.**
2. ⭐ **The rule is stated as TWO decisions, not one**: ⭐ **the *customer* may cancel, and the *restaurant* may reject — ⭐ **and the corpus records that LE31 has no way to distinguish the two actors on a state change (feature 379).**
3. ⭐ **The gap is stated with the schema's own words**: ⭐ **LE31 has NO order-level status at all.** ⭐ **`ItemStatus` has five members (`new`, `preparing`, `ready`, `served`, `cancelled`) and there is no `Order` table, so there is no thing whose *state* could carry a window.**
4. ⭐ **The rabbit hole is NAMED and NOT entered**: ⭐ **a window is only expressible against an ORDER, and LE31's order is a `Visit` plus a bag of `OrderItem` rows; ⭐ **so the vocabulary of "the order's state" does not exist yet, and this contract records that instead of inventing it.**

## Scope

**In scope (v1, vocabulary — `defer`):**

- ⭐ **A written statement of the cancellable-window rule**: ⭐ **the customer may cancel and the restaurant may reject only while the order is `placed`; after that the decision is closed.**
- ⭐ **The measured LE31-side gap**, with the parent's execution output quoted.
- ⭐ **The explicit boundary with each of the four neighbours** (394, 379, 430, 502) — see *Out of scope*.
- ⭐ **A recorded note that the artifact is a ★0, licence-null, Next.js/MongoDB project whose README also warns that `npm audit` reports security advisories** — ⭐ **so a future pass does not cite it as a field-tested rule.**

**Out of scope:**

- ⭐ **Any schema change.** No `Order` table, no `order_status`, no `cancelled_at`, no `rejected_at`, no `cancelled_by`. ⭐ **None of these exist and this feature does not add them.**
- ⭐ **How a line's status may change.** ⭐ **That is feature 394** (*"guarded state transition primitive"* — *"no DB constraints and `OrderItem.status` has no write site"*) — ⭐ **394 owns the *transition*; this contract owns the *window* and *who may act inside it*.** ⭐ **The two must not be merged: a guarded transition says *this change is legal*; a window says *this change is legal only until that point*.**
- ⭐ **Who performed a status change.** ⭐ **That is feature 379** (*"order item transition actor attribution"* — ⭐ **the charter names an explicit user action and the schema has no actor field**). ⭐ **379 owns the actor; this contract states that the *decision to cancel* and the *decision to reject* are different acts by different people.** ⭐ **The corpus has no way to tell them apart today — and 379 already records that.**
- ⭐ **The line's identity.** ⭐ **That is feature 430** (*"five identical order lines are indistinguishable except by a surrogate key"*).** ⭐ **The line's removal from the shipped screen is feature 502.**
- ⭐ **The stock side of a cancellation.** ⭐ **That is feature 461** (*"a cancelled sale leaves its minus one in the ledger"*) — ⭐ **461 owns what a cancellation does to the ledger; this contract owns *when a cancellation is permitted at all*.** ⭐ **They are adjacent and separate.**
- ⭐ **The order flow itself**, the order-taking path (feature 02), the kitchen-delay surface (feature 09), the receipt, the delivery partner, the driver, the ETA and the notification. ⭐ **LE31 v1 is one restaurant, two surfaces and a table — it has no delivery.**
- ⭐ **Any migration, any alembic change, any change to `PROJECT_CHARTER.md`, any new pip dependency, any change to `StockEntry`.**

## Description

### What the source actually says

`manasi123560/food-delivery-website`'s README, read raw by the parent on 2026-12-31 (the saved body is the GitHub API envelope; the parent decoded the base64 `content` field), verbatim:

> *"**Customers can cancel, and restaurants can reject, only while the order is `placed`.**"*

⭐ **One sentence, and it carries three things the corpus does not have anywhere**: ⭐ **(1) a *state* named `placed`; (2) a *window* bounded by that state; (3) *two different actors* with two different verbs, sharing one window.**

### The metadata, re-derived by the parent

⭐ **From the direct `GET /repos/` response on 2026-12-31** (⭐ **never from a search-result number**): **★0, ⑂0**, **JavaScript**, **`license.spdx_id = None`** (NOASSERTION), **363 KB**, created **2026-12-31**, pushed **2026-12-31** — ⭐ **IN-WINDOW BY BOTH FIELDS**. Description: *"Full-stack food delivery platform built with Next.js, Node.js, and MongoDB, featuring restaurant management, online food ordering, and delivery partner dashboards."* ⭐ **The same README also carries, verbatim: *"Never seed a live database: these passwords are public."* ⭐ **That line is recorded here because it is the artifact's own hygiene rule and it is a reminder that this is a teaching/demo repository, not a production deployment.**

### What LE31 actually does — proved by execution

The parent's probe built LE31's **real** schema on SQLite and enumerated it:

```
  [PASS] C1: no column anywhere contains 'archiv'   — total columns in schema = 70
  ... (and the same for 'hidden', 'deleted_at', 'is_deleted', 'soft', 'suppressed', 'retired')
```

⭐ **And the decisive facts, re-derived from LE31's real `models.py`:**

- ⭐ **There is NO `Order` table.** ⭐ **The ten tables are `Table`, `AppUser`, `MenuItem`, `Batch`, `StockEntry`, `Visit`, `OrderItem`, `Bill`, `DerivedTip`, `Shift`.** ⭐ **The nearest thing to an order is a `Visit` plus a bag of `OrderItem` rows.**
- ⭐ **`ItemStatus` has exactly five members**: `new`, `preparing`, `ready`, `served`, `cancelled`. ⭐ **There is no `placed`, no `confirmed`, no `rejected`, no `delivered`.** ⭐ **`ItemStatus` is a status of a *LINE*, not of an order — and `OrderItem.status` has no write site (feature 394's own finding).**
- ⭐ **`models.py` contains `reject` → False, and `cancel` → True (as the `cancelled` enum member).** ⭐ **The vocabulary of *rejecting* an order does not exist in LE31 at all.**
- ⭐ **`models.py` contains `transition` → False.**

### The corpus sweep — "not owned" as a re-derived fact

The parent swept **1,305 files** with decisive and loose patterns:

| Pattern | Hits | Reading |
|---|---|---|
| `(cancel\|rejection\|reject).{0,80}placed` | **1** | ⭐ **the single hit is `specs/le31-a-table-s-floor-map-position-...-HANDOFF.md` — *"after the table is placed"*, a different meaning of the word** |
| `(customer\|guest).{0,80}cannot cancel\|no longer.{0,40}cancel\|cannot be cancelled once` | **0** | — |
| `cancel.{0,60}(only while\|only from\|only if\|may only).{0,60}(placed\|new\|pending\|confirmed\|accepted)` | **0** | — |
| `reject.{0,60}(only while\|only from\|only if).{0,60}(placed\|pending\|confirmed)` | **0** | — |
| `(customer\|guest).{0,80}cancel.{0,120}(restaurant\|kitchen\|chef).{0,80}reject` | **0** | ⭐ **the corpus has never written down that these are TWO acts with a SHARED window** |
| `(cancel\|reject).{0,100}(window\|only (while\|from\|if\|before\|after)\|may only\|until)` | **7** | ⭐ **six are unrelated (a portion-transfer window, a verifier role, a table's floor position) and one is a table's *name* being rewritten** |
| `(customer\|guest\|waiter\|kitchen\|chef).{0,90}(may\|can\|allowed to).{0,60}cancel` | **2** | features 502 and 537 — ⭐ **both are about the *waiter screen* removing or swapping a LINE, not about cancelling an order** |
| `order status\|status.{0,30}of the order\|order_?state` | **12** | ⭐ **ten are other projects' vocabulary and two are feature 379 (the *line's* status) and feature 296 (a phone-order agent's state machine)** |

### The nearest owners, stated in both directions

⭐ **Feature 394** owns the *guarded transition*: ⭐ **its own title records the gap — *"no DB constraints and `OrderItem.status` has no write site"*.** ⭐ **It says a change from one state to another must be legal and checked. ⭐ **It does not say the change is legal *only until a point*, and it does not say *who* may make it.**

⭐ **Feature 379** owns the *actor*: ⭐ **its own title records the gap — *"the charter names an explicit user action and the schema has no actor field"*.** ⭐ **It says the actor must be recorded. ⭐ **It does not distinguish a customer cancelling from a kitchen rejecting — because to LE31 those are the same act.**

⭐ **Feature 461** owns what a cancellation does to the *ledger*. ⭐ **Feature 430** owns the line's identity. ⭐ **Feature 502** owns the shipped screen's line removal. ⭐ **None of the four mentions a window, and none distinguishes the two actors.**

### Why this matters

⭐ **Because "cancel" is not one decision. It is two, made by two people, about the same object, and they stop being possible at the same moment for the same reason — the kitchen has started cooking.**

⭐ **A single boolean or a single `cancelled` flag cannot express that. ⭐ **Either the customer can cancel forever (the kitchen cooks a dish nobody will eat and the ledger records a sale that never happened), or the customer can never cancel (a guest who ordered the wrong thing has no way out, and the owner takes the complaint).**

⭐ **And the rule the corpus *does* have — the guarded transition (394) — does not catch either failure.** ⭐ **A guarded transition refuses an *illegal* change. ⭐ **Cancelling a `served` line may well be a legal transition, and the ledger must then reverse it (461). ⭐ **The window is a different question from the transition's legality, and it is the question a guest actually asks.**

⭐ **The cost of the gap today is ZERO — there is no order flow. ⭐ **The shipped backend is 190 lines of models, one router (`tables.py`, 71 lines) and a two-command bot (`cook_bot.py`). ⭐ **But the vocabulary cost is not zero, because the vocabulary is what a later implementer reaches for when they finally write the order path — ⭐ **and if the corpus has not written down *who may cancel and until when*, the implementer will invent a flag and call it done.**

## Data model

⭐ **No schema change. This is a `defer` artifact.**

⭐ **For the record, the shape the rule implies — ⭐ **NOT authorised, NOT implemented, NOT to be added by a coding agent:** an order-level state machine whose states include a `placed` state, with cancellation and rejection accepted only *from* that state, and with the acting party recorded on each of them. ⭐ **LE31 has no order-level object, so this shape presupposes the `Visit`-as-order question (⭐ **feature 454 owns *"a visit may be closed with order lines and no bill"* — the visit IS the order-ish thing, and that is the corpus's own recorded view**).**

⭐ **The two decisions an owner must make, recorded rather than made:**

| Decision | The options | The corpus's near neighbour |
|---|---|---|
| **Which object carries the state?** | `Visit` (the corpus's implicit order) / a new `Order` table | feature 454 (visit with lines and no bill) |
| **Is the window one state or a timestamp?** | a `placed` state with a bounded transition set / a `placed_at` timestamp with a comparison | feature 394 (guarded transition), feature 544 (the span of a shift) |

⭐ **Note that the window can be expressed EITHER way and the corpus owns neither.** ⭐ **The artifact expresses it as a state name; the timestamp form is the one the corpus's other windows use (feature 617's portion-transfer window).**

## Implementation steps

⭐ **NONE. This is a `defer` artifact and a coding agent must not implement it.**

The deliverable is the contract file itself, plus the HANDOFF, plus the report section that quotes the schema census.

## Telegram interaction if any

⭐ **None, and this is a deliberate exclusion worth stating.** ⭐ **The rule's home is a state machine, and LE31's Telegram surface is the *cook's* bot — ⭐ **which today has two commands (`start_today`, `help`).** ⭐ **A cancel command is not in scope, and a customer-facing cancel surface is not in scope either: ⭐ **LE31 v1 has no customer surface at all** (⭐ **feature 29 records the "owner no account, live floor link" ground**).**

## Dependencies

- ⭐ **None.** ⭐ **No new pip dependency, no alembic migration, no change to `PROJECT_CHARTER.md`, no change to `StockEntry`.**
- ⭐ **Read-only reference to features 379, 394, 430, 454, 461, 502** — ⭐ **none of them is modified by this contract.**

## Open questions

1. ⭐ **Is the order a `Visit`, or does LE31 need an `Order`?** ⭐ **Feature 454 already records that a visit can be closed with order lines and no bill — ⭐ **so the corpus has been circling this question. ⭐ **This contract does not answer it.**
2. ⭐ **Is the cancelling party's identity recorded, and where?** ⭐ **Feature 379 owns the actor field's absence. ⭐ **A customer and a waiter are not the same kind of actor, and the corpus's `AppUser` has a `role` of `server`/`cook`/`manager` — ⭐ **there is no role for a customer.**
3. ⭐ **Does the window close on the *kitchen accepting* or on the *clock*?** ⭐ **The artifact uses a state. ⭐ **A restaurant that takes orders and does not confirm them has a different window from one that confirms immediately.**
4. ⭐ **What happens to the ledger when a cancellation is refused?** ⭐ **Feature 461 owns the reversal for an *accepted* cancellation. ⭐ **The refused case leaves the ledger untouched — but that is not the same as the ledger being *correct*, and the corpus has no test for it.**
5. ⭐ **Is `rejected` a state or an event?** ⭐ **The artifact's sentence implies the order *is* `placed` and the restaurant *rejects* it — ⭐ **so rejection may be a transition to a rejected state, or an event that leaves the order cancelled. ⭐ **The artifact does not say, and this contract does not decide.**

## Why this matters

⭐ **Because the guest's first question after ordering is *"can I still change this?"*, and the answer today is a fact about the implementation rather than a fact about the restaurant.**

⭐ **Every restaurant has this rule and every restaurant states it differently. ⭐ **The rule is not complicated; the vocabulary for it does not exist in LE31, and ⭐ **the moment an implementer writes the order path without it, the behaviour is chosen by accident — and it will be wrong for one of the two actors.**

⭐ **And this is the cheapest artefact in the corpus for the size of the hole: one sentence, written while there is still no order to cancel, instead of a customer-support policy invented under pressure.**
