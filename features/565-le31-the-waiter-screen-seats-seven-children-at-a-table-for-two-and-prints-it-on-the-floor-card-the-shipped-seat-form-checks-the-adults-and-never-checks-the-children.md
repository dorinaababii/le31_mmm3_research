# Feature 565 — The waiter screen seats seven children at a table for two and prints it on the floor card: the shipped seat form checks the adults and never checks the children

> **Slug:** `le31-the-waiter-screen-seats-seven-children-at-a-table-for-two`  ·  **HANDOFF:** `specs/le31-the-waiter-screen-seats-seven-children-at-a-table-for-two-HANDOFF.md`

> **Pick C of Daily Brainstorm 2026-12-02 (the 115th daily-brainstorm pass).** **FIRST-PARTY, read from LE31's own shipped surface and proved by EXECUTION under `node` on 2026-12-02.**
>
> `index.html` — the shipped waiter surface, **31,096 bytes / 720 lines**, mounted at `/` by `backend/app/main.py`.
>
> **⭐ THE SHIPPED SEAT HANDLER GUARDS TWO OF THE THREE NUMBERS.**
>
> ```javascript
> // index.html, the seat handler — verbatim
> const size = +document.getElementById('inp-party').value;
> const adults = +document.getElementById('inp-adults').value;
> const children = +document.getElementById('inp-children').value;
> if (size < 1 || adults < 1) { alert('Need at least 1 adult.'); return; }
> // Mutate mock table (demo only)
> t.party = { size, adults, children };
> ```
>
> **The guard tests `size` and `adults`. `children` is read and stored and never tested.** And the three numbers are never compared with each other.
>
> **Executed on 2026-12-02** (the shipped lines above, verbatim, under `node` v22.22.3):
>
> | input | accepted? | what the floor card then prints |
> |---|---|---|
> | size 2, adults 2, children 0 *(the shipped default)* | yes | `Party 2 (2A · 0C)` |
> | size 2, adults 2, **children 5** | ⭐ **yes** | ⭐ **`Party 2 (2A · 5C)`** |
> | size 2, adults 1, **children 4** | ⭐ **yes** | ⭐ **`Party 2 (1A · 4C)`** |
> | size 2, **adults 9**, children 0 | ⭐ **yes** | ⭐ **`Party 2 (9A · 0C)`** |
> | size 2, adults 2, **children −3** | ⭐ **yes** | ⭐ **`Party 2 (2A · -3C)`** |
> | size 1, adults 1, **children 20** | ⭐ **yes** | ⭐ **`Party 1 (1A · 20C)`** |
> | size 2, **adults −1**, children 0 | no *(rejected)* | — |
> | size 0, adults 2, children 0 | no *(rejected)* | — |
>
> **⭐ THE SCREEN THAT PRINTS IT IS THE SAME SCREEN.** The floor card renders the triple verbatim:
>
> ```javascript
> // index.html, the floor card — verbatim
> `${t.party ? `Party ${t.party.size} (${t.party.adults}A · ${t.party.children}C) · ${t.server}` : '—'}`
> ```
>
> **So the waiter seats a party of one and twenty children at table T5, and the floor card says `Party 1 (1A · 20C)`.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped file read; the shipped handler extracted **verbatim** and executed under `node`; the resulting card text computed from the shipped template; the corpus vocabulary swept across 1,143 files).

## Goal

Make the shipped seat form refuse a party whose three numbers contradict each other, so that the floor card can only ever print a party that adds up.

## Scope

**In scope (v1):**

- **One validation rule in the shipped seat handler**: the party the waiter enters must satisfy the **same two rules the API has** — ⭐ **`adults + children === party_size`** and **`children >= 0`** — with **one message** that names the three numbers, so the waiter can see which one is wrong.
- **The `min` attribute on the `Children` input** — currently `min="0"`, which permits the negative case that the rule must also refuse. ⭐ **The `min` attribute and the handler's rule must agree** — and feature **466** already established the pattern for how they do that.
- **A browser-side check that runs before the party is written**, so the waiter sees the error **before** the mock table is mutated.
- **A regression check** that fails on today's `index.html` and passes on the fixed one — ⭐ **executed against the extracted shipped handler, the same way the parent proved the defect.**

## Out of scope

- **Any change to `backend/app/routers/tables.py`.** ⭐ **The API is the authority and it is already correct on the composition rule** (feature **423**) and on `adults < 1`. This slice changes **no Python file.** ⭐ **This is feature 466's own boundary, restated: *"The API is the authority; the form must catch up."***
- **Any change to feature 423's router rule.** It exists and it is correct.
- **Any change to the `Adults` input's `min="0"`.** ⭐ **Feature **466** owns it** — 466's scope says: *"The literal `min="0"` on `Adults` must not be able to drift from the API's `adults < 1`."* **This slice does not touch it** and must not re-fix it.
- **Any change to the `Party size` input's `min="1"`.** The same boundary.
- **Any change to the form's visual design**, its layout, its three views, or the rest of the modal.
- **Any change to `features/08-index-mockup.md`'s visual spec.**
- **Any capacity check against the table's `seats`.** ⭐ **That is feature **486** — *"The shipped seat handler seats a party of 12 at a 2-seat table."* **Different rule** (does the party FIT), and this slice is about the party's own arithmetic (does the party ADD UP). ⭐ **Both may land; neither replaces the other.**
- **Any change to the floor card's template, its layout, or its other fields.** ⭐ **The card's rendering is not the defect — the card is the *witness*.** The defect is that the card is *able* to print an impossible party.
- **Any change to `backend/app/models.py`.** ⭐ **The database-level party triple is feature 563, filed by this same pass.** Two slices, two layers, one rule — **and this slice must NOT be merged into 563, and must not touch `models.py` at all.**
- **Any change to `MOCK_TABLES` or `MOCK_MENU`.** ⭐ **Feature **475**'s rule: *"Do not touch `MOCK_MENU`. The `stock: 0` … are the shipped facts this slice reads."* ⭐ **And in this case the shipped fixtures are already consistent** — every shipped party triple adds up (`T2` 4=3+1, `T3` 2=2+0, `T4` 5=5+0, `P2` 6=4+2) — **so this slice has no reason to change a single fixture.**

## Description

### The defect, as observed on 2026-12-02

**Shape (d) — undefined term.** *"A party of two"* is undefined on this surface: the screen stores three numbers and the term the business uses is not derivable from them, because **any one of the three can disagree with the other two** and the screen will print all three side by side.

**Shape (b) — omission.** The handler reads `children` and **stores** it; it never **checks** it. The three numbers are read into three variables and written into one object with no relation between them.

### Why this is not feature 466, and why it is not feature 486

The corpus has two neighbours in this exact area, and both own **different rules**. ⭐ **Reading their own words is what separates this slice from them:**

| feature | the rule it owns | the question it answers |
|---|---|---|
| **466** | the seat form's `min`/`max` **bounds** | *"is this number in range?"* — the `Adults` field may not be 0; the `Children` field must be bounded relative to party size |
| **486** | the **capacity** check | *"does the party FIT the table?"* — `party_size` vs `Table.seats` |
| **423** | the API's **composition** rule | *"do the three numbers agree?"* — `adults + children == party_size`, **in the router** |
| ⭐ **THIS SLICE** | ⭐ **the composition rule, in the SHIPPED SCREEN** | ⭐ **the same question as 423, asked of the wrong surface** |

⭐ **THE SHIPPED SCREEN IS NOT A COPY OF THE API — IT IS A SECOND IMPLEMENTATION, AND IT IS THE ONE THE WAITER USES.** Feature 466 named this precisely: *"the shipped mock-up's `Adults` field allows 0"* and *"the same three rules the API has, in the same order, so the message the waiter sees matches the message the API would have returned."*

⭐ **AND 466's scope says the API is already correct about the composition rule** — that is feature **423**'s, already filed. ⭐ **So the API has the rule and the screen does not — and 466's own scope covers the screen's BOUNDS, not its COMPOSITION.** The screen's bounds and the screen's composition are **two different checks on two different axes**, and only one of them is owned.

### The gap between the two rules

⭐ **THE COMPOSITION RULE ALONE IS NOT ENOUGH, AND THE SHIPPED SCREEN IS THE PLACE WHERE THAT SHOWS.** The screen's own guard rejects `adults < 1`. So the shipped screen already refuses **a negative adult count** — while happily accepting **a negative child count**:

```
Party 2 (2A · -3C)
```

⭐ **Feature 423's *Open questions* 1 says exactly why this matters**, in the corpus's own words:

> *"**a negative `children` is the only way to construct a contradictory triple that passes an equality rule** (`party_size=4, adults=4, children=0` is fine; `party_size=2, adults=4, children=-2` sums to 2 and would pass an equality check while describing **two** people). **A negative count is not a count.**"*

**So this slice needs BOTH rules — the equality AND the non-negativity of `children` — exactly as feature 563 does at the database layer.** ⭐ **They are the same rule at two layers, and the layers are separately owned, exactly as features 465 (the browser must not recompute money) and 415 (the server must) are two layers of one rule.**

### Why this is worth a slice at all, when the screen is a mock-up

**Because the mock-up is the shipped surface, and the charter's P0 acceptance criteria are judged against it.** Three concrete reasons:

1. ⭐ **The screen is the only place the waiter ever sees the party.** The card prints `Party 2 (2A · 5C)` and the visit header prints `party 2 (2A · 5C)`. **A contradiction that reaches the card has reached the floor.**
2. ⭐ **The screen is the specification of what the waiter will do.** A mock-up that accepts a party of seven children at a two-top teaches the owner that this is possible. The v1 API's rule will then look like an arbitrary refusal rather than the norm — ⭐ **and the corpus has already seen this exact failure: feature 466 was filed because *"the shipped mock-up's `Adults` field allows 0"*, i.e. because the screen and the API disagreed.**
3. ⭐ **The screen is where the party numbers ORIGINATE.** `t.party = { size, adults, children }` — the mock table's party triple is written by this handler, and every downstream read of `t.party` reads what this handler accepted.

## Data model

**None.** ⭐ **This slice changes no schema, no column, no table, and no Python file.** It changes one JavaScript handler in one shipped HTML file.

⭐ **The rule it enforces is the same rule feature 563 enforces at the database layer, and the two must agree exactly:**

| rule | the form's check | the API's check (423) | the database's check (563) |
|---|---|---|---|
| `adults + children === party_size` | ⭐ **this slice** | 423 | 563 |
| `children >= 0` | ⭐ **this slice** | 423's *Open questions* 1 | 563 |
| `adults >= 1` | ⭐ **already there** (`adults < 1` → refuse) | 423 | 563's non-negativity clause |
| `size >= 1` | ⭐ **already there** (`size < 1` → refuse) | 423 | 423's *Open questions* 6 (**not decided**) |

⭐ **THE `size >= 1` ROW IS A DELIBERATE ASYMMETRY AND IT IS STATED, NOT OVERLOOKED.** The form refuses `size < 1`; the database constraint (563) does **not** forbid `party_size = 0` — because feature **423**'s *Open questions* 6 records that whether an empty party is legitimate is **423's** question and must not be decided by side effect. ⭐ **This slice must not change the form's existing `size < 1` refusal either** — it is the API's behaviour that the form mirrors, and 423's *Open questions* 6 is still open.

## Implementation steps

1. **Extract the shipped handler's current behaviour into a test** — ⭐ **the regression check must be written so that it fails on today's `index.html`.** The parent proved the defect by extracting the handler's lines **verbatim** and executing them under `node`; the test should do the same, so that the test and the proof are the same artefact. ⭐ **A test that greps for a string is not enough** — the defect is *behavioural*.
2. **Add the two checks to the handler**, before `t.party = { size, adults, children }`:
   - refuse when `adults + children !== size`;
   - refuse when `children < 0`.
   ⭐ **Order matters and must be recorded:** the existing `size < 1 || adults < 1` check stays **first**, so its existing message is unchanged; the new checks come after it, because their message names different numbers.
3. **One message that names the three numbers**, so the waiter can see which one is wrong — ⭐ **the same wording the API would return**, per feature 466's scope (*"the message the waiter sees matches the message the API would have returned"*). ⭐ **The API's message is recorded in feature 423's *Open questions* 4** — *"adults + children must equal party_size (got adults=4, children=0, party_size=2)"* — and this slice should use it or a wording that carries the same information.
4. **Set the `Children` input's `min` attribute so it cannot express a negative count** — ⭐ **and if feature 466 has landed, extend 466's shared source of truth rather than hard-coding a second one.** ⭐ **466's scope says the bounds must come from one source, *"not hand-written"* — so this slice must follow 466's mechanism if 466 has landed, and must not create a second one.**
5. **Do NOT touch `MOCK_TABLES` or `MOCK_MENU`.** ⭐ **The shipped fixtures already add up.**
6. **Do NOT touch the floor card's template.** ⭐ **The card is the witness, not the defect.**

**Files touched:** `index.html` (the seat handler and the `Children` input's `min` attribute), and a test file that exercises the extracted handler.

**NOT touched:** `backend/app/models.py`, `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `MOCK_TABLES`, `MOCK_MENU`, the floor card's template, and every other file.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched. ⭐ **A party composition is a fact about the table, not a kitchen instruction** — the cook does not need to know how many children are at table 4.

## Dependencies

| feature | relationship |
|---|---|
| **423** (the API's composition rule) | ⭐ **The direct neighbour — the SAME rule at the API layer.** 423 owns the router check; **this slice owns the shipped screen's check.** ⭐ **423's *Out of scope* says: *"**Any schema change.** The rule is enforced **in the router**"* — it does not claim the screen. **The two must agree exactly, and neither replaces the other.** ⭐ **423's *Open questions* 1 is the source of the non-negativity half; 423's *Open questions* 4 is the source of the message wording.** |
| **466** (the seat form's bounds) | ⭐ **UPSTREAM-OF-FILED-WORK, and the closest neighbour.** 466 owns the `min`/`max` **bounds** and the *shared source of truth* for them. ⭐ **This slice owns the `children >= 0` refusal and the equality rule. 466 owns the attributes and the source they come from.** ⭐ **466 must land first, or in the same PR** — and this slice must **extend 466's mechanism, not create a second one.** ⭐ **466's own scope explicitly anticipates this:** *"If 414 adds a capacity check, this slice's bounds must be extended to include it"* — the same shape applies here. |
| **486** (the shipped screen's capacity guard) | ⭐ **Different rule, same handler, same file.** 486 owns *does the party FIT the table*; this slice owns *does the party ADD UP*. ⭐ **Both may land; both must hold.** ⭐ **⚠️ Both touch the same handler — the implementer must state the landing order, and 486's capacity check must remain after the composition check** (a party of 12 at a 2-seat table with `adults=12, children=0` is arithmetically fine and capacity-wrong — **and the waiter must be told the capacity problem, not the arithmetic one**). |
| **563** (the database party triple, same pass) | ⭐ **SIBLING — the same rule at the database layer.** 563 owns the `CHECK`; this slice owns the shipped screen's check; 423 owns the router's. ⭐ **Three layers, one rule, three owners — they must not be merged, and this slice must not touch `models.py`.** ⭐ **The implementer must record that the three layers agree.** |
| **475** (the shipped screen's stock facts) | ⭐ **The `MOCK_MENU`/`MOCK_TABLES` rule.** This slice touches **no fixture**, so 475's rule is respected trivially. |
| **465** (money is computed once, on the server) | Adjacent in spirit — a second implementation of one rule. **Not the same rule.** |
| **414** (capacity at the API) / **388** (the table state machine) / **433** / **440** | Different questions. **Not touched.** |
| **08** (`features/08-index-mockup.md`, the visual spec) | ⭐ **The visual spec is not changed** — only the handler's validation and one input attribute. |

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should the screen refuse the party, or correct it?** ⭐ **Recorded default: refuse.** The reason is stated in *Description* — feature 466's scope requires that *"the message the waiter sees matches the message the API would have returned"*, and **the API refuses** (feature 423). ⭐ **A screen that silently corrected the input would hide the contradiction instead of surfacing it, and the API would refuse the corrected value anyway** — so the screen would be inventing a party the waiter did not ask for.
2. **Should `children` be allowed to exceed `party_size`?** ⭐ **Recorded default: no — the equality rule covers it.** `children > party_size` implies `adults + children > party_size` for any non-negative `adults`, so the equality check already refuses it. ⭐ **The implementer must not add a separate `children <= size` check** — it would be a third rule where two suffice, and it would give the waiter a different message for the same mistake.
3. **Should the screen check the table's capacity too?** ⭐ **Recorded default: no — not this slice.** ⭐ **That is feature 486.** ⭐ **The interaction must be recorded:** 486's check must run **after** this slice's, so that an arithmetically-impossible party is reported as an arithmetic problem and an arithmetically-fine but over-capacity party is reported as a capacity problem.
4. **Should the screen's message be the API's message verbatim?** ⭐ **Recorded default: yes — the same information, and if 423's message is available, the same words.** ⭐ **This is feature 466's stated requirement** (*"the message the waiter sees matches the message the API would have returned"*) and feature 423's *Open questions* 4 already drafted one. ⭐ **If 423's message does not exist yet, this slice records its own and notes that it must be reconciled with 423's when 423 lands.**
5. **What about `party_size = 0`?** ⭐ **Recorded default: not decided here.** The shipped form already refuses `size < 1`, and feature **423**'s *Open questions* 6 records that whether an empty party is legitimate is **423's** question. ⭐ **This slice does not change the existing refusal, and must not widen it.**
6. **Should the shipped `MOCK_TABLES` triples be made explicit?** ⭐ **Recorded default: no — do not touch the fixtures.** ⭐ **They already add up** (`T2` 4=3+1, `T3` 2=2+0, `T4` 5=5+0, `P2` 6=4+2), so there is nothing to fix there, and feature **475**'s rule governs the fixtures.

## Why this matters

**Because the floor card is the restaurant's shared truth about who is at the table, and it is currently able to print a party that does not exist.**

The failure mode is not a crash and it is not subtle on the screen — it is **plainly wrong to anyone who adds up the numbers**, and nobody at the table is expected to do that arithmetic at 19:30 with a party waiting.

**`Party 2 (2A · 5C)` on the floor card means:** seven people at a two-top. **`Party 1 (1A · 20C)` means** twenty-one people at a single seat. **`Party 2 (2A · -3C)` means** a count of children that is **negative**, which is not a count at all.

And the three consequences that follow:

- ⭐ **The kitchen is mis-served.** A party of seven at a two-top means the cook is preparing for the wrong number of plates, and the table the screen shows as a two-top is a table the restaurant cannot physically seat seven at — ⭐ **and feature 486 exists precisely because the shipped screen never compares the party to the table's seats either.**
- ⭐ **The owner's numbers inherit it.** `spend_per_cover = bill.subtotal_items / party_size` (feature **06**) divides by the **smaller** number. ⭐ **Feature 423 already named this direction: a party whose composition exceeds its size *"inflates the per-cover number — because `spend_per_cover` divides by the **smaller** `party_size`"*.**
- ⭐ **The guest can see it.** Unlike every other defect in this corpus, this one is printed on the floor plan, in the middle of the dining room, next to the table's number. ⭐ **It is the same shape as feature 549** (*"the three money figures the waiter screen shows do not add up"*) — **but the money figures are on the waiter's own screen, and the party is on a card that faces the room.**

⭐ **And the corpus has already seen the shape of this failure once.** Feature **466** was filed because *"the shipped seat form accepts a party the API will refuse: the shipped mock-up's `Adults` field allows 0"* — ⭐ **the screen and the API disagreeing.** This is the **same disagreement, one rule further along**: the API refuses a contradictory party (423); **the screen accepts it and prints it.** ⭐ **The corpus's own pattern — *the shipped surface is the specification* — is why this slice exists rather than a note in 423's file.**

## Evidence

**First-party, executed on 2026-12-02** (`/opt/data/le31-brainstorm-2026-12-02-scripts/probe_surface_party.py`, re-runnable):

- The shipped handler's lines were **extracted verbatim by regex** from `index.html` and executed under **`node` v22.22.3**. The result table in *Description* is the executed output, including the exact card text.
- **The shipped file never compares the three numbers**: `/size\s*===?\s*.*adults/` → **0 hits**; `/adults\s*\+\s*children/` → **0 hits**; `/\.size\s*[<>=!]+/` → **0 hits**; the single `/children\s*[<>=!]+/` hit is `const children = +document.getElementById('inp-children').value;` — **the read, not a comparison.**
- **The shipped fixtures are already consistent** — `T2` 4=3+1, `T3` 2=2+0, `T4` 5=5+0, `P2` 6=4+2 — **so this slice has no fixture to fix.**
- The shipped `state.visit` triple: `table=3 label=T3 size=2 adults=2 children=0` — consistent.

**The shipped surface, read (not paraphrased):**

- `index.html:401-404` — the three inputs: `inp-party` `min="1" max="20"`, `inp-adults` `min="0" max="20"`, `inp-children` `min="0" max="20"`.
- `index.html:646-653` — the handler: the guard `if (size < 1 || adults < 1)` and the write `t.party = { size, adults, children };`.
- `index.html:491` — the floor card's template.
- `index.html:545` — the visit header's template.

**The corpus sweep** (1,143 files: 596 feature contracts + 547 HANDOFFs):

| pattern | files | hits | reading |
|---|---|---|---|
| `shipped.{0,60}party.{0,40}(arithmet\|sum\|consisten\|agree)` | **0** | **0** | ⭐ **no feature owns the screen's composition rule** |
| `party.{0,40}(arithmet\|sum).{0,40}(inconsisten\|disagree\|contradict)` | **0** | **0** | ⭐ **no feature owns the contradiction** |
| `(adults\|children).{0,40}floor card` | **0** | **0** | ⭐ **no feature owns the card's party arithmetic** |
| `visit-title.{0,50}(adults\|children\|size)` | **0** | **0** | ⭐ **no feature owns the header's party arithmetic** |
| `floor card.{0,50}(adults\|children\|party)` | 2 | 2 | feature **486** — *the capacity rule*, a different question |
| `inp-adults` | 4 | 12 | features **466** and **486** — **the bounds and the capacity**, not the composition |
| `inp-children` | 4 | 6 | features **466** and **486** — ⭐ **466's scope names `children` as a BOUND (`bounded relative to Party size`), not as a COMPOSITION rule** |

**⭐ THE NEIGHBOUR'S OWN WORDS, READ BEFORE PICKING:**

- **466's *Scope*:** *"**The `Children` input must be bounded relative to `Party size`** — the form currently allows `children=20` with `party_size=1`, which no restaurant has and which the API's composition rule (feature **423**) is about to forbid at the schema."* ⭐ **Note precisely what this says:** 466's subject is the **`min`/`max` attribute** and **where the bounds come from**. It is not a rule about the triple's internal arithmetic, and it does not say the screen must enforce `adults + children === party_size`.
- **466's *Out of scope*:** *"**The API's own guards.** `backend/app/routers/tables.py` is correct as written — `adults < 1` is refused there. **This slice changes no Python file.** The API is the authority; the form must catch up."* ⭐ **This is the same boundary this slice respects.**
- **466's *Out of scope*:** *"**The schema-side composition rule.** That is feature **423** — filed."*
- **486's *Scope*:** the capacity rule — *"a party of 12 at a 2-seat table"* — ⭐ **a different question from *"a party of two with seven children"*.**
- **423's *Scope*:** *"**One validation rule added to `seat_party` in `backend/app/routers/tables.py`**"* — ⭐ **the router, not the screen.**
- **423's *Open questions* 1:** the non-negativity half, quoted in full above.
- **423's *Open questions* 4:** the message wording, quoted in *Implementation steps* 3.

**⭐ THE CANDIDATES THIS PASS REJECTED, AND WHY (recorded so the next pass does not re-probe them):**

| candidate | rejected because |
|---|---|
| the catalogue's delete/retire path | ⭐ **OWNED** — feature **522** and feature **438**. 522's *Open questions* 1 records a **recorded default**, so there is **no unrecorded default** to pick. |
| `StockEntry.ref_order_item_id` has no foreign key | ⭐ **OWNED** — feature **426**, titled for it. Executed to confirm the defect is real (`ref_order_item_id = 9999` **ACCEPTED**) — **but it is already filed.** |
| `menu_item.is_prepared` mutability | ⭐ **OWNED** — feature **550** lists it and then **excludes it by recorded default**. |
| the shipped seat form's `children` **bound** | ⭐ **OWNED** — feature **466** (*"**The `Children` input must be bounded relative to `Party size`**"*). ⭐ **The bound is 466's; the composition rule is this slice's** — and the two are compatible, not competing. |
| the shipped seat handler's **capacity** check | ⭐ **OWNED** — feature **486**. |
| `visit.adults` / `visit.children` mutability | ⭐ **OWNED** — feature **423** (the composition rule) and **533** (`party_size`'s mutability); ⭐ **and 423's *Open questions* 2 is the invitation that feature 563 answers.** |
