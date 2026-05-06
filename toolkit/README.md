# Toolkit

The fork-and-go layer of the codebook. The theory essays explain why; the case study shows the methodology applied to a worked example; the toolkit is what you copy into your own project and adapt.

## What's in here

- `skills/event-storm/` — the methodology as a single Claude Code skill. The SKILL file tells you when to run a storm, which scope and architecture to pick, and which phases to walk. It is the authoritative procedure.
- `agents/` — three agent definitions: Product Owner, Architect, Domain Expert. Exemplars; specialise them for your domain. See `agents/README.md` for the load-bearing message about specialisation.
- `prompts/` — five OOB role prompts that mirror `case-study/prompts/` 1:1 in shape, with placeholders for your product's specifics. Drop them into your own project to run a Stage 1 OOB pass.
- `templates/brief-template/` — the seven-file Stage 0 brief skeleton. Copy, replace the `<!-- replace -->` blocks, and the role agents at Stage 1 have what they need to produce useful positions.

## What's not in here

The Compliance Reviewer agent and the User Researcher agent are deferred to a later release. The team-protocol page that wires the agents together into a coordinated team is also deferred. If you want to see what those roles look like before they ship as agents, the case study has full Stage 1 positions for each (`case-study/positions/compliance.md`, `case-study/positions/user-research.md`) and a prompt for each (`case-study/prompts/`).

The toolkit does not ship a CLI, a web UI, or a package. Markdown only. The whole point is that you can read it in your editor and adapt it without a build step.

## Three reading paths

If you want to **run a storm** on your own product, start with the SKILL file. Read `skills/event-storm/SKILL.md` end to end, then copy `templates/brief-template/` into your project and fill it in. From there, the SKILL tells you which prompts to use at Stage 1, which phases to walk at Stage 2, and what each artefact should look like.

If you want to **fork the agents** for your domain, start with `agents/README.md`. Then read each agent file in turn — Product Owner, Architect, Domain Expert. Each ends with a "fork this for your domain" section that names the specialisation work. The Domain Expert one is the longest because the specialisation lift is the largest there. The case-study `positions/` directory is the worked output that each agent should produce after specialisation; read it alongside the agent files to see what good looks like.

If you want to **understand the team protocol** that ties the agents together, the team-protocol page is deferred to a later release. For now, the case study itself shows the protocol in action — the five Stage 1 positions, the disagreements between them, the canvas that resolves the disagreements, and the determination that the resolution produces.

## Install

There is nothing to install. Copy the directory into your project, or fork the repo and add your project's specifics. The skill file works inside Claude Code; the prompts work with `claude -p` for OOB runs; the agents work as standard Claude Code agent definitions.

## How this fits the rest of the repo

- `theory/` is the why. Three essays on why DDD's strategic patterns matter when AI agents have made code change cheap.
- `case-study/` is the worked example. SnazzyPay — invented product, real modelling problem. Read it to see the methodology applied end to end.
- `toolkit/` (this directory) is the methodology, ready to lift into your own project.
- `glossary.md` and `further-reading.md` at the repo root are the supporting layer.

The case study and the toolkit share the same shape — a brief, the role prompts, the agent definitions, the storm artefacts. The case study has the contents filled in for SnazzyPay; the toolkit has the contents removed for you to fill in. The two together are how you go from reading about the methodology to running it.
