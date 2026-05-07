# Human Teams vs AI Teams

> [!IMPORTANT]
> **TL;DR:** DDD was developed for human teams, and most of its value transfers cleanly to teams of agents. Some of it changes shape: knowledge silos become context-window silos. Some of it inverts: greenfield framing gets easier with agents, brownfield ratification gets harder. And the bottleneck shifts: from generation to evaluation. Teams that don't notice the shift end up with a generation surplus and an evaluation deficit.

## A scene from a Tuesday

A backend engineer kicks off an agent at 09:30 to add a column to the subscription table, wire it through the API, and update the four call sites that read it. The agent works for forty minutes. The engineer reviews the diff, asks for two changes, and merges at 10:30.

By midday a second engineer has run a different agent on a different feature touching the same table. By the end of the afternoon a third agent has produced a refactor of the column the first agent added — because the column's name turned out to mean something subtly different in the billing-run context than in the subscription-lifecycle context. The first agent didn't know that. Neither did the engineer who reviewed it: the convention had been ratified in a different team's storming session three months ago, and never written down anywhere the agent could read.

This is the new shape of the problem. Generation's faster than it's ever been. Evaluation's roughly as fast as it was. The gap has opened up, and most of what used to be called "engineering practice" was an unconscious balance between the two rates. When the rates change, the practice has to change with them.

DDD is a body of practice. Some of it survives the rate change unaltered. Some of it has to be reshaped. Some of it inverts. This essay sorts the three.

The map:

| Practice or pattern | Human teams | Agent teams | Verdict |
|---|---|---|---|
| Ubiquitous language | Clarity at handoff | Anchor for context windows | Translates directly |
| Bounded contexts | Scaling across teams | Scaling at machine speed | Translates directly |
| Knowledge silos | Person-shaped pathology | Context-window-shaped pathology | Changes shape |
| ADRs and READMEs | Future-human reference | Agent context-loading | Changes shape |
| Greenfield framing | Hard for humans | Easy for agents | Inverts |
| Brownfield ratification | Tractable for humans | Bad for agents | Inverts |
| Bottleneck location | Generation (writing code) | Evaluation (judging code) | Inverts (biggest) |

## What translates directly

Two of DDD's foundational ideas — ubiquitous language and bounded contexts — translate to agent teams without modification. They were good ideas for human teams; they're the same good ideas for agent teams. If anything, agents need them more.

Ubiquitous language is the agreement that, inside a bounded context, every artefact uses the same terms with the same meanings. For human teams the value was clarity at handoff: the engineer reading the spec uses the same words as the analyst who wrote it, so misunderstandings shrink. For agent teams the value is anchor: the agent reading the prompt uses the same words as the agent reading the codebase and the agent reading the test fixtures, so the priors converge instead of diverging. The mechanism's the same. The forcing function's stronger.

Bounded contexts are the agreement that the language only means one thing inside a defined boundary. For human teams the value was scaling: two teams could work on `Invoice` in parallel without one team's choices breaking the other. For agent teams the value is scaling at machine speed: many agents can work on `Invoice` in parallel without colliding, *if* the bounded contexts are real. When they aren't, the agents collide on every shared name.

Other DDD machinery transfers cleanly too. Aggregate roots, repositories, the distinction between application services and domain services, the discipline of keeping side-effects out of pure domain logic — all of it works the same way for an agent as it did for a human. The constraints are about the code, not about who wrote it.

If you have a working DDD practice, don't throw it away when you bring agents in. Keep it. The agent will do better work inside it than outside it.

## What changes shape

Some practice translates only after a translation step.

Knowledge silos in a human team are people who understand a part of the system nobody else does. The classical fix is rotation, pair programming, documentation, brown-bag sessions — get the knowledge out of one head and into several. The pathology: knowledge is local to a person, and the person becomes a bottleneck.

Context-window silos in an agent team look similar but the mechanism's different. A specific agent run has a specific context: the files it loaded, the prompts it received, the conventions it was told about. The next agent run, possibly minutes later, has a different context. Two agents working on the same problem can produce two consistent-looking-but-incompatible solutions, because each had access to half the relevant convention. The pathology: knowledge is local to a context window, and the next window has to be told it again.

The translation: documentation that human teams produced for handoff (architecture decision records, glossaries, README files) becomes documentation that agent teams produce for context-loading. Same artefacts, different consumer. ADRs are now load-bearing in a way they weren't when the only readers were future humans. Future humans are good at filling in gaps. Agents aren't.

The pattern recurs. Code review for humans was about catching bugs and sharing knowledge. Code review for agents is about catching bugs and re-anchoring the agent's context to what the team has decided. The work's similar; the framing's different.

## What inverts

Some practice inverts. The two most striking: greenfield framing, and brownfield ratification.

|              | Greenfield framing | Brownfield ratification |
|--------------|--------------------|--------------------------|
| **Humans**   | Slow — needs senior people in a room for days, often produces partial output | Doable — engineers who lived with the system reconstruct the model from memory |
| **Agents**   | Fast — produces a coherent first cut from a brief in minutes | Fails silently — the code looks deliberate, the agent has no signal for what was a careful decision and what was typed in haste |

The diagonal is the point. Humans are best at the work agents are worst at, and vice versa.

Greenfield framing is the work of getting from "we want to build a billing system" to "here are the bounded contexts, the events, the language, the tactical patterns". For human teams this was hard. It required senior people in a room for a day or two. The output was often partial — the team had to imagine the system's behaviour before it existed. Junior teams found it especially hard, because they had no priors to draw on.

Agents are good at greenfield framing. Give an agent a brief, and it'll produce a coherent first cut of events, contexts, and language in minutes. It'll be wrong in places — the priors are an average of every billing system the agent has seen — but it'll be coherent enough to argue with. Argument's cheap. A team of one human plus several role-prompted agents can iterate on a domain model in a morning that would have taken a senior team a week.

Brownfield ratification is the opposite work: getting from "this is the existing system" to "these are the bounded contexts the system actually has, and here's what the language actually means in practice". For human teams this was tractable. Senior engineers who'd lived with the system for years could reconstruct the model in their heads and write it down.

Agents are bad at brownfield ratification. They can read the code, but the code reflects accumulated decisions an agent has no way to weigh. Every refactored module looks deliberate. Every name looks intentional. The agent has no access to the meeting where the team decided the name, and no signal for which names were considered carefully and which were typed in haste. Brownfield work is where domain experts who lived with the system get more valuable, not less — they hold the ratification context that no agent can reconstruct.

The inversion's uncomfortable for teams who assumed agents would help them most with the systems they already have. The opposite is closer to the truth. Agents help most where there's nothing yet, and least where there's something messy.

## What shifts the bottleneck

The biggest shift is the bottleneck moving from generation to evaluation.

|              | Generation (writing code) | Evaluation (judging code) |
|--------------|----------------------------|----------------------------|
| **Human teams** | Expensive — the bottleneck most engineering practice was organised around | Cheap — code review and testing were a smaller share of the cycle |
| **Agent teams** | Free — agents produce more code than the team can review, on demand | Expensive — the new bottleneck; the team must judge whether the code is right |

In a human team the rate-limiting step was writing code. Most engineering practice — pair programming, code review, sprint planning, story estimation, all of it — was organised around the constraint that writing code was expensive. The team optimised for getting the right code written. Evaluation (code review, testing, QA) was a smaller share of the cycle.

In an agent team the rate-limiting step is judging code. Generation's roughly free — the agent will produce more code than the team can review, on demand. The bottleneck is now whether the team can tell whether the code's right. That's a different kind of work, and most teams are under-equipped for it because they trained for the previous bottleneck.

The shift has implications. Code review becomes more important, not less. Tests that pin down behaviour — including the boring ones nobody wanted to write because the behaviour was obvious — become more important too. The obvious behaviour is now generated by something that doesn't share the team's intuition for what's obvious. Domain-driven testing (testing against ubiquitous language and bounded-context contracts) becomes the cheapest way to keep evaluation tractable. The alternative is reviewing every diff line by line.

A team that doesn't notice the shift will produce a generation surplus: more code than it can verify, accruing as a liability. Teams in this state often describe themselves as "moving fast" while bug counts and rework rates climb. The fast part is real. The cost: the team's paying down evaluation debt instead of shipping.

## In practice

The move is to invest in evaluation infrastructure before scaling agent generation.

Get the ubiquitous language written down. The agent prompts, the code, the tests, the docs all need to use the same words with the same meanings. A glossary that lives in the repo and is referenced from agent prompts is a higher-leverage artefact than another agent.

Treat ADRs and READMEs as agent context, not just human reference. Write them with the assumption that an agent will load them at the start of a session. Optimise for legibility to a context window with a limited budget.

Shift code-review weight onto domain rules: does this code use the right names, in the right contexts, with the right contracts? Bug-hunt review is cheap, and increasingly automatable. Convention-check review is what humans are now uniquely good at — they hold the ratification context the agents lack.

Resist the urge to add agents to brownfield work first. Most teams' instinct is to point agents at the messiest module and ask them to clean it up. That's the work agents are worst at. Point them at greenfield work instead — a new service, a new feature, a fresh bounded context. Use humans plus agents for ratification work, with humans steering.

## See also

- [01 — Taming Complexity with DDD](./01-taming-complexity-with-ddd.md) — why structural patterns become load-bearing once change is cheap.
- [03 — Hybrid Event Storming](./03-hybrid-event-storming.md) — the technique that uses the strengths above (greenfield framing) and compensates for the weaknesses (brownfield ratification).
- [Further reading](../further-reading.md) — Vernon, *DDD Distilled* (the patterns that translate); Hohpe, *The Software Architect Elevator* (why evaluation infrastructure pays for itself).
