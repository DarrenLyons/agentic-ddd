# 05 — Rough specs

The intended shape, written by the team before the storm. Treat it as a working hypothesis. The storm's first job is to test it; the canvas may contradict it.

## Scope

This storm covers billing semantics: Subscription, BillingRun, Invoice, CreditMemo, ProrationLine, TaxLine, and the contexts that own them. It does not cover the payment pipeline beyond the seam between Billing Outcome and Payment Pipeline; it does not cover dunning beyond noting where dunning hooks into the lifecycle.

## What the team thinks the model is

Going into the storm, the team's working diagram looks roughly like this:

```
Subscription ── 1:N ──> BillingRun ── 1:1 ──> Invoice ── 1:N ──> Line items
                                                            └──> TaxLines
                                                            └──> ProrationLines
                                                            └──> CreditMemos (current — disputed)
```

Every BillingRun produces exactly one Invoice. Every Invoice belongs to exactly one BillingRun. Credit memos hang off invoices, which means they implicitly hang off BillingRuns. Tax lines and proration lines are line items on the invoice.

The team is no longer confident this is right. The storm exists because the experienced reality contradicts the diagram in three places (ad-hoc credit memos, trial conversions, goodwill credits). The hypothesis the storm will probably ratify is that the BillingRun → Invoice 1:1 is wrong and the relationship is closer to "BillingRun produces zero or many Invoices, Invoice can exist without a BillingRun".

## What the team wants the storm to deliver

A canvas that names the cores. The hypothesis is three: Subscription Lifecycle (structural), Billing Outcome (experiential), Tax & Proration Tracking (correctness). The storm tests this; the canvas decides.

A bounded-context map that shows where the seams live. The supporting contexts (Tax Computation, Tax Rules, Payment Pipeline, Customer Profile, Plan Catalog, Default Assumptions, Onboarding) need to be placed and their upstream-downstream relationships drawn.

A brownfield assessment that says where the canvas and the implementation diverge. The deltas land here. The team's prior is that the brownfield will catch the Invoice / BillingRun conflation as encoded in the schema; further deltas may surface.

A determination that says what to do next. Not a complete redesign — that's a year of work. A scoped, plausibly tractable set of changes that brings the implementation into alignment with the canvas, ordered by risk and dependency.

## Constraints the storm has to respect

### Multi-tenancy

Every aggregate carries a `tenant_id`. The reshape cannot break tenant isolation. Any new join or new constraint has to extend or preserve the tenant boundary.

### Compliance evidence

Every billing decision (rule applied, proration computed, credit issued, payment attempted, refund processed) writes to the audit log via `services/compliance/audit_log.py`. The reshape cannot reduce evidence. If the canvas argues for a new aggregate, that aggregate has to write the same shape of evidence.

### Tax-rule version preservation

A historical invoice replayed at any point in the OSS ten-year window must compute the same tax. Currently it doesn't, because Tax Rules don't carry version stamps on the lines they produced. The storm is expected to surface this and the recommendations are expected to address it.

### Webhook stability

Existing tenants depend on the existing webhook event names and payload shapes. The reshape can add new events but cannot remove or rename existing ones inside this storm's scope. A v2 of the webhook surface is a separate piece of work.

### No breaking schema migrations in flight

The team is mid-way through a separate migration that splits the `Customer` table into `Customer` and `CustomerProfile`. The storm's recommendations cannot land schema changes that conflict with the in-flight migration. They can land changes that follow it; the storm needs to understand the sequence.

## Constraints the storm explicitly does not respect

### The current schema's 1:1 Invoice ↔ BillingRun FK

Up for discussion. The storm is allowed to recommend changing it.

### The current credit-memo attachment to BillingRun

Up for discussion. The storm is allowed to recommend reattaching it (to invoice, to subscription, or as a standalone customer-balance entity).

### The current tax-rule lookup pattern

Up for discussion. Recommending that Tax Rules become a versioned canonical record is on the table.

## Out of scope

- Any change to the payment-processor integration.
- Any change to dunning logic.
- Any change to the seller dashboard's UI.
- Any change to multi-tenancy strategy.
- Any change to the in-flight Customer / CustomerProfile split.
- Any decision about breaking the monolith into services. The architecture board may take this up after the storm; the storm itself does not.

## Deliverables the storm produces

The artefacts in this directory. In order of production:

1. The five OOB role positions (`positions/*.md`).
2. The three canvases (`canvas-events.md`, `canvas-context-map.md`, `canvas-hot-spots.md`).
3. The brownfield assessment (`brownfield-assessment.md`).
4. The delta (`delta.md`).
5. The recommendations (`recommendations.md`).
6. The strategic-determination brief (`strategic-determination-brief.md`).
7. The framing ADR (`framing-adr.md`).
8. The retro (`retro.md`).

The architecture board reads the strategic-determination brief and the framing ADR. The engineering team plans against the delta and the recommendations. Future storms read the retro.

## A note on certainty

The rough specs are rough on purpose. If the team had a confident model, the storm would be a waste of time. Going in with a hypothesis the storm is meant to test is the point; coming out with a position more confident than what went in is the deliverable.
