# Toolkit

The fork-and-go layer of the codebook. The theory essays explain why; the case study shows the methodology applied to a worked example; the toolkit is what you copy into your own project and adapt.

## What's in here

- `skills/event-storm/` — the methodology as a single skill file in Claude Code's SKILL.md format. The SKILL file tells you when to run a storm, which scope and architecture to pick, and which phases to walk. It is the authoritative procedure. The format is Claude Code-shaped; the content is harness-agnostic. See [Adapting for your harness](#adapting-for-your-harness) below.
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

There is nothing to install. Copy the directory into your project, or fork the repo and add your project's specifics. The reference shape is Claude Code — the skill file works inside Claude Code; the prompts work with `claude -p` for OOB runs; the agents work as standard Claude Code agent definitions. Other harnesses are fine; see [Adapting for your harness](#adapting-for-your-harness) below.

## Adapting for your harness

The methodology is harness-agnostic. The toolkit ships in Claude Code's file conventions because Claude Code's agent / skill / hook architecture is well-documented and the easiest to translate from. Here's how the same artefacts wire into other agentic harnesses.

**Claude Code (reference).** Drop the skill into `.claude/skills/event-storm/`. Drop the agents into `.claude/agents/`. Dispatch the prompts with `claude -p`. The file formats and conventions match exactly.

**Cursor.** Copy the skill body into `.cursor/rules/event-storm.mdc` (Cursor's rule format expects markdown with a small frontmatter block — replace Claude Code's frontmatter with Cursor's `description:` and `globs:` fields). The agents become individual `.mdc` rule files in the same directory. The prompts paste straight into a chat as system messages, or live as their own rule files.

**Cline.** Place the skill content in `.clinerules` at the repo root (single file) or as `.clinerules/event-storm.md` (directory form). Agents and prompts work as standalone markdown context — invoke them by reference in your Cline chats.

**Aider.** Include the skill in `CONVENTIONS.md` or as a separate file passed via `--read`. The prompts work as one-shot system messages via Aider's `--system` flag.

**Codex CLI / OpenAI agent SDKs.** The prompts and the skill work as system messages. Wire them into your agent definitions per your SDK's conventions — the content is what matters, the framing around it is your harness's concern.

**Plain LLM API.** Paste any prompt as the system message at the start of a session. Paste the skill as a procedural context message before kicking off a storm. The methodology is just markdown; any model that handles markdown handles this.

**Other harnesses.** The shapes that matter are *one-shot dispatch with no codebase context* (for Stage 1 OOB runs) and *conversational dispatch with the codebase loaded* (for Stage 2a and 2b). Whatever your harness's equivalents of those are, the prompts and the skill apply.

## How this fits the rest of the repo

- `theory/` is the why. Three essays on why DDD's strategic patterns matter when AI agents have made code change cheap.
- `case-study/` is the worked example. SnazzyPay — invented product, real modelling problem. Read it to see the methodology applied end to end.
- `toolkit/` (this directory) is the methodology, ready to lift into your own project.
- `glossary.md` and `further-reading.md` at the repo root are the supporting layer.

The case study and the toolkit share the same shape — a brief, the role prompts, the agent definitions, the storm artefacts. The case study has the contents filled in for SnazzyPay; the toolkit has the contents removed for you to fill in. The two together are how you go from reading about the methodology to running it.
