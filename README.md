# agentic-ddd

> A codebook for keeping software understandable when AI agents are doing most of the typing.

## The short version

AI agents have made changing code cheap. The thing that hasn't got cheap is making sure the change is the *right* one. Bad calls now stack up faster than humans used to notice them, and the result is software that drifts into shapes nobody chose.

This repo argues that an old set of techniques — Domain-Driven Design's strategic patterns, with event storming as the discovery method — works *harder* when agents are in the loop, not less. Three short essays make the case. A worked example (SnazzyPay, an invented subscription-billing platform) shows the methodology end to end. A drop-in toolkit lets you adopt it on your own project.

It is not a generic DDD textbook. There are good ones already; [`further-reading.md`](./further-reading.md) points at them.

## Where to start

**Want the methodology, ready to drop in?** Open [`toolkit/`](./toolkit/). The skill at [`toolkit/skills/event-storm/SKILL.md`](./toolkit/skills/event-storm/SKILL.md) is the procedure end to end. The brief template at [`toolkit/templates/brief-template/`](./toolkit/templates/brief-template/) is what you fill in for your product. The role prompts at [`toolkit/prompts/`](./toolkit/prompts/) drop straight into a one-shot agent dispatch (Claude Code's `claude -p`, or your harness's equivalent). The agents at [`toolkit/agents/`](./toolkit/agents/) are exemplars to specialise for your domain.

**Want the why before the how?** Read the three essays in [`theory/`](./theory/) in order. Essay 01 makes the case. Essay 02 sorts which DDD techniques survive the move to agent teams, which change shape, and which invert. Essay 03 develops the hybrid event-storming technique the toolkit implements.

**Want a worked example before you commit?** Read [`case-study/`](./case-study/) end to end. SnazzyPay is invented; the modelling problem isn't. The case study walks the same methodology the toolkit ships, on a product that earns the rigour, and produces the artefacts in the shapes the toolkit's templates expect.

**New to DDD?** Read [`further-reading.md`](./further-reading.md) first to pick a starter — Vernon's *Distilled* is the shortest path — then come back to Essay 01. The [`glossary.md`](./glossary.md) at the root is your quick reference for terms used across the codebook.

## Directory tree

```
agentic-ddd/
├── theory/             — three essays on why DDD's strategic patterns matter for agent work
├── case-study/         — SnazzyPay, the worked example: brief, positions, canvases, brownfield, delta, recommendations, ADR
├── toolkit/            — the methodology, ready to lift into your own project
│   ├── skills/         — the event-storm skill as a single SKILL.md (Claude Code shape, portable to any harness)
│   ├── agents/         — Product Owner, Architect, Domain Expert exemplars
│   ├── prompts/        — five role prompts that mirror case-study/prompts 1:1
│   └── templates/      — the brief skeleton you fill in for your product
├── docs/               — supporting images and diagrams
├── glossary.md         — DDD and repo-specific terms, alphabetised
├── further-reading.md  — opinionated reading list, not a bibliography
├── CONTRIBUTING.md     — what this repo welcomes, what it doesn't
└── CHANGELOG.md        — version history
```

## Install

There is nothing to install — the repo is plain markdown. The skill, agent, and prompt files use Claude Code conventions as the reference shape and adapt cleanly to other harnesses (Cursor, Cline, Aider, Codex CLI, plain LLM APIs). To use the methodology on your own product:

1. Clone or fork.
2. Copy [`toolkit/skills/event-storm/SKILL.md`](./toolkit/skills/event-storm/SKILL.md) into wherever your harness picks up skills (Claude Code: `.claude/skills/event-storm/`; Cursor: `.cursor/rules/`; Cline: `.clinerules/`).
3. Copy [`toolkit/templates/brief-template/`](./toolkit/templates/brief-template/) into your project and replace the `<!-- replace -->` blocks with your product's specifics — that's your Stage 0 brief.
4. Copy [`toolkit/agents/`](./toolkit/agents/) into your harness's agent directory (Claude Code: `.claude/agents/`; Cursor: rule files in `.cursor/rules/`; other harnesses: see [`toolkit/README.md`](./toolkit/README.md#adapting-for-your-harness)). Specialise each agent for your domain — the "fork this for your domain" section at the bottom of each agent file names the work.
5. Run a storm. The skill file is the procedure.

The prompts at [`toolkit/prompts/`](./toolkit/prompts/) work in any one-shot agent dispatch — `claude -p` for Claude Code, equivalent commands for other harnesses, system messages for plain LLM APIs.

## Provenance

The DDD vocabulary — bounded context, ubiquitous language, context map, core domain — is Eric Evans's (*Domain-Driven Design*, 2003) and Vaughn Vernon's (*Implementing Domain-Driven Design*, 2013). The argument that these patterns matter *more* in agent-shaped work, not less, is the codebook's contribution.

Event storming is Alberto Brandolini's (*Introducing EventStorming*, Leanpub). The hybrid technique in Essay 03 is a translation into the agent era; the format itself is unchanged.

The agent / skill / hook architecture the toolkit uses as its reference shape is Anthropic's Claude Code ecosystem — well-documented, fully open, and the easiest to translate from. The methodology is harness-agnostic; adapter notes for Cursor, Cline, Aider, Codex CLI, and generic LLM APIs are in [`toolkit/README.md`](./toolkit/README.md#adapting-for-your-harness).

## Licence

[MIT](./LICENSE). Lift, modify, ship — code, skills, agents, prompts, templates, and prose alike. The standard MIT attribution requirement applies. Social expectation: if you quote the essays or case study at length, credit the codebook and link back; don't rebadge the prose as your own argument.

## Contributing

[`CONTRIBUTING.md`](./CONTRIBUTING.md) names what the repo welcomes — typo fixes, citations, sharpenings, retro entries from real storms — and what it doesn't — scope expansion without prior Discussion, drift toward a generic textbook, voice "improvements". Substantive additions start as a Discussion; that's where the trade-offs get aired before any code lands. Don't bring your employer's domain examples in.
