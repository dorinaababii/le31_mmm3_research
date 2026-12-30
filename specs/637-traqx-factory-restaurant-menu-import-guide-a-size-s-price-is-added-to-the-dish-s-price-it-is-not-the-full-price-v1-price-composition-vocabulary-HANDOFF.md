# HANDOFF — 637-traqx-factory-restaurant-menu-import-guide-a-size-s-price-is-added-to-the-dish-s-price-it-is-not-the-full-price-v1-price-composition-vocabulary

> ⭐ **⚠️ THIS SLICE IS A `defer` ARTEFACT. A CODING AGENT MUST NOT IMPLEMENT IT.**
> ⭐ **It authorises NO column, NO route, NO write path, NO migration, NO test.**
> ⭐ **Its entire output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
> ⭐ **If you were sent here to build something, **you were sent to the wrong slice**. Read §"What this slice does NOT authorise" below and stop.

## Frozen identifiers (do not rename)

| Thing | Value |
|---|---|
| **Feature number** | **637** |
| **Slug** | `traqx-factory-restaurant-menu-import-guide-a-size-s-price-is-added-to-the-dish-s-price-it-is-not-the-full-price-v1-price-composition-vocabulary` |
| **Feature contract** | `features/637-traqx-factory-restaurant-menu-import-guide-a-size-s-price-is-added-to-the-dish-s-price-it-is-not-the-full-price-v1-price-composition-vocabulary.md` |
| **This file** | `specs/637-traqx-factory-restaurant-menu-import-guide-a-size-s-price-is-added-to-the-dish-s-price-it-is-not-the-full-price-v1-price-composition-vocabulary-HANDOFF.md` |
| **Bucket** | **v1** — external cross-section reference, **vocabulary only** |
| **Verdict** | **`defer`** |
| **Evidence class** | mechanism **OBSERVED** (high) · operator demand **INFERRED** (low) |
| **Source artifact** | `https://github.com/traqx-factory/restaurant-menu-import-guide` |
| **Licence** | ⭐ **NOASSERTION** — the GitHub API returns **NO `license` object** (`spdx_id = None`). ⭐ **Nothing may be taken from this artifact.** It is a **4 KB documentation-only** repository with no language and no code. |
| **In-window by** | `created_at` **2026-12-29T19:03:21Z** AND `pushed_at` **2026-12-29T19:03:26Z** — ⭐ **IN-WINDOW BY BOTH FIELDS** |
| **Raw bodies** | `/tmp/le31-daily-2026-12-30/gh/readme/traqx-factory__restaurant-menu-import-guide.md` · `/tmp/le31-daily-2026-12-30/gh/repo/traqx-factory__restaurant-menu-import-guide.json` |
| **Report** | `/opt/data/le31-daily-research-2026-12-30.md` |
| **Probe** | `/opt/data/le31_parent_probe_2026-12-30.py` → output `/opt/data/le31_parent_probe_2026-12-30.txt` |
| **Probe venv** | `/opt/data/le31-verify-venv-2026-12-30/bin/python` (`sqlmodel 0.0.59`, `sqlalchemy 2.1.10`) |
| **Corpus sweep** | `/opt/data/le31_parent_sweep3_2026-12-30.py` (1,299 files) · `/opt/data/le31_parent_picka_boundary_2026-12-30.py` |

## The one rule this slice records

> ⭐ **A stored price may be a COMPONENT of the price charged, not the price charged.**
> ⭐ **The artifact's own words:** *"In GloriaFood's file, **a size's price is added to the dish's price. It isn't the full price.** … **If you copy it across as it is, you could sell a large pizza for 3.50.**"*
> ⭐ **Its worked table:** `Margherita 8.50, Large 3.50` → the customer pays `12.00`, **not** `3.50`.

⭐ **The rule is stated in the negative because that is where the damage lives: a component-priced number is not a smaller number, it is a number with a DIFFERENT MEANING, and copying it as if it were the total under-charges by 3.5× with no error raised anywhere.**

## LE31 feature-gate verdict (recorded)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | ⭐ **FAILS as a build** — the pain is INFERRED, confidence **LOW**. ⭐ **LE31's `MenuItem` cannot express a variant at all (feature 386), so an addend-shaped price has NO SUBJECT in LE31 today.** |
| 2 | Viability | passes for a document |
| 3 | Practicability & confidence | passes — vocabulary only. ⭐ **Rabbit hole named: a `base_price` column with no derivation repeats features 374/391's failure.** |
| 4 | Conflict | ⭐ **NO HARD CONFLICT.** Scoped against **449** (provenance), **435** (the bill's members), **386/387** (whether a variant exists), **444** (the price's history), **392** (`MenuItem.unit`), **459** (the subtotal formula). |
| 5 | Outcome / appetite / scope | v1 outcome; ⭐ **≤ 1 hour, one document.** |
| 6 | Cost to operational value | passes for a document; ⭐ **no arithmetic is manufactured** |
| 7 | Circuit breaker / reversibility | passes — nothing was written; deleting one paragraph undoes it |
| | **DECISION** | ⭐ **`defer`** |

⭐ **Read the gate verdict before you read anything else. ⭐ **A rule nobody has asked for is a rule, not a feature.**

## What this slice does NOT authorise

⭐ **Write these down so a coding agent cannot mistake this for a build ticket:**

- ⭐ **NO column.** No `base_price`, no `price_component`, no `component`, no `delta`, no `size_price`, no `variant_price`, on any table.
- ⭐ **NO table.** No option, modifier, variant or price-component table.
- ⭐ **NO route.** No endpoint, no Telegram command, no callback.
- ⭐ **NO write path.** No change to how an order line is written or priced.
- ⭐ **NO migration, NO alembic change, NO `PROJECT_CHARTER.md` edit, NO new pip dependency.**
- ⭐ **NO test** — ⭐ **a test would assert a behaviour that this feature does not define.**
- ⭐ **NO adoption of the artifact's content.** ⭐ **It is NOASSERTION and it is a text file about two other vendors' file formats.**

## Mandatory LE31 skill list (load these first)

1. **`le31-conventions`** — ⭐ **the seven-check gate and the hard invariants. ⭐ **Load it and read §"Common Pitfalls" pitfall 2: ⭐ **"Treating research novelty as user demand. A paper or release is evidence about possibility, not evidence of restaurant need."** ⭐ **That is precisely this slice's situation.**
2. **`le31-daily-research`** — the pass that produced this slice and the report it belongs to.
3. **`le31-feature-pipeline`** — the pipeline that produced this contract and this file.
4. **`le31-v1-feature-pattern`** — the contract shape and the slicing rules.
5. **`le31-research`** — the evidence discipline: observations vs inference, and the null-handling rules.

## Files the slice touches

⭐ **NONE. This is a documentation-only slice.**

```
# This slice adds NO file to the repository.
# It records ONE sentence in LE31's pricing boundary documentation.
# It adds no source file, no test file, no migration.
#
# The measurement it cites (already produced by the parent):
#   /opt/data/le31_parent_probe_2026-12-30.py
#   /opt/data/le31_parent_probe_2026-12-30.txt
```

## Endpoints and contracts added

⭐ **NONE. No HTTP endpoint, no bot command, no schema contract.**

⭐ **The rule, written as it should appear in LE31's pricing boundary:**

```
# LE31's pricing boundary — price composition

LE31's `unit_price` is a single number. LE31 does not yet describe a
price's parts, and therefore does not yet distinguish a price that IS the
charged price from a price that is a COMPONENT of it.

A stored price may be a component of the price charged, not the price
charged. The two are different numbers with the same name. An artifact that
stores a component and reads it as a total does not raise an error — it
under-charges, silently and correctly, forever.
```

## Telegram interaction

⭐ **NONE.** ⭐ **No command, no callback, no message template. ⭐ **The cook bot's surface is unchanged by this contract, and a price-composition vocabulary does not belong in front of a cook.**

## Verification protocol (end-to-end acceptance path)

⭐ **There is NO end-to-end acceptance path for this slice, because there is no behaviour.** ⭐ **The acceptance path is a READ-BACK, and it is the only thing that may be checked:**

```
# 1. The rule is recorded in LE31's pricing boundary documentation.
# 2. The measurement is reproducible:
/opt/data/le31-verify-venv-2026-12-30/bin/python \
    /opt/data/le31_parent_probe_2026-12-30.py
#    -> must reproduce, byte-for-byte in substance:
#       'price-bearing columns'  = 7 columns, listed
#       'base|delta|component|addon|extra|modifier|variant|size|surcharge'
#                               = only stock_entry.qty_delta, visit.party_size
#       'OrderItem created with unit_price=12.00 while MenuItem.unit_price=8.50
#        -> ACCEPTED'
#       'the two disagree, and the SCHEMA does not object: True'
#
# 3. The corpus sweep still reports zero owning files:
python3 /opt/data/le31_parent_sweep3_2026-12-30.py
#    -> 'A1 base price + size price added'  -> OWNING FILES: 0
#    -> 'A5 what the line is composed of'    -> OWNING FILES: 73 (and none owns this rule)
#
# 4. THE NEGATIVE CHECK — the one that matters:
#    git diff --stat  must show NO change to backend/, NO new column,
#    NO new route, NO new test.
```

⭐ **⭐ **The negative check IS the definition of done for a `defer` slice: ⭐ **the corpus grew by one document and the code did not change at all.**

## Rollback / feature-removal path

⭐ **Trivial and total: delete the paragraph and delete this contract and its HANDOFF.** ⭐ **No data was written, no column was added, no route was created, no migration was applied.**

⭐ **Nothing in LE31 depends on this document existing.** ⭐ **The only thing it changes is that a future reader no longer has to rediscover the distinction.**

## What remains safe if removed

⭐ **Everything.** ⭐ **Every number in LE31 keeps its current meaning — ⭐ **and ⭐ **the current meaning is exactly what this feature says is ambiguous.** ⭐ **Removing this document does not make the ambiguity worse; it makes it undocumented again.**

## Linear status

⭐ **BLOCKED — no issue exists.**

- ⭐ **The Linear MCP **write** endpoint returned **HTTP 400 `invalid_request`** — *"You've exceeded the free issue limit for this workspace. Please upgrade or contact sales@linear.app for a free trial."* ⭐ **The write failed BEFORE any write, so ⭐ **NO issue was created and NO project attachment occurred.**
- ⭐ **The sub-issue was NEVER ATTEMPTED** — ⭐ **an unattempted write is a plan, not an event.**
- ⭐ **The read endpoints were re-verified BEFORE the write attempt**: `list_projects` confirms exactly **3** projects — `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2), `le31 Research` (P-HMM-1) — and ⭐ **`le31 v2 owner-pains` / `le31 v2-AI` DO NOT EXIST**; `list_issue_labels` confirms **`Feature`** exists; `list_issue_statuses` confirms **`Done`** and **`Backlog`** exist. ⭐ **Team key: `HMM`.**
- ⭐ **Per `le31-feature-pipeline/SKILL.md` line 33**, the sub-issue is routed to **`le31 Research` (P-HMM-1)** in the fallback payload **ONLY**, with the **INTENDED** project being **`le31 v1 — Core MVP` (P-HMM-3)** and the **INTENDED** status **`Backlog`**, label **`Feature`**.
- ⭐ **Fallback payload:** `/opt/data/le31-daily-research-2026-12-30.linear-fallback.json` → `issues[1]`.

## Adjacent work (recorded, NOT picked)

⭐ **These were read in full during the pass and deliberately NOT taken. ⭐ **Do not re-pick them; do not re-litigate them.**

| Feature | Owns | Why it is NOT this slice |
|---|---|---|
| **449** | ⭐ **where a line's price COMES FROM** (`build`) | ⭐ **Provenance, not composition. A departure changes the number; a component explains it.** |
| **435** | ⭐ **what the BILL is made of** (`build`) | ⭐ **The bill's members are `order_item` rows, not price components.** |
| **386 / 387** | ⭐ **whether a size exists** (`defer`) | ⭐ **That LE31 lacks a variant is feature 386's subject. This slice does not argue it.** |
| **444** | ⭐ **the price's HISTORY** (`build`) | ⭐ **How a price changed is not what a price is composed of.** |
| **392 / 398 / 459** | `MenuItem.unit`, `is_prepared`, the subtotal formula | ⭐ **Adjacent, not re-picked.** |
| **83** | the weighted-stock-cost drift watch (v2 owner-pains) | ⭐ **A comparison against a baseline, and a different bucket.** |
| ⭐ **the `traqx` guide's OTHER steps** | ⭐ **the fetch-a-key / template-mapping / 0.00-price-check procedure** | ⭐ **A migration procedure for a product LE31 is not, against a vendor LE31 does not use.** |

## Handoff summary

⭐ **This slice records ONE rule and changes NO code.**

> ⭐ **A stored price may be a COMPONENT of the price charged, not the price charged.**
> ⭐ **LE31 has one column, `unit_price`, that silently means both. ⭐ **The corpus has never written the distinction down: six sweep patterns, ZERO owning files, across 1,299 corpus documents.**

⭐ **The reason to write it down NOW, while LE31 has no variants at all, is that ⭐ **it is cheapest to add the vocabulary before the schema needs it. ⭐ **And the moment a variant exists in LE31's menu, this becomes a question with a real answer — ⭐ **and this is the only place that question has ever been asked.**

⭐ **If you have been asked to implement this: ⭐ **you have been asked to implement a `defer`. ⭐ **Stop, and say so.**
