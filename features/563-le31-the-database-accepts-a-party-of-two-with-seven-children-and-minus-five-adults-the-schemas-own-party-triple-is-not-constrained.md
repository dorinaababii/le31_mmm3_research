# Feature 563 — The database accepts a party of two with seven children and minus five adults: the schema's own party triple is not constrained

> **Slug:** `le31-the-database-accepts-a-party-of-two-with-seven-children-and-minus-five-adults`  ·  **HANDOFF:** `specs/le31-the-database-accepts-a-party-of-two-with-seven-children-and-minus-five-adults-HANDOFF.md`

> **Pick A of Daily Brainstorm 2026-12-02 (the 115th daily-brainstorm pass).** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-02.**
>
> `backend/app/models.py` — the shipped schema. **`class Visit`**, three columns:
>
> ```python
> class Visit(SQLModel, table=True):
>     __tablename__ = "visit"
>     id: int | None = Field(default=None, primary_key=True)
>     table_id: int = Field(foreign_key="table_.id")
>     server_id: int = Field(foreign_key="app_user.id")
>     opened_at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
>     closed_at: datetime | None = Field(default=None, sa_column=Column(DateTime(timezone=True)))
>     party_size: int
>     adults: int
>     children: int = 0
> ```
>
> **⭐ THE SCHEMA CARRIES THREE NUMBERS THAT DESCRIBE ONE PARTY, AND NOTHING SAYS HOW THEY RELATE.** The obvious relation is `party_size == adults + children`. The schema does not say it, the database does not enforce it, and **the database accepts every contradiction of it.**
>
> **Executed on 2026-12-02** (`SQLModel.metadata.create_all` on a throwaway SQLite file; the **full constraint census read back from the created database**: **10 tables, 0 `CHECK` constraints, 1 `UNIQUE` constraint — `bill.visit_id`** — the same census feature 470 recorded). All seven mutations below were **ACCEPTED**:
>
> | mutation | result | the visit now says |
> |---|---|---|
> | `UPDATE visit SET adults=3, children=1` | **ACCEPTED** (rowcount=1) | `(2, 3, 1)` — consistent |
> | `UPDATE visit SET adults=9, children=0` | **ACCEPTED** (rowcount=1) | `(2, 9, 0)` — **nine adults at a two-top** |
> | `UPDATE visit SET adults=0, children=7` | **ACCEPTED** (rowcount=1) | `(2, 0, 7)` — **seven children at a two-top** |
> | `UPDATE visit SET adults=1, children=0` | **ACCEPTED** (rowcount=1) | `(2, 1, 0)` — **the size exceeds the people counted** |
> | `UPDATE visit SET adults=2, children=-5` | **ACCEPTED** (rowcount=1) | `(2, 2, -5)` — **a negative child count** |
> | `UPDATE visit SET adults=-1, children=0` | **ACCEPTED** (rowcount=1) | `(2, -1, 0)` — **a negative adult count** |
> | `UPDATE visit SET adults=0, children=0` | **ACCEPTED** (rowcount=1) | `(2, 0, 0)` — **no people at all** |
>
> **⭐ THE NEGATIVE CASE IS THE ONE THAT MATTERS MOST, AND IT IS NOT A HYPOTHETICAL.** Feature **423**'s own *Open questions* 1 states it verbatim, and the corpus states it in the right words:
>
> > *"**a negative `children` is the only way to construct a contradictory triple that passes an equality rule** (`party_size=4, adults=4, children=0` is fine; `party_size=2, adults=4, children=-2` sums to 2 and would pass an equality check while describing **two** people). **A negative count is not a count.**"*
>
> So `party_size=2, adults=4, children=-2` is a triple that **satisfies `adults + children == party_size`** and still describes a party of **four adults** at a table recorded for **two**. **The equality rule alone is not sufficient. The non-negativity rule is a separate half, and it is the half that closes the hole.**
>
> **⭐ AND THE CORPUS POINTED AT THIS EXACTLY, AND DECLINED TO PICK IT.** Feature **423**'s *Open questions* 2, verbatim:
>
> > *"**Should the database also enforce it (`CHECK (adults + children = party_size)` on `visit`)?** **Recorded default: no — not in this feature.** The parent proved the database accepts `party_size=99, adults=1, children=0`, so a router-only rule leaves the *other* write paths unprotected — **and there are no other write paths today**, which is why the router rule is sufficient *now*. **Feature 404 owns the schema-level CHECK question** and **feature 421** owns the linter. **If the owner wants the constraint, that is a separate, separately-gated feature** — and it should land **after** 404, because LE31's storage layer does not enforce CHECK constraints today."*
>
> **⭐ THAT IS A VERBATIM, TWICE-REPEATED INVITATION — and this slice answers it.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED** (the shipped schema read; the shipped model instantiated into a real database; seven mutations executed; the resulting rows read back; the corpus vocabulary swept).

## Goal

Make the database refuse a party whose three numbers contradict each other, so that `party_size`, `adults` and `children` mean **one thing** — whatever route, script or future writer touches the row.

## Scope

**In scope (v1):**

- **A `CHECK` constraint on `visit`** enforcing the **party triple** — the equality `adults + children = party_size` **and** the non-negativity of `adults` and `children` — as **two separate clauses in one constraint**, or as two constraints. ⭐ **The implementer picks the form and records the choice.**
- **A documented statement of where the rule lives** — the router (feature **423**'s rule) and the database (this slice) — and that the **router rule is the friendly one** (it names the three numbers in a message a waiter can act on) while the **database rule is the durable one** (it holds for every writer, including the ones that do not exist yet).
- **A regression test** that asserts: a contradictory triple is **rejected by the database**; a consistent triple is **accepted**; the **boundary** cases (`adults + children == party_size`, with a **negative** count) are accepted/rejected as specified.
- **A recorded note in the feature that owns the seating write** — feature **423** — that the database now enforces the same rule the router enforces, so that the two cannot drift apart.
- **A note in `PROJECT_CHARTER.md`** — one sentence — that the party's composition is stored as one fact, not three independent numbers.

**⭐ THE TWO CLAUSES ARE BOTH REQUIRED. THIS IS THE WHOLE POINT OF THE SLICE.**

| clause | what it forbids | why the other clause alone is not enough |
|---|---|---|
| `adults + children = party_size` | a party whose size and composition disagree | **does not forbid `adults=4, children=-2, party_size=2`** — which sums correctly and describes **four adults at a two-top** |
| `adults >= 0 AND children >= 0` | a negative count of people | **does not forbid `party_size=2, adults=2, children=7`** — two adults and seven children at a table for two |

**Implement them as one rule or two; implement BOTH.**

## Out of scope

- **Any change to feature 423's router rule.** It exists, it is correct, and it is the friendly surface. **This slice adds the second layer underneath it, not a replacement.**
- **Any change to feature 466's form bounds.** That slice owns the shipped seat form's `min`/`max` and the browser-side check. **Not touched.**
- **Any change to feature 414's capacity rule** (`party_size` vs `Table.seats`). A party of 4 at a 4-seat table with `adults=2, children=2` is **correct**; that is feature 414's question and this slice does not answer it.
- **Any change to feature 486's shipped-screen capacity guard.** Different rule.
- **Any change to `Visit.party_size`'s own mutability.** That is feature **533**. **This slice owns the *relationship between the three columns*, not whether `party_size` may be rewritten.**
- **Any change to the KPI formulas.** `spend_per_cover = bill.subtotal_items / party_size` (feature **06**) and `SUM(party_size)` (feature **29**) keep their formulas. **This slice fixes the input, not the formula.** Stated plainly, in feature 423's own words: *feature 06 is not wrong; the number it is handed can be wrong.*
- **Any change to `Table`, `Bill`, `OrderItem`, `Batch`, `StockEntry`, `Shift` or `MenuItem`.**
- **Any change to `index.html`.** Feature **08**'s scope and a thirteen-way collision zone (features 465/466/467/474/475/476/484/487/489/509/511/516).
- **Any new table, any migration framework, any change to the charter's P0 row.** The charter already names the three captured values; this slice does not change what is captured.
- **Any data repair.** This slice adds a constraint; it does **not** delete or rewrite an existing row to make it apply. See *Open questions* 3.

## Description

### The defect, as observed on 2026-12-02

**Shape (b) — omission.** The three columns exist and the relation between them does not. The full constraint census read back from the created database reads **0 `CHECK` constraints** across all ten tables — the same census feature **470** recorded on 2026-11-19 and feature **404** was written against.

**Shape (a) — contradiction.** Seven mutations, all accepted, producing seven distinct impossible parties.

**Shape (d) — undefined term.** *"A party of two"* is undefined: the row stores three numbers and the term the business uses ("a party of two") is not derivable from them, because **any one of the three can disagree with the other two.** The shipped waiter screen renders **all three side by side**:

```javascript
// index.html, the floor card
`<div class="party">${t.party ? `Party ${t.party.size} (${t.party.adults}A · ${t.party.children}C) · ${t.server}` : '—'}</div>`
// index.html, the visit header
document.getElementById('visit-title').textContent = `Visit — Table ${state.visit.table_label} · party ${state.visit.party.size} (${state.visit.party.adults}A · ${state.visit.party.children}C) · ${state.visit.server}`;
```

⭐ **So the screen already puts the three numbers next to each other — and the guest at the table can see that `2 (2A · 7C)` does not add up.** That is the shape feature **549** filed for the money figures (*the three money figures the waiter screen shows do not add up*), applied to the party triple instead of the money.

### Why the database, and not only the router

Feature **423**'s rule is **in the router** — `backend/app/routers/tables.py`, `seat_party`. That is the right place for a **friendly** error message, and 423 says so.

But a router rule only holds for the requests that go through the router. Today that is every write. **It will not stay that way:**

- The charter's §3.2 v1 policy is `init_db()` — **no migrations**. Every future schema change recreates the database, so a **seed script**, a **fixture loader** and an **admin script** all become writers that bypass a router.
- Feature **430** creates an insertion-time helper for a future orders router; feature **379** creates the transition writer; feature **421** creates the ledger's write path. **None of them is `seat_party`.**
- **A `CHECK` constraint is the only rule that cannot be forgotten by a writer who does not know it exists.**

⭐ **The corpus already said this about a sibling table.** Feature **404**'s premise, in its own words, is that LE31's storage layer *"does not enforce CHECK constraints today"* and that constraints belong *"where corruption is silent."* **This slice is the first `CHECK` constraint on `visit`, and it is the first one on a non-money column.**

### Why not `CHECK (adults + children = party_size)` alone

**Because it leaves the exact hole feature 423 named.** With equality alone:

```
party_size=2, adults=4, children=-2   ->  4 + (-2) == 2   ->  PASSES
```

and that row says **four adults** are at a table recorded for **two**, and that the party has **minus two children**. With non-negativity alone:

```
party_size=2, adults=2, children=7   ->  all counts >= 0  ->  PASSES
```

and that row says **seven children** at a table for **two**. **Each clause alone leaves a family of contradictions. Together they leave none** — because with both, `adults` and `children` are non-negative and sum to `party_size`, so `party_size` is necessarily the count of people and the three numbers mean one thing.

⭐ **This is the "a covered concept, an uncovered INSTANCE" shape.** Feature 423 owns the concept *"a party's composition must be consistent"*. It owns the **router enforcement** of that concept. The uncovered instance is **the schema's own copy of the same rule** — which 423's *Open questions* 2 names, and points at a different feature number for.

## Data model

**No column changes.** **No new column, no new table, no type change, no nullability change.**

**One constraint, added to `class Visit`:**

```python
class Visit(SQLModel, table=True):
    __tablename__ = "visit"
    # ... existing columns unchanged ...

    __table_args__ = (
        # The party triple: one fact, three columns.
        #   equality  -> party_size is the count of people
        #   >= 0      -> a count of people is not negative
        # Both clauses are required; see the contract's Scope section.
        CheckConstraint(
            "adults + children = party_size",
            name="ck_visit_party_size_equals_adults_plus_children",
        ),
        CheckConstraint(
            "adults >= 0 AND children >= 0",
            name="ck_visit_party_counts_non_negative",
        ),
    )
```

⭐ **THE NULL-SEMANTICS TRAP IS THE IMPLEMENTER'S TRAP, AND IT IS WHY THE TWO CLAUSES ARE SEPARATE CONSTRAINTS.** A `CHECK` that evaluates to `UNKNOWN` **passes** in SQL's three-valued logic (the shape feature **91** filed). `adults` and `children` are **`NOT NULL`** columns in the shipped schema, so neither can be NULL today — **but if a future feature makes either nullable, the equality constraint would silently stop firing for that row, and the two-clause form fails *closed* (a NULL count fails the non-negativity clause as UNKNOWN → passes, so it does NOT fail closed either).** ⭐ **The implementer must therefore state, in the commit message, that the rule depends on `adults` and `children` remaining `NOT NULL`, and must name the feature that would change their nullability if one is proposed.**

**⭐ THE COMPARISON MUST BE A PLAIN ARITHMETIC COMPARISON.** Do **not** use a `strftime`/`typeof` expression — that is SQLite-only and therefore a dev/prod divergence (feature **453**'s subject). `adults + children = party_size` is plain integer arithmetic and behaves identically on both engines.

## Implementation steps

1. **Add the two `CheckConstraint`s** to `class Visit` in `backend/app/models.py`, using `sqlalchemy.CheckConstraint` imported alongside the existing `Column`/`DateTime` imports. ⭐ **The implementer records whether one combined constraint or two separate ones was chosen, and why.**
2. **Create the database and read the constraint back** — the census must now read **2 `CHECK` constraints on `visit`** (or 1, if one combined constraint was chosen) instead of **0**. ⭐ **This read-back is the acceptance evidence**; a constraint that is declared but not created is not a constraint.
3. **Write the regression tests** (see *Verification protocol* in the HANDOFF).
4. **Record the note in feature 423** — the router rule and the database rule now enforce the same thing; the router's message is the friendly one; the database's is the durable one. **Do not change 423's code.**
5. **Add one sentence to `PROJECT_CHARTER.md`** recording that the party's composition is stored as one fact.
6. **⚠️ Do NOT enable `PRAGMA foreign_keys` in this slice.** That is feature **427**, and it is a different mechanism.

**Files touched:** `backend/app/models.py` (the two constraints only), the test file, `PROJECT_CHARTER.md` (one sentence), and a note appended to `features/423-…md` (a comment, not a change to its scope).

**NOT touched:** `backend/app/routers/tables.py`, `backend/app/bot/cook_bot.py`, `index.html`, every other model class, and every file outside the list above.

## Telegram interaction

**None.** No Telegram surface is added or changed. The **cook bot** (`backend/app/bot/cook_bot.py`) is untouched — a party's composition is a fact about the visit, not a cook-side command. The cook does not need to know how many children are at table 4.

## Dependencies

| feature | relationship |
|---|---|
| **423** (party composition, router rule) | ⭐ **The direct neighbour — and this slice is the layer UNDER it.** 423 owns the router check and the friendly message; **this slice owns the database constraint.** 423's *Open questions* 2 is the invitation. **423 must not be read as owning this** — it explicitly says *not in this feature*. **Neither replaces the other; both must hold.** ⭐ **423 may land first or with this slice.** |
| **466** (seat form bounds) | Adjacent, independent. 466 bounds the *form*; this slice constrains the *row*. 466's `children` bound is relative to party size, which is the same rule in a different place. **Both may land; neither replaces the other.** |
| **414** (capacity: party vs table seats) | **Independent.** A party of 4 at a 4-seat table with `adults=2, children=2` is correct. 414 asks a different question. **Must not be merged with 414.** |
| **486** (shipped-screen capacity guard) | Different rule, same table. |
| **533** (`visit.party_size` mutability) | ⭐ **Adjacent, and this slice must not widen into it.** 533 owns *whether `party_size` may be rewritten*. This slice owns *the relation among the three columns*. ⭐ **The interaction is real: if `party_size` may be rewritten, a triple that was valid can become invalid** — the same interaction feature **554** recorded for `paid_at`. See *Open questions* 2. |
| **404** (CHECK constraints on silent-corruption columns) | ⭐ **UPSTREAM-OF-FILED-WORK.** 404's own text says the constraint question is *"a separate, separately-gated feature — and it should land **after** 404, because LE31's storage layer does not enforce CHECK constraints today."* **404 must land before or with this slice.** 404's own scope is *"the columns where corruption is currently silent"* — **`stock_entry.qty_delta` first, then the money columns** — and it does **not** name `visit`, `adults` or `children`. **This slice is the first `CHECK` on a non-money column and must not be merged into 404.** |
| **421** (the linter) | Owns the `StockEntry` append-only linter. **Not extended here.** |
| **06 / 29** (the KPI consumers) | Consume `party_size`. **Their formulas do not change.** |
| **427** (`PRAGMA foreign_keys`) | Not extended here. |

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. **Should the equality and the non-negativity be one constraint or two?** ⭐ **Recorded default: two separate `CHECK` constraints, each named.** Reason: they are two different rules with two different failure messages, and feature 423's *Open questions* 1 argues they must not be conflated — a negative count is not a count, and the diagnostic is different. ⭐ **The implementer may combine them into one constraint and must record that choice and its reason.**
2. **Should `party_size` itself be rewritten after the visit is seated?** **Recorded default: not decided here.** ⭐ **Feature 533 owns `party_size`'s mutability, and this slice does not widen into it.** ⭐ **The interaction the implementer must record explicitly:** this constraint fires on **UPDATE** as well as INSERT, so **a `party_size` rewrite that breaks the triple is refused** — which means **533's rule and this constraint interact, and the implementer must say in the commit message whether that interaction is intended.** It is a *new* interaction: today nothing prevents the rewrite; after this slice the database refuses it.
3. **Does the existing live database already hold a contradictory triple?** **The parent cannot know without reading the owner's database.** ⭐ **The contract requires the implementer to CHECK and to REPORT the count, and forbids deleting or rewriting a row to make the count zero.** This is feature 522's rule, applied here: **the guard may fail to apply to an existing database; resolving that is an operational step for the owner.**
4. **Should `party_size` be *derived* from `adults + children` instead of being sent by the client?** **Recorded default: no — not this slice.** Feature **423**'s *Open questions* 3 already records this as an owner decision and explains why the default stays with the check (*the charter's P0 row names three captured values, and changing that is a charter-level decision*). **This slice does not reopen 423's question** — it adds the database layer under whichever answer wins.
5. **What should the constraint's error message be?** ⭐ **Recorded default: name the rule and the three numbers** — feature 423's *Open questions* 4 already recorded this for the router (`"adults + children must equal party_size (got adults=4, children=0, party_size=2)"`), and **this slice's database error should say the same thing in the same words.** ⚠️ **Note the dialect difference:** SQLite and Postgres render constraint violations differently, and **the friendly message the waiter sees is the ROUTER's (423's), not the database's.** The database message is a fallback for writers that bypass the router.
6. **Should the constraint also cover `party_size >= 1`?** ⭐ **Recorded default: no — not this slice, and the reason is stated.** The equality clause plus the non-negativity clause already imply `party_size >= 0`; `party_size >= 1` would additionally forbid the empty party `(0, 0, 0)`. ⭐ **Whether an empty party is a legitimate state is feature 423's question** — its router rule rejects `adults + children < party_size`, which an empty party does not violate (`0 == 0`). **This slice must not decide it by side effect, and must not add a clause the router does not have.** If the owner decides an empty party is illegitimate, **that is a change to 423's router rule first**, and this slice's constraint follows it.

## Why this matters

**Because the number that counts the guests and the numbers that describe them are stored apart, and nothing keeps them together.**

The failure mode is quiet and it is not a crash. Nothing breaks. A party is seated — by the router, so the router's rule holds, and the row is correct at that instant. Then a migration script, a fixture loader, an admin tool, or **a future write path that is not `seat_party`**, writes a triple that does not add up. The database accepts it, because the database has never been asked to care.

And then the restaurant's own screen shows it:

```
Party 2 (2A · 7C) · AC
```

**Seven children at a table for two.** Or `Party 2 (4A · -2C)`. Or `Party 2 (0A · 0C)`.

**And the owner's numbers inherit it.** `spend_per_cover = bill.subtotal_items / party_size` (feature **06**) divides by the **smaller** number, and the cover count is `SUM(party_size)` (feature **29**). ⭐ **A contradictory triple does not make the formulas wrong — it makes the INPUT wrong, and the formula faithfully reports the wrong input.** Feature 423 said it exactly right: *"feature 06 is not wrong; the number it is handed can be wrong."* **With this slice, the number it is handed cannot be wrong in the first place.**

**⭐ And this is the instance the corpus pointed at and declined.** Feature 423's *Open questions* 2 recorded, in the corpus's own words, that a router-only rule *"leaves the other write paths unprotected"*, that **feature 404 owns the schema-level CHECK question**, and that *"if the owner wants the constraint, that is a separate, separately-gated feature — and it should land after 404."* **Two passes have since recorded 423's invitation and picked it zero times.** This pass picked it, executed the seven mutations that prove the hole is open, and found the second half of the rule that 423's *Open questions* 1 identified but did not close.

## Evidence

**First-party, executed on 2026-12-02** (`/opt/data/le31-brainstorm-2026-12-02-scripts/probe3.py`, re-runnable):

- **The constraint census, read back from the created database:** 10 tables, **0 `CHECK` constraints**, 1 `UNIQUE` constraint (`bill.visit_id`).
- **Seven mutations, all `ACCEPTED`, rowcount=1 each** — the table in *Description*.
- **The `visit` row after each mutation, read back** — `(2, 9, 0)`, `(2, 0, 7)`, `(2, 1, 0)`, `(2, 2, -5)`, `(2, -1, 0)`, `(2, 0, 0)`.

**The shipped surface, read (not paraphrased):**

- `backend/app/models.py`, `class Visit` — `party_size: int`, `adults: int`, `children: int = 0`. **No `__table_args__`, no `CheckConstraint`.**
- `index.html:491` — the floor card renders `` `Party ${t.party.size} (${t.party.adults}A · ${t.party.children}C) · ${t.server}` ``.
- `index.html:545` — the visit header renders the same three numbers.

**The corpus sweep** (1,143 files: 596 feature contracts + 547 HANDOFFs):

| pattern | files | hits | reading |
|---|---|---|---|
| `check\s*\(\s*adults` | 3 | 5 | 423's *Open questions* 2 (**the invitation**), 533, one spec |
| `adults.{0,30}\+\s*children.{0,40}(check\|constraint)` | 7 | 8 | 423's **router** rule and the neighbours' references — **no owning feature** |
| `(check\|constraint).{0,40}adults.{0,20}\+\s*children` | 5 | 13 | 423 (**9**), 533, specs — **423's own deferral** |
| `party_?composition.{0,40}(constraint\|check)` | **0** | **0** | ⭐ **no feature owns the schema-level rule** |
| `visit.{0,40}constraint.{0,40}adults` | **0** | **0** | ⭐ **no feature owns a `visit` constraint on the triple** |
| `negative.{0,30}children` | 2 | 7 | 423's *Open questions* 1 (**the second half**), one spec |

**⭐ THE NEIGHBOUR'S OWN WORDS, READ BEFORE PICKING (the method, applied):**

- **423's *Out of scope*:** *"**Any schema change.** The rule is enforced **in the router**, at the write site … A `CHECK (adults + children = party_size)` constraint is **named as a possible second layer** but **not taken here** — see *Open questions* 2."*
- **423's *Open questions* 2:** the verbatim invitation, quoted in full above.
- **423's *Open questions* 1:** the non-negativity half, quoted in full above.
- **404's *Scope*:** *"**`CHECK` constraints on the columns where corruption is currently silent** — `stock_entry.qty_delta` first, then **the money columns**"* — **`visit`, `adults` and `children` are not named.**
- **414's *Out of scope* (in 423):** *"A party of 4 at a 4-seat table with `adults=2, children=2` is fine; a party of 2 at a 4-seat table with `adults=4` is **this** feature's defect and not feature 414's."*
- **533's subject** is `party_size`'s mutability alone; it does not name the triple's internal relation.

**⭐ THE CANDIDATES THIS PASS REJECTED, AND WHY (recorded so the next pass does not re-probe them):**

| candidate | rejected because |
|---|---|
| the catalogue's delete/retire path | ⭐ **OWNED** — feature **522** (*"A delete path for `MenuItem` that is refused when the item has history"*) and feature **438** (*the availability flag*). 522's *Open questions* 1 records a **recorded default** (*"a dish with no `Batch` and no `OrderItem` is deletable; one with either is not"*) — so there is **no unrecorded default** to pick. |
| `StockEntry.ref_order_item_id` has no foreign key | ⭐ **OWNED** — feature **426**, titled for it. Executed to confirm the defect is real (`UPDATE stock_entry SET ref_order_item_id = 9999` **ACCEPTED**, `order_item 9999` does not exist) — **but it is already filed.** |
| `menu_item.is_prepared` mutability | ⭐ **OWNED** — feature **550** lists `menu_item.is_prepared` in its scope and then **explicitly excludes it by recorded default** (*"`is_prepared` is **EXCLUDED** from this slice's immutability rule"*). It is a **neighbour's deliberate exclusion with a stated reason** — not an unowned instance. |
| the shipped seat form's `children` bound | ⭐ **OWNED** — feature **466** (*"**The `Children` input must be bounded relative to `Party size`**"*). |
