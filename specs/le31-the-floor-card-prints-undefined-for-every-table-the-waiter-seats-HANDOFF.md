# 602 — le31-the-floor-card-prints-undefined-for-every-table-the-waiter-seats HANDOFF

> **Status: build.** This HANDOFF is a slice contract for the coding agent. **Implement it.**
>
> **FIRST-PARTY.** The defect is in LE31's own shipped `index.html`, proved by execution under `node` v22.22.3 on 2026-12-17. **No external artefact is involved and no external code is adopted.**

## 1. Active feature path

`features/602-le31-the-floor-card-prints-undefined-for-every-table-the-waiter-seats.md`

Bucket: **v1 — Core MVP** (shipped waiter surface). Build verdict: **`build`** (first-party, execution-proven). Evidence class: **OBSERVED**. Confidence: **high** for the defect, **medium** for the demand.

**The single sentence this slice makes true:** *a table the waiter just seated shows on the floor card exactly what the waiter entered — with no field rendering the word "undefined".*

**The one mechanism:** the shipped seat-confirm handler writes `t.status` and `t.party` onto the table and **never writes `t.server`**, while the shipped floor-card renderer interpolates `${t.server}` unconditionally inside the party branch. **One missing write; two surfaces left disagreeing.**

## 2. Seven-check feature gate verdict (per `le31-conventions/SKILL.md`)

| # | Check | Verdict |
|---|---|---|
| 1 | **Raison d'être / JTBD** | "When a **waiter** seats a party at a table and looks back at the floor map, the waiter wants **the card to tell them who is looking after that table** and wants **to see a name, or nothing — never a placeholder that looks like a name**, but **struggles because the shipped card renders the literal JavaScript keyword `undefined`** — so the card reads *"Party 3 (2A · 1C) · undefined"*, a card that is **correct in every other field** and **carries a false one.**" **PASS** — a false statement on the floor, proven by execution with a negative control that makes it vanish. |
| 2 | **Viability** | The owner can see it by seating a party at T1 and reading the card. **One action, one word.** **PASS.** |
| 3 | **Practicability and confidence** | One HTML file, no new dependency, no API, no schema, no migration. Confidence: **high** — proved by execution, with a negative control that makes `undefined` disappear and a second fixture table that shows the same defect. **PASS.** |
| 4 | **Conflict** | **No conflict with any filed feature.** Features **565 / 466** own the seat form's validation, feature **486** owns the capacity check, feature **484** owns the *other* absent field on the *same card* (the amount) — **all three are different fields or different rules and none of them is merged here.** Features **451 / 539** own the server's API-side rules. **PASS.** |
| 5 | **Outcome, appetite, scope** | The floor card prints the server when it has one, and prints nothing when it does not; the order view and the floor card agree. **Estimated 1-2 hours.** **PASS.** |
| 6 | **Cost to operational value** | **High** for its size — this is the surface a waiter reads to find a table, and it currently names a staff member who does not exist. **PASS.** |
| 7 | **Circuit breaker and reversibility** | **Fully reversible.** One HTML file; no schema, no migration, no data. Disable path: `git revert`. **PASS.** |

**Decision: `build`.**

## 3. Files to touch

- **`index.html`** — the ONLY file to change.
  - the seat-confirm listener (shipped lines 645-660) — ⭐ **write the table's server onto the table**, and ⭐ **replace the hard-coded `server: 'AB'` in the `state.visit` literal**;
  - the floor-card renderer (shipped line 491) — ⭐ **print the server only when there is one**, and ⭐ **do not leave a dangling separator**.
- ⭐ **NOT `MOCK_TABLES`.** ⭐ **The fixture's four server-less tables (T1, T5, T6, T7) are the shipped fact this slice reads.** ⭐ **Do not add a server to any of them** — feature **467** owns the fixture's content, and adding one would **hide** the defect rather than fix it (the same principle feature **484** stated for `subtotal`).
- ⭐ **NOT any file under `backend/`.** No Python, no model, no column, no endpoint, no migration, no dependency.

**Sibling files you must READ but must NOT edit:** `features/484-*.md` (the amount guard — ⭐ **the same card, the other field; NOT merged**), `features/565-*.md` and `features/466-*.md` (the seat form's validation), `features/486-*.md` (the capacity check — ⭐ **the other rule on the same handler**), `features/451-*.md` and `features/539-*.md` (the server's API-side rules), `features/467-*.md` (the fixture), `features/474-*.md` (the single-visit state), `features/24-*.md` (the floor grid), `features/593-*.md` (⭐ **an empty staff name is a distinct state from an absent one**).

## 4. Verification protocol reference

**The regression check is the deliverable.** It must **fail on today's `index.html`** and pass on the fixed one.

**Reuse the parent's proven harness** — do not write a third DOM stub:

- `/opt/data/le31-brainstorm-2026-12-17-scripts/probe_undefined_server.py`

It extracts the **shipped** `renderFloor` body and the **shipped** seat-confirm listener registration from `index.html` (by regex and brace-matching, never re-typed), runs them under `node` against a DOM stub whose **`innerHTML` setter clears `children`** and whose **`querySelector` is nesting-aware**, and ⭐ **drives the shipped UI by dispatching a real click on `#btn-seat-confirm`** — ⭐ **not by calling the handler directly**, which is what makes the proof a proof about the UI rather than about a function.

**Required assertions:**

1. **No `undefined` in the rendered card.** After seating a party at T1, the rendered floor card must contain no `undefined`.
2. ⭐ **THE SERVER IS STILL SHOWN WHEN THERE IS ONE.** A fixture table that **has** a server (T2) must still print it. ⭐ **Without this assertion, the trivial fix — hide the field — would pass.**
3. ⭐ **NEGATIVE CONTROL.** Give the table a server and the card must print it. ⭐ **This is what proves the harness can observe a *correct* card** — it is the assertion that made the parent's `undefined` finding trustworthy.
4. ⭐ **CONTROL — the party is still written.** `t.party` must still be `{size, adults, children}` after the fix. ⭐ **The fix must not break seating.**
5. ⭐ **CONTROL — the state moved.** The seated table's status must be `seated`.
6. ⭐ **THE `null`-vs-EMPTY DISTINCTION.** ⭐ **Use `t.server != null`, NOT `t.server ||`.** ⭐ **Feature 593 records that an empty staff name is a distinct state from an absent one; a truthiness test collapses them.** ⭐ **The shipped fixture's server-less tables are `undefined` — a blank name would be `''`.**

**Also required:**

- ⭐ **Re-run the parent's probe unchanged after the fix** and confirm the assertions flip: `rendered_card_contains_undefined` must become `false`, `rendered_card_party_line` must no longer contain `undefined`, and ⭐ **the known-good card must still read `Party 4 (3A · 1C) · AB`**.
- ⭐ **Check BOTH surfaces.** ⭐ **The order panel's title (`index.html:545`) interpolates `${state.visit.server}` — and the seat handler currently writes the literal `'AB'` there.** ⭐ **If you fix only the floor card, the two surfaces still disagree, and the defect has moved rather than disappeared.**
- ⭐ **Do not touch the seat form's validation, its `min`/`max` attributes, the capacity check, the billed branch's amount guard, or the floor grid's markup** (features 566 / 565 / 486 / 484 / 24).
- ⭐ **Do not add a server to the fixture's server-less tables** — ⭐ **that hides the defect.**

## 5. Rollback path

- **Disable path:** `git revert` the single commit. ⭐ **There is no feature flag to add** — the change is one HTML file with no persistent effect.
- **Delete path:** `git revert`; there is nothing else to delete.
- **Migration/rollback cost:** ⭐ **zero.** No schema change, no `Visit` write, no `AppUser` write, no data of any kind. ⭐ **The slice changes what the browser *displays*; it persists nothing.**

## 6. Mandatory LE31 skill list (per `le31-feature-pipeline/SKILL.md` step 5)

A coding agent starting this slice must have loaded:

1. `le31-conventions` — the seven-check gate and the *Definition of done*.
2. `le31-v1-feature-pattern` — the v1 contract and handoff shapes.
3. `le31-frontend` — ⭐ **the waiter's browser surface's conventions.** ⭐ **This is the only LE31 surface with no build step, and the change is to a plain HTML file.**
4. `le31-data` — ⭐ **to know what this slice must NOT touch.** ⭐ **The server's API-side rules are features 451 and 539; this slice changes no model.**
5. `le31-handoff-spec` — the slice-contract shape this file follows.
6. `le31-coding-agent-brief` — ⭐ **to produce the paste-in prompt from THIS contract.** ⭐ **Do not paste chat excerpts.**

**Verbatim from `le31-feature-pipeline/SKILL.md`:** *"The contract must be sufficient for the coding agent to start without asking."* ⭐ **Everything needed is above; if you find yourself asking a question, the answer is in `features/602-*.md` or in the features it lists as siblings.**
