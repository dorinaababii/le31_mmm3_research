# le31-the-three-money-figures-the-waiter-screen-shows-do-not-add-up-first-party-the-panel-rounds-the-tax-and-the-total-separately-so-subtotal-plus-tax-is-not-the-total-it-displays-v1-displayed-figures-add-up — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/549-le31-the-three-money-figures-the-waiter-screen-shows-do-not-add-up-first-party-the-panel-rounds-the-tax-and-the-total-separately-so-subtotal-plus-tax-is-not-the-total-it-displays-v1-displayed-figures-add-up.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `549`
- Slug: `le31-the-three-money-figures-the-waiter-screen-shows-do-not-add-up-first-party-the-panel-rounds-the-tax-and-the-total-separately-so-subtotal-plus-tax-is-not-the-total-it-displays-v1-displayed-figures-add-up`
- Contract file: `features/549-le31-the-three-money-figures-the-waiter-screen-shows-do-not-add-up-first-party-the-panel-rounds-the-tax-and-the-total-separately-so-subtotal-plus-tax-is-not-the-total-it-displays-v1-displayed-figures-add-up.md`
- Bucket: **v1**
- Linear parent: **see *Linear status* below.**
- Linear sub-issue: **see *Linear status* below.** **Label `Feature`; project `le31 Research` (P-HMM-1).**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**This slice is about the DISPLAYED FIGURES AGREEING WITH EACH OTHER — not about how money is computed.**

`index.html` is the shipped waiter surface: `backend/app/main.py` lines 59–62 mount it at `/`. It is **31,096 bytes / 719 lines**.

**The panel displays three figures — Subtotal, Tax, Total — and for some carts they do not add up.** Measured on 2026-11-29 by executing the shipped rendering expressions verbatim under `node` v22.22.3:

```
0.45 x 1   shown subtotal=0.45 €  shown tax=0.05 €  shown total=0.49 €  | 0.45 + 0.05 = 0.50  *** DISAGREE ***
2.35 x 1   shown subtotal=2.35 €  shown tax=0.24 €  shown total=2.58 €  | 2.35 + 0.24 = 2.59  *** DISAGREE ***
4.75 x 1   shown subtotal=4.75 €  shown tax=0.48 €  shown total=5.22 €  | 4.75 + 0.48 = 5.23  *** DISAGREE ***
```

**3 of 8 tested carts disagree.** The mechanism is exact: the disagreement occurs when `subtotal × 0.10` lands on a **half-cent** (`0.045`, `0.235`, `0.475`). `toFixed(2)` rounds the tax up while `(subtotal + tax)` — the same quantity through a different path — rounds a cent lower.

⭐ **THE SINGLE MOST IMPORTANT DISTINCTION IN THIS SLICE:**

| defect | owner | what is wrong |
|---|---|---|
| money is computed in **JavaScript floats** | feature **465** | the **representation** |
| the tax rate is a **literal** no setting can change | feature **481** | where the **rate** lives |
| the modal shows one tip and records another | feature **480** | **two call sites**, two moments |
| the panel writes the modal's element | feature **548** | **two surfaces**, one element |
| **the three displayed figures do not add up** | **THIS SLICE** | **three roundings**, one screen |

**⭐ DO NOT REPLACE THE ARITHMETIC.** This slice does **not** convert to integer cents, does **not** change `toFixed`'s mode, does **not** change the tax rate, and does **not** change `subtotal`'s computation. **It reduces the NUMBER OF ROUNDING POINTS from three to one.** ⭐ **If you find yourself editing `const tax = subtotal * 0.10;`, you are doing feature 481's and 465's work — stop.**

**The single sentence this feature exists to make true:** *three numbers on one screen that do not add up are not three numbers — they are two numbers and a guess.*

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own shipped surface**: the three rendering lines were extracted from `index.html` and executed **verbatim** under `node` v22.22.3, and the three displayed strings were compared against each other. **3 of 8 carts disagree.**

**Confidence: high** for the defect (the probe is re-runnable; the failing carts are named in the contract). **INFERRED for priority** — the affected carts are the minority of the price space, but the failing inputs are **ordinary prices**, not pathological ones.

**The finding shapes present:** contradiction (the screen prints a total that is not the sum of the two figures printed above it), and omission (no assertion anywhere that the three figures agree).

## Mandatory LE31 skill list (load these first)

External coding agent MUST load before starting:

1. `le31-conventions` (project invariants + the seven-check gate).
2. `le31-v1-feature-pattern` (canonical contract shape + slicing rules).
3. `le31-handoff-spec` (frozen-contract discipline; mirror contract back).
4. `le31-daily-research` (this pick came from the daily brainstorm job).
5. `le31-feature-pipeline` (so the agent understands how this slice will be sequenced after it ships).

If the destination repo does not yet ship these skills, request them from the research-side Hermes instance before writing code.

## Files the slice touches

- `index.html` — **one line changed** in `renderOrder()`. ⭐ **Nothing else in the file changes.**
- `backend/tests/test_shipped_displayed_figures_add_up.py` (NEW) — the regression test.

**Do NOT touch:** any `.py` file under `backend/app/`, any endpoint, any router, any schema, `MOCK_MENU`, `MOCK_TABLES`, `state`'s fixture values, `PROJECT_CHARTER.md`.

**Do NOT add:** an integer-cents helper (feature **465**), a money module, a second tax-rate constant, a rounding-mode setting (feature **408**), a second place where the total is computed.

## Endpoints and contracts added

**None.** This slice changes **what the shipped screen displays**, not what the API exposes.

## Telegram interaction

**None.** The cook bot is unaffected.

## Verification protocol (end-to-end acceptance path)

1. **Pre-flight**: load all five mandatory LE31 skills; confirm the contract file matches the frozen identifiers above; confirm features **465 / 480 / 481 / 548**'s status and sequence accordingly.
2. **⭐ THE FAILING TEST FIRST.** Write the regression test **before** the fix and **watch it fail** against the current `index.html`. The parent's measured failing cart on 2026-11-29: **`[{unit_price: 2.35, qty: 1}]` displays `2.35 / 0.24 / 2.58`.** The assertion is `parseFloat(shown_subtotal) + parseFloat(shown_tax) === parseFloat(shown_total)`.
3. **⭐ THE NEGATIVE CONTROL — the test must have failed.** A test that has never failed has not been tested. Record the failure output in the PR description.
4. **The general sweep, not three carts.** ⭐ **Sweep every two-decimal price in cents from `0.01` to `99.99`** and assert the identity for each. **Three hard-coded carts are a sample; the property is universal.** The parent's 8-cart sweep is the *baseline*, not the test.
5. **The five passing carts must still pass.** The parent's measured consistent carts: `3.55×1`, `1.25×1`, `8.65×1`, `6.15×1`, `0.45×2`. ⭐ **A change that breaks any of these is not a fix — it moved the error.**
6. **The choice is recorded.** ⭐ **Confirm the contract's *Implementation steps* names which figure is derived** — (a) the total, or (b) the tax — and that the shipped code matches that choice. ⭐ **Default is (a).**
7. **The modal's tip is unchanged.** The modal derives `tip = paid - (subtotal + tax)` from the same float. ⭐ **This slice does not change the modal's arithmetic** — but the implementer must state explicitly in the PR whether the panel's choice changes what the modal *records*, and record the answer in the contract's *Open questions*.
8. **Regression** — features 465, 480, 481, 548 must be unaffected. ⭐ **Note for 548:** it changes *which handler writes* `bill-due`; **this slice changes what `renderOrder` writes into `t-total`** — the two must both hold.

## Rollback / feature-removal path

- Restore the single changed line in `index.html`.
- Remove `backend/tests/test_shipped_displayed_figures_add_up.py`.
- **No data loss:** no schema, no table, no column, no stored value.
- **No migration:** the change is in a browser file.

## What remains safe if removed

- The three figures may again contradict each other — **which is the defect.** Do not describe the removal as neutral.
- **The arithmetic still works** — the numbers are still computed, they are just not mutually consistent on screen.

## Adjacent work (recorded, NOT picked)

- **The float arithmetic** — feature **465**. **Not picked.** ⭐ **This slice must land independently.** The disagreement survives exact decimal arithmetic, because it is caused by rounding a tax and a total independently.
- **The tax rate is a literal** — feature **481**. **Not picked.** The literal `0.10` stays exactly where it is.
- **The tax rate has no home** — feature **408**. **Not picked.** **Note for 408:** the rounding-mode default recorded there is `Math.round` (half-up); the shipped code uses `toFixed(2)`. ⭐ **This slice does not change the mode** — but the implementer records whether the two agree.
- **The displayed-vs-recorded tip divergence** — feature **480**. **Not picked.**
- **The shared `bill-due` element** — feature **548**, filed by the same pass. **Not picked here** (different rule; same file, same PR is fine). ⭐ **If 548 lands first, re-run this slice's test — 548 changes the same function.**
- **The two money-rule sources** — feature **410**. **Not picked.**
- **The fixture↔API drift check** — feature **467**. **Not picked.**
