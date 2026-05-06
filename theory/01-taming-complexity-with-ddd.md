# Taming Complexity with DDD

> **TL;DR:** AI agents have made code change cheap. The hidden bill is structural drift, accelerating faster than any human team has produced before. DDD's strategic patterns — bounded contexts, ubiquitous language, context maps — are designed for the things that should stay stable while everything inside them moves. Without that scaffolding, agentic work compounds entropy faster than value.

## The cost that nobody priced in

A year ago a senior engineer would scope a refactor over a sprint. Now an agent does the same refactor over lunch. The work that used to fill a week — read the module, find the call sites, propose a new shape, get review, land it — takes an hour with an agent loop and a competent reviewer. The cost of changing code has collapsed.

What hasn't collapsed is the cost of getting the change wrong. If anything, that cost has gone up. When a refactor took a week, a misnamed concept survived the sprint and then someone caught it in review. When a refactor takes an hour, the misnamed concept ships. By Friday three more agents have built on top of it. By the following Friday the concept has spread through six modules and a dozen tests, and undoing it is a whole new piece of work.

This is the cost that nobody priced in. Cheap change is only cheap if the structure underneath it is stable. When the structure is itself drifting — a name that meant one thing in January means something subtly different by March — every cheap change pays a small tax. The tax compounds.

Drift was always a problem in software. The difference now is rate. Human teams produce drift at human rates: a few unfortunate decisions per quarter, caught at retro. Agent teams produce drift at machine rates: a few unfortunate decisions per day, never caught at all because nobody is doing the retro. The same forcing function that makes change cheap also accelerates the entropy.

The accounting here matters. If the cheap-change saving is two days a week per developer, and the drift tax is half a day a week paid by every developer touching the affected module, and the affected modules grow by one a fortnight, the saving runs out in roughly a quarter. After that the team is paying the drift tax with no offsetting saving. The trajectory is not theoretical; it is what teams running agent loops without structural anchors report after a few months.

## What stays stable while everything moves

DDD has been around long enough to have collected a reputation. The reputation is roughly: "tactical patterns useful, strategic patterns over-engineered, big-up-front-modelling out of fashion." That reputation was earned in a world where change was expensive and modelling was expensive and the goal was to get both done at once.

In an agent-shaped world the reputation is wrong. The strategic patterns (bounded contexts, ubiquitous language, context maps) are the patterns designed for the case where everything *inside* a structure moves quickly and the structure itself has to hold. They price stability separately from change.

A bounded context says: inside this boundary, the language means one thing. `Invoice` here is the thing the customer pays. `Invoice` over there in the billing-run service is the thing generated when a billing cycle closes — a different concept that happens to share a name. The boundary is what lets two teams (or two agents) work on `Invoice` in parallel without colliding, because the boundary is what the language is anchored to.

Ubiquitous language says: inside the bounded context, every artefact uses the same terms with the same meanings. The code, the tests, the requirements, the agent prompts, the diagrams. There is one canonical word for `BillingRun` and it is used everywhere or it is not used at all. Synonyms are bugs.

Context maps say: between bounded contexts, the relationship is explicit. This context is upstream of that one. This pair shares a kernel. This boundary is anti-corruption. The map is what tells an agent where it can change a name freely (inside the boundary) versus where renaming will break a contract (across the boundary).

These three patterns sound abstract until you watch what happens without them. Without a bounded context, an agent renames `Invoice` to `BillingDocument` in service A on Tuesday, and on Thursday a different agent in service B inherits the old name through a shared library, and on the following Monday a third agent writes a migration that assumes both names refer to the same database table. None of the three agents did anything wrong inside their own scope. The structure didn't hold.

## Stability is a deliberate choice

The mistake is treating stability as the default. It is not. Code naturally drifts; that is its resting state. Stability is a thing you have to build and maintain, and the patterns above are the cheapest known way to build it.

A team running an agent loop without bounded contexts is not getting "agile" or "lightweight" software. They are getting drift at a rate proportional to the number of agents they have running. Doubling the agents doubles the drift. The cost of drift is paid in the next change — which is also cheap, by hypothesis, but progressively less so as the structure decays.

A team running an agent loop *with* bounded contexts gets something different. Inside each context the work is cheap and stays cheap: agents can rename, restructure, refactor, rewrite tests, change data models, all at machine speed, because the language is anchored. Across contexts the work goes through a deliberate channel: a context-map relationship, a published contract, or an anti-corruption layer that makes the cost of crossing the boundary visible. The cheap things stay cheap. The expensive things stay legibly expensive.

This is not new advice. Evans wrote most of it down in 2003, and Vernon refined it through the 2010s. What is new is the *force* the advice carries. In a world of slow human teams, a sloppy bounded context cost you a quarter. In a world of fast agent teams, a sloppy bounded context costs you a week, and the week recurs.

## Why agents make strategic patterns load-bearing

There is a related observation worth stating directly. Agents are good at tactical work and bad at strategic work, in roughly the same way a fast typist is good at typing and bad at deciding what to type.

A modern coding agent can take a clear specification and turn it into working code, including tests, in minutes. Give the same agent a vague specification — "build the billing service" — and the result is a confidently-written, internally-consistent, completely-wrong system. The agent does not lack capability; it lacks anchor. With no fixed reference, it constructs one from whatever priors it has, and the priors are an average of everything in its training data, which is not your domain.

Bounded contexts and ubiquitous language are anchors. They are the concrete, project-specific reference frame that tells the agent what `Invoice` means in your system, what is inside the boundary and what is outside, what the relationship is to the next context over. Without that frame the agent is averaging. With it, the agent is local.

This is why the strategic patterns are load-bearing in a way they weren't before. When the bottleneck was developer time, the patterns were a nice-to-have, a way of making the team's mental model legible. When the bottleneck is agent steering, the patterns are the steering wheel.

## The fix is structural, not procedural

A common reaction to this argument is to add process: more reviews, longer specifications, slower agent loops, gated commits. These are procedural fixes for a structural problem. They slow agents down without fixing the underlying drift.

The structural fix is to do the discovery work that produces the bounded contexts and the ubiquitous language, and then keep them current. This is what the methodology in this codebook is for. Event storming surfaces the events the domain actually has. Strategic-determination work decides which clusters of events form bounded contexts and how those contexts relate. Vocabulary locks turn the agreed terms into ratified language that agents can be told to use. Context maps make the relationships explicit so cross-context changes are visible.

None of this is heavy. A whole-product event storm takes a day. A vocabulary lock for a service takes an afternoon. A context map fits on one page. The cost is roughly one to two days per quarter for a service with active development, and the payoff is that every cheap change inside the structure stays cheap, instead of paying the drift tax forever.

The trade is real but lopsided. A day of structural work buys months of cheap, accurate agent work. The same day skipped buys months of cheap, increasingly inaccurate agent work, with the inaccuracy compounding at machine speed.

## In practice

If you are running agent loops on a non-trivial codebase and the work is starting to feel like it produces more friction than progress, the diagnosis is almost always structural drift, not agent capability. The fix is not a better model or a longer prompt. It is the boring, well-understood DDD discovery work that lets agents move freely *inside* a stable structure.

Concretely, three moves earn their keep:

First, run a whole-product event storm to surface the actual events your domain produces. Not the ones the architecture suggests; the ones the business actually uses. Two hours with the people who know the domain will produce a list that immediately exposes which events are conflated and which boundaries are imaginary.

Second, take that list and decide bounded contexts. Each context owns a chunk of the events and a vocabulary specific to those events. Write the vocabulary down. Make it canonical. Tell agents which words belong in which context.

Third, draw the context map. Which contexts are upstream of which? Which share a kernel? Where do you need an anti-corruption layer? Cross-context relationships are where most agent-induced drift happens, because agents do not naturally see the seam.

These three artefacts — events, contexts with vocabulary, map — are what make the rest of the methodology in this codebook work. Hybrid event storming (covered in Essay 03) is the technique that produces them efficiently in an agent-augmented team. The framing rules and verification stamps (coming in v1.1) are how you keep the artefacts current.

## See also

- [02 — Human Teams vs AI Teams](./02-human-teams-vs-ai-teams.md) — what the bottleneck shift actually looks like in practice.
- [03 — Hybrid Event Storming](./03-hybrid-event-storming.md) — the technique that produces the bounded contexts and vocabulary efficiently.
- *Framing rules and verification stamps* (coming in v1.1) — how to keep the structural artefacts current as the codebase evolves.
- [Further reading](../further-reading.md) — Evans (DDD foundations); Vernon, *DDD Distilled* (the strategic patterns without the encyclopaedia); Hohpe, *The Software Architect Elevator* (why structure has to outlive the team that wrote it).
