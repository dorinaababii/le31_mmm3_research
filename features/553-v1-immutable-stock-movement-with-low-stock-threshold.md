# Feature 553 — `v1-immutable-stock-movement-with-low-stock-threshold`

> **Pick C of Daily Research 2026-11-30.** **Bucket: v1.** **Verdict: `defer` — parking-lot vocabulary reference.**
>
> **Source artifact:** `barubdg/inventory-alert-api` — licence **NOASSERTION** (not a real licence → §3.2 vocabulary-only, code not adoptable), ★0 / ⑂0, 30 KB, **Java 21 / Spring Boot — OFF-STACK**, created 2026-11-30T05:38:49Z and pushed 2026-11-30T05:42:30Z — **in-window by both fields**, and the **freshest repository of the pass** (created ~19 hours before the window's end). Parent-verified direct repository GET: `/tmp/le31-daily-2026-11-30/repos/repo_14_barubdg__inventory-alert-api.json`; README: `/tmp/le31-daily-2026-11-30/readme/readme_14_barubdg__inventory-alert-api.md`; source URL: https://github.com/barubdg/inventory-alert-api.
>
> **Topics (verbatim):** `backend, hibernate, inventory-management, java, java21, junit5, maven, mockito, postgresql, rest-api, spring-boot, spring-data-jpa`.
>
> **Why this pick:** the source states its business rules as an explicit, unusually well-formed list — and four of them are **exactly** the rules LE31's append-only `StockEntry` ledger already embodies, stated in a form LE31 has not written down. The source README's "Business Rules" section, verbatim:
>
> > - Products require an existing category and a unique SKU.
> > - Product prices and minimum stock levels cannot be negative.
> > - Only active products can receive inventory movements.
> > - Movement quantities must be positive.
> > - Outbound quantities cannot exceed the available stock.
> > - Every successful stock movement and its corresponding inventory update are committed atomically.
> > - Inventory movement records are historical records and cannot be updated or deleted through the API.
>
> and, verbatim from "Features":
>
> > - Low-stock detection (`currentStock <= minimumStockLevel`).
> > - Transactional stock operations with pessimistic row-level locking and optimistic locking using `@Version`.
>
> **Why it is net-new:** the parent ran a targeted dedup sweep across all **1,022 feature and spec files**: `minimumStockLevel` / `minimum stock level` → **0 files**; `minimumStock` → **0**; `par level` / `par_level` → **0**; `low.stock` → 11 files, **none of which is a threshold rule** (they are expiry-first inventory, ingredient low-stock, waste logging, and unrelated matches); `currentStock` → **0**; `reorder list` / `reorder_list` → **0**; `stock take` → **0**. **The corpus has ingredient low-stock and expiry (features 372, and the `ingredient_low_stock` cluster of 28 files), but no *threshold comparison on the derived current stock*.** The novelty is specifically **a per-item minimum level compared against a derived quantity**, which is the thin area the corpus census identified.
>
> **Boundary with feature 374 (`derive-batch-qty-remaining`):** 374 records that `Batch.qty_remaining` is *stored* where the charter says it must be *derived*, and 374 is a **defect** feature about LE31's own schema. **This pick is about the *threshold*, not the *storage*.** A future implementation must compare the **derived** current stock against the minimum level — **it must not introduce a stored `currentStock` column**, because that would create exactly the conflict 374 exists to prevent (a stored number that duplicates a derivable fact and drifts from it).
>
> **Boundary with feature 373 (`offline-first-derive-never-store-integer-money`):** 373 is the canonical LE31 statement that stock is **derived, never stored**. **This pick must be read with 373, not against it** — the source's rule *"Inventory movement records are historical records and cannot be updated or deleted through the API"* is the same invariant as LE31's *"Never update or delete ledger events"*, and the source's `currentStock` is a **read**, which is where it and 373 agree.
>
> **Boundary with the `ingredient_low_stock` cluster (28 files):** that cluster covers *which ingredient* is low and *what to do about it* in a recipe context. **This pick covers the *rule* that decides "low"** — a per-item minimum compared against the derived quantity. Adjacent, not owned.
>
> **Project constraint:** the workspace contains only `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2), and `le31 Research` (P-HMM-1). The matching Linear sub-issue is attached to **`le31 v1 — Core MVP`** — this is v1-bucket work, so no v2 project was invented.

## Goal

Record the source's **movement-immutability and low-stock-threshold rules** as the reference design for any future LE31 "what is running out" surface, so that the *rule* is written down in LE31's own terms before any threshold column, comparison, or reorder surface is built.

Three things this contract makes true:

1. **Movement records are historical.** They are written once and are never updated or deleted through the application's own API. **This is LE31's §3.3 invariant restated in the source's terms — recorded as external corroboration.**
2. **A movement and the quantity it changes are one atomic fact.** The movement record and the change to the current quantity commit together or not at all. **A movement that is visible without its effect, or an effect without its movement, is a corrupted ledger.**
3. **"Low" is a comparison against a derived quantity, not a stored flag.** A per-item minimum level is compared with the current stock **as derived from the movement history**. **No stored `currentStock` column is created to hold the answer.**

**The single sentence this feature exists to make true:** *the threshold is a rule over the ledger, never a second copy of the ledger's answer.*

No threshold column, no comparison, no reorder list, no alert, no endpoint, and no schema change are built by this feature.

## Scope

**In scope (defer artifact):**

- The verbatim source rules (the seven "Business Rules" plus the low-stock and locking lines) and the three-point mechanism summary above.
- The dedup result establishing the **threshold comparison on derived stock** is net-new to the corpus.
- The explicit **boundary with feature 374** (stored-vs-derived) and **feature 373** (derive-never-store), stated in both directions.
- The explicit statement that the source's **Java/Spring Boot stack is not adoptable** and that only the *rules* transfer.
- The requirement that a future threshold comparison operate on the **derived** quantity.
- A future-project attachment decision: `le31 v1 — Core MVP`.

## Out of scope

- **No Java, no Spring Boot, no Hibernate, no JPA, no Maven, no Lombok.** LE31's stack is Python 3.13 / FastAPI / SQLModel / Postgres and **a stack change requires an explicit charter decision** (§3.1). **No code from this source is adoptable**; only its rules are.
- No `currentStock` column, no `minimumStockLevel` column, no stored low-stock boolean, no cached stock count.
- No reorder list, no purchase order, no supplier concept, no stock-take workflow, no "who do I order from" surface.
- No change to `StockEntry`, `Batch`, `MenuItem` or `Recipe`, and no change to the append-only guard (feature 470).
- No SKU scheme, no category tree, no product CRUD, no activation/deactivation — those are the source's *catalogue* concerns, not LE31's.
- No optimistic-lock version column, no pessimistic row-lock strategy, no locking implementation. **LE31's concurrency model for stock deduction is a separate question and is not settled by this pick.**
- No adoption of the source's PostgreSQL schema scripts or its `ddl-auto: validate` posture.

## Description

### The mechanism, as read on 2026-11-30

The source's rules are stated as a flat list of imperatives, and that form is itself part of the value — **each rule is checkable and none of them depends on the framework.** Verbatim from the README's "Business Rules" section:

> - Products require an existing category and a unique SKU.
> - Product prices and minimum stock levels cannot be negative.
> - Only active products can receive inventory movements.
> - Movement quantities must be positive.
> - Outbound quantities cannot exceed the available stock.
> - Every successful stock movement and its corresponding inventory update are committed atomically.
> - Inventory movement records are historical records and cannot be updated or deleted through the API.

and from "Features":

> - Low-stock detection (`currentStock <= minimumStockLevel`).
> - Transactional stock operations with pessimistic row-level locking and optimistic locking using `@Version`.

**The transferable part is the last two rules and the low-stock comparison.** Everything else in the list is catalogue hygiene — LE31 has no SKU, no category tree, no product activation — and is not carried over.

### Why "cannot be updated or deleted through the API" is the load-bearing phrase

Read it carefully: the rule is **not** "records are immutable". It is **"cannot be updated or deleted *through the API*"** — which is a statement about the **application's own surface**, and therefore a *different* claim from immutability at the storage layer.

**This is the sharpest thing in the pick, and it cuts in a direction LE31 has not recorded.** LE31's §3.3 says *"Never update or delete ledger events"* — a rule about the ledger's own code path. The source's rule is about the **API surface**: the application exposes no operation that can rewrite history, even for a privileged caller. Those are **different invariants with different enforcement points**, and LE31's feature 470 records exactly this gap in its own code — *"the append-only stock ledger is protected by a docstring and nothing else"* (a `delete` on a `StockEntry` row was accepted and the row was gone).

**So this pick contributes a sharper formulation of a rule LE31 already holds, at the layer where LE31's enforcement is currently weak.** LE31's guard is a docstring; the source's is an absent endpoint. **The absent endpoint is the stronger form of the same rule** — and it is a form that a docstring cannot provide.

### Why "atomic" is the second load-bearing rule

> *Every successful stock movement and its corresponding inventory update are committed atomically.*

**The source stores a current quantity and keeps it in sync. LE31 derives it.** In the source's model, atomicity is what stops the stored quantity from drifting from the movement history — **the two are separate facts that must be committed together**. In LE31's model there is no second fact to drift, so atomicity is not needed to keep a quantity consistent.

**This means the source's atomicity rule does NOT transfer, and saying so is the point.** LE31's §3.3 says current stock is *derived* from entries — which is *why* it cannot drift. LE31's real atomicity requirement is different and already known: **a `StockEntry` and the bill that caused it must commit together** (features 373, 426, 435 cover the ledger side; the bill side is features 415 and 435). **Adopting the source's rule verbatim would import a `currentStock` column and then require atomicity to defend it — which is strictly worse than deriving the answer and not needing the defence.**

**The rule that transfers is the *direction*: the movement is the fact and the quantity is a consequence of it.** The source reaches that conclusion by storing the consequence and defending it. LE31 reaches it by not storing the consequence. **Same invariant, better mechanism — and that difference is the reason this pick is `defer` rather than `build`.**

### The threshold, and the trap

> *Low-stock detection (`currentStock <= minimumStockLevel`).*

**The comparison is trivially simple, and that is exactly why it is worth writing down.** A threshold is a **per-item number compared against the current quantity** — inclusive (`<=`), so an item sitting *exactly* at its minimum is already low.

**The trap is the name.** The source's `currentStock` is a **stored column**. LE31 has no such column and must not add one. **A future implementation must compare `minimumStockLevel` against the quantity derived from `StockEntry` rows** — and that comparison is a **read-time derivation**, exactly the shape feature 374 requires of `Batch.qty_remaining`.

**Why this trap is worth naming rather than glossing.** The corpus has already produced one feature (374) whose entire subject is *"the schema stores what the charter says must be derived"*. A threshold feature is precisely the kind of feature that tempts an implementer to add a convenience column: computing the derived stock on every read of every menu item is expensive, and a cached column is the obvious shortcut. **The shortcut would reintroduce, at the threshold layer, exactly the defect 374 exists to prevent.** That is a real, specific, and *likely* failure — and it is the reason this contract says "derived" three times.

### What the source does not specify, and this contract therefore does not guess

- **What "low" triggers.** The source detects and reports. It does not say what happens next — no reorder list, no purchase order, no alert channel, no acknowledgement. **The detection is the whole feature as written.**
- **Whether the minimum is per item, per recipe, or per location.** The source says "product"; LE31's stock is a **prepared item** (a recipe/batch), not a purchased product. **The mapping from a purchased product's minimum to a prepared item's minimum is not obvious and is not in the source.**
- **How the threshold is set.** Is it a manual number per item? Is it derived from usage? Is it per day-part? **The source has no answer, and a threshold nobody chose is a threshold nobody reviewed.**
- **Whether the threshold is a hard floor or a warning.** `currentStock <= minimumStockLevel` is a comparison; the source does not say whether an outbound movement that takes stock *below* the minimum is **blocked** or merely **flagged**. **This is the most consequential gap in the pick**, because the two readings are opposite behaviours.
- **How units are reconciled.** LE31's stock is derived from recipe BOM deductions across batches; the source counts units of a purchased product. **The comparison's unit is undefined.**

## Data model

**None is created by this feature.** The following is a *reference shape* recorded for a future implementation, and it is deliberately not a schema:

```
StockThreshold
  item_ref         which prepared item this threshold is for
  minimum_qty      the level at or below which the item counts as low
  unit_ref         the unit the minimum is expressed in
  set_by           who chose the minimum
  set_at           when it was chosen

LowStockReading
  item_ref         which item was assessed
  current_qty      DERIVED from the movement history — never stored
  minimum_qty      copied from the threshold for the moment of assessment
  is_low           current_qty <= minimum_qty
  assessed_at      when the reading was taken
```

**The three rules, stated once each, as the contract's load-bearing sentences:**

1. *The movement is the fact; the quantity is a **derivation** of the movement history. **No stored current-quantity column is created to hold the answer**, and a threshold comparison reads the derivation, not a copy.*
2. *A movement record is **written once** and the application exposes **no** operation that updates or deletes it. The immutability is enforced at the **surface**, not by a docstring.*
3. *The threshold comparison is **inclusive**: an item at exactly its minimum **is** low.*

**The reference shape is deliberately incomplete**, and the gaps are named rather than guessed: **hard floor vs. warning** is unspecified (and is the largest gap); **how the minimum is chosen** is unspecified; **the unit mapping** from a purchased product to a prepared item is unspecified; **what a reading triggers** is unspecified; and **whether thresholds are per location** is unspecified. An implementer must decide all five and record the decisions.

## Implementation

**No implementation is authorised by this feature.** It is a `defer` reference.

If a future feature is separately approved, the plausible touch points would be:

- `backend/app/models.py` — future `StockThreshold` table (**only** the threshold; **never** a current-quantity column);
- `backend/app/services/stock.py` — future **derived** current-quantity function, reusable by both the threshold comparison and the existing stock surfaces;
- `backend/app/services/alerts.py` or a future `backend/app/services/reorder.py` — future low-stock assessment and whatever it triggers;
- `backend/app/routers/stock.py` — a future surface listing low items;
- tests — the threshold is compared against the **derived** quantity; there is **no** column storing that quantity; a movement record has **no** update or delete path; the comparison is inclusive at the boundary; an outbound movement below the minimum behaves as the (decided) rule says.

**Ordering constraint.** A future implementation must land **after** feature 373's derive-never-store rule and **with** feature 374's derived-not-stored pattern, and **must not** introduce a cached stock count at any layer to make the comparison cheap. **If a threshold feature lands with a convenience column, it has failed — regardless of how many tests pass.**

## Telegram interaction

**None.** The cook Telegram bot is not a consumer of this threshold in this disposition, and no bot command is added.

**Note recorded explicitly:** the source's "low stock" job appears in the operator job tables of the `cotlet-connect` family (feature 551's source family), verbatim: *"Start a stock take list for the bar, show which products are under their minimum level and make a reorder list by supplier."* **If a future LE31 surface sends a low-stock notice to the cook bot, two §3.4 questions arise and neither is answered here:** (a) **is a low-stock notice about a prepared item operational data (fine) or does it reveal what the restaurant is about to run out of (a service signal a diner could read)?** — LE31's cook bot is reachable by staff, but §3.1's two-surface discipline means the bot's chat allowlist (feature 403) governs who can read it; and (b) **is the threshold itself the owner's commercial information?** A reorder threshold is a purchasing decision, and the charter's privacy rule is about *guest* data — **but a cook bot that surfaces purchasing intent to whoever holds the chat is a commercial-disclosure surface.** **Both questions are unmade and are recorded rather than assumed.**

## Dependencies

**Existing LE31 features this pick depends on or is adjacent to:**

- **Feature 373** (`offline-first-derive-never-store-integer-money`) — **prerequisite.** The canonical LE31 statement that stock is derived, never stored. **This pick must be read with it.**
- **Feature 374** (`derive-batch-qty-remaining-from-stockentry-ledger`) — **prerequisite, and the trap.** The threshold comparison must read the derivation this feature establishes. **A stored current-quantity column at the threshold layer would recreate 374's defect.**
- **Feature 470** (`le31-ledger-delete-guard`) — the append-only guard whose *enforcement point* this pick sharpens. **Adjacent, and load-bearing.**
- **Feature 372** (`kinv` expiry-first inventory without valuation) and the `ingredient_low_stock` cluster (28 files) — the adjacent "which ingredient" family. **Adjacent, not owned.**
- **Feature 165** (`ladle` restaurant prep forecasting food cost leak detection) — the closest existing feature to *predictive* stock work. **Adjacent.**
- **Feature 426** (`StockEntry.ref_order_item_id` has no foreign key) — the ledger's referential integrity, which a threshold comparison over derived stock inherits. **Adjacent.**
- **Feature 403** (`role-carrying-bot-chat-table`) — the actor model for a future low-stock notice. **Adjacent.**

**External dependency:** none. The source artifact is NOASSERTION-licensed and off-stack; **nothing is imported and no dependency is added.**

## Open questions

1. **Is the minimum a hard floor or a warning?** The source's `currentStock <= minimumStockLevel` is a *detection*; the behaviour when an outbound movement would cross it is unspecified. **Blocking**: one reading blocks the movement, the other flags it. **These are opposite features.**
2. **What is a "minimum" for a prepared item?** LE31's stock is a recipe/batch quantity; the source's is a purchased product. **A purchased item's minimum does not transfer directly to a prepared dish**, and the mapping is not in the source.
3. **Who sets the threshold, and how often?** A manual number per item that nobody reviews is a stale number that will fire at the wrong time. **Is it derived from usage?** LE31 has prep-forecasting vocabulary (feature 165) but no owner-observed answer.
4. **Does a low reading trigger anything, and does it need acknowledgement?** The source stops at detection. **A flag with no consequence and no acknowledgement becomes noise that gets ignored** — which is worse than no flag, because it teaches the owner to ignore alerts.
5. **Should the threshold live per item, per recipe, or per location?** LE31 is single-location by §3.1, so location is a non-question today — **but the data model should not foreclose a branch-scoped answer** (the corpus records multi-tenant/branch scoping at 48 files).
6. **Is this v1 work at all?** LE31's charter §3.1 describes a *smallest useful* ops system for one restaurant. **A purchasing-threshold feature is arguably owner-facing v2 work** — which would change the project attachment from `le31 v1 — Core MVP` to `le31 Research`. **Unresolved, and it is the one question whose answer changes this contract's routing.**
7. **Should the immutability rule be enforced at the API surface as the source does?** The source's *"cannot be updated or deleted through the API"* is stronger than LE31's docstring-based guard (feature 470). **Is the absent-endpoint form worth adopting for LE31's `StockEntry`?** That is a separate question from thresholds and is recorded here only because the source stated both in one place.

## Why this matters

Two of LE31's four thin corpus areas — identified by the 2026-11-19 census at `offline_sync_conflict` (0.7%), `server_authoritative_money` (1.9%), low-stock/par-levels, and receipt reprint/thermal printing — are **ingredient low-stock and par levels**. This pick is the first artifact in this series that addresses one of them directly, and it addresses it with a **rule** rather than a feature.

**The rule is the point.** LE31's corpus has 28 files on `ingredient_low_stock` and **not one of them says what "low" means.** Every one of them is about *which ingredient* to buy or *what to do* about an expiry — the selection and the action — while the **predicate** is assumed. The source states the predicate in six characters: `currentStock <= minimumStockLevel`. **A feature with no predicate cannot be tested, cannot be tuned, and cannot be argued about** — it is a place to put a number, not a rule.

**But the most valuable thing in this pick is not the threshold. It is the phrase "through the API".** LE31's append-only guarantee is currently enforced by a **docstring** (feature 470, a first-party defect: a `delete` on a `StockEntry` row was accepted and the row was gone). The source, in a completely different domain, in a different language, on a different stack, states the same invariant **at the layer where it cannot be quietly violated** — by *not offering the operation*. **Two independent implementations of the same invariant, one of them stronger, and the stronger one costs nothing.** That is worth more than a threshold comparison.

**And the honest counter-argument is recorded in the open questions rather than hidden.** The source is 30 KB, zero stars, zero forks, NOASSERTION, Java, and **three hours old at the time of this pass** (created 05:38:49Z, pushed 05:42:30Z — a repo populated in under four minutes). Its rules may be a textbook's boilerplate rather than a field-learned rule set. **No LE31 owner has asked for a reorder list.** And the blocking question — hard floor or warning — is one the source does not answer.

**A legitimate outcome of this feature is that it is deleted at review.** The vocabulary showed the predicate was missing, that LE31's immutability enforcement is weaker than it believes, and that neither fact yet justifies a threshold column in a one-restaurant system. **That is a better use of the pass than a contract that pretends the need was demonstrated.**
