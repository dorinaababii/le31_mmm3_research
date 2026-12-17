# Feature 602 — The floor card prints the literal word "undefined" for every table the waiter seats: the seat handler writes the party but never the server

> **Slug:** `le31-the-floor-card-prints-undefined-for-every-table-the-waiter-seats`  ·  **HANDOFF:** `specs/le31-the-floor-card-prints-undefined-for-every-table-the-waiter-seats-HANDOFF.md`
>
> **Pick B of Daily Brainstorm 2026-12-17.** **FIRST-PARTY — the defect is in LE31's own shipped waiter surface, and it is proved by EXECUTION under `node` v22.22.3, not by reading.**
>
> **Source artifact:** LE31's own shipped `index.html` — **31,096 bytes / 719 lines** (re-measured 2026-12-17), mounted at `/` by `backend/app/main.py`.
>
> **Evidence class:** OBSERVED (executed). **Confidence: high** for the defect, **medium** for the demand.
>
> **Bucket: v1** (shipped waiter surface). **Gate verdict: `build`.**
>
> ⭐ **This slice produces NO Python file, NO column, NO migration.** It is the shipped waiter's browser surface, and the defect is proven there.

## Goal

Make **one sentence** true that LE31's corpus has never written down:

> **A table the waiter just seated shows on the floor card exactly what the waiter entered — with no field rendering the word "undefined".**

Concretely, three outcomes:

1. **The floor card names the server, or names nothing.** ⭐ Never the literal string `undefined`.
2. ⭐ **THE ORDER VIEW AND THE FLOOR CARD AGREE.** Today the order panel shows a server (`AB`) and the floor card shows `undefined` — ⭐ **for the same table, on the same screen, at the same moment.**
3. ⭐ **THE SERVER IS NOT A CONSTANT.** The card must show the table's *own* server, not a hard-coded literal that happens to be the same for everyone.

**Why this is worth writing down at all.** ⭐ **The corpus has three filed features that quote the very line that renders this defect** — features **527**, **563** and **565** each quote

```js
<div class="party">${t.party ? `Party ${t.party.size} (${t.party.adults}A · ${t.party.children}C) · ${t.server}` : '—'}</div>
```

⭐ **as the place where they observe the party.** ⭐ **None of them owns the `server` value.** They quote the line; they do not own what the line prints.

## Scope

**In scope (v1):**

- **One rule for what the floor card prints when a field is absent.** ⭐ A missing value is **absent**, and the card says so — it does not print the word `undefined`.
- **The seat-confirm handler writes the server onto the table it seats**, so the card has a server to print — ⭐ **and the value it writes is the table's server, not a literal.**
- **A regression check** that fails on today's `index.html` and passes on the fixed one — executed the way the parent proved the defect.

## Out of scope

**Out of scope (v1):**
- ⭐ **Any Python file.** No change to `backend/app/`, no model, no column, no endpoint, no migration, no dependency.
- ⭐ **THE SEAT FORM'S VALIDATION RULES.** Features **466** (the form's `min`/`max` attributes and the composition rules) and **565** (the form's children check) own those. ⭐ **This slice does not touch the seat form's validation, its `min`/`max` attributes, or its composition rules.**
- ⭐ **THE CAPACITY CHECK.** Feature **486** owns *"the shipped seat handler seats a party of 12 at a 2-seat table"*. ⭐ **A different rule — does the party FIT — and this slice is about what the card PRINTS.** ⭐ **Not merged.**
- ⭐ **THE BILLED-BRANCH AMOUNT GUARD.** Feature **484** owns *"the billed floor card dereferences an absent subtotal and crashes"*. ⭐ **A different absent field on the same card — the amount, not the server.** ⭐ **Not merged.**
- ⭐ **THE FLOOR CARD'S MARKUP AND THE FLOOR GRID'S LAYOUT.** Feature **24**.
- ⭐ **THE FIXTURE'S `server` VALUES.** ⭐ The shipped `MOCK_TABLES` gives `server` to four of its eight tables and omits it from the other four — ⭐ **that omission is the shipped fact this slice reads, and it is not rewritten here.** Feature **467** owns the fixture's reconciliation with the API's response shape.
- ⭐ **THE SINGLE-VISIT STATE.** Feature **474** — *"the shipped waiter screen holds one visit for the whole restaurant"*.
- ⭐ **THE VISIT'S SERVER ON THE SERVER SIDE.** Features **451** (a visit's server must hold `UserRole.server`) and **539** (a seated visit's server may be rewritten, with a change event). ⭐ **Those are the API's rules; this slice is the screen's rendering.**
- **The API-side capacity comparison** — feature **414**. Not touched.
- **The table state machine** — feature **388**. Not touched.

## Description

### What the shipped surface does, verbatim

The shipped seat-confirm handler, `index.html:645-660`, verbatim:

```js
document.getElementById('btn-seat-confirm').addEventListener('click', () => {
  const size = +document.getElementById('inp-party').value;
  const adults = +document.getElementById('inp-adults').value;
  const children = +document.getElementById('inp-children').value;
  if (size < 1 || adults < 1) { alert('Need at least 1 adult.'); return; }
  // Mutate mock table (demo only)
  const t = MOCK_TABLES.find(x => x.id === seatTarget.id);
  t.status = 'seated';
  t.party = { size, adults, children };
  // Switch to order view pre-loaded with this table
  state.visit = { table_id: t.id, table_label: t.label, party: t.party, server: 'AB', items: [] };
  document.getElementById('modal-seat').classList.remove('open');
  renderFloor(); renderOrder();
  document.querySelector('#tabs button[data-view="order"]').click();
});
```

⭐ **THE LINE THAT MATTERS.** The handler writes **two** properties onto the table: `t.status` and `t.party`. ⭐ **It never writes `t.server`.**

And the shipped floor-card renderer, `index.html:491`, verbatim:

```js
<div class="party">${t.party ? `Party ${t.party.size} (${t.party.adults}A · ${t.party.children}C) · ${t.server}` : '—'}</div>
```

⭐ **The renderer interpolates `${t.server}` unconditionally, inside the party branch.** ⭐ **So the card prints the server *only for tables that have a party*** — ⭐ **which is exactly the set of tables the seat handler creates and the set of tables that have no server.**

### ⭐ The asymmetry, which is the whole defect

Look at the handler's own next line:

```js
state.visit = { table_id: t.id, table_label: t.label, party: t.party, server: 'AB', items: [] };
```

⭐ **The ORDER VIEW gets a server (`'AB'`). The FLOOR CARD does not.** ⭐ **The handler knew a server was needed — it wrote one, onto the visit — and wrote none onto the table, which is the object the card renders.**

⭐ **THE RESULT IS TWO SURFACES DISAGREEING ABOUT THE SAME TABLE ON THE SAME SCREEN:**

| Surface | What it prints for the table the waiter just seated |
|---|---|
| The **order panel** (`index.html:545`) | `Visit — Table T1 · party 3 (2A · 1C) · AB` |
| The **floor card** (`index.html:491`) | `Party 3 (2A · 1C) · undefined` |

### ⭐ Proved by execution on 2026-12-17 (parent, `node` v22.22.3)

The parent's probe extracted the **shipped `renderFloor` body** and the **shipped seat-confirm listener registration** from `index.html` (both by regex/brace-matching, never re-typed), ran them under a DOM stub, and ⭐ **drove the shipped UI the way a waiter does** — setting the three form inputs and **dispatching a click on `#btn-seat-confirm`**, not calling the handler directly.

| Measured | Value |
|---|---|
| Table seated | `T1` (a **free** table) |
| `seat_target_status_before` | `free` |
| ⭐ `seat_target_had_server_before` | **`false`** — the fixture's T1 has **no `server`** |
| `seated_status_after` | `seated` |
| `seated_party_after` | `{"size":3,"adults":2,"children":1}` — ⭐ **the party WAS written** |
| ⭐ `seated_has_server_property` | **`false`** — ⭐ **the handler wrote no server onto the table** |
| ⭐ `seated_server_value` | **`"undefined"`** (the string) |
| ⭐ `rendered_card_party_line` | ⭐ **`"Party 3 (2A · 1C) · undefined"`** |
| ⭐ `rendered_card_contains_undefined` | ⭐ **`true`** |
| `rendered_card_full` | `"… <div class=\"party\">Party 3 (2A · 1C) · undefined</div> …"` |
| **CONTROL** `control_known_good_party_line` | ⭐ **`"Party 4 (3A · 1C) · AB"`** — the channel reads a *correct* card from a fixture table that has a server |
| **CONTROL** `control_channel_works` | `true` |
| **NEGATIVE CONTROL** `negctl_party_line` | ⭐ **`"Party 3 (2A · 1C) · AB"`** — ⭐ **give the table a server and the `undefined` VANISHES** |
| **NEGATIVE CONTROL** `negctl_fires` | `true` |
| **NEGATIVE CONTROL 2** `negctl2_T5_has_server` | `false` — ⭐ **a DIFFERENT free table (T5) has the same defect**, so it is not one table's data |

⭐ **THE NEGATIVE CONTROL IS THE PROOF.** The harness **can** render a card without `undefined` — it does so the moment the table has a server. **The `undefined` is not the harness's artefact; it is the shipped handler's.**

### ⭐ And the card is worse than a typo

`onTableClick` (`index.html:502-505`) reads the card's own fields on tap:

```js
else if (t.status === 'billed') alert(`Table ${t.label} bill: ${t.subtotal.toFixed(2)} € (mock)`);
```

⭐ **`undefined` is what the floor shows the owner, on the screen the owner uses to find the table a party is sitting at.** ⭐ **And feature **484**'s precedent is directly on point: a billed table with an absent `subtotal` makes this same handler **throw** — ⭐ **so this card's absent-field handling is already a filed defect on the *other* field.**

### ⭐ The hard-coded server is a second, separate defect on the same line

`state.visit.server = 'AB'` — ⭐ **a literal.** ⭐ **Every table the waiter seats is attributed to the same staff member, whatever the floor actually says.** ⭐ **The shipped fixture already models this: T2's server is `AB`, T3's is `AC`, T8's is `AC`.** ⭐ **So the handler discards a server the mock-up already has and substitutes a constant.**

⭐ **This is the same shape feature 539 filed for the API** — *"a seated visit's server can be rewritten after the party is seated"* — ⭐ **and the same shape feature 451 filed for the role check.** ⭐ **On the screen, the server is not even *set*; it is invented.**

## Data model

**None. This slice adds no column, no table, no index, no constraint, and no migration.**

For the record, the vocabulary this slice records would map onto LE31 as **a field on the table record the mock-up already has** — and **it is not adopted**:

```js
// NOT ADOPTED. Recorded vocabulary only.
// The card prints a field only when the field is there.
const serverLabel = t.server != null ? t.server : null;
const partyLine = t.party
  ? `Party ${t.party.size} (${t.party.adults}A · ${t.party.children}C)` + (serverLabel ? ` · ${serverLabel}` : '')
  : '—';
```

⭐ **Three properties of that sketch that are the point:**

- **`t.server != null`, not `t.server`.** ⭐ An **empty string** is a value a staff member could genuinely have (a name that is blank); `null`/`undefined` is *absent*. ⭐ **The shipped fixture's four server-less tables are `undefined`; a blank name would be `''`.** ⭐ **Feature **593**'s recorded default for a staff member's name is that an empty name is a *distinct state* from an absent one** — ⭐ **and this slice must not collapse them.**
- ⭐ **The server is OPTIONAL in the line, not rendered as a dangling separator.** ⭐ A card that reads `Party 3 (2A · 1C) ·` with a trailing separator is the same defect wearing a different hat.
- ⭐ **The party line is built from the party, and the server is appended only if there is one.** ⭐ This is the "one place decides what the card prints" discipline — ⭐ **the same discipline 475 applied to the availability predicate (*"exactly one definition"*).**

## Implementation steps

1. **Decide what the card prints when a field is absent.** ⭐ **One rule, one place** — the same *"exactly one definition"* discipline feature **475** applied to availability, and feature **484** applied to the amount.
2. **Write the server onto the table the seat handler seats** — ⭐ **from the table's own server, not a literal.** ⭐ If the mock-up's table has no server, ⭐ **the handler must not invent one**; the card then prints the party without a server.
3. ⭐ **Replace the hard-coded `server: 'AB'` in `state.visit`** with the seated table's server. ⭐ **Otherwise the order panel and the floor card still disagree** — ⭐ **the fix must land on both sides or the defect moves rather than disappears.**
4. ⭐ **Do not add a server to the fixture's server-less tables** — ⭐ **the omission is the shipped fact this slice reads** (feature **467** owns the fixture's content).
5. **Add the regression check**, executed the way the parent proved the defect: extract the shipped renderer and the shipped listener, dispatch a real click, and assert the rendered card contains no `undefined` — ⭐ **and assert that a fixture table that HAS a server still prints it**, so the fix is not "hide the field".

## Telegram interaction if any

**None. This slice adds no bot command, no message, no button.**

⭐ **Recorded for the future:** the cook's side of the floor is a **Telegram bot** (`backend/app/bot/cook_bot.py`), and a table's server is a **staff identity** — ⭐ **feature **451** requires a visit's server to hold `UserRole.server`**, so ⭐ **if the card ever names a server, the name it names must be one that passed the role check.** ⭐ **Recorded so a future implementation does not render a name the API would have refused.**

## Dependencies

- **None to install. None to add. None to upgrade.**
- ⭐ **Read alongside, do not merge:** feature **484** (the *other* absent field on the *same card*), feature **565** and **466** (the seat form's validation — **the sibling this slice must not touch**), feature **486** (the capacity check — **the other rule on the same handler**), feature **451** and **539** (the server's API-side rules), feature **467** (the fixture), feature **474** (the single-visit state), feature **24** (the floor grid).
- ⭐ **Do not read this as a licence to build a staff-directory UI.** ⭐ The fixture's server names are `AB` and `AC` — ⭐ **two initials, hard-coded, with no user record behind them** — ⭐ **and that is a mock-up's simplification, not a model to build on.**

## Open questions

1. ⭐ **Should a table with no server print the party alone, or print a placeholder?** ⭐ **Recorded default: the party alone.** ⭐ A placeholder (`—`, `?`, `unassigned`) invents a *state* the record does not have; ⭐ **and feature 484's recorded principle applies — *"It must not show `0.00 €` — a missing number and a zero amount are different facts."*** ⭐ **A missing server and an unnamed server are different facts too.**
2. **Should the seat handler refuse to seat a table with no server?** ⭐ **Recorded default: no.** ⭐ The mock-up's fixture has four tables with no server ⭐ **and the charter's seat criteria do not mention a server** — ⭐ **refusing would make four of the shipped tables unseatable, which is a much larger change than this slice.**
3. ⭐ **Whose server is it, really?** ⭐ **The handler's literal `'AB'` is the only server the seat path produces.** ⭐ **Feature 539** owns *"a seated visit's server can be rewritten after the party is seated"* on the API side — ⭐ **and the screen has no equivalent, so the screen's server is a constant that the API's rule cannot reach.** ⭐ **Recorded here; not decided.**
4. **Does the empty-string name case apply?** ⭐ **Yes, and it is recorded** — ⭐ **feature 593** treats an empty staff name as a distinct state from an absent one, ⭐ **so `t.server != null` (not a truthiness test) is the correct guard.** ⭐ **Recorded so a later implementer does not use `||`.**
5. **Does this slice touch the order panel's title?** ⭐ **Only insofar as the hard-coded `'AB'` must stop being a literal** — ⭐ **the order panel's own rendering is feature 561's and 548's territory, and is not otherwise touched.**

## Why this matters

⭐ **This is the simplest possible instance of the corpus's own "a surface shows the user a thing that is not a thing" family — and it is the cheapest one to fix, and the easiest to overlook.**

Feature **484** already established the pattern on this exact card: *a field that may be absent is dereferenced without a guard.* 484 fixed the **amount**. ⭐ **Nobody looked at the card's other two optional fields — `party` and `server`.** ⭐ **`party` is guarded (`t.party ? … : '—'`); `server` is not.** ⭐ **The card has one guarded absent field and one unguarded one, and the unguarded one prints a JavaScript keyword to the floor.**

⭐ **And the failure mode is worse than a crash, because a crash is honest.** Feature 484's defect throws a `TypeError` — ⭐ **loud, immediate, and impossible to mistake for a name.** ⭐ **This defect prints a card that *looks* right**: the table, the seats, the party, the sizes, the adults, the children — ⭐ **all correct — and then a word that is not a person's name at the end of it.** ⭐ **A waiter reading that card sees a party of three, correctly, and a server who does not exist.** ⭐ **The card is not missing information. It is carrying information that is false.**

⭐ **And the corpus's own rule — *"a surface that produces no record must not become authoritative"* (feature 502) — applies with its full force.** ⭐ **The seat handler is the surface that *produces* the party.** ⭐ **It produces the party faithfully and produces no server at all, and the card that reads it invents one by interpolation.**

⭐ **The honest limit, stated plainly.** The mock-up's `server` values are two-letter initials with no staff record behind them, ⭐ **so fixing this makes the card truthful about a mock-up, not about a restaurant.** ⭐ **What the fix *does* establish is the discipline that the corpus has wanted and never had: a surface that names a person must have been given one, and a surface that has not been given one must say so rather than print a keyword.**

## Evidence

- **Source artefact:** LE31's own shipped `index.html`, **31,096 bytes / 719 lines** (re-measured 2026-12-17).
- **Shipped lines cited:** 435-444 (`MOCK_TABLES` literal — ⭐ `server` present on T2/T3/T4/T8, **absent on T1/T5/T6/T7**) · 491 (the floor card's party line, interpolating `${t.server}` **unconditionally inside the party branch**) · 502-505 (`onTableClick`'s branches) · 545 (the order panel's title, interpolating `${state.visit.server}`) · 645-660 (the seat-confirm handler — ⭐ writes `t.status` and `t.party`, **never `t.server`**; writes `state.visit.server = 'AB'` as a literal) · 339-341 (the two container titles *"Main hall"* / *"Patio"*).
- **Execution:** `node` **v22.22.3**, 2026-12-17, against the **extracted shipped `renderFloor` body** and the **extracted shipped seat-confirm listener registration**, under a DOM stub whose `innerHTML` setter **clears `children`** and whose `querySelector` is **nesting-aware**. ⭐ **The shipped UI was driven by dispatching a real click on `#btn-seat-confirm`, not by calling the handler directly.**
  - Probe — `probe_undefined_server.py`: `seat_target_had_server_before: false`, `seated_party_after: {"size":3,"adults":2,"children":1}`, `seated_has_server_property: false`, `seated_server_value: "undefined"`, `rendered_card_party_line: "Party 3 (2A · 1C) · undefined"`, `rendered_card_contains_undefined: true`, `control_known_good_party_line: "Party 4 (3A · 1C) · AB"`, `control_channel_works: true`, `negctl_party_line: "Party 3 (2A · 1C) · AB"`, `negctl_fires: true`, `negctl2_T5_has_server: false`.
  - **Re-runnable:** `/opt/data/le31-brainstorm-2026-12-17-scripts/probe_undefined_server.py`.
- ⭐ **Parent's own static sweep** over the shipped file: `MOCK_TABLES` fixture property set = `{adults, children, id, label, seats, section, size, status}` — ⭐ **`server` and `party` are NOT in it**, while `renderFloor` reads both; ⭐ **and the shipped writes are exactly `t.status`, `t.party`, `t.subtotal` — no `t.server`.**
- **Corpus ownership check (parent-run, over all 1,217 corpus files):** `grep -rn "t\.server"` → **three hits, all features QUOTING the line as their observation point** — 527 (*"the dirty table's clearing step"* — feature 388's), 563 (the party triple), 565 (the seat form's children) — ⭐ **and NONE of them owns the server value.** `grep -rn "renders .undefined.|prints .undefined.|shows .undefined.|literal .undefined."` → **0 hits corpus-wide.**
- **Sibling boundaries read, not merged:** `features/484-*.md` (the amount guard), `features/565-*.md` (the seat form's children), `features/486-*.md` (the capacity check), `features/466-*.md` (the form's `min`/`max`), `features/451-*.md` and `features/539-*.md` (the server's API-side rules), `features/467-*.md` (the fixture), `features/474-*.md` (the single-visit state), `features/593-*.md` (an empty staff name is a distinct state).

## Adjacent work (recorded, NOT picked)

- ⭐ **The billed branch's absent `subtotal`** — ⭐ **feature 484.** ⭐ **The same card, the same family, the *other* field. ⭐ **Not merged** — 484 owns whether the tap crashes; this slice owns what the card prints.
- ⭐ **The seat form's composition rules** — features **565 / 466**. Not touched.
- ⭐ **The capacity check** — feature **486**. Not touched.
- ⭐ **The hard-coded `server: 'AB'` on the order view** — ⭐ **recorded here and bundled into this slice's step 3**, because ⭐ **fixing the card alone leaves the two surfaces disagreeing.**
- ⭐ **The fixture's four server-less tables** — ⭐ **the shipped fact this slice reads.** ⭐ **Feature **467** owns the fixture's content; ⭐ **this slice does not add a server to any table.**
- ⭐ **The visit's server on the API side** — features **451 / 539**. Not touched.
- ⭐ **The floor map's missing "other areas" bucket** — ⭐ **feature 595 recorded it explicitly and did NOT take it** (*"`index.html` is a thirteen-way collision zone"*) — ⭐ **recorded here, not picked.**
- ⭐ **The order panel's `visit-title` element ownership** — feature **548**. Not touched.

## Sources

- LE31's own shipped `index.html` (mounted at `/` by `backend/app/main.py`) — the source artefact, read and executed.
- Raw fetch tree for this pass: `/tmp/le31-brainstorm-2026-12-17/` (51 files / 3,733,731 bytes) — **the external families' health is reported in the parent report; this pick takes nothing from them.**
- Corpus siblings read, not merged: `features/484-*.md`, `features/451-*.md`, `features/467-*.md`, `features/474-*.md`, `features/486-*.md`, `features/539-*.md`, `features/548-*.md`, `features/565-*.md`, `features/566-*.md`, `features/593-*.md`, `features/595-*.md`.
- Parent report: `/opt/data/le31-brainstorm-2026-12-17.md`.
