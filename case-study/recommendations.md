# Recommendations

> What the team carries forward. Five commitments, sequenced. Each translates a delta into actionable work, with citations resolving against [`./.snazzypay-canonical.md`](./.snazzypay-canonical.md). The Tax Rules promotion (Recommendation 2) anchors the deep-rigour pocket on tax-rule versioning; the proration refactor (Recommendation 4) anchors the mid-cycle proration pocket; the customer-facing translation policy (Recommendation 5) and the Tax Rules promotion together address the VAT B2B reverse charge. Sequenced.

## Recommendation 1 — Reshape the Invoice / BillingRun relationship

**Origin.** Deltas 1, 2, 3 in [`brownfield-assessment.md`](./brownfield-assessment.md). Plus Observation 4.

**The change.** Move from a 1:1 NOT NULL FK between Invoice and BillingRun to a 1:N nullable FK. Allow Invoice rows to exist without a BillingRun reference. Move CreditMemo's parent from BillingRun to Invoice. Rename the misleading `invoice_id` parameter on `BillingRun.__init__` to `run_id` and propagate the rename through callers, tests, and the audit log.

**Why.** The current schema encodes a conflation that surfaces in four user flows (ad-hoc credit memos, trial conversions, goodwill credits, pause/resume credit-memo handoff), each of which has accumulated workarounds in the form of synthetic BillingRuns. The reshape unblocks all four flows and removes the test-infrastructure misnaming that has been propagating the conflation through engineering conversations.

**The work.**

1. Land the audit-log vocabulary versioning ahead of the code change. Add a `vocabulary_version` field to the audit-log schema. Events emitted under v1 carry the old field names; v2 carries the corrected names; the audit-log query API translates between them.
2. Drop the `NOT NULL` constraint on `Invoice.billing_run_id` (`db/migrations/0042_invoice_billing_run_fk.sql:1-12`). Drop the unique index. Both are zero-impact migrations under current data.
3. Update `services/billing/credit_memos.py:56` to make `billing_run_id` optional. Update the eight call sites that currently invent synthetic BillingRuns. Two of those call sites are in the seller dashboard's API layer and need a coordinated frontend change; one is in the webhook-replay tool and needs explicit testing.
4. Rename the constructor parameter on `BillingRun` (`services/billing/runs.py:87`) from `invoice_id` to `run_id`. Coordinate with the audit-log change (the published-event schema must be updated in lockstep — Compliance owns the migration of the audit-vocabulary version field).
5. Rename the test fixture (`tests/fixtures/billing.py:34`) and the forty-three test functions that consume it. Land last, after the rest of the reshape, to avoid churn that would otherwise interleave with reviewers' attention on the other changes.

**Effort.** Approximately three engineer-months across the team. Mostly carried by the two billing-team engineers, with one week of architect time for migration sequencing and one week of compliance-team time for the audit-log change.

**Risk.** The migration touches the largest table in the system. Production lock or query-plan regression is the named risk; the mitigation is a chunked online migration plan with explicit checkpoints. The fixture rename is the lowest-risk piece; the audit-log change is the highest-risk piece because of the cross-store consistency consideration.

## Recommendation 2 — Promote Tax Rules to peer canonical-record context status

**Origin.** Observation 5. Domain expert's position. Compliance's position. The OSS ten-year record-keeping requirement.

**The change.** Tax Rules becomes a versioned canonical record on equal footing with Subscription Lifecycle's event history and Billing Outcome's BillingRun history. Every Tax Rule has an effective-from date, an effective-until date, and a version identifier. Every TaxLine carries a foreign key to the specific Tax Rule version that produced it. Customer.tax_status becomes versioned with the same shape — pinned at compute time on every TaxLine.

**Why.** Three jurisdictions require different versions of the same answer. UK VAT changed its standard rate from 17.5% to 20% in 2011; the EU has harmonised standard rates twice in the last decade; US states change sales-tax rules continuously. The OSS ten-year window means SnazzyPay must be able to answer "what rule produced this line?" deterministically for any historical period. The current schema cannot provide that answer if the rule has been updated in the interim, because the rule history is not preserved. (Authority: Council Directive 2006/112/EC; HMRC VAT Notice 700; *South Dakota v. Wayfair* (2018).)

**The work.**

1. Specify the new versioned Tax Rule shape. Migration `db/migrations/0071_tax_rule_version.sql:1-20` (proposed, in the canonical sketch) introduces the version table.
2. Add a `tax_rule_version_id` column to the TaxLine table. Add a `customer_tax_status_at_compute` column with a similar shape. Both nullable initially; populated for new lines from the moment the migration lands.
3. Replace `lib/tax/rules.py:142`'s `lookup_rule(jurisdiction, customer_status, product_category)` with `lookup_rule_at(timestamp, jurisdiction, customer_status, product_category)`, which returns the rule effective at the given timestamp with an explicit version identifier. Update the two callers (`lib/tax/computation.py:215` and `lib/tax/proration.py:68`) to pass the timestamp explicitly.
4. Backfill historical TaxLines with the rule version that was current at the line's creation timestamp. For lines from the last six months, use the audit log's rule-lookup events for deterministic reconstruction. For older lines, accept a statistical reconstruction with the audit-completeness gap explicitly noted.
5. Sequence: starts after the in-flight Customer / CustomerProfile split releases the team's online-migration capacity. The customer-tax-status versioning lands together with the Tax Rules version (both read from the same Customer Profile aggregate; the migrations must coordinate).

**Effort.** Approximately five engineer-months. Two months of specification and migration design; two months of backfill execution (chunked online migration of 200M rows; throttled by current load); one month of caller updates and test coverage.

**Risk.** The backfill is the largest single piece of work the recommendations propose. The chunked migration's primary risk is duration — if the throttling is too conservative, the migration runs for months and the team's other capacity-bound work stalls. The mitigation is explicit checkpoint targets and weekly architect-level review.

The named regulatory risk if this work does not land: an OSS audit asking SnazzyPay's tenant to produce the rule that computed a historical VAT line, where the rule has since changed, gets a wrong answer. The tenant carries the audit liability; SnazzyPay carries the platform-reputation liability. The recommendations argue this risk is the dominant cost driver and outweighs the migration cost.

## Recommendation 3 — Establish a published-event vocabulary between cores and Compliance

**Origin.** Observation 8. Compliance's position. Architect's position.

**The change.** The cores publish events with a stable contract; the Compliance overlay subscribes via a dedicated event stream rather than reading directly into core state. The published-event store is a separate database; cross-store consistency is eventual, with a reconciliation job that catches publish-failures.

**Why.** Currently the audit log reads directly into core state. Internal core changes (a column rename, a field split, an aggregate restructure) silently break the audit log's serialised history. The published-event vocabulary decouples the audit log from core internals; cores can evolve without breaking audit history. The vocabulary itself becomes the contract — changes are deliberate and contract-aware.

**The work.**

1. Specify the published-event schema. Define the event types, field shapes, and the vocabulary-version field. Compliance owns the specification.
2. Build the published-event store. The team's preferred shape: a separate Postgres database, indexed by sequence number per tenant, with a fixed retention window (ten years, matching OSS).
3. Update each core to publish events at every state-changing transition, in addition to writing to its own state. The publication is a separate write; cross-store consistency is eventual.
4. Build the reconciliation job. The job confirms every core write produced a corresponding event-stream entry; failures land in a dead-letter queue with explicit operator alerting.
5. Update `services/compliance/audit_log.py:24` to subscribe from the event stream. The current `record_event` function is deprecated; existing call sites stay in place during the transition window with the published-event subscription building a parallel record.

**Effort.** Approximately four engineer-months. One month of specification; two months of build (event store, publication wiring, reconciliation job); one month of cutover.

**Sequence.** Lands as foundation for Recommendation 2. The Tax Rules promotion's audit-log requirements (rule-version events, customer-tax-status events) are easier to specify against a published-event vocabulary than against the current loose `record_event` shape.

**Risk.** The cross-store consistency change is the highest-risk piece of the recommendations. A core that fails to publish (because the event store is unavailable, or the publication times out) leaves the cores' state advanced and the audit log behind. The reconciliation job is the mitigation, but it is itself work that needs careful specification.

## Recommendation 4 — Refactor the proration formulas into four named functions

**Origin.** Observation 7. Domain expert's position.

**The change.** Replace the single 200-line `compute_proration` function at `lib/tax/proration.py:68` with four named functions: `compute_proration_upgrade`, `compute_proration_downgrade`, `compute_proration_trial_conversion`, and `compute_proration_pause_resume`. Each function is individually unit-tested. Test names match the canvas's hot-spot vocabulary.

**Why.** The four mid-cycle scenarios share an interface but execute different formulas. The current single-function shape obscures the differences and produces uneven test coverage (upgrade well-covered, pause/resume sparsely covered, trial-conversion only integration-tested). The named-function shape exposes the differences, makes the test gaps explicit, and gives the canvas's claims a direct documentation surface.

**The work.**

1. Extract each branch into a named function. Mechanical refactor.
2. Convert the call site at `services/billing/runs.py` from a function call to a dispatch. The dispatch reads `change_event.type` and selects the function.
3. Author explicit unit tests per function. Domain expert leads. Test names match canvas hot-spot vocabulary (`test_upgrade_credit_and_charge_with_rule_version_pinning`, `test_pause_credit_against_original_rule`, etc.).
4. Update the pause function specifically to read rule version from the TaxLine rather than from the BillingRun's snapshot. This requires Recommendation 2 to have landed first.

**Effort.** Approximately one engineer-month, plus two weeks of domain-expert time for test authoring.

**Sequence.** Lands after Recommendation 2 (the rule-version-per-TaxLine reshape changes the pause function's read pattern).

**Risk.** Low. The refactor is mechanical; the test additions are pure additions; the integration with Recommendation 2 is the only new logic.

## Recommendation 5 — Document the customer-facing translation policy

**Origin.** User research's position. The translation-layer commitment from the cross-role delta.

**The change.** Document, in the framing ADR ([`framing-adr.md`](./framing-adr.md)) and in the receipt-rendering layer's README, the canonical translation tokens for customer-facing surfaces. `BillingRun → "the renewal"` (or suppressed entirely from customer surfaces). `CreditMemo → "refund" or "credit"` depending on `reason` discriminator. `TaxLine → jurisdiction-localised label`. Tax Rule version → `"calculated using rates effective from [date]"` on the audit-explain surface; suppressed elsewhere.

**Why.** The locked-term vocabulary is internally precise but customer-facing-opaque. Without an explicit translation policy, every UI surface invents its own translations and the policy drifts. The receipt-comprehension transcripts surfaced specific places (mid-cycle ProrationLine post-upgrade) where the customer's confusion is directly attributable to the absence of translation guidance.

**The work.**

1. User research authors the translation token table. Includes the locked term, the customer-facing translation per persona context (seller dashboard, customer-facing receipt, customer support narrative), and the conditional logic where translation depends on field values (CreditMemo reason).
2. The framing ADR includes the table as a normative reference.
3. The receipt-rendering layer is updated to use the table. Existing copy is audited against the table; deviations land as bugs.
4. Future UI work consults the table; deviations require ADR-level discussion.

**Effort.** Approximately two engineer-weeks plus user research's time for authoring.

**Sequence.** Independent of Recommendations 1-4. Can land in parallel.

**Risk.** Low. The change is documentation plus a small UI audit. The risk is that the table goes stale — the mitigation is to re-audit annually, with user research owning the cadence.

## Recommendation 6 — Customer.tax_status versioning specifics

**Origin.** Observation 6. Domain expert's position on VAT B2B reverse charge. Compliance's position on the Default Assumptions silent-flip risk.

This recommendation is a sub-component of Recommendation 2 lifted out for clarity, because the customer-tax-status concern is operationally distinct from the rule-versioning concern even though they share migration capacity.

**The change.** `Customer.tax_status` (currently a single value at `services/customers/profile.py:78`) becomes a versioned attribute. Every change is recorded as an event with a timestamp, a source (Onboarding's VIES validation, Onboarding's HMRC validation, Default Assumptions' fallback, manual seller correction), and a validation source identifier where applicable. Every TaxLine pins the customer's tax_status as it was at compute time.

**Why.** The reverse-charge logic at `lib/tax/computation.py:215` reads `customer.tax_status` and produces a zero-VAT TaxLine when the customer is B2B with a valid VAT number in another jurisdiction. If the status flips silently (because Default Assumptions ran the fallback and was never overridden, or because a previously valid VAT number expired without re-validation), the resulting TaxLines are wrong. The audit cannot reconstruct what status the customer had at the moment of any historical Invoice; without that, the OSS audit chain is incomplete.

**The work.**

1. Add a `customer_tax_status_version` table with `customer_id`, `tax_status`, `effective_from`, `validation_source`, `validation_timestamp`, `validation_external_reference` (VIES check ID, HMRC API reference).
2. Backfill from the audit log where possible; for older records, populate with `effective_from` set to the customer's creation timestamp and `validation_source` set to `unknown_legacy`. The audit-completeness gap is explicit.
3. Add the `customer_tax_status_at_compute` field to TaxLine (proposed in Recommendation 2) and populate it on every line creation forward.
4. Add the Default Assumptions ninety-day flag. The Compliance overlay subscribes to `Default assumption applied` events; the seller-side UX subscribes independently. Two consumers, one event.
5. Rotate VIES validations on a schedule (every BillingRun re-validates; cached validations have a thirty-day TTL; expired cache entries trigger a new VIES call before the BillingRun proceeds).

**Effort.** Approximately two engineer-months. Mostly carried by the customer-profile team, with one week of domain-expert time on the schedule and TTL specifics.

**Sequence.** Lands together with Recommendation 2's TaxLine column work, because the column populates from this work.

**Risk.** Low-moderate. The VIES re-validation traffic is the named risk — VIES rate-limits aggressively and the team's existing integration is not built for high-volume querying. The mitigation is the cache and TTL; the threshold check is whether thirty days produces acceptable freshness for the audit case. Domain expert's read: thirty days is sufficient for OSS purposes; some tenants may want shorter.

## Sequencing summary

The recommendations have explicit dependencies. The summary:

1. **Recommendation 5** (customer-facing translation policy) — independent, lands first or in parallel.
2. **Recommendation 1** (Invoice / BillingRun reshape) — independent of 2 and 3 in principle; the audit-log vocabulary versioning subset of 1 should land in coordination with 3 if 3 is in flight.
3. **Recommendation 3** (published-event vocabulary) — foundation for 2.
4. **Recommendation 2** (Tax Rules promotion) — sequenced after the in-flight Customer / CustomerProfile split releases capacity, and after 3 lands.
5. **Recommendation 6** (customer-tax-status versioning) — lands together with 2; uses the same migration capacity.
6. **Recommendation 4** (proration refactor) — sequenced after 2 and 6 land.

Total elapsed time, sequenced: roughly twelve to fourteen months from kick-off, assuming the team's existing in-flight work continues at current pace.

## What the recommendations do not address

By scope, three things the recommendations explicitly leave out:

- **Webhook redesign.** Marcus's recurring webhook-ordering escalation (`canvas-hot-spots.md` Hot Spot 6) is acknowledged but not solved. The published-event vocabulary in Recommendation 3 gives integrators a sequence-number-driven read pattern, but the API surface still delivers events in the order the API decides. A complete webhook redesign is a follow-up storm.
- **Plan Catalog reshape.** The brief's rough specs flagged the possibility of a "Plan template / Plan instance" split. The brownfield walked the Plan Catalog code and found no evidence the split is needed. The recommendations confirm: the simpler model holds. If a future tenant requires Subscription-specific Plan overrides at scale, the question revisits.
- **Multi-tenancy reshape.** Out of scope per the brief. Every recommendation preserves tenant isolation; none extends or restructures it.

## A note on cost framing

The architecture board reads these recommendations and the strategic-determination brief together. The cost framing is deliberately conservative. The "approximately N engineer-months" figures assume the team's existing capacity profile, the in-flight Customer / CustomerProfile split running to completion at expected pace, and no new emergencies. Specific assumptions:

- The billing-team's two engineers carry the bulk of Recommendation 1.
- The customer-profile team carries Recommendation 6's Customer Profile work.
- A platform engineer carries Recommendation 3's event-store and reconciliation-job build.
- The architect carries cross-cutting design and migration-sequencing decisions.
- The domain expert (the part-time external tax accountant) carries the test-authoring work in Recommendation 4.

If any of these assumptions change — a senior engineer leaves, a new emergency surfaces, the in-flight migration extends — the architecture board re-sequences. The recommendations are a plan, not a commitment to a specific calendar.

## See also

- [`brownfield-assessment.md`](./brownfield-assessment.md) — the deltas these recommendations carry forward.
- [`delta.md`](./delta.md) — the role-by-role changes from positions to brownfield findings.
- [`strategic-determination-brief.md`](./strategic-determination-brief.md) — the architecture-board view of these recommendations.
- [`framing-adr.md`](./framing-adr.md) — the ADR that records the determination.
