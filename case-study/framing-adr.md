# ADR — Reshape billing semantics; promote Tax Rules to canonical-record context

> Architecture Decision Record produced by the SnazzyPay architecture board after reading [`strategic-determination-brief.md`](./strategic-determination-brief.md). The board adopts the storm's recommendations with one modification on sequencing. The ADR records the determination and the reasoning.

## Status

Accepted.

## Context

A six-week hybrid event storm produced [`canvas-events.md`](./canvas-events.md), [`canvas-context-map.md`](./canvas-context-map.md), [`canvas-hot-spots.md`](./canvas-hot-spots.md), and [`brownfield-assessment.md`](./brownfield-assessment.md). The storm surfaced an Invoice / BillingRun conflation encoded in three named locations (a constructor parameter at `services/billing/runs.py:87`, a database constraint at `db/migrations/0042_invoice_billing_run_fk.sql:1-12`, a test fixture at `tests/fixtures/billing.py:34`). The storm also surfaced the absence of Tax Rule version pinning and the absence of a published-event vocabulary between cores and Compliance.

The board was presented with five questions in the strategic-determination brief. This ADR records the determinations.

## Decisions

### Decision 1 — Land the Invoice / BillingRun reshape

**Adopted as recommended.** Recommendation 1 is the first piece of work the team commits to. The reshape moves Invoice from a NOT NULL 1:1 child of BillingRun to an optional 1:N child. CreditMemo's parent moves from BillingRun to Invoice. The constructor parameter rename (`invoice_id` → `run_id`) coordinates with the audit-log vocabulary versioning. The test fixture rename lands last.

Rationale: the conflation is currently producing customer-experience friction and accumulating workarounds at a steady rate. Each quarter the reshape is deferred, the workaround surface grows. The migration is bounded (online chunked migration, zero-impact for current rows on the schema change, three engineer-months of scoped work). The storm's recommendation lands with no modifications.

### Decision 2 — Promote Tax Rules to peer canonical-record context status, including the historical backfill

**Adopted as recommended.** Recommendations 2 and 6 land together. Tax Rules becomes versioned with effective-from / effective-until dates. Every TaxLine pins the rule version and the customer's tax_status as they were at compute time. Customer.tax_status becomes versioned with explicit validation timestamps. The historical backfill runs as a chunked online migration, with the audit log providing deterministic reconstruction for the last six months and a statistical reconstruction for older lines.

Rationale: the OSS ten-year window is the binding constraint. Adopting the partial option (forward-only versioning, no historical backfill) leaves the audit gap open for tenants who have been on the platform for the full two years; the regulatory risk is unacceptable.

The audit-completeness gap on the older statistical reconstruction is recorded as an explicit limitation. Tenants are notified of the per-tenant audit-completeness profile when the migration lands.

### Decision 3 — Build the published-event vocabulary

**Adopted as recommended.** Recommendation 3 lands as foundation for Decision 2. The cores publish events to a dedicated event-stream store; Compliance subscribes. Cross-store consistency is eventual, with a reconciliation job catching publish-failures. The audit-vocabulary versioning lands as part of this work.

Rationale: the storm's case is sound. The decoupling pays back on Decision 2's rule-version events landing cleanly; the latency contention at the current shared-database setup is a real cost the team is currently absorbing.

The reconciliation job's specification is owned by the platform team, not the billing team; the board makes this explicit because the storm did not.

### Decision 4 — Refactor the proration formulas

**Adopted as recommended.** Recommendation 4 lands after Decision 2 has landed. Four named functions, individually unit-tested by the domain expert. Test names match canvas hot-spot vocabulary.

Rationale: low cost, disproportionate clarity. The architect's read at the storm holds.

### Decision 5 — Adopt the customer-facing translation policy

**Adopted as recommended.** Recommendation 5 lands first or in parallel. User research authors the translation token table; this ADR includes the table as a normative reference.

Rationale: independent of the structural reshape, low-cost, closes a documented user-comprehension gap.

### Decision 6 (modification) — Sequencing change

**Modified from the storm's recommendation.** The storm sequences Decision 1 after the in-flight Customer / CustomerProfile split releases capacity. The board sequences Decision 1 to start immediately, in parallel with the customer split.

Rationale: the architect noted in the brief that Decision 1 touches the Invoice table, not the Customer table, and the team can absorb the parallel-migration risk. The customer-experience risk of further delay (more workaround surface, more accumulated synthetic BillingRuns) outweighs the capacity-conflict risk. The board commits to weekly checkpoints during the parallel-migration window.

## Translation token table (normative — Decision 5)

The customer-facing translation tokens. Authoritative for any UI work or customer-facing copy across SnazzyPay.

| Locked term | Customer-facing receipt | Seller dashboard | Customer support narrative |
|---|---|---|---|
| `Subscription` | `your plan` / `your membership` | `subscription` | `subscription` |
| `BillingRun` | (suppressed; not surfaced) | `billing run` | `the renewal` |
| `Invoice` | `receipt` | `invoice` | `invoice` |
| `CreditMemo` (reason=refund) | `refund` | `refund` | `refund` |
| `CreditMemo` (reason=goodwill) | `credit` | `credit` | `credit` |
| `CreditMemo` (reason=pause-credit) | `pause credit` | `pause credit` | `pause credit` |
| `CreditMemo` (reason=downgrade-credit) | `adjustment` | `downgrade credit` | `downgrade credit` |
| `ProrationLine` (charge) | `partial charge for [date range]` | `proration` | `proration` |
| `ProrationLine` (credit) | `partial credit for [date range]` | `proration credit` | `proration credit` |
| `TaxLine` | jurisdiction-localised label (`VAT`, `Sales tax`, etc.) | `tax` | `tax` |
| `Plan` | `plan` / `membership` | `plan` | `plan` |
| `Customer` | (second-person: `your account`) | `customer` | `customer` |
| `Tax Rule` (audit-explain only) | `calculated using rates effective from [date]` | `tax rule` (audit-explain) | `tax rule` (audit-explain) |

The table is re-audited annually, owned by user research.

## Sequence (board-endorsed)

1. **Decision 5** (translation policy) — lands immediately. Two engineer-weeks.
2. **Decision 1** (Invoice / BillingRun reshape) — starts immediately, parallel with the in-flight Customer / CustomerProfile split. Three engineer-months. Weekly architect-level checkpoints.
3. **Decision 3** (published-event vocabulary) — starts after Decision 1's audit-log work lands. Four engineer-months.
4. **Decision 2** (Tax Rules promotion + customer-tax-status versioning) — starts after Decision 3 lands and the customer split releases capacity. Five plus two engineer-months.
5. **Decision 4** (proration refactor) — starts after Decision 2 lands. One engineer-month plus two weeks of domain-expert time.

Total elapsed time: approximately twelve months from kick-off, assuming the in-flight customer split lands on its current schedule.

## Consequences

### Positive

- The Invoice / BillingRun conflation is removed at every layer (schema, application code, audit log, test infrastructure).
- The Tax Rule version is pinned per TaxLine; the OSS ten-year audit case is satisfied.
- The audit log gains an explicit contract; cores can evolve internally without breaking audit history.
- The proration formulas have explicit named functions and individual test coverage.
- Customer-facing language is documented and consistent across surfaces.

### Negative

- Twelve months of focused work on a single architectural reshape. Other roadmap items compress or slip.
- The historical-backfill audit-completeness gap on the older TaxLines (>6 months) is statistical rather than deterministic. Per-tenant disclosure is required.
- The cross-store consistency model for the audit log introduces a new operational surface (the reconciliation job, the dead-letter queue).
- The audit-vocabulary v1 / v2 translation layer is a permanent piece of code that future engineers must understand.

### Open follow-ups

- The webhook redesign (Marcus's recurring escalation). A follow-up storm is recommended; not committed in this ADR.
- The Plan Catalog reshape question. Re-evaluated if a future tenant's needs change.
- The multi-tenancy reshape, explicitly deferred.

## Provenance

This ADR was produced by the SnazzyPay architecture board after reading the strategic-determination brief on the date this case study records. The storm artefacts ([`brief/`](./brief/) through [`recommendations.md`](./recommendations.md)) are normative inputs; this ADR is the determination.

Future ADRs that change any decision in this document must reference this ADR by number and explicitly supersede the affected decision.

## See also

- [`strategic-determination-brief.md`](./strategic-determination-brief.md) — the brief this ADR responds to.
- [`recommendations.md`](./recommendations.md) — the storm's actionable proposals.
- [`brownfield-assessment.md`](./brownfield-assessment.md) — the codebase findings.
- [`canvas-events.md`](./canvas-events.md), [`canvas-context-map.md`](./canvas-context-map.md), [`canvas-hot-spots.md`](./canvas-hot-spots.md) — the storm's canvases.
- [`retro.md`](./retro.md) — the storm's reflection on what worked and what did not.
