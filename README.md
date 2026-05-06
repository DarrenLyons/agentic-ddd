# agentic-ddd

> An opinionated codebook for using DDD discovery techniques to tame complexity in AI-agentic engineering — with the skills, agents, prompts and templates that put the methodology into practice.

## What this is

Three claims:

1. AI agents have made code change cheap. The cost that hasn't collapsed is the cost of getting the change wrong, and the rate at which structure drifts has gone up.
2. DDD's strategic patterns — bounded contexts, ubiquitous language, context maps — are the cheapest known way to keep structure stable while everything inside it moves quickly.
3. Event storming, particularly in a hybrid out-of-band-then-in-harness shape, is the discovery technique that makes those patterns concrete for a real product, with agents in the loop.

The repo lays the three claims out as essays, demonstrates them on a worked case study, and ships the toolkit that lets you adopt the methodology on your own product. It is not a generic DDD textbook; there are good ones, and the [`further-reading.md`](./further-reading.md) at the root points at them.

## Four reading paths

**If you want the methodology, ready to drop in.** Go straight to [`toolkit/`](./toolkit/). The SKILL file at [`toolkit/skills/event-storm/SKILL.md`](./toolkit/skills/event-storm/SKILL.md) is the procedure end to end. The brief template at [`toolkit/templates/brief-template/`](./toolkit/templates/brief-template/) is what you fill in for your own product. The role prompts at [`toolkit/prompts/`](./toolkit/prompts/) drop into `claude -p` runs for Stage 1. The agent files at [`toolkit/agents/`](./toolkit/agents/) are the in-harness exemplars to specialise.

**If you want the why before the how.** Read the three essays in [`theory/`](./theory/) in order. Essay 01 makes the case for DDD's strategic patterns in agent-shaped work. Essay 02 sorts which DDD practices transfer cleanly, which change shape, and which invert when the team is mostly agents. Essay 03 develops the hybrid event-storming technique the toolkit implements.

**If you want a worked example before you commit.** Read [`case-study/`](./case-study/) end to end. SnazzyPay is an invented subscription-billing platform; the modelling problem is not. The case study walks the same methodology the toolkit ships, on a product that earns the rigour, and produces the artefacts in the same shapes the toolkit's templates expect.

**If you're new to DDD.** Read [`further-reading.md`](./further-reading.md) first to pick a starter (Vernon's *Distilled* is the shortest path), then come back to Essay 01. The essays assume you know what a bounded context is; the further-reading list assumes you don't, and tells you which book gets you there fastest. The [`glossary.md`](./glossary.md) at the root is the quick reference for terms used across the codebook.

## Directory tree

```
agentic-ddd/
├── theory/             — three essays on why DDD's strategic patterns matter for agent work
├── case-study/         — SnazzyPay, the worked example: brief, OOB positions, canvases, brownfield assessment, delta, recommendations, ADR
├── toolkit/            — the methodology, ready to lift into your own project
│   ├── skills/         — the event-storm skill as a single Claude Code SKILL.md
│   ├── agents/         — Product Owner, Architect, Domain Expert agent exemplars
│   ├── prompts/        — five OOB role prompts that mirror case-study/prompts 1:1
│   └── templates/      — the seven-file brief skeleton you fill in for your product
├── docs/               — supporting images and diagrams
├── glossary.md         — DDD and repo-specific terms, alphabetised
├── further-reading.md  — opinionated reading list, not a bibliography
├── CONTRIBUTING.md     — what this repo welcomes, what it doesn't
└── CHANGELOG.md        — version history
```

## Install

There is nothing to install. The repo is markdown, prompts, and Claude Code skill / agent files. To use the methodology on your own project:

1. Clone or fork the repo.
2. Copy [`toolkit/skills/event-storm/SKILL.md`](./toolkit/skills/event-storm/SKILL.md) into your project's `.claude/skills/event-storm/` directory (or wherever your harness picks up skills).
3. Copy [`toolkit/templates/brief-template/`](./toolkit/templates/brief-template/) into your project, replace the `<!-- replace -->` blocks with your product's specifics, and you have a Stage 0 brief.
4. Copy [`toolkit/agents/`](./toolkit/agents/) into your project's `.claude/agents/` directory, then specialise each agent for your domain (the "fork this for your domain" section at the bottom of each agent file names the work).
5. Run a storm. The SKILL file is the procedure.

The role prompts at [`toolkit/prompts/`](./toolkit/prompts/) work with `claude -p` for Stage 1 OOB runs without any wiring. The agent files work as standard Claude Code agent definitions inside the harness.

## Provenance

Three streams converge in this codebook.

The DDD strategic-patterns vocabulary is Eric Evans's, from *Domain-Driven Design* (2003), and Vaughn Vernon's, from *Implementing Domain-Driven Design* (2013). The patterns the essays lean on — bounded context, ubiquitous language, context map, core domain — are theirs. The argument that these patterns matter more in agent-shaped work, not less, is the codebook's contribution.

The event-storming format is Alberto Brandolini's, from *Introducing EventStorming* (Leanpub, ongoing). The phased structure, the colour-coded sticky-note vocabulary, the big-picture vs design-level distinction — all from him. The hybrid technique developed in Essay 03 is a translation of the format into the agent era; the format itself is unchanged.

The agent / skill / hook architecture the toolkit assumes is Anthropic's Claude Code ecosystem. The toolkit is designed to drop into a Claude Code project; the methodology generalises beyond it. Citations, talks, and OSS reference repos are gathered in [`further-reading.md`](./further-reading.md).

## Licences

Two licences ship with the repo. Code in [`toolkit/skills/`](./toolkit/skills/), [`toolkit/agents/`](./toolkit/agents/), [`toolkit/prompts/`](./toolkit/prompts/), and [`toolkit/templates/`](./toolkit/templates/) is MIT-licensed; see [`LICENSE-CODE`](./LICENSE-CODE). Prose everywhere else — the essays, the case study, the READMEs, the glossary, the further-reading list, this README — is CC-BY-4.0; see [`LICENSE-CONTENT`](./LICENSE-CONTENT). The split is deliberate: the toolkit should be lifted, modified, and shipped into other people's projects without friction; the prose carries the codebook's argument and should be cited rather than rebadged.

## Contributing

[`CONTRIBUTING.md`](./CONTRIBUTING.md) names what the repo welcomes (typo fixes, citations, sharpenings, retro entries from real storms), what it doesn't (scope expansion without prior Discussion, drift toward a generic textbook, voice "improvements"), and the process for substantive additions. Substantive additions go through a Discussion first; the Discussion is where the trade-offs get aired before code lands. Privacy expectations are spelt out there too: do not bring your employer's domain examples in.
