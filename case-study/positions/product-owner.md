# Position — Product Owner

> Output of OOB Stage 1 for the Product Owner role. Written from the brief alone, before the canvas. Speaks for the seller-side users (Hannah, Marcus, Priya) and the end-customer (Remi).

## The events I'd expect to see on the canvas

I'm starting from the canonical scenario the brief carries: a customer signs up, runs through a trial, converts to paid, hits a mid-cycle plan upgrade, and at some point gets a partial refund as a credit memo. Walking that, the events I'd expect on the timeline are:

- `Plan published`
- `Customer registered`
- `Subscription created` (in `trialing` state)
- `Trial converted to paid`
- `BillingRun started`
- `Invoice generated`
- `TaxLine recorded`
- `Payment captured`
- `Subscription upgraded` (mid-cycle)
- `ProrationLine recorded`
- `TaxLine recomputed`
- `BillingRun started` (the next one)
- `Invoice generated` (the next one)
- `Payment captured` (the next one)
- `CreditMemo issued` (for the partial refund)

Two things to flag here. First, every "X recorded" event reads like the system noticing something rather than the system doing something — that's deliberate, and it's the bit I'd argue with the architect about. The architect's instinct will be to draw `BillingRun executed` as a single event with internal sub-steps. From the seller-experience perspective, Hannah cares about each of those sub-steps separately, because each is a moment where the system can produce something she has to explain to her CFO. We need them separately on the canvas.

Second, the `CreditMemo issued` event sits at the end of my list, but Hannah's experience is that it should be issuable at any point, against any prior `Invoice generated`, including ones with no scheduled `BillingRun started` ahead of them. If the canvas can't represent a `CreditMemo issued` event without a parent `BillingRun`, the canvas is wrong. That's the load-bearing user-experience claim from this position.

## The contexts I'd argue for

I'm leaning into the brief's three-cores-plus-overlay decomposition with one refinement.

**Subscription Lifecycle.** Owns the customer's standing agreement. State machine, plan changes, pause/resume, cancellation. From the seller's perspective this is a relationship-management surface — what Hannah would call "the customer's account". Outcome: the customer is in a known billing state.

**Billing Outcome.** Owns the customer-visible result of charging. Invoice, CreditMemo, line items, the receipt the customer sees. From the seller's perspective this is the bookkeeping surface — what Hannah and Priya think of as "the books". Outcome: the customer has a record they can recognise and the seller has a record their accountant can audit.

**Tax & Proration Tracking.** Owns the maths and the lines. ProrationLine, TaxLine, the rule version that produced each. From the seller's perspective this is mostly invisible until it's wrong. Outcome: the lines on the invoice add up and the tax is correct.

**Compliance overlay.** Cross-cutting. Watches the cores. Doesn't own a customer-facing surface; surfaces evidence on demand. From the seller's perspective this is "the audit trail" — they don't think about it until they need it.

The refinement is that Billing Outcome and Tax & Proration Tracking are tighter than the brief implies. Hannah and Priya experience them as one surface. The line is on the invoice; the tax is on the line; the proration is on the line. From their perspective the maths and the receipt are the same thing. I'd resist any decomposition that gives them separate surfaces, even where the architecture wants separate aggregates.

## The open questions I want this storm to settle

1. **Does Invoice belong to BillingRun, or stand alone?** Hannah's refund flow says the answer is "stands alone". The current schema disagrees. The canvas needs a position.

2. **What does CreditMemo attach to?** Three candidates: BillingRun (the current model — wrong), Invoice (the natural model — fine for refunds, awkward for goodwill credits), Customer balance (the Stripe model — flexible, but harder to reconcile against an Invoice). Each has a different set of consequences for Hannah, Priya, and Remi.

3. **Are goodwill credits and partial refunds the same shape?** Priya's flow and Hannah's flow look identical in the data; they feel different in the user's head. Priya is rewarding a customer; Hannah is reversing a mistake. The audit trail wants different evidence for each. The data model probably wants the same shape, with a discriminator. The canvas needs to name this.

4. **Where does the rule version live?** The customer-visible invoice almost certainly should carry the rule version (so Remi can read the answer to "why did the tax change?"). The architect will push back; the domain expert will agree with me; the storm needs to settle it.

5. **What's the seam between Subscription Lifecycle and Billing Outcome?** Specifically, does Subscription Lifecycle decide that a BillingRun should fire (the experiential view), or does it just produce a state that BillingRun observes (the structural view)? This affects webhook ordering, which is Marcus's open issue.

## Where I expect to disagree

**With the architect.** They'll push for clean aggregate boundaries; I'll push for surfaces that match what Hannah and Priya already think of as one surface. I expect we'll fight specifically about whether Tax & Proration Tracking is a context that owns customer-facing surfaces or an internal aggregate inside Billing Outcome. My read is that the user experiences them as one; the architect's read will probably be that the consistency boundaries are different and the customer's experience can be served by a thin presentation layer over two contexts.

**With the domain expert.** They'll pull tax-rule versioning to the centre. I agree they're right about replay safety, but I'm less sure that the rule version belongs on the customer-facing invoice in every case. For Remi, who pays £15 a month, the rule version is noise. For Hannah's CFO during an audit, it's the answer to the audit question. The canvas needs to handle both audiences without forcing the rule version onto Remi's receipt unnecessarily.

**With compliance.** They'll want evidence captured at every transition. I want evidence captured at every customer-perceivable transition, which is fewer. The webhook ordering issue Marcus surfaces is a case where the system writes more events than the customer perceives; the audit log might want them all, but the API surface doesn't.

**With user research.** Probably the least friction, because we're both speaking from the user side. I expect the disagreement to be where the user's vocabulary diverges from the locked terms. They'll push for locking terms closer to user language; I'll push for keeping the locked terms closer to the system vocabulary, because the user's language varies by persona and the locked terms have to work across all of them.

## What this storm would have to deliver to settle the conflation

A canvas that names Invoice and BillingRun as distinct concepts. A bounded-context map that places CreditMemo inside Billing Outcome and lets it attach to Invoice without going through BillingRun. A brownfield assessment that catches the FK constraint, the test fixture naming, and the constructor that takes `invoice_id` from inside a `BillingRun` constructor. A delta that names what's load-bearing for the reshape. A determination that says when the migration runs and what the webhook surface does in the meantime.

If the storm produces a canvas that retains the 1:1 BillingRun → Invoice coupling, I will dissent. The user experience will not survive that decision; we'll be in the same conversation in three months over the next pain point that requires a fake BillingRun.

---

- Vocabulary check: PASS — locked terms used; informal "renewal", "credit", "refund" only when quoting users implicitly.
- Bounded-context test applied: YES.
- Past-tense events only: YES.
- Locked terms count used: 9 of 9.
