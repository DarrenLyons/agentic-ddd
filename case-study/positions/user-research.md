# Position — User Research

> Output of OOB Stage 1 for the User Research role. Drawing on interview notes with Hannah and Priya, observation notes from Marcus, and receipt-comprehension transcripts for Remi-shaped users. Written from the brief alone, before the canvas.

## The user-language map

For each locked term in `brief/06-vocabulary-lock.md`, the user-side vocabulary I observed:

**Subscription.** Hannah says "the customer's account" or "the contract". Marcus says "subscription" — he's read the API docs and the locked term has stuck. Priya says "the relationship". Remi says "my membership" or "my plan". The locked term carries acceptably for the dashboard surface; on the customer-facing receipt, "membership" or "plan" would land better.

**BillingRun.** Hannah says "the renewal" or "the run". Marcus says "the billing run" once he's been corrected; before correction he says "the cron" or "the cycle". Priya doesn't say it at all — she doesn't see the BillingRun, only the consequences. Remi has never heard the term. The locked term is internally precise and externally opaque. This is fine, because BillingRun is a system concept, not a customer-facing one. The risk is that the team brings the locked term into the seller dashboard, where Hannah will translate it back to "the renewal" anyway.

**Invoice.** Hannah says "the bill" or "the invoice"; both, interchangeably. Priya says "the invoice". Remi says "my receipt" — and Remi will not transition to "invoice" easily. The locked term is fine internally and on the seller dashboard; on the customer-facing receipt, "receipt" is what the customer recognises. The translation layer matters.

**CreditMemo.** Hannah says "the credit" or "the credit note" depending on whether she's thinking of it as accounting (note) or as customer-facing (credit). Priya says "the credit". Remi sees it as "the refund" — and "the refund" in Remi's head is the money returning to their card, not the line item that explains the return. The semantic gap between CreditMemo and "refund" matters: a CreditMemo can exist without money having moved (a goodwill credit applied against a future Invoice, never paid out). The user vocabulary doesn't distinguish; the system has to.

**ProrationLine.** Hannah says "the partial-period adjustment". Priya doesn't see it. Remi sees "the discount" or "the partial charge" depending on whether the proration is a credit or a debit. The locked term is internally precise; the customer-facing surface needs at least two different translations.

**TaxLine.** Hannah says "the VAT line" or "the sales tax line" depending on jurisdiction. Priya says "the tax". Remi sees "Tax" or "VAT" or "Sales tax" on the receipt, depending on locale. The locked term works internally; the customer-facing label is jurisdiction-specific and the receipt template handles it already.

**Plan.** Hannah and Marcus say "plan". Priya says "tier" or "plan" interchangeably. Remi says "my membership" or "my plan". Locked term lands well externally.

**Customer.** All sellers say "customer". Remi says "me", or "my account". The customer-facing surface uses second-person ("your account", "your subscription") rather than the locked term. Internal use is fine.

**Tax Rule.** Hannah says "the rate" or "the rule". Priya doesn't see it. Marcus says "tax configuration". Remi has never heard the term. The locked term is internally precise. On the customer-facing surface, the rule version (per the domain expert's recommendation) would surface as "calculated using rates effective from [date]" — which is a translation the receipt template can carry.

The summary: the locked terms are internally usable. On customer-facing surfaces, three of the nine demand explicit translation: BillingRun (suppressed), CreditMemo (split into "refund" and "credit"), and TaxLine (jurisdiction-localised label). The translation layer is a UI concern, but the canvas needs to acknowledge it.

## The friction events

Walking the canonical scenario from each persona's perspective.

### Hannah — Finance Operations Lead

The credit-memo workaround is the headline. Hannah hits friction at the moment she tries to issue a partial refund and the dropdown asks her to pick a BillingRun. From her notes: "I had no run. The bill was a one-off. I asked the engineer; he said make a fake run. I made a fake run." That moment — the system asking a question she cannot answer — is the user-experience expression of the Invoice / BillingRun conflation. The canvas has to make this representable.

Secondary friction: the line-item edit. Hannah sometimes edits a line item after Invoice generation and before Payment. She has learnt that this can change the tax. She has learnt to delete and re-create instead. From her notes: "I don't trust the edit. I make a new bill." This is the retroactive-rate-change problem in user terms.

Tertiary friction: the trial-conversion oddity. Hannah sees an Invoice on a Customer's account that she didn't create, attached to a BillingRun she doesn't recognise. The conversion ran via the API; the BillingRun is the synthetic `trial_conversion` record. From her notes: "I had to ask why this run existed. I thought we'd been double-charging."

### Priya — VP of Customer Success

Priya's flow is operationally smooth and structurally wrong. She types an amount, picks a customer, clicks "issue credit". The credit appears. From her perspective, no friction. From observation: the credit ends up attached to the most recent BillingRun for that customer's subscription. If the customer is mid-trial with no scheduled BillingRun, the credit attaches to a fake BillingRun that the system creates on her behalf.

The friction here is hidden. Priya doesn't see it. The next person who sees it is Hannah, three months later, when she's reconciling the seller's books and notices a BillingRun with one credit-memo line and no underlying charges. Hannah's note from one of those moments: "I asked Priya about this run. She said she'd never seen it. We figured out it was hers."

The user-research read: Priya's clean UX is built on top of a model the rest of the system has to work around. The reshape would not change Priya's flow at all; it would clean up Hannah's downstream confusion.

### Marcus — Engineering Manager building on the API

Marcus's friction is webhook ordering. The `subscription.updated` event for a mid-cycle upgrade arrives after the `invoice.created` event for the resulting BillingRun's Invoice, in roughly 3% of cases. His integration assumes the subscription has settled before the invoice fires. The race condition causes UI flicker on his end-customer's dashboard.

From the user-research perspective, Marcus's friction is a symptom of the conflation. The events come from different aggregates; the aggregates don't have a clean ordering relationship; the race is the structural ambiguity surfacing. The canvas should name this.

### Remi — End-customer

Remi's friction is mostly absent in the canonical scenario, with one exception: the post-upgrade receipt. When a mid-cycle upgrade fires, Remi gets a receipt with a ProrationLine (a partial-period adjustment) and a recomputed TaxLine. From the receipt-comprehension transcripts, this combination is the single most-asked-about line on customer-facing receipts. Sample question, paraphrased from transcripts: "Why is the tax different from last month? What's this 'pro-rated' line?"

The receipt is correct; the comprehension is poor. The reshape doesn't fix this directly, but a clean canvas that names the proration scenarios explicitly gives the receipt template room to explain them better.

## The contexts the experience implies

From the user-experience perspective, the seams I'd draw are mostly aligned with the brief's three cores plus overlay, with two refinements.

**Subscription Lifecycle and Billing Outcome are perceptually distinct.** Hannah and Priya experience them as different surfaces. Subscription Lifecycle is "the customer's account" — the relationship, the state, the plan. Billing Outcome is "the books" — the invoices, the credits, the receipts. The canvas should respect this. The product owner's instinct to merge Tax & Proration Tracking into Billing Outcome is a separate question and one I'd partly support — see below.

**Tax & Proration Tracking is perceptually invisible until it's wrong.** Hannah sees ProrationLine and TaxLine as line items on the Invoice; she doesn't see them as a separate context. Priya doesn't see them at all. Remi sees them as labelled lines on the receipt. From the user-experience perspective, the boundary between Billing Outcome and Tax & Proration Tracking is invisible. The architect's structural argument for keeping them separate is fine; the canvas should make clear that the user-facing surface presents them as one.

**Compliance overlay is right.** It's invisible to all four personas in the canonical scenario, and it should stay that way until something goes wrong. The exception is the Default Assumptions disclosure — a customer running as B2C-by-default for ninety days deserves a visible nudge to confirm their business status. That's a Compliance-driven user-experience surface.

## Where I expect to disagree

**With the architect.** They'll draw boundaries on aggregate consistency. I'll draw them on user-perceivable seams. We'll agree on Subscription Lifecycle vs Billing Outcome (both perceptually and structurally distinct). We'll diverge on Billing Outcome vs Tax & Proration Tracking (perceptually one, structurally two). The compromise I'd push for: structurally separate, with a published contract that lets the user-facing surface present them as one.

**With the product owner.** Mostly aligned. The disagreement, where it exists, is about how aggressively to push user-language onto the locked-term list. I think three locked terms (BillingRun, CreditMemo, TaxLine) demand an explicit translation policy on customer-facing surfaces. The product owner will treat that as a UI concern; I want it named on the canvas.

**With the domain expert.** They want the rule version visible on customer-facing Invoices. I support this in principle; I want it visible in user-comprehensible language ("calculated using rates effective from [date]"), not as a raw rule-version identifier. The translation layer matters.

**With compliance.** They'll insist on evidence captured at every transition. I want some of that evidence customer-visible — specifically the Default Assumptions disclosure, which is a Compliance signal that has user-experience consequences if left invisible. We'll agree on the layered-surface compromise; I'll push for the customer-side layer to actually exist as a visible nudge, not just as a back-end record.

---

- Vocabulary check: PASS — locked terms used in own writing; user quotations carry user vocabulary as observed.
- User-language map covers every locked term: YES.
- Friction events named per persona: YES — Hannah (credit-memo workaround, line-item edit, trial conversion), Priya (hidden friction in fake BillingRun), Marcus (webhook race), Remi (post-upgrade receipt comprehension).
- Locked terms count used: 9 of 9.
