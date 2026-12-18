# eyuBirhanu-restaurant-purchasing-agent-mit-python-fastapi-nextjs-gemini-claim-before-send-single-use-approval-stale-order-rejection-v1-exactly-once-action-claim-vocabulary — HANDOFF

> **Slice for the coding agent.** Read this *and*
> `features/584-eyuBirhanu-restaurant-purchasing-agent-mit-python-fastapi-nextjs-gemini-claim-before-send-single-use-approval-stale-order-rejection-v1-exactly-once-action-claim-vocabulary.md`
> before touching any code.

## Frozen identifiers (do not rename)

- Feature ID: `584`
- Slug: `eyuBirhanu-restaurant-purchasing-agent-mit-python-fastapi-nextjs-gemini-claim-before-send-single-use-approval-stale-order-rejection-v1-exactly-once-action-claim-vocabulary`
- Contract file: `features/584-eyuBirhanu-restaurant-purchasing-agent-mit-python-fastapi-nextjs-gemini-claim-before-send-single-use-approval-stale-order-rejection-v1-exactly-once-action-claim-vocabulary.md`
- Bucket: **v1** (cross-section reference)
- Linear parent: **NOT CREATED** — see *Linear status* below.
- Linear sub-issue: **NOT CREATED** — see *Linear status* below. **Label `Feature`; intended project `le31 v1 — Core MVP` (P-HMM-3); routed to `le31 Research` (P-HMM-1) in the fallback payload only, because the write endpoint is down.**

## ⭐ READ THIS BEFORE ORDERING ANY OTHER WORK

**This is a `defer` artifact. There is nothing to implement. The deliverable is the contract file itself.**

**Claim before you act. An approval is consumed by the act it approved. An approval is bound to the state it was granted against.**

The artifact states all three in one sentence (README line 54, verbatim):

> *"**Nothing happens twice**: each email is claimed in the database before it's sent; unique keys on runs, sales and invoices; approvals are used once; an order that changed after you looked at it can't be approved by mistake."*

⭐ **The corpus owns three quarters of this and nobody owns the fourth.** The parent's sweep over all **1,000** corpus files finds:
- `idempoten\w*.{0,30}(unique|key)|unique.{0,25}idempoten` → **47 files**
- `exactly[- ]once` → **28 files**
- `owner approv|manager approv|human approval gate|approval gate` → **23 files**
- ⭐ `consum\w*.{0,25}approval|approval.{0,25}(consumed|spent|one-shot|single-use|burn)` → **0 files**

⭐ **So the *consumable* approval and the *state-bound* approval are owned by nobody.**

## LE31 feature-gate verdict (recorded)

Run per `skills/le31-conventions/SKILL.md` — all seven checks answered in the contract file.

**Decision: `defer`.** Bucket: **v1** (cross-section reference).

**Evidence precondition: OBSERVED** for the mechanism (read verbatim from the in-window README on disk at `/tmp/le31-daily-2026-12-18/gh/readme-eyuBirhanu__restaurant-purchasing-agent.md`, re-read by the parent), **and INFERRED for demand** — ⭐ **no LE31 operator has asked for any of this, and LE31 has no purchasing surface, no agent and no approval record.**

**Confidence: high** for the mechanism; **low** for the demand.

⭐ **The failed check is stated before the decision, per the gate: check 1 (raison d'être) fails as a build**, because *"When LE31 eventually needs a durable approval, the owner wants to not approve the wrong thing…"* describes a surface that **does not exist**. Per the gate's own rule — *"An assumed pain becomes a small experiment, not a full feature"* — **this is a `defer`.**

## Mandatory LE31 skill list (load these first)

1. `skills/le31-conventions/SKILL.md` — the seven-check gate, the naming conventions and the table conventions.
2. `skills/le31-backend/SKILL.md` — the backend layout, the SQLModel conventions and the write-path rules.
3. `skills/le31-data/SKILL.md` — the data-model conventions and the table conventions.
4. `skills/le31-handoff-spec/SKILL.md` — this document's shape, for reference.
5. `skills/le31-v1-feature-pattern/SKILL.md` — the v1 feature pattern this contract follows.
6. `skills/le31-coding-agent-brief/SKILL.md` — **produces the paste-in prompt automatically from this contract. Do not paste chat excerpts into a prompt.**

⭐ **Read `features/493-bill-close-write-has-no-idempotency-key.md` and `features/494-machine-readable-write-api-for-non-form-clients.md` before writing anything about idempotency** — they own the nearest LE31 surface. ⭐ **Read `features/299-A220man-human-approval-console-ryan-vo-…md`** — it owns the *v2-AI* approval-receipt primitive, and this artifact is the *v1* cross-section beside it. ⭐ **Read `features/412-sasambatra-orderflow-…md`** — the corpus's existing idiom for *claim before you act*.

## Files the slice touches

**NONE.** This artifact is documentation only.

- ⭐ **No file in `backend/` is touched.** No model, no router, no bot, no test.
- ⭐ **No file in `index.html` is touched.**
- ⭐ **No charter sentence is added.** ⭐ **The charter records *rules that exist*; this artifact records a vocabulary for a surface that does not exist, and adding it now would state a rule LE31 does not keep.**
- The only file this slice produces is **the contract file itself** (`features/584-…md`) and **this HANDOFF**.

## Endpoints and contracts added

**None.** This slice adds **no route**, **no request shape** and **no response shape**.

## Telegram interaction

**None.** No Telegram surface is added or changed. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched, and this artifact must not be read as a proposal to change its `awaiting_confirm` state.** ⭐ **That state is a *conversation step*; the rules in this artifact are about *authorisations that outlive a conversation step*.**

## Verification protocol (end-to-end acceptance path)

⭐ **There is no behavioural verification, because there is no behaviour.** The acceptance path for a `defer` artifact is a read:

1. **The contract file exists** at `features/584-…md` and contains the ten sections: Goal / Scope / Out of scope / Description / Data model / Implementation steps / Telegram interaction / Dependencies / Open questions / Why this matters. ⭐ **The implementation steps section must say, in terms, that there is nothing to implement.**
2. **The quote is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-18/gh/readme-eyuBirhanu__restaurant-purchasing-agent.md` line 54 and confirm the quote in the contract matches it character for character.**
3. **The metadata is verbatim.** ⭐ **Re-read `/tmp/le31-daily-2026-12-18/gh/repo-eyuBirhanu__restaurant-purchasing-agent.json` and confirm `license.spdx_id`, `created_at`, `pushed_at`, `stargazers_count`, `forks_count`, `size` and `topics` in the contract match the file.**
4. **The uniqueness claim holds.** ⭐ **Re-run the sweep over `features/` + `specs/` for `consum\w*.{0,25}approval|approval.{0,25}(consumed|spent|one-shot|single-use|burn)` and confirm it returns **0 files** — and re-run it for `idempoten\w*.{0,30}(unique|key)` and confirm it returns a **large** number, so the "three quarters owned, fourth not" statement is honest in both directions.**
5. **The first-party gap holds.** ⭐ **Re-run `grep -rniE "idempot|approv|confirm" backend/` and confirm the only hit is `backend/app/bot/cook_bot.py`, and that every hit in it is the OCR confirmation FSM.** ⭐ **Re-run `grep -rn "class " backend/app/models.py` and confirm ten model classes and no approval table.**

⭐ **A `defer` artifact has no negative control**, because it changes nothing that could regress. ⭐ **Do not add a test.** ⭐ **A test that asserts "this artifact changes nothing" is noise.**

## Rollback / feature-removal path

- **Delete the contract file and this HANDOFF.**
- ⭐ **Nothing else changes, so the rollback is free.** ⭐ **No column is added, renamed or retyped; no route is added; no data is written; no dependency is added.**
- ⭐ **The retained value is the corpus entry itself** — the three rules survive in the corpus even if the artefact is removed, which is the point of a parking-lot slice.

## What remains safe if removed

- **Every other feature, every schema rule and every route** is unaffected.
- ⭐ **The corpus keeps features 493, 494, 299, 289, 412 and 557, all of which are unaffected and none of which this artifact duplicates.**
- ⭐ **The only thing lost is the written record of the *consumable* approval and the *state-bound* approval.** Nothing else changes.

## Linear status

⭐ **The Linear write endpoint is blocked** — the workspace plan limit (`activeIssueCount`): *"You've exceeded the free issue limit for this workspace."* ⭐ **The research issue and this sub-issue were therefore **NOT CREATED**; the full payload is in `/opt/data/le31-daily-research-2026-12-18.linear-fallback.json`. ⭐ **The intended sub-issue: project `le31 v1 — Core MVP` (P-HMM-3), label `Feature`, state `Backlog`, title `Feature 584 — eyuBirhanu/restaurant-purchasing-agent claim-before-send + single-use approval (defer, v1 cross-section)`.**

## Adjacent work (recorded, NOT picked)

- **The bill-close idempotency key.** Feature **493**. ⭐ **The nearest LE31 surface; owned; not re-picked.**
- **The machine-readable write API.** Feature **494**. **Owned; not re-picked.**
- **The v2-AI approval-receipt primitive.** Features **299**, **300**, **301**, **351**, **289**, **287**, **288**. ⭐ **All `defer`; adjacent, not competing; not re-picked.**
- **The transactional outbox.** Feature **412**. ⭐ **The corpus's existing idiom for *claim before you act*; not re-picked.**
- **A settled transaction needs the owner's PIN.** Feature **557**. ⭐ **The first-party analogue to the *consumable* rule; not re-picked.**
- **The invoice three-way match + overcharge.** Features **359** and **449**. ⭐ **The artifact's line 9 is not re-picked because both halves are owned separately.**
- **Guarded state transitions.** Feature **394**. **The corpus's refusal authority; not re-picked.**
