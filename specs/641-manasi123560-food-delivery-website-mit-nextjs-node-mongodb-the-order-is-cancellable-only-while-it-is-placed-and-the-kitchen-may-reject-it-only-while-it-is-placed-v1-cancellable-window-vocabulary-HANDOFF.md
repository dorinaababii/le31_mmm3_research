# HANDOFF — 641-manasi123560-food-delivery-website-mit-nextjs-node-mongodb-the-order-is-cancellable-only-while-it-is-placed-and-the-kitchen-may-reject-it-only-while-it-is-placed-v1-cancellable-window-vocabulary

> ⭐ **⚠️ THIS SLICE IS A `defer` ARTEFACT. A CODING AGENT MUST NOT IMPLEMENT IT.**
> ⭐ **It authorises NO column, NO route, NO write path, NO migration, NO test.**
> ⭐ **Its entire output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
> ⭐ **If you were sent here to build something, **you were sent to the wrong slice**. Read §"What this slice does NOT authorise" below and stop.**
>
> ⭐ **⭐ **THE MOST IMPORTANT LINE IN THIS FILE:** ⭐ **feature **394** (`le31-guarded-state-transition`) **owns the *transition*; ⭐ **feature **379** owns the *actor*. ⭐ **This slice owns the *WINDOW* and *who may act inside it* — ⭐ **and LE31 has NO order-level object for a window to attach to.**

## Frozen identifiers (do not rename)

| Thing | Value |
|---|---|
| **Feature number** | **641** |
| **Slug** | `manasi123560-food-delivery-website-mit-nextjs-node-mongodb-the-order-is-cancellable-only-while-it-is-placed-and-the-kitchen-may-reject-it-only-while-it-is-placed-v1-cancellable-window-vocabulary` |
| **Feature contract** | `features/641-manasi123560-food-delivery-website-mit-nextjs-node-mongodb-the-order-is-cancellable-only-while-it-is-placed-and-the-kitchen-may-reject-it-only-while-it-is-placed-v1-cancellable-window-vocabulary.md` |
| **This file** | `specs/641-manasi123560-food-delivery-website-mit-nextjs-node-mongodb-the-order-is-cancellable-only-while-it-is-placed-and-the-kitchen-may-reject-it-only-while-it-is-placed-v1-cancellable-window-vocabulary-HANDOFF.md` |
| **Bucket** | **v1** — external cross-section reference, **vocabulary only** |
| **Verdict** | **`defer`** |
| **Evidence class** | mechanism **OBSERVED** (high) · operator demand **INFERRED** (low) |
| **Source artifact** | `https://github.com/manasi123560/food-delivery-website` |
| **Licence** | ⭐ **NOASSERTION — the GitHub API returns **NO `license` object** (`spdx_id = None`). ⭐ **Nothing may be taken from this artifact. Only its stated rule may be carried.** |
| **In-window by** | `created_at` **2026-12-31** AND `pushed_at` **2026-12-31** — ⭐ **IN-WINDOW BY BOTH FIELDS** |
| **Raw bodies** | `/tmp/le31-daily-2026-12-31/gh/readme/manasi123560__food-delivery-website.md` (GitHub API envelope, base64 `content`) · `/tmp/le31-daily-2026-12-31/gh/repos/manasi123560__food-delivery-website.json` |
| **Report** | `/opt/data/le31-daily-research-2026-12-31.md` |
| **Probe** | `/opt/data/le31_parent_execute_2026-12-31.py` (15 checks, 15 passed, 0 failed) |
| **Probe venv** | `/opt/data/le31-verify-venv-2026-12-31/bin/python` (`sqlmodel 0.0.67`, `sqlalchemy 2.1.10`) |
| **Corpus sweep** | `/opt/data/le31_parent_gap_hunt_2026-12-31.py` + `/opt/data/le31_parent_final_ownership_2026-12-31.py` (1,305 files) |
| **Linear sub-issue** | ⭐ **NOT CREATED — the Linear write endpoint is blocked.** ⭐ **Payload at `/opt/data/le31-daily-research-2026-12-31.linear-fallback.json`.** |

## The one rule this slice records

> ⭐ **An order may be cancelled by the customer, and rejected by the kitchen, only while it is still `placed`.**
> ⭐ **The artifact's own words (README):** ***"Customers can cancel, and restaurants can reject, only while the order is `placed`."***

⭐ **One sentence, carrying three things the corpus does not have anywhere:** ⭐ **(1) a *state* named `placed`; ⭐ **(2) a *window* bounded by that state; ⭐ **(3) TWO different actors with TWO different verbs, sharing ONE window.**

⭐ **A window is only expressible against an ORDER. ⭐ **LE31 has no `Order` table — its ten tables are `Table`, `AppUser`, `MenuItem`, `Batch`, `StockEntry`, `Visit`, `OrderItem`, `Bill`, `DerivedTip`, `Shift` — ⭐ **so the vocabulary of "the order's state" does not exist yet, and this slice records that instead of inventing it.**

## LE31 feature-gate verdict (recorded)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | ⭐ **FAILS as a build** — the pain is INFERRED, confidence **LOW**, ⭐ **and the defect is LATENT, not corrupting: ⭐ **there is no order flow at all** (the backend is 190 lines of models, one router `tables.py` at 71 lines, a two-command bot). ⭐ **There is also NO customer surface in LE31 v1** (⭐ **feature 29's "owner no account, live floor link" ground**) — ⭐ **so the *customer's* half of the rule has no actor in the system at all.** |
| 2 | Viability | passes for a document |
| 3 | Practicability & confidence | passes — vocabulary only. ⭐ **Rabbit holes named: ⭐ **(a) WHICH object carries the state — the `Visit` (⭐ **the corpus's implicit order — feature 454) or a new `Order` table; ⭐ **(b) is the window a *state* (the artifact's form) or a *timestamp* (⭐ **the form the corpus's other windows use — feature 617's portion-transfer window**); ⭐ **(c) does the window close on the kitchen accepting or on the clock.** |
| 4 | Conflict | ⭐ **NO HARD CONFLICT.** Scoped against **394** (the guarded transition — ⭐ **owns the *transition*, not the *window*; ⭐ **and its own title records the gap: *"no DB constraints and `OrderItem.status` has no write site"***), **379** (the transition actor — ⭐ **owns the *actor*, and cannot tell a customer cancelling from a kitchen rejecting because it has no field for it**), **430** (the line's identity), **454** (a visit closed with lines and no bill), **461** (what a cancellation does to the *ledger*), **502** (the shipped screen's line removal), **02** (order taking), **09** (kitchen delay visibility). ⭐ **The two nearest owners are adjacent, not overlapping: ⭐ **a guarded transition says *this change is legal*; a window says *this change is legal only until that point*.** |
| 5 | Outcome / appetite / scope | v1 outcome; ⭐ **≤ 1 hour, one document.** |
| 6 | Cost to operational value | passes for a document; ⭐ **no arithmetic is manufactured** |
| 7 | Circuit breaker / reversibility | passes — nothing was written; deleting one paragraph undoes it |
| | **DECISION** | ⭐ **`defer`** |

⭐ **Read the gate verdict before you read anything else.**

## What this slice does NOT authorise

⭐ **Write these down so a coding agent cannot mistake this for a build ticket:**

- ⭐ **NO column.** ⭐ **No `Order` table, no `order_status`, no `placed_at`, no `cancelled_at`, no `rejected_at`, no `cancelled_by`.**
- ⭐ **NO route.** ⭐ **In particular ⭐ **it does NOT build `POST /api/orders/{id}/cancel` or a `/reject` route, ⭐ **and it does NOT build the order-taking path (feature 02).**
- ⭐ **NO write path, NO read helper, NO filter.**
- ⭐ **NO change to how `OrderItem.status` may change.** ⭐ **That is feature 394.**
- ⭐ **NO actor field.** ⭐ **That is feature 379.**
- ⭐ **NO change to the ledger's treatment of a cancellation.** ⭐ **That is feature 461.**
- ⭐ **NO Telegram command.** ⭐ **And the reason is the corpus's own invariant: ⭐ **§3.4 / `le31-conventions` §State say operational transitions are **explicit user actions** and that LE31 must not *"silently send, serve, close, or reconcile an order"*.** ⭐ **A cancel action would belong at the surface where the action is taken — ⭐ **and LE31 has no such surface yet.**
- ⭐ **NO customer surface, NO notification, NO driver, NO ETA, NO receipt.** ⭐ **LE31 v1 is one restaurant, two surfaces and a table.**
- ⭐ **NO migration, NO alembic change, NO `PROJECT_CHARTER.md` edit, NO new pip dependency.**
- ⭐ **NO test** — ⭐ **a test would assert a behaviour that this feature does not define.**
- ⭐ **NO adoption of the artifact's code, schema, migrations or OpenAPI.** ⭐ **The artifact is a ★0, licence-null, 363 KB Next.js/MongoDB project **whose own README warns that `npm audit` reports security advisories** — ⭐ **recorded so a future pass does not cite it as a field-tested rule.**

## Files to touch

⭐ **NONE. This slice touches no source file.**

The slice's own artefacts are exactly three files, all of which already exist as of this commit:

| File | Role |
|---|---|
| `features/641-…-v1-cancellable-window-vocabulary.md` | the contract — the rule, the measurement, the boundary |
| `specs/641-…-v1-cancellable-window-vocabulary-HANDOFF.md` | this file |
| `/opt/data/le31-daily-research-2026-12-31.md` | the report section that quotes the schema census |

## Verification protocol reference

⭐ **Re-run the parent probe to see the schema census for yourself:**

```
/opt/data/le31-verify-venv-2026-12-31/bin/python /opt/data/le31_parent_execute_2026-12-31.py
```

⭐ **Expected: 15 checks, 15 passed, 0 failed. ⭐ **The passing checks ARE the findings.** ⭐ **For this slice the load-bearing facts are the table census (ten tables, seventy columns, no `Order`) and the four `models.py` probes: `reject` → False, `transition` → False, `rating` → False, `delivered` → False.**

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

1. ⭐ **Is the order a `Visit`, or does LE31 need an `Order`?** ⭐ **Feature 454 already records a visit closed with lines and no bill.** ⭐ **This slice does not answer it.**
2. ⭐ **Where is the cancelling party recorded, and is there a customer role at all?** ⭐ **Feature 379 owns the actor field's absence; `AppUser.role` has `server`/`cook`/`manager` and no customer.**
3. ⭐ **Does the window close on the kitchen accepting, or on the clock?** ⭐ **The artifact uses a state.**
4. ⭐ **What does the ledger look like when a cancellation is refused?** ⭐ **Feature 461 owns the accepted case; the refused case is untested.**
5. ⭐ **Is `rejected` a state or an event?** ⭐ **The artifact's sentence does not say.**

## Why this matters

⭐ **Because "cancel" is not one decision. It is two, made by two people, about the same object, and they stop being possible at the same moment for the same reason — the kitchen has started cooking.**

⭐ **A single flag cannot express that. ⭐ **Either the customer can cancel forever (the kitchen cooks a dish nobody will eat and the ledger records a sale that never happened), or the customer can never cancel (a guest who ordered the wrong thing has no way out, and the owner takes the complaint).**

⭐ **And the rule the corpus *does* have — the guarded transition (394) — does not catch either failure. ⭐ **A guarded transition refuses an *illegal* change; cancelling a `served` line may well be legal, and the ledger must then reverse it (461). ⭐ **The window is a different question, and it is the question a guest actually asks.**
