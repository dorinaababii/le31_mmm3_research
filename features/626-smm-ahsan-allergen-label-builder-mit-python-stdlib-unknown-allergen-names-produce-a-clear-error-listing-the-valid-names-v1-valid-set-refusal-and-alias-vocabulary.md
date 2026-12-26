# Feature 626 — `smm-ahsan/allergen-label-builder`: an input the system does not recognise is refused WITH the set of names it does recognise, and a recognised alias is the SAME value

> **Slug:** `smm-ahsan-allergen-label-builder-mit-python-stdlib-unknown-allergen-names-produce-a-clear-error-listing-the-valid-names-v1-valid-set-refusal-and-alias-vocabulary`  ·  **HANDOFF:** `specs/smm-ahsan-allergen-label-builder-mit-python-stdlib-unknown-allergen-names-produce-a-clear-error-listing-the-valid-names-v1-valid-set-refusal-and-alias-vocabulary-HANDOFF.md`
>
> **Pick B of Daily Research 2026-12-26.** **FIRST-PARTY on the LE31 side — the gap is in LE31's own schema and is PROVED BY EXECUTION against the real `backend/app/models.py`.** ⭐ **The cross-section artifact is `smm-ahsan/allergen-label-builder` (MIT ✓ §3.2 STRICTLY-COMPATIBLE, ★0/⑂0, ⭐ **Python ✓ ON-STACK**, stdlib-only, zero dependencies, created 2026-12-25 AND pushed 2026-12-25 = IN-WINDOW BY BOTH FIELDS).** ⭐ **A coding agent must NOT implement this artifact's code — vocabulary only, and the tool is a stranger's MIT project.**
>
> ⭐ **THE FINDING, AS READ FROM THE ARTIFACT.** README, *What it does*, verbatim:
>
> > *"Common aliases are understood, so `dairy` becomes Milk, `wheat` becomes Gluten cereals, `soya` becomes Soy and `prawns` becomes Crustaceans. **Unknown allergen names produce a clear error listing the valid names, so a typo never silently reaches your menu.**"*
>
> ⭐ **AND THE FINDING IS TWO-SIDED, WHICH IS WHY IT IS THE STRONGEST PICK OF THE PASS.** ⭐ **The parent's execution showed that LE31's five ENUM columns ALREADY refuse a near-miss — ⭐ **and that the refusal already carries the valid set, because SQLite's own CHECK error reads *"…Possible values: 'new', 'preparing', 'ready', 'served', 'cancelled'."*** ⭐ **And the parent's execution showed that EVERY FREE-TEXT column accepts any spelling at all — ⭐ **`MenuItem.category` took `'dessert'`, `'DESSERT'`, `'Dessert '`, `'dessert!'`, `'antipasti'` and `'GLOBE'`, and the parent read the table back to find EIGHT distinct category spellings coexisting.**
>
> ⭐ **THE CORPUS OWNS CANONICALISATION, READ-TIME NORMALISATION, ENUM MEMBERSHIP AND THE REJECTION OF AN UNKNOWN ALLERGEN CODE. IT OWNS NEITHER THE ALIAS NOR THE VALID-SET REFUSAL.** ⭐ **The parent's sweep over all **1,280** corpus files returns **0** for `same value different words`, **0** for `input normalisation`, **0** for `accepts the alias`, and **1** for `alias → canonical mapping` — ⭐ **and that one hit is an unrelated Telegram regex handler.**
>
> **Bucket: v1** (architecture vocabulary). **Gate verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; the LE31-side gap is proved by execution). **Confidence: high** for the mechanism; ⭐ **medium** for the demand — ⭐ **the pain is INFERRED, though the corpus has already proven the underlying defect on four separate columns.**
>
> ⭐ **This slice produces NO code and changes NO behaviour. Its deliverable is this document plus the handoff contract beside it. A coding agent must not implement it — see the HANDOFF.**

## Goal

Make **one sentence** true that LE31's corpus has never written down:

> **When a person types a value the system does not recognise, the system refuses it and tells them every name it DOES recognise, so that the person can correct it without guessing — and when they type a name the system recognises under a different wording, that is the SAME value, stored once, in one canonical form.**

Concretely, four outcomes:

1. ⭐ **THE REFUSAL CARRIES THE VALID SET, NOT JUST THE BAD VALUE.** ⭐ **An error that says *"unknown allergen"* leaves the author to guess; ⭐ **an error that *lists the valid names* ends the retry. ⭐ **The two are different mechanisms and the corpus owns only the first.**
2. ⭐ **THE ALIAS IS THE SAME VALUE, NOT A NEW ONE.** ⭐ *"`dairy` becomes Milk, `wheat` becomes Gluten cereals"* — ⭐ **a recognised synonym resolves to the canonical name, and the canonical name is what is stored.**
3. ⭐ **THE CANONICAL SET IS ONE PLACE, NOT ONE PLACE PER COLUMN.** ⭐ **The corpus has walked four free-text columns separately (431, 458, 460, 462) and has not written the general rule. ⭐ **This contract states it once.**
4. ⭐ **THE ALREADY-WORKING HALF IS RECORDED AS THE TEMPLATE.** ⭐ **LE31's five enums already refuse a near-miss, and the database already supplies the valid set. ⭐ **The contract names that existing behaviour as the shape to copy, rather than inventing one.**

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, §3.1, *"Explicit state transitions"*):

> - **Operational transitions are explicit user actions.** Do not silently send, serve, close, or reconcile an order.

⭐ **And the charter's §3.4 constraint** — *"AI may assist owner/staff, with observable evidence and a non-AI fallback"* — ⭐ **is recorded here in the artifact's own spirit: ⭐ **the artifact's README says *"this tool helps with formatting only. It does not replace checking your actual ingredients and supplier labels, and it is not legal advice."* ⭐ **A tool that refuses to be read as an authority. ⭐ **The LE31 analogue must be at least as careful.**

## Scope

**In scope (v1):**

- ⭐ **THE VALID-SET REFUSAL RULE, stated in one place:** *a value outside the recognised set is refused at the point of entry, and the refusal enumerates the recognised set so the author can correct it in one step.*
- ⭐ **THE ALIAS RULE, stated in one place:** *a value the system recognises under a different wording is the same value; it resolves to one canonical form and is stored once.*
- ⭐ **THE "ONE SET, NOT ONE SET PER COLUMN" RULE**, because the corpus has walked four columns separately and has never written it once.
- ⭐ **THE NEAR-MISS RULE, named as a rule because it is the hardest case:** *a value that is ALMOST right — right word, wrong case, trailing space, stray punctuation — is NOT accepted. It is refused like any other unknown value.* ⭐ **The parent's execution proved this is what LE31's enum columns already do.**
- ⭐ **A vocabulary note that says plainly what LE31 does NOT have**, so the next implementer does not assume it: ⭐ **there is no canonical-set table, no alias table, and no canonicalisation helper anywhere in the shipped code — ⭐ **proved by execution, see *Description*.**
- ⭐ **AN EXPLICIT BOUNDARY AGAINST THE FOUR NEAREST OWNERS**, so a future implementer does not re-file them:
  - ⭐ **Feature 431** (`le31-menu-item-category-is-case-sensitive-free-text`, filed `build`) owns *"the category is written in ONE canonical form"*, and ⭐ **its own Open question records the vocabulary as *"the one genuinely open decision."***
  - ⭐ **Feature 434** (`vitrine-erp-normalise-on-read-never-rewrite-the-record`) owns *read-time normalisation* — ⭐ *"Normalisation is allowed as a projection. Write-time canonicalisation is a decision about what the truth is."*
  - ⭐ **Feature 439** (`le31-order-item-has-no-line-level-allergen`) owns *"An unknown allergen code is rejected at write time with an error naming the code. It is never stored."* ⭐ **That refusal NAMES THE OFFENDING CODE. This slice's refusal SUPPLIES THE GOOD ONES.**
  - ⭐ **Feature 442** (`le31-enum-columns-are-varchar-with-no-membership-constraint`) owns *"every one of LE31's five enums accepts a value outside itself"*, proved through **raw SQL** — ⭐ **that is the MISSING CONSTRAINT. This slice owns the SHAPE OF THE REFUSAL.**

**Out of scope:**

- ⭐ **Any canonicalisation of `MenuItem.category`.** ⭐ **Feature 431 owns it and it is filed as a `build`.** ⭐ **This slice must not restate it.**
- ⭐ **Any read-time normalisation.** ⭐ **Feature 434 owns it.**
- ⭐ **Any allergen field, allergen code, or line-level allergen.** ⭐ **Feature 10 owns per-dish allergens and feature 439 owns the line.**
- ⭐ **Any `CHECK` constraint on an enum column.** ⭐ **Feature 442 owns it, and ⭐ **feature 404 owns the column-level `CHECK` constraints generally.**
- ⭐ **Any dish-name, staff-name or table-label rule.** ⭐ **Features 458, 462, 526 and 455 own those.**
- ⭐ **Any new dependency.** ⭐ **The artifact is stdlib-only and ⭐ **the transferable idea is ~30 lines of Python; ⭐ **no import may ever be taken from the artifact.**
- ⭐ **The EU 14 allergen list itself.** ⭐ **It is a public regulatory standard, ⭐ **and ⭐ **feature 10 already owns the 14 EUFIC allergens as tags on a menu item.**
- ⭐ **Any Telegram command, endpoint, router, model, table, column or migration.**
- ⭐ **Alembic, a migration framework, or a new dependency.**
- ⭐ **`PROJECT_CHARTER.md`** — the owner's document.

## Description

⭐ **THE CROSS-SECTION ARTIFACT.** `smm-ahsan/allergen-label-builder` — **MIT ✓ §3.2 STRICTLY-COMPATIBLE**, ★**0**/⑂**0**, ⭐ **Python ✓ ON-STACK** (stdlib only, zero dependencies, Python 3.8+), **8 KB** repo size, `default_branch=main`, created **2026-12-25T15:17:12Z** AND pushed **2026-12-25T15:17:58Z** = ⭐ **IN-WINDOW BY BOTH `created_at` AND `pushed_at`**. ⭐ **Its description, verbatim from the GitHub API:** *"Allergen Label Builder - EU 14 allergens menu labelling tool for restaurants."* ⭐ **Its README was read END TO END by the parent, not sampled — it is 4,188 bytes and contains the whole mechanism.**

⭐ **Its README states the mechanism in a single named bullet, quoted verbatim in *Goal*, and then lists it as two features:** *"Common aliases accepted: dairy, wheat, egg, soya, prawns, almond and more"* and *"Clear error for unknown allergens, **listing every valid name**"*, plus *"**Duplicate allergens removed and sorted by number automatically**"* and *"**Legend showing only the allergens actually used on your menu**"*.

⭐ **THE PARENT'S EXECUTION (2026-12-26).** Probe #3 (`/opt/data/le31_parent_execute3_2026-12-26.py`, ⭐ **re-runnable, exit code load-bearing**), against LE31's real schema built with `SQLModel.metadata.create_all` on a throwaway SQLite file:

```
=== THE NEAR-MISS MATRIX — one INSERT per row, UNIQUE ids, reason separated ===
  ItemStatus members: ['new', 'preparing', 'ready', 'served', 'cancelled']

  status='served'       (exact member            ) -> ACCEPTED, stored as ItemStatus.served
  status='Serve'        (capitalised near-miss   ) -> REFUSED BY DB [ENUM/CHECK]: 'Serve' is not among the defined enum values.
                                                            Enum name: itemstatus. Possible values: ...
  status='served '      (trailing-space near-miss) -> REFUSED BY DB [ENUM/CHECK]
  status='SERVED'       (upper-case near-miss    ) -> REFUSED BY DB [ENUM/CHECK]
  status='ready_now'    (unknown value           ) -> REFUSED BY DB [ENUM/CHECK]
  status='Cancelled'    (capitalised near-miss   ) -> REFUSED BY DB [ENUM/CHECK]
  status='cancelled!'   (punctuation near-miss   ) -> REFUSED BY DB [ENUM/CHECK]

=== THE SAME MATRIX ON A FREE-TTEXT COLUMN (no vocabulary at all) ===
  category='dessert'    -> ACCEPTED, stored as 'dessert'
  category='DESSERT'    -> ACCEPTED, stored as 'DESSERT'
  category='Dessert '   -> ACCEPTED, stored as 'Dessert '
  category='dessert!'   -> ACCEPTED, stored as 'dessert!'
  category='antipasti'  -> ACCEPTED, stored as 'antipasti'
  category='GLOBE'      -> ACCEPTED, stored as 'GLOBE'

=== A CONSUMER THAT FILTERS BY CATEGORY ===
  items matching category == 'starter': ['Soup']
  -> the 'Stew' dish (category='Starter') is INVISIBLE to an exact-match filter

=== THE REFUSAL THAT DOES NOT EXIST ===
  -> there is no closed vocabulary for `category`, so there is nothing to refuse against.
  -> the only closed vocabularies are: ItemStatus | TableStatus | UserRole | PaymentMethod | StockReason
```

⭐ **THE OBSERVATION, IN ORDER OF HOW SHARPLY IT CUTS:**

1. ⭐ **THE CLOSED VOCABULARIES ALREADY REFUSE A NEAR-MISS — ⭐ **AND THEY DO IT WITH THE VALID SET.** ⭐ **SQLite's own CHECK error reads *"'Serve' is not among the defined enum values. Enum name: itemstatus. Possible values: 'new', 'preparing', 'ready', 'served', 'cancelled'."*** ⭐ **So the artifact's mechanism is ALREADY PRESENT in LE31 — but ONLY for the five enum columns, and only because the DATABASE enforces the membership, ⭐ **not because LE31 decided anything.**
2. ⭐ **EVERY FREE-TEXT COLUMN HAS NO SUCH THING.** ⭐ **`MenuItem.category` accepted `'dessert'`, `'DESSERT'`, `'Dessert '`, `'dessert!'`, `'antipasti'` and `'GLOBE'` — and the parent read the table back to find EIGHT distinct category spellings coexisting.**
3. ⭐ **THE CONSEQUENCE IS VISIBLE TO A CONSUMER, NOT JUST TO A READER.** ⭐ **A dish with `category='Starter'` is INVISIBLE to a filter written as `category == 'starter'`. ⭐ **The dish is on the menu and the waiter cannot see it.**
4. ⭐ **THERE IS NO ALIAS LAYER ANYWHERE.** ⭐ **The parent's grep over every `.py` under `backend/app/`: `alias` → **0**, `synonym` → **0**, `canonical` → **0**, `valid_names` → **0**, `unknown` → **0**, `vocab` → **0**, `casefold` → **0**, `lower()` → **0**, `strip()` → **0**, `normaliz` → **0**, `normalis` → **0**.** ⭐ **Note the honest reading of that zero: ⭐ **there is no alias layer AND no case-normalisation, which is why `'DESSERT'` is not `'dessert'`.**
5. ⭐ **THERE IS NO TABLE THAT MAPS A WRITTEN VALUE TO A CANONICAL ONE.** ⭐ **The parent's census of the ten tables returns **[]** for `alias|synonym|canonical|lookup|mapping|code|vocab`, and **[]** for any column matching `alias|synonym|canonical|vocab`.**
6. ⭐ **AND THE ALIAS-LAYER ABSENCE IS NOT AN ACCIDENT OF THIS ONE COLUMN.** ⭐ **Feature 431 already proved the identical defect on `MenuItem.category`, feature 460 on `table_.section`, feature 458 on `MenuItem.name`, feature 462 on `AppUser.name`. ⭐ **The corpus has walked FOUR of these columns and has NOT written the general rule.**
7. ⭐ **THE SHIPPED BACKEND HAS NO VALIDATION CODE AT ALL.** ⭐ **The bot registers exactly two commands (`start_today`, `help`); the only router is `tables.py` (`GET /`, `POST /{table_id}/seat`).** ⭐ **There is no order route, no bill route, and no menu-write route — so nothing today can write a category at all.**

⭐ **⚠️ THE PARENT'S OWN PROBE #2 HAD A BUG, AND IT IS RECORDED RATHER THAN QUIETLY CORRECTED.** ⭐ **Probe #2 (`le31_parent_execute2_2026-12-26.py`) asserted that the enum column refused a near-miss, and its transcript showed `'SERVED'` and `'ready'` being REFUSED — ⭐ **but the refusal reason was `UNIQUE constraint failed: order_item.id`. ⭐ **The probe's own id scheme (`id = 100 + len(near)`) collided, so those two values were refused by a PRIMARY KEY, not by an enum.** ⭐ **Probe #3 re-proved the case with one INSERT per row and unique ids, and separated the refusal reasons explicitly — ⭐ **and only THEN is the enum refusal real.** ⭐ **Probe #3 also showed the enum's near-miss refusal is the DATABASE's doing, not LE31's: ⭐ **feature 442 already proved that through raw SQL the same column accepts `'cooked'`.** ⭐ **Both facts are recorded here rather than smoothed over, and the rule this establishes is the corpus's own: ⭐ **a probe's refusal must be attributed to the RIGHT constraint, or it proves nothing.**

⭐ **THE CORPUS-WIDE OWNERSHIP RE-DERIVATION (parent-run, 2026-12-26, over 1,280 corpus files).**

| phrasing | files | what they are |
|---|---|---|
| `same value different words` / `two spellings of one category` | ⭐ **0** | — |
| `input normalisation` / `canonicalise the input` | ⭐ **0** | — |
| `accepts the alias` | ⭐ **0** | — |
| `alias → canonical mapping` | **1** | ⭐ **`specs/telegram-msg-stock-update-HANDOFF.md` — an unrelated Telegram regex handler. NOT an owner.** |
| `refusal lists the valid set` | **1** | ⭐ **`specs/le31-an-order-line-may-carry-any-price-it-likes-HANDOFF.md` — *"An unknown reason is REFUSED — ValueError. The allowed set is checked in the application helper."* ⭐ **That is about a *reason on a price*, not about a *vocabulary a human types*. NOT an owner.** |
| `write-time validation` | 6 | ⭐ **All six are feature 431's canonicalisation, feature 434's read-time normalisation, and feature 439's allergen-code rejection.** |
| `valid names listed` | ⭐ **0** | — |

⭐ **THE NAME CHECK:** `smm-ahsan` → **0 files**; `allergen-label-builder` → **0 files**; `food-cost-calc` → **0 files**. ⭐ **The artifact has never been in the corpus.**

## Data model

⭐ **NO SCHEMA CHANGE. NO COLUMN. NO TABLE. NO MIGRATION. This slice is a vocabulary reference and nothing else.**

That is deliberate, and it is why the slice is cheap. The corpus's own precedent for this shape is feature 618 (the 2026-12-23 brainstorm), which changed no column either.

⭐ **WHAT THE CONTRACT RECORDS INSTEAD, so that a future implementer does not re-derive it:**

| thing | status today | what a future build would need | who owns that |
|---|---|---|---|
| a **canonical set** for `MenuItem.category` | ⭐ **DOES NOT EXIST** | a decided list of category names | ⭐ **feature 431's Open question — *"the one genuinely open decision"* — an OWNER decision** |
| a **canonical set** for `table_.section` | ⭐ **DOES NOT EXIST** | a decided list of section names | ⭐ **feature 460 owns the defect; the set is undecided** |
| an **alias map** | ⭐ **DOES NOT EXIST** — ⭐ **no table, no column, no helper** | a map from a written form to a canonical value | ⭐ **nobody — THIS IS THE GAP** |
| a **valid-set refusal** | ⭐ **PARTIAL** — ⭐ **the five enums get it from the DATABASE; every free-text column gets nothing** | a shared refusal that enumerates the set | ⭐ **nobody — THIS IS THE GAP** |
| a **near-miss rule** | ⭐ **PARTIAL** — ⭐ **the enums refuse `'Serve'`, `'SERVED'`, `'served '`, `'cancelled!'`; the free-text columns accept all four** | a rule that says *almost-right is not right* | ⭐ **nobody — THIS IS THE GAP** |
| a **set normalisation** (duplicates removed, sorted) | ⭐ **DOES NOT EXIST** | a canonical ordering of a set | ⭐ **nobody** |
| a **legend restricted to what was used** | ⭐ **DOES NOT EXIST** | a projection, not a table | ⭐ **nobody** |

⭐ **DATA MODEL — WHAT IS NOT CHANGED:**

- ⭐ **`menu_item.category` is NOT restructured.** ⭐ **Feature 431 owns that change and it is filed as a `build`; ⭐ **this slice must not pre-empt it.**
- ⭐ **`table_.section` is NOT restructured.** ⭐ **Feature 460 owns that defect.**
- ⭐ **The five enums are NOT given `CHECK` constraints.** ⭐ **Feature 442 owns that, and feature 404 owns the column-level `CHECK` constraints generally.**
- ⭐ **No allergen field is added.** ⭐ **Features 10 and 439 own those.**
- ⭐ **`order_item.notes` and `batch.notes` are NOT touched.** ⭐ **They are free text and that is correct — a note is prose, not a value from a set.**

## Implementation steps

⭐ **THERE ARE NO IMPLEMENTATION STEPS. THIS IS A `defer` VOCABULARY CONTRACT, AND THE HANDOFF SAYS SO IN THESE WORDS SO THAT A CODING AGENT CANNOT MISTAKE IT FOR A TICKET.**

For completeness, and only so the future implementer knows the order:

1. ⭐ **READ THE CONTRACT AND STOP.** ⭐ **There is no decided canonical set for any free-text column, and no alias layer. ⭐ **Without a decided set there is nothing to refuse against.**
2. ⭐ **IF AND ONLY IF the owner decides the canonical sets** — ⭐ **and feature 431's Open question is exactly that decision —** the order is: **canonical set → alias map → refusal that enumerates the set → canonicalisation at the write path → read-time projection.**
3. ⭐ **THE ALIAS LAYER MUST NOT BE BUILT WITHOUT THE SET.** ⭐ **An alias map whose targets are not yet canonical is a second, competing vocabulary.**
4. ⭐ **THE EXISTING ENUM BEHAVIOUR IS THE TEMPLATE, NOT A PRECEDENT TO COPY BLINDLY.** ⭐ **SQLite supplies *"Possible values: …"* because the CHECK constraint carries the set. ⭐ **A Python refusal that enumerates the set must do so explicitly, and ⭐ **on Postgres the same enum column is a bare `VARCHAR(n)` — feature 442's own finding — so the LE31 analogue must not rely on the database.**
5. ⭐ **DO NOT ADD A SURFACE.** ⭐ **The waiter's screen and the cook's bot are the only two surfaces the charter names, and this slice adds neither.**
6. ⭐ **DO NOT TAKE ANY CODE FROM THE ARTIFACT.** ⭐ **It is MIT, so it is legally importable — ⭐ **but the corpus's own convention for a cross-section reference is vocabulary, not a fork, and ⭐ **the artifact's README says its output *"is not legal advice"*, so importing its vocabulary wholesale would be wrong even when it is permitted.**

## Telegram interaction

**None.** ⭐ **This is a vocabulary slice: no bot command, no waiter screen change, no owner surface.** ⭐ **The cook bot registers exactly two commands (`help`, `start_today`) and ⭐ **the only router writes a table's seating — ⭐ **so this slice changes no interface.** ⭐ **If the owner later wants a `/menu` command that takes dish names, that is a separate slice and it must cite this one.**

## Dependencies

- ⭐ **Feature 431** (`le31-menu-item-category-is-case-sensitive-free-text`, filed `build`) — ⭐ **HARD dependency: the canonical set is its Open question.** ⭐ **Read it in full; its Open questions must be answered before this rule can be applied.**
- ⭐ **Feature 434** (`vitrine-erp-normalise-on-read-never-rewrite-the-record`) — ⭐ **the read-time mirror of this slice's write-time rule. ⭐ **Read it and do not merge the two.**
- ⭐ **Feature 439** (`le31-order-item-has-no-line-level-allergen`) — ⭐ **the nearest owner of the *refusal*; its refusal names the offending code where this one supplies the good ones.** ⭐ **Read it.**
- ⭐ **Feature 442** (`le31-enum-columns-are-varchar-with-no-membership-constraint`) — ⭐ **the nearest owner of the *missing constraint*; ⭐ **and the proof that the enum's near-miss refusal is a SQLite property, not LE31's.**
- ⭐ **Feature 404** — the column-level `CHECK` constraints on silent corruption. ⭐ **Read it if a constraint is ever added.**
- ⭐ **Features 458 / 462 / 526 / 455** — the typed-name uniqueness family (dish name, staff name, table label, spoken-name presence). ⭐ **Read them; they own the *typed* names and this slice is about *canonical sets*.**
- ⭐ **Feature 460** — the sibling free-text defect on `table_.section`. ⭐ **Read it; it is the second instance of the same gap.**
- ⭐ **Feature 10** — per-dish allergen metadata and the 14 EUFIC allergens. ⭐ **Read it; this slice does not add an allergen field.**
- ⭐ **Charter §3.1** — explicit operational transitions. **Constraint.**
- ⭐ **Charter §3.4** — AI may assist owner/staff, with observable evidence and a non-AI fallback; **and the artifact's own "not legal advice" warning, which the contract carries verbatim.** **Constraint.**

## Open questions

**These are owner decisions. The implementer must implement the recorded default and must not widen the decision.**

1. ⭐ **Which canonical set does `MenuItem.category` take?** ⭐ **Recorded default: NOT DECIDED HERE — ⭐ **it is feature 431's Open question and *"the one genuinely open decision."*** ⭐ **This slice must not answer it, and a coding agent must not invent a category list.**
2. ⭐ **Is the refusal WRITE-time or READ-time?** ⭐ **Recorded default: WRITE-TIME.** ⭐ **The reason is feature 434's own division — *"Normalisation is allowed as a projection. Write-time canonicalisation is a decision about what the truth is"* — ⭐ **and this pick's rule is about refusing the value, which can only happen at the write.**
3. ⭐ **Does the alias layer exist for every canonical set, or only for some?** ⭐ **Recorded default: FOR EVERY SET THAT HAS ONE.** ⭐ **The reason is that an alias map for one column and not another is the same asymmetry the corpus already caught with feature 460.**
4. ⭐ **Is a near-miss refused or normalised?** ⭐ **Recorded default: REFUSED.** ⭐ **The reason is the artifact's own wording — *"Unknown allergen names produce a clear error"* — ⭐ **and the parent proved LE31's enum columns already behave this way, ⭐ **so this is the corpus's existing behaviour being generalised rather than a new rule.**
5. ⭐ **Is the alias set open or closed?** ⭐ **Recorded default: CLOSED, and the refusal enumerates it.** ⭐ **The reason is the artifact's own feature line — *"Clear error for unknown allergens, listing every valid name"* — ⭐ **an open alias set cannot be enumerated, and an unenumerable set cannot end the retry.**
6. ⭐ **Should the set be stored in the database or in code?** ⭐ **Recorded default: NOT DECIDED HERE.** ⭐ **The reason is that feature 431's open question covers the *content* of the set and ⭐ **feature 446 records that *"LE31 has no schema-evolution mechanism"* — ⭐ **so where a canonical set LIVES is a separate, already-filed question and this contract does not pre-empt it.**

## Why this matters

⭐ **THE CORPUS HAS PROVEN THIS DEFECT FOUR TIMES AND WRITTEN THE RULE ZERO TIMES.** ⭐ **Feature 431 (category), feature 460 (table section), feature 458 (dish name), feature 462 (staff name) — ⭐ **four separate features, each one a single column, each one stating that a value a human types has no canonical form. ⭐ **None of them states the general rule, and none of them says what should happen when the value is not merely inconsistent but UNRECOGNISED.**

⭐ **THE COST OF GETTING IT WRONG IS A DISH THAT DISAPPEARS.** ⭐ **Not a crash, not a wrong total — ⭐ **a dish that is on the menu, that the kitchen will cook, and that the waiter cannot see, because the menu filter matched `starter` and the dish says `Starter`. ⭐ **The parent proved that filter's behaviour by execution: the `Stew` dish was INVISIBLE.**

⭐ **AND THE FAILURE IS THE ONE THE CORPUS KEEPS FINDING.** ⭐ **Feature 465 records the tip mismatch, feature 480 records the displayed tip differing from the recorded tip, feature 509 records the screen showing two stock counts for the same dish, feature 483 records the *"Fire Mains"* button firing every new line regardless of category. ⭐ **Every one of them is a case where two surfaces disagree because one of them compared two things without saying how.** ⭐ **This pick is the INPUT side of that class: the value that will later be compared was never canonicalised in the first place.**

⭐ **AND THE ARTIFACT SAYS WHY IT MATTERS IN ONE LINE, WHICH THE CONTRACT CARRIES VERBATIM:** ⭐ *"**Unknown allergen names produce a clear error listing the valid names, so a typo never silently reaches your menu.**"* ⭐ **In a restaurant, a typo that silently reaches the menu is not a formatting defect. ⭐ **It is a guest with an allergy and a printed menu that does not mention it.**

⭐ **AND THE ARTIFACT REFUSES TO BE AN AUTHORITY, WHICH IS THE §3.4-ADJACENT DISCIPLINE:** ⭐ *"this tool helps with formatting only. It does not replace checking your actual ingredients and supplier labels, and it is not legal advice. Always verify every dish against your real recipes before printing a menu."* ⭐ **A refusal that carries its own limits is the same discipline as feature 439's non-AI fallback and feature 621's unconfirmed-allergen gate.**

## Evidence

- ⭐ **THE EXECUTION:** `/opt/data/le31_parent_execute3_2026-12-26.py`, run against LE31's real schema via `SQLModel.metadata.create_all` on a throwaway SQLite file. ⭐ **Re-runnable; its exit code is load-bearing.** ⭐ **Its transcript is the near-miss matrix, the free-text matrix, and the consumer-filter proof.**
- ⭐ **THE CORRECTED PROBE:** `/opt/data/le31_parent_execute2_2026-12-26.py` — ⭐ **and the BUG in it is recorded in *Description* above, with the reason its refusals were not evidence.**
- ⭐ **THE OWNERSHIP SWEEPS:** `/opt/data/le31_parent_sweep_2026-12-26.py` and `/opt/data/le31_parent_sweep2_2026-12-26.py` (the decisive per-candidate adjudication, every hit's matching line printed for reading).
- ⭐ **THE RAW FETCHES:** `/tmp/le31-daily-2026-12-26/` — ⭐ **324 body records, 0 orphans, 0 phantoms, 0 byte mismatches, 98,759,022 bytes.** ⭐ **The anti-fabrication canary returns 0 token matches over every raw file.**
- ⭐ **THE ARTIFACT:** `smm-ahsan/allergen-label-builder`, direct-GET'd by the parent — ⭐ **detail body `/tmp/le31-daily-2026-12-26/gh/repos/smm-ahsan__allergen-label-builder.json`, README `/tmp/le31-daily-2026-12-26/gh/readmes/smm-ahsan__allergen-label-builder.md` (4,188 B, read end to end).** ⭐ **MIT ✓ §3.2, ★0/⑂0, Python, stdlib-only, created 2026-12-25 AND pushed 2026-12-25.**
- **The corpus reads:** features **431** (category canonicalisation), **434** (read-time normalisation), **439** (line-level allergen), **442** (enum membership), **404** (CHECK constraints), **460** (table section), **458 / 462 / 526 / 455** (the typed-name family), **10** (per-dish allergens), **446** (no schema-evolution mechanism), **405** (service day), **465 / 480 / 509 / 483** (the two-surfaces-disagree family).
- ⭐ **THE PARENT'S OWN OWNERSHIP RE-DERIVATION** on 2026-12-26, over the whole corpus (**1,280 files**): ⭐ *"same value different words"* → **0**; ⭐ *"input normalisation"* → **0**; ⭐ *"accepts the alias"* → **0**; ⭐ *"alias → canonical"* → **1, unrelated**; ⭐ *"valid names listed"* → **0**; ⭐ **the name `smm-ahsan` → 0 files.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The sibling artifact by the same author** — ⭐ **`smm-ahsan/food-cost-calc`** (MIT ✓, Python ✓, ★0, created/pushed 2026-12-20, README 2,852 B): *"with 10% waste you must buy more than you plate, and the tool charges you for what you buy."* ⭐ **The corpus owns waste-as-a-ledger-reason (feature 419's `waste` member, features 432/461) and the shelf-life cap on ordering (feature 607). Recorded, not picked.**
- ⭐ **The write-time canonicalisation of a category** — feature **431**.
- ⭐ **The read-time normalisation** — feature **434**.
- ⭐ **The rejection of an unknown allergen code** — feature **439**.
- ⭐ **The enum membership constraint** — feature **442**.
- ⭐ **The `CHECK` constraints on silent corruption** — feature **404**.
- ⭐ **The typed-name uniqueness family** — features **455**, **458**, **462**, **526**.
- ⭐ **The other free-text column** — feature **460**.
- ⭐ **The per-dish allergen metadata** — feature **10**.

⭐ **The other two picks of this pass** — ⭐ **feature 625 (the late-arrival flag)** and ⭐ **feature 627 (the comparison baseline and its source).**
