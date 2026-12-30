# Feature 637 — `traqx-factory-restaurant-menu-import-guide-a-size-s-price-is-added-to-the-dish-s-price-it-is-not-the-full-price-v1-price-composition-vocabulary` (defer)

> **Slug:** `traqx-factory-restaurant-menu-import-guide-a-size-s-price-is-added-to-the-dish-s-price-it-is-not-the-full-price-v1-price-composition-vocabulary`  ·  **HANDOFF:** `specs/637-traqx-factory-restaurant-menu-import-guide-a-size-s-price-is-added-to-the-dish-s-price-it-is-not-the-full-price-v1-price-composition-vocabulary-HANDOFF.md`
>
> **Pick A of Daily Research 2026-12-30.** ⭐ **THIRD-PARTY mechanism, FIRST-PARTY gap.** ⭐ **The mechanism is read verbatim from the in-window README of `traqx-factory/restaurant-menu-import-guide`; ⭐ **the LE31-side gap is proved by EXECUTION against LE31's real `backend/app/models.py` on 2026-12-30 by the parent.**
>
> ⭐ **⚠️ THIS IS A `defer` ARTIFACT — A CODING AGENT MUST NOT IMPLEMENT IT.** ⭐ **This contract authorises NO column, NO route, NO write path, NO migration. ⭐ **Its whole output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
>
> ⭐ **⚠️ THE LICENCE MUST NOT BE ROUNDED UP.** ⭐ **`traqx-factory/restaurant-menu-import-guide` returns NO `license` object — the GitHub API gives `license.spdx_id = None` — ⭐ **so it is NOASSERTION, and per the corpus's own `github-spdx-case-sensitive-license-filter` rule an absent SPDX id is NOT a permissive licence.** ⭐ **The repository is a **4 KB documentation-only project with no language and no code at all** (it is a migration guide between two OTHER vendors' file formats, GloriaFood → Square). ⭐ **Nothing may be taken from it. Only its stated rule may be carried.**
>
> ⭐ **AND THIS PICK IS NARROWER THAN THE ARTIFACT ON PURPOSE.** ⭐ **The artifact's guide carries a whole migration procedure (fetch a key, transform a file, fill a vendor's blank template, import, test); ⭐ **the corpus owns the nearby ground (features 386/387 the option shape, 435 the bill's membership, 444 the price's history, 449 the price's provenance), ⭐ **and *one* rule in the guide is un-owned — that a stored price may be a COMPONENT of the price charged. ⭐ **Only that rule is taken.**

## Goal

Make **one sentence** true that LE31's storage layer cannot deliver:

> **A stored price may be a component of the price charged, not the price charged. LE31 has no vocabulary for the difference, and therefore no way to say which one a stored number is.**

Concretely, four outcomes:

1. ⭐ **The rule is stated as a NAMED distinction**, in the artifact's own words: ⭐ **a size's price is *added to* the dish's price — *"It isn't the full price."*** ⭐ **LE31's vocabulary has `MenuItem.unit_price` (the catalogue price) and `OrderItem.unit_price` (the line price) and no word for *the parts a price is made of*.**
2. ⭐ **The rule is stated in the NEGATIVE, because that is where the damage lives**: ⭐ **the artifact's own warning — *"If you copy it across as it is, you could sell a large pizza for 3.50."*** ⭐ **A stored price that is a component is not a smaller number; it is a number whose MEANING is different, and copying it as if it were the whole price is a silent under-charge.**
3. ⭐ **The gap is stated with the schema's own words**: ⭐ **the schema's seven price-bearing columns, and the proof that not one of them says what it is made of.**
4. ⭐ **The rabbit hole is NAMED**: ⭐ **a `base_price` column on `OrderItem` buys nothing unless the *charged* price is DERIVED from the parts — ⭐ **so a column without a derivation is the same failure the corpus has already recorded twice (feature 374's `qty_remaining`, feature 391's `variance`), wearing a third hat.**

## Scope

**In scope (v1, vocabulary — `defer`):**

- ⭐ **A written statement of the price-composition rule**: ⭐ **a stored price may be a component of the price charged; the two are different numbers with the same name, and the difference must be stated at the point of storage.**
- ⭐ **The measured LE31-side gap**, with the parent's execution output quoted.
- ⭐ **The explicit boundary with each of the four neighbours** (449, 435, 386/387, 444) — see *Out of scope*.
- ⭐ **The artifact's own stated limits** — *"We haven't used a real restaurant's menu or done an import in a Square account"* — ⭐ **recorded, so a future pass does not cite this guide as a field-tested rule.**
- ⭐ **A recorded note that the artifact is a text file about two other vendors' file formats, not restaurant software.**


## Out of scope

- ⭐ **Any schema change.** No `base_price`, no `price_component`, no `Option`, `OptionGroup`, `Modifier` or `Variant` model. ⭐ **The columns do not exist and this feature does not add them.**
- ⭐ **Where the line's price comes from.** ⭐ **That is feature 449** (*"an order line may carry any price it likes"*, `build`) — verbatim from its Goal: *"Make an order line's price **come from the menu**, and make any departure from the menu price **an explicit, deliberate act**."* ⭐ **449 owns the PROVENANCE of a price. This feature owns what a price is MADE OF. The two are adjacent and must not be merged — a reviewer must be able to check each on its own.**
- ⭐ **What the bill is made of.** ⭐ **That is feature 435** (*bill-line membership*): *"Make the bill say what it is made of"* — ⭐ **but the bill's members are `order_item` ROWS, not price components. A bill made of lines is not a price made of parts.**
- ⭐ **Whether a size exists at all.** ⭐ **That is features 386 and 387** (the option-group/value shape). ⭐ **This feature does not argue that LE31 needs variants — feature 386 already records that `MenuItem` cannot express an option.**
- ⭐ **The price's history.** ⭐ **That is feature 444** (the price-change trace). ⭐ **How a price changed is not what a price is composed of.**
- ⭐ **The bill-close route** — feature 415. ⭐ **The bill's membership** — feature 435. ⭐ **The tax rate home** — feature 408. ⭐ **The tip formula and the money rules** — features 408, 410, 411, 420. ⭐ **`MenuItem.unit`** — feature 392. ⭐ **`MenuItem.is_prepared`** — feature 398.
- ⭐ **Any migration, any alembic change, any change to `PROJECT_CHARTER.md`, any new pip dependency.**
- ⭐ **Any adoption of the artifact's content.** ⭐ **The guide's worked example uses a *made-up* menu and a *fictional* migration. Nothing in it is LE31 data.**

## Description

### What the source actually says

`traqx-factory/restaurant-menu-import-guide`'s README, read raw by the parent on 2026-12-30, states the rule at line 28, verbatim:

> *"In GloriaFood's file, **a size's price is added to the dish's price. It isn't the full price.** We worked this out from the sample order GloriaFood publishes, so check a few against your old menu. **If you copy it across as it is, you could sell a large pizza for 3.50.**"*

and the worked table it attaches to that rule, verbatim (lines 32–33):

> `| Margherita 8.50, Small 0.00 | 8.50 | 8.50 |`
> `| Margherita 8.50, Large 3.50 | 12.00 | 12.00 |`

⭐ **The three columns are, in the guide's own words, the dish price, the size price, and what the customer pays.** ⭐ **The rule is therefore NOT "a size costs more" — it is "the size's number is an ADDEND, not a total".** ⭐ **A reader who treats `Large 3.50` as the price of a large pizza sells it for €3.50 instead of €12.00 — ⭐ **a 3.5× under-charge, produced by a data migration, with no error raised anywhere.**

### The gap in LE31's own schema, as observed

`backend/app/models.py`, read by the parent on 2026-12-30 (190 lines, 10 tables):

```python
class MenuItem(SQLModel, table=True):
    __tablename__ = "menu_item"

    id: int | None = Field(default=None, primary_key=True)
    name: str
    category: str
    unit_price: Decimal = Field(max_digits=10, decimal_places=2)
    unit: str = "piece"
    is_prepared: bool = True
    photo_url: str | None = None


class OrderItem(SQLModel, table=True):
    __tablename__ = "order_item"

    id: int | None = Field(default=None, primary_key=True)
    visit_id: int = Field(foreign_key="visit.id", index=True)
    menu_item_id: int = Field(foreign_key="menu_item.id")
    qty: int = 1
    unit_price: Decimal = Field(max_digits=10, decimal_places=2)
    course: str | None = None
    status: ItemStatus = ItemStatus.new
    notes: str | None = None
    fired_at: datetime | None = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
    ready_at: datetime | None = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
    served_at: datetime | None = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
```

⭐ **There is no `base_price`, no `price_component`, no `component`, no `delta`, no `size_price`.** ⭐ **A line's price is ONE free-standing number with no statement of what it is made of.**

### Executed against LE31's real schema

Parent-run probe (re-runnable: `/opt/data/le31_parent_probe_2026-12-30.py`, venv `/opt/data/le31-verify-venv-2026-12-30/`, `sqlmodel 0.0.59` / `sqlalchemy 2.1.10`, SQLite `SQLModel.metadata.create_all`):

```
-- SCHEMA INVENTORY (by execution) --
tables (10): ['app_user', 'batch', 'bill', 'derived_tip', 'menu_item',
              'order_item', 'shift', 'stock_entry', 'table_', 'visit']
CHECK constraints: 0 | UNIQUE: 1 | TRIGGER: 0
UNIQUE declarations: [('bill', 'visit_id')]

-- PROBE 1a. price-bearing columns --
  [('bill','subtotal_items'), ('bill','subtotal_tax'), ('bill','total_due'),
   ('bill','total_paid'), ('derived_tip','amount'),
   ('menu_item','unit_price'), ('order_item','unit_price')]

-- PROBE 1a (cont). columns matching
--   base|delta|component|addon|extra|modifier|variant|size|surcharge --
  [('stock_entry','qty_delta'), ('visit','party_size')]
  -> NEITHER IS A PRICE.

-- PROBE 1b. Can an OrderItem carry a price that is NOT MenuItem.unit_price? --
  OrderItem created with unit_price=12.00 while MenuItem.unit_price=8.50 -> ACCEPTED
  stored line unit_price = 12.00 | menu price = 8.50
  the two disagree, and the SCHEMA does not object: True
  -> no 'base' column, no 'delta' column: a line price is ONE free-standing number

-- PROBE 1c. qty>1: is the line total ever anything but price x qty? --
  qty=3 @ 8.50 -> line total 25.50
  OrderItem has NO 'line_total' column: True

-- PROBE 1d. Bill: can it carry anything other than the money it was told? --
  bill columns: ['id', 'visit_id', 'subtotal_items', 'subtotal_tax', 'total_due',
                 'total_paid', 'payment_method', 'paid_at', 'closed_by']
  bill has NO line-membership column: ['subtotal_items']
```

⭐ **THE SHIPPED-CODE SWEEP OVER `backend/`** (9 Python files, **489 lines** total; the only router is `routers/tables.py`, the only bot is `bot/cook_bot.py`):

```
  'price composition (base/delta/component)': 0 files
  'line total derivation':                     0 files
```

⭐ **Zero occurrences of `base_price|price_delta|delta_price|component|addon|add_on|modifier|surcharge|size_price|variant` and zero of `line_total|subtotal_items =|qty * unit_price|unit_price * qty` across the whole shipped backend.** ⭐ **The line total is `unit_price × qty` by convention only — ⭐ **nothing derives it and nothing stores it.**

### The corpus sweep that establishes this is net-new

Parent-run over **all 1,299 files** in `features/` + `specs/` of the **live** clone `/opt/data/le31_mmm3_research_work`:

| Pattern | Owning files |
|---|---|
| `base price\|price is added\|added to the .{0,20}price` | **0** |
| `price component\|component price\|price line\|price element` | **0** |
| `size.{0,25}(?:its own\|has a) price\|variant.{0,25}price row\|size price row` | **0** |
| `a price is not\|price is a thing\|price carries` | **0** |
| `sum of (?:its )?parts\|additive price\|price is a sum` | **0** (and the 10 hits are unrelated `base + ` string matches) |

### The nearest owners, and why none of them is this

- ⭐ **Feature 449** — *"an order line may carry any price it likes"*, `build`. ⭐ **It owns WHERE the price comes from.** Its Out of scope says, verbatim: *"**Discounts, promo codes, and comps as a separate model.** Feature 444's own out-of-scope says verbatim: 'A discount is not a rewritten price — it is a discount with its own shape.' **Same boundary here.**"* ⭐ **A discount is a *departure*; an addend is a *component*. ⭐ **Different shapes: a departure changes the number, a component explains the number. This feature owns the second.**
- ⭐ **Feature 435** — bill-line membership. ⭐ **It owns what the BILL is made of, and its members are `order_item` rows carrying an amount charged.** ⭐ **A bill made of lines is not a price made of parts.**
- ⭐ **Features 386 / 387** — the option-group/value shape. ⭐ **They own WHETHER a size exists and what an option group is.** ⭐ **They do not own that an option's price is an ADDEND rather than a total.**
- ⭐ **Feature 444** — the price-change trace. ⭐ **It owns how a price's history is recorded.** ⭐ **A price's history and a price's composition are different questions, and 444's own Out of scope already excludes *"the menu price's own history"* and *"the bill-close route"*.**
- ⭐ **Feature 392** — `MenuItem.unit` (the *unit of measure*, "piece", "kg"). ⭐ **A unit is not a price component.** ⭐ **Adjacent, and deliberately not re-picked.**
- ⭐ **Feature 459** — a cancelled order line still on the bill (the subtotal formula has no status predicate). ⭐ **Which lines count is not what a line's price is made of.** ⭐ **Adjacent, and deliberately not re-picked.**

## Data model

⭐ **NO DATA MODEL CHANGE. This feature adds no table, no column, no constraint, and no index.** ⭐ **Its entire output is one sentence in LE31's pricing boundary plus this document.**

For the record, the **measured** state of the schema that the rule would eventually govern:

```
menu_item.unit_price   Decimal(10,2)   -- the catalogue price; ONE number
order_item.unit_price  Decimal(10,2)   -- the line price; ONE number
                       ^^^ no base, no components, no composition
bill.subtotal_items    Decimal(10,2)   -- the sum of the lines; STORED (feature 435)
bill.subtotal_tax      Decimal(10,2)   -- STORED (feature 408)
bill.total_due         Decimal(10,2)   -- STORED
bill.total_paid        Decimal(10,2)   -- the tender, not the receipt (feature 420)
derived_tip.amount     Decimal(10,2)   -- STORED with a formula_version (feature 457)
```

⭐ **Every one of those seven numbers is a free-standing `Decimal`. ⭐ **Not one of them says what it is made of, and not one of them says whether it is a total or a component.**

## Implementation steps

⭐ **THIS IS A `defer` ARTEFACT. THE IMPLEMENTATION IS ONE DOCUMENT AND NOTHING ELSE.**

1. ⭐ **Write the sentence into LE31's pricing boundary documentation** — the form feature 386 and 387 used for the same class of rule: ⭐ **"LE31's `unit_price` is a single number. LE31 does not yet describe a price's parts, and therefore does not yet distinguish a price that IS the charged price from a price that is a COMPONENT of it."**
2. ⭐ **Record the corpus-uniqueness result** so the next pass does not re-derive it: the six patterns and their zero counts.
3. ⭐ **Record the execution measurement** quoted above.
4. ⭐ **Record the boundary** with 449 / 435 / 386 / 387 / 444 / 392 / 459.
5. ⭐ **Do NOT add a column.** ⭐ **If a future slice adds one, it must add the DERIVATION with it** — ⭐ **a `base_price` with no derivation is feature 374's failure repeated.**

⭐ **Explicitly NOT part of this slice:** any code, any test, any route, any migration, any `PROJECT_CHARTER.md` edit.

## Telegram interaction

⭐ **NONE. This feature adds no Telegram command, no callback, no message template and no bot handler.** ⭐ **The cook Telegram bot's surface is unchanged by this contract** — ⭐ **and there is no reason to put a price-composition vocabulary in front of a cook.**

## Dependencies

⭐ **Read these before touching anything in this area** (all filed, none merged into this contract):

- ⭐ **Feature 449** — where a line's price comes from. **`build`.**
- ⭐ **Feature 435** — what the bill is made of. **`build`.**
- ⭐ **Features 386 / 387** — the option-group/value shape. **`defer`.**
- ⭐ **Feature 444** — the price-change trace. **`build`.**
- ⭐ **Features 392 / 398** — `MenuItem.unit` and `MenuItem.is_prepared`. ⭐ **Adjacent, not re-picked.**
- ⭐ **Feature 459** — the bill's subtotal formula and cancelled lines. ⭐ **Adjacent, not re-picked.**
- ⭐ **Features 408 / 410 / 411 / 420 / 457** — the money rules. ⭐ **Not touched.**

⭐ **No dependency blocks this document.** ⭐ **It is a vocabulary record that stands alone.**

## Open questions

⭐ **Recorded, not decided. This contract does not answer any of them.**

1. ⭐ **Does LE31 ever need a price that is a sum of parts?** ⭐ **Today `MenuItem` cannot express a variant at all (feature 386), so the question is *inherited*, not *asked*.** ⭐ **The owner decides, not this contract.**
2. ⭐ **If it does, is the stored number the total or the component?** ⭐ **Both are defensible; the artifact's warning shows the cost of getting it wrong is a 3.5× under-charge.** ⭐ **This is an owner-level decision with a money consequence, and it belongs to whoever owns the menu.**
3. ⭐ **Is the rule even in scope for a single-restaurant, two-surface product?** ⭐ **LE31 serves ONE small restaurant (§3.1); a menu with priced variants may simply not exist there.** ⭐ **That is precisely why this is `defer` and not `build`.**
4. ⭐ **If a variant ever exists, does the component need to be recorded, or only derived?** ⭐ **Recording it needs a table; deriving it needs a rule. ⭐ **Feature 374's and 391's lessons both point at *derive, don't store* — but that is a decision for the slice that adds variants, not for this one.**

## Why this matters

⭐ **Because the failure is silent, cheap to make and impossible to notice after the fact.**

The artifact's warning is precise: *"If you copy it across as it is, you could sell a large pizza for 3.50."* ⭐ **Nothing errors. The bill totals correctly, the tax is computed on the total, the tip is computed on the total, the shift reconciles — ⭐ **and the restaurant has sold a €12.00 pizza for €3.50 for an entire evening.** ⭐ **The only symptom is a revenue figure that is wrong in a way nobody is looking for.**

⭐ **And LE31's own corpus already teaches this lesson twice, in adjacent places**: ⭐ **feature 374 (`qty_remaining` — a stored number that disagrees with its own derivation) and feature 391 (`variance` — a stored number with no derivation site).** ⭐ **In both, the defect was not that the number could be wrong; it was that the number was a free-standing value with no statement of what it means.**

⭐ **This feature adds the third statement of that family: ⭐ **a price can be a number, or it can be a number that is a PART of a number — ⭐ **and LE31 currently has one column, `unit_price`, that silently means both.**

⭐ **The reason to write it down NOW, while LE31 has no variants at all, is that it is cheapest to write down now:** ⭐ **the vocabulary is cheapest to add before the schema needs it, and this pass found that **nobody has written it down** — ⭐ **six sweep patterns, zero owning files, across 1,299 corpus documents.**

## Evidence

- **Mechanism — OBSERVED, confidence high.** Read verbatim from `traqx-factory/restaurant-menu-import-guide` README line 28 and the table at lines 32–33. ⭐ **Repository metadata from a direct `GET /repos/` GET: `license.spdx_id = None` (NOASSERTION), ★0, ⑂0, `size = 4` KB, `language = None`, created `2026-12-29T19:03:21Z`, pushed `2026-12-29T19:03:26Z` = ⭐ **IN-WINDOW BY BOTH FIELDS**, `default_branch = main`.** ⭐ **Raw body: `/tmp/le31-daily-2026-12-30/gh/readme/traqx-factory__restaurant-menu-import-guide.md` and `gh/repo/traqx-factory__restaurant-menu-import-guide.json`.**
- ⭐ **The artifact's own stated limits, recorded**: *"This is free to follow, and there's a worked example with a made-up menu. Not connected with GloriaFood, Oracle, Square or WooCommerce… **We haven't used a real restaurant's menu or done an import in a Square account**, so check your prices before you take an order."* ⭐ **So this is evidence about a way of writing software, not about a real restaurant.**
- **LE31-side gap — OBSERVED by execution, confidence high.** ⭐ **Parent-run probe `/opt/data/le31_parent_probe_2026-12-30.py`, output saved to `/opt/data/le31_parent_probe_2026-12-30.txt`.** ⭐ **NOT Postgres: the probe ran against SQLite, so every claim about Postgres behaviour is proved from the DDL rendering and dialect semantics, not from a live round trip.**
- **Corpus uniqueness — OBSERVED, confidence high.** ⭐ **Parent sweep `/opt/data/le31_parent_sweep3_2026-12-30.py` over **1,299** files in the live clone.**
- **Demand — INFERRED, confidence LOW.** ⭐ **No operator has asked for this. ⭐ **LE31 has no menu variants today (feature 386), so the pain has no subject in the product yet.**

## Gate — the seven-check verdicts

| # | Check | Verdict |
|---|---|---|
| 1 | **Raison d'être / JTBD** | ⭐ **FAILS as a build.** *"When a menu has priced variants, the owner wants to know what a stored price means, but struggles because a line price is one free-standing number with no statement of its parts, so that a migration cannot under-charge silently."* ⭐ **The pain is INFERRED, confidence LOW** — ⭐ **LE31 has no variant, so this JTBD has no referent today. ⭐ **The clause that would make it a build is a VARIANT existing.** |
| 2 | **Viability** | ⭐ **Passes for a document.** ⭐ **A non-technical owner can read *"a size's price is added to the dish's price"* and understand it. ⭐ **It introduces no recurring administration.** |
| 3 | **Practicability & confidence** | ⭐ **Passes.** ⭐ **Vocabulary only; no data, permission, integration or infrastructure is required.** ⭐ **Rabbit hole NAMED: a `base_price` column without a derivation is features 374/391's failure repeated.** |
| 4 | **Conflict** | ⭐ **NO HARD CONFLICT.** ⭐ **Four neighbours, each scoped out and each read in full: 449 (provenance), 435 (the bill's members), 386/387 (whether a variant exists), 444 (the price's history).** ⭐ **⭐ **A REAL TENSION with 449 is recorded: 449's Out of scope says *"Discounts… is a discount with its own shape. Same boundary here."* — ⭐ **and this slice takes the OTHER shape, the component, and says so in writing.** |
| 5 | **Outcome, appetite, scope** | ⭐ **Serves a v1 outcome** (the pricing boundary). ⭐ **Maximum time worth spending: 1 hour, one document.** ⭐ **Scope is fixed at that — ⭐ **if the solution grows a schema change, the scope is cut instead.** |
| 6 | **Cost to operational value** | ⭐ **Passes for a document.** ⭐ **Cost: one sentence and one measurement. ⭐ **Value: prevents a 3.5× silent under-charge in the one scenario the artifact documents.** ⭐ **No arithmetic is manufactured.** |
| 7 | **Circuit breaker & reversibility** | ⭐ **Passes.** ⭐ **Stop evidence: a variant exists in LE31's menu, at which point this vocabulary is either adopted or explicitly rejected. ⭐ **Review point: that moment. ⭐ **Disable/delete path: delete one paragraph of documentation. ⭐ **Migration/rollback cost: zero — nothing was written. ⭐ **What remains safe if removed: every number in LE31 keeps its current meaning, because ⭐ **the current meaning is exactly what this feature says is ambiguous.** |
| | **DECISION** | ⭐ **`defer`** |

## Adjacent work (recorded, NOT picked)

- ⭐ **Feature 449** — where a line's price comes from. ⭐ **`build`. Not re-picked.**
- ⭐ **Feature 435** — what the bill is made of. ⭐ **`build`. Not re-picked.**
- ⭐ **Features 386 / 387** — the option-group/value shape. ⭐ **`defer`. Not re-picked.**
- ⭐ **Feature 444** — the price-change trace. ⭐ **`build`. Not re-picked.**
- ⭐ **Features 392 / 398 / 459** — `MenuItem.unit`, `MenuItem.is_prepared`, the bill's subtotal formula. ⭐ **Adjacent. Not re-picked.**
- ⭐ **Feature 83** — the weighted-stock-cost drift watch. ⭐ **Also a *comparison* of a price against a baseline, and also a v2 owner-pains bucket. ⭐ **Not re-picked — its subject is a menu item's weighted-average cost basis, not a line's composition.**
- ⭐ **The `traqx` guide's OTHER rules** — the fetch-a-key step, the vendor-template mapping, the "check for 0.00 prices" step. ⭐ **Those are a migration procedure for a product LE31 is not, against a vendor LE31 does not use. ⭐ **Recorded, not picked.**
