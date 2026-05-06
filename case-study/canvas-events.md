# Canvas — Events

> Stage 2a output. The big-picture event timeline as the room ratified it after walking the five OOB positions. Past tense, irreversible, locked vocabulary. The canonical scenario carried through is: customer signs up, runs through trial, converts to paid, hits a mid-cycle plan upgrade triggering proration, BillingRun fires, Invoice generates, Payment captures, partial refund issued as CreditMemo.

## The timeline

Events ordered roughly by time. Where two events fire from different aggregates with no clean ordering relationship, that ambiguity is itself a finding (see [`canvas-hot-spots.md`](./canvas-hot-spots.md)).

### Customer onboarding and registration

- `Plan published` — Plan Catalog. The Plan exists and is sellable. Carries Plan ID, Plan version, price configuration, jurisdiction-specific tax category.
- `Customer registered` — Onboarding → Customer Profile. Identity, address, jurisdiction inferred from address. Tax status: defaults to B2C unless business details captured.
- `Default assumption applied` — Default Assumptions. Explicit event when a customer falls into a fallback (B2C-by-default the most common). The compliance overlay subscribes specifically to this.
- `Customer tax status confirmed` — Onboarding → Customer Profile. The moment business details and a VAT number are captured and validated. Carries: VAT number, jurisdiction, validation source (VIES / HMRC API), validation timestamp. New event the canvas added that the brief did not name.

### Subscription lifecycle

- `Subscription created` — Subscription Lifecycle. Initial state `trialing`. Carries Plan reference, customer reference.
- `Trial period started` — Subscription Lifecycle. Trial-period boundaries set.
- `Trial converted to paid` — Subscription Lifecycle. State transitions to `active`. Subscription is now billable.

### First billing cycle

- `BillingRun started` — Billing Outcome. Trigger source captured (scheduled, manual, API). Billing-period boundaries pinned. Tax Rule version snapshot taken — load-bearing for replay safety.
- `Invoice generated` — Billing Outcome. New Invoice produced for the period. Lines computed in the next two events.
- `TaxLine recorded` — Tax & Proration Tracking. One per taxable line on the Invoice. Pinned: Tax Rule version, customer tax status at compute time, jurisdiction.
- `Payment captured` — Payment Pipeline. Payment processor reference, payment-method type, captured amount.

### Mid-cycle upgrade — the proration trigger

This is one of the three deep-rigour pockets. The brief flags four mid-cycle scenarios — upgrade, downgrade, trial-to-paid, pause/resume — each demanding a slightly different proration shape, with replay-safe tax recomputation against the original Tax Rule version. The canvas walks the upgrade case in full and sketches the other three in [`canvas-hot-spots.md`](./canvas-hot-spots.md).

Walking the upgrade explicitly:

- `Subscription upgrade requested` — Subscription Lifecycle. Customer (or seller on the customer's behalf) requests a change to a higher-priced Plan mid-period.
- `Subscription upgraded` — Subscription Lifecycle. State change recorded; the new Plan reference takes effect from the upgrade timestamp.
- `Proration computed` — Tax & Proration Tracking. The upgrade scenario triggers proration formula `upgrade-credit-and-charge`. The unused portion of the original Plan's billed period generates a credit; the remainder of the period under the new Plan generates a charge.
- `ProrationLine recorded` (credit) — Billing Outcome. The credit for the unused portion. References the original BillingRun that produced the now-credited line.
- `ProrationLine recorded` (charge) — Billing Outcome. The new charge for the remainder of the period under the upgraded Plan.
- `TaxLine recomputed` — Tax & Proration Tracking. Each ProrationLine produces a TaxLine. Critical: the recomputation uses the Tax Rule version that was current at the **original** BillingRun, not the current Tax Rule version. Replay safety demands this.

The downgrade case mirrors upgrade with the sign flipped: a credit for the unused portion of the higher-priced period, a charge for the new lower-priced remainder if any, both computing against the original Tax Rule version. The trial-to-paid case is the simpler one — the trial period itself produced no Invoice (no charge), and the conversion fires the first BillingRun for the Subscription. The pause/resume pair is the most awkward: pause issues a CreditMemo for the unused portion of the paid period (computing against the original rule); resume creates a new BillingRun whose period charges against whatever rule version is current at resume time. If the rule has changed between pause and resume, the audit log captures both rule-version snapshots explicitly.

### Second billing cycle

The next BillingRun fires on schedule. Same shape as the first, with one difference: the billing period for the upgraded Plan covers the full new period (the partial-period adjustment was already booked as ProrationLines on the previous cycle's Invoice).

- `BillingRun started` — Billing Outcome.
- `Invoice generated` — Billing Outcome.
- `TaxLine recorded` — Tax & Proration Tracking.
- `Payment captured` — Payment Pipeline.

### Partial refund — the credit-memo case

The load-bearing case for the storm. Hannah issues a partial refund against an Invoice from an earlier period.

- `CreditMemo issuance requested` — Billing Outcome. Hannah selects an Invoice and a refund amount. Critical: the Invoice may or may not belong to a BillingRun. The current schema requires it to; the canvas argues it should not.
- `CreditMemo issued` — Billing Outcome. New CreditMemo created. Attaches to the parent Invoice. May or may not have a BillingRun reference (under the reshape, it does not require one).
- `TaxLine recorded` (on the CreditMemo) — Tax & Proration Tracking. The refunded tax. Computes against the Tax Rule version of the **original** Invoice, not the current rule. If the rule has changed in the interim, this is the moment the rule-version pinning earns its cost — the refund computes correctly only because the original rule version was preserved.
- `Refund captured` — Payment Pipeline. Money movement. Triggers downstream of the CreditMemo.

### Cross-cutting compliance events

The Compliance overlay subscribes to a published event stream from the cores. It does not own a position on the timeline; it is fed by every event above. The compliance-side events the canvas surfaces (in addition to the cores' published events):

- `Audit evidence pinned` — Compliance overlay. Fires on every cores-published event. Captures the replay-deterministic snapshot.
- `Compliance flag raised` — Compliance overlay. Fires when an audit-completeness condition fails (Default Assumptions running for >90 days without confirmation; VIES validation expired; retroactive rate-change recomputation detected).

## Diagram — sequence-style summary

```mermaid
sequenceDiagram
    participant Onb as Onboarding
    participant CP as Customer Profile
    participant SL as Subscription Lifecycle
    participant BO as Billing Outcome
    participant TPT as Tax &amp; Proration Tracking
    participant TR as Tax Rules
    participant PP as Payment Pipeline
    participant CO as Compliance Overlay

    Onb->>CP: Customer registered
    Note over CP: Default assumption applied (B2C)
    CP->>CO: Default assumption applied
    Onb->>CP: Customer tax status confirmed
    CP->>CO: tax_status updated
    SL->>BO: Subscription created (trialing)
    SL->>BO: Trial converted to paid
    BO->>TR: snapshot Tax Rule version
    BO->>TPT: BillingRun started
    TPT->>TPT: TaxLine recorded
    BO->>PP: Invoice generated
    PP->>BO: Payment captured
    SL->>SL: Subscription upgraded
    SL->>TPT: Proration computed (upgrade)
    TPT->>BO: ProrationLine recorded (credit)
    TPT->>BO: ProrationLine recorded (charge)
    TPT->>TR: read original Tax Rule version
    TPT->>BO: TaxLine recomputed
    BO->>CO: lines published
    Note over BO: Hannah issues partial refund
    BO->>BO: CreditMemo issued
    BO->>TPT: TaxLine on CreditMemo
    TPT->>TR: read original Tax Rule version
    BO->>PP: Refund captured
    BO->>CO: CreditMemo evidence pinned
```

## What the canvas ratified

Three positions converged on the load-bearing claims:

1. **Invoice and BillingRun are distinct concepts.** Confirmed by Product Owner, Architect, Compliance. Domain Expert and User Research did not contradict. The canvas treats them as distinct.
2. **CreditMemo attaches to Invoice (with optional BillingRun), not to BillingRun.** Confirmed by Product Owner, Compliance, User Research. Architect supports with a migration plan. Domain Expert confirms from the audit angle.
3. **Tax Rule version is pinned at compute time on every TaxLine.** Confirmed by Domain Expert and Compliance. Architect agreed with reservations on migration cost. Product Owner agreed with the constraint that the version is exposed on customer-facing surfaces in user-comprehensible language. User Research agreed with the translation-layer caveat.

## What the canvas did not ratify

Three places where the positions did not converge and the canvas made a decision the room did not agree was final:

1. **Whether Tax & Proration Tracking is a peer core or an internal aggregate inside Billing Outcome.** Architect and Domain Expert: peer core. Product Owner and User Research: structurally separate but presented as one customer-facing surface. The canvas keeps it as a peer core; the disagreement is logged.
2. **Whether goodwill credits and partial refunds share a CreditMemo shape with a discriminator, or are two different aggregates.** Product Owner: same shape with discriminator. Compliance: same shape with discriminator, plus distinct evidence-record shapes. Architect: prefer same shape. The canvas goes with same shape, discriminator. Compliance's evidence-shape divergence is captured in the recommendations.
3. **Whether the customer-facing Invoice surface should display the Tax Rule version.** Domain Expert and Compliance: yes. Product Owner: only on the audit-explain surface. User Research: yes, but in user-comprehensible language. The canvas defers; the determination brief carries the question forward.

## What the canvas explicitly did not address

By scope (per `brief/05-rough-specs.md`):

- The payment processor integration shape.
- Dunning logic.
- Multi-tenancy strategy.
- The in-flight Customer / CustomerProfile split.
- Whether to break the monolith into services.

If any of these resurfaces during Stage 2b brownfield assessment as a load-bearing dependency for the reshape, the canvas pauses and the storm reconvenes.

## See also

- [`canvas-context-map.md`](./canvas-context-map.md) — the bounded contexts and their relationships.
- [`canvas-hot-spots.md`](./canvas-hot-spots.md) — where the canvas surfaced contention.
- [`brownfield-assessment.md`](./brownfield-assessment.md) — what the implied codebase says about these events.
