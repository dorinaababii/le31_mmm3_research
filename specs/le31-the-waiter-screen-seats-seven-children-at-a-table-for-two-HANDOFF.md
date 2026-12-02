# le31-the-waiter-screen-seats-seven-children-at-a-table-for-two — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/565-le31-the-waiter-screen-seats-seven-children-at-a-table-for-two-and-prints-it-on-the-floor-card-the-shipped-seat-form-checks-the-adults-and-never-checks-the-children.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `565`
- Slug: `le31-the-waiter-screen-seats-seven-children-at-a-table-for-two`
- Contract file: `features/565-le31-the-waiter-screen-seats-seven-children-at-a-table-for-two-and-prints-it-on-the-floor-card-the-shipped-seat-form-checks-the-adults-and-never-checks-the-children.md`
- Bucket: **v1**
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; project `le31 Research` (P-HMM-1).**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**The shipped seat form guards two of the three party numbers and prints the result on the floor card.**

```javascript
// index.html, the seat handler — verbatim
const size = +document.getElementById('inp-party').value;
const adults = +document.getElementById('inp-adults').value;
const children = +document.getElementById('inp-children').value;
if (size < 1 || adults < 1) { alert('Need at least 1 adult.'); return; }
t.party = { size, adults, children };
```

**`children` is read and stored and never tested. The three numbers are never compared with each other.**

**Executed on 2026-12-02** (the shipped lines above, extracted **verbatim** and run under `node` v22.22.3). ⭐ **The third column is the exact string the floor card then prints:**

| input | accepted? | the floor card prints |
|---|---|---|
| size 2, adults 2, children 0 *(the shipped default)* | yes | `Party 2 (2A · 0C)` |
| size 2, adults 2, **children 5** | ⭐ **yes** | ⭐ **`Party 2 (2A · 5C)`** |
| size 2, adults 1, **children 4** | ⭐ **yes** | ⭐ **`Party 2 (1A · 4C)`** |
| size 2, **adults 9**, children 0 | ⭐ **yes** | ⭐ **`Party 2 (9A · 0C)`** |
| size 2, adults 2, **children −3** | ⭐ **yes** | ⭐ **`Party 2 (2A · -3C)`** |
| size 1, adults 1, **children 20** | ⭐ **yes** | ⭐ **`Party 1 (1A · 20C)`** |
| size 2, **adults −1**, children 0 | no | — |
| size 0, adults 2, children 0 | no | — |

**⭐ THE SHIPPED FILE NEVER COMPARES THE THREE NUMBERS.** `/size\s*===?\s*.*adults/` → **0 hits**; `/adults\s*\+\s*children/` → **0 hits**; `/\.size\s*[<>=!]+/` → **0 hits**; the one `/children\s*[<>=!]+/` hit is **the read**, `const children = +document.getElementById('inp-children').value;` — **not a comparison.**

**⭐ AND THE SCREEN THAT PRINTS IT IS THE SAME SCREEN** — `index.html:491` (the floor card) and `index.html:545` (the visit header). **A party of one and twenty children is printed on a card that faces the dining room.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `build`.** Bucket: **v1**.

**Evidence precondition: OBSERVED** — proved by **execution of the shipped file's own lines** under `node` v22.22.3: the handler was extracted **verbatim by regex** from `index.html` and executed; the resulting card text was computed from the shipped template.

**The re-runnable probe is `/opt/data/le31-brainstorm-2026-12-02-scripts/probe_surface_party.py`.**

**Confidence: high** for the defect (re-runnable; the executed output is in the contract). **INFERRED for priority** — the screen is a mock-up and the API is the authority, so **nothing corrupts a real database today**. ⭐ **But the screen is the SPECIFICATION of what the waiter will do**, and the corpus has already filed one slice against exactly this shape (feature 466: *"the shipped mock-up's `Adults` field allows 0"*).

**The finding shapes present:** **undefined term** (shape d — *"a party of two"* is not derivable from three unchecked numbers), **omission** (shape b — `children` is read, stored and never checked), the **"written rule and a mechanism that cannot carry it"** shape (the API's rule exists; the screen's does not), and ⭐ **the surface-disagreement shape the corpus has seen once already (feature 466).**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-frontend/SKILL.md` — the frontend conventions and the shipped surface's rules.
3. `skills/le31-backend/SKILL.md` — the API's rules, so the two layers agree.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

**Read `features/466-le31-the-seat-form-accepts-a-party-the-api-will-refuse-…md` BEFORE implementing** — ⭐ **it is the closest neighbour and it owns the `min`/`max` attributes and the shared source of truth they come from.** **And read `features/423-le31-party-composition-…md`** — it owns the API's rule and its *Open questions* 1 and 4 are the source of the non-negativity half and the message wording. **And read `features/486-le31-the-shipped-seat-handler-seats-a-party-of-12-…md`** — it owns the capacity check **in the same handler**, and the two must coexist in a stated order.

## Files the slice touches

- **`index.html`** — ⭐ **the seat handler only** (the two new checks), and ⭐ **the `Children` input's `min` attribute** — ⭐ **and only if feature 466 has not already established a shared source of truth for the bounds; if 466 HAS landed, extend 466's mechanism rather than hard-coding a second one.**
- **Tests** — a regression check that **executes the extracted shipped handler** (not a string grep), including the **negative control**.

**⚠️ Do NOT touch `MOCK_TABLES` or `MOCK_MENU`.** ⭐ **Feature 475's rule** (*"Do not touch `MOCK_MENU`"*) and, in this case, **the shipped fixtures already add up** — `T2` 4=3+1, `T3` 2=2+0, `T4` 5=5+0, `P2` 6=4+2. **There is no fixture to fix.**

**⚠️ Do NOT touch the floor card's template.** ⭐ **The card is the WITNESS, not the defect.**

**⚠️ Do NOT touch `backend/app/models.py`.** ⭐ **The database-level party triple is feature 563, filed by this same pass.** **Do NOT touch `backend/app/routers/tables.py`** — ⭐ **the API is the authority and it is already correct (feature 423); this slice changes no Python file.**

**NOT touched:** every other part of `index.html` (the form's visual design, its layout, the three views, the other modal, the card templates), `features/08-index-mockup.md`'s visual spec, `backend/app/models.py`, `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, and every file outside the list above.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**. It adds a browser-side check and a test.

**The refusal is part of the contract:** the message the waiter sees must name the three numbers, ⭐ **and must match the message the API would have returned** (feature 466's requirement).

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A party composition is a fact about the table, not a kitchen instruction** — the cook does not need to know how many children are at table 4.

## Verification protocol (end-to-end acceptance path)

**Re-run the probe first.** `/opt/data/le31-brainstorm-2026-12-02-scripts/probe_surface_party.py`. **Before the fix it prints `children > size  accepted  {"size":2,"adults":2,"children":5}  False  Party 2 (2A · 5C)` and `children negative  accepted  {"size":2,"adults":2,"children":-3}  False  Party 2 (2A · -3C)`.** After the fix, the same probe must show those cases **refused**.

**The negative control is load-bearing.** A test that asserts *"the seat form refuses a party whose numbers do not add up"* **must fail** when the new check is removed — comment it out and watch the test go red. ⭐ **A test that only greps for a string is not enough: the defect is BEHAVIOURAL, so the test must EXECUTE the handler.** ⭐ **And the negative control must run the SAME checker as the positive path.**

The assertions, in order:

1. size 2, adults 2, children 0 → **ACCEPTED**, and the card prints `Party 2 (2A · 0C)`.
2. size 2, adults 2, children 5 → **REFUSED**, and **the mock table's `party` is NOT written**.
3. size 2, adults 1, children 4 → **REFUSED**.
4. size 2, adults 9, children 0 → **REFUSED**.
5. ⭐ size 2, adults 2, children **−3** → **REFUSED** ⭐ **— this is the case that PASSES the equality rule alone and is the reason the non-negativity check is required.**
6. ⭐ size 2, adults **4**, children **−2** → **REFUSED** ⭐ **— the case feature 423's *Open questions* 1 names verbatim: it sums to 2 and describes FOUR adults at a two-top.**
7. size 1, adults 1, children 20 → **REFUSED**.
8. ⭐ size 2, adults **−1**, children 0 → **REFUSED** (the existing `adults < 1` check — unchanged).
9. ⭐ size 0, adults 2, children 0 → **REFUSED** (the existing `size < 1` check — unchanged, and ⭐ **the contract forbids changing it**).
10. ⭐ **The mock table's `party` is unchanged after every refusal** — ⭐ **the check must run BEFORE `t.party = { size, adults, children };`**, or the impossible party is stored and only the message is withheld.
11. ⭐ **The `MOCK_TABLES` fixture is byte-identical** — `git diff index.html` shows no change to the fixture block.

**⚠️ THE ORDER OF THE CHECKS IS PART OF THE CONTRACT.** The existing `size < 1 || adults < 1` check stays **first**, so its existing message (`'Need at least 1 adult.'`) is unchanged. The two new checks come **after** it, because their message names different numbers.

**⚠️ THE INTERACTION WITH 486 MUST BE RECORDED.** Feature **486** owns the capacity check **in the same handler**. ⭐ **486's check must run AFTER this slice's** — a party of 12 at a 2-seat table with `adults=12, children=0` is **arithmetically fine and capacity-wrong**, and the waiter must be told the capacity problem, not the arithmetic one. **The implementer must state the landing order in the commit message.**

**⚠️ THE NULL / NaN TRAP.** The shipped handler coerces with `+document.getElementById(...).value`. An **empty** input yields `+'' === 0`, and a **non-numeric** input yields **`NaN`.** ⭐ **`NaN` fails every comparison** — so `adults + children !== size` is `true` for `NaN`, and **the existing guard `size < 1 || adults < 1` is `false` for `NaN`** (every comparison with `NaN` is false). ⭐ **The implementer must decide what a `NaN` input does, and must not ship a check that silently accepts it.** The contract's recorded default is that a `NaN` is **refused** as an invalid party. ⭐ **This trap is the reason the test must include a non-numeric input case.**

## Rollback / feature-removal path

1. Remove the two checks from the handler.
2. Restore the `Children` input's `min` attribute (or revert 466's shared source, if 466 has landed and this slice extended it).
3. Remove the test.

**The rollback is safe because the slice is subtractive.** It changes **one JavaScript handler and one input attribute**, touches **no schema, no route and no Python file**, and **touches no fixture** — so removing it cannot leave a half-migrated database and cannot change any shipped fact. **The caveat: it re-opens the defect, and the floor card will again be able to print a party that does not add up.**

## What remains safe if removed

- **Every existing behaviour is unchanged.** The form still seats parties, still writes `t.party`, and still renders the same card for every consistent party.
- **Feature 466's bounds keep working** — the `Adults` and `Party size` inputs keep their corrected `min`/`max`.
- **Feature 486's capacity check keeps working** — it will again be able to seat a party of 12 at a 2-seat table.
- **Feature 423's API rule keeps working** — the API still refuses a contradictory party, and it still refuses it first.
- **Feature 563's database rule keeps working** — a contradictory triple still cannot be stored.
- **Features 475, 465, 414, 388 are unaffected** — different rules, and no fixture was touched.

## Adjacent work (recorded, NOT picked)

- **The database-level party triple** — filed by this same pass as **feature 563**. ⭐ **The same rule at the database layer.** **Three layers, one rule, three owners: 423 (the router), 563 (the database), 565 (this slice, the shipped screen).** They must not be merged, and this slice must not touch `models.py`.
- **The API's composition rule** — feature **423**. **Not changed.**
- **The seat form's `min`/`max` bounds** — feature **466**. ⭐ **The bound is 466's; the composition rule is this slice's.** ⭐ **466 must land first, or in the same PR**, and this slice must **extend 466's shared source of truth, not create a second one.**
- **The shipped screen's capacity check** — feature **486**. **Different rule, same handler, same file.**
- **Whether `party_size = 0` is legitimate** — feature **423**'s *Open questions* 6. ⭐ **Not taken.** The form's existing `size < 1` refusal is **left exactly as it is.**
- **The shipped `MOCK_TABLES` party triples** — ⭐ **they already add up, so there is nothing to fix there.**
