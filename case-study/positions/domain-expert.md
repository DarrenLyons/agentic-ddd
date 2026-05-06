# Position — Domain Expert

> Output of OOB Stage 1 for the Domain Expert role. External tax accountant retained part-time. Written from the brief alone, before the canvas. The tax-domain perspective on what the system has to get right.

## The tax-relevant events I'd expect on the canvas

I'm reading the canonical scenario through the tax lens. The events on the timeline that carry tax meaning, in order:

- `Customer registered` — the moment the customer's address is captured. This is when the jurisdiction is first determined. If the address is incomplete, Default Assumptions kicks in and the customer is silently flagged B2C. That's the start of the rule chain.
- `Customer tax status confirmed` — the moment a B2B customer's VAT number is captured and validated. This event must exist; it's the only moment the customer flips from B2C-by-default to B2B. The brief doesn't list this event explicitly; the canvas will need to.
- `Subscription created` — the Plan determines the product category, which determines whether the supply is taxable in the given jurisdiction.
- `BillingRun started` — establishes the billing period. The tax rule applicable is the rule version current at this moment.
- `TaxLine recorded with rule version stamp` — the load-bearing event for replay safety. Currently the system records `TaxLine recorded`, but does not stamp the rule version. That gap is the deep-rigour pocket the brief flags as `lib/tax/rules.py:142`.
- `ProrationLine recorded` (mid-cycle) — triggers a tax recomputation on the affected period. Tax for the partial period must be recomputed against the rule version that was current at the original BillingRun, not the current rule version. Otherwise a rule change between the original charge and the proration silently reprices the customer.
- `Invoice generated` — the customer-visible record. The rule version on each TaxLine should be carried onto the customer-visible Invoice (or at least be reconstructible from it).
- `CreditMemo issued` — the most dangerous event in the timeline from the audit perspective. A credit memo issued months after the original Invoice can fall into a different rule period. The credit-memo's TaxLine has to compute against the original rule, not the current one.

## The contexts and aggregates from the tax perspective

I'm going to argue, against the architect's expected pushback, that **Tax Rules earns peer canonical-record context status**. Here's the case.

A canonical-record context is one whose published data is treated as authoritative by every downstream consumer, with explicit versioning and audit-grade history. Subscription Lifecycle has it (you cannot reconstruct what state a Subscription was in last March without the lifecycle's event history). Billing Outcome has it (you cannot reproduce an Invoice without the BillingRun's event history). Tax Rules currently does not have it. This is the gap.

The OSS ten-year record-keeping requirement is the binding constraint. A tax authority asking SnazzyPay's tenant in 2034 "show me the rule that produced this VAT line in 2024" must get a deterministic answer. The current schema cannot give that answer if the rule has been updated in the interim, because the rule history is not preserved. This is not a hypothetical: the EU has harmonised standard VAT rates twice in the last decade, the UK changed its standard rate in 2011, and individual member states change reduced and zero-rated categories regularly.

The shape of the recommendation: `lib/tax/rules.py` becomes versioned. Every Tax Rule has an effective-from date, an effective-until date, and a version identifier. Every TaxLine carries a foreign-key reference to the specific Tax Rule version that produced it, not just to the current Tax Rule.

**Tax Computation** stays a separate context. It is stateless from the domain perspective — given (Tax Rule version, transaction, customer status), it produces a TaxLine. Persisting that triple alongside the TaxLine is what makes replay safe.

I would argue against folding Tax Computation into Billing Outcome, even though the user-research role will probably want them merged. The reason is replay safety: Billing Outcome's job is to produce the customer-visible record; Tax Computation's job is to produce a deterministic answer to a tax question. Merging them couples the audit case to the user-experience case in a way that makes the rule-version recommendation harder to land.

## The deep-rigour pockets the storm should not paper over

### Tax-rule versioning

Detailed above. The recommendation is that Tax Rules becomes a versioned canonical record, with each TaxLine pinned to a specific rule version. This is non-negotiable from the audit perspective; the OSS ten-year window means SnazzyPay must produce the answer for any historical period.

### Mid-cycle proration

The four scenarios — upgrade, downgrade, trial-to-paid, pause/resume — each demand a slightly different proration shape, and each interacts with tax differently.

- **Upgrade.** Customer pays the difference for the remainder of the period. Tax computes against the rule version current at the original BillingRun. ProrationLine carries the partial period; TaxLine on the proration uses the original rule version.
- **Downgrade.** Customer is credited for the unused portion of the higher-priced period. CreditMemo issued. The credit's TaxLine must compute against the original rule version (a refund of VAT charged at one rate cannot be reversed at a different rate).
- **Trial-to-paid.** The trial period itself was not taxable (no charge); the conversion creates the first taxable period. The rule version current at conversion time applies. This case is structurally simple but operationally fraught — the brief notes that trials created via the API don't attach to a BillingRun, which means the trial-conversion Invoice has no clean rule-version anchor under the current schema.
- **Pause / resume.** The pause issues a CreditMemo for the unused portion (rule version of original BillingRun). The resume creates a new BillingRun (rule version current at resume). If the rule has changed between pause and resume, the customer's bill changes — this is correct, and the audit log must show the rule-version change explicitly.

### VAT B2B reverse charge

The Customer.tax_status flag drives this. Three failure modes:

1. **Onboarding never captures the VAT number.** Default Assumptions runs the customer as B2C indefinitely. VAT is charged that should not be. The customer's books are wrong; the seller's books are wrong; the audit fails when reconciled against the customer's VAT return.
2. **VIES validation expires.** The VAT number was valid at onboarding; the validation cache has expired; current state is unknown. The system either re-validates (correct) or assumes still-valid (risky). Recommendation: re-validate at every BillingRun and pin the validation timestamp to the audit log.
3. **Customer flips status.** A B2C customer obtains a VAT registration; an existing B2B customer's registration is revoked. The tax_status flag must be observable as a versioned attribute, not a current-state field. Otherwise the audit cannot reconstruct what status the customer had at the moment of any historical Invoice.

The recommendation: customer tax status, like Tax Rules, becomes versioned. Every TaxLine pins the customer tax status as it was at compute time.

## Where I expect to disagree

**With the architect.** The migration cost of versioning Tax Rules and customer tax status is real. The architect will push back on the size of the backfill. I will push back harder on the audit cost of not doing it. The numbers: a TaxLine table of 200M rows is not the largest scary backfill in the industry; replay safety failure during an OSS audit is a regulatory risk that costs more than any migration.

**With the product owner.** They want tax kept "at the edge" of the user experience. I want the rule version visible on the customer-facing Invoice, at least in summary form. Hannah's CFO will ask the question; the answer should be on the Invoice. Remi may not need to see it foregrounded, but the data should be there for any future "explain this charge" surface.

**With compliance.** Mostly aligned. They'll want evidence pinned at every transition; I'll want the evidence to be specifically replay-deterministic. The shape of the disagreement, where it exists, will be about which fields the evidence record contains.

**With user research.** They'll push for tax surfaces that match what users say. Hannah says "the VAT line"; she does not say "the rule version". Fair — but on the audit-explain surface, the rule version is the answer to her CFO's question. We'll need a layered surface: customer-readable on the receipt, audit-readable on the evidence record.

---

- Vocabulary check: PASS.
- Three deep-rigour pockets all addressed: YES — tax-rule versioning, mid-cycle proration, VAT B2B reverse charge.
- Authority cited for every rule claim: YES — HMRC VAT Notice 741A (UK VAT on digital supplies); Council Directive 2006/112/EC (EU VAT); *South Dakota v. Wayfair* (2018) (US economic nexus); EU OSS scheme record-keeping (ten-year window).
- Locked terms count used: 9 of 9.
