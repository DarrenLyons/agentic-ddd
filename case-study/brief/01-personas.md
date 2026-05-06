# 01 — Personas

There are two persona sets that matter for SnazzyPay: the seller-side users (the people inside the tenants who use the product day-to-day) and the storm-side participants (the people in the room when we run the big-picture event storm). Both shape the brief.

## Seller-side personas

These drive what the storm has to account for. Each represents a real user pattern that has surfaced in support, sales, or product feedback.

### Hannah — Finance Operations Lead

Hannah works for a mid-market SaaS tenant. She uses SnazzyPay's seller dashboard most of the day. She does not write code. She knows accounting, she's run payroll for a large company before, and she's the person who escalates to her CFO when something feels wrong.

She's the persona who triggered this storm. She wanted to issue a partial refund to a customer who had paid for an annual contract on a one-off invoice. The system blocked her, because the credit-memo flow demanded a BillingRun she didn't have. She doesn't care about the internal model. She cares that the refund is correct, traceable, and surfaced on the customer's invoice in a way the customer can recognise.

Hannah's pain points are: refunds that don't fit the scheduled-billing pattern; trial-to-paid conversions that look strange on the invoice; tax recalculation when she edits a line item after the fact. She wants the system to behave like a ledger she can trust.

### Marcus — Engineering Manager at a tenant

Marcus runs the platform team at a B2B SaaS that uses SnazzyPay through the public API. He builds his own UI on top of SnazzyPay primitives, because his customers are large enterprises with bespoke procurement and his team needed control over the customer-facing experience.

He cares about API stability, webhook reliability, and the shape of the data SnazzyPay gives him. He has filed three issues this year about webhook ordering: a `subscription.updated` event arriving after the `invoice.created` event for the resulting BillingRun. The ordering bug is a symptom of the same conflation the storm is here to surface — but Marcus only sees it as "your webhooks are racy".

### Priya — VP of Customer Success at a tenant

Priya isn't technical. She uses SnazzyPay's seller dashboard to issue goodwill credits to her own customers. The goodwill flow is entirely outside the scheduled-billing pattern: she clicks a button, types an amount, picks a customer, and expects the credit to show up on that customer's next invoice — or, if the customer has no upcoming invoice, as a standalone CreditMemo.

The current system makes this awkward. Priya's clicks land on something the engineering team built to be polite to her, but underneath the credit memo gets attached to the most recent BillingRun whether it logically belongs there or not.

### Remi — Self-serve B2C customer

Remi is the end-end-customer. They subscribe to a single seller's product (a meditation app, in the example we're carrying through the storm), pay monthly, and rarely think about SnazzyPay at all. They see SnazzyPay only in two places: the hosted checkout the seller embeds, and the receipt emails that arrive after each charge.

Remi notices when something is wrong. A double charge, a tax-rate change between months, a strange line item. Each of those is a customer-success ticket for the seller, and a support ticket for SnazzyPay's tenant-facing team if the tenant escalates.

## Storm-side personas (the room)

These are the roles in the storming room. The OOB stage runs each of them as a separate role agent against this brief; the in-harness stage gathers their outputs and walks the canvas as a single facilitated session.

### Product Owner

Owns the product's stated direction. Speaks for the seller users (Hannah, Marcus, Priya) and the end-customers (Remi). Closest to the conflation as a felt pain — has watched it surface in three different feature requests in the last quarter.

### Architect

Owns the structural decisions. Has the longest memory of why Invoice and BillingRun got married in the original schema. Suspicious of any reshape that doesn't account for the existing FK constraint and the running migrations.

### Domain Expert

External tax accountant who's been retained for two years on a part-time basis. Reads the brief and immediately asks whether the storm is going to settle tax-rule versioning, because their last three escalations were about retroactive rate changes. They are not a SnazzyPay employee; they are the closest thing the team has to a deep tax-domain authority.

### Compliance / Regulatory

In-house compliance lead. Cares about audit-evidence completeness and replay-safe history. Has a watchful eye on the credit-memo flow because credit memos are the highest-risk surface for misstatement.

### User Research

User researcher who has interviewed Hannah and Priya specifically for this storm. Holds the experience-language that the cores translate to. Will push back if the canvas leaves the user-facing language ambiguous.

## What's deliberately not in the room

There is no engineer-implementer voice in the storm itself. The storm produces a canvas, a brownfield assessment, and a determination; engineering is what runs after the determination lands. The architect carries the structural perspective in the storm; the engineering team picks up the delta after.

There is no finance-ops voice from the SnazzyPay side either. The User Research role carries Hannah's perspective. If a structural decision in the storm needs Hannah's direct input, the storm pauses and asks her.
