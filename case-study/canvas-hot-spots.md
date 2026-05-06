# Canvas — Hot spots

> Stage 2a output. The places on the canvas where the room argued, where positions diverged, or where the canvas left a visible seam. These are the spots the brownfield assessment is most likely to surface deltas, and the spots the recommendations pull most weight from.

## Hot spot 1 — Invoice ↔ BillingRun

The load-bearing conflation. Five positions converged on the claim that Invoice and BillingRun are distinct concepts; the canvas ratified the distinction. The schema disagrees. This is the largest single delta the storm produces and the recommendation that anchors the strategic-determination brief.

Disagreement on the canvas: the architect proposed three reshape options (1:N with nullable FK; standalone Invoice with join table; introduce a new `BillingPeriod` concept). The room landed on option 1. The product owner preferred option 2 (cleaner conceptually) but accepted option 1 on migration cost. The compliance role had no preference between 1 and 2; they pushed back on option 3 (introducing a new top-level concept changes the audit-vocabulary in ways that weren't in scope).

Why this matters downstream: every named delta in the brownfield assessment originates here. The function on `services/billing/runs.py:87` that takes `invoice_id` from inside a `BillingRun` constructor; the migration `db/migrations/0042_invoice_billing_run_fk.sql` that pins the 1:1 NOT NULL FK; the test fixture at `tests/fixtures/billing.py:34` that names a BillingRun instance `invoice`. Three citations, one root cause.

## Hot spot 2 — CreditMemo attachment

Where does CreditMemo attach? The current schema says BillingRun. The reshape says Invoice (with optional BillingRun). The canvas ratified the reshape.

Disagreement: the product owner argued that goodwill credits and partial refunds share a CreditMemo shape with a discriminator. Compliance agreed on the shape, with distinct evidence-record shapes per discriminator. The architect supported same-shape-with-discriminator. The user-research role pushed for explicit user-facing language differentiation ("refund" vs "credit") even where the underlying shape is identical.

The canvas captures this as: one CreditMemo aggregate with a `reason` discriminator (refund / goodwill / pause-credit / downgrade-credit / system-correction); one shape; layered evidence captured by Compliance per reason; user-facing translation owned by the receipt-rendering layer.

Pause-credit deserves special mention. The brief flags it as a case where the BillingRun-anchored credit memo is genuinely structural (the credit belongs to the period, not to the BillingRun that produced the original Invoice). The reshape — CreditMemo attaches to Invoice — handles this cleanly: the pause-credit attaches to the Invoice for the paused period, with the CreditMemo's resume-relevance handled by Subscription Lifecycle's event history. The previously awkward query (read pause's credit memo from a sibling BillingRun's tree) becomes a direct read.

## Hot spot 3 — Tax Rule version pinning

Where the rule version lives. Currently the system stores the computed tax amount; it does not store the rule version that produced it. The recommendation argues for pinning the rule version to every TaxLine.

Disagreement: the architect named the migration cost (200M-row TaxLine table; backfill required; coordination with the in-flight Customer / CustomerProfile split). The domain expert named the audit cost of not doing it (OSS ten-year window; replay-safety failure during an audit). Compliance sided with the domain expert. Product owner sided with the domain expert on the principle, with reservations about exposing rule-version on the customer-facing receipt for low-value transactions. User research pushed for user-comprehensible translation ("calculated using rates effective from [date]") rather than raw rule-version identifier.

Resolution: the canvas ratifies the pinning. The recommendations spell out the migration shape (chunked online migration; new column; backfill; pin at compute time forward). The strategic-determination brief carries the customer-facing-surface question forward as an open trade-off.

## Hot spot 4 — Default Assumptions silent flip

A B2B customer who runs as B2C-by-default for a long period of time is silently miscategorised, with downstream tax consequences. Default Assumptions records that the fallback ran; if no follow-up confirmation arrives, the customer continues as B2C indefinitely.

Disagreement: compliance argued for a Compliance flag to fire after ninety days of unconfirmed Default Assumptions. Product owner pushed back on the user-experience cost of a UI nudge that some customers never need to act on. User research split the difference: a visible nudge in the seller-side UX (so the seller's onboarding improves), with a Compliance-side flag fed by the same event for the audit log. Architect was neutral.

Resolution: the canvas treats Default Assumptions as a published-event source. Compliance subscribes; the seller-side UX subscribes (independently); both consume the same event vocabulary. The strategic-determination brief carries the UX surface question forward.

## Hot spot 5 — Mid-cycle proration scenarios

Four scenarios share an interface but run different formulas: upgrade, downgrade, trial-to-paid, pause/resume. Each demands a slightly different shape, each computes against the original Tax Rule version (or, for resume, against the version current at resume), each has a distinct compliance-evidence shape.

The hot-spot finding: the four formulas should live in `lib/tax/proration.py` as named, individually-testable functions, not as a single proration function with conditional branches. The brownfield assessment will check this.

## Hot spot 6 — Webhook ordering

Marcus's recurring escalation. `subscription.updated` events sometimes arrive after `invoice.created` events for the resulting BillingRun. The race is structural — events from different aggregates with no ordering relationship.

The reshape changes which aggregates own which events but does not eliminate the race. Recommendation: cores publish with sequence numbers, integrators read the sequence number rather than the receive order.

## See also

- [`canvas-events.md`](./canvas-events.md) — the timeline these hot spots interact with.
- [`canvas-context-map.md`](./canvas-context-map.md) — the contexts the hot spots span.
- [`brownfield-assessment.md`](./brownfield-assessment.md) — where each hot spot finds its corresponding code disagreement.
- [`delta.md`](./delta.md) — what changes between OOB position and brownfield finding.
