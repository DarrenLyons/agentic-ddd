# Position — Architect

> Output of OOB Stage 1 for the Architect role. Written from the brief alone, before the canvas. The structural perspective on what the brief implies and what it costs.

## Candidate bounded contexts and their relationships

I accept the brief's three-cores-plus-overlay decomposition with reservations on two boundaries. The cores I'd draw:

**Subscription Lifecycle** is the structural core. It owns the Subscription aggregate, the state machine, and the event stream that announces transitions. It does not own billing. It does not own invoicing. It announces — `Subscription created`, `Subscription upgraded`, `Subscription paused` — and downstream contexts decide what to do with the announcement.

**Billing Outcome** is the experiential core. It owns BillingRun, Invoice, and CreditMemo as aggregates. It listens to Subscription Lifecycle events and decides when to act. It produces customer-visible records. The reshape question — does Invoice belong to BillingRun — sits here. My structural read: BillingRun should produce zero or many Invoices; Invoice should be createable independent of any BillingRun; CreditMemo should attach to Invoice, not to BillingRun. That's a 1:N relationship from BillingRun to Invoice, with `BillingRun.id` becoming a nullable column on Invoice rather than a NOT NULL FK.

**Tax & Proration Tracking** is the calculation core. It owns ProrationLine and TaxLine as aggregates. It is invoked by Billing Outcome at line-creation time. It reads Tax Rule (from a separate context) and Customer (from another) and produces lines. The lines are persisted; the inputs to the computation should be persisted alongside them, because the computation has to be replay-safe.

**Compliance overlay** is cross-cutting. It does not own a core; it observes the cores. My structural argument: it should subscribe to the cores' event streams rather than read directly into the cores' state. That gives the cores room to evolve their internal models without breaking the audit log.

The supporting contexts:

- **Tax Computation** — invoked by Billing Outcome and by Tax & Proration Tracking. Stateless from a domain point of view: reads Tax Rule, applies to a transaction, writes TaxLine.
- **Tax Rules** — versioned. Read-mostly from the cores' perspective. The domain expert will argue this should be promoted to peer canonical-record context status; I see the audit case but I want to talk about the migration cost.
- **Payment Pipeline** — downstream of Billing Outcome. Receives Invoice, attempts payment, writes outcome back. Entirely separate aggregate, separate consistency boundary.
- **Customer Profile** — upstream of everything. Identity, address, tax status. Read by the cores; rarely written.
- **Plan Catalog** — upstream of Subscription Lifecycle. Read-mostly.
- **Default Assumptions** — fallback layer. Sits between Onboarding and the cores. Specifically risky around the B2B/B2C VAT case, as the brief flags.
- **Onboarding** — upstream of Customer Profile. Captures the data the cores need before billing can start.

The relationship pattern across the map: Customer Profile is upstream-shared-kernel for the cores (everyone reads `Customer.tax_status`); Tax Rules is conformist for Tax Computation (Tax Computation conforms to whatever shape Tax Rules publishes); Compliance overlay is published-language-on-events (subscribes to a published event stream from the cores).

## The structural seams I'd expect on the canvas

The Invoice ↔ BillingRun seam is the load-bearing one. The current 1:1 NOT NULL FK is wrong. The reshape options:

1. **1:N from BillingRun to Invoice, nullable FK on Invoice.** My recommendation. Lowest migration cost: drop the NOT NULL on `Invoice.billing_run_id`, allow inserts where the column is null. Backfill is unnecessary because every existing Invoice already has a BillingRun. New flows (ad-hoc credit memo, trial conversion, goodwill credit) insert with null. Cost: a migration on the largest table in the system. Risk: the migration itself, which we'd run in maintenance window.

2. **Standalone Invoice, no FK to BillingRun, BillingRun gets a list of Invoice IDs.** Cleaner conceptually but higher cost. Requires a new join table and a backfill of every existing Invoice's BillingRun reference into the new table. Buys the option to make BillingRun a soft-state observer of Invoice creation rather than a producer.

3. **Reshape with a new top-level concept ("BillingPeriod" or similar).** Highest cost, highest reach. Argues that the conflation is symptomatic of a missing concept. I don't believe this is needed; the reshape in option 1 is sufficient.

I'm recommending option 1. The architect-board case is that it's the smallest reshape that solves the named problem.

The CreditMemo ↔ Invoice seam is the second one. Currently CreditMemo references BillingRun (through which it implicitly references Invoice). The fix is to give CreditMemo a direct FK to Invoice and make the BillingRun reference optional. Same migration shape as Invoice; smaller table.

The third seam I'd flag is between Tax Rules and Tax Computation. The domain expert will push for Tax Rules carrying a version stamp that gets pinned to every TaxLine the computation produces. I agree the audit case is real. The migration cost is non-trivial — every TaxLine in the system is a row in a 200-million-row table — and we should sequence it carefully.

## Migration concerns the canvas implies

Three live constraints.

**The in-flight Customer / CustomerProfile split.** The team is mid-migration. The reshape can't fight that. Specifically, the position the architect-board takes here has to sequence after the Customer split lands; running them concurrently would mean two reshapes touching the same hot path at the same time, and one of them has been moving for six weeks already.

**The webhook contract.** Existing tenants depend on the existing event names and payload shapes. The reshape can add new events (a new `invoice.created.standalone` for ad-hoc Invoices, for example) but cannot rename or remove existing events inside this storm's scope. The webhook surface is a contract with hundreds of integrations we don't control.

**The audit log's evidence completeness.** Compliance will push for evidence on every reshape transition. The cost is storage; we already write audit-log events at the rate of ~40 million per day. Doubling the write rate to capture transition evidence is feasible but is a separate piece of capacity work.

The migration cost of recommending Tax Rules as a peer canonical-record context: a one-time backfill of the rule version onto every existing TaxLine (200M rows; maintenance-window territory or chunked online migration), plus a schema change to add the version column, plus a code-path change to pin the version at compute time. Not trivial. Worth it if the audit case is real, which the domain expert will argue it is.

## Where I expect to disagree

**With the product owner.** They'll insist on Billing Outcome and Tax & Proration Tracking being one user-facing surface. I'll insist on them being separate aggregates with consistency boundaries. The disagreement is real and it's a design tension I want named on the canvas — not papered over.

**With the domain expert.** They'll push for Tax Rules promotion to canonical-record status. I'll push back on the migration cost. I expect the storm settles this in their favour and we plan the migration carefully.

**With compliance.** They'll want every transition pinned to the audit log. I'll want the audit log to consume from a published event stream rather than reading into core state. The shape difference is the disagreement; the principle (every transition is auditable) is shared.

**With user research.** I expect them to push for boundaries based on user-perceivable seams. Some of those will line up with mine; some won't. Where they don't, I'll insist on the structural boundary even at user-experience cost. The cost of getting the structural boundary wrong is a year of accumulated workarounds; the cost of presenting two contexts as one to users is an extra layer of UI work.

---

- Vocabulary check: PASS.
- Bounded-context test applied to every candidate context: YES.
- Migration cost named for every recommended reshape: YES.
- Locked terms count used: 9 of 9.
