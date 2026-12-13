# Feature 591 — The dish's category can be rewritten after the dish is on the menu: `menu_item.category` is the grouping the kitchen and the reports read, and nobody owns its mutability

> **Slug:** `le31-the-dish-s-category-can-be-rewritten-after-the-dish-is-on-the-menu`  ·  **HANDOFF:** `specs/le31-the-dish-s-category-can-be-rewritten-after-the-dish-is-on-the-menu-HANDOFF.md`
>
> **Pick B of Daily Brainstorm 2026-12-13.** **FIRST-PARTY, read from LE31's own schema and proved by EXECUTION on 2026-12-13 by the parent.**
>
> `backend/app/models.py`, `class MenuItem`, verbatim (lines 84–94):
>
> ```python
> class MenuItem(SQLModel, table=True):
>     __tablename__ = "menu_item"
>
>     id: int | None = Field(default=None, primary_key=True)
>     name: str
>     category: str
>     unit_price: Decimal = Field(max_digits=10, decimal_places=2)
>     unit: str = "piece"
>     is_prepared: bool = True    # if True, sales decrement a Batch
>     photo_url: str | None = None
> ```
>
> **⭐ THE FINDING, AS OBSERVED BY EXECUTION ON 2026-12-13** (parent-run probe, `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_two_three.py`, section `P3`, against LE31's real schema built from `backend/app/models.py` via `SQLModel.metadata.create_all` on a throwaway SQLite file):
>
> ```
> === P3: menu_item.category ===
>   seeded menu_item id=1 name='Tiramisu' category='dessert' unit_price=6.50
>   D1  category BEFORE              = 'dessert'
>   D1  UPDATE menu_item SET category='main course' -> ACCEPTED ; category AFTER = 'main course'
>   D2  UPDATE menu_item SET category=''             -> ACCEPTED ; category AFTER = ''
>   D3  UPDATE menu_item SET category='x'*300        -> ACCEPTED ; len = 300
>   D4  DDL: CREATE TABLE menu_item (
>          id INTEGER NOT NULL,
>          name VARCHAR NOT NULL,
>          category VARCHAR NOT NULL,
>          unit_price NUMERIC(10, 2) NOT NULL,
>          unit VARCHAR NOT NULL,
>          is_prepared BOOLEAN NOT NULL,
>          photo_url VARCHAR,
>          PRIMARY KEY (id)
>        )
>   D5  CHECK constraints on menu_item              = 0
> ```
>
> ⭐ **THE CATEGORY THAT GROUPS A DISH ON THE MENU IS A FREE-TEXT COLUMN WITH NO HISTORY.** **A dish priced at €6.50 as a dessert can be re-grouped as a main course, emptied, or given a 300-character category — and nothing records that it moved.**
>
> **Bucket: v1.** **Gate: `build`.** **Evidence class: OBSERVED (executed against LE31's real schema).** Confidence: **high** for the defect; **low** for the demand (no shipped code writes a `MenuItem` today — `backend/app/routers/` holds only `__init__.py` and `tables.py` — so the defect is **latent, not corrupting**).

## Goal

Make the **category on a menu item** mean one thing: *a dish's grouping is either fixed once the dish is on the menu, or its move is recorded — and the value that the kitchen, the reports and the menu screen group by is never silently replaced.*

Concretely, four outcomes:

1. **A dish's category is written once, at creation** (or, if the owner wants a re-categorisation mid-service, **recorded** as an event with the old value recoverable). ⭐ **The branch is the owner's; this contract states both and requires one to be picked and recorded.**
2. **The category a dish was sold under stays recoverable.** ⭐ **A sale that happened under `'dessert'` must still be auditable as a sale under `'dessert'`, whatever the dish is called today.**
3. **The canonical-form rule feature 431 owns keeps holding.** ⭐ **Feature 431's `CHECK (category = lower(trim(category)))` makes the value canonical; this slice adds no canonicalisation of its own and must not contradict 431.**
4. **The rule is written down**, in one place.

**The charter row this supports, verbatim** (`PROJECT_CHARTER.md`, P0 row 44 — the cook uploads a menu photo and the system creates the items):

> | **P0** | Cook can upload a menu photo via Telegram, confirm parsed items, set per-item prep quantities, and the system creates batches. | ...

⭐ **THE MENU PHOTO FLOW IS WHERE A CATEGORY IS *GUESSED*.** ⭐ **Feature 431 says it verbatim: *"The write path for a `MenuItem` — chiefly the **menu OCR flow** … because that is where a model's free-text output becomes a `category` string."* ⭐ **So the first write of a category is a model's guess — and the guard this slice adds is what makes the *second* write (a human correcting the guess) safe.** ⭐ **The OCR flow is not changed here; its output is what the guard must tolerate.**

## Scope

**In scope (v1):**

- **A write-path guard on `menu_item.category`** — once a menu item row exists and is **in use** (sold, or part of the published menu), a change to `category` is **refused**, unless it carries an event.
- **A recorded category change** (if the owner picks the event branch): the item, the old category, the new category, the actor (`by_user_id`) and the time. ⭐ **The mechanism is a new append-only table, mirroring feature **533**'s visit-composition change event and feature **523**'s price-change record.**
- **The interaction with feature 431's canonical-form constraint**, stated explicitly: ⭐ **431 owns the *value* (canonical form, membership in the vocabulary); this slice owns the *move*.** ⭐ **The new value must still satisfy 431's constraint — a re-categorisation to a non-canonical string is refused by 431's rule, not by this slice's.**
- **The interaction with feature 523's price-change record**, stated explicitly: ⭐ **523 owns `menu_item.unit_price`'s history; this slice owns `menu_item.category`'s.** ⭐ **Same table, two columns, two owners — and they must not be merged.**
- **A regression test** that fails on today's schema and passes on the fixed one, asserting:
  - a category write on a menu item that has been sold is **refused** (or produces an event, per the recorded choice);
  - a category write on a menu item with **no** sale is **accepted** (⭐ **the OCR flow must be able to correct a dish before it is sold**);
  - a write of `category = ''` is **refused** — ⭐ **431's Open question 4 already recorded the default: *"reject the empty string" as part of the constraint** — so this slice must agree with it and must not re-decide it**;
  - after the fix, **the old category of a sold dish is recoverable**.

## Out of scope

- **The canonical form of the category, and the vocabulary it may take.** ⭐ **Feature 431** — filed, `build`. ⭐ **431 owns `MenuItem.category` being canonical and constrained; this slice changes no canonicalisation rule and adds no vocabulary.**
- **The empty-string refusal.** ⭐ **Feature 431**, Open question 4 — *"**Default recorded: reject the empty string** as part of the constraint."* ⭐ **This slice must not write that constraint and must not re-decide it; it must state the ordering.**
- **The category hierarchy / nesting.** ⭐ **Feature 386** recorded the nesting gap as *"NOT this feature … Recorded, not picked."* ⭐ **Not touched.**
- **A `Category` table with a foreign key.** ⭐ **Feature 431** explicitly rejects the normalised-schema form as *"not required"* for its own slice. ⭐ **Not touched.**
- **`MenuItem.unit`'s mutability.** ⭐ **Feature 587** — filed 2026-12-12, `build`. ⭐ **The sibling slice on the neighbouring column; it must not be re-picked and must not be merged.**
- **`MenuItem.name`.** ⭐ **Feature 458** owns it. ⭐ **431's own *Out of scope* says: *"Names are free text and should stay so; a dish legitimately has many names across languages."* ⭐ **Not touched.**
- **`MenuItem.unit_price`'s change history.** ⭐ **Feature 523** — filed, `build`.
- **`MenuItem.is_prepared`.** ⭐ **Feature 398** — filed, `build`.
- **`MenuItem.photo_url`.** ⭐ **Feature 550** — filed, `build`.
- **The catalogue's delete / retire path.** ⭐ **Feature 522** — filed, `build`.
- **The bill's derivation from the order lines.** ⭐ **Feature 435** — filed, `build`.
- **The tax question** (flat 10%? per-category? per-item?). ⭐ **Charter §3.3 Open Question 3 — and features 408 / 409 own it.** ⭐ **431's own words: *"Answering the tax question is the owner's."* ⭐ **This slice does not answer it either.**
- **Menu ordering, menu publishing, the QR menu.** ⭐ **431's own *Out of scope*: *"the category is a grouping attribute, and how the menu is presented is a separate concern."* ⭐ **Not touched.**
- **Any change to `PROJECT_CHARTER.md`** — the charter is the owner's document.

## Description

### What LE31 does today

`backend/app/models.py`, `class MenuItem` (verbatim, lines 84–94):

```python
class MenuItem(SQLModel, table=True):
    __tablename__ = "menu_item"

    id: int | None = Field(default=None, primary_key=True)
    name: str
    category: str
    unit_price: Decimal = Field(max_digits=10, decimal_places=2)
    unit: str = "piece"
    is_prepared: bool = True    # if True, sales decrement a Batch
    photo_url: str | None = None
```

**A category is a *grouping*, and a grouping is a fact about how the kitchen and the reports see a dish.** ⭐ **`menu_item.category` is what the menu screen groups by, what the kitchen board's sections are derived from, and — if the owner ever picks per-category tax — what the tax rate is keyed on.** ⭐ **None of those is a label that may be re-stamped.**

### ⭐ The corpus queued this slice twice, by name

⭐ **Feature 523**, *Open questions* 6, verbatim:

> *"**What about the `MenuItem.unit` and `category`?** They are mutable in the same way the price is. **Recorded, not picked** — the same guard should cover them, and **the implementer should say whether it does**, rather than the price being special-cased alone."*

⭐ **Feature 587** (the 2026-12-12 pass, which took `MenuItem.unit`), *Adjacent work (recorded, NOT picked)*, verbatim:

> *"⭐ **`menu_item.category`'s mutability** — feature **523** recorded it (*"They are mutable in the same way the price is"*), and feature **431** owns the category's **canonical stored value** while feature **434** owns the *read-time* normalisation. ⭐ **The mutability of `category` is a separate column and a separate slice; recorded here, not picked.**"*

⭐ **THE CORPUS'S OWN WORDS SAY EXACTLY WHAT THIS SLICE IS, AND NAME IT A SEPARATE SLICE TWICE.** ⭐ **And the queue rule applies: *"a carry-over is worth MORE than a fresh find — it is already ownership-verified, so it needs a PROOF and a contract, not a search."*** ⭐ **This slice had the proof by 2026-12-13; it needed the contract.**

### Why the layer lens puts this beside 431, and not inside it

⭐ **Feature 431's *Data model*, verbatim — its recommended option (a) is:**

```python
class MenuItem(SQLModel, table=True):
    __tablename__ = "menu_item"
    __table_args__ = (
        CheckConstraint("category = lower(trim(category))", name="ck_menu_item_category_canonical"),
    )
    category: str
```

⭐ **That constraint says the category is in canonical form. It says nothing about *when* it may change.** ⭐ **A dish moved from `'dessert'` to `'main course'` satisfies 431's constraint perfectly — and 431's own words call it *"a separate column and a separate slice"* (587's quote, quoting 523).** ⭐ **431 owns the *value*; this slice owns the *move*.**

### The rule the corpus already wrote, in 523's words

⭐ **523 wrote it for the price and it applies verbatim here: *"They are mutable in the same way the price is."*** ⭐ **523's own mechanism — a *price-change record* rather than a bare `UPDATE` — is the corpus's established answer for a catalogue attribute that changes.** ⭐ **This slice either follows that mechanism or states why it refuses instead.**

## Data model

**Two options. Both satisfy the Goal. The implementer picks one and records the choice in the commit message.**

### Option (a) — refuse the write once the dish is in use (recommended, smallest)

⭐ **No new table. A guard in the write path**, mirroring feature 587's guard on the neighbouring column:

```python
# backend/app/services/menu_service.py  (new; the write path does not exist today)
def assert_category_not_rewritten_in_use(item_id: int, new_category: str) -> None:
    """Refuse a category change once the dish has been sold."""
    sold = db.exec(
        select(OrderItem.id).join(Visit, Visit.id == OrderItem.visit_id)
        .where(OrderItem.menu_item_id == item_id).limit(1)
    ).first()
    if sold is not None and new_category != current_category:
        raise Refused("a dish that has been sold cannot change category")
```

⭐ **The same "has it been used?" shape feature 533 uses (an open visit) and feature 523 uses (a price change on a catalogue item).**

### Option (b) — record the change

⭐ **A new append-only table**, mirroring feature **523**'s price-change record:

```python
class MenuItemCategoryChange(SQLModel, table=True):
    __tablename__ = "menu_item_category_change"

    id: int | None = Field(default=None, primary_key=True)
    menu_item_id: int = Field(foreign_key="menu_item.id", index=True)
    old_category: str
    new_category: str
    by_user_id: int | None = Field(foreign_key="app_user.id")
    at: datetime = Field(default_factory=utcnow, sa_column=Column(DateTime(timezone=True)))
```

⭐ **And a `CHECK (old_category <> new_category)`** — ⭐ **a "change" that changes nothing is a noise row.**

⭐ **Option (b) costs more and buys what option (a) does not: the category a dish was *sold under* stays recoverable, which is what a per-category tax would need.** ⭐ **The corpus's own precedent for this choice is feature 523 (record) against feature 533 (refuse with an event).**

## Implementation steps

1. **Read first** — `features/431-…`, `features/434-…`, `features/523-…`, `features/587-…`, `features/458-…`, `features/550-…`, `features/522-…`, `features/398-…`.
2. **Decide the branch** — (a) refuse, or (b) record. ⭐ **Write the decision into this contract's *Open questions* section and into the commit message.**
3. **Implement the guard** at the single write path. ⭐ **There is no `MenuItem` write path today** — ⭐ **the guard lands as a service helper, called from the route that will eventually create or re-categorise an item; this slice must not create that route.**
4. **⭐ ADD THE OCR EXCEPTION, EXPLICITLY.** ⭐ **Feature 431 says the menu photo flow is *"where a model's free-text output becomes a `category` string"*.** ⭐ **The guard must permit the OCR flow's *initial* write and the human's *pre-sale correction* — and must refuse only a re-grouping of a dish that has been sold.** ⭐ **The implementer must state the rule, not just the guard.**
5. **Add the constraint** (option (b) only): `CHECK (old_category <> new_category)`.
6. **Add the regression test** — the four assertions in *Scope*, ⭐ **including the empty-string refusal, which must be attributed to feature 431 and must be asserted only after 431 lands** (see *Dependencies*).
7. **Add forward-pointer lines** — in `features/431-*.md` (the value's owner) and in `features/523-*.md` (the queue's raiser) and in `features/587-*.md` (the pass that re-recorded the queue item). ⭐ **None of the three may be rewritten; the pointers are appended.**
8. **Run the probe** `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_two_three.py` against the fixed schema.
9. **Update `INDEX.md`** (both files) with the row.

## Telegram interaction

⭐ **None.** ⭐ **The kitchen bot is not touched.** ⭐ **The menu screen's grouping (`index.html`'s `renderMenu()` reads `m.category` and groups by it) is not changed** — ⭐ **the grouping it renders becomes stable, which is the point.** ⭐ **The OCR flow's output is not changed** — ⭐ **it is the *second* write that is guarded.**

## Dependencies

| feature | relationship | ordering |
|---|---|---|
| **431** (`menu_item.category` is free text → canonical + constrained) | ⭐ **Owns the *value*.** 431's `CHECK (category = lower(trim(category)))` is the canonical-form rule, and its Open question 4 records the empty-string default. | ⭐ **Must land first, or in the same PR.** ⭐ **This slice adds no canonicalisation and must not contradict 431's constraint. The regression test's empty-string assertion passes only after 431 lands — so the test must state which feature closes it.** |
| **434** (read-time normalisation) | ⭐ **Owns the read-time normalisation** of the category. | Read, not changed. ⭐ **A write-time guard and a read-time normalisation are different layers, and must be stated so.** |
| **523** (`menu_item.unit_price`'s change history) | ⭐ **The raiser of this queue item** (Open question 6) and the owner of the *neighbouring* column's history. | ⭐ **May land in the same PR; must not be merged, and each must name the other.** |
| **587** (`menu_item.unit`'s mutability) | ⭐ **The sibling slice on the neighbouring column**, and the pass that re-recorded this queue item. | Independent. ⭐ **Two slices on one table, two columns, two owners.** |
| **458** (`menu_item.name`) | Owns the dish's name. | Read, not changed. |
| **550** (`menu_item.photo_url`, `menu_item.is_prepared`) | Owns the neighbouring columns' mutability. | Read, not changed. |
| **522** (the catalogue's delete / retire path) | Owns deletion. | Read, not changed. |
| **398** (`menu_item.is_prepared`) | Owns the prep flag's rule. | Read, not changed. |
| **408 / 409** (the tax question) | ⭐ **If the owner picks per-category tax, this column becomes a tax input.** | ⭐ **Not decided by this slice. Recorded.** |

## Open questions

1. **Refuse, or record?** ⭐ **523's own words — *"the same guard should cover them"* — point at a guard; the corpus's price precedent points at a record.** ⭐ **Recommendation: option (b), record — the corpus has already accepted that a catalogue attribute may change and the *record* is the answer, and it is what a per-category tax would need.** ⭐ **Recorded default: option (b).**
2. **What counts as "in use"?** ⭐ **Recommendation: the dish has been sold (an `order_item` names it).** ⭐ **Recorded default: a sale is what makes a dish's grouping a fact of record.** ⭐ **A dish that is on the published menu but unsold may still be re-grouped — the OCR flow needs that.**
3. **Should a re-grouping be allowed at all, or only by a manager?** ⭐ **Not decided here.** ⭐ **Recommendation: the guard records the actor (`by_user_id`), so the *who* is recoverable; a role restriction is a separate question and the corpus has no rule for it.**
4. **Does the menu screen's grouping follow the current category or the recorded one?** ⭐ **The current one.** ⭐ **Recorded default: the current category is what the screen groups by; the *history* is for the audit and the tax.**
5. **What is the canonical vocabulary?** ⭐ **Feature 431's Open question 1 — *"an owner decision, not an implementation detail."* ⭐ **Not decided here, and not re-decided.**
6. **Should the empty string be refused?** ⭐ **431's Open question 4 already recorded the default — *"reject the empty string"*.** ⭐ **Recorded default: yes, and this slice does not re-open it.**

## Why this matters

**A restaurant's menu grouping is how the kitchen is told what to make.** ⭐ **A dish the kitchen has been firing as a dessert, priced at €6.50, appears on the day's menu screen under *main course* — because a category was re-stamped on the row with no record of the move.** ⭐ **The kitchen sees the wrong section; the reports group the day's sales the wrong way; and if the owner ever adopts per-category tax, the rate is read off a value that moved.**

⭐ **This is the same shape the corpus has filed six times over, on six different columns: a value that other layers read, changed in place, with no record.** ⭐ **Feature 587's own framing is the corpus's clearest statement of it — the unit a portion is sold in can be rewritten after the portion was sold.** ⭐ **523's Open question 6 named *this* column as the sibling of the price, and 587 re-recorded it as *"a separate column and a separate slice."*** ⭐ **This is that slice, and it is the second time the corpus has named it.**

⭐ **And the cost of leaving it is the cost the corpus calls *"frozen in"*:** ⭐ **once a dish has been sold under one category and the category is later changed, the sale's own context is unrecoverable — and there is no row left to ask.**

## Evidence

- ⭐ **Executed 2026-12-13 by the parent** against LE31's real schema (`SQLModel.metadata.create_all` on a throwaway SQLite file built from `backend/app/models.py`; one connection per phase; every write committed explicitly).
- ⭐ **The probe is re-runnable**: `/opt/data/le31-brainstorm-2026-12-13-scripts/probe_two_three.py`, section `P3`.
- ⭐ **Ownership measured by the parent over the whole corpus** on 2026-12-13:
  - the sweep for `menu_item` + `category` + a mutation term returns **3 files** — **429** (the `created_at` convention), **587** (the queue item) and **587**'s own HANDOFF — ⭐ **and each is a *mention* of a different column or a *pointer*, not an owner.** ⭐ **No feature's Title or Goal claims `menu_item.category`'s mutability.**
  - ⭐ **A separate sweep over every column of every table in `models.py` — 61 columns across 10 tables — found **no** column with zero mutability discussion other than `table_.seats`; `menu_item.category` was covered only by the *pointer* in 587, which is exactly the queue the corpus's own rule says to drain.**
- ⭐ **The corpus's queue, quoted verbatim in *Description* above** — feature **523**'s Open question 6 and feature **587**'s *Adjacent work*.
- ⭐ **Demand: unevidenced, and stated as such.** No shipped code writes a `MenuItem` today. **The defect is real and machine-checkable; the frequency of a category rewrite is not evidenced.**

## Adjacent work (recorded, NOT picked)

- ⭐ **`menu_item.unit`'s mutability** — feature **587**, filed 2026-12-12, `build`. ⭐ **The neighbouring column on the same row; owned; not re-picked.**
- ⭐ **The category's canonical form and its vocabulary** — feature **431**, filed, `build`.
- ⭐ **The category's read-time normalisation** — feature **434**, filed, `build`.
- ⭐ **The category hierarchy / nesting** — feature **386**, recorded and not picked there. ⭐ **Recorded here and not decided.**
- ⭐ **`menu_item.unit_price`'s change history** — feature **523**, filed, `build**. ⭐ **The raiser of this queue item; owned; not re-picked.**
- ⭐ **`menu_item.name`** — feature **458**, filed, `build`.
- ⭐ **`menu_item.photo_url` / `menu_item.is_prepared`** — feature **550** and feature **398**, filed, `build`.
- ⭐ **The catalogue's delete / retire path** — feature **522**, filed, `build`.
- ⭐ **The tax question** (flat 10%? per-category? per-item?) — charter §3.3 Open Question 3; features **408 / 409**, filed. ⭐ **An owner decision, recorded here and not decided.**
- ⭐ **Menu ordering, menu publishing, the QR menu** — 431's own *Out of scope*. ⭐ **Recorded here and not decided.**
- ⭐ **The category's empty-string refusal** — feature **431**, Open question 4. ⭐ **A recorded default, not an open question; this slice agrees with it.**
