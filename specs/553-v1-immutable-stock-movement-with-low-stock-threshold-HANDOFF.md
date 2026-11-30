# HANDOFF — Feature 553: v1 immutable stock movement with low-stock threshold

## Active feature path

`features/553-v1-immutable-stock-movement-with-low-stock-threshold.md`

**Disposition:** `defer` — v1 parking-lot vocabulary reference. **A coding agent must not implement this feature from this handoff.** The handoff records the movement-immutability rule *as stated at the API surface* and the low-stock predicate, the trap that a stored current-quantity column would recreate feature 374's defect, and the blocking open question about whether the minimum is a hard floor or a warning.

## Seven-check gate verdict

| Check | Verdict |
|---|---|
| 1. Raison d'être / JTBD | **REPORTED, medium confidence** — the low-stock job appears in the `cotlet-connect` operator job tables (*"show which products are under their minimum level and make a reorder list by supplier"*), and LE31's own corpus census flags low-stock/par-levels as one of four thin areas. **Still not observed from an LE31 owner.** |
| 2. Viability | **PASS** — a threshold and a reorder list are things the owner reads; nothing hidden, nothing needing a recurring specialist. |
| 3. Practicability / confidence | **FAIL on the stack, PASS on the rules** — Java 21 / Spring Boot / Hibernate / JPA is not LE31's Python / SQLModel / Postgres stack, and **a stack change requires an explicit charter decision** (§3.1), so **no code here is adoptable**. The *rules* are stated unusually explicitly in the source's own "Business Rules" section, which is the strongest evidence in this pick. |
| 4. Conflict | **No hard conflict** — the immutable-movement rule *is* LE31's §3.3 invariant, so this is reinforcement. **The one thing to keep honest:** LE31's charter says current stock is **derived** from entries, so a **stored** `currentStock` column would be a **new stored-derivable conflict** — exactly the class feature 374 records for `Batch.qty_remaining`. **The threshold comparison must read the derivation.** |
| 5. Outcome, appetite, scope | **DEFER, with a routing caveat** — a purchasing-threshold feature may be owner-facing **v2** work, not v1. **That would change the project attachment from `le31 v1 — Core MVP` to `le31 Research`.** The contract records this as unresolved. |
| 6. Cost to operational value | **Implementation cost is low; the reason not to build it is that the demand is unevidenced** — recorded plainly rather than dressed as a number. |
| 7. Circuit breaker / reversibility | **PASS** — documentation only, fully reversible, no code authorised, no dependency added. |

## Files to touch

**None in this disposition.** The only repository files for this slice are the feature contract above and this HANDOFF.

If a future threshold feature is separately approved, likely touch points are:

- `backend/app/models.py` — future `StockThreshold` table (**only** the threshold; **never** a current-quantity column);
- `backend/app/services/stock.py` — future **derived** current-quantity function, shared by the threshold comparison and the existing stock surfaces;
- `backend/app/services/alerts.py` or a future `backend/app/services/reorder.py` — future low-stock assessment and whatever it triggers;
- `backend/app/routers/stock.py` — a future surface listing low items;
- tests — the threshold is compared against the **derived** quantity; there is **no** column storing that quantity; a movement record has **no** update or delete path; the comparison is **inclusive** at the boundary; an outbound movement below the minimum behaves as the (decided) rule says.

**Ordering constraints (not optional):**

1. A future implementation must land **with** feature 373's derive-never-store rule and **after** feature 374's derived-not-stored pattern, and **must not** introduce a cached stock count at any layer to make the comparison cheap. **If a threshold feature lands with a convenience column, it has failed — regardless of how many tests pass.** This is the specific, likely failure this contract exists to prevent.
2. A future implementation must land **after** feature 470's append-only guard is closed, and must not become a write path around it.
3. The threshold comparison must operate on **derived** stock, and the derived quantity must be **reused** by the existing stock surfaces rather than computed a second way — two derivations of one fact is the drift class LE31's first-party defects repeatedly record.
4. **Do not port the source's locking strategy** (`@Version` optimistic locking plus pessimistic row locks). LE31's stock-deduction concurrency model is a separate, open question and is not settled by this pick.

## Verification protocol reference

For this defer disposition, verification is documentary:

1. Read `features/553-v1-immutable-stock-movement-with-low-stock-threshold.md`.
2. Re-read the source evidence at `/tmp/le31-daily-2026-11-30/readme/readme_14_barubdg__inventory-alert-api.md` (the seven "Business Rules" bullets, the `currentStock <= minimumStockLevel` low-stock line, and the transactional-locking line) and the repository metadata at `/tmp/le31-daily-2026-11-30/repos/repo_14_barubdg__inventory-alert-api.json`.
3. Confirm the parent report at `/opt/data/le31-daily-research-2026-11-30.md` records the pick as `defer` and the project attachment as `le31 v1 — Core MVP`.
4. Confirm the dedup result by re-running the corpus sweep: `grep -rilE 'minimumStockLevel|minimum stock level|par.?level|currentStock' features/ specs/` → **0 files**, and `grep -ril 'low.stock' features/ specs/` → 11 files, **none of which is a threshold rule**.
5. Confirm the boundaries hold: feature 373 (`offline-first-derive-never-store`) and feature 374 (`derive-batch-qty-remaining`) state the derive-never-store rule that this pick must not undercut, and feature 470 states the append-only guard whose *enforcement point* this pick sharpens.

For a future implementation, required verification includes a test proving **no column stores the current quantity**, a test proving **the threshold is compared against the derivation**, a test proving **a movement record has no update or delete path**, a test proving **the comparison is inclusive at the boundary** (an item at exactly its minimum *is* low), and a test proving **the derivation used by the threshold is the same function the existing stock surfaces use**. The repository currently has **no test harness, no `pyproject.toml`, no `pytest`/`conftest.py` and no test directory** — the implementer must establish the harness as part of the slice, and must not assume one exists.

**Nothing was executed against Postgres during this research pass.** The findings are README- and metadata-level. A future implementation must verify against a live database, not only against the DDL rendering.

## Rollback path

- Delete `features/553-v1-immutable-stock-movement-with-low-stock-threshold.md`.
- Delete `specs/553-v1-immutable-stock-movement-with-low-stock-threshold-HANDOFF.md`.
- Remove the feature-553 row from `/opt/data/INDEX.md`.
- No application rollback is needed because this slice changes no runtime code.

## Mandatory LE31 skill list

Before any future implementation, load and follow:

- `le31-conventions` — charter §3.1 the stack and scope invariants, §3.3 the append-only stock ledger, the truth invariant, and the **seven-check feature gate**;
- `le31-research-workflow` — signed-delta and source-evidence discipline;
- `le31-v1-feature-pattern` — contract conventions, slicing rules, and the *Definition of Done*;
- `le31-handoff-spec` — frozen-contract and HANDOFF discipline;
- `le31-coding-agent-brief` — paste-in prompt generation from this slice contract;
- `pre-merge-review` — independent review before merge.

## Trigger to promote

Promote only when **all** of the following hold:

1. **The hard-floor-vs-warning question has an owner answer.** One reading blocks the outbound movement; the other flags it. **These are opposite features** and the source does not answer it. This is the blocking question.
2. **An LE31 owner has asked for a reorder list or a low-stock notice** — the check-1 failure is the blocking one. The source's operator job table is vendor-reported, not LE31-observed.
3. **The "minimum" for a prepared item has a definition.** LE31's stock is a recipe/batch quantity; the source's is a purchased product, and the mapping is not in the source.
4. **Who sets the threshold and how often** is decided. A threshold nobody reviews is a stale threshold that fires at the wrong time.
5. **A low reading has a consequence and an acknowledgement.** A flag with no consequence trains the owner to ignore alerts.
6. **The v1-vs-v2 routing question is answered** — if this is owner-facing v2 work, the project attachment changes from `le31 v1 — Core MVP` to `le31 Research`.
7. Features 373 and 374 are closed, and a separate feature is scoped and gated.

**Recorded as a legitimate outcome: this feature is deleted at review** if the reorder-need never appears in LE31's own evidence. **The vocabulary's standing value survives deletion** — the sharpened immutability formulation (*"cannot be updated or deleted through the API"*) belongs to feature 470's enforcement question, which is worth pursuing whether or not a threshold is ever built.
