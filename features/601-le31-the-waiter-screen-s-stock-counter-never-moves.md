# Feature 601 — The waiter screen's stock counter never moves: "18 left" is a label, not a count, and the waiter can order more than the screen says is left

> **Slug:** `le31-the-waiter-screen-s-stock-counter-never-moves`  ·  **HANDOFF:** `specs/le31-the-waiter-screen-s-stock-counter-never-moves-HANDOFF.md`
>
> **Pick A of Daily Brainstorm 2026-12-17.** **FIRST-PARTY — the defect is in LE31's own shipped waiter surface, and it is proved by EXECUTION under `node` v22.22.3, not by reading.**
>
> **Source artifact:** LE31's own shipped `index.html` — **31,096 bytes / 719 lines** (re-measured 2026-12-17; never hard-coded from a prior pass), mounted at `/` by `backend/app/main.py`.
>
> **Evidence class:** OBSERVED (executed). **Confidence: high** for the defect, **medium** for the demand.
>
> **Bucket: v1** (shipped waiter surface). **Gate verdict: `build`.**
>
> ⭐ **This slice produces NO Python file, NO column, NO migration.** It is the shipped waiter's browser surface, and the defect is proven there.
>
> ⭐ **ONE MECHANISM, TWO CONSEQUENCES — and they are filed together on purpose.** The corpus's rule is *"one column, one owner"* and *"one mechanism, one slice"*. ⭐ **Both consequences below come from ONE missing read — `addToOrder` never reads `item.stock`** — and a slice that fixed the tag but not the limit would fix the *symptom* and leave the *cause*. ⭐ **This is recorded so the next pass does not split it into two.**

## Goal

Make **one sentence** true that LE31's corpus has been circling for eleven passes and has never written down:

> **The number the waiter reads on the menu is the number that is true — and the waiter cannot order more than that number.**

Concretely, three outcomes:

1. **The counter moves.** Order a dish and the "N left" tag shows `N-1`, not `N`.
2. **The waiter cannot order past what is left.** A dish with `stock: 6` refuses the 7th unit.
3. ⭐ **THE COUNT AND THE ORDER ARE THE SAME FACT.** The number on the screen is not a decoration next to the order; it **is** the order's remaining quantity, read from one place.

**Why this is worth writing down at all.** Feature **475** already owns *whether the dish is on the screen at all* — the `stock === 0` case. ⭐ **But feature 475's own Open question 2 decided to keep the tag for every other dish, and said what the tag means:**

> *"**What about the '0 left' stock tag on available dishes?** — **Decided: keep it for dishes that ARE rendered.** The tag shows the remaining count for a dish with `stock > 0`; that is a different fact from availability and is useful to the waiter."*

⭐ **THAT DECISION PRESUMES A FACT NOBODY CHECKED.** It presumes the tag shows *the remaining count*. **It does not.** The shipped `addToOrder` never reads `item.stock`, so the tag is a **fixed string from the fixture** — the number the waiter reads is a number that was true when the page was written, and is **not a count of anything that has happened since**.

⭐ **This is the same finding shape the corpus has named twice: *"a recorded default that presumes a fact nobody checked."* Feature 457's *Open questions* 3 is the sibling: *"Should the derived tip be stored at all, or computed on read?"* — there, a stored value with no derivation site. **Here, a displayed value with no derivation site, and a decision to keep it.**

## Scope

**In scope (v1):**

- **One availability-and-remaining helper** in `index.html` that answers two questions from **one** place: *"is this dish being served?"* and *"how many are left?"* — with the second derived from the first's data.
- **The menu renderer's tag** reads that helper, so the tag is a **count of the order**, not a fixture literal.
- **The order path's remaining-quantity check**, so that a dish cannot be ordered past what is left (the shipped path has no such check, and 475's is a `stock === 0` test on a stale captured value).
- **A regression check** that fails on today's `index.html` and passes on the fixed one — executed the way the parent proved the defect.

## Out of scope

**Out of scope (v1):**
- ⭐ **Any Python file.** No change to `backend/app/`, no model, no column, no endpoint, no migration, no dependency.
- ⭐ **THE STOCK DERIVATION ITSELF.** That is feature **374** (`qty_remaining` derived) and feature **471** (stored vs derived `qty_remaining`). ⭐ **This slice reads a number; it does not change how the number is produced.** 475 says the same about itself, and this slice inherits that boundary.
- ⭐ **THE SERVER-SIDE SOLD-OUT STATE.** Feature **397** owns the per-day derived availability record and the `/sold_out` command. **Not touched.**
- ⭐ **FEATURE 475's OWN SLICE — THE `stock === 0` VISIBILITY RULE.** 475 owns *"a dish that is not available is not rendered at all"*, and its **one availability predicate with exactly one definition** is the pattern this slice must reuse, **not re-invent.** ⭐ **This slice must be written as a sibling of 475, not a replacement: if 475 has landed, this slice's helper is the same helper with one more answer.**
- ⭐ **THE FIXTURE'S `stock` VALUES.** ⭐ **Any change to `MOCK_MENU`'s data is feature **467**'s business** (the fixture↔API drift check) and **out of scope here** — including adding a `stock` field to a dish that lacks one. ⭐ **The fixture is read, never rewritten.**
- ⭐ **THE `stock: null` (UNTRACKED) DISHES.** ⭐ **Drinks carry `stock: null` and the tag is correctly absent for them (`item.stock != null` is the shipped guard). ⭐ **"Untracked" is a legitimate state and this slice must keep it** — a drink must not acquire a count it does not have.
- **The `MenuItem.is_prepared` consumer.** Feature **398**. Not touched.
- **The money arithmetic in the bill modal.** Features **465 / 480 / 481**. Not touched.
- **The fixture's `stock: 0` on `Caesar Salad`** — the shipped fact 475 reads.
- **The stock ledger itself** — features **03 / 374 / 385 / 397 / 421 / 471**. Not touched.

## Description

### What the shipped surface does, verbatim

The shipped menu renderer, `index.html:519-531`, verbatim:

```js
const soldOut = item.stock === 0;
const btn = document.createElement('button');
btn.className = 'menu-item-btn' + (soldOut ? ' sold-out' : '');
btn.innerHTML = `
  <span class="name">${item.name}</span>
  <span class="price">${item.price.toFixed(2)} €${item.stock != null ? ` <span class="stock-tag">${item.stock} left</span>` : ''}</span>
`;
btn.addEventListener('click', () => { if (!soldOut) addToOrder(item); });
```

The shipped order path, `index.html:536-540`, verbatim:

```js
function addToOrder(item) {
  const existing = state.visit.items.find(x => x.menu_item_id === item.id);
  if (existing) existing.qty += 1;
  else state.visit.items.push({ menu_item_id: item.id, name: item.name, qty: 1, unit_price: item.price, status: 'new' });
  renderOrder();
}
```

⭐ **`addToOrder` reads `item.id`, `item.name` and `item.price`. It never reads `item.stock`.** The consequence is two separate failures on the same root cause.

### ⭐ Failure 1 — the counter never moves (a read-side lie)

Proved by execution on 2026-12-17 (parent, `node` v22.22.3, against the **extracted shipped `renderMenu` / `addToOrder` / `renderOrder` bodies** and the shipped `MOCK_MENU` literal):

| Measured | Value |
|---|---|
| Dish probed | `Schnitzel` |
| `stock` in the shipped fixture | `18` |
| **Rendered tag BEFORE** | **`18 left`** |
| **Rendered tag AFTER ordering it twice** | **`18 left`** — ⭐ **UNCHANGED** |
| `stock` in the fixture AFTER | `18` (the fixture is never written) |
| Order-line quantity after | `2` — ⭐ **the order really happened** |
| `control_state_moved` | `true` |
| `control_channel_works` | `true` |
| `negative_control_fires` (set `stock = 0`, re-render) | `true` — the tag **does** read `0` |
| `negctl2_fires` (set `stock = 7`, re-render) | `true` — the tag **does** read `7` |

⭐ **THE NEGATIVE CONTROLS ARE THE PROOF.** The harness *can* observe a changed count — it reads `0` and reads `7` on demand. **It reads `18` before and `18` after a real order.** The number is not stale in the harness; **the number is stale in the shipped code.**

### ⭐ Failure 2 — there is no limit at all (a write-side gap)

Proved by execution on 2026-12-17 (parent, second probe, same method):

| Measured | Value |
|---|---|
| Dish probed | `Tiramisu` |
| `stock` in the shipped fixture | `6` |
| Rendered tag before | `6 left` |
| **Units ordered** | **9** — ⭐ **MORE THAN THE SCREEN SAYS IS LEFT** |
| **Rendered tag after** | **`6 left`** — ⭐ **STILL SAYS 6** |
| `ordered_qty_EXCEEDS_stock` | `true` |
| `control_order_happened` | `true` |
| `negctl_fires` (set `stock = 1`, re-render → tag reads `1`) | `true` |
| `negctl2_tag_is_null_absent` (Espresso, `stock: null`) | `true` — ⭐ **the untracked state is correctly tag-less** |

### ⭐ The charter states the acceptance criterion, and it fails

Charter **P0 row 45**, verbatim:

> | **P0** | Selling a prepared item decrements its active batch's `qty_remaining` and writes a `StockEntry(-1, reason='sale')` row. | **Manual test: order a tiramisu → stock goes 8 → 7 → ledger has one entry.** |

⭐ **The acceptance criterion is a sentence about the screen.** *"stock goes 8 → 7."* On the shipped surface, ordering a tiramisu leaves the stock reading **`6` — or `8`, or whatever the fixture said.** ⭐ **The number the criterion is about does not move.**

⭐ **And the shipped bot transcript already tells the corpus what the count means.** `index.html`'s `SCRIPT` — the mock-up's own conversation — has the cook say:

> *"🍽 20 Schnitzel · 🍔 15 Burger · 🥗 0 Salad (sold out) · 🍟 30 Fries · 🍰 8 Tiramisu"*

⭐ **"8 Tiramisu" is the stock. The charter's acceptance test says ordering one makes it 7. The screen says 8, forever.**

### ⭐ Why this is a distinct defect from feature 475's

| | Feature 475 | This feature |
|---|---|---|
| Question | *Is this dish being served at all?* | *How many are left, and may I order more?* |
| Predicate | `stock === 0` | ⭐ `stock > 0` **and** the order's remaining quantity |
| Shipped behaviour it owns | A sold-out dish is rendered greyed-out | ⭐ **Not owned** — the `stock === 0` case is a **visibility** question |
| Consequence today | The waiter sees a sold-out dish | ⭐ **The waiter sees a count that is not a count, and can order past it** |

⭐ **475's own Open question 2 is the boundary.** 475 decided the tag stays for `stock > 0` dishes **because "the tag shows the remaining count."** ⭐ **That premise is what this feature proves false.** ⭐ **This feature does not reopen 475's visibility rule; it fixes the tag 475 kept, and the order guard 475's `stock === 0` test does not provide.**

### ⭐ The asymmetry that makes it sharp

`addToOrder` **writes** `qty` onto the order line, and **reads** `item.name` and `item.price` — but not `item.stock`. ⭐ **So the order line and the menu are two records of the same dish, and only one of them is kept up to date.** The order line is live; the menu is a photograph.

## Data model

**None. This slice adds no column, no table, no index, no constraint, and no migration.**

⭐ **The corpus's own shape for this — a stored number with no derivation site — is feature **374**'s (`Batch.qty_remaining`) and feature **471**'s.** ⭐ **But this slice is *not* those: it does not store a number that ought to be derived. It renders a number it already has and never updates.** ⭐ **The fix is a read-side helper, not a schema change, and that is the reason this slice is `build` and cheap.**

For the record, the vocabulary this slice records would map onto LE31 as a helper of exactly this shape *if and only if* the mock-up is ever wired to the API — and **it is not adopted**:

```js
// NOT ADOPTED. Recorded vocabulary only.
// One place answers both questions, from one source of truth.
function remainingFor(item, orderedQty) {
  if (item.stock == null) return null;   // untracked: a legitimate state, not zero
  return Math.max(0, item.stock - orderedQty);
}
```

⭐ **Three properties of that sketch that are the point:**

- **`null` and `0` are different facts.** ⭐ **`stock: null` means *untracked*; `stock: 0` means *sold out*.** The shipped code already distinguishes them (`item.stock != null` for the tag, `item.stock === 0` for availability) — ⭐ **and a naive `|| 0` would collapse them, making every drink look sold out.** 475's recorded default (*"the `stock === 0` case is removed"*) applies to **zero**, never to **null**.
- **`Math.max(0, …)`** — ⭐ **a counter that goes negative is worse than one that stops at zero**, and the clamp is where the *refusal* lives.
- **The helper takes the ordered quantity as an input.** ⭐ **The remaining count is a function of the order, not a property of the dish** — which is exactly why it cannot live on the dish.

## Implementation steps

1. **Give the menu one helper** that answers *"is this dish being served?"* and *"how many are left?"* from **one** place — ⭐ **and reuse feature 475's availability predicate rather than writing a second one.** 475's scope demands *"exactly one definition"* of the availability question; this slice must not create a second.
2. **Derive the tag** from that helper, using the order's own quantity for the dish.
3. **Refuse the order past the remaining count**, in `addToOrder` — ⭐ **not only in the click handler.** 475 records, verbatim, that *"a direct call to `addToOrder` — a global function — bypasses the guard entirely"* and that the captured `soldOut` value *"is stale by construction."* ⭐ **The guard belongs where the quantity is written.**
4. **Decide the untracked case explicitly:** `stock: null` stays untracked, with no tag and no limit. ⭐ **A drink is not a dish with an unknown count; it is a dish with no count.**
5. **Add the regression check**, executed the way the parent proved the defect: extract the shipped functions, run them under `node` against the DOM stub, and assert (a) the tag moves by one after an order, and (b) the 7th unit of a 6-left dish is refused. ⭐ **The check must fail on today's `index.html`.**

## Telegram interaction if any

**None. This slice adds no bot command, no message, no button.**

⭐ **Recorded for the future**, because the count has a reader and the reader is not the cook: when the count becomes real, the **stock number the waiter reads must be the same number the kitchen's ledger holds** — ⭐ **and the kitchen's number is the `StockEntry` ledger (features 03 / 374 / 397).** ⭐ **This is recorded because a browser-side count that drifts from the ledger is worse than no count at all: the waiter would be told "6 left" while the ledger says something else.**

## Dependencies

- **None to install. None to add. None to upgrade.**
- ⭐ **Read alongside, do not merge:** feature **475** (the availability predicate and the `stock === 0` visibility rule — **the sibling this slice must be written with, not after**), feature **374** and **471** (the server-side derivation), feature **397** (the server-side sold-out state), feature **467** (the fixture's reconciliation — **the fixture is read, never rewritten here**), feature **398** (`is_prepared`).
- ⭐ **Do not read this as a licence to build the stock ledger.** LE31 has none on the waiter side, and the ledger is features 03/374/385/397/421's.

## Open questions

1. ⭐ **Should the shipped surface's count be a *fixture* count or an *API* count?** ⭐ **Recorded default: the fixture.** The mock-up calls no API (feature **467**) and has no server to ask; wiring it is feature 467's work and a much larger slice. ⭐ **This slice makes the fixture's number behave like a number; it does not make it true.**
2. **Should the 7th unit be *refused*, or should the order be *accepted and the kitchen told*?** ⭐ **Recorded default: refuse.** ⭐ **The corpus has this question open elsewhere and unresolved:** feature **382**'s *Open questions* 2 — *"Should a sale that exceeds available stock record a negative quantity, or record the difference separately?"* — and feature **373**'s *"never refuse, record the negative, surface it."* ⭐ **Neither is an owner decision and neither has been made.** ⭐ **This slice's refusal is the **surface**-level answer and it is the safer one at the till** — but ⭐ **it must be recorded as this slice's choice, not as the corpus's settled policy.**
3. **Does the tag survive when the dish is untracked?** ⭐ **Recorded default: no tag** — the shipped behaviour, and the only one that does not invent a count. **Recorded so it is not re-litigated.**
4. **What is the tag's number when a dish has an order line but no `stock`?** ⭐ **Recorded default: not applicable** — `stock: null` means untracked, and the whole slice is about tracked dishes.
5. **Does this slice change `MOCK_MENU`?** ⭐ **Recorded default: no.** Feature **467** owns the fixture's content. ⭐ **The `stock: 0` on `Caesar Salad` and the `stock: null` on the three drinks are the shipped facts this slice reads.**

## Why this matters

⭐ **The corpus is very good at rules and this slice is about a screen that breaks a rule the corpus already wrote.**

Feature **475** exists because the charter says a sold-out dish must not be on the waiter's screen, and the screen showed it. Feature 475 fixed the *visibility*. ⭐ **Nobody asked the second question: *when the dish IS on the screen, is the number beside its price the number that is true?*** ⭐ **And the answer is no, in the most ordinary way possible — not by crashing, not by showing a stale value, but by showing a perfectly well-formed number that was true once and is now a decoration.**

⭐ **And there is a second, sharper consequence that is not about tidiness.** A waiter reading "6 left" and ordering a seventh tiramisu is **not making an error** — the waiter is doing exactly what the screen invites, because the screen said 6 and the order succeeded. ⭐ **The kitchen is then told to make seven, and the ledger is short.** ⭐ **Feature 537's own words about a different defect apply verbatim here:** *"nothing records it"* is the shape of a shipped surface that acts on a fact and leaves no trace of the fact being wrong.

⭐ **The honest limit of this slice, stated plainly.** The mock-up's `MOCK_MENU.stock` is a **fixture constant**. Making it move does not make it *true* — it makes the fixture behave like a stock count instead of like a caption. ⭐ **The real count is the ledger's, and the ledger is not on this surface yet** (features 03 / 374 / 397). ⭐ **This slice is therefore a small, honest, and reversible improvement to the surface the charter's acceptance criteria are judged against — not the delivery of stock availability.** Saying otherwise would be overclaiming.

## Evidence

- **Source artefact:** LE31's own shipped `index.html`, **31,096 bytes / 719 lines** (re-measured 2026-12-17; the byte count is a measurement, never an assertion that the file is unchanged).
- **Shipped lines cited:** 446-454 (`MOCK_MENU` literal, incl. `stock: 0` on Caesar Salad and `stock: null` on the three drinks) · 519-531 (the renderer, `soldOut = item.stock === 0`, the `${item.stock} left` tag, the `item.stock != null` guard) · 536-540 (`addToOrder` — **never reads `item.stock`**) · 545 (`state.visit` title) · 616-628 (the shipped bot `SCRIPT`, *"🍰 8 Tiramisu"*).
- **Execution:** `node` **v22.22.3**, 2026-12-17, against the **extracted shipped function bodies** (brace-matched from the shipped file — never re-typed) and the shipped `MOCK_MENU` literal, under a DOM stub whose `innerHTML` setter **clears `children`** and whose `querySelector` is **nesting-aware** (the two recorded stub-bug classes).
  - Probe 1 — `probe_stock_counter.py`: `rendered_stock_before: 18`, `rendered_stock_after: 18`, `order_qty: 2`, `negative_control_fires: true`, `negctl2_fires: true`, `control_state_moved: true`, `control_channel_works: true`.
  - Probe 2 — `probe_order_past_stock.py`: `stock_in_fixture: 6`, `ordered_qty: 9`, `tag_after: 6`, `ordered_qty_EXCEEDS_stock: true`, `tag_unchanged: true`, `control_order_happened: true`, `negctl_fires: true`, `negctl2_tag_is_null_absent: true`.
  - **Re-runnable:** `/opt/data/le31-brainstorm-2026-12-17-scripts/probe_stock_counter.py`, `/opt/data/le31-brainstorm-2026-12-17-scripts/probe_order_past_stock.py`.
- **Charter:** `PROJECT_CHARTER.md:45` — P0 row 45, *"order a tiramisu → stock goes 8 → 7 → ledger has one entry"*; `:46` — P0 row 46, *"menu auto-hides it"*; `:27-28` — *"each slice sold during service decrements the stock; when it hits zero, the item auto-hides from the waiters' UI"*.
- **Corpus ownership check (parent-run, over all 1,217 corpus files):** `grep -rn "stock.*decrement|decrement.*stock|stock-tag|18 left|does not decrement"` → **no feature owns the counter's accuracy**; `grep -rn "order more than|beyond the available|exceed.*stock"` → **no feature owns the quantity limit**.
- ⭐ **Feature 475's Open question 2, quoted verbatim** (the decision this slice proves rests on an unchecked premise) — *"The tag shows the remaining count for a dish with `stock > 0`."*
- ⭐ **Feature 475's *Out of scope*, quoted verbatim** — *"The stock derivation. That is features 374 … and 471 … **This slice reads a number; it does not change how the number is produced.**"* — the boundary this slice inherits.
- **In-window / external sources:** the external source families were fetched this pass and are reported in the parent report; ⭐ **this pick is FIRST-PARTY and takes no code and no vocabulary from any external artifact.**

## Adjacent work (recorded, NOT picked)

- ⭐ **Feature 475's own slice** — the `stock === 0` visibility rule and its **one** availability predicate. ⭐ **The sibling this slice must be written with, not after.** ⭐ **If 475 has landed, this slice's helper is the same helper with one more answer** — it is not a second predicate.
- ⭐ **The `stock: null` (untracked) dishes** — the shipped state for the three drinks. ⭐ **A legitimate state, not a defect**; recorded here so a later pass does not "fix" it.
- ⭐ **The stock ledger and its derivation** — features **03 / 374 / 385 / 397 / 421 / 471**. **Not touched.**
- ⭐ **The exceeding-stock policy** — ⭐ **feature 382's Open question 2 and feature 373's *"never refuse, record the negative, surface it"* — ⭐ **an unresolved owner decision, recorded here and not decided.**
- ⭐ **The fixture↔API drift** — feature **467**. ⭐ **The fixture is read, never rewritten here.**
- ⭐ **The name snapshot on the order line** — `addToOrder` pushes `name: item.name`, a **snapshot**, while the shipped order line has no name column. ⭐ **Feature **596** recorded the snapshot as *"a different mechanism (a new column, not a guard) … recorded here, not picked."* ⭐ **Not re-picked.**
- ⭐ **`MenuItem.is_prepared`** — feature **398**. Not touched.

## Sources

- LE31's own shipped `index.html` (mounted at `/` by `backend/app/main.py`) — the source artefact, read and executed.
- `PROJECT_CHARTER.md` — P0 rows 45 and 46.
- Raw fetch tree for this pass: `/tmp/le31-brainstorm-2026-12-17/` (51 files / 3,733,731 bytes) — **the external families' health is reported in the parent report; this pick takes nothing from them.**
- Corpus siblings read, not merged: `features/475-*.md`, `features/374-*.md`, `features/397-*.md`, `features/467-*.md`, `features/471-*.md`, `features/596-*.md`, `features/382-*.md`, `features/373-*.md`.
- Parent report: `/opt/data/le31-brainstorm-2026-12-17.md`.
