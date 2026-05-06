# 00 — Context

## What SnazzyPay does

SnazzyPay is a multi-tenant subscription-billing platform. Sellers integrate it once, give it their plans and customers, and SnazzyPay handles the rest: schedules, invoices, taxes, payments, refunds, dunning, customer-facing receipts. Sellers range from single-product SaaS shops to mid-market platforms with tiered and metered offerings.

The product has been live for two years. There are 480 paying tenants, the largest twelve of whom contribute 60% of revenue. The smallest tenants are still on the free tier. The product surface includes a hosted checkout, a customer portal, a seller dashboard, a webhook delivery system, and a public API.

## Customers

Sellers serve B2B and B2C end-customers, often the same seller serving both. Geographic spread is roughly 40% US, 35% EU, 15% UK, 10% rest-of-world. Tax computation has to be right in all three primary regions on day one of any new tenant onboarding; this is non-negotiable and has been the source of more support escalations than any other area of the product.

## The team

Six engineers, two product managers, one designer, one finance-ops contact who's effectively a part-time domain expert. The engineering team is split informally: two on subscriptions and lifecycle, two on billing, one on payments, one on platform (auth, multi-tenancy, infrastructure). Tax sits in the gaps; everyone has touched it, no-one owns it.

The team writes Python services behind a TypeScript front-end. The data store is Postgres, with a write-through audit log for compliance evidence. There are no microservices yet — the codebase is a single monolith with package-level boundaries between subscriptions, billing, payments, and customers. The code follows those boundaries some of the time.

## Why we're storming now

A finance-ops escalation surfaced last month that nobody in engineering can resolve cleanly. A SnazzyPay tenant — a SaaS company selling annual contracts — wanted to issue a partial refund to a customer who had downgraded mid-year. The original charge had been a one-off invoice, raised manually by the sales team after a contract negotiation. There was no scheduled BillingRun behind it.

When the finance-ops user tried to issue the credit memo, the system asked her to pick a BillingRun. The dropdown was empty. She couldn't proceed. The workaround the team came up with was to invent a fake BillingRun, attach the credit memo to it, and quietly hope no audit ever asked why a BillingRun existed with a single-line credit memo and no corresponding charges.

The same pattern is now showing up in three other areas: trial-to-paid conversion (which produces an invoice without a BillingRun if the trial was created manually); pause/resume flows (which want to issue a credit memo for the unused portion); and platform-team customer-success goodwill credits (which used to be free-form notes and now need to land on the invoice the customer can see).

The recurring theme: the system encodes a 1:1 relationship between Invoice and BillingRun that the business doesn't actually believe in.

## What this storm is meant to produce

The team needs to settle whether Invoice and BillingRun are one concept or two. If two, where the seam goes and how to migrate. If one, what to call the joint concept and how to model the cases that don't fit (the ad-hoc credit memo, the trial conversion, the goodwill credit).

The storm is meant to produce a canvas the team trusts; a brownfield assessment that says where the canvas and the code disagree; a delta the team can plan around; and a determination that goes to the architecture board.

## What this storm is not meant to produce

It's not meant to redesign tax computation, even though tax shows up everywhere downstream. It's not meant to settle the multi-tenancy strategy. It's not meant to decide whether to break the monolith into services. Those are larger questions; this storm is bounded to billing semantics and the contexts that ratify them.

If the storm surfaces structural issues outside that scope, they get logged in the retro and become input to the next storm. They do not derail this one.
