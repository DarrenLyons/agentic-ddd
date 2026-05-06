# Position — Compliance

> Output of OOB Stage 1 for the Compliance / Regulatory role. Written from the brief alone, before the canvas. The audit-evidence perspective on what the system has to capture and why.

## The evidence the Compliance overlay must capture

The principle is reconstruction. If an auditor asks, six years from now, "why did this Invoice charge this much tax?", the answer must come from the audit log without reading source code, without replaying business logic, without any assumption that current state matches historical state.

Walking the canonical scenario, the evidence I'd require at each event:

- **`Customer registered`** — captured address, jurisdiction inferred from address, default tax status applied (B2C unless overridden). The Default Assumptions context must record explicitly that it ran the fallback; silent inference is the risk.
- **`Customer tax status confirmed`** — the moment a B2B VAT number is captured. Pin: VAT number string, jurisdiction, validation source (VIES response if EU, HMRC API if UK), validation timestamp. The validation must be observable; saying "the customer was B2B" is not enough.
- **`Subscription created`** — Plan ID, Plan version, Customer ID, customer status at creation. The Plan version matters because Plans change.
- **`BillingRun started`** — trigger source (scheduled, manual, API), billing-period boundaries, set of Subscriptions in scope, current Tax Rule version snapshot. The rule version snapshot is the load-bearing field — if it lives only on the resulting TaxLine, a replay that asks "what rule was current at this BillingRun?" requires reading the TaxLine, which couples the BillingRun's history to the TaxLine's persistence.
- **`Invoice generated`** — Invoice ID, BillingRun ID (or null if standalone, once the reshape lands), line-item summary, total. Line items are themselves audited at line creation.
- **`TaxLine recorded`** — line amount, Tax Rule version applied, customer tax status at compute time, jurisdiction, computation inputs (taxable amount, rate). The rule version and customer tax status must be the version-as-of-compute-time, not the current version.
- **`ProrationLine recorded`** — proration formula identifier (which of the four mid-cycle shapes ran), original BillingRun reference, partial-period boundaries.
- **`Payment captured`** — payment processor reference, payment method type, captured amount. Payment Pipeline owns this; Compliance subscribes.
- **`CreditMemo issued`** — credit amount, parent Invoice (or null if standalone), reason code (refund / goodwill / pause-credit / downgrade-credit), trigger source (Hannah-initiated, Priya-initiated, system-initiated), Tax Rule version at original Invoice (not current).

Every one of these fields is a distinct audit query. Pinning them at write time, in the audit log, with replay-deterministic identifiers, is the floor.

## The high-risk surfaces

Three places where misstatement is most likely and most damaging.

### The credit-memo flow

The credit-memo flow is high-risk for three independent reasons. First, credit memos are the place where audit trails most often break: a refund issued informally, or a credit applied without an audit reason, or a goodwill credit attached to the wrong period — all of these are common patterns and all of them break reconstruction. Second, credit memos cross tax-rule periods. A refund issued in 2025 against a charge made in 2024 spans two rule periods and demands the original-rule-version computation, not the current-rule computation. Third, the current implementation forces a fake BillingRun, which means the credit memo's audit trail points at a synthetic record that doesn't carry the real evidence.

The reshape the architect proposes (CreditMemo with optional parent Invoice, no required BillingRun) makes the audit trail honest. I support it strongly from the audit-evidence perspective.

### The retroactive rate-change recomputation

Currently, when Hannah edits a line item on an Invoice after generation, tax recomputes against the *current* Tax Rule. If the rate has moved between original generation and edit, the Invoice silently reprices. The audit log records the edit; it does not record that the recomputation used a different rule version.

The fix is the same as the broader rule-versioning recommendation: pin the rule version at original compute time, recompute against the same version on edits, allow recomputation against a new version only when the audit record explicitly captures the version change.

### The Default Assumptions silent flip

A customer record without business details defaults to B2C. The Default Assumptions context records that the fallback ran (or it should — verify in brownfield). The customer remains B2C until business details are captured. The risk: nobody captures the details, and a customer who is in fact a B2B EU customer with a valid VAT number runs as B2C for years.

The audit consequence: every Invoice for that customer charges VAT that under the reverse-charge rules should not have been charged. The seller's VAT return is wrong. The customer's accounts are wrong. The reconciliation fails when the customer or the tax authority asks.

The recommendation: every BillingRun captures, alongside the rule version, the customer tax status at compute time *with a reference to when that status was last confirmed*. A status that's been "B2C-by-default" for more than ninety days without confirmation should trigger a Compliance flag — not a refusal to bill, but a visible signal that the audit chain is incomplete.

## The Compliance overlay's relationship to the cores

The contract I'd argue for: the cores publish events to a Compliance-owned event stream. The Compliance overlay consumes events and writes audit records. The cores do not write directly into the audit log; they write to their own state and emit events.

This is the architect's preferred shape ("subscribe to a published event stream rather than read into core state"). It's right for Compliance for three reasons:

1. **Decoupling.** Core context evolution (renaming a field, splitting an aggregate) does not break the audit log if the published event contract stays stable.
2. **Replayability.** A complete event stream is itself a replay mechanism. If the audit log fails (storage corruption, retention rotation), the cores' event histories can rebuild it.
3. **Observability.** A Compliance overlay that subscribes to events can produce real-time monitoring, not just retrospective audit. Failed VIES validations, Default-Assumptions runs over ninety days, retroactive rate changes — all of these can fire alerts as they happen.

The cost: the cores must commit to a published event vocabulary that Compliance can consume. That vocabulary is a contract; it changes only deliberately. The architect will push back on the contract overhead. I'll push back harder on the cost of not having it. The audit risk of an opaque core is greater than the contract overhead of a published event stream.

## Where I expect to disagree

**With the architect.** They'll want the audit log to consume from a published event stream. So do I. We'll agree on the shape and disagree on the migration cost. They'll push for staging the contract publication after the Invoice / BillingRun reshape; I'll argue for landing them together, because the reshape changes what events are emitted and the audit log needs to subscribe to the new vocabulary, not the old one.

**With the product owner.** They'll want evidence captured behind the scenes; I'll insist some evidence is customer-visible. The Tax Rule version on the Invoice is the obvious case. The Default Assumptions disclosure is a less obvious one — a customer running as B2C-by-default deserves to see, at the next signal point, that they should confirm their business status. The product owner will resist UI surface for a compliance concern; I'll argue the UI surface is the cheapest mitigation against the silent-flip risk.

**With the domain expert.** Mostly aligned. They'll name the evidence; I'll name how it gets pinned. Where we'll diverge: I want generic evidence-record shapes that work for all three jurisdictions; they'll want jurisdiction-specific evidence fields where the rules demand them (VIES validation timestamp, US economic-nexus crossing flag, UK VAT-registration-number). I'll push for a generic shape with jurisdiction-specific extension fields, which is a compromise both can land.

**With user research.** They'll push for evidence surfaces in user vocabulary. I'll push for evidence in audit vocabulary. The compromise: layered surfaces — user-readable on the receipt, audit-readable on the evidence record, with a clean contract between them. The translation layer is a UI concern, not an audit concern.

---

- Vocabulary check: PASS.
- Overlay framing preserved (Compliance does not own business decisions): YES.
- High-risk surfaces named with reason: YES — credit-memo flow (cross-rule-period risk), retroactive rate-change recomputation (silent reprice), Default Assumptions silent flip (long-running B2C-by-default).
- Locked terms count used: 9 of 9.
