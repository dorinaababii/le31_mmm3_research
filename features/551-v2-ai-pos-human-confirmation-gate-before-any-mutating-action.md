# Feature 551 — `v2-ai-pos-human-confirmation-gate-before-any-mutating-action`

> **Pick A of Daily Research 2026-11-30.** **Bucket: v2-AI.** **Verdict: `defer` — parking-lot vocabulary reference.**
>
> **Source artifact:** `cotlet-connect/eposnow-mcp` (+ three sibling repos, see the family note below) — licence **NOASSERTION** (not a real licence → §3.2 vocabulary-only, code not adoptable), ★0 / ⑂0, 140 KB, Python, created 2026-11-27T11:35:45Z and pushed 2026-11-28T14:45:09Z — **in-window by both fields**. Parent-verified direct repository GET: `/tmp/le31-daily-2026-11-30/repos/repo_11_cotlet-connect__eposnow-mcp.json`; README: `/tmp/le31-daily-2026-11-30/readme/readme_11_cotlet-connect__eposnow-mcp.md`; source URL: https://github.com/cotlet-connect/eposnow-mcp.
>
> **The family, not the single repo.** Four sibling repos were created on the same day, pushed on the same day, and expose an **identical 7-tool surface**:
>
> | Repo | Licence | Size | Created / Pushed | Tools |
> |---|---|---|---|---|
> | `cotlet-connect/eposnow-mcp` | NOASSERTION | 140 KB | 2026-11-27 / 2026-11-28 | `eposnow_{guide,status,open,read,click,type,close}` |
> | `cotlet-connect/spoton-mcp` | NOASSERTION | 144 KB | 2026-11-27 / 2026-11-28 | `spoton_{guide,status,open,read,click,type,close}` |
> | `cotlet-connect/olo-mcp` | NOASSERTION | 144 KB | 2026-11-27 / 2026-11-28 | `olo_{guide,status,open,read,click,type,close}` |
> | `cotlet-connect/clover-mcp` | NOASSERTION | 141 KB | 2026-11-27 / 2026-11-28 | `clover_{guide,status,open,read,click,type,close}` |
>
> **Why this pick:** the four repos establish a **cross-vendor pattern** rather than one vendor's idiosyncrasy. The mechanism is not "an AI agent that talks to a POS" — it is **a terminal-style session over a vendor system where every mutating action sits behind an explicit human confirmation, and the read path is stated to change nothing.** Verbatim from the Epos Now README line 32: *"Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands."* And line 115: *"Nothing is added until you say yes."* And line 123, for the read path: *"It only reads, so nothing changes in either system."*
>
> **Why it is net-new:** the parent ran a targeted dedup sweep across all **1,022 feature and spec files**: `cotlet` → **0**; `eposnow`/`epos-now` → **0**; `spoton` → **0**; `olo-mcp`/`clover-mcp` → **0**; the tool-name shape `_{guide,status,open,read,click,type,close}` → **0**; `nothing changes until you say yes` / `until you say yes` → **0**. The existing corpus contains **95 files mentioning MCP**, and every one of them is a *different* mechanism — feature 369 (`snapp-mcp`) is a **read-only market-data adapter**, feature 268 is a **static pipeline scanner**, feature 344 is an **auditable decision ledger**, feature 297 is an **MCP-tools business engine**, feature 306 is a **hold-then-confirm saga**. **The novelty is specifically the human-confirmation gate in front of a mutating action, applied identically across four vendors** — that gate is not on file anywhere.
>
> **Boundary with feature 369 (`sepehr071/snapp-mcp` read-only vendor price adapter):** 369 records a **read-only** adapter — it cannot corrupt operational state even if the vendor changes the API, because it degrades to "no data", not "wrong orders". **This pick is the other half**: a surface that *does* mutate, and therefore *must* have a gate. 369's read-only property is not sufficient for this shape, and this shape is not sufficient for 369's. **They are complementary, and a future implementation of this pick must not borrow 369's "read-only therefore safe" argument** — a gated mutator is a different safety argument.
>
> **Boundary with feature 306 (`resortflow` hold-then-confirm saga):** 306 records a saga that **holds** a state transition for a supervisor to confirm. That is a *workflow* hold inside a running process. **This pick's gate is a human saying yes before the action is taken** — the confirmation precedes the action rather than parking the action mid-flight. The distinction matters: 306's hold has a timeout and an owner; this pick's gate has neither, by design, because the human is the owner.
>
> **Bucket justification:** v2-AI. This is operator/owner tooling with a model in the loop, not a customer-facing surface and not v1 waiter/cook work. Per `le31-feature-pipeline/SKILL.md` line 33, **`le31 v2-AI` does not exist in this workspace**, so the matching Linear sub-issue is attached to `le31 Research` (P-HMM-1) — no project was invented.
>
> **Project constraint:** the workspace contains only `le31 v1 — Core MVP` (P-HMM-3), `le31 Workflow` (P-HMM-2), and `le31 Research` (P-HMM-1).

## Goal

Record the source family's **human-confirmation gate** as the reference design for any future LE31 owner-facing assistant, so that if LE31 ever lets a model act on the owner's books, the gate is written down **before** the surface is built rather than after the first incident.

Three things this contract makes true:

1. **A mutating action is preceded by an explicit human confirmation.** The gate is not advisory, not a log line, not a confidence threshold. The owner says yes; only then does the action happen.
2. **The read path is explicitly inert.** A read-only action is stated to change nothing in either system — and that statement is a *contract*, not an inference from the absence of a write call.
3. **Money moves only on the owner's word.** The gate's purpose is that payments, bookings and stock changes stay in the owner's hands, not the model's.

**The single sentence this feature exists to make true:** *a model that can change money must ask first, and a model that only reads must be provably incapable of changing anything.*

No assistant, no MCP server, no tool, no model call, and no endpoint are built by this feature.

## Scope

**In scope (defer artifact):**

- The verbatim source evidence and the three-point mechanism summary above.
- The **four-vendor consistency** result — the gate shape is applied identically to Epos Now, SpotOn, Olo and Clover, which is what makes it a pattern rather than an anecdote.
- The explicit **boundary with feature 369** (read-only adapter) and with **feature 306** (hold-then-confirm saga), stated in both directions.
- The dedup result establishing the mechanism is net-new to the corpus.
- The requirement that the gate be **one confirmation per mutating action**, and that the read path be **provably inert**.
- A future-project attachment decision: `le31 Research`, because no v2-AI project exists and this pick is not v1 work today.

## Out of scope

- No assistant, no MCP server, no tool surface, no model integration, no endpoint, no Telegram command.
- No vendor integration of any kind. The source's job list (*"reorder low stock and add products"*, *"set the lunch prices for Monday to Friday"*) is **not** carried over: those are vendor write paths, and adopting them would be the failure mode this contract exists to prevent.
- No import of the source's hosted service (`cotlet.dev`), its cloud-browser substrate, or its code. NOASSERTION licence and a hosted dependency on a third party's browser automation — both out.
- No change to LE31's §3.4 invariant, §State invariant, or the append-only `StockEntry` ledger.
- No claim that this pattern is *good* for LE31. It is recorded as a **market-proven shape**, and the gate's own cost (an owner must be present for every write) is recorded too.
- No adoption of the source's Cloud Browser sign-in model or its `COTLET_API_KEY` credential shape.

## Description

### The mechanism, as read on 2026-11-30

The four READMEs state the gate as a **product promise**, not as a safety note. Verbatim, Epos Now README line 32:

> *Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.*

And the two halves of the behaviour, stated separately:

> *Nothing is added until you say yes.* — `eposnow-mcp` line 115 (the write path)

> *It only reads, so nothing changes in either system.* — `eposnow-mcp` line 123 (the read path)

The tool surface is where the shape lives. Verbatim, `eposnow-mcp` line 84:

> `Tools: eposnow_guide, eposnow_status, eposnow_open, eposnow_read, eposnow_click, eposnow_type, eposnow_close.`

**Read that list carefully.** There is no `eposnow_write`, no `eposnow_order`, no `eposnow_book`. The mutating verbs are `click` and `type` — **the same verbs a human uses in a browser.** The model drives the vendor's own signed-in Back Office UI through a browser session; it does not call a write API. That is why the gate is *load-bearing* rather than cosmetic: with a direct write API, "asks you before it changes anything" would be a claim about a parameter. With a browser session, **every** mutation is a click the model has not been authorised to make.

And the corpus-wide count of that promise: the phrase *"until you say yes"* / *"before it sends, books, replies or changes anything"* appears **15 times across the four READMEs** (4 + 1 + 5 + 5). It is not one line of copy; it is the frame every job in the table is described under.

### Why the read path is stated separately

The read/write split is not incidental — it is what makes the whole thing auditable. *"It only reads, so nothing changes in either system"* is a **claim the reader can check**, because the surface it describes contains no mutating verb beyond `click`/`type`, and clicking a *report* changes nothing.

**This is the transferable design constraint, and it is stricter than it first appears:** LE31's own §3.4 says *"no customer-facing AI"*, and its §State invariant says *"operational transitions are explicit user actions"*. The source family's shape is **an independent, external confirmation of that same rule** — arrived at by a vendor integration shop, not by a charter. The value of recording it is not the code; it is that **the market has converged on the rule LE31 already holds**, which is corroboration, not novelty.

### What the source does not specify, and this contract therefore does not guess

- **Where the confirmation is captured.** The READMEs say "you say yes" but do not say whether that is a chat reply, a UI button, or a separate channel. This matters: a confirmation that can be produced by the same model that asked the question is not a gate.
- **What the gate covers.** "Sends, books, replies or changes anything" is a *summary*, not an enumeration. Whether a *read* that triggers a vendor side-effect (a report that refreshes a cached total) is inside or outside the gate is unspecified.
- **Whether the gate is per-action or per-session.** "Nothing is added until you say yes" reads per-action. Nothing states a session-scoped approval.
- **What happens on a rejected or expired confirmation.** There is no described state for a declined write, and no described timeout.

### A caution this contract records deliberately

**This is not a template to copy into LE31.** It is a pattern whose substrate — a hosted cloud-browser driving a *vendor's* signed-in Back Office — is not something LE31 has, and adopting it would mean taking a dependency on a third party's browser automation to operate the owner's own restaurant system. The gate is worth recording; the substrate is not.

**The write path is the thing to be careful about.** The source family's job list includes *"reorder low stock and add products"* and *"set the lunch prices for Monday to Friday"*. **A LE31 analogue that wrote stock or prices behind a gate would still be a model changing operational state**, and would still need §3.4 review, §State review, and — for price — the server-authoritative-money rule that feature 427 and feature 420 exist to protect. The gate does not make a write safe; it makes a write **attributable and reversible**. Those are different properties and the second is not a substitute for the first.

## Data model

**None is created by this feature.** The following is a *reference shape* recorded for a future implementation, and it is deliberately not a schema:

```
ConfirmationGate
  action_ref        which proposed action this gate guards
  requested_at      when the action was proposed
  requested_by      who proposed it (a model, in this pattern)
  decided_at        when the human answered — absent if still pending
  decided_by        who answered
  decision         one of: approved, rejected, expired
  effect           what actually happened as a result — recorded only if approved

ReadOnlyAction
  action_ref        which read was performed
  effect            MUST be empty — the read path's provable inertness
```

**The three rules, stated once each, as the contract's load-bearing sentences:**

1. *A mutating action is **not executed** until a human decision is recorded against it. An action with no decision is not pending-and-delayed; it has **not happened**.*
2. *The read path has **no** mutating verb, and a read's recorded effect is **empty** — inertness is a property of the surface, not of the caller's restraint.*
3. *The decision and its effect are **recorded together**, so that a write without a recorded decision is detectable rather than merely discouraged.*

**The reference shape is deliberately incomplete**, and the gaps are named rather than guessed: **where the confirmation is captured** is unspecified (and is the single most load-bearing gap — a gate the model itself can satisfy is not a gate); **whether the gate is per-action or per-session** is unspecified; **the rejected/expired state** is unspecified; and **what counts as a mutating action** is unspecified beyond the source's own summary phrase. An implementer must decide all four and record the decisions.

## Implementation

**No implementation is authorised by this feature.** It is a `defer` reference.

If a future feature is separately approved, the plausible touch points would be:

- `backend/app/models.py` — future `ConfirmationGate` table, if the gate is persisted;
- `backend/app/services/assistant.py` — future action-proposal and decision-recording service;
- `backend/app/routers/assistant.py` — future propose/decide endpoints;
- `backend/app/services/audit.py` — the future write path where an approved action and its effect are recorded together;
- tests — a proposed action has **no effect** until a decision is recorded; a read records **no** effect; a rejected action leaves no trace of a write; every write in the audit log has a matching decision.

**Ordering constraint.** A future implementation must land the **gate** before the **assistant**. An assistant that can write before a gate exists is the failure this contract names; adding the gate afterwards means retrofitting it onto a surface that already changes money.

## Telegram interaction

**None.** The cook Telegram bot is not a consumer of this gate in this disposition, and no bot command is added. A future owner-facing assistant would need its own actor model (feature 403) and its own chat-id allowlist decision.

**Note recorded explicitly:** the Telegram surface is where a customer-facing assistant would be *most* dangerous and is therefore the surface where §3.4 bites hardest. The source family's gate is aimed at an **owner in a signed-in Back Office**, not at a diner in a group chat. **A confirmation asked of a diner is not a gate** — a diner can be socially pressured into saying yes, and the model can phrase the question to encourage it.

## Dependencies

**Existing LE31 features this pick depends on or is adjacent to:**

- **Feature 369** (`sepehr071-snapp-mcp-readonly-vendor-price-adapter`) — **the complementary half.** 369 is read-only by construction; this pick is the gated mutator. **A future implementation of this pick must not borrow 369's "read-only therefore safe" argument.** Adjacent, not owned.
- **Feature 306** (`resortflow` hold-then-confirm saga) — a *workflow* hold that parks an action mid-flight with a timeout and an owner; this pick's gate precedes the action entirely. Adjacent, not owned.
- **Feature 403** (`role-carrying-bot-chat-table`) — the actor model a future owner-facing assistant would need. Prerequisite.
- **Feature 427** (`jackiehe12345` count-vs-record) and **feature 420** (tendered-vs-received tip semantics) — the money-side rules a gated write must not bypass. **Adjacent, and load-bearing if a write ever touches money.**
- **Feature 470** (`ledger-delete-guard`) — a gated write must not become a way around the append-only guard. Adjacent.
- **Feature 344** (`devaccuracy/ledgerforge` approvals-for-AI-agents) — the nearest existing "approval for an AI agent" concept in the corpus. **Adjacent — and the reason this pick's novelty is narrow: 344 already records server-enforced spending limits and approvals. The delta this pick adds is specifically *the confirmation precedes the action and the read path is provably inert*.**

**External dependency:** none. The source artifacts are NOASSERTION-licensed references, not code dependencies; nothing is imported and no hosted service is adopted.

## Open questions

1. **Where is the confirmation captured, and who can produce it?** If the answer is "the same model, in the same conversation", the gate is not a gate. **This is the question that decides whether the pattern transfers at all.**
2. **Is a per-action gate affordable for a single restaurant?** One restaurant, one owner. A gate before every write might be correct *and* unusable — the owner may need a session-scoped approval for routine work. **The cost of the gate is a real cost and is recorded rather than assumed away.**
3. **Does §3.4 permit an owner-facing assistant at all?** LE31's charter forbids *customer-facing* AI and permits AI assisting owner/staff with observable evidence and a non-AI fallback. **The source family's shape fits that letter — but the charter's "non-AI fallback" requirement has no answer here: what is the non-AI way to run a stock reorder from the owner's phone?** That question is unanswered and blocks any promotion.
4. **Does the read path really stay inert?** "It only reads" is the source's claim. If a read triggers a vendor side-effect, the split is wrong. **Unverified — it was not tested, because the substrate is a hosted service this pass did not attempt.**
5. **Is this pattern's value in the gate, or in the substrate?** If a future LE31 assistant talks to *LE31's own API* rather than a vendor's browser, the browser-session shape is irrelevant and only the gate transfers. **If that is the answer, this feature reduces to "one confirmation per mutating action", which is a §State restatement rather than a new design.**
6. **Is four sibling repos in three days a market signal or a shop's product line?** The family was published by one author in one sitting. **The cross-vendor consistency is real; the market-wide adoption claim is not evidenced by four repos from one author.** Recorded plainly.

## Why this matters

LE31's charter already forbids customer-facing AI and already requires operational transitions to be explicit user actions. **This pick is not evidence that LE31 needs something new — it is external corroboration of two rules LE31 already holds, arriving from a completely different direction** (a vendor integration shop building four restaurant-POS connectors in three days) and arriving **in the same week**.

That is worth writing down for one specific reason: **the corroboration is about the failure mode, not the feature.** The four READMEs do not say "our users like it" — they say *"Payments stay in your hands"*, fifteen times. The market's designers, building for restaurant owners with money to lose, converged on **human confirmation before mutation** as the thing that makes an AI-connected POS acceptable. LE31 arrived at the same rule from a charter about operational safety.

**The practical consequence is a constraint, not a feature.** If LE31 ever scopes an owner-facing assistant, this contract says the confirmation must **precede** the action and the read path must be **provably** inert — and it says plainly that a confirmation the model can produce is not a gate. Those two sentences are cheap to write down now and expensive to reconstruct after an incident.

**And the honest counter-argument is recorded in the open questions rather than hidden:** LE31 may never build an owner-facing assistant at all, in which case this contract is a document about someone else's product. **A legitimate outcome of this feature is that it is deleted at review.** That is a better use of the pass than a contract that pretends the shape is needed.
