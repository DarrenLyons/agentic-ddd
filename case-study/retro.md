# Retro

> Reflection on what worked, what did not, and what we'd run differently. Written by the facilitator after [`framing-adr.md`](./framing-adr.md) landed. The retro is honest, not exemplary — the storm was useful and imperfect.

## What worked

### The OOB stage produced load-bearing disagreement

The five role positions ([`positions/`](./positions/)) disagreed in places that mattered. The architect and the domain expert disagreed on the cost of Tax Rules promotion; the product owner and the architect disagreed on whether Tax & Proration Tracking is one customer-facing surface or two; user research and the product owner disagreed on how aggressively to lock terms close to user vocabulary. Each disagreement surfaced a real trade-off the storm then had to settle.

Without the OOB stage we would have settled the disagreements implicitly, with the loudest voice winning. With it, the disagreements were named, written down, and carried into Stage 2a as inputs. The canvas's hot spots are the disagreements that the canvas couldn't resolve cleanly; the strategic-determination brief is the surface where the unresolved disagreements get presented to the architecture board.

### The brownfield walk had specific citations

The three named deltas in [`brownfield-assessment.md`](./brownfield-assessment.md) are tied to specific file:line locations. The constructor parameter at `services/billing/runs.py:87`. The migration at `db/migrations/0042_invoice_billing_run_fk.sql:1-12`. The fixture at `tests/fixtures/billing.py:34`. Each citation is a place an engineer can open and read.

This was useful in two ways. First, it made the disagreements with the canvas concrete — "the schema disagrees" is a vague claim, "the schema disagrees at this exact migration with this exact unique-index constraint" is a specific one. Second, it gave the recommendations a stable foundation; every action in [`recommendations.md`](./recommendations.md) maps to a citation, and the architecture board could verify each by reading the code.

### The vocabulary lock saved time

The nine locked terms in [`brief/06-vocabulary-lock.md`](./brief/06-vocabulary-lock.md) came through Stage 1 cleanly with one slip per role. Stage 2a did not arbitrate between competing names. By contrast, the supporting-context names (Tax Computation, Tax Rules, etc.) were not locked, and Stage 2a spent twenty minutes settling whether "Customer Profile" or "Customer" or "Account" was the right name for the upstream-shared-kernel context. Evidence that the lock principle should extend further than nine terms.

## What did not work

### The brief was too long

The brief came in at roughly six thousand words across seven files. Three of the five OOB roles read it carefully; two read it selectively. Each role pattern-matched to the section that felt most relevant and skipped the rest. The next storm should consider a layered brief — a shared core (~2,000 words) every role reads, with role-specific deep-dive sections that supplement it.

### The canvas-events Mermaid diagram was over-detailed

The sequence diagram in [`canvas-events.md`](./canvas-events.md) tried to capture every event from registration through credit memo. It became dense enough that two of the five reviewers in Stage 2b said they read the prose and skipped the diagram. The diagram is correct; it is also denser than it needs to be.

Lesson: the canvas-events diagram should show the headline shape (registration → BillingRun → Invoice → mid-cycle change → credit memo) and let the prose carry the detail. The full event list is reference; the diagram is orientation.

### Stage 2b ran long

The brownfield walk was scheduled for one day; it took three. The team was conscientious — every claim in the canvas got walked against the code, and the result is that [`brownfield-assessment.md`](./brownfield-assessment.md) has more depth than originally planned. But the schedule overrun cost the storm three working days of architect time that other in-flight work needed.

Lesson: budget Stage 2b at twice the planned duration for any storm where the codebase has not been audited recently. Or, alternatively, scope Stage 2b to specific canvas claims rather than every claim, with the rest of the codebase walked in follow-up sessions.

## What we'd do differently

If we ran this storm again, three changes:

1. **Layered brief.** Shared core (~2,000 words), role-specific deep-dives (1,000–2,000 words per role) that the OOB stage points each role at explicitly.
2. **Lock more terms in the vocabulary list.** Add the supporting-context names. Add the relationship-pattern vocabulary (upstream-shared-kernel, customer-supplier, conformist, partner). The prevention cost is small; the time savings at Stage 2a are real.
3. **Budget Stage 2b at three days minimum** for any storm with a 2+ year codebase. Or scope Stage 2b to specific canvas claims, with explicit follow-up sessions for the rest.

## What the storm did not surface

A retro is incomplete if it only celebrates what the storm caught. Three things the storm did not surface that the team only realised in hindsight:

### The webhook race is not solved by Recommendation 3 alone

[`canvas-hot-spots.md`](./canvas-hot-spots.md) Hot Spot 6 acknowledged that Recommendation 3 (the published-event vocabulary) only partly addresses Marcus's webhook race. The recommendation gives integrators a sequence-number-driven read pattern, but the API surface still delivers events in the order the API decides. The full webhook redesign is a follow-up storm.

The team should have flagged this earlier than it did. We accepted the partial fix at Stage 2a; we should have insisted on the follow-up storm scope being committed in this storm's framing ADR. As it stands, the follow-up is informally agreed but not formally scheduled.

### The Default Assumptions UX nudge is under-specified

User research argued for a visible nudge in the seller-side UX when a customer runs as B2C-by-default for >90 days. Compliance argued for a Compliance flag fed by the same event. The recommendations and the framing ADR adopted both, fed by one event. The shape of the user-side nudge — what it says, where it appears, what action it invites — is not specified anywhere in the storm artefacts.

The team should have produced a small UX spec at Stage 2a or in the framing ADR. As it stands, the nudge is the kind of work that lands implementation-first and gets specified retroactively, which is exactly the failure mode the storm was meant to avoid.

### The cross-store consistency model is acknowledged but not designed

Recommendation 3 introduces a cross-store consistency problem (cores write to one database, audit log subscribes from a separate event-stream store). The recommendation says "eventual consistency with reconciliation"; the framing ADR makes the platform team responsible for the reconciliation job. Neither artefact specifies the failure-mode handling: what happens when the event store is unavailable, how long the cores wait before falling back, what the dead-letter queue's retention is.

This is the right level of un-specification at storm time — the storm produced a determination, not an implementation plan. But the next storm or the engineering plan that follows must own the specification before any code lands.

## A note on the methodology

This was the team's first hybrid event storm. The OOB Stage 1 produced disagreement that survived synthesis at Stage 2; the next storm reuses this shape. The OOB roles should be different across storms — the architect role is reusable; the product-owner-of-billing role is not the same as the product-owner-of-tax role. Each storm spec'es its own role set in the brief.

## See also

- [`strategic-determination-brief.md`](./strategic-determination-brief.md) — the brief that preceded the framing ADR.
- [`framing-adr.md`](./framing-adr.md) — the determination.
- [`recommendations.md`](./recommendations.md) — what the team carries forward.
