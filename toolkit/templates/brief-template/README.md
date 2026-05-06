# Brief template

A skeleton for the brief that an event storm reads at Stage 0. Copy this directory into your project, fill in the `<!-- replace -->` blocks, and the role agents have what they need to produce useful Stage 1 positions.

## What the brief is for

The brief is the shared input to a storm. The role agents — Product Owner, Architect, Domain Expert, Compliance / Regulatory, User Researcher — read every file before they draft a position. Without a brief, the agents fall back to textbook DDD; with a brief, they produce something specific to your product.

The brief is not a spec. A spec describes what to build; a brief describes the territory the storm has to work in. The brief surfaces the trigger, the constraints, the deep-rigour pockets, and the language the team has agreed to use. The storm uses it to argue, not to copy.

## What's in the skeleton

Seven files, in the order the agents read them:

- **`00-context.md`** — what the product does, who's on the team, why we're storming now, and what the storm is meant to produce.
- **`01-personas.md`** — the product-side personas (the people the product serves) and the storm-side personas (the roles in the room).
- **`02-competitors.md`** — the conventions the market has settled on, and the divergence points where the storm has a real choice.
- **`03-regulatory.md`** — the jurisdictions, the regimes, the deep-rigour pockets that the regulatory regime opens up. Often the deepest section.
- **`04-pain-points.md`** — what the team complains about. The honest list. The pain points often surface before the brief acknowledges them.
- **`05-rough-specs.md`** — the working hypothesis. The storm's first job is to test it.
- **`06-vocabulary-lock.md`** — the canonical term list. A contract, not a glossary.

## How to use the skeleton

1. Copy the directory to where the storm will read it from — conventionally `brief/` at the root of your storm work.
2. Fill in every `<!-- replace -->` block before Stage 1 starts.
3. Draft the other six files first; lock the vocabulary last, once the disputed terms have surfaced.
4. Stay scoped. A brief twice the size of the case-study brief (`case-study/brief/`) produces fatigue, not depth.

## Relationship to the rest of the toolkit

- `toolkit/skills/event-storm/SKILL.md` is the methodology. The brief is the Stage 0 input.
- `toolkit/prompts/` are the role-specific system prompts for OOB Stage 1. Each names the brief explicitly.
- `toolkit/agents/` are the in-harness agent definitions read at Stage 2.
- `case-study/brief/` is the worked example — read it after the skeleton.

The brief is read at Stage 0 and again at Stage 2. If it's wrong, every downstream stage inherits the mistake. Spend the time on it before Stage 1 starts.
