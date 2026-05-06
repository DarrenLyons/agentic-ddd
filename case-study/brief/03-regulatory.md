# 03 — Regulatory

Tax sits in every billing decision SnazzyPay makes. This section is the deepest of the brief because the storm cannot settle the Invoice / BillingRun reshape without taking a position on what tax computation needs from the surrounding contexts.

Three jurisdictions matter: the UK, the EU, the US. Each has a distinct shape. SnazzyPay must compute correctly in all three on day one of any new tenant onboarding, and must replay correctly when a historical invoice is reissued or a credit memo is raised against a charge from an earlier rule period.

## UK VAT on SaaS

The UK applies VAT to digital services sold to UK customers. The standard rate is 20%; reduced rates apply to a narrow set of categories that are mostly not relevant to SaaS. The seller-of-record decision determines who collects: if SnazzyPay's tenant is the seller of record (the common case), the tenant's VAT registration drives the rate.

Two consequences for SnazzyPay's model. First, the tenant's UK VAT-registration status is a seller-level attribute, not a customer-level one. A non-VAT-registered seller cannot charge VAT, even if the customer is a VAT-paying UK consumer. The product configuration must capture this, and the Tax Computation context must read it.

Second, the B2B reverse-charge mechanism applies when a UK seller ships a digital service to a B2B customer in another country with a valid VAT registration. The seller does not charge VAT; the customer accounts for it under their own jurisdiction. The condition turns on the customer's tax status, which depends on their VAT number being captured correctly during onboarding. The reverse-charge logic is one of the three deep-rigour pockets this brief flags.

Authority: HMRC VAT Notice 741A (place of supply of services) and HMRC VAT Notice 700 (the VAT guide) are the controlling references. Rates and rules change rarely but do change — the standard rate moved from 17.5% to 20% in 2011, and any future change would expose SnazzyPay's lack of rule-version stamping immediately.

## EU VAT — MOSS / OSS

The EU operates a Mini One Stop Shop (MOSS) for digital-service VAT collection across member states, now superseded for most cases by the broader One Stop Shop (OSS) scheme since July 2021. The principle is the same: a seller registered for OSS in one EU member state can collect VAT for sales into all other member states, file a single quarterly return, and the host state distributes the receipts.

For SnazzyPay this means three things.

First, the customer's location determines the VAT rate, not the seller's. A French SaaS seller selling to a German B2C customer charges German VAT (19%), not French VAT (20%). The storm's Tax Computation context must read the customer's address and apply the destination-country rate.

Second, the B2B reverse-charge mechanism applies inside the EU as well. A German seller shipping a digital service to a French B2B customer with a valid VAT number does not charge VAT; the French customer self-accounts. This is the same `Customer.tax_status` condition that drives the UK reverse charge, with the additional requirement that the VAT number be validated against VIES (the EU's VAT Information Exchange System). VIES validation is a runtime concern; cached validations expire.

Third, OSS imposes record-keeping requirements. The seller (and by extension SnazzyPay, as the platform that produced the records) must keep VAT-relevant data for ten years and produce it on demand for audits. This is a hard requirement on the Compliance overlay: the rule version that produced each tax line must be reconstructible at any point inside the ten-year window.

Authority: Council Directive 2006/112/EC (the VAT Directive), as amended; the OSS scheme guidance published by the European Commission; member-state implementations. Rates change frequently — Hungary's 27% standard rate, Luxembourg's 17%, the periodic harmonisation efforts. SnazzyPay needs rule history, not just current rules.

## US sales tax — economic-nexus thresholds

The US is structurally different. Sales tax is a state-level (and often city-level) responsibility. There is no federal sales tax. Until 2018 a seller had to have physical presence in a state to be required to collect sales tax there. The Supreme Court's decision in *South Dakota v. Wayfair* (2018) replaced the physical-presence test with an economic-nexus test: a seller exceeding a state's thresholds (typically $100,000 in sales or 200 transactions in a calendar year) is required to register and collect.

Three consequences for SnazzyPay.

First, the obligation to collect can come into force mid-year as a tenant grows. A tenant that's been comfortably under nexus in California for two years can cross the threshold in March, and from that point onwards every California sale must be taxed. The platform must track running totals per state per tenant and flag the crossing in time for the tenant to register.

Second, the state-level rates and rule sets are not uniform. SaaS is taxable in some states (New York, Pennsylvania, Texas), exempt in others (California, Florida, Virginia), and ambiguous in a third group. Local rates compound on top of state rates: a sale into Chicago has a state component, a county component, and a city component. Sourcing rules (origin-based vs destination-based) vary.

Third, exemption certificates are a customer-level attribute. A customer that holds a valid resale certificate in a given state does not get charged sales tax there. The certificate has an expiry; expired certificates revert the customer to taxable. The Customer Profile context must store certificates with expiry dates, and the Tax Computation context must check at compute time.

Authority: *South Dakota v. Wayfair* (2018) is the controlling Supreme Court decision. State implementations vary; the Streamlined Sales and Use Tax Agreement covers about half the states. Specialist tax-rule providers (Avalara, TaxJar) are the practical source of truth for rates and rules.

## What this means for the storm

The three deep-rigour pockets the brief flags all originate here. Tax-rule versioning is the recommendation that comes out of OSS's ten-year record-keeping requirement combined with the reality that rates do change. Mid-cycle proration is where the storm meets the canvas-events timeline, because a mid-cycle plan change retroactively re-prorates earlier tax lines if the rate has moved. The B2B VAT reverse charge is where the Compliance overlay shows its teeth: the right answer depends on customer status, which depends on onboarding data, which depends on Default Assumptions not silently flipping a customer to B2C.

The storm cannot settle all three. It can settle the question of whether Tax Rules earns canonical-record context status (the recommendation says yes, peer to Subscription Lifecycle and Billing Outcome). The Compliance overlay's evidence requirements set a floor on what every other context has to produce.
