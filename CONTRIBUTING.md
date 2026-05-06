# Contributing

This is an opinionated codebook, not a generic DDD primer. Contributions are welcome
where they sharpen the existing position; contributions that broaden or soften it are
generally not.

## What this repo welcomes

- Typo fixes, broken-link fixes, factual corrections.
- Citations to add — books, talks, OSS repos that earn their place.
- Sharpenings of an existing argument: a clearer example, a tighter counter, a
  better diagram.
- Specialisations of an agent or skill for a domain (healthcare, e-commerce, infosec).
  Drop these in `toolkit/agents/` or as a fork-friendly variant of an existing skill.
- Retro entries from real storms you've run with this material. Anonymised, with the
  shape of what worked and what didn't. These are gold.
- Glossary expansions — terms used in the codebook that aren't yet defined.

## What it doesn't welcome

- Scope expansion without prior discussion. New essays, new top-level sections, or
  new toolkit categories should come through a Discussion first.
- Branding or rename PRs.
- Drift toward a generic DDD textbook. There are good ones already — this repo is
  pointedly not trying to be one.
- "Improvements" to the voice. The prose voice is deliberate.

## How to propose a substantive addition

1. **Open a Discussion first.** Use the Ideas template. State the problem, the
   shape of the addition, and the smallest version of it that would be useful. The
   Discussion is where the trade-offs get aired before code lands.
2. **If the Discussion converges**, the maintainer will mark it as ready and create
   a sponsored issue.
3. **PR against the issue**, not against `main` directly. Reference the issue in the
   PR description. Substantive PRs without a prior Discussion will usually be
   redirected.

## Voice expectations for prose contributions

- **Theory essays, READMEs, glossary, further-reading, CONTRIBUTING:** author voice.
  Edited by the maintainer; first drafts can be in your own voice but expect a pass
  for tone consistency before merge.
- **Skills, agents, prompts, templates:** technical-author voice. Procedural,
  declarative, second-person where helpful. No first-person, no rhetorical asides.

Both tiers strip the same AI tells: em-dash overuse, hedging openers, listicle
reflex, neutral-evaluator framing, throat-clearing introductions.

British English throughout: `colour`, `behaviour`, `optimise`, `realise`, `centre`,
`licence` (noun) / `license` (verb). Code-standard spellings inside fenced code
blocks are fine.

## Sanitisation expectations (don't leak your employer's domain)

This repo is built on lessons from a real product, but the case study is synthetic
(SnazzyPay — a subscription-billing platform) and no real product, employer, or
regulated domain appears in any committed artefact. Contributions should follow
the same rule: do not bring your employer's domain examples in.

Before submitting, run a project-name and domain-term grep over your changed files.
Examples that read like they came straight from your day job will be asked to be
genericised before merge.

## Two licences

Code in `toolkit/skills/`, `toolkit/agents/`, `toolkit/prompts/`, and
`toolkit/templates/` is MIT-licensed. Prose everywhere else is CC-BY-4.0. PRs that
mix substantial code and prose changes should be aware of both — see `LICENSE-CODE`
and `LICENSE-CONTENT`.
