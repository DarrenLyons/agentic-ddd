# Glossary

Terms used across the codebook. DDD foundations, event-storming vocabulary, and the repo-specific terms the methodology adds. Each entry is one or two sentences and points at the artefact where the term carries the most weight.

For DDD terms, the canonical sources are Evans (*Domain-Driven Design*, 2003) and Vernon (*Implementing Domain-Driven Design*, 2013); see [`further-reading.md`](./further-reading.md). For event storming, the canonical source is Brandolini (*Introducing EventStorming*). The definitions below paraphrase those sources in the codebook's voice; they are not substitutes for the originals.

The case-study translation token table at [`case-study/framing-adr.md`](./case-study/framing-adr.md) is the worked example of a normative ubiquitous-language artefact. Where a term has a counterpart there, the entry says so.

---

### Aggregate

A cluster of domain objects that change together and are referenced as a unit. The aggregate root is the only entity outside the cluster can hold a reference to. Used in DDD to keep invariants local; useful in agent work because it gives a name to "what stays consistent". Appears in Essay 01 and across [`case-study/canvas-events.md`](./case-study/canvas-events.md).

### Anti-corruption layer (ACL)

A translation boundary between two bounded contexts where their models genuinely diverge. Code on the ACL converts terms one way and back. Mentioned in Essay 01; the codebook does not yet ship an ACL example.

### Big-picture event storming

Brandolini's wide-scope variant. The room maps the whole product at low resolution rather than one feature in detail. Used when the question is "are we modelling this right at all", not "how do we ship feature X". The case study is a big-picture storm.

### Bounded context

The boundary inside which a term means exactly one thing. The most load-bearing strategic pattern in DDD; the pattern Essay 01 argues becomes more important when agents are doing the work, not less. See [`case-study/canvas-context-map.md`](./case-study/canvas-context-map.md) for a worked context map.

### Brief (Stage 0 brief)

The seven-file pack the room writes before the storm starts. Context, personas, competitors, regulatory, pain points, rough specs, vocabulary lock. Stage 1 OOB role agents read it; Stage 2a's canvas references it; the storm becomes coherent because the brief did the cold-start work first. See [`case-study/brief/`](./case-study/brief/) and [`toolkit/templates/brief-template/`](./toolkit/templates/brief-template/).

### Brownfield assessment

The Stage 2b artefact. The canvas walked against the actual codebase, with file:line citations. The point is to surface where the OOB positions and the real code disagree. See [`case-study/brownfield-assessment.md`](./case-study/brownfield-assessment.md).

### Canvas

A Stage 2a artefact: events, context map, hot spots. Three views of the same storm. The canvas is what the team draws together after the OOB positions; the brownfield assessment is what the canvas runs into when it meets the code. See [`case-study/canvas-events.md`](./case-study/canvas-events.md), [`case-study/canvas-context-map.md`](./case-study/canvas-context-map.md), [`case-study/canvas-hot-spots.md`](./case-study/canvas-hot-spots.md).

### Context map

The artefact that names the relationships between bounded contexts: upstream / downstream, shared kernel, conformist, anti-corruption layer. From Evans. The map is what tells an agent where renaming is free and where renaming will break a contract. See [`case-study/canvas-context-map.md`](./case-study/canvas-context-map.md).

### Context-window silo

Repo-specific. The agent-team analogue of a knowledge silo: a piece of convention that a particular agent run knows because it was loaded into that run's context, but which the next agent run has to be told again. Essay 02 develops this.

### Core domain

The bounded context where the product earns its differentiation. DDD's strategic-design move is to invest most of the modelling effort here. The case study identifies three cores plus a regulatory overlay; see [`case-study/canvas-context-map.md`](./case-study/canvas-context-map.md).

### Delta

Repo-specific term. The Stage 3 artefact that names what changes between the OOB positions and the brownfield assessment. Essay 03's load-bearing claim is that the delta is the artefact that earns the hybrid methodology its place. See [`case-study/delta.md`](./case-study/delta.md).

### Domain event

Something that happened in the domain that the business cares about. Past tense. The orange sticky on a Brandolini event-storming wall. See [`case-study/canvas-events.md`](./case-study/canvas-events.md).

### Domain expert

The role that holds the deep knowledge of the domain — clinician, tax accountant, contract lawyer, billing specialist. In an agent team, the domain-expert agent is the one that earns most from specialisation. See [`toolkit/agents/domain-expert.md`](./toolkit/agents/domain-expert.md) and [`case-study/positions/domain-expert.md`](./case-study/positions/domain-expert.md).

### Drift (structural drift)

When the implied model in the codebase moves away from the model the team thinks they have. Cheap-change tools accelerate drift unless the team has structural anchors. Essay 01 develops this.

### Entity

A domain object with an identity that persists over time. Distinct from a value object. Mentioned across the canvases.

### Event storming

Alberto Brandolini's workshop format for surfacing a domain model collaboratively. Sticky notes on a wall, or their digital equivalent, in a phased sequence: events, then commands and policies, then aggregates, then context boundaries. The toolkit's [`toolkit/skills/event-storm/SKILL.md`](./toolkit/skills/event-storm/SKILL.md) is the methodology as an executable skill (Claude Code shape; portable to any harness).

### Framing rules

Repo-specific. The constraints applied to a Stage 0 brief or Stage 1 OOB run that prevent the agents from averaging the room into bland consensus. Encoded in the SKILL file at Stage 0 vocabulary lock.

### Generic subdomain

A part of the domain that is not the product's differentiator and does not earn deep modelling effort. From Evans. The case study uses the term implicitly when ranking which contexts are cores and which are not.

### Greenfield framing

The case where the system does not exist yet. The room reasons from a brief, not from a codebase. Essay 03 argues OOB storming earns its place here; in-harness storming under-reaches.

### Hot spot

The Brandolini-canon name for a place in the storm where the room argues. Marked on its own canvas. The hot spots are usually where the conflations live. See [`case-study/canvas-hot-spots.md`](./case-study/canvas-hot-spots.md).

### Hybrid event storming

Repo-specific. The technique Essay 03 develops: OOB Stage 1, in-harness canvas at Stage 2a, brownfield assessment at Stage 2b, delta at Stage 3. The case study is the worked example. See [`theory/03-hybrid-event-storming.md`](./theory/03-hybrid-event-storming.md).

### In-harness

Repo-specific. An event-storming session where the agent runs in the same harness session as the human, with the codebase loaded. The right shape for Stage 2a and Stage 2b; the wrong shape for Stage 1 because the agent's "roles" are all played by the same conditioned context.

### Out-of-band (OOB)

Repo-specific. An event-storming session where each role agent runs in its own independent one-shot dispatch (Claude Code: `claude -p`; equivalent for other harnesses). No shared context. The right shape for Stage 1 because the role positions disagree honestly; the wrong shape for Stage 2b because no agent has read the code.

### Pivotal event

A domain event that changes the system's state in a way later events depend on. From Brandolini. Often the right place to look for an aggregate boundary.

### Position (OOB position)

Repo-specific Stage 1 artefact. What a single role agent says the events, contexts, and language ought to be, given the brief. Five positions disagree productively; the canvas resolves the disagreements. See [`case-study/positions/`](./case-study/positions/).

### Recommendations

The Stage 4 artefact that turns the delta into concrete proposals the room can act on. See [`case-study/recommendations.md`](./case-study/recommendations.md).

### Repository (DDD pattern)

The collaboration pattern that abstracts persistence behind a domain-shaped interface. Mentioned in Essay 02; the codebook does not develop the pattern in depth.

### Strategic determination brief

The Stage 5 artefact that hands the architecture board (or equivalent decision-maker) decision-ready options with trade-offs. See [`case-study/strategic-determination-brief.md`](./case-study/strategic-determination-brief.md).

### Strategic patterns

Evans's Part IV: bounded context, ubiquitous language, context map, core / generic / supporting subdomains. Distinct from the tactical patterns (aggregates, value objects, repositories). The codebook argues the strategic patterns are the load-bearing ones for agent work; Essay 01 develops the argument.

### Subdomain

A slice of the business problem; the unit the team carves up at the strategic level. Cores, supporting, and generic. Mentioned across the canvases.

### Supporting subdomain

A part of the domain the product needs but doesn't differentiate on. Modelled with care but not with the depth of a core. Mentioned across the canvases.

### Three cores plus overlay

Repo-specific shorthand for the canonical SnazzyPay structure: Subscription Lifecycle, Billing, Tax — three cores — plus Compliance as a regulatory overlay context. The shape is what the case-study canvases settle on. See [`case-study/canvas-context-map.md`](./case-study/canvas-context-map.md).

### Translation token table

Repo-specific. A normative table mapping locked internal terms to customer-facing phrasing across surfaces. Authored by the user-research role. The case study includes one as the translation-policy artefact in [`case-study/framing-adr.md`](./case-study/framing-adr.md). The table is the worked example of a ubiquitous-language artefact at the system's edge.

### Ubiquitous language

The agreement that, inside a bounded context, every artefact uses the same terms with the same meanings. The most load-bearing of DDD's strategic patterns for agent work. Essay 01 develops the case; the [`case-study/brief/06-vocabulary-lock.md`](./case-study/brief/06-vocabulary-lock.md) and the translation token table in [`case-study/framing-adr.md`](./case-study/framing-adr.md) are the worked examples.

### Value object

A domain object defined entirely by its attributes; replaceable, not identified. Distinct from an entity. Mentioned in Essay 02.

### Verification stamps

Repo-specific. Stage 2b output markers that record which canvas claims have been checked against the code. Recorded in the brownfield assessment. See [`case-study/brownfield-assessment.md`](./case-study/brownfield-assessment.md).

### Vocabulary lock

Repo-specific Stage 0 artefact. The canonical term list the room agrees before the storm starts, so Stage 1 role agents disagree about the model rather than disagreeing about what the words mean. See [`case-study/brief/06-vocabulary-lock.md`](./case-study/brief/06-vocabulary-lock.md) and [`toolkit/templates/brief-template/06-vocabulary-lock.md`](./toolkit/templates/brief-template/06-vocabulary-lock.md).
