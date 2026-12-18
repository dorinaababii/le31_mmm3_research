# Feature 586 — `maussoft-pos4win-mit-go-windows-local-print-agent-first-use-origin-pairing-peripheral-least-privilege-per-site-quota-job-audit-v1-device-pairing-and-job-audit-vocabulary` (defer)

> **Slug:** `maussoft-pos4win-mit-go-windows-local-print-agent-first-use-origin-pairing-peripheral-least-privilege-per-site-quota-job-audit-v1-device-pairing-and-job-audit-vocabulary`  ·  **HANDOFF:** `specs/maussoft-pos4win-mit-go-windows-local-print-agent-first-use-origin-pairing-peripheral-least-privilege-per-site-quota-job-audit-v1-device-pairing-and-job-audit-vocabulary-HANDOFF.md`
>
> **Pick C of Daily Research 2026-12-18 (the daily research cron's 7-day pass).** **EXTERNAL cross-section reference**, read from an in-window README. **Vocabulary only — no code.**
>
> **Source:** https://github.com/maussoft/pos4win — **MIT** ✓ §3.2 STRICTLY-COMPATIBLE, **★0 / ⑂0**, **Go** (off-LE31-stack for v1, but the *authorization model* is stack-neutral), **112 KB**, `archived=false`, `fork=false`.
>
> **Window:** `created_at` **2026-12-16T12:15:58Z** AND `pushed_at` **2026-12-17T23:56:39Z** — ⭐ **IN-WINDOW BY BOTH FIELDS** (a 1-day-old repo, pushed yesterday). Description (verbatim, GitHub API direct-GET 2026-12-18): *"Lets web applications print receipts, open the cash drawer and use serial ports on Windows POS terminals, written in Go"*. Topics (verbatim, 12): `cash-drawer`, `escpos`, `golang`, `golang-windows-gui`, `point-of-sale`, `pos`, `printing`, `receipt-printer`, `serial-port`, `system-tray`, `websocket`, `windigo`.
>
> ⭐ **THE NEW MECHANISM:** the corpus owns the *ESC/POS byte protocol* (feature **348**, a `defer`) and it owns the *CORS origin policy for the waiter API* (feature **469**, a first-party `build`). ⭐ **It owns neither the *device pairing* nor the *per-job audit*.** The parent's sweep over all **1,000** corpus files returns **0 hits** for `origin.{0,25}(allow|pair|authori)|allow[- ]list.{0,20}origin` **outside** feature 469's own CORS scope, **0 hits** for `port belongs|owns the (port|device)|connection that opened`, **0 hits** for `per[- ](tenant|site).{0,25}quota|quota.{0,25}per[- ](tenant|site)`, **0 hits** for `with its (site|printer|size|result)|size and result`, and **0 hits** for `binds? to (127|localhost)|listens on.{0,20}(127|::1)`.
>
> **Evidence, verbatim from the README (lines 97–106):**
>
> > **"Pairing on first use.** The first site that connects is paired and stored; other sites are then refused with a message that says how to change it."
> >
> > **"Least privilege.** A serial port belongs to the connection that opened it. pos4win makes no network connections for pages and reads no files."
> >
> > **"Limits.** At most 120 print jobs per minute per site and 64 MB per message."
> >
> > **"Audit.** Every job is logged with its site, printer, size and result."
>
> **Bucket: v1** (architecture vocabulary). **Verdict: `defer`** — parking-lot. **Evidence class: OBSERVED** (the mechanism is read verbatim from the in-window README; the LE31-side absence is proved by the parent's sweep). **Confidence: high** for the mechanism; **low** for the demand (LE31 has no printing surface and no local device agent today).

## Goal

Retain the **`first-use origin pairing` + `peripheral least privilege` + `per-site quota` + `per-job audit`** quadruple-primitive as a persistent cross-section reference for LE31's *device-edge* topology, and record the distinction the corpus has never made:

⭐ **LE31's corpus has exactly one origin-policy rule, and it is about *browsers talking to a server*. This artifact's rule is about *a server talking to a device*.** The two are mirror images, they fail in opposite ways, and **the corpus owns only one of them.**

The four rules, as the artifact states them:

1. **Pairing on first use.** ⭐ **The first client that connects is recorded and trusted; every other client is refused, with a message that says how to change it.**
2. **The device belongs to the connection.** ⭐ **A serial port belongs to the connection that opened it — not to the process, not to the user, not to the world.**
3. **Bounded per-site limits.** ⭐ **At most 120 print jobs per minute per site, and 64 MB per message.**
4. **Every job is audited.** ⭐ **Logged with its site, its printer, its size and its result.**

⭐ **No v1 code ships today.** The artifact is a document.

## Scope

**In scope (defer artifact):**

- A written record of the **first-use pairing** rule — ⭐ **"trust is established by the first successful connection and is then explicit; a refusal names the way out."**
- A written record of the **connection-owns-the-device** rule — ⭐ **"the privilege a client holds is scoped to the connection that established it, and to nothing else."**
- A written record of the **per-site bounded limit** rule — ⭐ **two dimensions, and both are named: a rate (jobs per minute per site) and a size (bytes per message)."**
- A written record of the **per-job audit** rule — ⭐ **"site, printer, size, result" — four fields, and the *result* is one of them.**
- A written record of the **loopback-only binding** (line 91: *"pos4win listens on 127.0.0.1 and ::1 only"*) as the precondition that makes the pairing rule cheap.
- A **first-party gap record**: LE31's own position on device edges today (see *Description*).

**Out of scope (defer artifact):**

- **Any change to `backend/app/models.py`, `backend/app/routers/`, `backend/app/bot/cook_bot.py` or `index.html`.**
- ⭐ **The ESC/POS byte protocol.** Feature **348** owns it (a `defer`), and features **362**, **353**, **355**, **400** reference it. ⭐ **This artifact owns the *authorization model around a device*, not the bytes.**
- ⭐ **The waiter's CORS origin policy.** Feature **469** owns it — ⭐ **a first-party `build` about *browser origins against the server*. This artifact is about *device connections against a server*, and the two must not be merged.** ⭐ **Recorded here, not re-picked.**
- **The printer-in-the-kitchen topology** (a local agent reached over HTTP, no inbound port). ⭐ **That is feature **562**'s family — the QR-menu/kitchen-screen artifact — and it was filed on 2026-10-12 and is a `defer`; ⭐ **and it is *not* re-picked here.** ⭐ **What this artifact adds and 562 does not have is the *authorization* half: who is allowed to talk to the device at all, and what happens when they are not.**
- **Any hardware, any printer, any serial port, any Windows.** ⭐ **LE31 v1 has no printing surface** — the parent's grep for `escpos|printer|print` across `backend/app/` returns **zero hits**.
- **Any local agent on the till.** ⭐ **Charter §3.2 commits LE31 to a *single, online, server-authoritative* VPS; a second machine on the premises is a genuine tension with that commitment** — ⭐ **and this artifact does not resolve it. It records the *authorization* vocabulary that such an edge would need, and leaves the topology decision to the owner.**
- **Alembic, a migration framework, or a new dependency.** Per charter §3.2, v1 uses `init_db()`.

## Description

### The mechanism, as observed on 2026-12-18

Read verbatim from `gh/readme-maussoft__pos4win.md` (the parent re-read the file from disk):

- **The precondition — loopback only (line 91):** *"pos4win listens on `127.0.0.1` and `::1` only"* — ⭐ **and line 91 continues with the DNS-rebinding defence (a `Host` allow-list), so the agent is not reachable from the network at all.** ⭐ **The pairing rule is what happens when that is relaxed.**
- **Pairing on first use (lines 97–100):** *"The first site that connects is paired and stored; other sites are then refused with a message that says how to change it. "Reset pairing" in the menu pairs the next site instead. `maxPinnedOrigins` in the settings allows more sites, or 0 turns pairing…"* — ⭐ **three properties in one rule: the trust is established by the first connection, it is *stored* (not merely remembered), and the refusal *names the way out* rather than just denying.**
- **Least privilege (line 101):** *"A serial port belongs to the connection that opened it. pos4win makes no network connections for pages and reads no files."* — ⭐ **the privilege is scoped to the *connection*, and the artifact also states the negative space: it makes no outbound network connections for pages and reads no files.**
- **Bounded limits (line 103):** *"At most 120 print jobs per minute per site and 64 MB per message."* — ⭐ **a rate *and* a size, both per site.**
- **Audit (line 106):** *"Every job is logged with its site, printer, size and result."* — ⭐ **four fields; the *result* is one of them, so a failed job is as visible as a successful one.**
- ⭐ **And the raw-peripheral path (lines 20–21):** *"Raw printing on a separate method: bytes go to the printer unchanged, for printer commands (ESC/POS, ZPL) and opening the cash drawer."* — ⭐ **the artifact separates the *raw byte* path from the *structured job* path, so the audit applies to jobs and the raw path is a separate, explicitly-narrow surface.**

### LE31's own position today, read directly from the shipped code

- ⭐ **LE31 has no device edge and no printing surface at all.** The parent's grep for `escpos|printer|print` across `backend/app/` returns **zero hits**. There is no print path, no ticket, no printer, no device agent.
- ⭐ **LE31's only origin-policy rule is the mirror image of this artifact's.** Feature **469** — *"the waiter API answers any origin with a wildcard CORS"* — is a **first-party `build`** and reads, verbatim, that *"the CORS middleware allows every origin and every method and the charter names no origin policy"*. ⭐ **That is the *browser → server* direction, and it is an *open* origin. This artifact is the *server → device* direction, and it is a *closed* origin set.**
- ⭐ **And LE31's schema has no table for a *site*, a *device* or a *job*.** `backend/app/models.py`, lines 27–191: `Table` (a **restaurant table**, not a site), `AppUser`, `MenuItem`, `Batch`, `StockEntry`, `Visit`, `OrderItem`, `Bill`, `DerivedTip`, `Shift`. ⭐ **The word "table" means something entirely different in LE31 — a dining table — so the corpus's vocabulary for a *site* is empty.**
- ⭐ **The corpus's *audit* vocabulary is entirely about the server's own ledger.** The parent's sweep finds **0** corpus files matching `with its (site|printer|size|result)|size and result` — ⭐ **no corpus rule says an *action* must be logged with its *outcome*.** The corpus's audit rules (features 181, 289, 300, 301, 564) are about *records*, not about *operations*.

## Data model

**None. This artifact adds no table, no column, no index and no constraint.** The defer artifact is documentation only.

⭐ **The rules are recorded here so that a future surface can be built against them without re-deriving them:**

| rule | the mechanism, in the artifact's words | the LE31-side statement, if it is ever built |
|---|---|---|
| the precondition | *"pos4win listens on `127.0.0.1` and `::1` only"* | *"A device agent binds to loopback only and allow-lists the `Host` header, so it is unreachable from the network."* |
| pairing on first use | *"The first site that connects is paired and stored; other sites are then refused with a message that says how to change it."* | *"Trust is established by the first successful connection, is stored, and a refusal names the way out."* |
| the device belongs to the connection | *"A serial port belongs to the connection that opened it."* | *"The privilege a client holds is scoped to the connection that established it, and to nothing else."* |
| bounded limits | *"At most 120 print jobs per minute per site and 64 MB per message."* | *"Every device-facing action is bounded in both rate and size, per site."* |
| audit | *"Every job is logged with its site, printer, size and result."* | *"Every device action is logged with what it acted on, how big it was, and how it ended — failures included."* |

⭐ **The *result* field is the one worth carrying into LE31's vocabulary.** The corpus's audit rules are about *records*; this one is about *operations*, and it says the **outcome** is part of the record. ⭐ **That is the same discipline the corpus applies to the stock ledger (a `StockEntry` records a `reason` and a `by_user_id`) — but applied to an *operation that leaves the database*, where LE31 has no ledger at all.**

## Implementation steps

**There are no implementation steps. This is a `defer` artifact.** ⭐ **A coding agent handed this contract must NOT implement it.** The deliverable is the file you are reading.

1. ⭐ **Do not write code.** Do not add a table, a column, a route, a middleware or a test.
2. ⭐ **Do not build a local print agent.** ⭐ **Charter §3.2 commits LE31 to a single, online, server-authoritative VPS; a second machine on the premises is an owner decision, not a research finding.**
3. **Read** `features/469-le31-the-waiter-api-answers-any-origin-with-a-wildcard-cors-…md` — ⭐ **the corpus's one origin-policy rule and the nearest neighbour; read it so a future pass does not conflate a *browser origin* with a *device connection*.**
4. **Read** `features/348-ninondev-stove-mit-kitchen-ticket-printing-…md` — ⭐ **the corpus's ESC/POS vocabulary; this artifact must not restate the bytes.**
5. **Read** `features/562-yousefkhames-matbakh-mit-vanilla-js-static-qr-menu-whatsapp-ordering-kitchen-screen-…md` — ⭐ **the closest corpus artefact on the *local-agent topology*; this artifact adds the *authorization* half and must not duplicate the topology half.**
6. ⭐ **If a future pass builds any of this, it must first answer the topology question** (is there a second machine at all?) — ⭐ **and then the pairing model is the *first* thing to design, not the last**, because every other rule here is scoped by it.

## Telegram interaction

**None.** This artifact adds no command, changes no command and changes no FSM state. ⭐ **The cook bot (`backend/app/bot/cook_bot.py`) is untouched.**

⭐ **Worth naming, because it is where a device edge would meet LE31's existing surface:** the cook's Telegram bot is the one place where an *external* system talks to LE31 today, and ⭐ **the corpus already governs that channel** — feature **403** owns the role-based chat-id allowlist (charter §3.1's *"role-based chat-id allowlist"* requirement) and feature **469** owns the API's origin policy. ⭐ **Those two are the corpus's existing answers to "who may talk to LE31", and they are both about *identities*, not about *connections*.** ⭐ **This artifact's pairing model is a third kind of answer — a *connection* is trusted — and the corpus has no rule about it.** ⭐ **None of this changes the bot; it records that the question exists.**

## Dependencies

- ⭐ **Feature 469** — the waiter's wildcard-CORS origin policy (a first-party `build`). ⭐ **The corpus's one origin rule and the nearest neighbour; the mirror image of this artifact's rule.**
- ⭐ **Feature 403** — the role-based bot allowlist and the charter §3.1 role requirement. ⭐ **The corpus's existing "who may talk to LE31" rule, for identities.**
- ⭐ **Feature 348** — the ESC/POS byte-protocol vocabulary (a `defer`). ⭐ **This artifact owns the authorization around a device, not the bytes.**
- ⭐ **Feature 562** — the static QR-menu / kitchen-screen / local-agent topology vocabulary (a `defer`). ⭐ **The closest artefact on the *topology*; this artifact adds the *authorization* half.**
- **Features 362, 353, 355, 400** — the other ESC/POS references. **Owned; not re-picked.**
- **Feature 469's sibling — the DNS-rebinding / `Host` allow-list concept.** ⭐ **The parent records that the corpus holds **0** files matching `binds? to (127|localhost)|listens on.{0,20}(127|::1)` — ⭐ **so the loopback precondition is also unowned.**
- **Feature 181** and the other audit-vocabulary features — ⭐ **read them so a future pass does not build a second, parallel notion of "audit".**

## Open questions

**These are owner decisions. No implementer may act on this artifact until they are answered.**

1. ⭐ **Will LE31 ever have a device on the premises at all?** ⭐ **Recorded default: not answered by this artifact.** ⭐ **Charter §3.2 commits LE31 to a *single, online, server-authoritative* VPS. A till-side agent is a second machine, and that is a charter-level decision the owner must make before any of this vocabulary is used.** ⭐ **The artifact exists precisely so that the decision, when it is made, is not made from scratch.**
2. ⭐ **If a device edge exists, is the trust model *pairing* or *identity*?** ⭐ **Recorded default: not decided.** ⭐ **LE31's existing channels (Telegram chat id, browser session) are *identity*-based; pairing is *connection*-based.** ⭐ **The corpus owns the identity model (features 403, 469) and nothing else.**
3. ⭐ **What is a "site" in LE31's vocabulary?** ⭐ **Recorded default: not decided.** ⭐ **LE31's `Table` is a *dining* table.** ⭐ **A single-restaurant product (charter §3.1) may never need a site concept at all — in which case the artifact's `per site` limits are `per restaurant`, and the vocabulary changes.**
4. ⭐ **Does LE31 need an *operational* audit (actions and their outcomes), as distinct from its *record* audit (ledger entries)?** ⭐ **Recorded default: not decided — but the gap is real.** ⭐ **The corpus's audit rules are all about records. This artifact's rule is about an *action's result*, and no corpus file states that.**
5. ⭐ **Should the refusal on a failed pairing name the way out?** ⭐ **Recorded default: not decided for LE31.** ⭐ **The artifact does it (*"refused with a message that says how to change it"*) — ⭐ **and that is a deliberate §3.2-viability choice, because a refusal that leaves the operator stuck is hidden administration.** ⭐ **LE31's charter is explicit that staff must be able to operate without hidden administration, and a dead-end refusal violates it.**

## Why this matters

**Because the day LE31 ships anything that reaches a device, it will have a security model it has never written down — and the failure mode of a device edge is not a wrong number, it is the wrong *person* holding the right privilege.**

Look at the corpus's one origin rule. Feature **469** is a first-party `build`, and its finding is that *"the CORS middleware allows every origin and every method and the charter names no origin policy"*. ⭐ **That is an open door in the *browser → server* direction.** ⭐ **And it is the direction everyone thinks about.**

⭐ **This artifact is the other direction, and it is the direction that actually holds the *hardware*.** The server does not render a kitchen ticket — a **printer** does. The server does not open the till's drawer — a **serial port** does. ⭐ **A rule that says "the browser may only reach the server" says nothing about who may reach the printer.**

⭐ **And the artifact's rules are all *cheap* — which is exactly why they are worth writing down before the surface exists.** ⭐ **Pairing on first use is one stored value. "The port belongs to the connection that opened it" is one lookup. "120 jobs per minute, 64 MB per message" is two numbers. "Log site, printer, size, result" is four columns.** ⭐ **Each of them is a decision someone will otherwise make by accident, in a hurry, on a night when the printer is not working.**

⭐ **The audit rule is the one that earns its keep.** *"Every job is logged with its site, printer, size and result."* ⭐ **LE31's corpus logs *records* — `StockEntry` has a `reason` and a `by_user_id` — and it logs them thoroughly.** ⭐ **But a device action is an action *outside* the database: a ticket printed, a drawer opened. ⭐ **When a cook says "the printer printed the wrong order", the ledger cannot answer it, because the ledger records what LE31 *stores*, and the printer is not LE31.** ⭐ **A per-job audit with a *result* field is what turns "the printer is acting up" into a question with an answer.**

⭐ **Why this is a `defer` and not a `build`:** because **LE31 has no printing surface, no device, and no second machine** — ⭐ **and because charter §3.2's single-server commitment is a real tension that the owner, not this research pass, has to resolve.** ⭐ **The value of the pick is that when that decision is taken, the *authorization* half is already written down, and the corpus will not spend a pass rediscovering it.**

⭐ **And one more thing worth keeping: the artifact's own negative space.** *"pos4win makes no network connections for pages and reads no files."* ⭐ **That is a least-privilege statement about what the agent does *not* do, and it is the sentence most often left unwritten.**

## Evidence

**External, read from the in-window README on 2026-12-18 by the parent** (the file is on disk at `/tmp/le31-daily-2026-12-18/gh/readme-maussoft__pos4win.md`; the parent re-read it from disk):

- **Lines 97–100, verbatim:** *"**Pairing on first use.** The first site that connects is paired and stored; other sites are then refused with a message that says how to change it. "Reset pairing" in the menu pairs the next site instead. `maxPinnedOrigins` in the settings allows more sites, or 0 turns pairing…"*
- **Line 101, verbatim:** *"**Least privilege.** A serial port belongs to the connection that opened it. pos4win makes no network connections for pages and reads no files."*
- **Line 103, verbatim:** *"**Limits.** At most 120 print jobs per minute per site and 64 MB per message."*
- **Line 106, verbatim:** *"**Audit.** Every job is logged with its site, printer, size and result."*
- **Line 91, verbatim:** *"**This computer only.** pos4win listens on `127.0.0.1` and `::1` only and…"*
- **Lines 20–21, verbatim:** *"Raw printing on a separate method: bytes go to the printer unchanged, for printer commands (ESC/POS, ZPL) and opening the cash drawer."*
- **Repo metadata, from a direct `GET /repos/maussoft/pos4win` (HTTP 200, saved as `gh/repo-maussoft__pos4win.json`):** `full_name` = `maussoft/pos4win`; `html_url` = https://github.com/maussoft/pos4win; `description` = *"Lets web applications print receipts, open the cash drawer and use serial ports on Windows POS terminals, written in Go"*; `language` = `Go`; `license.spdx_id` = **`MIT`**; `stargazers_count` = **0**; `forks_count` = **0**; `size` = **112 KB**; `created_at` = **2026-12-16T12:15:58Z**; `pushed_at` = **2026-12-17T23:56:39Z**; `updated_at` = **2026-12-16T12:16:07Z**; `archived` = `false`; `fork` = `false`; `default_branch` = `main`; `open_issues_count` = **0**; `topics` = **`cash-drawer`, `escpos`, `golang`, `golang-windows-gui`, `point-of-sale`, `pos`, `printing`, `receipt-printer`, `serial-port`, `system-tray`, `websocket`, `windigo`**.
- ⭐ **The artifact's own claims are quoted as such.** ⭐ **This contract asserts nothing about production use, users or scale.** The repo has **★0 / ⑂0**.

**The corpus's own record, re-derived by the parent on 2026-12-18** over all **1,000** corpus files (`features/` + `specs/`):

- `origin.{0,25}(allow|pair|authori)|allow[- ]list.{0,20}origin` → **2 files**, and **both are feature 469's own text** (its `CORS` scope). ⭐ **No other corpus file authorises a caller by its origin.**
- `port belongs|owns the (port|device)|connection that opened` → **0 files.**
- `per[- ](tenant|site).{0,25}quota|quota.{0,25}per[- ](tenant|site)` → **0 files.**
- `with its (site|printer|size|result)|size and result` → **0 files.**
- `binds? to (127|localhost)|listens on.{0,20}(127|::1)` → **0 files.** ⭐ **The loopback precondition is unowned too.**
- `print.{0,15}audit|audit.{0,15}print` → **1 file** (feature **181**'s HANDOFF, and the hit is *"AuditLedger; print"* — ⭐ **an unrelated adjacency, not an operational print audit).**
- ⭐ **So four of the artifact's five rules — and the precondition — are owned by nobody.**

**The shipped surface, read (not paraphrased):**

- `backend/app/` — the parent's grep for `escpos|printer|print` returns **zero hits**. ⭐ **No printing surface exists.**
- `backend/app/models.py` — **ten model classes** (lines 27–191); ⭐ **no table represents a site, a device or a job.** `Table` is a *dining* table (`TableStatus` = `free`/`seated`/`ordered`/`billed`/`dirty`).
- ⭐ **The corpus's only origin rule is the mirror image:** feature **469** — *"the waiter API answers any origin with a wildcard CORS"* — is a first-party `build` about *browser origins against the server*, and is an **open** policy. ⭐ **This artifact's policy is a **closed** set of paired origins.** ⭐ **Adjacent, not competing; not re-picked.**

## Adjacent work (recorded, NOT picked)

- ⭐ **The waiter's wildcard-CORS origin policy.** Feature **469** — **a first-party `build`; owned; not re-picked.** ⭐ **It is the corpus's one origin rule and the mirror image of this artifact.**
- **The role-based bot allowlist.** Feature **403** — **owned; not re-picked.** ⭐ **The corpus's identity-based "who may talk to LE31" rule.**
- **The ESC/POS byte-protocol vocabulary.** Feature **348** — **owned (`defer`); not re-picked.**
- **The static QR-menu / kitchen-screen / local-agent topology.** Feature **562** — **owned (`defer`); not re-picked.** ⭐ **The topology half; this artifact is the authorization half.**
- **The other ESC/POS references.** Features **362**, **353**, **355**, **400** — **owned; not re-picked.**
- **The audit-vocabulary family.** Features **181**, **289**, **300**, **301**, **564**. ⭐ **All about *records*. None about an *operation's outcome*.** ⭐ **Recorded here as the adjacent gap this artifact's audit rule would fill.**
- ⭐ **The fact that LE31 has no printing surface, no device edge and no second machine, and that charter §3.2's single-server commitment makes a device edge an owner-level decision** — ⭐ **recorded here so that a future pass does not mistake this artifact for a proposal to build one.**
