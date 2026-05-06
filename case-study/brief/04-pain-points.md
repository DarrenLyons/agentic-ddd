# 04 — Pain points

What the team complains about when they're not in formal review meetings. Drawn from retro notes, support escalations, and three rounds of one-on-ones the engineering manager ran in the last quarter.

## The credit-memo loop

The escalation that triggered the storm. Hannah's partial-refund flow failed because the system demanded a BillingRun she didn't have. The workaround was a fake BillingRun with a single credit-memo line item. The team has now spotted the same shape in three other places — trial-to-paid conversion, pause/resume crediting, customer-success goodwill credits — and is creating fake BillingRuns with increasing frequency.

The failure mode is not loud. The fake BillingRuns work. The audit log records them. The customer's invoice shows the credit. But the team knows the data is wrong, and every new feature that touches credit memos has to navigate the conflation. The cost is paid in slowed velocity and quietly accumulating tech debt rather than visible bugs.

## Webhook ordering

Marcus's escalation. SnazzyPay emits `subscription.updated`, `billing_run.completed`, and `invoice.created` webhooks for the same logical event chain. The current implementation emits them in the order the underlying writes happen, which is not always the order the customer's integration expects.

The bug surfaces when a tenant builds a UI on top of SnazzyPay primitives that expects `invoice.created` only after `subscription.updated` has settled. Race conditions cause occasional UI flicker; harder cases cause the tenant's downstream system to act on stale subscription state.

The team has patched this twice. Both patches narrowed the race; neither closed it. The architect's read is that the fix is structural — the events emit from different aggregates that don't have a clean ordering relationship — and that the storm's reshape may make the ordering question tractable.

## Tax recomputation on edits

Hannah's secondary pain. Sometimes she edits a line item on an invoice after it's been generated but before the customer has paid. The current system recomputes tax when she does this, which is correct in most cases. In some cases the recomputation uses the *current* tax rules, even when the original invoice was generated against an earlier rule set. If a rate has changed in the interim, the edit silently reprices the entire invoice.

The finance-ops team has learnt to avoid editing line items. The official guidance from SnazzyPay's customer success is "delete and re-create", which loses the audit trail for the original line. This is a workaround layered on a workaround.

The architect knows that this is the same root cause as the broader tax-rule-versioning problem. Fixing it requires Tax Rules to behave like a versioned record — which is the recommendation the storm's working towards.

## Trial-to-paid conversions

When a customer's trial expires and converts, the system creates an invoice. If the trial was created via the standard flow, the invoice attaches to the first scheduled BillingRun for the subscription. If the trial was created via the API by a tenant building their own checkout (Marcus's pattern), the invoice doesn't attach to any BillingRun — it's a one-off. The system handles this by inventing a BillingRun with `type: 'trial_conversion'` and a runtime of zero.

The fake BillingRun pattern returns. Same shape; different surface.

## Goodwill credits

Priya's flow. She types an amount, picks a customer, and clicks "issue credit". The system attaches the credit to the most recent BillingRun for that customer's subscription, regardless of whether the credit logically relates to that run. If the customer hasn't been billed yet (a new trial customer, for example), the system invents a BillingRun.

Priya doesn't know any of this. Her UX is fine. The internal model is wrong.

## Pause / resume

A subscription that pauses mid-cycle should generate a credit memo for the unused portion of the paid period. The credit-memo generation works. It attaches the credit memo to the BillingRun that originally produced the invoice. So far so good. The problem comes when the subscription resumes and the next BillingRun runs: the resume's proration logic has to read the pause's credit memo to compute the resumed period's charge, but the credit memo lives in the *previous* BillingRun's tree. The query is awkward and expensive; the implementation has been rewritten twice.

This is one of the cases where the BillingRun-anchored credit memo is genuinely structural. The pause-credit belongs to the period, not to the original BillingRun. Re-modelling the credit memo to attach to the period (or to the invoice it credits, with the invoice no longer being a child of a BillingRun) would simplify it.

## Onboarding data quality

The Default Assumptions context exists because customer profiles arrive incomplete. Sellers integrate SnazzyPay and start sending traffic before they've built a clean onboarding flow. SnazzyPay falls back to assuming B2C until business details are captured. The fallback is sometimes never overridden; the team has seen accounts that have run for a year as B2C and were always meant to be B2B with a valid VAT number.

The Default Assumptions context is a liability around the VAT reverse-charge case specifically. A B2B customer who's silently flagged B2C will be charged VAT they shouldn't be charged. The seller's account ledger ends up wrong, the customer queries the invoice, and the seller is left explaining a mistake they made via SnazzyPay's defaults.

## What this list adds up to

Most of the pain traces back to two structural questions: whether Invoice belongs to BillingRun, and whether tax rules are versioned. The storm cannot fix everything in this list. It can answer those two questions clearly, surface the consequences for the contexts around them, and produce a determination the team can plan against.

Everything else — the webhook race, the trial-conversion oddity, the pause-resume awkwardness, the Default Assumptions liability — is downstream of those two questions or is left for a follow-up storm.
