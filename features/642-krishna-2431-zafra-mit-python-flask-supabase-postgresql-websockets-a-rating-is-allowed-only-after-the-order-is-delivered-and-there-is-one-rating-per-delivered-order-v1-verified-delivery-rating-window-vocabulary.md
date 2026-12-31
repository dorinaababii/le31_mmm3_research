# Feature 642 — `krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-a-rating-is-allowed-only-after-the-order-is-delivered-and-there-is-one-rating-per-delivered-order-v1-verified-delivery-rating-window-vocabulary` (defer)

> **Slug:** `krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-a-rating-is-allowed-only-after-the-order-is-delivered-and-there-is-one-rating-per-delivered-order-v1-verified-delivery-rating-window-vocabulary`  ·  **HANDOFF:** `specs/642-krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-a-rating-is-allowed-only-after-the-order-is-delivered-and-there-is-one-rating-per-delivered-order-v1-verified-delivery-rating-window-vocabulary-HANDOFF.md`
>
> **Pick C of Daily Research 2026-12-31.** ⭐ **THIRD-PARTY mechanism, FIRST-PARTY gap.** ⭐ **The mechanism is read verbatim from the in-window README of `krishna-2431/zafra`; ⭐ **the LE31-side gap is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-31 by the parent.**
>
> ⭐ **⚠️ THIS IS A `defer` ARTIFACT — A CODING AGENT MUST NOT IMPLEMENT IT.** ⭐ **This contract authorises NO column, NO route, NO write path, NO migration. ⭐ **Its whole output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
>
> ⭐ **⚠️ THE LICENCE MUST NOT BE ROUNDED UP.** ⭐ **`krishna-2431/zafra` returns NO `license` object — the GitHub API gives `license.spdx_id = None` — ⭐ **so it is NOASSERTION, and per the corpus's own `github-spdx-case-sensitive-license-filter` rule an absent SPDX id is NOT a permissive licence.** ⭐ **Nothing may be taken from it. Only its stated rule may be carried.**
>
> ⭐ **AND THIS PICK IS THE WEAKEST OF THE THREE, DELIBERATELY LABELLED SO.** ⭐ **The rule is real, the corpus gap is real and the measurement is real — but the subject (ratings) has **no home in LE31 v1 at all**, and the corpus's own charter grounds (⭐ **feature 22, sentiment analysis; feature 328, an ML platform's ratings**) show the subject is treated elsewhere. ⭐ **This contract records the rule and the absence, and says plainly that LE31 v1 has no reason to want a rating.**

## Goal

Make **one sentence** true that LE31's storage layer cannot deliver:

> **A rating is a statement about a completed delivery, so it may be given only after the order is delivered, and only once per delivered order. LE31 has no rating, no review, no delivery and no `delivered` — so it has no way to say that a rating is a claim about a *fact that has occurred*.**

Concretely, four outcomes:

1. ⭐ **The rule is stated in the artifact's own words**, so it can be checked against its source: ⭐ **a rating is allowed only after the order reaches `delivered`, and there is one rating per delivered order.**
2. ⭐ **The rule is stated as a RULE ABOUT EVIDENCE, not about stars**: ⭐ **the rating is not a score, it is a statement that the guest received the order — ⭐ **and the "*one per delivered order*" half is a **uniqueness** rule, ⭐ **so this is a rule about *one fact per one delivered order*, which is exactly the shape the corpus already owns for other facts.**
3. ⭐ **The gap is stated with the schema's own words**: ⭐ **LE31's ten tables and seventy columns, and the proof that not one of them is a rating, a review, a delivery, or a `delivered`.**
4. ⭐ **The rabbit hole is NAMED and NOT entered**: ⭐ **the rule's subject is *feedback*, ⭐ **and the corpus already has a v2-AI owner for feedback-shaped work (feature 22, sentiment analysis) — ⭐ **so this contract records the RULE and stops, and does not argue for a rating table.**

## Scope

**In scope (v1, vocabulary — `defer`):**

- ⭐ **A written statement of the verified-delivery rating rule**: ⭐ **a rating may be given only after the order is delivered, and only once per delivered order.**
- ⭐ **The measured LE31-side gap**, with the parent's schema census quoted.
- ⭐ **The explicit boundary with each of the four neighbours** (22, 328, 636, 461) — see *Out of scope*.
- ⭐ **A recorded note that the artifact is a ★1, licence-null, 5,726 KB Flask/Supabase hobby project** — ⭐ **so a future pass does not cite it as a field-tested rule from a production restaurant.**

**Out of scope:**

- ⭐ **Any schema change.** No `Rating` table, no `rating`, no `score`, no `review`, no `delivered_at`, no `delivered` state. ⭐ **None of these exist and this feature does not add them.**
- ⭐ **Whether LE31 should have ratings at all.** ⭐ **It should not, in v1 — and this contract does not argue that it should.** ⭐ **The rule is recorded because the corpus's *vocabulary* should not silently omit a distinction it will meet again.**
- ⭐ **Sentiment analysis of reviews.** ⭐ **That is feature 22** (`sentiment-analysis`, a v2-AI feature) — ⭐ **and feature 328** (`themanoj-025-Dabba`, an ML platform's ratings/sentiment/ETA model, also v2-AI). ⭐ **Both are about *reading* reviews at scale. This contract is about *when a review may exist*, which is the opposite end of the pipeline.**
- ⭐ **"Verified delivered" as a GRANT.** ⭐ **Feature 636 already owns that exact ground for a different subject: `venumadhav-88/twiggy` — *"idempotent rewards only on verified delivered orders"*. ⭐ **636 owns *the verification of a delivery*; this contract owns *the one-rating-per-delivered-order* rule.** ⭐ **⚠️ These two are ADJACENT and a reviewer must be able to check each on its own: ⭐ **636 says a grant fires only on a verified delivery; this contract says a *rating* may only be given on a verified delivery, and only once.** ⭐ **Do not merge them.**
- ⭐ **The ledger side of a delivery.** ⭐ **That is feature 461** (*"a cancelled sale leaves its minus one in the ledger"*) and feature 462's neighbours — ⭐ **what the stock ledger says about a sale. This contract is about a statement made *after* the sale.**
- ⭐ **The order flow, the customer surface, the notification, the ticket, the receipt, the ETA.** ⭐ **LE31 v1 has no customer-facing surface.**
- ⭐ **Any migration, any alembic change, any change to `PROJECT_CHARTER.md`, any new pip dependency, any change to `StockEntry`.**

## Description

### What the source actually says

`krishna-2431/zafra`'s README, read raw by the parent on 2026-12-31 (the saved body is the GitHub API envelope; the parent decoded the base64 `content` field), verbatim:

> *"Complete order lifecycle with `OrderStatusHistory`, order tracking timeline (polling `/api/orders/<id>`), cancellation rules, order history pagination, reorder, and **verified ratings allowed only after delivery (one rating per delivered order)**."*

⭐ **The artifact's own words are precise: *verified ratings allowed only after delivery (one rating per delivered order).* ⭐ **The parenthetical is the half that is not obvious, and it is the half that is a *uniqueness* rule — a second rating on the same delivered order is not a second opinion, it is a second fact about the same order, and the artifact refuses it.**

⭐ **The same artifact also carries, verbatim: *"Customers can cancel only while `placed` or `confirmed`."* ⭐ **That is the source of Pick B, and it is recorded here so the two picks are traceable to the same README and cannot be mistaken for one rule.**

⭐ **The artifact's metadata, re-derived by the parent from the direct `GET /repos/` response on 2026-12-31**: **★1, ⑂0**, **Python**, **`license.spdx_id = None`** (NOASSERTION), **5,726 KB**, created **2026-12-30**, pushed **2026-12-31** — ⭐ **IN-WINDOW BY BOTH FIELDS**.

### What LE31 actually does — proved by execution

The parent's probe enumerated LE31's real schema:

```
  [PASS] C1: no column anywhere contains 'archiv'   — total columns in schema = 70
  [PASS] C1: no column anywhere contains 'hidden'   — total columns in schema = 70
  [PASS] C1: no column anywhere contains 'deleted_at' — total columns in schema = 70
  [PASS] C1: no column anywhere contains 'is_deleted' — total columns in schema = 70
  [PASS] C1: no column anywhere contains 'soft'     — total columns in schema = 70
  [PASS] C1: no column anywhere contains 'suppressed' — total columns in schema = 70
  [PASS] C1: no column anywhere contains 'retired'  — total columns in schema = 70
```

⭐ **And the direct probes of LE31's `models.py` for this pick's subject:**

| Probe | Result |
|---|---|
| `models.py` contains `rating` | **False** |
| `models.py` contains `review` | **False** |
| `models.py` contains `feedback` | **False** |
| `models.py` contains `delivered` | **False** |

⭐ **And the schema census, re-derived from the parent's own table/column parse:**

```
  Table:      ['id', 'label', 'section', 'seats', 'x', 'y']
  AppUser:    ['id', 'name', 'pin_hash', 'role']
  MenuItem:   ['id', 'name', 'category', 'unit_price', 'unit', 'is_prepared', 'photo_url']
  Batch:      ['id', 'menu_item_id', 'qty_start', 'qty_remaining', 'prepared_at', 'expires_at', 'photo_url', 'notes']
  StockEntry: ['id', 'batch_id', 'qty_delta', 'reason', 'ref_order_item_id', 'by_user_id', 'at']
  Visit:      ['id', 'table_id', 'server_id', 'opened_at', 'closed_at', 'party_size', 'adults', 'children']
  OrderItem:  ['id', 'visit_id', 'menu_item_id', 'qty', 'unit_price', 'course', 'status', 'notes', 'fired_at', 'ready_at', 'served_at']
  Bill:       ['id', 'visit_id', 'subtotal_items', 'subtotal_tax', 'total_due', 'total_paid', 'payment_method', 'paid_at', 'closed_by']
  DerivedTip: ['bill_id', 'amount', 'formula_version']
  Shift:      ['id', 'opened_at', 'closed_at', 'opening_float', 'counted_cash', 'variance', 'by_user_id']
```

⭐ **Ten tables, seventy columns. ⭐ **No rating, no review, no delivery, no `delivered`, and — worth noting — ⭐ **`ItemStatus` has `served` but not `delivered`**, ⭐ **because LE31's guest is *served* at their table, not *delivered to*. ⭐ **That is not a gap; it is the difference between a restaurant and a delivery platform, and it is the reason this rule is the weakest of the three picks.**

### The corpus sweep — "not owned" as a re-derived fact

The parent swept **1,305 files** with decisive and loose patterns:

| Pattern | Hits | Reading |
|---|---|---|
| `\brating` | **4** | ⭐ **feature 22 (sentiment analysis, v2-AI), feature 256 (a usability-scale toolkit, v2-AI), feature 328 (an ML platform's ratings, v2-AI), and feature 71 (the `longnick` star-velocity watch)** — ⭐ **NONE of the four owns "a rating may only be given after delivery, one per delivered order"** |
| `(rating\|review\|feedback).{0,90}(only after\|after.{0,20}deliver\|delivered order\|once.{0,20}deliver)` | **0** | — |
| `(one\|single\|exactly one) (rating\|review).{0,60}(per\|for each\|per order)` | **0** | — |
| `\bfeedback\b` | **0** | — |
| `delivered\|delivery` | **134** | ⭐ **almost all are the words *delivery* in other projects' descriptions, or v2-AI material. ⭐ **The pattern for a *rating* gated on delivery returns 0** |

⭐ **The corpus's `delivered` hits are therefore a FALSE LEAD and this is worth stating: the word is common, the *rule* is absent.** ⭐ **Feature 636 is the nearest owner — *"idempotent rewards only on verified delivered orders"* — ⭐ **and it is about a *grant*, not a *rating*.**

### Why this matters — and why this is the weakest pick

⭐ **The rule's value is that a rating is a claim about a FACT, not an opinion about a thing.** ⭐ **A rating given before the food arrives is a rating of an expectation; a rating given after it is a rating of a delivery. ⭐ **The artifact's rule says the difference, and the *"one rating per delivered order"* half says the claim is made *once*, about *one* order — ⭐ **which is the same shape as the corpus's rule for one bill per visit (feature 635) and one tip per bill.**

⭐ **The honest weakness: LE31 v1 has no reason to want a rating.** ⭐ **It is one restaurant, two surfaces (waiter web UI and cook Telegram bot), a table, and a stock ledger. ⭐ **There is no customer account, no delivery, no take-away, no marketplace, and no customer-facing surface at all (⭐ **feature 29 records the "owner no account, live floor link" ground**). ⭐ **A rating is a *reputation* mechanism, and LE31 v1 has no audience for a reputation.**

⭐ **So this contract is filed as `defer` with the weakness stated in its own Scope, and the honest framing is: ⭐ **this is a rule the corpus should *recognise*, not a rule the corpus should *build*.** ⭐ **The failure mode it guards against is a future implementer adding a customer-facing surface and copying the industry-default shape — a rating box on a page, with no rule about when it may be filled in and no uniqueness. ⭐ **Recording the rule now costs one sentence; discovering the gap from a customer complaint costs a support policy.**

## Data model

⭐ **No schema change. This is a `defer` artifact.**

⭐ **For the record, the shape the rule implies — ⭐ **NOT authorised, NOT implemented, NOT to be added by a coding agent:** a rating row that references the order it is about, with a uniqueness constraint on that reference, and a write path that refuses the rating unless the referenced order is in a delivered state. ⭐ **Three things LE31 does not have and would need:** ⭐ **a rating row, a `delivered` state, and an order-level object to hang the rating on (⭐ **feature 641's contract records that the same order-level object is missing**).**

⭐ **The three mechanisms an owner could choose between, recorded for the decision that has not been made:**

| Mechanism | Enforces "only after delivered" | Enforces "one per delivered order" | Cost |
|---|---|---|---|
| **(a) a write-path check** | ✅ (checks the order's state) | ❌ (needs a second check) | one service function |
| **(b) a uniqueness constraint** | ❌ | ✅ | one unique index |
| **(c) both** | ✅ | ✅ | a service function + an index |

⭐ **The corpus's own pattern is (c) — ⭐ **feature 461's *reason-sign coherence* (432) and feature 442's *missing constraint* are both records of the same lesson: ⭐ **a database that refuses the invalid row beats a service that hopes nobody calls it directly.**

## Implementation steps

⭐ **NONE. This is a `defer` artifact and a coding agent must not implement it.**

The deliverable is the contract file itself, plus the HANDOFF, plus the report section that quotes the schema census.

## Telegram interaction if any

⭐ **None.** ⭐ **A rating is given by a guest, and LE31 v1 has no guest-facing surface of any kind — no customer account, no customer web page, and no customer-facing Telegram surface (⭐ **the Telegram surface is the *cook's* bot, and it has two commands**).**

## Dependencies

- ⭐ **None.** ⭐ **No new pip dependency, no alembic migration, no change to `PROJECT_CHARTER.md`, no change to `StockEntry`.**
- ⭐ **Read-only reference to features 22, 29, 328, 461, 635 and 636** — ⭐ **none of them is modified by this contract.**

## Open questions

1. ⭐ **Does LE31 v1 want a customer surface at all?** ⭐ **If not, this rule has no home in v1 and the contract is a note for whoever builds one.** ⭐ **If yes, the rating rule is a small part of a large decision and should not be settled in isolation.**
2. ⭐ **Is "delivered" a state or a fact?** ⭐ **For LE31's own restaurant the guest is *served* at the table, and `ItemStatus` already has `served`. ⭐ **Whether a rating would be gated on `served` (LE31's word) or on a delivery (the artifact's word) is exactly the kind of vocabulary mismatch this corpus exists to catch.**
3. ⭐ **Does the rule survive a *returned* order?** ⭐ **A delivered order that is later refunded or returned — the artifact does not say, and the corpus's refund ground (feature 450) is a different subject.**
4. ⭐ **Who may rate — the guest, the owner on the guest's behalf, or anyone?** ⭐ **The artifact says *"verified ratings"* without saying who verifies. ⭐ **LE31's `AppUser.role` has `server`/`cook`/`manager` and no customer role.**
5. ⭐ **Does the rating belong to the order, the visit, or the dish?** ⭐ **The artifact attaches it to the order. ⭐ **The corpus's own unit of business is the *visit* (feature 454), and a dish-level rating is a different question entirely.**

## Why this matters

⭐ **Because the moment a system accepts a statement, it should be able to say what the statement is about — and the corpus has a rule for every other fact it records and none for this one.**

⭐ **LE31 is careful about its facts. ⭐ **The ledger is append-only. ⭐ **The tip is derived, not stored. ⭐ **The quantity remaining is derived, not stored (feature 374). ⭐ **The bill is derived from its lines (feature 415). ⭐ **Every one of those is a statement that a number must be *earned* from something else, not written by a caller.**

⭐ **A rating, if LE31 ever has one, is the same kind of fact: a claim about a delivery, made once, by someone who was there. ⭐ **And the rule that makes it trustworthy is two lines long.**
