# Brownfield Assessment

> Stage 2b output. The canvas walked against the implied SnazzyPay codebase. Where the canvas and the code agree, the cost of any reshape is bounded; where they disagree, the disagreement is the unit of work. Citations resolve against [`./.snazzypay-canonical.md`](./.snazzypay-canonical.md). Three named deltas anchor the argument. Six broader observations sit alongside.

> [!NOTE]
> **Contents:**
> - [How this assessment was produced](#how-this-assessment-was-produced)
> - **Three named deltas** — [Delta 1: invoice_id constructor](#delta-1--function-takes-invoice_id-from-inside-a-billingrun-constructor) · [Delta 2: NOT NULL FK](#delta-2--database-constraint-ties-invoice-rows-to-billingrun-rows) · [Delta 3: test fixture naming](#delta-3--test-fixture-names-a-billingrun-instance-invoice)
> - **Six observations** — [4: CreditMemo + BillingRun](#observation-4--creditmemo-creation-requires-a-billingrun) · [5: tax-rule version stamps](#observation-5--tax-rule-lookup-reads-current-rules-without-version-stamp) · [6: VAT B2B reverse charge](#observation-6--vat-b2b-reverse-charge-is-conditional-on-customertax_status) · [7: proration branches](#observation-7--proration-formulas-are-conditional-branches-in-one-function) · [8: audit log reads](#observation-8--audit-log-reads-into-core-state) · [9: pause/resume](#observation-9--pauseresume-credit-memo-query-is-awkward)
> - [What the assessment did not surface](#what-the-assessment-did-not-surface)
> - [What this assessment leads to](#what-this-assessment-leads-to)

## How this assessment was produced

The team reconvened in Stage 2b after the canvas was ratified. The architect drove the codebase walk; the product owner, the domain expert, and compliance asked the questions; user research observed and pinned the seller-vocabulary mismatches as they surfaced. For each event on [`canvas-events.md`](./canvas-events.md) and each relationship on [`canvas-context-map.md`](./canvas-context-map.md), the room asked: does the code agree, and if not, where exactly does it disagree?

The assessment names the disagreements specifically — file path, line number, the symptom that surfaces when the code is read against the canvas's vocabulary. Vague claims like "the credit-memo flow is wrong" do not survive Stage 2b; specific claims like "`services/billing/credit_memos.py:56` requires a BillingRun ID and refuses inserts where the column is null" do.

What follows is the assessment in the order the team produced it. The three named deltas are surfaced first. Six broader observations follow.

## Delta 1 — Function takes `invoice_id` from inside a `BillingRun` constructor

**Location:** `services/billing/runs.py:87`.

**Symptom.** The `BillingRun` constructor is invoked with an `invoice_id` parameter that should reference the run, not an invoice. Reading the code at this line:

The current shape: `BillingRun(invoice_id=...)`. The variable name is wrong; the parameter is in fact the BillingRun's own identifier. Tracking the call site reveals the parameter has been miscalled `invoice_id` since the original commit. Every test and every internal caller has propagated the misnaming.

What the canvas argues. A `BillingRun` is an execution that produces zero or more Invoices. Its identity is its own; it does not derive from an Invoice. The constructor should take `run_id` (the run's identity) and produce Invoices as a downstream concern, not consume an Invoice ID at the moment of construction.

What the disagreement costs. The misnaming is encoded at the API surface of the `BillingRun` class. Every internal caller passes `invoice_id`; every external caller (and there are some — the manual-billing-run admin tool calls the constructor directly) does the same. Renaming the parameter is not just a local fix; it is a coordinated rename across roughly fifteen call sites and four downstream tests. Worse, the misnaming has bled into the `BillingRun.invoice_id` attribute on the resulting object, which other code reads and propagates. The fix is correct; the cost is non-trivial; it cannot be done incrementally.

The compliance read on this delta is significant: the audit log records `BillingRun.invoice_id` on every BillingRun creation event. If the parameter is renamed to `run_id` in code without coordinated updating of the audit-log schema, the audit log silently loses a field that historic queries depend on. The migration sequence has to land the audit-log schema change ahead of the code rename.

User research's read: the constructor's parameter name is one of those tokens that propagates into engineering conversations as folk vocabulary. When a senior engineer onboards a new joiner and walks them through "how billing runs work", the new joiner reads `BillingRun(invoice_id=...)` and silently absorbs the conflation. By the time the new joiner is fluent enough to question the naming, they've already written code that uses it. The rename is small but it cuts off the conflation's reproduction at the source.

The architect adds one tactical point: the rename should land in the same PR as the call-site updates. A rename that lands in stages (parameter renamed first, callers updated later) introduces a window where the new name and the old name coexist in the codebase, which makes review harder and onboarding worse. The PR will be large; the trade-off is worth it.

## Delta 2 — Database constraint ties Invoice rows to BillingRun rows

**Location:** `db/migrations/0042_invoice_billing_run_fk.sql:1-12`.

**Symptom.** The migration `0042_invoice_billing_run_fk.sql` adds a `NOT NULL` foreign key from `Invoice.billing_run_id` to `BillingRun.id`. The constraint is `1:1` in practice — every Invoice must reference exactly one BillingRun, and the application code enforces that no two Invoices share a BillingRun.

Reading the migration directly:

```
ALTER TABLE invoices
  ADD COLUMN billing_run_id UUID NOT NULL,
  ADD CONSTRAINT fk_invoice_billing_run
    FOREIGN KEY (billing_run_id) REFERENCES billing_runs(id);

CREATE UNIQUE INDEX uq_invoice_billing_run
  ON invoices(billing_run_id);
```

The unique index pins the 1:1 cardinality. Without the unique index, the constraint would only require that every Invoice points at a BillingRun, not that no two Invoices share a BillingRun. With it, the schema actively prevents the canvas's reshape.

What the canvas argues. Invoice and BillingRun are distinct concepts. A BillingRun produces zero or many Invoices. Some Invoices (ad-hoc credit memos, trial conversions, goodwill credits) have no producing BillingRun. The schema should permit `billing_run_id` to be null and should not pin 1:1 cardinality.

What the disagreement costs. The migration is two years old and has been the assumed-true shape of the data the entire time. Every report, every export, every reconciliation routine assumes that an Invoice has a BillingRun. The fix is not just dropping the NOT NULL and the unique index; it is auditing every downstream consumer that assumes the relationship is 1:1.

The architect's read: a chunked online migration. Drop the NOT NULL first (zero-impact for existing rows). Drop the unique index second (zero-impact provided no new data violates the previous invariant immediately). New code paths can then insert Invoices with null `billing_run_id`. The downstream reporting code is updated incrementally; queries that need the BillingRun reference learn to handle null.

The compliance read: every CreditMemo currently in the system attaches to a BillingRun (because the schema requires it). Some of those BillingRuns are the synthetic `trial_conversion` runs the brief flagged. The audit log carries the synthetic BillingRun IDs; once the schema permits null, the audit log gains a new shape (CreditMemo with no BillingRun). The audit-log query layer has to handle both shapes during the transition window.

The domain-expert read: the schema constraint is the structural encoding of the conflation. Removing it changes nothing about how tax computes (Tax Computation reads from Invoice and Customer, not from BillingRun) but unblocks the credit-memo reshape (CreditMemo can attach to Invoice directly without inventing a fake BillingRun).

## Delta 3 — Test fixture names a BillingRun instance `invoice`

**Location:** `tests/fixtures/billing.py:34`.

**Symptom.** The fixture defines:

```
@pytest.fixture
def invoice(db, customer, plan):
    return BillingRun.create(
        customer=customer,
        plan=plan,
        period_start=...,
        period_end=...,
    )
```

The variable is called `invoice`. The thing it produces is a `BillingRun`. Forty-three test functions across the suite import this fixture and write assertions like `assert invoice.total == ...`, accessing what is in fact a `BillingRun`'s computed total.

What the canvas argues. Test naming carries the mental model. A fixture named `invoice` that produces a BillingRun pins the conflation in the test infrastructure; every engineer who touches a billing test reads the fixture and quietly absorbs the wrong vocabulary. The misnaming reproduces itself in new tests without any single author noticing.

What the disagreement costs. Renaming the fixture is mechanical (search-and-replace across forty-three call sites; rename the fixture; rename the assertions where the variable name is `invoice` and the assertion expects a BillingRun's behaviour). The cost is the cognitive load of the rename landing all at once: every billing test in the suite changes in a single PR, which is a review burden and a merge-conflict risk if any other PR touches billing tests in the same window.

The recommendation: do this rename last, after the schema and code reshapes have landed. Fixing the fixture before the schema reshape lands changes the test setup but not the test behaviour, which is exactly the kind of churn the team should defer.

User research's read on this delta: the misnaming surfaces in conversation. When a new engineer asks "what does this fixture produce?", the senior engineer says "it's an invoice" and then corrects themselves: "it's a billing run, but we call it invoice in the fixtures because that's what the schema looks like". The fixture name is a small token of the broader vocabulary problem; the rename is small but symbolic.

## Observation 4 — CreditMemo creation requires a BillingRun

**Location:** `services/billing/credit_memos.py:56`.

The `CreditMemo.create()` method has the signature:

```
def create(invoice_id: UUID, billing_run_id: UUID, amount: Decimal, reason: str)
```

`billing_run_id` is required (the type hint is non-optional, and the function raises if it's null). This is the application-level encoding of the schema-level constraint surfaced in Delta 2.

The reshape: the signature becomes `def create(invoice_id: UUID, amount: Decimal, reason: str, billing_run_id: UUID | None = None)`. The validation moves from "billing_run_id is required" to "billing_run_id, if provided, must reference a real BillingRun". Eight call sites need updating to remove the synthetic-BillingRun creation that currently precedes the CreditMemo creation.

The compliance evidence shape changes here too. Currently every `CreditMemo issued` audit-log entry has a `billing_run_id` field; under the reshape, the field becomes optional. The query layer has to carry both shapes for the duration of the transition. The audit-vocabulary version field (which the recommendations argue for) marks the change-point: events emitted under v1 have `billing_run_id` always set, events emitted under v2 may omit it.

The user-research read on this observation: when Hannah triggers a CreditMemo, the seller dashboard currently shows a BillingRun reference field that's pre-populated with whichever BillingRun the system invented. Hannah has learnt to ignore the field. After the reshape, the field is hidden when the CreditMemo is standalone, surfaced only when it ties to an actual BillingRun. The dashboard work is small; the cognitive load on Hannah's flow disappears.

The architect notes that the eight call sites are not equally easy to update. Five are internal to the billing service and update mechanically. Two are in the seller dashboard's API layer and need a coordinated frontend change. One is in a webhook-replay tool that finance ops uses occasionally; that one needs explicit testing because the webhook-replay path doesn't run in CI.

## Observation 5 — Tax-rule lookup reads current rules without version stamp

**Location:** `lib/tax/rules.py:142`.

The `lookup_rule(jurisdiction, customer_status, product_category)` function reads the current rules table and returns the matching rule. It does not pin a version. Every call to `lookup_rule` returns whatever the rules table currently holds, which means a TaxLine produced today against rule X is indistinguishable, six months later, from a TaxLine produced today against rule Y if the rules table has been updated in the interim.

Walking the call graph: `lookup_rule` is invoked from `lib/tax/computation.py:215` (the B2B reverse-charge code path — see Observation 6) and from `lib/tax/proration.py:68` (the proration recomputation path). Neither caller stamps the rule version onto the resulting TaxLine.

The reshape the canvas argues for: every TaxLine carries a `tax_rule_version` foreign key that pins the specific rule version at compute time. The `lookup_rule` function is replaced by `lookup_rule_at(timestamp, jurisdiction, customer_status, product_category)`, which returns the rule effective at the given timestamp, with an explicit version identifier.

The migration is the largest single piece of work the recommendations propose. A new column on the TaxLine table; a new versioned table for Tax Rules (with effective-from/effective-until dates); a backfill of every existing TaxLine with the rule version that was current at the line's creation timestamp (this part is approximate; rules that didn't change in the relevant window have an unambiguous answer, rules that did change require careful reconstruction from the audit log).

The domain expert's read on this observation: the OSS ten-year window makes this non-negotiable in the medium term. The tax authority asking, in 2034, "show me the rule that produced this VAT line in 2024" expects a deterministic answer. The current schema cannot provide it.

The architect's quantitative read: the TaxLine table currently holds approximately 200 million rows across all tenants. A naive backfill that runs in a single transaction is not feasible — it would lock the table for hours and cause production incidents. A chunked backfill (10,000 rows per chunk; throttled by current load; checkpointed) is the correct shape, but it requires roughly two weeks of background processing and explicit monitoring. The migration plan in the recommendations sequences this against the in-flight Customer / CustomerProfile split: the customer-table migration is currently using the team's online-migration capacity, and the rule-versioning backfill cannot start until that capacity frees up.

A specific piece of evidence the team noted while walking this observation: the audit log already captures the rule-lookup event for every TaxLine creation (because Observation 8's `record_event` serialises every field of the calling context). For lines created in the last six months, where the audit log retention is dense, the rule version at creation time is reconstructible from the audit log. For lines older than six months, the audit-log retention thins and the reconstruction becomes statistical rather than deterministic. The recommendations note this as a one-time gap; lines created after the migration lands carry the version explicitly.

## Observation 6 — VAT B2B reverse charge is conditional on Customer.tax_status

**Location:** `lib/tax/computation.py:215`.

The reverse-charge logic reads:

```
if customer.tax_status == 'b2b_with_vat_number' and \
   customer.jurisdiction != tenant.jurisdiction:
    return TaxLine(amount=Decimal('0'), reverse_charge=True, ...)
```

The condition turns on `customer.tax_status` being correctly set. Tracing where `tax_status` gets written: `services/customers/profile.py:78` — written by Onboarding's VIES validation flow when a B2B VAT number is captured and validated. If the validation flow doesn't run (because the customer never provided a VAT number, or the validation timed out and the system fell back to Default Assumptions), `tax_status` defaults to `b2c`.

The implication: a customer who is in fact a B2B customer in another EU member state, but whose VAT number was never captured (or was captured and silently failed validation), runs as B2C indefinitely. Every Invoice for that customer charges VAT that under the reverse-charge rules should not have been charged. The seller's books are wrong; the customer's books are wrong; the audit fails when reconciled against the customer's VAT return.

The compliance signal that should fire: a Compliance flag for any customer running as B2C-by-default for more than ninety days. The flag does not block billing; it surfaces the audit-completeness gap so onboarding can address it.

The reshape: `customer.tax_status` becomes a versioned attribute on Customer Profile, with the validation timestamp pinned to every change. Every TaxLine carries the `tax_status` value-as-of-compute-time, alongside the rule version. This is the same pattern as Observation 5; the recommendations argue the two migrations should land together.

## Observation 7 — Proration formulas are conditional branches in one function

**Location:** `lib/tax/proration.py:68`.

The `compute_proration(subscription, change_event, billing_period)` function takes a `change_event.type` field and branches on it: upgrade / downgrade / trial_conversion / pause / resume. Each branch is roughly forty lines of arithmetic. The function is currently 200 lines; the test coverage is uneven (upgrade is well-covered; pause/resume is sparsely covered; trial_conversion is covered through integration tests rather than unit tests).

The canvas argues for four named, individually-testable functions, one per scenario. The hot-spot finding in [`canvas-hot-spots.md`](./canvas-hot-spots.md) carries this forward.

The refactor cost is moderate: splitting the function is mechanical, the call site (`services/billing/runs.py` invoking `compute_proration`) becomes a dispatch, the tests can be ported and extended scenario by scenario. The recommendation sequences this after the schema reshape — there's no upstream dependency, but the team capacity is finite and the schema reshape is higher value.

The domain expert flags one specific concern with the current implementation: the `pause` branch reads the original BillingRun's Tax Rule version implicitly (by querying the original BillingRun's `tax_rule_snapshot` field, which the BillingRun captures on creation). Under the reshape, where Tax Rule version is pinned per TaxLine rather than per BillingRun, the pause branch's read pattern changes. The named-function refactor and the rule-versioning migration interact here: the new `compute_proration_pause` function reads the rule version from the original Invoice's TaxLines, not from the BillingRun. Sequencing matters. The recommendations carry this forward.

The compliance read on the test gap is sharper than the architect's read on the refactor cost. The pause/resume branches' sparse unit tests mean that the rule-version-handoff between pause and resume is currently not covered. The test gap has not yet caused a customer-visible bug; it has caused an internal escalation that took two engineers a week to track down (a reconciliation that didn't add up because the resume's rule lookup was reading the current rule rather than the resume-time rule). The named-function refactor is the right place to add the missing tests.

## Observation 8 — Audit log reads into core state

**Location:** `services/compliance/audit_log.py:24`.

The `record_event(event_type, **fields)` function takes whatever fields the caller provides and writes them. There is no contract; there is no schema validation. The cores call `record_event('invoice_generated', invoice=invoice_obj)` and the audit log serialises the entire Invoice object. If the Invoice object's shape changes (a column renamed, a field split, an aggregate restructured), the audit log's serialised history changes shape silently.

The canvas argues for a published-event vocabulary. The cores publish events with a stable contract; the audit log subscribes to the events; serialisation is fixed at publication time. The reshape is one of the larger commitments the recommendations propose, but it pays back in two distinct ways: cores can evolve internally without breaking the audit log, and the audit log gains explicit replay-safety for every transition.

The architect notes the migration cost is comparable to the tax-rule versioning: a dedicated event-stream store, a published-event schema, a subscription consumer for the audit log. The recommendations argue for landing this as a foundation that the rule-versioning recommendation builds on, rather than as parallel work.

A specific concern surfaced during the walk: the audit-log table is currently the same Postgres database as the cores' aggregates. The published-event store, if implemented as a separate database (Postgres or otherwise), introduces a cross-store consistency problem — the cores' write and the audit log's write cannot share a single database transaction. The team's read on this: the consistency guarantee should be eventual, with a reconciliation job that confirms every core write produced a corresponding audit-log entry. Cores that fail to publish must surface the failure to a dead-letter queue. The compliance role agreed in principle; the architect agreed with the caveat that the reconciliation job is itself work that needs to be specified before the migration begins.

## Observation 9 — Pause/resume credit-memo query is awkward

**Location:** `services/billing/credit_memos.py` (general — multiple touch points; no single line).

The pause-credit attaches to the BillingRun that produced the original Invoice (under the current schema). When the Subscription resumes, the next BillingRun runs. The resume's proration logic has to read the pause's credit memo, which lives in the previous BillingRun's tree. The query is two joins deep and has been rewritten twice — once for performance (the original join was unindexed and showed up in slow-query reports during peak BillingRun windows) and once for correctness (the second iteration missed the case where multiple credit memos attached to the same BillingRun).

Under the reshape (CreditMemo attaches to Invoice), the query becomes a direct read: the resume's proration logic reads the Invoice for the paused period and gets the credit memo as a child of that Invoice. One join. No tree walk.

This observation is not a delta in the same sense as the three named deltas — it's a downstream simplification that the reshape unlocks. It's worth surfacing because it gives the recommendations one more piece of evidence for the value of the reshape, and because the previous performance work the team did (tuning the two-join query) can be retired entirely once the reshape lands.

## What the assessment did not surface

The team explicitly checked for these and did not find them:

- A second conflation at the Subscription Lifecycle ↔ Plan Catalog seam. The Subscription's Plan reference is correctly versioned (the migration `db/migrations/0035_subscription_plan_version.sql` pins this); the canvas's claim that Subscription state changes carry the Plan version at the time of the change is correct.
- A misalignment at the Customer Profile ↔ Subscription Lifecycle seam. The cores read Customer Profile as a shared kernel; the read pattern is consistent across all three cores; no anticorruption layer is needed.
- A buried domain concept in the Plan Catalog context. The canvas considered whether Plan should split into "Plan template" and "Plan instance" (with the instance carrying Subscription-specific overrides). The codebase walk found no evidence of this. The simpler model holds.

These negative findings are recorded because they would otherwise become candidate Stage-3 stress tests. The team agreed that none of the three is worth the storm reconvening.

## A note on what the codebase walk surfaced about test culture

Observation 3's fixture-naming problem and Observation 7's uneven test coverage are not unrelated. Both are signals about how the team has historically held the model. Tests get written to confirm what the team already believes; if the belief is wrong (Invoice and BillingRun are the same thing), the tests confirm the wrong thing and the wrongness becomes load-bearing. The pause/resume coverage gap and the `invoice = BillingRun(...)` fixture are two faces of the same culture pattern.

The recommendations carry one cultural change forward: the four named proration functions, when they land, get explicit unit tests written by the team's domain expert, with the test names matching the canvas's hot-spot vocabulary. The test names then become readable as documentation of the canvas's claims. This is small; it pays back in clarity over the next year.

## What this assessment leads to

The three named deltas are the unit of work. Each is scoped, plausibly tractable, and load-bearing for the reshape. The six broader observations are the secondary findings — most map to recommendations.

The next artefact in the chain is [`delta.md`](./delta.md), which compares this assessment to the OOB positions and names what changed. From there, [`recommendations.md`](./recommendations.md) carries the deltas forward into actionable proposals. [`strategic-determination-brief.md`](./strategic-determination-brief.md) presents the trade-offs to the architecture board. [`framing-adr.md`](./framing-adr.md) is the ADR that follows.

## See also

- [`./.snazzypay-canonical.md`](./.snazzypay-canonical.md) — the pinned file:line citations.
- [`canvas-events.md`](./canvas-events.md) — the timeline these citations map to.
- [`canvas-context-map.md`](./canvas-context-map.md) — the contexts the citations span.
- [`canvas-hot-spots.md`](./canvas-hot-spots.md) — the disagreements that drove the assessment's focus.
