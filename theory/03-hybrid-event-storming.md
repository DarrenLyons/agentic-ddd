# Hybrid Event Storming

> [!IMPORTANT]
> **TL;DR:** Pure in-harness event storming with agents under-reaches greenfield framing because the agents end up averaging the team's existing assumptions. Pure out-of-band storming with role-prompted agents under-reaches operational reality because none of the agents has read the codebase. The hybrid technique — out-of-band Stage 1, canvas Stage 2a, brownfield Stage 2b — recovers both. The delta between the out-of-band positions and the brownfield reality is the artefact that earns the methodology its place.

## A storm that didn't quite work

A team at SnazzyPay sat down to event-storm their billing platform on a Wednesday morning. Three engineers, two product people, one domain expert from finance. They had a good facilitator. They had stickies. They had a wall.

By the afternoon they had a timeline of about sixty events, a rough map of contexts, and a vocabulary list everybody had nodded along with. The session felt productive. Two weeks later, when the team tried to use the artefacts to scope a refactor, they found everyone had been agreeing on the words while meaning different things by them. `Invoice` had been on the wall. `BillingRun` had been on the wall. Several engineers were using `Invoice` to mean what others were calling `BillingRun`. The proration logic in `lib/tax/proration.py` reflected one of the meanings; the customer-facing API used the other. Nobody had noticed.

The storming session hadn't surfaced the conflation because nobody in the room was incentivised to find it. The conversation had moved at the pace of social agreement. Conflations got smoothed over to keep the conversation going. The artefacts looked clean. They weren't.

This is the failure mode pure in-room storming has always been vulnerable to. An agent loop in the same room doesn't fix it. If anything, it accelerates the smoothing: an agent producing the canvas summary is even better at making everyone's contributions look coherent than a human facilitator. That's what summarisation models are trained to do.

## Why pure in-harness storming under-reaches

The "in-harness" version of agent-augmented event storming runs in the same context as the team. One Claude session, one human, the codebase loaded, and prompts that ask the agent to take various roles (product owner, architect, domain expert) in turn.

The setup looks attractive. The agent already has the code in context, so it can ground its suggestions in real file paths. The human iterates with it quickly. The whole thing happens in one room, with one tool.

What it gives up is independence. Every role the agent plays is played by the same context window — same files loaded, same priors, same conversation history. Ask the in-harness agent to be the architect, and you'll get architect-flavoured opinions. Ask it to be the domain expert two minutes later, and the domain-expert opinions will have been quietly conditioned by the architect opinions it just generated. The conversation's the same conversation.

The result is fluent and shallow. The agent will produce a perfectly readable storming output that reflects the human's existing assumptions, plus one or two of the agent's own consensus priors. It rarely surfaces the conflations pure in-room storming missed — the in-harness agent is shaped by the same room.

For greenfield framing this is a serious limitation. Greenfield is precisely where the team's priors are wrong — the system doesn't exist yet — and where independent challenge would be most useful. An in-harness agent is the wrong shape of help.

## Why pure out-of-band storming under-reaches

The "out-of-band" (OOB) version goes the opposite way. Different agent sessions, run independently, each told to play a specific role: product owner in one session, architect in another, domain expert in a third, compliance reviewer in a fourth, user researcher in a fifth. None of the sessions sees the others. Each produces a written *position* — what that role thinks the events, contexts, and language ought to be, given a brief.

This works well for greenfield framing. The five positions disagree, sometimes sharply. The product owner foregrounds outcomes the architect thinks are minor. The compliance reviewer surfaces constraints the domain expert had taken as given. The user researcher reframes the goal in language nobody else used. The disagreements are real, because the sessions are independent. The team facilitating the storm reads the five positions cold and spots things none of the sessions noticed alone.

What OOB storming gives up is contact with the actual codebase. None of the role-prompted agents has loaded `services/subscriptions/lifecycle.py` or `lib/tax/proration.py`. They're reasoning from the brief, not from the code. Their positions are about how the system *ought* to be modelled, not how it currently is.

For greenfield framing that's the right limitation to accept. There's no codebase yet, so reasoning from the brief is the only option — and the OOB technique does it well.

For brownfield work it's a fatal limitation. A team running OOB storming on a system that already exists will produce five role-positions describing an idealised model. The model will have things in common with the actual system, but the differences won't be visible from inside the OOB output. The team will adopt the positions and then discover, over the next month, that the model and the codebase don't agree.

## The hybrid

Compare the three approaches at a glance:

| Approach | Greenfield framing | Brownfield reality | Independent challenge | Failure mode |
|---|---|---|---|---|
| Pure in-harness | Under-reaches (smoothing) | Sees the codebase | None — single context window | Fluent and shallow |
| Pure OOB | Strong (independent priors) | Misses entirely | Five role-positions disagree | Idealised model that drifts from code |
| Hybrid | OOB Stage 1 covers it | Stage 2b ratifies | Stage 1 + 2a synthesis | Catches both — delta is the artefact |

The hybrid technique runs OOB Stage 1 and brownfield Stage 2 in sequence, with a canvas stage in between, and treats the delta between Stage 1 and Stage 2 as the load-bearing artefact.

```mermaid
graph LR
    Brief[Brief] --> S1[Stage 1<br/>OOB Positions]
    S1 --> P[5 positions/*.md<br/>Independent role views]
    P --> S2a[Stage 2a<br/>Canvas Synthesis]
    S2a --> Cv[canvas-events<br/>canvas-context-map<br/>canvas-hot-spots]
    Cv --> S2b[Stage 2b<br/>Brownfield Ratification]
    S2b --> Bf[brownfield-assessment]
    Cv --> D[The Delta]
    Bf --> D
    D --> R[Named, scoped<br/>refactors]

    style S1 fill:#5DADE2,stroke:#333,color:#fff
    style S2a fill:#52BE80,stroke:#333,color:#fff
    style S2b fill:#A569BD,stroke:#333,color:#fff
    style D fill:#FF6B35,stroke:#333,color:#fff,stroke-width:3px
```

**Stage 1 — out-of-band positions.** Five role-prompted agent sessions, run independently, each producing a written position from the brief. Greenfield framing is what this stage is for. Output: five `positions/*.md` files, one per role, around 1,500 words each, deliberately uninformed by the codebase.

**Stage 2a — canvas synthesis.** The team (humans plus a facilitator-agent in the same harness) reads the five positions and synthesises them into canvas artefacts: an event timeline, a context map, a hot-spot list. This is where conflations between roles surface — the architect's `Invoice` versus the domain expert's `Invoice` — and where the team consciously chooses which version of each disagreement to carry forward. Output: `canvas-events.md`, `canvas-context-map.md`, `canvas-hot-spots.md`.

**Stage 2b — brownfield ratification.** The same team, now augmented with an agent that has actually loaded the codebase, walks the canvas against the real system. Where does the canvas match the code? Where does it differ? Where does the code suggest a context boundary the canvas missed, and where does the canvas suggest a boundary the code doesn't honour? Output: `brownfield-assessment.md`.

**The delta.** The difference between Stage 2a (what the canvas says the system should be) and Stage 2b (what the codebase shows it currently is) is the artefact the methodology earns. It's a list of specific, named places where the model and the implementation disagree, with enough context that each disagreement can be acted on.

Compare that to the failure modes. Pure in-harness storming would have produced one canvas, conditioned by the same context window throughout. It would have missed the model-versus-code disagreements: no independent voice was available to flag them. Pure OOB storming would have produced five idealised positions and stopped — the team would have synthesised, but never ratified against the code. The hybrid catches both.

## A worked example

SnazzyPay's storm surfaces the Subscription-Lifecycle / Billing-Outcome conflation in exactly this shape.

In Stage 1, the architect's position treats `Invoice` as the canonical billing artefact: a record of what the customer owes, generated when a billing cycle closes. The domain expert's position treats `Invoice` as the outcome of a longer subscription-lifecycle process, with `BillingRun` as a separate scheduling artefact. The product owner's position uses `Invoice` casually, the way customers do — meaning whatever the customer sees on the screen labelled "Invoice" — and is silent on `BillingRun`.

In Stage 2a, the canvas team reads the three positions side by side and notices the conflation. They split the events: lifecycle events (subscription started, plan changed, proration applied) live in a Subscription-Lifecycle context with `BillingRun` as the boundary artefact. Outcome events (invoice generated, payment captured, credit memo issued) live in a Billing-Outcome context with `Invoice` as the boundary artefact. The two contexts have an explicit upstream-downstream relationship.

In Stage 2b, the team walks the canvas against `services/subscriptions/lifecycle.py`, `services/billing/runs.py`, and `services/billing/invoices.py`. The code agrees with the canvas in two places and disagrees in three. The disagreements get logged in `brownfield-assessment.md`. Each one is a specific named location: a function that takes `invoice_id` but is called from inside a `BillingRun` constructor; a database constraint that ties `Invoice` rows to `BillingRun` rows in a way that prevents a credit memo from being issued without a corresponding billing run; a test fixture that names a `BillingRun` instance `invoice`.

These three disagreements are the delta. They're now the unit of work. Each one is a named, scoped, plausibly tractable refactor. The team doesn't need to redesign the system — they need to land three specific changes that bring the implementation into alignment with the model the canvas chose.

The case study in this codebook walks the storm in full. The artefacts — `case-study/canvas-events.md`, `case-study/canvas-context-map.md`, `case-study/brownfield-assessment.md`, `case-study/delta.md` — work through every stage of the storm and the disagreements it surfaces.

## Why the delta is the artefact

A team that adopts the canvas without doing the brownfield ratification has an idealised model and a real system that increasingly disagree. The disagreement compounds: every refactor that uses the model's language pulls the system in one direction; every refactor that uses the codebase's existing language pulls it the other way. After a quarter the team has both the original drift and a model that no longer matches.

A team that does the brownfield ratification but skips the OOB stage has a description of the current system, with all its existing conflations baked in. The description is accurate but it isn't corrective. The team's existing assumptions are still its priors, and the description reflects those priors.

The hybrid produces an artefact the other two don't: a list of named places where an independently-derived model disagrees with the current implementation, *and* the team's reasoned choice about which disagreements to act on. That list is the unit of work for the next quarter. It's the bridge between strategic discovery (what should the model be?) and tactical work (what change do we actually land next?).

## In practice

The skill that implements this technique is in `toolkit/skills/event-storm/SKILL.md`. It walks Stages 0 through 2b, with framing rules at each stage, verification stamps the facilitator must apply, and templates for each output artefact.

The case study at `case-study/` is the worked example. It uses SnazzyPay as the synthetic domain, runs the full storm, and produces the artefacts. The case study is the place to look if you want to see what the output of each stage looks like in practice; the skill is the place to look if you want to run a storm yourself.

Run the case study first as a read-through (about an hour). Then run the skill on a real system the team owns. Start small. A single bounded context with one or two known conflations is enough to feel the difference between this technique and a one-room whiteboard storm. Whole-product big-picture storming is a later move — the skill supports it, but the cost is higher, and the team should have done at least one focused storm first.

## See also

- [01 — Taming Complexity with DDD](./01-taming-complexity-with-ddd.md) — why bounded contexts and ubiquitous language are load-bearing in agent-augmented work.
- [02 — Human Teams vs AI Teams](./02-human-teams-vs-ai-teams.md) — why the bottleneck shifts from generation to evaluation, and what that means for storming practice.
- The event-storm skill: `../toolkit/skills/event-storm/SKILL.md`.
- The SnazzyPay case study: `../case-study/` — the worked example, end to end.
- [Further reading](../further-reading.md) — Brandolini, *Introducing EventStorming* (the technique this builds on); Vernon, *DDD Distilled* (strategic patterns the canvas stages produce).
