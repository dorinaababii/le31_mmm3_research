# Feature 548 — The order panel writes the bill modal's due amount: two surfaces share one element

> **Pick A of Daily Brainstorm 2026-11-29 (the 112th daily-brainstorm pass).** **FIRST-PARTY, read from LE31's own shipped surface and proved by EXECUTION under `node` on 2026-11-29.**
>
> `index.html` — the shipped waiter surface, **31,096 bytes / 719 lines**, mounted at `/` by `backend/app/main.py` lines 59–62:
> ```python
> _STATIC_DIR = _REPO_ROOT / "index.html"
> if _STATIC_DIR.exists():
>     app.mount("/", StaticFiles(directory=str(_STATIC_DIR.parent), html=True), name="ui")
> ```
>
> **⭐ TWO FUNCTIONS WRITE THE SAME DOM ELEMENT, AND NEITHER OWNS IT.** `bill-due` is written by `renderOrder()` **and** by the bill modal's open handler. Executed on 2026-11-29:
> ```
> renderOrder writes:      ['bill-due', 't-subtotal', 't-tax', 't-total', 'visit-title']
> btn-bill handler writes: ['bill-due', 'bill-tip', 'inp-method', 'inp-paid']
> SHARED elements:         ['bill-due']
> ```
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped file read; the two handler bodies extracted by brace-matching from that file; the shared write proven by executing the shipped lines under `node` v22.22.3; the negative control run).

## Goal

Make **one element have one writer**.

`bill-due` is the element the waiter reads as *"Total due: **X** €"* (markup line 417). Today it is written by two independent functions that compute the same quantity from the same state — the standing order panel and the bill modal. Whichever ran last wins, and **nothing in the code, and nothing in the corpus, says which one that is.**

Concretely:

1. **A single owner for `bill-due`.** Either the panel writes it and the modal reads it, or the modal writes it and the panel does not — **exactly one, not both.**
2. **An assertion** that fails when a second writer appears, so the property cannot silently regress.
3. **A recorded decision** on which surface is authoritative, with the waiter's reading in mind.

**The single sentence this feature exists to make true:** *an element that two surfaces write is not a shared element — it is a race that resolves by call order.*

## Scope

**In scope (v1):**

- **One writer for `bill-due`.** ⭐ **The implementer chooses which surface keeps it** and **records the choice** in this contract's *Implementation steps*. **Exactly one mechanism, not both.**
- **A regression assertion** that enumerates the DOM ids each shipped handler writes and fails if any id is written by more than one handler.
- **A recorded statement** of which surface is authoritative for the due amount, and why.

**Out of scope (v1):**

- **The money arithmetic.** Features **465 / 408 / 481 / 410**. This slice is about *who writes which element*, not about how a number is computed.
- **The displayed-vs-recorded tip divergence.** That is **feature 480** — a different defect in a different pair of call sites (the modal's open handler vs the modal's confirm handler). **See *Open questions* 1 — this is the neighbour whose wording must not be confused with this defect.**
- **The three figures not adding up.** That is **feature 549**, filed by the same pass. **Different rule, same file, same PR is fine.**
- **Any Python file, any endpoint, any schema change, any migration, any new dependency.**
- **Any change to `MOCK_MENU`, `MOCK_TABLES` or `state`'s fixture values.**
- **Replacing `index.html` with a built frontend.** §3.1 fixes the waiter UI as vanilla HTML + JS, no build step.

## Description

### The defect, as read on 2026-11-29

**Shape (a) — the element is shared.** `index.html` markup line 417 declares one element:

```html
<p style="color:var(--fg-muted); margin: 0 0 8px;">Total due: <strong id="bill-due">0.00 €</strong></p>
```

The parent extracted the two handler bodies **by brace-matching from the shipped file** — not from a description — and enumerated every `getElementById(...).textContent =` / `.value =` assignment in each:

| handler | line | writes |
|---|---|---|
| `renderOrder()` | 544 | `bill-due`, `t-subtotal`, `t-tax`, `t-total`, `visit-title` |
| `btn-bill` click handler | 661 | `bill-due`, `bill-tip`, `inp-method`, `inp-paid` |

**`bill-due` is the only id in the intersection.** Every other id has exactly one writer.

**Shape (b) — the two writers compute the same number from the same state, so the disagreement is invisible.** Both lines are the same expression:

```javascript
document.getElementById('bill-due').textContent  = (subtotal + tax).toFixed(2) + ' €';   // renderOrder, line 572
document.getElementById('bill-due').textContent = (subtotal + tax).toFixed(2) + ' €';   // btn-bill handler, line 665
```

Both reduce `state.visit.items` the same way and apply the same literal `0.10`. **So today the two writes agree — and that is exactly what makes the defect dangerous.** The two writers are coupled by coincidence, not by contract. A change to either one (a different tax rate, a different rounding, a different subtotal source) makes them disagree, and **there is no assertion anywhere that would notice**, because the corpus records no owner for the element.

**Shape (c) — the execution proof, and the negative control.** The parent's probe evaluated the shipped lines verbatim under `node` v22.22.3 with a DOM stub whose `getElementById` **caches by id** (the stub-bug class 1 trap):

```
after renderOrder(): {"t_subtotal": "2.35 €", "t_tax": "0.24 €", "t_total": "2.58 €", "bill_due": "2.58 €"}
NEGATIVE CONTROL (bill-due line removed): {"bill_due": ""}
```

`renderOrder()` **wrote the bill modal's element**. With that one line removed, the element stays empty. **The assertion is load-bearing: it was proved by making it fail.**

**Shape (d) — the two surfaces are not even open at the same time, which is what makes the ordering accidental.** The bill modal is opened by the `btn-bill` click handler; the standing order panel is rendered by `renderOrder()`, which runs on the order-changing paths. **The modal is a modal** — the panel is behind it. So the write that lands last is decided by **which user action happened last**, and a render triggered while the modal is open (a `renderOrder()` from any path that touches the order) **overwrites the modal's due amount with the panel's**.

**Shape (e) — the corpus records no owner.** A corpus-wide grep over all feature contracts and HANDOFFs:

- `bill-due` → **3 hits in feature 480**, 1 in feature 465, 1 in a HANDOFF. **No feature names `renderOrder` as a writer of `bill-due`.**
- `t-subtotal` → **3 hits, and all three are in a HANDOFF** (`le31-the-billed-floor-card-dereferences-an-absent-subtotal-and-crashes-HANDOFF.md`). **Zero feature contracts name it.**
- `renderOrder` → 8 hits in feature **502**, 3 in **476**, 2 in **483**, 1 each in **526** and **516**. **Every one of those is about the *order line list*, not about the money elements.** 502's own subject is *"removes an order line and records nothing"*; 476's is *"adds a dish to a line the kitchen has already served"*; 483's is *"the Fire mains button fires every `new` line"*. **None of them owns the panel's money write, and none of them mentions `bill-due` at all.**

**Shape (f) — the surface the defect lives on is the SHIPPED one.** `backend/app/main.py` mounts `index.html` at `/`. The charter's P0 acceptance criteria are judged against it. **This is not a mock-up in a folder; it is what the owner loads.**

### Why this is a `build` and not a `defer`

The defect is **present and machine-checkable today**: the intersection of the two handlers' write sets is exactly `['bill-due']`, and executing the shipped line fills the element. **The fix is small — give the element one writer — and the assertion is a few lines.** No charter question is opened: §3.1 already fixes the waiter UI as a single vanilla HTML surface, so **two surfaces writing one element is a defect in the implementation, not a product choice awaiting an owner.**

## Data model

**No data model changes. No schema changes. No new tables. No migrations.**

The artifact is a **single-owner rule plus an assertion**:

```
index.html
  ONE of:
    (a) renderOrder() stops writing 'bill-due'   <- the panel's own ids are t-subtotal/t-tax/t-total
    (b) the btn-bill handler stops writing 'bill-due' and reads the panel's value
  + an assertion that enumerates write-sets per handler and fails on any id
    written by more than one handler
```

⭐ **The implementer records which of (a) or (b) was chosen, in *Implementation steps*, and states the consequence for the waiter's reading.**

## Implementation steps

1. **Enumerate the write-sets.** Extract, for every shipped handler in `index.html`, the set of DOM ids it assigns to. Record the table in this contract's *Implementation steps* — it is the inventory the assertion is built from, and it is the artefact that makes the defect visible to a reader.
2. **Decide the single owner of `bill-due`.** ⭐ **The implementer picks (a) or (b) and states it.** ⭐ **Default if undecided: (a)** — `renderOrder()` stops writing `bill-due`, and the bill modal owns it. *Rationale: the modal is the surface the waiter is looking at when they read a due amount, and the modal's value is the one that is confirmed into `state.bills` (line 688).* **The implementer must state whether the choice changes what the waiter sees in the panel.**
3. **Remove the second write.** One line. ⭐ **Do not change the arithmetic** — features **465 / 408 / 481** own that. This slice removes a write, it does not change what is written.
4. **Add the single-writer assertion.** A test that parses `index.html`, extracts each handler's write-set by the same method the parent used (brace-matching, then the `getElementById(...).textContent =` / `.value =` pattern), and **fails if any id appears in more than one handler's write-set**. ⭐ **The assertion must parse the shipped file — it must not import a hand-maintained list**, or it will pass on a file that has since grown a second writer.
5. **Add a regression test for the removed write.** If (a) was chosen: assert that after `renderOrder()`, `bill-due` is **unchanged** from its value before the call. ⭐ **The assertion must be shown to fail against the pre-fix file** — the parent ran this negative control on 2026-11-29 and it flipped the element from `"2.58 €"` to `""`.
6. **Record the decision.** Add the chosen owner and the reasoning to this contract's *Implementation steps*, and to the HANDOFF's *Adjacent work* section if the choice affects features 465 / 480 / 549.

## Telegram interaction

**None.** This slice touches the waiter's browser surface only. The cook bot is unaffected.

## Dependencies

- **Feature 465** — the money arithmetic and the integer-cents representation. **Adjacent, and a warning rather than a dependency:** 465 owns *how* a number is computed; this slice owns *which handler writes which element*. **If 465 lands first, the arithmetic changes and this slice's assertion must still hold.**
- **Feature 480** — the displayed-vs-recorded tip divergence **inside the bill modal**. ⭐ **This is the neighbour whose wording must not be confused with this defect.** 480 owns the modal's two call sites; **this slice owns the modal's element being written from *outside* the modal.**
- **Feature 549** — the three displayed figures not adding up. **Filed by the same pass.** **Different rule; same file; same PR is fine.**
- **Feature 502** — the shipped waiter screen removes an order line. 502 owns the *order line list*; **it does not own the panel's money elements.**
- **Features 465 / 408 / 481 / 410** — the money rules. **Not touched.**
- **Feature 467** — the fixture↔API drift check. **Not touched.**

## Open questions

**These are decisions LE31 has not made.** They are recorded here, and the HANDOFF says which one the implementation must pick a default for.

1. **Which surface is authoritative for the due amount — the standing order panel or the bill modal?** The recommendation is **the bill modal** (the waiter is reading a *due* amount in the context of settling). **Recorded, not decided.**
2. **Should the panel display a due amount at all?** The panel shows `t-subtotal`, `t-tax` and `t-total`; the modal shows `bill-due` and `bill-tip`. **The panel's `t-total` and the modal's `bill-due` are the same quantity under two names** — and the corpus records no rule that says so. **Recorded default: both stay; the single-writer rule applies to `bill-due` only.** The implementer records the choice.
3. **Should the assertion cover the whole file or only the money elements?** The recommendation is **the whole file** — the defect's shape is general (an id written by two handlers), and a narrow assertion would miss the next instance. **Recorded default: the whole file, with the money elements named in the failure message.**
4. **Does a `renderOrder()` triggered while the modal is open exist today?** The parent did **not** find such a path, and says so plainly: **the two writes do not demonstrably interleave today.** The defect is the *shared ownership*, which is latent. **Recorded as a deliberate non-action** — the fix is the ownership rule, and the fix does not depend on a race being demonstrated.

## Why this matters

LE31's waiter UI is one HTML file that the owner loads and that the charter judges. **In that file, one label — "Total due" — is bound to an element that two different functions write.** Today the two writers happen to agree, because they were copy-pasted from one another. **That is the only thing standing between the shipped surface and a waiter reading a due amount that was computed somewhere else, at a different moment, from a different state** — which is precisely the defect shape that feature 480 already found *once* in this same file, between two *other* call sites.

**The two facts together are the argument.** Feature 480 found that the modal's *displayed* tip and *recorded* tip differ by €4.40 — **two call sites, two moments, one number shown and another recorded.** Feature 548 finds that the modal's *due amount* is also written from *outside* the modal — **two surfaces, one element.** **The corpus has now twice been surprised by the same structural fact about this file: it computes and displays money in more than one place.** The fix for 480 was to make the modal's two call sites agree. **The fix for 548 is to make sure there is only one place at all.**

**A shared element is not a maintenance burden; it is an unstated protocol.** Nothing in LE31 says "`bill-due` belongs to the modal". Everything says it by accident. The next person who adds a third writer — or moves a rounding rule — inherits a defect nobody wrote down.

## Evidence

All measurements taken **by the parent on 2026-11-29**, from the shipped tree. Reproduce with
`/opt/data/le31-brainstorm-2026-11-29-scripts/probe_panel_billmodal.py`.

| claim | how it was measured | number |
|---|---|---|
| `index.html` is the shipped surface | `backend/app/main.py` lines 59–62 mount it at `/` | 31,096 bytes / 719 lines |
| two writers, one shared id | handler bodies extracted by brace-matching from the shipped file; write-sets enumerated | intersection = `['bill-due']` |
| `renderOrder` writes `bill-due` | shipped lines executed under `node` v22.22.3, DOM stub caching by id | `bill_due` = `"2.58 €"` |
| the assertion is load-bearing | same lines with the `bill-due` write removed | `bill_due` = `""` |
| no corpus owner | grep over `features/` + `specs/` for `bill-due`, `t-subtotal`, `renderOrder` | `bill-due` 5 files, `t-subtotal` **0 contracts**, `renderOrder` 12 files — **none owning this write** |
| `t-subtotal` is unowned vocabulary | grep split into contracts vs HANDOFFs | contracts **0**, HANDOFFs **1** |
