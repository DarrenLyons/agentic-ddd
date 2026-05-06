# 02 — Competitors

The point of this section is not to plan a market-positioning move. It's to surface the conventions the rest of the market has settled on, so the storm can decide whether to follow them or break with them deliberately.

## The shape of the market

Subscription billing has consolidated around three rough archetypes:

1. **Charge-and-record platforms** (Stripe Billing, Paddle in some configurations, Lemon Squeezy). Tightly coupled to a payments platform. The billing object and the payment intent are siblings. Tax computation is a service the platform calls; rules are versioned by the platform vendor.
2. **Subscription-management platforms** (Chargebee, Recurly, Zuora). Decoupled from the payment processor. They sit upstream of Stripe / Adyen / Braintree and own the subscription lifecycle, the invoice, and the dunning logic. Tax computation is bought from a specialist (Avalara, TaxJar) or built in-house.
3. **Vertical / embedded platforms** (Maxio, Sage Intacct billing modules, NetSuite SuiteBilling). Sold to a specific buyer profile (SaaS finance teams, enterprise ERP installs). Often deeper on revenue recognition and accounting integration than on tax or payments.

SnazzyPay sits in archetype 2: subscription-management platform, payment-processor-agnostic, tax computed in-house with a specialist's rule data underneath.

## What every competitor models the same way

Across all three archetypes, the conventions are settled:

- A subscription has a state machine. States are some flavour of `trialing`, `active`, `past_due`, `paused`, `cancelled`. Transitions are events.
- A billing schedule produces one invoice per period per subscription, with a small set of edge cases (proration, mid-cycle changes, metered overages) producing additional or modified line items.
- An invoice has line items. Tax line items are first-class. Discount and credit line items are first-class.
- A payment attempt is decoupled from the invoice. Failed payments retry on a configurable schedule (dunning).
- Webhooks are the primary integration surface. Event ordering is a known pain point everywhere.

The Subscription state machine and the line-itemed Invoice are not interesting design questions. SnazzyPay agrees with the market on these.

## What competitors model differently

Three places where the market has not converged. Each of these is a candidate divergence point for SnazzyPay.

### BillingRun as a first-class concept

Stripe Billing does not surface a BillingRun. Each invoice has a generation timestamp and a billing-cycle anchor; if you want to ask "what was generated in this run?", you query by timestamp window. Chargebee does surface a BillingRun-like object (they call it a "renewal"), but it's a notification record rather than a structural one — invoices reference subscriptions, not renewals.

SnazzyPay's current schema marries Invoice to BillingRun via a 1:1 NOT NULL FK. This is the most aggressive coupling in the market. Whether it stays that way is a structural question for this storm.

### Credit memos

The market splits roughly two ways. Stripe and Lemon Squeezy treat credit memos as standalone objects that can attach to invoices or stand alone — the credit lives on the customer balance and is consumed by the next invoice. Chargebee and Zuora treat them as line items on a parent invoice, with a strict requirement that they reference an existing invoice line.

SnazzyPay currently leans towards Chargebee's model — credit memos must reference a BillingRun (and through it an invoice). But the actual user need (Hannah's refunds, Priya's goodwill credits) leans towards Stripe's model. This is a vocabulary problem the storm has to settle.

### Tax-rule versioning

Avalara and TaxJar are the two main specialist tax-rule providers. Both maintain versioned rule history; both expose it in their APIs. Whether the platform that consumes their data preserves that versioning is up to the platform.

Chargebee preserves the rule version on the invoice. Stripe stores the computed tax amount but does not store the rule version that produced it (so a 2025 invoice replayed in 2026 against the current rules computes differently). Zuora preserves the rule version selectively, depending on configuration.

SnazzyPay currently behaves like Stripe here — tax is stored as an amount, not as an amount plus the rule version that produced it. This is one of the three deep-rigour pockets the brief's regulatory section opens up.

## What this means for the storm

Two things matter.

First, the storm should not waste time on the settled conventions. Subscription state machine, line-itemed invoice, decoupled payment, webhook integration — all of those are background, not foreground.

Second, the three places where the market hasn't converged are exactly where SnazzyPay needs to make deliberate choices. The Invoice / BillingRun coupling, the credit-memo model, and tax-rule versioning are foreground. The storm should keep them in view throughout.
