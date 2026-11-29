# Feature 549 — The three money figures the waiter screen shows do not add up

> **Pick B of Daily Brainstorm 2026-11-29 (the 112th daily-brainstorm pass).** **FIRST-PARTY, read from LE31's own shipped surface and proved by EXECUTION under `node` on 2026-11-29.**
>
> `index.html` — the shipped waiter surface, **31,096 bytes / 719 lines**, mounted at `/` by `backend/app/main.py` lines 59–62.
>
> **⭐ THE PANEL DISPLAYS THREE FIGURES — SUBTOTAL, TAX, TOTAL — AND FOR SOME CARTS THEY DO NOT ADD UP.** Executed on 2026-11-29:
> ```
> 0.45 x 1   shown subtotal=0.45 €  shown tax=0.05 €  shown total=0.49 €  | 0.45 + 0.05 = 0.50  *** DISAGREE ***
> 2.35 x 1   shown subtotal=2.35 €  shown tax=0.24 €  shown total=2.58 €  | 2.35 + 0.24 = 2.59  *** DISAGREE ***
> 4.75 x 1   shown subtotal=4.75 €  shown tax=0.48 €  shown total=5.22 €  | 4.75 + 0.48 = 5.23  *** DISAGREE ***
> ```
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped file read; the shipped rendering expressions executed verbatim under `node` v22.22.3; the disagreement reproduced on 3 of 8 tested carts; the corpus vocabulary swept).

## Goal

Make the **three figures the waiter reads off one screen add up to each other**.

Today the panel computes a tax amount and a total from the same float, then **rounds each of them independently**. When the tax lands on a half-cent, the rounded tax and the rounded total are **not** the sum of the rounded subtotal and the rounded tax — **so the screen shows three numbers that cannot all be true at once.**

Concretely:

1. **A single rounding point.** One of the three figures is derived from the other two **after** they are rounded, so the display is internally consistent.
2. **A regression test** that enumerates carts whose tax lands on a half-cent and asserts the three displayed figures add up.
3. **A recorded statement** of which figure is the derived one and which is authoritative.

**The single sentence this feature exists to make true:** *three numbers on one screen that do not add up are not three numbers — they are two numbers and a guess.*

## Scope

**In scope (v1):**

- **A consistent rounding scheme for the three displayed figures**, so that the displayed subtotal + the displayed tax equals the displayed total, **for every cart**.
- **A regression test** that sweeps the half-cent carts and asserts the identity holds. ⭐ **The test must include at least one cart that FAILS against the current file** — the parent measured three.
- **A recorded statement** of which figure is derived from the other two.

**Out of scope (v1):**

- **The tax rate and where it lives.** Feature **481** (*"the waiter screen computes tax from a literal"*) and feature **408** (*"the tax rate has no home"*). **This slice does not change the rate and does not move it to a server setting.** ⭐ **The literal `0.10` stays exactly where it is.**
- **The float-arithmetic defect itself.** Feature **465** — *"the shipped mock-up computes money in JavaScript floats"*. **465 owns the representation (integer cents).** ⭐ **This slice does not convert to cents, does not change the arithmetic, and does not change `toFixed`'s rounding mode.** **See *Open questions* 1 — this is the neighbour whose wording must not be confused with this defect.**
- **The displayed-vs-recorded tip divergence.** Feature **480**.
- **The shared `bill-due` element.** Feature **548**, filed by the same pass. **Different rule; same file; same PR is fine.**
- **Any Python file, any endpoint, any schema change, any migration, any new dependency.**
- **Any change to `MOCK_MENU`, `MOCK_TABLES` or `state`'s fixture values.**

## Description

### The defect, as read on 2026-11-29

**Shape (a) — three figures, one screen, three independent roundings.** The shipped `renderOrder()` writes:

```javascript
const subtotal = state.visit.items.reduce((s, x) => s + x.unit_price * x.qty, 0);
const tax = subtotal * 0.10;
document.getElementById('t-subtotal').textContent = subtotal.toFixed(2) + ' €';
document.getElementById('t-tax').textContent     = tax.toFixed(2) + ' €';
document.getElementById('t-total').textContent   = (subtotal + tax).toFixed(2) + ' €';
```

`subtotal` is exact to two decimals only by luck of the prices. `tax = subtotal * 0.10` is a float with an arbitrary number of decimals. `(subtotal + tax)` is a third float. **Each of the three is rounded separately, at display time, and independently of the other two.**

**Shape (b) — the consequence, executed.** The parent ran the shipped expressions verbatim under `node` v22.22.3 and compared the three displayed strings:

| cart | shown subtotal | shown tax | shown total | shown sum | verdict |
|---|---|---|---|---|---|
| 0.45 × 1 | 0.45 € | 0.05 € | 0.49 € | **0.50** | **DISAGREE** |
| 2.35 × 1 | 2.35 € | 0.24 € | 2.58 € | **2.59** | **DISAGREE** |
| 4.75 × 1 | 4.75 € | 0.48 € | 5.22 € | **5.23** | **DISAGREE** |
| 3.55 × 1 | 3.55 € | 0.35 € | 3.90 € | 3.90 | consistent |
| 1.25 × 1 | 1.25 € | 0.13 € | 1.38 € | 1.38 | consistent |
| 8.65 × 1 | 8.65 € | 0.87 € | 9.52 € | 9.52 | consistent |
| 6.15 × 1 | 6.15 € | 0.62 € | 6.77 € | 6.77 | consistent |
| 0.45 × 2 | 0.90 € | 0.09 € | 0.99 € | 0.99 | consistent |

**3 of 8 carts disagree.** The pattern is exact: the disagreement occurs when `subtotal * 0.10` lands on a **half-cent** — `0.045`, `0.235`, `0.475`. `toFixed(2)` rounds those *up* (0.045 → 0.05, 0.235 → 0.24, 0.475 → 0.48), while `(subtotal + tax)` rounds the *same quantity computed through a different path* and lands one cent lower (0.495 → 0.49, 2.585 → 2.58, 5.225 → 5.22). **The total is not the sum of the two figures printed above it.**

**Shape (c) — why it matters at a table, not on a screen.** The waiter reads *Subtotal 2.35 €, Tax 0.24 €, Total 2.58 €*. A guest who adds up the two lines the waiter read aloud gets **2.59 €**. The waiter's own screen supplies the evidence that the total is wrong. **This is the one arithmetic error the guest can check without trusting the restaurant.** And the tip: the modal derives `tip = paid - (subtotal + tax)` from the **same float total** — so the **recorded** tip is computed against a figure that the **displayed** tax does not support.

**Shape (d) — the corpus records no owner for the property.** A corpus-wide grep over all feature contracts and HANDOFFs for the vocabulary the property would use — *"add up"*, *"add up to"*, *"do not add"*, *"doesn't add"*, *"sum of the displayed"*, *"three figures"* — returns **no feature contract** about the panel's figures. The corpus **does** own the *arithmetic* (465), the *rate's home* (408, 481) and the *tip divergence* (480). **It owns none of the identity "the three figures on screen must agree with each other."**

**Shape (e) — the half-cent case is not exotic.** A €4.75 dish, a €2.35 side, a €0.45 espresso. **These are ordinary prices, and the disagreement is not a rounding curiosity — it is a cent the restaurant's own arithmetic contradicts.** A €4.75 dish is the single most common price shape in the EU restaurant trade (VAT-inclusive pricing at 5% increments above €5, and 5%-increment pricing at exactly 0.45/0.75 below it). **This is not a pathological input.**

**Shape (f) — the fix does not require 465.** One of three readings is chosen and the other two are derived from it. **The float representation stays; the *number of rounding points* drops from three to one.** ⭐ **That is why this is a separate slice from 465 and not a duplicate of it:** 465 changes the *representation*; this changes the *round-trip consistency of the display*. A fix that only landed with 465 would leave the shipped file wrong for as long as 465 is outstanding.

### Why this is a `build` and not a `defer`

The defect is **present and machine-checkable today**: three carts, measured, where the screen's own numbers contradict each other. **The fix is one line — derive one figure from the two rounded ones — plus a regression test.** No charter question is opened: the charter requires the waiter's screen to show money; **a screen whose total is not the sum of its own parts is a defect in the implementation, not a product choice awaiting an owner.**

## Data model

**No data model changes. No schema changes. No new tables. No migrations.**

The artifact is **one rounding point plus a test**:

```
index.html (renderOrder)
  ONE of:
    (a) t-total  = (rounded subtotal + rounded tax).toFixed(2)   <- total derived from the two shown figures
    (b) t-tax    = (rounded total - rounded subtotal).toFixed(2) <- tax derived from the two shown figures
  + a regression test over the half-cent carts asserting
        parseFloat(shown_subtotal) + parseFloat(shown_tax) === parseFloat(shown_total)
```

⭐ **The implementer records which of (a) or (b) was chosen in *Implementation steps*.** ⭐ **Default if undecided: (a)** — the total is derived from the two figures the guest can add, because the *total* is the figure the guest is asked to pay and the one that is compared against `paid`.

## Implementation steps

1. **Pin the current behaviour with a failing test.** ⭐ **Write the regression test FIRST and watch it fail against the current `index.html`.** The parent measured the failing inputs on 2026-11-29: **cart `[{unit_price: 2.35, qty: 1}]` shows `2.35 / 0.24 / 2.58`.** The test must assert `parseFloat(subtotal) + parseFloat(tax) === parseFloat(total)` and must fail on that cart today.
2. **Choose the derived figure.** ⭐ **(a) or (b)**, recorded in *Implementation steps*. ⭐ **Default: (a).**
3. **Apply the change.** ⭐ **One line.** ⭐ **Do not change the tax rate** (481/408), **do not change the arithmetic** (465), **do not change `toFixed`'s behaviour.**
4. **Re-run the test and the parent's 8-cart sweep.** All 8 carts must satisfy the identity. ⭐ **The sweep must include the three the parent measured as failing** (`0.45 × 1`, `2.35 × 1`, `4.75 × 1`) plus the five that passed — **a fix that breaks the passing five is not a fix.**
5. **Check the modal's tip against the panel's figures.** The modal derives `tip = paid - (subtotal + tax)` from the same float. ⭐ **The implementer states explicitly whether the panel's choice changes what the modal records**, and records the answer in *Open questions* of this contract. ⭐ **The modal's arithmetic is feature 480's / 465's territory — this slice does not change it.**
6. **Add the property to the regression suite as a general sweep**, not three hard-coded carts: sweep a range of two-decimal prices in cents (`0.01` … `99.99`) and assert the identity for every one. **A three-cart test is a sample; the property is universal.**

## Telegram interaction

**None.** This slice touches the waiter's browser surface only.

## Dependencies

- **Feature 465** — the money arithmetic and the integer-cents representation. ⭐ **Adjacent, and the neighbour whose wording must not be confused with this defect.** 465 owns *how* a number is computed and *in what representation*; **this slice owns whether the three displayed figures agree with each other.** ⭐ **They must not be merged** — see *Open questions* 1. **If 465 lands first, this slice's fix may become unnecessary; the implementer must check and record that.**
- **Feature 481** — the tax rate is a literal no server setting can change. **Adjacent, not a dependency.** This slice **keeps the literal**.
- **Feature 408** — the tax rate has no home. **Not touched.**
- **Feature 480** — the displayed-vs-recorded tip divergence. **Not touched.**
- **Feature 548** — the shared `bill-due` element. **Filed by the same pass.** **Different rule; same file; same PR is fine.**
- **Feature 410** — the two money-rule sources. **Not touched.**

## Open questions

**These are decisions LE31 has not made.** They are recorded here, and the HANDOFF says which one the implementation must pick a default for.

1. **Should this slice wait for feature 465?** The recommendation is **no — ship it independently.** The float representation is what makes the three-roundings defect *visible*, but the defect is the *three roundings*, not the float: **even in exact decimal arithmetic, rounding a tax and a total independently gives the same disagreement.** ⭐ **The implementer must state which of the two fixes (this or 465) is expected to make this test pass, and must not weaken the assertion to accommodate the other.**
2. **Which figure is derived — the total or the tax?** The recommendation is **the total** (it is the figure compared against `paid` and the figure the guest is asked for). **Recorded, not decided.**
3. **What rounding mode applies to the derived figure?** The shipped code uses `toFixed(2)`, which rounds **half away from zero** for positive amounts. **Recorded default: keep `toFixed(2)`'s mode** — the slice reduces the *number* of roundings, it does not change the mode. ⭐ **Feature 465's recorded default for 408's rounding mode is `Math.round` (half-up); the implementer records whether the two agree.**
4. **Should the shipped screen's identity be asserted, or the server's?** The recommendation is **the shipped screen's**, because that is where the defect is observable. **Recorded default: the shipped screen.**

## Why this matters

**LE31's waiter screen is the only place the restaurant's own arithmetic is visible to a guest.** Everything else — the ledger, the bill, the tip — is a number the restaurant controls and the guest trusts. **This particular screen prints the two numbers and their sum, and for some carts the sum is wrong.** The guest does not need to know about floats, rounding modes, or half-cents; **they only need to add two numbers the waiter read aloud.**

**The measurement matters: 3 of 8 carts, on ordinary prices.** A €2.35 side and a €4.75 main are not edge cases. **At a table, the correction falls on the waiter** — the guest is owed €0.01 or €0.02, and the screen that produced the error is the screen the waiter is looking at.

**And the shape generalises.** The corpus has now found, in this one file, **three separate instances of the same structural fact**: money is computed in more than one place (465), and derived in more than one place (480, 548). **Each was found by a different instrument — a float-precision probe, a stale-closure probe, a DOM-write-set probe.** **None of the three was found by reading the file.** The file is 719 lines and it is shipped, and it still hides three defects from careful reading. **This one is the cheapest for the guest to catch**, and therefore the one most likely to be caught by one.

## Evidence

All measurements taken **by the parent on 2026-11-29**, from the shipped tree. Reproduce with
`/opt/data/le31-brainstorm-2026-11-29-scripts/probe_panel_billmodal.py`.

| claim | how it was measured | number |
|---|---|---|
| `index.html` is the shipped surface | `backend/app/main.py` lines 59–62 mount it at `/` | 31,096 bytes / 719 lines |
| the three figures disagree | shipped rendering expressions executed verbatim under `node` v22.22.3 | **3 of 8 carts** |
| the failing carts | same | `0.45×1` (0.45/0.05/0.49 vs 0.50), `2.35×1` (2.35/0.24/2.58 vs 2.59), `4.75×1` (4.75/0.48/5.22 vs 5.23) |
| the mechanism | the disagreement occurs exactly when `subtotal × 0.10` lands on a half-cent | `0.045`, `0.235`, `0.475` |
| no corpus owner | grep over `features/` + `specs/` for *"add up"*, *"do not add"*, *"three figures"*, *"sum of the displayed"* | **0 feature contracts** |
| the tax literal is unchanged by this slice | read from the shipped file | `const tax = subtotal * 0.10;` — one literal, three sites (lines 568, 664, 683) |
