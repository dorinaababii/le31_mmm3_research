# le31-the-order-panel-writes-the-bill-modals-due-amount-two-surfaces-share-one-element-first-party-the-shipped-mock-up-renders-the-standing-order-panel-into-the-bill-modals-own-element-v1-panel-bill-modal-element-ownership — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/548-le31-the-order-panel-writes-the-bill-modals-due-amount-two-surfaces-share-one-element-first-party-the-shipped-mock-up-renders-the-standing-order-panel-into-the-bill-modals-own-element-v1-panel-bill-modal-element-ownership.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `548`
- Slug: `le31-the-order-panel-writes-the-bill-modals-due-amount-two-surfaces-share-one-element-first-party-the-shipped-mock-up-renders-the-standing-order-panel-into-the-bill-modals-own-element-v1-panel-bill-modal-element-ownership`
- Contract file: `features/548-le31-the-order-panel-writes-the-bill-modals-due-amount-two-surfaces-share-one-element-first-party-the-shipped-mock-up-renders-the-standing-order-panel-into-the-bill-modals-own-element-v1-panel-bill-modal-element-ownership.md`
- Bucket: **v1**
- Linear parent: **see *Linear status* below.**
- Linear sub-issue: **see *Linear status* below.** **Label `Feature`; project `le31 Research` (P-HMM-1).**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**This slice is about WHO WRITES WHICH ELEMENT — not about what a number is.**

`index.html` is the shipped waiter surface: `backend/app/main.py` lines 59–62 mount it at `/`. It is **31,096 bytes / 719 lines**, and the charter's P0 acceptance criteria are judged against it.

**Two functions write the same DOM element, and neither owns it.** Measured on 2026-11-29 by extracting both handler bodies from the shipped file by brace-matching:

| handler | line | writes |
|---|---|---|
| `renderOrder()` | 544 | `bill-due`, `t-subtotal`, `t-tax`, `t-total`, `visit-title` |
| `btn-bill` click handler | 661 | `bill-due`, `bill-tip`, `inp-method`, `inp-paid` |

**`bill-due` is the only id in the intersection.** The element is labelled *"Total due"* in the markup (line 417).

**Three things must not be confused with this, and each has a different owner:**

| defect | owner | what is wrong |
|---|---|---|
| the modal's **displayed** tip vs its **recorded** tip | feature **480** | two call sites **inside** the modal, two moments |
| the modal's due element written from **outside** the modal | **THIS SLICE** | two **surfaces**, one element |
| the three displayed figures not adding up | feature **549** | three roundings, one screen |

⭐ **Feature 480's own words, verbatim, are the distinction:** 480 owns *"the tip"* — the displayed-vs-recorded divergence between the modal's open handler and its confirm handler. **This slice owns a different pair entirely: the modal's element and the panel's function.**

**The single sentence this feature exists to make true:** *an element that two surfaces write is not a shared element — it is a race that resolves by call order.*

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution against LE31's own shipped surface**: the two handler bodies were extracted from `index.html` by brace-matching and their write-sets enumerated; the shared id was confirmed to be exactly `['bill-due']`; and the shipped lines were then executed **verbatim** under `node` v22.22.3 with a DOM stub whose `getElementById` **caches by id**:

```
after renderOrder(): {"t_subtotal": "2.35 €", "t_tax": "0.24 €", "t_total": "2.58 €", "bill_due": "2.58 €"}
NEGATIVE CONTROL (bill-due line removed): {"bill_due": ""}
```

⭐ **The negative control is the load-bearing part:** with the single `bill-due` line removed, the element stays empty. **The assertion was proved by making it fail.**

**Confidence: high** for the defect (the probe is re-runnable; the numbers are in the contract). **INFERRED for priority** — the two writers compute the same quantity from the same state today, so **the defect is latent**: it is shared *ownership*, not a demonstrated disagreement. ⭐ **Do not describe it as a live mis-display** — it is not, today.

**The finding shapes present:** omission (no single-owner rule where one is needed), unenforced mechanism (a convention that two functions happen to follow and that nothing checks), and contradiction (the same element bound to two different surfaces).

## Mandatory LE31 skill list (load these first)

External coding agent MUST load before starting:

1. `le31-conventions` (project invariants + the seven-check gate).
2. `le31-v1-feature-pattern` (canonical contract shape + slicing rules).
3. `le31-handoff-spec` (frozen-contract discipline; mirror contract back).
4. `le31-daily-research` (this pick came from the daily brainstorm job).
5. `le31-feature-pipeline` (so the agent understands how this slice will be sequenced after it ships).

If the destination repo does not yet ship these skills, request them from the research-side Hermes instance before writing code.

## Files the slice touches

- `index.html` — **one line removed** (or, per *Implementation steps* 2, one write redirected). ⭐ **Nothing else in the file changes.**
- `backend/tests/test_shipped_dom_single_writer.py` (NEW) — the single-writer assertion.

**Do NOT touch:** any `.py` file under `backend/app/`, any endpoint, any router, any schema, `MOCK_MENU`, `MOCK_TABLES`, `state`'s fixture values, `PROJECT_CHARTER.md`.

**Do NOT add:** a build step or a bundler (§3.1 fixes the waiter UI as vanilla HTML + JS), a new element for the due amount, a shared helper module, a second place where the due amount is written.

## Endpoints and contracts added

**None.** This slice changes **who writes which element in the browser**, not what the API exposes.

## Telegram interaction

**None.** The cook bot is unaffected. The cook bot never sees the waiter screen.

## Verification protocol (end-to-end acceptance path)

1. **Pre-flight**: load all five mandatory LE31 skills; confirm the contract file matches the frozen identifiers above; confirm features **465 / 480 / 549**'s status and sequence accordingly.
2. **The write-set inventory** — this is the acceptance artefact. Parse `index.html`, extract every handler's write-set by the method the parent used (**brace-matching, then the `getElementById(...).textContent =` / `.value =` pattern**), and record the table in the contract's *Implementation steps*. ⭐ **The inventory must be produced from the shipped file, not from a hand-written list.**
3. **The single-writer assertion** — a test that fails if any DOM id appears in **more than one** handler's write-set. ⭐ **The test must parse the shipped file** — if it imports a hand-maintained id list, it will pass on a file that has since grown a second writer, and it will prove nothing.
4. **⭐ THE NEGATIVE CONTROL — run it.** Before the fix, the assertion **must fail** with `bill-due` named. After the fix, it must pass. ⭐ **A test that has never failed has not been tested.** The parent's measured pre-fix state on 2026-11-29: `bill-due` present in **two** write-sets.
5. **The removed write.** If *Implementation steps* 2 chose (a) — the default — then after `renderOrder()` runs, `bill-due` must be **unchanged** from its value before the call. ⭐ **The assertion must be shown to fail against the pre-fix file**; the parent's control run showed the element going from `"2.58 €"` to `""`.
6. **The regression sweep** — assert that every *other* id's write-set is unchanged by this slice, and that the panel still displays `t-subtotal`, `t-tax` and `t-total`.
7. **The waiter's reading** — open the shipped surface, seat a party, add a dish, and confirm the panel shows its three figures and the modal shows its due amount, with **exactly one** of the two surfaces writing `bill-due`.
8. **Regression** — features 465, 480, 502, 549 must be unaffected. **Note for 549:** it changes which of the three figures is derived; **this slice's assertion must still hold after 549 lands** — they touch the same function.

## Rollback / feature-removal path

- Restore the single removed line in `index.html`.
- Remove `backend/tests/test_shipped_dom_single_writer.py`.
- **No data loss:** no schema, no table, no column, no stored value.
- **No migration:** the change is in a browser file. **The rollback is exactly the forward change, inverted.**

## What remains safe if removed

- Two surfaces may again write one element — **which is the defect.** Do not describe the removal as neutral.
- **Nothing else regresses.** No API, no ledger, no ticket.

## Adjacent work (recorded, NOT picked)

- **The tax rate is a literal no server setting can change** — feature **481**. **Not picked.** This slice keeps the literal `0.10` exactly where it is.
- **The tax rate has no home** — feature **408**. **Not picked.**
- **The float arithmetic** — feature **465**. **Not picked.** ⭐ **This slice removes a write; it does not change what is written.**
- **The three figures not adding up** — feature **549**, filed by the same pass. **Not picked here** (different rule; same file, same PR is fine). ⭐ **If 549 lands first, re-run this slice's assertion before merging — 549 changes the same function.**
- **The panel's `t-total` and the modal's `bill-due` are the same quantity under two names** — recorded in the contract's *Open questions* 2. **Not picked:** this slice's default is that both stay, and only `bill-due` gets a single owner.
- **The fixture↔API drift check** — feature **467**. **Not picked.**
- **`Visit`, `Batch`, `Shift` timestamp ordering** — features 542 / 543 / 544. **Untouched.**
