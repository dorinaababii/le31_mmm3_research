# 601 — le31-the-waiter-screen-s-stock-counter-never-moves HANDOFF

> **Status: build.** This HANDOFF is a slice contract for the coding agent. **Implement it.**
>
> **FIRST-PARTY.** The defect is in LE31's own shipped `index.html`, proved by execution under `node` v22.22.3 on 2026-12-17. **No external artefact is involved and no external code is adopted.**

## 1. Active feature path

`features/601-le31-the-waiter-screen-s-stock-counter-never-moves.md`

Bucket: **v1 — Core MVP** (shipped waiter surface). Build verdict: **`build`** (first-party, execution-proven). Evidence class: **OBSERVED**. Confidence: **high** for the defect, **medium** for the demand.

**The single sentence this slice makes true:** *the number the waiter reads on the menu is the number that is true — and the waiter cannot order more than that number.*

**The one mechanism (and why the two consequences are one slice):** the shipped `addToOrder` never reads `item.stock`. That single missing read produces both the counter that never moves and the order that may exceed the stock. **Do not split this into two PRs.**

## 2. Seven-check feature gate verdict (per `le31-conventions/SKILL.md`)

| # | Check | Verdict |
|---|---|---|
| 1 | **Raison d'être / JTBD** | "When a **waiter** reads the waiter's menu screen to tell a guest what is available, the waiter wants **the number beside the price to be the number that is true** and wants to **be stopped when the kitchen has nothing left**, but **struggles because the shipped screen renders a fixture constant as a live count** — so the waiter reads *"18 left"*, orders a nineteenth portion, and the kitchen is told to make food that does not exist. **The charter's own P0 row 45 acceptance criterion is a sentence about this number**: *'order a tiramisu → stock goes 8 → 7'*, and on the shipped surface **the number does not move at all.**" **PASS** — a charter acceptance criterion fails today, proven by execution. |
| 2 | **Viability** | The owner can read the defect in **one sentence and one number**: *the tag says 18 before and 18 after two orders.* No code reading is required to believe it. **PASS.** |
| 3 | **Practicability and confidence** | One HTML file, no new dependency, no API, no schema, no migration. Confidence: **high** — the defect is proved by execution with two negative controls that fire. **PASS.** |
| 4 | **Conflict** | **No conflict with any filed feature.** Feature **475** owns the `stock === 0` *visibility* predicate and **explicitly kept** the tag for `stock > 0` dishes, **presuming it shows "the remaining count"** — that presumption is what this slice proves false, so **this slice is 475's sibling, not 475's replacement.** Features **374 / 471** own the server-side derivation and are untouched; feature **467** owns the fixture's content and is untouched. **PASS.** |
| 5 | **Outcome, appetite, scope** | The waiter screen shows a moving count and refuses an order past the count. **Estimated 1-3 hours.** Keep it fixed; cut scope if it grows. **PASS.** |
| 6 | **Cost to operational value** | **High.** This is the surface the charter's P0 acceptance criteria are judged against, and the criteria are already written about this number. **PASS.** |
| 7 | **Circuit breaker and reversibility** | **Fully reversible.** One HTML file; no schema, no migration, no data, no endpoint. Disable path: `git revert`. **PASS.** |

**Decision: `build`.**

## 3. Files to touch

- **`index.html`** — the ONLY file to change.
  - the `renderMenu` renderer (shipped lines 519-531) — the `${item.stock} left` tag;
  - the `addToOrder` function (shipped lines 536-540) — ⭐ **the missing read of `item.stock`**;
  - possibly one new small helper (the *"exactly one definition"* discipline feature **475** applied to availability).
- ⭐ **NOT `MOCK_MENU`.** The fixture is **read, never rewritten** — feature **467** owns the fixture's content. The `stock: 0` on Caesar Salad and the `stock: null` on the three drinks are the shipped facts this slice reads.
- ⭐ **NOT any file under `backend/`.** No Python, no model, no column, no endpoint, no migration, no dependency.

**Sibling files you must READ but must NOT edit:** `features/475-*.md` (the availability predicate — **reuse its definition, do not write a second one**), `features/374-*.md`, `features/471-*.md` (the server-side derivation), `features/397-*.md` (the server-side sold-out state), `features/467-*.md` (the fixture), `features/382-*.md` and `features/373-*.md` (the unresolved *exceeding-stock policy* — ⭐ **this slice's refusal is the surface-level answer and is recorded as this slice's choice, not as the corpus's settled policy**).

## 4. Verification protocol reference

**The regression check is the deliverable.** It must **fail on today's `index.html`** and pass on the fixed one.

**Reuse the parent's proven harness** — do not write a third DOM stub:

- `/opt/data/le31-brainstorm-2026-12-17-scripts/probe_stock_counter.py`
- `/opt/data/le31-brainstorm-2026-12-17-scripts/probe_order_past_stock.py`

Both extract the **shipped** function bodies from `index.html` by brace-matching (never re-typed), run them under `node` against a DOM stub whose **`innerHTML` setter clears `children`** and whose **`querySelector` is nesting-aware**, and read the observation **out of the rendered DOM**.

**Required assertions:**

1. **The counter moves.** Order a dish once; the rendered tag must read `N-1`.
2. **The order is refused past the count.** A dish with `stock: 6` must refuse the 7th unit.
3. ⭐ **NEGATIVE CONTROL — the harness can see a change.** Setting `item.stock = 7` and re-rendering must make the tag read `7`. ⭐ **Without this, a harness that never observes anything would pass.**
4. ⭐ **NEGATIVE CONTROL — the untracked state stays untracked.** A dish with `stock: null` must show **no tag** and must **not** be treated as zero. ⭐ **`|| 0` is forbidden — it collapses *untracked* into *sold out*.**
5. ⭐ **CONTROL — the order still happens.** A dish with plenty of stock must still be orderable, and the order line's quantity must be correct.
6. ⭐ **CONTROL — the observation channel works.** The tag must be readable on a dish that IS available, before and after.

**Also required:**

- ⭐ **Re-run the parent's two probes unchanged after the fix** and confirm the assertions flip: `rendered_stock_after` must differ from `rendered_stock_before`, and `ordered_qty_EXCEEDS_stock` must be `false`.
- ⭐ **A grep for `|| 0` on `stock`** — the `null`-vs-`0` collapse is the trap this slice's step 4 exists to prevent.
- ⭐ **Re-read feature 475's contract** before writing the predicate. ⭐ **If 475 has landed, your helper must be the SAME helper with one more answer, not a second predicate.** ⭐ **475's scope demands *"exactly one definition"* of the availability question and this slice must not create a second.**
- ⭐ **Do not add a `stock` field to a dish that lacks one.** ⭐ **The fixture is read, never rewritten (feature 467).**
- ⭐ **Do not touch the seat form, the capacity check, the bill modal, or the money arithmetic** (features 466 / 565 / 486 / 465 / 480 / 481).

## 5. Rollback path

- **Disable path:** `git revert` the single commit. ⭐ **There is no feature flag to add** — the change is one HTML file with no persistent effect.
- **Delete path:** `git revert`; there is nothing else to delete.
- **Migration/rollback cost:** ⭐ **zero.** No schema change, no `StockEntry` write, no `MenuItem` write, no data of any kind. ⭐ **The slice changes what the browser *displays* and what the browser *refuses*; it persists nothing.**

## 6. Mandatory LE31 skill list (per `le31-feature-pipeline/SKILL.md` step 5)

A coding agent starting this slice must have loaded:

1. `le31-conventions` — the seven-check gate and the *Definition of done*.
2. `le31-v1-feature-pattern` — the v1 contract and handoff shapes.
3. `le31-frontend` — ⭐ **the waiter's browser surface's conventions.** ⭐ **This is the only LE31 surface with no build step, and the change is to a plain HTML file.**
4. `le31-data` — ⭐ **to know what this slice must NOT touch.** ⭐ **This slice adds no column and writes no ledger; features 03 / 374 / 385 / 397 / 421 / 471 own the ledger.**
5. `le31-handoff-spec` — the slice-contract shape this file follows.
6. `le31-coding-agent-brief` — ⭐ **to produce the paste-in prompt from THIS contract.** ⭐ **Do not paste chat excerpts.**

**Verbatim from `le31-feature-pipeline/SKILL.md`:** *"The contract must be sufficient for the coding agent to start without asking."* ⭐ **Everything needed is above; if you find yourself asking a question, the answer is in `features/601-*.md` or in the features it lists as siblings.**
