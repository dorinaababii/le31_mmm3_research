# HANDOFF — 642-krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-a-rating-is-allowed-only-after-the-order-is-delivered-and-there-is-one-rating-per-delivered-order-v1-verified-delivery-rating-window-vocabulary

> ⭐ **⚠️ THIS SLICE IS A `defer` ARTEFACT. A CODING AGENT MUST NOT IMPLEMENT IT.**
> ⭐ **It authorises NO column, NO route, NO write path, NO migration, NO test.**
> ⭐ **Its entire output is ONE DOCUMENT: the rule, the measurement, and the boundary.**
> ⭐ **If you were sent here to build something, **you were sent to the wrong slice**. Read §"What this slice does NOT authorise" below and stop.**
>
> ⭐ **⭐ **THE MOST IMPORTANT LINE IN THIS FILE:** ⭐ **this is the WEAKEST of today's three picks and the contract says so in its own Scope. ⭐ **LE31 v1 has no reason to want a rating — no customer account, no delivery, no customer surface. ⭐ **This slice records a RULE the corpus should recognise, not a feature the corpus should build.**

## Frozen identifiers (do not rename)

| Thing | Value |
|---|---|
| **Feature number** | **642** |
| **Slug** | `krishna-2431-zafra-mit-python-flask-supabase-postgresql-websockets-a-rating-is-allowed-only-after-the-order-is-delivered-and-there-is-one-rating-per-delivered-order-v1-verified-delivery-rating-window-vocabulary` |
| **Feature contract** | `features/642-…-v1-verified-delivery-rating-window-vocabulary.md` |
| **This file** | `specs/642-…-v1-verified-delivery-rating-window-vocabulary-HANDOFF.md` |
| **Bucket** | **v1** — external cross-section reference, **vocabulary only** |
| **Verdict** | **`defer`** |
| **Evidence class** | mechanism **OBSERVED** (high) · operator demand **INFERRED** (low) |
| **Source artifact** | `https://github.com/krishna-2431/zafra` (⭐ **the SAME artifact as Pick A — the two rules come from one README and must not be merged**) |
| **Licence** | ⭐ **NOASSERTION — the GitHub API returns **NO `license` object** (`spdx_id = None`). ⭐ **Nothing may be taken from this artifact. Only its stated rule may be carried.** |
| **In-window by** | `created_at` **2026-12-30** AND `pushed_at` **2026-12-31** — ⭐ **IN-WINDOW BY BOTH FIELDS** |
| **Raw bodies** | `/tmp/le31-daily-2026-12-31/gh/readme/krishna-2431__zafra.md` (GitHub API envelope, base64 `content`) · `/tmp/le31-daily-2026-12-31/gh/repos/krishna-2431__zafra.json` |
| **Report** | `/opt/data/le31-daily-research-2026-12-31.md` |
| **Probe** | `/opt/data/le31_parent_execute_2026-12-31.py` (15 checks, 15 passed, 0 failed) |
| **Probe venv** | `/opt/data/le31-verify-venv-2026-12-31/bin/python` (`sqlmodel 0.0.67`, `sqlalchemy 2.1.10`) |
| **Corpus sweep** | `/opt/data/le31_parent_gap_hunt_2026-12-31.py` + `/opt/data/le31_parent_final_ownership_2026-12-31.py` (1,305 files) |
| **Linear sub-issue** | ⭐ **NOT CREATED — the Linear write endpoint is blocked.** ⭐ **Payload at `/opt/data/le31-daily-research-2026-12-31.linear-fallback.json`.** |

## The one rule this slice records

> ⭐ **A rating is a statement about a completed delivery, so it may be given only after the order is delivered, and only once per delivered order.**
> ⭐ **The artifact's own words (README):** ***"verified ratings allowed only after delivery (one rating per delivered order)"***

⭐ **The parenthetical is the half that is not obvious, and it is a **uniqueness** rule: ⭐ **a second rating on the same delivered order is not a second opinion, it is a second fact about the same order — and the artifact refuses it.**

⭐ **This is a rule about EVIDENCE, not about stars. ⭐ **The rating is not a score; it is a statement that the guest received the order.**

## LE31 feature-gate verdict (recorded)

| # | Check | Verdict |
|---|---|---|
| 1 | Raison d'être / JTBD | ⭐ **FAILS as a build** — the pain is INFERRED, confidence **LOW**, ⭐ **and it is WEAKER than Pick A: ⭐ **LE31 v1 has no rating, no review, no delivery, no customer account and no customer surface at all (⭐ **feature 29's "owner no account, live floor link" ground**), ⭐ **so there is no audience for a reputation and no actor who could give one.** ⭐ **The defect is not merely latent — the subject does not exist.** |
| 2 | Viability | passes for a document |
| 3 | Practicability & confidence | passes — vocabulary only. ⭐ **Rabbit holes named: ⭐ **(a) THREE things LE31 would need and has none of — a rating row, a `delivered` state, and an order-level object to hang the rating on (⭐ **which feature 641's contract records as missing too**); ⭐ **(b) is "delivered" a state or a fact — ⭐ **LE31's own word is `served` (⭐ **`ItemStatus` has `served` and no `delivered`), because LE31's guest is served at a table, not delivered to**; ⭐ **(c) does the rule survive a *returned* order.** |
| 4 | Conflict | ⭐ **NO HARD CONFLICT, but ONE ADJACENCY THAT MUST NOT BE MERGED.** Scoped against **22** (`sentiment-analysis`, v2-AI — ⭐ **owns *reading* reviews at scale, the opposite end of the pipeline**), **328** (`themanoj-025-Dabba`, v2-AI — ⭐ **an ML platform's ratings/sentiment/ETA model**), **636** (`venumadhav-88/twiggy` — ⭐ **owns *verified delivered* as a **GRANT**: *"idempotent rewards only on verified delivered orders"* — ⭐ **636 says a grant fires only on a verified delivery; this slice says a *rating* may only be given on a verified delivery, and only once**), **461** (what a cancellation does to the ledger), **29** (the no-customer-surface ground). ⭐ **636 and this slice are adjacent and a reviewer must be able to check each on its own.** |
| 5 | Outcome / appetite / scope | v1 outcome; ⭐ **≤ 45 minutes, one document.** |
| 6 | Cost to operational value | passes for a document; ⭐ **no arithmetic is manufactured** |
| 7 | Circuit breaker / reversibility | passes — nothing was written; deleting one paragraph undoes it |
| | **DECISION** | ⭐ **`defer`** |

⭐ **Read the gate verdict before you read anything else.**

## What this slice does NOT authorise

⭐ **Write these down so a coding agent cannot mistake this for a build ticket:**

- ⭐ **NO column.** ⭐ **No `Rating` table, no `rating`, no `score`, no `stars`, no `review`, no `delivered_at`, no `delivered` state.**
- ⭐ **NO route, NO write path, NO uniqueness constraint, NO index.**
- ⭐ **NO argument that LE31 needs ratings.** ⭐ **It does not, in v1, and this contract does not make that argument.**
- ⭐ **NO change to feature 636's verified-delivered grant.** ⭐ **That is 636's, and the two must not be merged.**
- ⭐ **NO sentiment analysis, NO review-reading, NO v2-AI work.** ⭐ **That is feature 22 and feature 328.**
- ⭐ **NO customer surface, NO account, NO notification.**
- ⭐ **NO Telegram command.** ⭐ **A rating is given by a guest, and LE31 v1 has no guest-facing surface — ⭐ **the Telegram surface is the *cook's* bot, and it has two commands.**
- ⭐ **NO migration, NO alembic change, NO `PROJECT_CHARTER.md` edit, NO new pip dependency.**
- ⭐ **NO test** — ⭐ **a test would assert a behaviour that this feature does not define.**
- ⭐ **NO adoption of the artifact's code, schema, migrations or OpenAPI.** ⭐ **The artifact is a ★1, licence-null, 5,726 KB Flask/Supabase hobby project.**

## Files to touch

⭐ **NONE. This slice touches no source file.**

The slice's own artefacts are exactly three files, all of which already exist as of this commit:

| File | Role |
|---|---|
| `features/642-…-v1-verified-delivery-rating-window-vocabulary.md` | the contract — the rule, the measurement, the boundary, and **the stated weakness** |
| `specs/642-…-v1-verified-delivery-rating-window-vocabulary-HANDOFF.md` | this file |
| `/opt/data/le31-daily-research-2026-12-31.md` | the report section that quotes the schema census |

## Verification protocol reference

⭐ **Re-run the parent probe to see the schema census for yourself:**

```
/opt/data/le31-verify-venv-2026-12-31/bin/python /opt/data/le31_parent_execute_2026-12-31.py
```

⭐ **Expected: 15 checks, 15 passed, 0 failed. ⭐ **The passing checks ARE the findings.** ⭐ **For this slice the load-bearing facts are the four `models.py` probes: `rating` → False, `review` → False, `feedback` → False, `delivered` → False — ⭐ **against a schema of ten tables and seventy columns.**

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

1. ⭐ **Does LE31 v1 want a customer surface at all?** ⭐ **If not, this rule has no home in v1 and the contract is a note for whoever builds one.**
2. ⭐ **Is the gate `served` (LE31's word) or `delivered` (the artifact's word)?** ⭐ **This is exactly the kind of vocabulary mismatch the corpus exists to catch.**
3. ⭐ **Does the rule survive a *returned* order?** ⭐ **The artifact does not say; the corpus's refund ground (feature 450) is a different subject.**
4. ⭐ **Who may rate — the guest, the owner on the guest's behalf, or anyone?** ⭐ **The artifact says *"verified"* without saying who verifies; `AppUser.role` has no customer role.**
5. ⭐ **Does the rating belong to the order, the visit, or the dish?** ⭐ **The artifact attaches it to the order; the corpus's unit of business is the *visit*.**

## Why this matters

⭐ **Because the moment a system accepts a statement, it should be able to say what the statement is about — and the corpus has a rule for every other fact it records and none for this one.**

⭐ **LE31 is careful about its facts. ⭐ **The ledger is append-only. ⭐ **The tip is derived, not stored. ⭐ **The quantity remaining is derived, not stored (feature 374). ⭐ **The bill is derived from its lines (feature 415). ⭐ **Every one of those is a statement that a number must be *earned* from something else, not written by a caller.**

⭐ **A rating, if LE31 ever has one, is the same kind of fact: a claim about a delivery, made once, by someone who was there. ⭐ **And the rule that makes it trustworthy is two lines long.**
