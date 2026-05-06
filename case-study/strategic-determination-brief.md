# Strategic Determination Brief

> Decision-ready document for the architecture board. Presents the storm's findings as options with trade-offs, not as recommendations the board has to ratify wholesale. The board reads this brief, weighs the options, and produces the framing ADR ([`framing-adr.md`](./framing-adr.md)). The brief carries forward the contested questions; the recommendations are summarised as the storm-side proposal. The board can adopt, modify, defer, or reject each option.

## Audience and contract

This brief is written for the architecture board. It assumes the board has read the case study's README and at least skimmed the canvas, but has not read every artefact. The brief must be self-contained for the decision; supporting evidence is referenced for the board members who want to dig further.

The contract: the brief surfaces the questions the storm could not settle, presents the trade-offs cleanly, and proposes the storm's recommendation for each. The board owns the determination.

## Background — what the storm produced

Six weeks of discovery work, organised as a hybrid event storm. Five OOB role positions ([`positions/`](./positions/)) were produced against a brief ([`brief/`](./brief/)) without project context. The room then synthesised three canvases ([`canvas-events.md`](./canvas-events.md), [`canvas-context-map.md`](./canvas-context-map.md), [`canvas-hot-spots.md`](./canvas-hot-spots.md)) and walked them against the implied codebase ([`brownfield-assessment.md`](./brownfield-assessment.md)). The delta ([`delta.md`](./delta.md)) named what changed between OOB positions and brownfield findings; the recommendations ([`recommendations.md`](./recommendations.md)) translated the delta into actionable work.

The headline finding: SnazzyPay's billing model conflates Invoice and BillingRun in three places — a constructor parameter, a database constraint, a test fixture — each of which encodes the conflation in a different layer. The conflation surfaces as the credit-memo-flow workaround Hannah escalated, and as three other workarounds the team has accumulated over two years.

## The questions the board must settle

Five questions. Each has trade-offs the storm could not resolve. The recommendations ([`recommendations.md`](./recommendations.md)) take a position; the board may take a different one.

## Question 1 — Do we land the Invoice / BillingRun reshape?

**The change.** Move from 1:1 NOT NULL FK to 1:N nullable FK. Move CreditMemo's parent from BillingRun to Invoice. Rename misleading parameters and fixtures. (Recommendation 1.)

**The case for.** The conflation is currently producing user-experience friction (Hannah's blocked refund flow, Priya's hidden friction, Marcus's webhook race), accumulating workarounds (three flows now create synthetic BillingRuns), and propagating through engineering conversations via the test-fixture misnaming. The reshape is mechanically tractable: option 1 (1:N nullable FK) is zero-impact for current rows, the migration is online-chunked, the audit-log change is the highest-risk piece but it's bounded.

**The case against.** Three engineer-months of effort. Touches the largest table in the system. Requires coordination across the billing team (two engineers), the architect (one week), and the compliance team (one week). Lands at a time when the in-flight Customer / CustomerProfile split is consuming roughly half of the team's online-migration capacity. Defers the work until the customer split lands; risks the workarounds compounding further in the interim.

**The third option.** Defer the reshape to next year and patch the credit-memo flow with an explicit "this BillingRun is synthetic" flag on the audit log. Allows the audit case to read the fake BillingRuns as fake; does not unblock Marcus's webhook race or remove the fixture-naming pollution. The team did not land on this option — it preserves the structural problem indefinitely — but the board can take it.

**The storm's recommendation.** Land the reshape. Sequence first among the five recommendations. Coordinate the audit-log change carefully.

## Question 2 — Do we promote Tax Rules to peer canonical-record context status?

**The change.** Versioned Tax Rules, version-pinned per TaxLine, customer-tax-status versioning, chunked online backfill of 200M TaxLine rows. (Recommendations 2 and 6.)

**The case for.** The OSS ten-year window requires it. UK VAT has changed its standard rate before; EU member states change reduced and zero-rated categories regularly; US states change continuously. A historical Invoice replayed under current rules and arriving at a different tax line is structurally wrong, and an OSS audit can ask SnazzyPay's tenant to produce the historical answer at any point in the next ten years. The current schema cannot answer.

The B2B reverse-charge case is the second driver. A B2B customer running silently as B2C-by-default produces wrong TaxLines indefinitely. The customer-tax-status versioning closes that gap.

**The case against.** Five engineer-months for Recommendation 2 plus two engineer-months for Recommendation 6. Sequenced after the in-flight Customer / CustomerProfile split. Total elapsed time from kick-off to landing: nine to twelve months. The migration's primary risk is duration — if throttled too conservatively, the chunked migration runs for months and stalls other capacity-bound work.

The named regulatory risk if this does not land: an OSS audit with a wrong answer. The named operational risk if it does: the team's other roadmap work compresses or slips.

**The third option.** Land the version-pinning forward (every new TaxLine carries the version) without the historical backfill. Closes the gap from the migration date forward; leaves the historical audit gap open. Compliance estimates the current audit-log capture for the last six months gives a partial reconstruction path for recent lines; older lines remain statistical. The team's read on this option: the regulatory risk is sized acceptably for tenants who joined in the last year, but unacceptably for tenants who have been on the platform for the full two years. Adopting the partial option is acceptable only if combined with explicit per-tenant audit-completeness disclosure.

**The storm's recommendation.** Land the full reshape, including the backfill. Recommendations 2 and 6 sequence together.

## Question 3 — Do we build the published-event vocabulary?

**The change.** Cores publish events with a stable contract; Compliance subscribes via a dedicated event stream rather than reading directly into core state. (Recommendation 3.)

**The case for.** Decouples the audit log from core internals; cores can evolve without breaking audit history. Foundation for Recommendation 2 — the published-event store gives the rule-version events a clean place to land. Solves the latency contention between audit-log writes and core-state reads at the same Postgres instance.

**The case against.** Four engineer-months. Introduces a cross-store consistency problem (cores write to one database, audit log subscribes from a separate event-stream store) that the team must solve with explicit reconciliation. The reconciliation job is itself work.

**The third option.** Tighten the existing `record_event` function with an explicit contract (typed parameters per event type) without splitting the audit log into a separate store. Solves the field-rename-breaks-history problem without solving the latency contention or the foundation-for-Recommendation-2 problem. The team did not land on this option — it does not unlock Recommendation 2's clean event-publication path — but the board can take it as a partial adoption.

**The storm's recommendation.** Build it. Foundation for Recommendation 2.

## Question 4 — Do we refactor the proration formulas?

**The change.** Replace the single 200-line `compute_proration` function with four named functions, each with explicit unit tests authored by the domain expert. (Recommendation 4.)

**The case for.** Low cost (one engineer-month plus two weeks of domain-expert time). Closes the test-coverage gap on pause/resume. Gives the canvas's hot-spot vocabulary a direct documentation surface. Sequences cleanly after Recommendation 2 lands.

**The case against.** Effectively none. The architect's read: this is the cheapest item in the recommendations and produces disproportionate clarity. Defer-not-cancel is the only viable alternative.

**The storm's recommendation.** Land it. Sequenced after Recommendation 2.

## Question 5 — Do we adopt the customer-facing translation policy?

**The change.** Document the canonical translation tokens in the framing ADR; audit existing receipt-rendering copy against the table; require future UI work to consult the table. (Recommendation 5.)

**The case for.** Independent of the structural reshape; can land in parallel. Two engineer-weeks of effort. Closes the receipt-comprehension gap surfaced in user research.

**The case against.** None at the cost level. The named risk is policy staleness over time, mitigated by an annual re-audit owned by user research.

**The storm's recommendation.** Adopt. Land first or in parallel.

## Cross-cutting trade-offs the board should weigh

Three cross-cutting questions that don't map cleanly to a single recommendation:

### How aggressively do we expose audit evidence on customer-facing surfaces?

The Tax Rule version is the load-bearing example. The domain expert and Compliance argued for visibility on customer-facing Invoices; the product owner argued for visibility on the audit-explain surface only; user research argued for the visibility decision to depend on customer comprehension testing. The recommendations land on the audit-explain surface. The board may decide differently.

The cost of more visibility: more receipt-template work, possible customer-comprehension testing. The cost of less visibility: customers querying the receipt and being told to ask their seller, who has to ask their support contact, who has to ask SnazzyPay's customer-success team. The current shape is closer to the latter.

### Do we sequence Recommendation 1 before or after the in-flight Customer / CustomerProfile split releases capacity?

Recommendation 1's billing-team work does not directly conflict with the in-flight customer-table migration; it touches the Invoice table, not the Customer table. The architect's read: Recommendation 1 can start immediately if the team accepts the parallel-migration risk. The conservative read: defer Recommendation 1 until the customer split lands, accept the additional 4-6 weeks of customer-experience friction.

The recommendations defer for safety. The board may take a different view if the customer-experience risk has compounded.

### Do we make the audit-log vocabulary versioning a first-class engineering practice?

If we adopt Recommendation 3 (published-event vocabulary) and the v1/v2 vocabulary-version pattern, every future schema change to a published event becomes a versioned migration with explicit translation logic. This is significantly more discipline than the team currently practises. The benefit is that audit history stays clean across the next decade; the cost is that engineers can no longer rename fields casually.

The recommendations assume the discipline lands. The board may want to make the discipline explicit, with a code-review checklist and a lightweight ADR-per-vocabulary-change rule.

## What the board produces

The framing ADR ([`framing-adr.md`](./framing-adr.md)) is the deliverable that follows this brief. The ADR records:

- For each of the five questions, the board's determination (adopt, adopt with modification, partial adoption, defer, reject).
- The reasoning for any divergence from the storm's recommendations.
- The sequence the board endorses.
- Any new constraints the board introduces (capacity caps, schedule commitments, escalation paths).

The framing ADR is then the load-bearing input to engineering planning. The team plans against the ADR; the recommendations and the brownfield assessment provide the implementation detail; the canvas provides the model the work serves.

## Risk register — what could derail this plan

The board should weigh the explicit risks the storm surfaced that the recommendations do not, by themselves, mitigate:

- **Personnel risk.** The plan assumes the current billing team's two engineers carry Recommendation 1, and the current platform engineer carries Recommendation 3. A departure on either side restarts the planning conversation.
- **Capacity-conflict risk.** The in-flight Customer / CustomerProfile split is the critical-path dependency for Recommendations 2 and 6. A slippage on the customer split cascades into the tax-rule-versioning work. The board may want a contingency: what does the team do if the customer split slips by a quarter?
- **Backfill duration risk.** The 200M-row TaxLine backfill is throttled by current load. If the team's traffic profile shifts (a large new tenant onboarding; a seasonal peak), the throttling becomes more conservative and the migration runs longer. The recommendations assume the current traffic profile holds; the board may want explicit checkpoints (weekly architect review) to surface duration drift early.
- **Audit-completeness risk during transition.** The audit-vocabulary versioning (v1 / v2) leaves a window where the audit-log query API is reading two shapes simultaneously. A query bug in the translation layer produces wrong audit answers — the worst possible failure mode for this work. The mitigation is exhaustive test coverage on the translation layer, owned by Compliance; the board may want to explicitly mandate this.

## Open issues the board may want to raise

- The webhook redesign that Recommendation 3's published-event vocabulary partly addresses but does not solve. A follow-up storm is the storm-side suggestion.
- The Plan Catalog reshape question (Plan template / Plan instance) that the brownfield ruled out for now. If a future tenant requires it at scale, the question revisits.
- The multi-tenancy reshape, explicitly out of scope here. Comes back as an independent storm if SnazzyPay's tenancy model changes.

## See also

- [`brief/`](./brief/) — the input the storm started from.
- [`positions/`](./positions/) — the OOB role positions.
- [`canvas-events.md`](./canvas-events.md), [`canvas-context-map.md`](./canvas-context-map.md), [`canvas-hot-spots.md`](./canvas-hot-spots.md) — the storm's canvases.
- [`brownfield-assessment.md`](./brownfield-assessment.md) — the codebase walk.
- [`delta.md`](./delta.md) — what changed between positions and brownfield.
- [`recommendations.md`](./recommendations.md) — the storm's actionable proposals.
- [`framing-adr.md`](./framing-adr.md) — the determination the board produces from this brief.
