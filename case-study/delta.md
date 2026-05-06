# Delta

> Stage 3 output. What changes between the OOB positions ([`positions/`](./positions/)) and the brownfield assessment ([`brownfield-assessment.md`](./brownfield-assessment.md)). The delta is the load-bearing artefact for Essay 03's claim — the positions named what the team thinks; the brownfield named what the code says; the delta names what the team has to do to bring them into alignment.

## How to read this artefact

The delta is organised by role. Each section says: what the role argued for in the OOB position; what the brownfield assessment surfaced; what changes the role accepts as a result. Where the brownfield confirmed the role's position, the delta is small; where the brownfield contradicted it, the delta is the new commitment.

The artefact is meant to read as the room walking back through what each role said and what the code said in response. It is not a meta-summary of the storm; it is the specific list of position-vs-brownfield disagreements and the resolutions the room arrived at.

## Product Owner — delta

**OOB position.** Invoice and BillingRun are distinct concepts. CreditMemo attaches to Invoice, not to BillingRun. Goodwill credits and partial refunds share a CreditMemo shape with a discriminator. The Tax Rule version should be visible on customer-facing surfaces but in user-comprehensible language.

**What the brownfield surfaced.** The position's load-bearing claims (distinct concepts, CreditMemo to Invoice) are confirmed by the schema-level findings — the 1:1 NOT NULL FK in `db/migrations/0042_invoice_billing_run_fk.sql:1-12` and the required `billing_run_id` parameter at `services/billing/credit_memos.py:56` are exactly the structural encodings the position predicted. The fix is the schema reshape and the application-level signature change.

**The delta.** The product owner accepts the migration cost the architect named (chunked online migration on the largest table in the system; coordination with the in-flight Customer / CustomerProfile split). The position's framing of the trade-off was experiential ("Hannah cannot do her job"); the brownfield converted it to operational ("the migration takes a quarter and freezes one major piece of in-flight work for the duration"). The product owner now carries the operational shape into the architecture-board conversation rather than only the experiential one.

The customer-facing-surface question for the Tax Rule version moves from "yes, in user-comprehensible language" to "yes, in user-comprehensible language, on the audit-explain surface in the seller dashboard, not on Remi's receipt unless the customer queries". User research's translation-layer caveat lands cleanly here.

## Architect — delta

**OOB position.** Three reshape options for Invoice / BillingRun (1:N nullable FK, standalone Invoice with join table, new BillingPeriod concept). Recommended option 1. Tax Rules promotion is real but expensive. The published-event vocabulary between cores and Compliance is right.

**What the brownfield surfaced.** Option 1 is even cheaper than the architect estimated, because the data has remained valid under the original constraint — every existing Invoice has a BillingRun, so the NOT NULL drop and the unique-index drop are zero-impact for current rows. Option 1 lands. The audit-log schema migration that the rename of `invoice_id` to `run_id` requires is a new piece of work the position did not call out — it surfaced during Stage 2b when the team realised the audit log carries the misnamed field and the rename has to coordinate.

**The delta.** Two new commitments. First, the audit-log schema migration is added to the sequence. Specifically: the audit-log gains a vocabulary version field, events emitted under v1 carry the old field names (`BillingRun.invoice_id`), events emitted under v2 carry the corrected ones (`BillingRun.run_id`), and the audit-log query layer learns to read both shapes. Second, the architect concedes that the Tax Rules promotion is sequencing-critical: it cannot start until the in-flight Customer / CustomerProfile split releases the team's online-migration capacity. The position's framing was "expensive"; the delta is "expensive *and* sequencing-blocked".

The TaxLine backfill specifics — 200 million rows, chunked online migration, two weeks of background processing — are new. The architect's position estimated the migration shape; the brownfield made it concrete. The recommendations carry the concrete shape forward.

## Domain Expert — delta

**OOB position.** Tax Rules earns peer canonical-record context status. Every TaxLine pins the rule version at compute time. Customer.tax_status becomes versioned. The four mid-cycle proration scenarios share an interface but execute different formulas. VIES validation must be re-run with timestamps pinned.

**What the brownfield surfaced.** The position's claims about the rule-version pinning (`lib/tax/rules.py:142`) and the reverse-charge condition (`lib/tax/computation.py:215`) are confirmed exactly. The brownfield added two specifics the position did not call out: the proration function at `lib/tax/proration.py:68` is a single 200-line function with conditional branches, not four separate functions; the audit log already captures rule-lookup events for the last six months, which gives the backfill a partial reconstruction path for recent TaxLines.

**The delta.** Three new commitments. First, the named-function refactor of `compute_proration` (the position's claim about the four formulas sharing an interface) becomes a concrete recommendation: four named functions in the same module, each with explicit unit tests authored by the domain expert. Second, the backfill plan splits in two: lines from the last six months use the audit log for deterministic rule-version reconstruction; lines older than six months get a statistical reconstruction with the audit completeness explicitly noted. Third, the customer-tax-status versioning sequences with the Tax Rules promotion (both reads from the same Customer Profile aggregate; the migrations should land together).

The position assumed the rule-version-handoff between pause and resume was correctly handled by the existing `tax_rule_snapshot` field on BillingRun; the brownfield surfaced that this is true under the current schema but breaks under the rule-version-per-TaxLine reshape. The recommendations sequence the proration-function refactor *after* the rule-versioning migration lands, because the new pause function reads rule version from the TaxLine, not from the BillingRun.

## Compliance — delta

**OOB position.** Cores publish events; Compliance subscribes. Audit evidence is captured at every transition with replay-deterministic identifiers. Three high-risk surfaces: credit-memo flow, retroactive rate-change recomputation, Default Assumptions silent flip. Generic evidence shapes with jurisdiction-specific extension fields.

**What the brownfield surfaced.** The published-event recommendation is structurally larger than the position estimated. `services/compliance/audit_log.py:24` currently serialises whatever the caller provides — there's no contract at all. The reshape is not just adding a contract; it's specifying the contract, building the published-event store (the team's read on the new architecture is that the event stream lives in a dedicated database, not the cores' database), and adding a reconciliation job that catches publish-failures.

**The delta.** Two new commitments. First, the cross-store consistency problem (cores write to one database, audit-log subscribes from a separate event-stream store) is a real concern; the team commits to eventual consistency with explicit reconciliation. The reconciliation job is itself a piece of work the position did not call out. Second, the audit-vocabulary versioning — events under v1 carry the old field names, v2 carries the new — is a Compliance-led concern; Compliance owns the version-translation layer in the audit log's query API.

The Default Assumptions silent-flip flag (the position's recommendation: a Compliance flag for any customer running as B2C-by-default for >90 days) survives the brownfield with one refinement. User research argued for a visible nudge in the seller-side UX, fed by the same event. The compromise (which the position implicitly proposed and the brownfield confirmed): the same Default-Assumptions event drives both the Compliance flag and the seller-UX nudge. Two consumers, one event.

## User Research — delta

**OOB position.** The locked terms are internally usable; three of nine (BillingRun, CreditMemo, TaxLine) demand customer-facing translation. Friction events are named per persona. The contexts the experience implies mostly align with the brief's three cores plus overlay, with Tax & Proration Tracking presented as one customer-facing surface.

**What the brownfield surfaced.** The fixture-naming finding at `tests/fixtures/billing.py:34` is direct evidence for the user-research claim that vocabulary propagates through engineering conversations into folk usage. The fixture's `invoice = BillingRun(...)` shape is the user-research argument's load-bearing structural example. The brownfield gave the position the citation it lacked.

**The delta.** One new commitment. The customer-facing translation policy moves from "should exist" to "is documented in the framing ADR and owned by the receipt-rendering layer". User research takes an explicit role in specifying the translation tokens (`BillingRun → "the renewal" or suppressed`; `CreditMemo → "refund" or "credit" depending on reason`; `TaxLine → jurisdiction-localised label`) before any UI work touches them.

User research's friction-event findings (Hannah's credit-memo workaround, Priya's hidden friction, Marcus's webhook race, Remi's post-upgrade receipt comprehension) all map to brownfield findings. Hannah's friction maps to Deltas 2 and 3. Priya's hidden friction maps to Observation 4. Marcus's webhook race maps to Observation 8 (the published-event vocabulary). Remi's receipt-comprehension issue maps to the customer-facing translation policy.

## Cross-role delta — what the storm collectively committed to

The delta the room ratified across all five roles, in priority order:

1. **The Invoice / BillingRun reshape.** Three named deltas (Deltas 1, 2, 3) plus Observation 4. Schema migration, application-signature change, audit-log vocabulary versioning, test-fixture rename. Sequenced first.
2. **The Tax Rules promotion.** Observation 5 plus customer-tax-status versioning. New versioned table, TaxLine column, chunked backfill, sequenced after the in-flight Customer / CustomerProfile split releases capacity.
3. **The published-event vocabulary.** Observation 8. Dedicated event stream, published-event schema, reconciliation job, sequenced as foundation for the Tax Rules promotion (so the audit log can subscribe to the rule-version events the new schema produces).
4. **The proration-function refactor.** Observation 7. Four named functions, explicit unit tests, sequenced after the Tax Rules promotion (because the new pause function reads rule version from TaxLine).
5. **The customer-facing translation policy.** User Research's commitment. Documented in the framing ADR; owned by the receipt-rendering layer; specified before UI work begins.

Each commitment has a corresponding recommendation in [`recommendations.md`](./recommendations.md). The strategic-determination brief presents the trade-offs to the architecture board.

## What the delta did not change

Three commitments survive the storm without modification:

- The in-flight Customer / CustomerProfile split continues unchanged. The storm's recommendations sequence around it.
- The webhook-contract stability commitment from `brief/05-rough-specs.md` is preserved. The reshape adds new events but does not rename or remove existing ones.
- The boundary the brief drew around the storm's scope (no payment-pipeline changes, no dunning, no multi-tenancy reshape) holds. The brownfield walked the cores and the supporting contexts; nothing surfaced that demanded the boundary expand.

## See also

- [`positions/`](./positions/) — the OOB role positions this delta compares against.
- [`brownfield-assessment.md`](./brownfield-assessment.md) — the codebase findings that produced the delta.
- [`recommendations.md`](./recommendations.md) — the actionable proposals each commitment translates to.
- [`strategic-determination-brief.md`](./strategic-determination-brief.md) — the trade-offs presented to the architecture board.
