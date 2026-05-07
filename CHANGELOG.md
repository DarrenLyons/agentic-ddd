# Changelog

All notable changes to this codebook are recorded here. The repo uses semantic versioning at the major-release level; minor versions add essays, agents, or worked examples without breaking the existing methodology.

## [v1.0] — 2026-05-06

Initial public release. The v1 cut covers the why (theory), the worked example (case study), and the methodology (toolkit), with the supporting layer of glossary, further-reading, contributing, and licence.

### Added

**Theory.** Three essays under [`theory/`](./theory/):
- [`theory/01-taming-complexity-with-ddd.md`](./theory/01-taming-complexity-with-ddd.md) — the case for DDD's strategic patterns in an agent-shaped world.
- [`theory/02-human-teams-vs-ai-teams.md`](./theory/02-human-teams-vs-ai-teams.md) — what transfers, what changes shape, what inverts when the team is mostly agents.
- [`theory/03-hybrid-event-storming.md`](./theory/03-hybrid-event-storming.md) — the OOB / canvas / brownfield / delta technique the toolkit implements.

**Case study.** SnazzyPay, a worked big-picture event storm under [`case-study/`](./case-study/):
- [`case-study/README.md`](./case-study/README.md) — what the case study is and how to read it.
- Brief × 7 under [`case-study/brief/`](./case-study/brief/): `00-context.md`, `01-personas.md`, `02-competitors.md`, `03-regulatory.md`, `04-pain-points.md`, `05-rough-specs.md`, `06-vocabulary-lock.md`.
- Prompts × 5 under [`case-study/prompts/`](./case-study/prompts/): `product-owner.md`, `architect.md`, `domain-expert.md`, `compliance-or-regulatory.md`, `user-research.md`.
- Positions × 5 under [`case-study/positions/`](./case-study/positions/): one per role agent, drafted from the brief before the canvas.
- Canvases × 3: [`canvas-events.md`](./case-study/canvas-events.md), [`canvas-context-map.md`](./case-study/canvas-context-map.md), [`canvas-hot-spots.md`](./case-study/canvas-hot-spots.md).
- Brownfield: [`brownfield-assessment.md`](./case-study/brownfield-assessment.md), the canvas walked against the implied codebase with file:line citations.
- Determination: [`delta.md`](./case-study/delta.md), [`recommendations.md`](./case-study/recommendations.md), [`strategic-determination-brief.md`](./case-study/strategic-determination-brief.md), [`framing-adr.md`](./case-study/framing-adr.md), [`retro.md`](./case-study/retro.md).
- Canonical sketch: [`case-study/.snazzypay-canonical.md`](./case-study/.snazzypay-canonical.md), the pinned file paths and line numbers that keep every artefact paper-consistent.

**Toolkit.** The fork-and-go layer under [`toolkit/`](./toolkit/):
- [`toolkit/README.md`](./toolkit/README.md) — what's in the toolkit and how the three reading paths work.
- [`toolkit/skills/event-storm/SKILL.md`](./toolkit/skills/event-storm/SKILL.md) — the event-storming methodology as an executable skill in Claude Code's SKILL.md format. Harness-agnostic content; portable to Cursor, Cline, Aider, and other agentic harnesses (see `toolkit/README.md` for adapter notes).
- Agents × 3 under [`toolkit/agents/`](./toolkit/agents/): `product-owner.md`, `architect.md`, `domain-expert.md`. Each ends with a "fork this for your domain" section.
- [`toolkit/agents/README.md`](./toolkit/agents/README.md) — the load-bearing message about agent specialisation.
- Prompts × 5 under [`toolkit/prompts/`](./toolkit/prompts/): mirror `case-study/prompts/` 1:1, with placeholders for your product's specifics.
- Brief template under [`toolkit/templates/brief-template/`](./toolkit/templates/brief-template/): seven files plus a README, matching the case-study brief shape with `<!-- replace -->` blocks for your product.

**Supporting content.**
- [`README.md`](./README.md) — the v1 root README with four reading paths, directory tree, install instructions, provenance, and licence summary.
- [`glossary.md`](./glossary.md) — DDD foundations and repo-specific terms, alphabetised, cross-linked to the artefacts where each term carries the most weight.
- [`further-reading.md`](./further-reading.md) — opinionated reading list across DDD foundations, event storming, strategic patterns and architectural thinking, AI-agentic engineering, and OSS reference repos.
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — what the repo welcomes, what it doesn't, and the substantive-addition process.
- [`LICENSE`](./LICENSE) — MIT for the whole repo (code, skills, agents, prompts, templates, and prose).
- `.github/pull_request_template.md` — the PR template with the four-line provenance checklist.
- `.github/DISCUSSION_TEMPLATE/ideas.yml` — the Ideas-discussion template for substantive proposals.

### Changed

Nothing — this is the first release.

### Removed

Nothing — this is the first release.

### Deferred to v1.1

The following are explicitly out of scope for v1 and tracked for the next release:
- Theory essays 04–07.
- Compliance Reviewer and User Researcher agents (the case study has Stage 1 positions and prompts for both, but no agent file ships in v1).
- Team-protocol page that wires the agents together into a coordinated team.
- Additional OSS reference-repo entries in `further-reading.md`.

---

[v1.0]: https://github.com/DarrenLyons/agentic-ddd/releases/tag/v1.0
