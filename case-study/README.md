# SnazzyPay — a worked big-picture event storm

> [!NOTE]
> **Contents:** [What SnazzyPay is](#what-snazzypay-is) · [Why we storm it](#why-we-storm-it) · [What's in this directory](#whats-in-this-directory) · [Recommended reading order](#recommended-reading-order) · [A note on the citations](#a-note-on-the-citations)

This is the case study the theory essays point at. It exists so the methodology has somewhere to land. SnazzyPay is invented; the modelling problem is not.

## What SnazzyPay is

A subscription-billing platform shaped like Stripe Billing. Multi-tenant, mixed B2B and B2C, US and EU and UK customers in the seat at once. It charges subscriptions, computes tax, generates invoices, runs payments, and issues credit memos when a charge needs reversing.

The team is six engineers. Revenue is real. The codebase is two years old. The rate of change is high enough that the model the team thought they had has drifted from the model the system encodes.

## Why we storm it

Ad-hoc credit memos started getting tangled with scheduled bills. A finance ops person tried to issue a partial refund and the system asked her which BillingRun the refund belonged to — but the original charge was a one-off, not a scheduled run. The bug surfaced a deeper conflation: the codebase treats `Invoice` and `BillingRun` as the same entity, and the team has been carrying that confusion in every conversation about billing for a year.

That is the kind of thing a big-picture storm catches. Not a feature; a vocabulary problem.

## What's in this directory

The artefacts trace the storm front-to-back. Read in order, they walk from "we don't yet know what we're modelling" through "we have a canvas and code disagreements" to "here's the determination the team would carry to the architecture board".

### Brief — what the room knows before the storm starts

- [`brief/00-context.md`](./brief/00-context.md) — the product, the team, the trigger.
- [`brief/01-personas.md`](./brief/01-personas.md) — who SnazzyPay serves and who's in the room.
- [`brief/02-competitors.md`](./brief/02-competitors.md) — the shape of the market.
- [`brief/03-regulatory.md`](./brief/03-regulatory.md) — UK VAT, US sales-tax nexus, EU OSS. Tax is not optional.
- [`brief/04-pain-points.md`](./brief/04-pain-points.md) — what the team complains about.
- [`brief/05-rough-specs.md`](./brief/05-rough-specs.md) — the intended shape, before the storm contradicts it.
- [`brief/06-vocabulary-lock.md`](./brief/06-vocabulary-lock.md) — the canonical term list.

### Prompts — the OOB role packs

- [`prompts/`](./prompts/) — system messages for the five role agents that run out-of-band against the brief before the storm.

### Positions — what each role would say after running OOB

- [`positions/`](./positions/) — one file per role. Drafted from the brief, before the canvas. They disagree.

### Canvases — the storm output

- [`canvas-events.md`](./canvas-events.md) — the timeline.
- [`canvas-context-map.md`](./canvas-context-map.md) — the bounded contexts and their relationships.
- [`canvas-hot-spots.md`](./canvas-hot-spots.md) — where the contention lives.

### Brownfield — what the code says

- [`brownfield-assessment.md`](./brownfield-assessment.md) — the canvas walked against the implied codebase, with file:line citations.

### Determination — what the team carries forward

- [`delta.md`](./delta.md) — what changes between the OOB positions and the brownfield assessment. Per Essay 03, the delta is the load-bearing artefact.
- [`recommendations.md`](./recommendations.md) — concrete proposals, including Tax Rules earning peer canonical-record status.
- [`strategic-determination-brief.md`](./strategic-determination-brief.md) — decision-ready options with trade-offs.
- [`framing-adr.md`](./framing-adr.md) — the ADR the decision-maker writes after reading the brief.
- [`retro.md`](./retro.md) — what worked, what didn't, what we'd run differently.

## Recommended reading order

For a first pass: README → `brief/00-context.md` → `canvas-events.md` → `brownfield-assessment.md` → `delta.md` → `framing-adr.md`. That's the spine. Six artefacts; the rest is supporting evidence.

For practitioners adopting the methodology: read in directory order. The point isn't the SnazzyPay outcome; it's the shape of the work that produces it.

## A note on the citations

The case study cites file paths like `services/billing/runs.py:87` as if the codebase exists. It doesn't. The paths and line numbers are pinned in [`.snazzypay-canonical.md`](./.snazzypay-canonical.md) so every artefact stays paper-consistent. Treat them as the team would treat any code reference in a real storm — load-bearing for the argument, but here, invented.
