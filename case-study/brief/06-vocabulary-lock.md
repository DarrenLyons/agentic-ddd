# 06 — Vocabulary lock

The canonical term list. Before the OOB stage starts, every role agent is loaded with this vocabulary. During the in-harness stage, every facilitator and participant uses these terms exactly. Drift — informal synonyms, abbreviated forms, made-up tokens — gets caught at Stage 0 and corrected before drafting continues.

The list is not a glossary. It is a contract. Each entry says what the term names, what it does not name, and where the term is anchored in the codebase or the brief. Where two team members would otherwise reach for different words for the same thing, the list picks one and freezes the rest.

## Locked terms

### Subscription

The customer's standing agreement to be billed for a Plan on a recurring schedule. Lives in `services/subscriptions/lifecycle.py`. State machine: `trialing` → `active` → (`paused` | `past_due` | `cancelled`).

Names: a contractual relationship and its state.
Does not name: the act of charging the customer (that's a BillingRun), the customer-facing record of the charge (that's an Invoice).

### BillingRun

A scheduled or ad-hoc execution that produces zero or more Invoices for a tenant. Lives in `services/billing/runs.py`. May be triggered by a schedule, by a manual action, or by a system event.

Names: an execution. The act of producing invoices.
Does not name: the resulting invoice. Currently the schema says BillingRun and Invoice are 1:1; the storm is testing that.

### Invoice

A customer-facing record of charges, taxes, and credits for a billing period. Lives in `services/billing/invoices.py`. Has line items (charge lines, tax lines, proration lines, credit lines).

Names: the artefact the customer sees and the seller's books reference.
Does not name: the system action that produced it (that's a BillingRun).

### CreditMemo

A customer-facing record that reverses or partially reverses an Invoice. Lives in `services/billing/credit_memos.py`. Currently must reference a BillingRun (the bug); should reference an Invoice or stand alone (the fix).

Names: a reversal or partial reversal.
Does not name: a discount applied prospectively (that's a discount line on an Invoice), a refund of money already collected (that's a Payment-pipeline concern that's downstream of CreditMemo).

### ProrationLine

A line item produced by a mid-cycle change, representing a partial-period adjustment. Lives in `lib/tax/proration.py`. Generated whenever a Subscription changes mid-period (upgrade, downgrade, trial-to-paid, pause, resume).

Names: the line on the invoice that captures the adjustment.
Does not name: the proration computation itself (that's logic in `lib/tax/proration.py`), the resulting tax recomputation (that produces a TaxLine).

### TaxLine

A line item representing tax owed on a charge, computed under a specific Tax Rule version. Lives in `lib/tax/computation.py`. The rule version that produced the line should be stamped on the line — currently it isn't, which is one of the recommendations.

Names: the tax line on the invoice.
Does not name: the rule that produced it (that's a Tax Rule), the act of computing it (that's logic in Tax Computation).

### Plan

A sellable price configuration. Lives in `services/subscriptions/plans.py`. May be monthly, annual, or metered with tiers.

Names: the configurable price.
Does not name: the act of subscribing to it (that's Subscription), the act of billing under it (that's BillingRun).

### Customer

A billable party with identity, address, tax status, and a profile. Lives in `services/customers/profile.py`. Carries the `tax_status` flag (B2B with valid VAT number vs B2C) that drives Tax Computation behaviour.

Names: the billable counterpart.
Does not name: the seller's tenant on the SnazzyPay platform (that's Tenant — out of scope for this storm).

### Tax Rule

A versioned rule that determines how tax is computed for a (jurisdiction, customer-status, product) tuple. Lives in `lib/tax/rules.py`. Should be a versioned canonical record; currently isn't.

Names: the rule that drives a TaxLine's amount.
Does not name: the resulting line (that's a TaxLine), the computation logic (that's Tax Computation).

## Tokens that are explicitly out

The following surface in informal team conversation and must be normalised to the locked terms above whenever they appear.

- **"refund"** → use `CreditMemo` for the customer-visible record, and qualify with "Payment-pipeline refund" if the actual money movement is meant.
- **"renewal"** → use `BillingRun` for the system action; the customer-visible event is "the next Invoice".
- **"charge"** → use `Invoice` for the record, `BillingRun` for the action that produced it.
- **"period"** → if it means the time window, use "billing period". If it means the BillingRun, use BillingRun.
- **"voucher" / "credit" / "rebate"** → all of these are CreditMemo. Pick one: CreditMemo.
- **"subscription change" / "modification" / "upgrade"** → use the explicit transition (`upgrade` / `downgrade` / `pause` / `resume` / `convert-trial`) and let the noun stay Subscription.

## Why this list is short

The brief deliberately does not lock every term in sight. Plan Catalog, Default Assumptions, Onboarding, Compliance overlay — those are context names. Tenant, Seller — those are platform-level concepts that don't shape the storm. The list above is the set of terms whose informal use has been a source of confusion; locking them is the cheap, high-value act before the canvas starts.
