# HANDOFF — 640-krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-the-order-line-carries-the-dish-s-name-as-it-was-when-it-was-sold-v1-order-line-name-snapshot-vocabulary

> ⭐ **⚠️ THIS SLICE IS A `defer` ARTEFACT. A CODING AGENT MUST NOT IMPLEMENT IT.**
> ⭐ **It authorises NO column, NO route, NO write path, NO migration, NO test.**
> ⭐ **Its entire output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
> ⭐ **If you were sent here to build something, **you were sent to the wrong slice**. Read §"What this slice does NOT authorise" below and stop.**
>
> ⭐ **⭐ **THE MOST IMPORTANT LINE IN THIS FILE:** ⭐ **feature **449** (`le31-an-order-line-may-carry-any-price-it-likes`, `build`) **already says the price is a snapshot.** ⭐ **Do NOT implement the price half — it is owned. ⭐ **This slice is about the *name* half, and about the *line*, not the dish.**

## Frozen identifiers (do not rename)

| Thing | Value |
|---|---|
| **Feature number** | **640** |
| **Slug** | `krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-the-order-line-carries-the-dish-s-name-as-it-was-when-it-was-sold-v1-order-line-name-snapshot-vocabulary` |
| **Feature contract** | `features/640-krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-the-order-line-carries-the-dish-s-name-as-it-was-when-it-was-sold-v1-order-line-name-snapshot-vocabulary.md` |
| **This file** | `specs/640-krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-the-order-line-carries-the-dish-s-name-as-it-was-when-it-was-sold-v1-order-line-name-snapshot-vocabulary-HANDOFF.md` |
| **Bucket** | **v1** — external cross-section reference, **vocabulary only** |
| **Verdict** | **`defer`** |
| **Evidence class** | mechanism **OBSERVED** (high) · operator demand **INFERRED** (low) |
| **Source artifact** | `https://github.com/krishna-2431/zafra` |
| **Licence** | ⭐ **NOASSERTION — the GitHub API returns **NO `license` object** (`spdx_id = None`). ⭐ **Nothing may be taken from this artifact. Only its stated rule may be carried.** |
| **In-window by** | `created_at` **2026-12-30** AND `pushed_at` **2026-12-31** — ⭐ **IN-WINDOW BY BOTH FIELDS** |
| **Raw bodies** | `/tmp/le31-daily-2026-12-31/gh/readme/krishna-2431__zafra.md` (GitHub API envelope, base64 `content`) · `/tmp/le31-daily-2026-12-31/gh/repos/krishna-2431__zafra.json` · `/tmp/le31-daily-2026-12-31/gh/atom/krishna-2431__zafra.atom` |
| **Report** | `/opt/data/le31-daily-research-2026-12-31.md` |
| **Probe** | `/opt/data/le31_parent_execute_2026-12-31.py` (15 checks, 15 passed, 0 failed — ⭐ **the passing checks ARE the findings**) |
| **Probe venv** | `/opt/data/le31-verify-venv-2026-12-31/bin/python` (`sqlmodel 0.0.67`, `sqlalchemy 2.1.10`) |
| **Corpus sweep** | `/opt/data/le31_parent_corpus_sweep_2026-12-31.py` + `/opt/data/le31_parent_final_ownership_2026-12-31.py` (1,305 files) |
| **Linear sub-issue** | ⭐ **NOT CREATED — the Linear write endpoint is blocked.** ⭐ **Payload at `/opt/data/le31-daily-research-2026-12-31.linear-fallback.json`.** |

## The one rule this slice records

> ⭐ **An order line carries the dish's name as it was when the line was written; a later menu edit never alters a historical order.**
> ⭐ **The artifact's own words (README):** ***"OrderItem` and `OrderItemAddon` snapshot dish names, add-on names, and unit prices at checkout so future menu edits never alter historical orders."***

⭐ **The source's framing IS the rule: the snapshot exists *so that* a later menu edit cannot reach back.** ⭐ **The clause *"so future menu edits never alter historical orders"* is the reason, and the reason is what LE31 cannot express.**

⭐ **The price half is NOT taken. ⭐ **Feature 449's Scope says, verbatim: *"Keep the line's price **a snapshot** — feature **444**'s property, unchanged."* ⭐ **Only the *name* half, on the *line*, is in scope.**

## LE31 feature-gate verdict (recorded)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | ⭐ **FAILS as a build** — the pain is INFERRED, confidence **LOW**, ⭐ **and the defect is LATENT, not corrupting: ⭐ **no shipped code writes an `OrderItem` today** (the backend is 190 lines of models, one router `tables.py` at 71 lines, and a two-command bot). |
| 2 | Viability | passes for a document |
| 3 | Practicability & confidence | passes — vocabulary only. ⭐ **Rabbit holes named: ⭐ **(a) THREE mechanisms for carrying the name (a copy on the line / a rename-event table / both) — the choice is an OWNER decision; ⭐ **(b) what happens to the name when the line's dish is SWAPPED (feature 637's ground); ⭐ **(c) whether "the moment of the line" is the moment of sale or the moment the kitchen was told (feature 379's ground).** |
| 4 | Conflict | ⭐ **NO HARD CONFLICT, but ONE REAL TENSION.** Scoped against **444** (the price's change history), **449** (the price's provenance — ⭐ **and 449 already says the price is a snapshot**), **438** (the retirement flag — ⭐ **whose test 3 requires a historical line's `menu_item_id` to *resolve to a readable `MenuItem` row***), **596** (the dish's name being rewritten — ⭐ **whose Goal says a dish *"must still be traceable as 'Tiramisu'"***), **458** (name uniqueness), **537** (the dish swap), **522** (the catalogue delete guard), **430** (the line's insertion time). ⭐ **The tension is with 438 and 596: both rely on the line resolving *through* `menu_item_id`, and this slice says the line should also *carry* the name. ⭐ **A copy on the line does not remove the row, does not change the join, and does not resurrect the deleted-row problem 522 owns — the two can both hold.** |
| 5 | Outcome / appetite / scope | v1 outcome; ⭐ **≤ 1 hour, one document.** |
| 6 | Cost to operational value | passes for a document; ⭐ **no arithmetic is manufactured** |
| 7 | Circuit breaker / reversibility | passes — nothing was written; deleting one paragraph undoes it |
| | **DECISION** | ⭐ **`defer`** |

⭐ **Read the gate verdict before you read anything else.**

## What this slice does NOT authorise

⭐ **Write these down so a coding agent cannot mistake this for a build ticket:**

- ⭐ **NO column.** ⭐ **No `dish_name`, no `name_snapshot`, no `menu_item_name_at_sale` on `order_item`.** ⭐ **The contract's *Data model* section records the shape as a DECISION NOT YET MADE and marks it **NOT authorised** — read that section before anything else in it.**
- ⭐ **NO route, NO write path, NO read helper, NO filter.** ⭐ **In particular ⭐ **it does NOT build the order-taking path (feature 02), and it does NOT change how an `OrderItem` is written.**
- ⭐ **NO change to the price half.** ⭐ **That is features 444 and 449, and 449 has already been filed as `build`. ⭐ **Do not re-file the price.**
- ⭐ **NO change to the dish's rename rule.** ⭐ **That is feature 596.**
- ⭐ **NO change to the retirement flag or to any delete guard.** ⭐ **Those are features 438 and 522.**
- ⭐ **NO Telegram command.** ⭐ **The rule is enforced at the storage layer, not at a Telegram surface.**
- ⭐ **NO migration, NO alembic change, NO `PROJECT_CHARTER.md` edit, NO new pip dependency.**
- ⭐ **NO change to `StockEntry` — the append-only ledger is untouched.**
- ⭐ **NO test** — ⭐ **a test would assert a behaviour that this feature does not define.**
- ⭐ **NO adoption of the artifact's code, schema, migrations or OpenAPI.** ⭐ **The artifact is a ★1, licence-null, 5,726 KB Flask/Supabase hobby project.**

## Files to touch

⭐ **NONE. This slice touches no source file.**

The slice's own artefacts are exactly three files, all of which already exist as of this commit:

| File | Role |
|---|---|
| `features/640-…-v1-order-line-name-snapshot-vocabulary.md` | the contract — the rule, the measurement, the boundary |
| `specs/640-…-v1-order-line-name-snapshot-vocabulary-HANDOFF.md` | this file |
| `/opt/data/le31-daily-research-2026-12-31.md` | the report section that quotes the probe output |

## Verification protocol reference

⭐ **Re-run the parent probe to see the defect for yourself:**

```
/opt/data/le31-verify-venv-2026-12-31/bin/python /opt/data/le31_parent_execute_2026-12-31.py
```

⭐ **Expected: 15 checks, 15 passed, 0 failed. ⭐ **The passing checks ARE the findings** — the probe's design is that a PASS means the defect is present.** ⭐ **The four lines that matter are `A1` (no name column), `A2` (the name is derived from `menu_item`), `A3` (renaming the dish changes what an existing line reads) and `A4` (the CONTROL — the price half does NOT exhibit the defect, which is why this slice is narrow).**

⭐ **The manifest of raw bodies was re-derived by the parent from disk on 2026-12-31: 206 manifest records == 206 body files, 0 orphans, 0 byte mismatches, 0 sha256 mismatches.**

## Rollback path

⭐ **Trivially reversible: nothing was written to the codebase. ⭐ **Deleting the three files above (or reverting the commit) undoes the entire slice.**

⭐ **There is no schema to roll back, no migration to reverse, no flag to flip, and no runtime behaviour to disable** — ⭐ **because the slice authorises no code.**

## Mandatory LE31 skill list (load these first)

1. **`le31-conventions`** — ⭐ **the seven-check gate, the hard invariants, and §"Common Pitfalls" pitfall 2** (*"Treating research novelty as user demand"*). ⭐ **Also read its §"Hard invariants" §State and §Truth.**
2. **`le31-daily-research`** — the pass that produced this slice and the report it belongs to.
3. **`le31-feature-pipeline`** — the pipeline that produced this contract and this file.
4. **`le31-v1-feature-pattern`** — the contract shape and the slicing rules.
5. **`le31-research`** — the evidence discipline: observations vs inference, and the null-handling rules.
6. ⭐ **`le31-handoff-spec`** — the shape of this file.

⭐ **All six are on disk at `/opt/data/le31_mmm3_research_work/skills/<name>/SKILL.md`. ⭐ **They are NOT registered in the Hermes skill registry on this VPS — ⭐ **read them from disk, do not retry `skill_view`.** ⭐ **This is the 14th consecutive pass to read them from disk.**

## Open questions carried forward

1. ⭐ **A copy on the line, or a rename-event table, or both?** ⭐ **The three mechanisms and their trade-offs are tabulated in the contract's *Data model* section.** ⭐ **This is an owner decision and this slice does not make it.**
2. ⭐ **Does a dish SWAP rewrite the name on the line?** ⭐ **Feature 637 owns the swap event. ⭐ **The two must not be merged.**
3. ⭐ **Which moment is "the moment of the line" — the sale, or the kitchen being told?** ⭐ **Feature 379 owns actor attribution.**
4. ⭐ **Does the same rule apply to `Batch`?** ⭐ **Feature 588 owns a batch's dish rewrite.**
5. ⭐ **Does the copy distinguish "no name captured" from "the dish had no name"?** ⭐ **Same shape as the corpus's "no `created_at` anywhere" contradiction (feature 429).**

## Why this matters

⭐ **Because an order line is the record of what a guest asked for, and in LE31 it is the record of what a dish is called *now*.**

⭐ **Nothing errors when the dish is renamed. Nothing is inconsistent. The system simply stops being a record of the past — and the guest's bill, the kitchen's ticket and the owner's memory quietly disagree about what was ordered.**
