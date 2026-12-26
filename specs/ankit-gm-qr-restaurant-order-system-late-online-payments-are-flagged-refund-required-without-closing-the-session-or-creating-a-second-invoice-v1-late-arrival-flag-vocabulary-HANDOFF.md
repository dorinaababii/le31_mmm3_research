# HANDOFF — ankit-gm-qr-restaurant-order-system-late-online-payments-are-flagged-refund-required-without-closing-the-session-or-creating-a-second-invoice-v1-late-arrival-flag-vocabulary

> **Slice contract for the coding agent.** Produced by the LE31 daily-research pass of **2026-12-26**, **Pick A**.
>
> **Feature file**: `features/625-ankit-gm-qr-restaurant-order-system-late-online-payments-are-flagged-refund-required-without-closing-the-session-or-creating-a-second-invoice-v1-late-arrival-flag-vocabulary.md`
>
> **Active feature path**: `/opt/data/le31_mmm3_research_work/features/625-ankit-gm-qr-restaurant-order-system-late-online-payments-are-flagged-refund-required-without-closing-the-session-or-creating-a-second-invoice-v1-late-arrival-flag-vocabulary.md`
>
> **LE31 feature gate verdict**: ⭐ **`defer`** — **PARKING-LOT REFERENCE, NOT A TICKET.** ⭐ **The failed or uncertain check is stated BEFORE the decision, per the gate: check 1 (raison d'être) **FAILS as a build**, because the pain is **INFERRED** — *"When a card payment arrives after the table's bill was already settled in cash, the owner wants to see that the money has landed and be told what to do about it, but struggles because LE31 has no payment record and no place for a payment that arrives late …"*. Evidence class **OBSERVED** for the mechanism (read verbatim from the in-window README; the LE31-side gap proved by EXECUTION against LE31's real `backend/app/models.py`). Confidence **high** for the mechanism, **medium** for the demand. See the feature file's *Description* / *Why this matters* and the gate table in `/opt/data/le31-daily-research-2026-12-26.md`.
>
> ⭐ **⚠️ LICENCE CONSTRAINT — PART OF THIS CONTRACT, NOT A FOOTNOTE.** ⭐ **The GitHub API returns NO `license` object for `ankit-gm/Qr-restaurant-order-system` — the SPDX id is absent, which is NOASSERTION.** ⭐ **Per the corpus's own `github-spdx-case-sensitive-license-filter` rule, an absent SPDX id is NOT a permissive licence, so this artifact is VOCABULARY ONLY and **NO CODE MAY EVER BE TAKEN FROM IT.** ⭐ **The mechanism is copied as prose; the implementation, if it ever happens, is LE31's own.**
>
> **Report**: `/opt/data/le31-daily-research-2026-12-26.md`
> **Raw fetches**: `/tmp/le31-daily-2026-12-26/` — 324 body files, 98,759,022 bytes, 0 orphans, 0 phantoms, 0 byte mismatches; the anti-fabrication canary returns 0 token matches over every raw file.
> **Parent probe**: `/opt/data/le31_parent_execute_2026-12-26.py` — re-runnable, exit code load-bearing.

## Trigger policy

⭐ **This is a `defer` contract. The external coding agent is NOT authorised to implement this slice, and MUST NOT write code for it.**

⭐ **The deliverable of this slice is the two documents beside it — this handoff and `features/625-…`. ⭐ **If you are reading this expecting a task, you are reading the wrong thing: there is no implementation, and the handoff exists precisely so that you STOP.**

**What the agent MAY do, and should do without further scoping:**

1. **Read the feature file (`features/625-…`) and this handoff.** That is the whole task.
2. Load **`le31-conventions`** — §3.1 (explicit state transitions; the append-only `StockEntry` invariant), §3.2 (the fixed stack), §3.4 (AI may assist owner/staff, with observable evidence and a non-AI fallback), the truth invariant, and the **seven-check feature gate**.
3. Load **`le31-v1-feature-pattern`** — the contract shape, the slicing rules, and the *Definition of Done*.
4. Load **`le31-feature-pipeline`** and **`le31-handoff-spec`** — this is a `v1` bucket slice and the artefacts must land where the pipeline expects them.
5. ⭐ **Read `features/450-le31-a-refund-has-no-payment-to-be-capped-against` FIRST.** ⭐ **Feature 450 is a `build` and it owns the payment table, the refund's bound and the refund's shape. ⭐ **This slice must not re-file any of it — and the boundary between a FLAG and a REFUND ROW is the single most important sentence in this contract.**
6. ⭐ **Read `features/514-v2-payment-reconciliation-queue-a-payment-made-in-the-world-is-not-money-until-it-is-matched`.** ⭐ **That is the MATCHING half; this slice is the TIMING and the ORDERING.**
7. ⭐ **Read `features/584-eyuBirhanu-restaurant-purchasing-agent-…` and `features/118-textile-erp-whatsapp-conversation-first-audit-erp`.** ⭐ **These are the two corpus files that mention a *second invoice*, and they are NEIGHBOURS, not owners.**
8. **Record, in one line, that this slice's rule is the late-arrival flag and that the refund's bound is feature 450's.**

**What the agent MUST NOT do** — each of these is another feature's territory, and widening into any of them is a defect, not initiative:

- ⭐ **Write ANY code for this slice.** ⭐ **No table, no column, no enum, no route, no bot command, no helper, no test.** ⭐ **The verdict is `defer` and the deliverable is documentation.**
- ⭐ **Add a `Payment` table, a payment row, or a payment state.** ⭐ **Feature **450** owns that and it is already filed as a `build`.**
- ⭐ **Restate the refund's BOUND** (a refund may not exceed the payment it reverses). ⭐ **Feature 450 owns it.**
- ⭐ **Restate the payment's MATCHING.** ⭐ **Feature 514 owns it.**
- ⭐ **Write the bill-close route.** ⭐ **Feature 415 owns it.**
- ⭐ **Change `bill.total_paid`, `bill.payment_method`, `bill.paid_at` or `bill.closed_by`.** ⭐ **Features 391, 420, 457 and 443 own them.**
- ⭐ **Add a provider integration** — Razorpay, Stripe, a webhook, a callback, a poller. ⭐ **§3.2 commits LE31 to a single online server-authoritative VPS with no provider dependency.**
- ⭐ **Add a `StockEntry` row, a `StockReason` member, or anything to the ledger.** ⭐ **Features 03, 421, 432/461 and 419 own it, and ⭐ **a late arrival is NOT a movement.**
- ⭐ **Touch `shift` or its money columns.** ⭐ **Features 613, 536/567/575/578/597, 609 and 622 own those.**
- ⭐ **Introduce Alembic, write a migration, add an `alembic` dependency, an `alembic.ini` or a `migrations/` directory**, or change `PROJECT_CHARTER.md`.
- ⭐ **Add a new pip dependency.**
- ⭐ **Take any code, snippet, schema or query from the artifact.** ⭐ **It is NOASSERTION.**

**Disambiguation**: this slice is about **a payment that arrives after the session it describes**. It is **not** about the refund's bound (450), the payment's matching (514), the bill-close route (415), the tip formula (420), the money precision (411), the expected-cash derivation (391), the exactly-once action claim (584), the duplicate-invoice detection (118), the idempotency key (400), the outbox (412), the shift's variance (622), or the role's read sites (403).

## Frozen contract

**The one thing this contract exists to make true:** *a fact that arrives after the moment it describes has passed is flagged for a human; the thing it describes is left unchanged; and no second document is produced for it.*

Concretely, after this slice lands — **which means after this DOCUMENT lands, because there is no code**:

1. ⭐ **The rule is written down, in one place,** in the form: *a late arrival is flagged; the thing it describes is left unchanged; no second document is created.*
2. ⭐ **The four terminal states are named,** because the rule is only meaningful against them: **reopened · closed · settled by cash · failed.** ⭐ **Each is a state in which the arriving payment no longer has a slot.**
3. ⭐ **The response is a FLAG**, not an application and not a refusal — ⭐ **the late payment is recorded as a pending obligation on a human.**
4. ⭐ **The thing it describes is left exactly as it was.** ⭐ **A late arrival closes nothing, re-closes nothing, un-settles nothing and revives nothing.**
5. ⭐ **No second document is created for it,** and that is stated as a **consequence of the flag**, not as a separate rule with its own rationale.
6. ⭐ **The boundary against feature 450 is stated explicitly:** ⭐ **a flag is NOT a refund row. ⭐ **A refund is a bounded, recorded event that points at the payment it reverses; a flag is a pending obligation that points at nothing yet.**
7. ⭐ **The boundary against feature 514 is stated explicitly:** ⭐ **matching is 514's; timing and ordering are this slice's.**
8. ⭐ **The vocabulary note records what LE31 does NOT have:** ⭐ **no payment record, no payment state, no external transaction reference, and nowhere for a late arrival to land.**

**The prohibition:** ⭐ **treating the late arrival as a correction.** ⭐ **A late arrival is not a correction, not a movement, not a reversal and not a second document. ⭐ **A flag is a flag.**

### The 450 boundary — resolve before any future implementation

⭐ **Feature 450's own Open question 2 asks *"May a refund be issued after the bill is closed?"* and records the answer as *"yes … a closed bill is not a reason to refuse a refund."* ⭐ **That question is about a refund a HUMAN initiates. ⭐ **This slice is about a payment that arrives on its own, without a human, after the session is gone. ⭐ **Those are different events and they must not share a row.**

⭐ **The rule this slice records:** ⭐ **a payment that arrives late is flagged. ⭐ **A refund a human decides to issue is a refund row. ⭐ **The two may concern the same bill, and when they do, the flag must be resolvable into a refund — ⭐ **but that resolution is feature 450's shape and is NOT decided here.**

## Files to touch

⭐ **NONE. This slice touches no source file.** The two files this slice produces are:

| file | what it is |
|---|---|
| `features/625-ankit-gm-qr-restaurant-order-system-late-online-payments-are-flagged-refund-required-without-closing-the-session-or-creating-a-second-invoice-v1-late-arrival-flag-vocabulary.md` | the feature contract (v1 template) |
| `specs/ankit-gm-qr-restaurant-order-system-late-online-payments-are-flagged-refund-required-without-closing-the-session-or-creating-a-second-invoice-v1-late-arrival-flag-vocabulary-HANDOFF.md` | this slice contract |

⭐ **If you find yourself about to edit anything under `backend/`, `features/` (other than 625) or `specs/` (other than this file), you have misread the trigger policy. Stop.**

## Verification protocol

Reference: **`coding-agent/skills/le31-verification-protocol/SKILL.md`** in this repository, and the *Definition of Done* in `skills/le31-v1-feature-pattern/SKILL.md`.

⭐ **For a `defer` slice the verification protocol is a DOCUMENT check, not an execution check.** ⭐ **The agent must confirm, and state in its commit message:

1. ⭐ **The feature file exists at the stated path** and contains all ten required headings: Goal / Scope / Out of scope / Description / Data model / Implementation steps / Telegram interaction / Dependencies / Open questions / Why this matters.
2. ⭐ **This handoff exists at the stated path** and its *Trigger policy* says `defer` in those words — ⭐ **so that no future agent mistakes it for a ticket.**
3. ⭐ **The feature file states the gate verdict `defer` and names the failed check (check 1, raison d'être) before the decision.**
4. ⭐ **The feature file's *Data model* says "NO SCHEMA CHANGE" and the *Implementation steps* section says there are no implementation steps.**
5. ⭐ **No file under `backend/` was modified.** ⭐ **Run `git diff --stat` and show it is empty for `backend/`.**
6. ⭐ **The artifact's licence is recorded as NOASSERTION** in the feature file, in this handoff, and in the report — ⭐ **and no artifact code was copied.**
7. ⭐ **The commit message states that this is a vocabulary-only `defer` slice and that no code was written.**

⭐ **Do NOT attempt to exercise a waiter, cook or owner path.** ⭐ **There is no behaviour to exercise: nothing changed. ⭐ **The corpus's own rule — *"declaring done from a diff or passing tests alone"* — does not apply to a document, and the equivalent standard here is the seven checks above.**

⭐ **⚠️ WHAT WAS NOT EXERCISED, AND IT IS RECORDED RATHER THAN SMOOTHED OVER:**
- ⭐ **Postgres was NOT exercised.** ⭐ **`psycopg` is not importable in `/opt/data/le31-verify-venv-2026-12-10`, so every row in the probe is proved from the DDL rendering and SQLite dialect behaviour, not a live round trip.**
- ⭐ **The shipped backend has no payment route, no bill route and no order route** — ⭐ **so the defect this slice records is **LATENT, not corrupting**, and no end-to-end path exists to run.**
- ⭐ **The manifest for the raw fetches carries no `sha256` field**, so no hash reconciliation was possible and none is claimed — ⭐ **the byte reconciliation is total (324 records ↔ 324 files, 0 mismatches either way).**

## Rollback path

⭐ **Fully reversible, and trivially so.**

1. ⭐ **Disable path:** delete `features/625-…` and `specs/…-HANDOFF.md`. ⭐ **That is the entire rollback — there is no code, no schema change, no dependency, no configuration and no data.**
2. ⭐ **Rollback cost:** zero. ⭐ **No migration to reverse, no row to reconcile, no stored value to migrate.**
3. ⭐ **Retained data:** none.
4. ⭐ **What remains safe if removed:** ⭐ **everything. ⭐ **LE31's schema, its routes, its bot and its ledger are untouched by this slice.**
5. ⭐ **Reversibility verdict:** ⭐ **the slice is reversible by construction, because a `defer` slice is a document and documents do not change the system.**

## Mandatory LE31 skill list

⭐ **The external agent MUST load these before touching anything, and MUST mirror this contract back before proceeding.**

| skill | path | why it is mandatory |
|---|---|---|
| **`le31-conventions`** | `skills/le31-conventions/SKILL.md` | ⭐ **the seven-check feature gate, the hard invariants (§3.1 explicit transitions, §3.1 append-only `StockEntry`, §3.2 the fixed stack, §3.4 the AI constraint), and the truth invariant — *"never fabricate research results or execution output"* |
| **`le31-v1-feature-pattern`** | `skills/le31-v1-feature-pattern/SKILL.md` | ⭐ **the contract shape, the slicing rules, the *Definition of Done*, and the *Common Pitfalls* — ⭐ **including *"Accepting 'tests pass' without running the actual waiter/bot/UI path"* and *"Adding v2 convenience during v1 implementation"* |
| **`le31-feature-pipeline`** | `skills/le31-feature-pipeline/SKILL.md` | ⭐ **where the artefacts must land, and ⭐ **line 33's rule on the three existing projects — *"do **not** silently invent a project, and do **not** report a project attachment that did not happen"* |
| **`le31-handoff-spec`** | `skills/le31-handoff-spec/SKILL.md` | ⭐ **the trigger policy, the frozen-contract discipline (*"Do not silently change the slice, scope, or verification path"*), and the mandatory-inputs checklist — ⭐ **including *"a Linear task ID or equivalent durable identifier"* |
| **`le31-research`** | `skills/le31-research/SKILL.md` | ⭐ **the evidence discipline — ⭐ ***"Do not claim a blocked page was read"*, *"Hiding blocked sources or empty results"*, and *"Leaving the only copy in a subagent summary"* |
| **`le31-verification-protocol`** | `coding-agent/skills/le31-verification-protocol/SKILL.md` | ⭐ **the verification steps named above, and ⭐ **the rule that a verification result must be OBSERVED, not asserted |
| **`le31-coding-agent-brief`** | `skills/le31-coding-agent-brief/SKILL.md` | ⭐ **the paste-in prompt this handoff is designed to become — ⭐ **and the rule that the brief *"produces the paste-in prompt automatically from the slice contract; do not paste chat excerpts"* |
| **`development`** | `hermes/skills/software-development/development/SKILL.md` | ⭐ **the generic coding pipeline, ⭐ **for the day this slice's verdict changes from `defer` to `build`** |

⭐ **The corpus reads the agent must open before it writes a word:** ⭐ **features **450** (the refund's bound and the payment table), **514** (the payment's matching), **415** (the bill-close route), **443** (`closed_by`'s accountability), **391 / 420 / 457** (the money derivations), **584** (the exactly-once action claim), **118** (fuzzy duplicate invoices), **03 / 421 / 432 / 461 / 419** (the ledger), **400 / 412** (idempotency key, outbox), **403** (the unread role), **134** (the auditable memory plane).**

## Durable identifier

⭐ **Linear sub-issue: NOT CREATED — the Linear write endpoint returned HTTP 400 `invalid_request` (*"You've exceeded the free issue limit for this workspace"*), requestId `a6fe35b85c06d2e7`.** ⭐ **The response carried NO `data` field, so NO issue exists and NO project attachment occurred.**

⭐ **INTENDED** issue (per `le31-feature-pipeline/SKILL.md` line 33 — `le31 v1 — Core MVP` P-HMM-3, label `Feature`, state `Backlog`):

> **Title:** `Feature 625 — ankit-gm/Qr-restaurant-order-system: a payment that arrives after the session is flagged, not applied (defer, v1)`
> **Project:** `le31 v1 — Core MVP` (P-HMM-3) · **Label:** `Feature` · **State:** `Backlog` · **Parent:** `Research 2026-12-26 — daily`
> **Fallback payload:** `/opt/data/le31-daily-research-2026-12-26.linear-fallback.json`

⭐ **Read endpoints re-verified live on 2026-12-26:** ⭐ `list_projects` confirms exactly **3** projects and that **`le31 v2 owner-pains` / `le31 v2-AI` DO NOT EXIST**; ⭐ `list_issue_labels` confirms `Feature` = `972f1a1c-5e66-488c-923f-f6a4ea3ef2bb`; ⭐ `list_issue_statuses` confirms `Done` = `449bbe45-5f5b-40f6-9d6c-ec69ba432ffc` and `Backlog` = `163430e6-5241-44f2-b3b5-723919a091fe`; ⭐ `list_issues` shows the newest issue in the workspace is still **HMM-275** from 2026-09-18 — ⭐ **no issue was created today.**

⭐ **The equivalent durable identifier available today is the slug itself:** ⭐ `ankit-gm-qr-restaurant-order-system-late-online-payments-are-flagged-refund-required-without-closing-the-session-or-creating-a-second-invoice-v1-late-arrival-flag-vocabulary`, ⭐ **carried in `features/625-…` and in `/opt/data/INDEX.md`.**

## Sign-off gap

⭐ **This handoff is complete for a `defer` slice and carries no open blocker.** ⭐ **The agent must mirror the frozen contract back before it finishes, and the mirror is exactly this:**

> *A fact that arrives after the moment it describes has passed is flagged for a human; the thing it describes is left unchanged; and no second document is produced for it. The boundary against feature 450 is that a flag is not a refund row. The boundary against feature 514 is that matching is 514's and timing is this slice's. There is no code, no schema change and no surface, and the slice is reversible by deleting two documents.*

⭐ **Two items are OWNER decisions that this contract records rather than makes, and the agent must not decide either:**
1. ⭐ **Whether LE31 wants a payment record at all** (recorded default: the rule is written down; the payment is not built).
2. ⭐ **Who resolves the flag** (recorded default: not decided here) — ⭐ **because LE31's role vocabulary is a closed 3-value enum and feature 403 records that `app_user.role` has ZERO read sites, so no role is currently authorised to do anything.**

⭐ **If the owner later decides to build this, the slice must be re-gated** — ⭐ **the gate's own rule is that a material scope change re-runs the seven checks, and ⭐ **the pass that produced this contract explicitly did not pre-empt that decision.**
