---
name: event-storm
description: Facilitate a DDD event storming exercise to produce a shared domain model — event timeline, aggregate map, bounded context map, example cards, glossary updates, and an ADR. Supports focused and big-picture scope, plus in-harness, out-of-band, and hybrid architectures. Reference shape is Claude Code; portable to any agentic harness.
user-invocable: true
---

# Event Storming Facilitator

Facilitates a DDD event storming exercise to produce a shared domain model. Use when the team needs to agree on aggregate boundaries, bounded contexts, or ubiquitous language for a new or contentious area of the system.

## When to use

- Aggregate / bounded-context disagreement (the model is being argued at the wrong altitude — naming aggregates without enumerating events)
- New product area being added with no existing model
- Major refactor before code lands
- Ubiquitous language drift (terms being used inconsistently)

When NOT to use:
- Bug fixes (use a focused bug-fix workflow)
- Single-feature work where the model is already clear
- Vocabulary-only fixes (just update your project glossary)

## Modes

**`/event-storm <slug>`** — kick off a new storm. Defaults: focused scope, in-harness architecture.
**`/event-storm continue`** — resume an in-flight exercise from its last completed phase or stage.
**`/event-storm wrap`** — finalise deliverables.

A `<slug>` is a short kebab-case identifier (e.g. `subscription-lifecycle`, `whole-product`). Used for folder/file naming.

### Flags

- **`--mode=focused | big-picture`** — *scope*. Focused (default) targets a known bounded context and runs Phases 0–5. Big-picture targets the whole product to discover contexts and runs Phases 0–2 plus context discovery.
- **`--arch=in-harness | out-of-band | hybrid`** — *architecture*. In-harness (default) uses an agent team with full project context (reference shape: Claude Code agents; equivalent in any harness with multi-agent or multi-context support). Out-of-band uses one isolated dispatch per role from a clean cwd for genuine independence (reference command: `claude -p`; equivalent for other harnesses). Hybrid runs out-of-band positions first, then loads them into the in-harness team for stress-testing.

Scope and architecture are independent. Any combination is valid; some make more sense than others — see selection below.

### Mode selection (scope)

**Focused (default):** you have a known bounded context to model. Refining or extending an area where the broader contexts are already understood. The starting context map is sufficient.

**Big-picture (`--mode=big-picture`):** you don't yet know your bounded contexts. Greenfield project, a brand-new feature area that doesn't fit existing contexts, or an existing context map that's fundamentally wrong. Output is a candidate context map that seeds a series of focused storms — one per discovered context, core domain first.

### Architecture selection

**In-harness (default):** agents in a shared team with persistent state across phases (Claude Code: agents with `SendMessage` for the real-time riff; other harnesses: the harness's equivalent shared-context multi-agent flow). Fast, deep, leaky on greenfield framing — agents inherit project context, codebase, ADRs, and existing vocabulary. Use when the existing model is the right anchor: focused storms in known territory, mixed-mode strategy reviews, vocabulary cleanup.

**Out-of-band (`--arch=out-of-band`):** one isolated dispatch per role from a clean cwd, briefed only on the inputs you bundle (Claude Code: `claude -p`; other harnesses: the equivalent one-shot dispatch with no codebase context). No project context, no inter-call riff. Genuinely independent positions — the harness leakage that anchors in-harness agents to existing vocabulary doesn't apply here. Use for greenfield projects (the very first storm), or to stress-test whether a stuck model has alternatives the in-harness team can't see. Cost: no riff dynamic, no shared memory across roles, no follow-up turns within a single call.

**Hybrid (`--arch=hybrid`):** Stage 1 produces independent positions out-of-band, Stage 2 loads them into the in-harness team for stress-testing against full project context. The valuable artefact is the *delta* between stages — what each side saw that the other missed. Use for deep architectural pivots and strategic rethinks across the product.

### When to use which

| Situation | `--mode` | `--arch` |
|-----------|----------|----------|
| Greenfield project, no contexts known | `big-picture` | `out-of-band` |
| New feature, contexts known | `focused` | `in-harness` |
| Existing model feels wrong, not sure why | `focused` | `in-harness` (mixed-lens by default) |
| Strategic rethink across the product | `big-picture` | `hybrid` |
| Decision between two competing models | `focused` | `hybrid` |
| Vocabulary drift / glossary cleanup | `focused`, Phase 5 only | `in-harness` |

### Required inputs

The agents are pattern-rich but don't know your users or domain specifics. Without these, the storm produces textbook DDD instead of your actual product:

- Vision doc — who, what outcome, what's out of scope
- 3–5 user personas with research behind them (not just demographics)
- 1–2 competitor evaluations — what users do today
- Regulatory or compliance scan if relevant
- Any rough specs, voice notes, founder narratives
- Mixed-lens / hybrid runs only: known pain points with the current model — issue threads, prior storm hot-spots, observed drift

**Always required:** big-picture mode (any architecture), out-of-band architecture (any mode), hybrid architecture (any mode). For these, Phase 0 / Stage 0 must verify the brief is complete before proceeding.

**Nice-to-have:** in-harness focused-mode storms. The team has the project codebase as substitute context, so the brief is supplementary rather than load-bearing.

---

## The team

| Role | Phase 0 | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Phase 5 |
|------|---------|---------|---------|---------|---------|---------|
| product-owner       | — | ★ | ★ | ★ | ★ | ★ |
| architect           | — | ★ | ★ | ★ | — | ★ |
| domain-expert       | — | ★ | — | — | ★ | — |
| compliance-reviewer | — | — | ★ | — | ★ | ★ |
| user-researcher     | — | — | — | — | ★ | — |
| engineer            | — | — | — | — | — | ★ |

★ = participates. The facilitator (this skill, running in your harness of choice) drives all phases. The decision-maker (e.g. CEO, product lead, lead architect — whoever owns the call) arbitrates between disagreements.

The team is created once at Phase 1 kickoff and persists through Phase 5 — same agents, same context, accumulating across phases. Use `TeamCreate` with a name like `event-storm-<topic-slug>`.

**Adapt the team to your domain.** `domain-expert` and `compliance-reviewer` are placeholders — substitute the roles your domain actually needs. A SaaS billing storm might use `domain-expert = billing-specialist`, `compliance-reviewer = tax-jurisdiction-reviewer`. A healthcare storm might use clinical-safety and privacy reviewers. The shape of the team matters more than the exact labels.

**Big-picture mode:** all six roles participate in Phase 1 and Phase 2 — wider participation matters when the goal is to surface the territory. The team disbands at big-picture wrap; each follow-up focused storm spins up its own team with the per-phase composition above.

---

## Working folder layout

Final artefacts always commit to your project's docs root, e.g. `docs/event-storms/<YYYY-MM-DD>-<slug>/`. The exact path is a project convention — pick one and stick to it.

### In-harness layout (focused or big-picture mode)

```
phase-0-skill-readiness.md         (Phase 0 — confirm the skill is fit for this topic)
phase-1-events.md                  (Phase 1 — orange-sticky timeline)
phase-2-process.md                 (Phase 2 — events + commands + actors + policies)
phase-2-context-discovery.md       (Big-picture mode only — candidate contexts, relationships, core domain)
phase-3-aggregates.md              (Phase 3 — aggregate map with invariants; focused mode only)
phase-4-examples/
  <example-name>.md                (Phase 4 — one card per real-world scenario; focused mode only)
phase-5-context-map.md             (Phase 5 — bounded context map for the focused context; focused mode only)
phase-5-glossary-diff.md           (Phase 5 — proposed glossary updates; focused mode only)
adr-<NNN>-<slug>.md                (Final ADR; lives in your project's ADR folder, not the storm folder)
retro.md                           (After wrap — what worked, what didn't, skill changes)
```

### Out-of-band / hybrid layout

Stages 0–1 happen in a clean cwd (`/tmp/storm-<slug>/`) so the out-of-band agent has zero ambient context. Artefacts then commit to the working folder under your project's docs root.

```
brief/
  00-context.md                    (Stage 0 — vision, problem, users)
  01-personas.md                   (Stage 0 — personas with research)
  02-competitors.md                (Stage 0 — competitor evaluations)
  03-regulatory.md                 (Stage 0 — rules summary, citations)
  04-pain-points.md                (Stage 0 — known model issues; mixed/hybrid only)
  05-rough-specs.md                (Stage 0 — anything else)
  06-vocabulary-lock.md            (Stage 0 — canonical terms with rename cost; OOB only)
prompts/
  <role>.md                        (Stage 0 — role-specific system prompt; one per role)
positions/
  <role>.md                        (Stage 1 — independent position document; one per role)
synthesis.md                       (Out-of-band only — agreements/disagreements across positions)
canvas-events.md                   (Hybrid Stage 2a — canonical deduplicated event timeline merged from positions)
canvas-context-map.md              (Hybrid Stage 2a — canonical bounded context map with DDD relationships)
canvas-hot-spots.md                (Hybrid Stage 2a — discrete register of disagreements + open questions)
brownfield-assessment.md           (Hybrid Stage 2b — in-harness team review of positions, operating on the canvas)
delta.md                           (Hybrid Stage 3 — what each side saw the other missed)
recommendations.md                 (Hybrid Stage 3 — actionable proposals for the decision-maker)
adr-<NNN>-<slug>.md                (Hybrid Stage 4 — committed decisions; lives in your ADR folder)
retro.md                           (After wrap)
```

**The canvas files are not optional in hybrid mode.** They are the equivalent of `phase-1-events.md` + `phase-2-context-discovery.md` in an in-harness big-picture run — without them, the run produces only strategic synthesis (delta + recommendations) and skips the canonical event/context model the synthesis is supposed to summarise. See Hybrid Stage 2 below.

---

## Framing rules

These rules apply across phases and modes. Reference them at Phase 2 / Stage 2 (when contexts are being identified) and Phase 5 / Stage 4 (when names are being committed).

### Rule 1 — Bounded-context test

Before promoting something to a peer bounded context, run all four checks. If most fail, it is a *use case*, *view*, *feature*, *sub-mode*, or *cross-cutting capability* of another context — not a peer.

| Test | Question |
|---|---|
| Distinct state ownership | Does it own persistent data, not just render or constrain it? |
| Distinct invariants | Are there rules that hold here but not elsewhere? Are they a *set*, or just one or two behavioural rules? |
| Distinct ubiquitous language | Are there terms with specific local meaning, or is the vocabulary borrowed from a parent context? |
| Independent lifecycle | Can it evolve without dragging another context along, or are changes always co-driven? |

A context can pass with thin state if it has independent lifecycle and shared dependencies (the *canonical-record* pattern — e.g. Tax Rules, Currency Codes). A context cannot pass with weak invariants alone.

### Rule 2 — Naming heuristic

Bounded-context names follow a four-category convention so naming style isn't re-litigated per storm:

| Category | Naming pattern | Examples |
|---|---|---|
| User activities | Verbal noun | Onboarding, Subscription Composition, Plan Selection |
| System activities (derived/maintained state) | Verbal noun | Billing, Metering, Reconciliation |
| System products (discrete artefacts) | Result noun | Invoice, Statement, Receipt |
| Canonical records (declared/versioned state) | Entity noun | Subscription Register, Plan Catalog, Tax-Rule Set |

The pattern is for internal domain-model usage. User-facing copy may differ where helpful (e.g. "subscription" stays in user copy alongside "Subscription Composition" as the domain term).

### Rule 3 — Activity vs UI-surface separation

Bounded-context names are domain nouns; UI surfaces are page nouns. Don't conflate them.

| Layer | Example |
|---|---|
| Bounded context | Billing Run (what the system produces each cycle) |
| UI surface | Billing Dashboard (one rendering of the run's output) |

Multiple UI surfaces can render the same bounded context. Naming the context after one specific UI surface ossifies the rendering choice into the model.

### Rule 4 — Don't conflate events with state

Events that update a state-register are first-class lifecycle events; the *consequence* of the event lives in the register; the event itself belongs with other lifecycle events.

Example: a `PlanChanged` event is part of a Subscription's lifecycle timeline; the *current plan code* and *effective-from date* live in the Subscription Register. Naming a context "Subscription Register & Plan-Change Ledger" conflates the two — it suggests the events themselves live in the register, which they don't.

### Rule 5 — Watch for view-side over-split

When multiple proposed view-side contexts share an underlying read-model, they often collapse into one context with sub-modes plus features. Run Rule 1 on each before promoting.

Example: a billing-platform storm initially proposed Invoice Preview, Revenue Reporting, Cohort Comparison, and Forecasting as four peer contexts. Rule 1 collapsed them into one context (Billing Outcome) plus a sub-mode (Forecast Outcome), a feature (Cohort Comparison), and a use case (Invoice Preview).

Symptoms of view-side over-split:
- Multiple "contexts" with the same actor and the same source-of-truth
- Vocabulary pulled from one shared parent ("outcomes", "billing")
- No independent lifecycle — changes propagate together

### Apply at Stage 2b / Phase 2

Stage 2b brownfield assessment (hybrid) and Phase 2 context discovery (in-harness big-picture) MUST run Rules 1–5 on each candidate context produced at Stage 2a / Phase 1. Document the verdict in `canvas-context-map.md` (hybrid) or `phase-2-context-discovery.md` (in-harness): peer context / sub-mode of X / feature of X / use case of X / cross-cutting capability.

---

## Phases

### Phase 0 — Skill readiness check

**Goal:** confirm this skill is fit for the topic before running the storm. Catches the case where the skill itself needs revision (which it will, the first few times).

**Activities:**
- Read the topic prompt (issue body or user description).
- Confirm the skill's anti-pattern list, deliverable templates, and any project-specific hooks (compliance, regulatory, domain constraints) apply.
- Note any skill gaps in `phase-0-skill-readiness.md`. If the skill needs material change, raise it before continuing — fix the skill first.

**Gate to Phase 1:** skill is either fit-as-is or has been amended.

---

### Phase 1 — Big Picture Event Storming

**Goal:** enumerate the domain events that occur across the full lifecycle of the topic. Past tense. Business language only. No aggregates, no commands.

**Scope shift by mode:**
- **Focused mode:** events within the named bounded context.
- **Big-picture mode:** events across the entire product, end-to-end. Expect 5–10× more events than a focused storm — hundreds is normal. Wider participation in the round-robin; everyone contributes from their lens.

**Activities (Claude Team session):**
1. Round-robin: each agent contributes 5–10 events from their domain lens. PO covers user-visible events; architect covers system-internal events; domain-expert covers domain-specific calculation or rules events; compliance-reviewer covers regulatory-trigger events.
2. Synthesis pass: facilitator dedupes, orders chronologically, flags conflicts.
3. Hot-spot identification: every "we disagree" or "we don't know" gets a flag (☆).

**Output:** `phase-1-events.md` — chronological event list with author + hot-spot flags.

**Gate to Phase 2:** event timeline covers the full lifecycle, hot-spots logged, no agent has unsubmitted events.

---

### Phase 2 — Process-Level Event Storming

**Goal:** annotate the event map with commands, actors, policies, and read models. Reveals which events are user-driven vs system-derived — the regulatory/compliance boundary becomes visible at this layer.

**Scope shift by mode:**
- **Focused mode:** annotate the events from Phase 1 within the bounded context.
- **Big-picture mode:** lighter annotation — primary actor + command per event is enough. Don't try to fully model policies and read models at this stage; that's premature for context discovery. The annotation is for grouping signal, not implementation guidance.

**Activities:**
1. For each event, identify the command that produces it and the actor that issued it.
2. Identify policies (rules that say "when X event happens, Y command should follow").
3. Identify read models (the views/queries that consume events).
4. Resolve hot-spots from Phase 1 where possible; escalate the rest to the decision-maker.

**Output:** `phase-2-process.md` — annotated map.

**Gate to Phase 3 (focused mode):** every event has a command + actor; policies are explicit; any flows touching domain-specific guardrails are flagged.

**Gate to Context Discovery (big-picture mode):** every event has at least a primary actor + command; cross-actor handoffs are visible.

---

### Big-Picture Mode — Context Discovery (replaces Phases 3–5)

**Mode-specific.** Skip this section in focused mode.

**Goal:** from the chaotic event timeline, identify candidate bounded contexts. Aggregates are NOT named at this stage — that's premature. The output is the map of the territory; focused storms map each region in detail later.

**Activities:**

1. **Cluster events by signal.** Walk the timeline and group events that hang together. Strongest signals first:
   - **Language shifts** — vocabulary changes mark context boundaries. ("user" becomes "subscriber" at signup; "draft" becomes "published" at submit; "applicant" becomes "policyholder" at acceptance.) The point at which a noun changes is usually a context boundary.
   - **Actor changes** — events handled by a different actor (system vs human vs partner system vs scheduled job) likely belong in a different context.
   - **Regulatory or policy line crossings** — events that trigger different obligations (auth boundary, compliance trigger, legal threshold) usually mark a context.
   - **Time-scale shifts** — synchronous events vs scheduled-job events vs lifecycle-spanning events tend to belong in different contexts.
2. **Name candidate contexts.** Use the most common noun in the cluster as the working name. These are *candidates* — they may merge or split when focused storms run.
3. **Identify the core domain.** Which context is the actual differentiator — the thing the product exists to do well? Everything else is **supporting** (helpful but not unique) or **generic** (could be off-the-shelf). Resist labelling everything core.
4. **Sketch upstream/downstream relationships.** Which context produces inputs for which? Where are the integration points? Use DDD context-mapping vocabulary: customer-supplier, conformist, anti-corruption layer, shared kernel, partnership.
5. **Surface unanswered questions** for the focused storms to resolve.

**Output:** `phase-2-context-discovery.md` — see template below.

**Gate to wrap:** every Phase 1 event maps to exactly one candidate context (or is flagged as cross-cutting); core domain is identified; upstream/downstream relationships are sketched; open questions are listed.

**Hand-off — what happens after big-picture wrap:**

A big-picture storm produces *two* outputs the decision-maker needs to act on:

1. **A strategic-determination brief** — a single decision-ready document presenting the proposed reshape (territory + boundaries + costs + risks) with explicit options for the decision-maker to choose between. Filed as `strategic-determination-brief.md` in the storm folder. The decision determines whether the reshape proceeds as a programme, incrementally as forced moves, or not at all.
2. **A plan for further focused storms** — one per candidate context, core domain first. The plan is conditional on the reshape being accepted; if rejected, the focused storms aren't commissioned.

**Big-picture storms do NOT commit ADRs at wrap.** This is deliberate — making it explicit because the original framing ("produces no ADR") is sometimes read as "produces nothing committed", which leads storms to skip the strategic-determination brief and leave the territory undecided. The brief is the storm's wrap deliverable; the ADRs follow from the determination on it.

After determination:
- **If the reshape is accepted as a programme**, the framing ADR commits the structural map (cores + overlay + supporting contexts + naming heuristic) — names marked *provisional pending focused storms* — and the focused storms are commissioned to refine each context. Each focused storm then produces its own per-context ADR.
- **If the reshape is rejected or deferred**, the storm folder stays as the durable reference; no framing ADR commits.

```bash
# Once the reshape has been accepted (e.g. Option A):
# 1. Write the framing ADR (working-hypothesis names, references the storm)
# 2. Commission focused storms — core domain first
/event-storm <core-context-slug>
/event-storm <supporting-context-1-slug>
/event-storm <supporting-context-2-slug>

# Skip generic contexts if buying off-the-shelf is viable
```

Each focused storm produces its own ADR. Once 2–3 contexts have been stormed, run a follow-up focused storm or a lightweight context-map review to reconcile boundaries where they overlap.

The strategic-determination brief should include:
- The proposed reshape in one paragraph
- The new shape vs the current shape
- What changes for engineers / users / compliance
- Cost and timeline by phase
- The "no pivot" alternative and what it implies
- Risks of each path (asymmetric cost analysis)
- Storm's recommendation (for reference, not a constraint)
- Decision options for the decision-maker (typically 3–4)
- What happens after each choice

Reference example (synthetic, illustrative): a big-picture hybrid storm on a subscription-billing platform produces a brief proposing four bounded contexts (Subscription Composition, Billing Run, Metering, Catalog) with the Billing Run as core domain.

---

### Phase 3 — Aggregate Discovery

**Goal:** cluster commands and events by shared invariants. Aggregates **emerge** from clusters — they are not voted on. Naming follows from the cluster's invariants.

**Activities:**
1. Group commands by what they protect (the invariants).
2. Each cluster is a candidate aggregate. Name it.
3. List the invariants per aggregate (what must always be true).
4. Identify the boundary: what is inside this aggregate vs. what it references.
5. Cross-check against any project prohibited-terms list (regulatory or stylistic).

**Output:** `phase-3-aggregates.md` — aggregate map with invariants + boundaries.

**Gate to Phase 4:** every Phase 1 event maps to exactly one aggregate; every command has a target aggregate; no prohibited terms in aggregate or event names.

---

### Phase 4 — Example Mapping

**Goal:** ground the aggregate model in real-world scenarios. One card per scenario. If the model can't satisfy a card, the model is wrong.

**Activities:**
1. PO enumerates scenarios from the user-research personas + actual product flows. Aim for 6–12 cards.
2. Each card: rules + concrete examples + open questions.
3. For each card, walk through which aggregates and events are involved. Surface gaps.
4. Compliance reviewer flags any card that exposes regulatory boundary risk.
5. Domain-expert flags any card with calculation-correctness or domain-rule implications.

**Output:** `phase-4-examples/<example-name>.md` per scenario. Each card uses the example-mapping template (rules + examples + open questions).

**Gate to Phase 5:** every card resolves cleanly against the aggregate map, or surfaces a model change that's been incorporated. No open structural questions.

---

### Phase 5 — Bounded Context Map + Ubiquitous Language

**Goal:** finalise context boundaries and the canonical vocabulary. Output is what gets committed.

**Activities:**
1. Draw the context map: how do the storm's contexts relate to existing ones? Upstream/downstream, shared kernel, ACL, customer-supplier.
2. Update the ubiquitous language glossary — every aggregate and event in the storm gets a glossary entry.
3. Cross-check vocabulary against any project prohibited-terms list; rename anything that lands in the prohibited list.
4. Engineer reviews for implementation feasibility and flags any aggregate that can't be built as designed.
5. Write the ADR: strategic decisions + rationale + the contexts and aggregates the team commits to.

**Outputs:**
- `phase-5-context-map.md` — diagram + relationships
- `phase-5-glossary-diff.md` — proposed `glossary.md` updates
- `adr-<NNN>-<topic-slug>.md` — committed to your project's ADR folder

**Gate to wrap:** ADR is signed off by the decision-maker; glossary diff applied; context map filed.

---

## Out-of-band runs (`--arch=out-of-band`)

Replaces the in-harness phase model with a stage model. No Claude Team. No `Agent` tool. No project context attached.

### Stages

#### Stage 0 — Brief assembly

Bundle inputs into a self-contained directory in a clean cwd (`/tmp/storm-<slug>/`). The agent reads nothing else, so the brief IS its context.

The brief is the leverage point. Comprehensive briefs produce richer Stage 1 outputs; lean briefs produce more pattern-shaped outputs. Spend Stage 0 effort proportional to how seriously you want Stage 1 results.

For mixed-lens runs (most real cases — pure greenfield is rare even on greenfield projects), include `04-pain-points.md` summarising what isn't working with the current model. Without it, you get textbook DDD.

**Vocabulary lock list (`06-vocabulary-lock.md`).** OOB and hybrid runs MUST include a vocabulary lock: a list of terms that are canonical and migration-cost-locked, with a one-line note explaining each lock. OOB cwd has no ADR or codebase access by design (greenfield framing), so without this list, multiple positions independently propose renames whose migration cost is invisible from the brief. In one synthetic walkthrough, three of five positions independently proposed renaming a top-level concept that was canonical across the API, database, ADRs, and marketing site — none had cost visibility from the brief alone. Locked terms are *named* (not their replacement candidates rejected); positions can still propose nuance, but blind renames against the locked list are disregarded at Stage 2.

Format (one row per term):

```
| Term | Reason for lock |
|---|---|
| Subscription | Canonical across API, DB, ADRs (014, 018, 021), glossary, marketing site. Quarter-scale rename for zero functional gain. |
| Plan | Canonical across user-facing pricing pages, billing system, partner integrations. |
```

Do not include vocabulary that is genuinely under review for this storm — that's the storm's job to surface. Lock only terms whose costs aren't visible from the brief.

**Gate to Stage 1:** every required input is present (see "Required inputs"); `06-vocabulary-lock.md` lists at least the terms with cross-codebase migration cost; each role has a `prompts/<role>.md`; `positions/` is an empty directory ready to receive output.

#### Stage 1 — Independent positions

For each role, run one isolated dispatch with the brief as input and the role prompt as the system message. Reference shape (Claude Code):

```bash
cd /tmp/storm-<slug>
cat brief/*.md | claude -p \
  --append-system-prompt "$(cat prompts/<role>.md)" \
  > positions/<role>.md
```

For Cursor, Cline, Aider, Codex CLI, or other harnesses, the mechanics differ but the shape is the same: an isolated chat with the brief loaded as context and the role prompt set as the system message. Each role produces an independent position document. No inter-call communication. Order doesn't matter; calls can be parallelised across roles.

A role prompt should: state the role identity, frame the question (what's being asked), list the expected output sections (events timeline, candidate aggregates or contexts depending on scope, open questions), and remind the agent it has only the brief — no other context.

**Gate to Stage 2:** every role has produced a position file of usable length; files are reviewed for refusals or shallow output.

#### Stage 2 — Synthesis

Read all positions. Identify:
- Points of strong agreement across roles (high-confidence signal)
- Points of disagreement (require Stage 3 stress-testing if hybrid; otherwise decision-maker-arbitrated)
- Open questions raised by multiple roles
- Vocabulary divergence — which words different roles reach for

Output: `synthesis.md`. The facilitator does this directly (in-harness conversation), no Claude Team needed.

**Gate to wrap:** synthesis covers every position; agreements and disagreements are captured; the decision-maker has reviewed.

### Wrap (out-of-band)

For pure out-of-band runs (no follow-up hybrid stage), the synthesis IS the deliverable. No ADR — out-of-band runs are exploratory by design. Use the synthesis to inform a subsequent in-harness focused storm or to file specific decisions for the team to act on.

---

## Hybrid runs (`--arch=hybrid`)

Combines out-of-band Stage 1 with in-harness stress-testing. Strategic-rethink architecture.

### Stages

#### Stage 0 — Brief assembly

Same as out-of-band Stage 0. Bundle inputs into a `brief/` directory.

#### Stage 1 — Independent positions (out-of-band)

Same as out-of-band Stage 1. Each role produces a `positions/<role>.md` from a clean cwd.

#### Stage 2 — Canvas synthesis + brownfield assessment (in-harness)

Stage 2 is two coupled substeps. The canvas is produced first because the brownfield assessment operates on it.

##### Stage 2a — Canvas synthesis (facilitator, in-harness)

The OOB position documents each contain a per-role event list, a per-role candidate context map, and per-role open questions. They are lenses on the territory; **no one of them is the canonical map**. Stage 2a merges them.

The facilitator produces three artefacts directly (no Claude Team needed for this step):

1. **`canvas-events.md`** — chronological master timeline, **deduplicated from the position lists** into one canonical set of events. Each event tagged with: primary actor (`U` user / `S` system / `L` lifecycle / `C` calendar-driven), source role(s) who proposed it, candidate context that owns it, and a hot-spot flag (☆) where roles disagreed. **Per skill: every event maps to exactly one candidate context.** Expect 150–250 canonical events for a whole-product big-picture hybrid run (raw position-list total deduplicates ~2–3×).

2. **`canvas-context-map.md`** — single canonical bounded-context map with cores, supporting contexts, and cross-cutting properties identified. **DDD relationship patterns explicit** for every edge: customer-supplier, conformist, anti-corruption layer, partnership, shared kernel, separate ways. ASCII or Mermaid diagram of the topology. Vocabulary anchors table (verdicts on naming where positions diverged). Open boundary questions for follow-up focused storms.

3. **`canvas-hot-spots.md`** — discrete register of every ☆ from the canvas. Each row carries a status: ✅ resolved at Stage 2 / 🟡 Stage 4 commitment pending / ⚖ escalated outside team / ⏭ deferred to focused storm / 🐞 live bug / 📌 out-of-scope filed. Pulls disagreements out of the per-position prose so they're usable as input to Stage 4 ADRs and to focused-storm follow-ups.

These three artefacts are **not optional**. They are the canonical canvas the storm produces — what `phase-1-events.md` + `phase-2-context-discovery.md` would have produced in an in-harness run. Without them, downstream synthesis (delta + recommendations) summarises a model that doesn't exist as a discrete artefact.

**Gate to Stage 2b:** canvas-events.md, canvas-context-map.md, canvas-hot-spots.md exist; every event in canvas-events.md is mapped to exactly one context in canvas-context-map.md; every ☆ has a row in canvas-hot-spots.md.

##### Stage 2b — Brownfield assessment (Claude Team, in-harness)

Spin up the regular in-harness Claude Team with full project context. Hand them:
- The `positions/` directory (per-role lenses)
- **The canvas files from Stage 2a** (the team's anchor — the model they're stress-testing)
- The brief (reference, not anchor)
- Full read access to the codebase, ADRs, glossary

The team's job is to stress-test the canvas (and the positions that produced it) against project reality. For each position **and against the canvas as a whole**:
- What holds up against current code and operational constraints?
- What doesn't hold up, and why?
- What would adoption cost to implement?
- Where's the regulatory or operational pinch?
- Which canvas hot-spots resolve cleanly given current code; which escalate?

**Code-state assertions require `file:line` citations with verification stamps.** Any claim about what the codebase currently does must cite a specific `file:line` (or `file:line-line` range) AND be marked `(verified <YYYY-MM-DD>)` indicating the date the citation was grep-checked. Unverified claims are not eligible to drive Stage 3 escalations.

Format inline:

> "The default billing-run sequence is uniform across all subscriber tiers (`services/billing/runs.py:275-289`, verified 2026-05-06)."

Reason for this rule: in early walkthroughs of this skill, brownfield assessments occasionally instantiated an OOB hypothetical as factual without verification — a tier-differentiated default was claimed to exist when the codebase showed no such thing. Such misreads propagate through Stages 3 and 4, costing a full Stage 4 walkthrough slot to dissolve. Verification stamps make the assertion auditable at Stage 4.

Stage 4 review process: the facilitator runs grep checks on every `file:line` citation before each escalation walkthrough. Any citation that fails verification is downgraded — the assertion is not load-bearing for the escalation.

Output: `brownfield-assessment.md` — one entry per position, plus cross-position synthesis with verdicts on the canvas hot-spots. Every code-state assertion carries a `file:line` citation and a verification stamp.

**Gate to Stage 3:** every position has been assessed; every canvas hot-spot has a brownfield verdict (resolved / escalated / deferred); every code-state assertion carries `file:line` citation + verification stamp; domain-specific guardrail and compliance implications surfaced; cost-of-change estimated qualitatively.

#### Stage 3 — Delta synthesis

Compare positions to the brownfield assessment. The valuable artefact is the *delta*:

- **Greenfield blind spots** — things brownfield caught that greenfield missed (operational reality, regulatory pinch, edge cases that exist because of accumulated history)
- **Brownfield blind spots** — things greenfield saw that brownfield couldn't (assumptions baked in, vocabulary inertia, accidental coupling, naming that no longer fits)

Outputs:
- `delta.md` — the side-by-side
- `recommendations.md` — actionable proposals for the decision-maker

**delta.md and recommendations.md are STRATEGIC summaries OVER the canvas, not replacements for it.** The canonical event/context model lives in `canvas-events.md` + `canvas-context-map.md` + `canvas-hot-spots.md` (Stage 2a). Stage 4 ADRs reference the canvas — each ADR commits to a portion of it. If Stage 3 produces synthesis docs without a corresponding canvas, the ADRs land with no canonical artefact to anchor against.

#### Stage 4 — Decisions

The decision-maker arbitrates each delta. For each recommendation:
- **Accept** → decision captured as ADR (focused-mode hybrid) or as a strategic-determination brief input (big-picture-mode hybrid; see hand-off above)
- **Reject** → reason recorded in `delta.md`
- **Defer** → moved to a watch list with revisit trigger

**ADR landing depends on scope:**
- **Focused-mode hybrid storms** commit per-context ADRs at Stage 4 directly. The storm has the necessary depth.
- **Big-picture-mode hybrid storms** produce a strategic-determination brief at Stage 4 instead of committing ADRs (see "Hand-off" under Big-Picture Mode — Context Discovery). The framing ADR + per-context focused-storm ADRs follow from the determination on the brief, not from Stage 4 directly.

ADRs land in your project's ADR folder. Per-context focused storms become children of the parent epic.

### When this is the right architecture

- Strategic rethink across the product
- Decision between two competing models where the in-harness view alone risks groupthink
- Pre-launch confidence check — does the model hold up against an independent reading?

### When it's overkill

- Single-feature work
- Bug fixes
- Vocabulary cleanup
- Anywhere the current model is broadly trusted and you just need to extend it

---

## Deliverable templates

Every phase artefact has two layers: the **canonical markdown body** (source of truth, diffable, machine-readable) and a **Mermaid render block** (for human scanning, rendered natively by GitHub, VS Code preview, Obsidian, etc.). The render block is required on every artefact except where noted.

When the storm folder is committed to your project's docs root, the files become a navigable visual artefact via the GitHub web UI — no separate canvas needed.

### Mermaid render blocks

The canonical sticky-note colours from Brandolini's playbook map to Mermaid `classDef` styles below. Use them consistently so colour means the same thing across every storm.

| Concept | Sticky colour | Mermaid `classDef` |
|---------|---------------|--------------------|
| Domain event | Orange | `fill:#FFB347,stroke:#333,color:#000` |
| Command | Blue | `fill:#5DADE2,stroke:#333,color:#fff` |
| Actor | Yellow | `fill:#F4D03F,stroke:#333,color:#000` |
| Policy | Purple | `fill:#A569BD,stroke:#333,color:#fff` |
| Read model | Green | `fill:#52BE80,stroke:#333,color:#fff` |
| Aggregate | Pale yellow | `fill:#FCF3CF,stroke:#333,color:#000` |
| Hot-spot | Red | `fill:#FF6B6B,stroke:#333,color:#fff,stroke-width:3px` |
| Core domain | Bright orange | `fill:#FF6B35,stroke:#333,color:#fff,stroke-width:3px` |
| Supporting context | Blue | `fill:#5DADE2,stroke:#333,color:#fff` |
| Generic context | Grey | `fill:#BDC3C7,stroke:#333,color:#000` |

**Phase 1 events** — append to `phase-1-events.md`:
````markdown
## Render

```mermaid
flowchart LR
    E1[FirstEvent]:::event --> E2[SecondEvent]:::event
    E2 --> E3[ContentiousEvent]:::hotspot
    E3 --> E4[NextEvent]:::event
    classDef event fill:#FFB347,stroke:#333,color:#000
    classDef hotspot fill:#FF6B6B,stroke:#333,color:#fff,stroke-width:3px
```
````

**Phase 2 process** — append to `phase-2-process.md`:
````markdown
## Render

```mermaid
flowchart LR
    C1[SubmitX]:::command --> E1[XSubmitted]:::event
    E1 --> C2[ValidateX]:::command
    C2 --> E2[XValidated]:::event
    E2 -.->|policy| C3[NotifyDownstream]:::command
    classDef event fill:#FFB347,stroke:#333,color:#000
    classDef command fill:#5DADE2,stroke:#333,color:#fff
```
````

Subgraphs for actor swimlanes are optional — use when actor handoffs are the main signal.

**Phase 2 context discovery / Phase 5 context map** — append to the file:
````markdown
## Render

```mermaid
graph LR
    SR[Subscription Register]:::supporting
    BR[Billing Run]:::core
    M[Metering]:::supporting
    AU[Auth]:::generic
    SR -->|customer-supplier| BR
    BR -->|publishes events| M
    AU -.->|enforces| BR
    classDef core fill:#FF6B35,stroke:#333,color:#fff,stroke-width:3px
    classDef supporting fill:#5DADE2,stroke:#333,color:#fff
    classDef generic fill:#BDC3C7,stroke:#333,color:#000
```
````

**Phase 3 aggregate map** — append to `phase-3-aggregates.md`:
````markdown
## Render

```mermaid
classDiagram
    class AggregateA {
        +invariant1
        +invariant2
        Command1()
        Command2()
        +Event1
        +Event2
    }
    class AggregateB {
        +invariant1
        Command3()
        +Event3
    }
    AggregateA --> AggregateB : referenced by
```
````

**Phase 4 example trace** — append to each `phase-4-examples/<name>.md`:
````markdown
## Render

```mermaid
sequenceDiagram
    actor User
    participant ContextA
    participant ContextB
    User->>ContextA: Command1
    ContextA->>ContextB: Command2
    ContextB-->>ContextA: Event2
    ContextA-->>User: Event1
```
````

**OOB position docs** — each `positions/<role>.md` includes both a Phase-1-events render block (the role's event timeline) and a Phase-2-context-discovery graph render block (the role's candidate contexts).

**Synthesis (out-of-band)** — Mermaid optional. A `flowchart` with strong-agreement nodes styled distinctly and divergence nodes flagged is useful when the team needs a single visual summary; skip if signal is too noisy.

**Delta (hybrid Stage 3)** — no Mermaid. The side-by-side markdown table is the right format; a graph would obscure rather than reveal.

**Phase 0 readiness, retro, ADR** — no Mermaid. Prose-shaped artefacts.

---

### Phase 1 event line

```
[chronological#] <Past-tense event in business language>  (author: <agent-name>) [☆ hot-spot]
  Notes: <any clarification>
```

### Phase 2 context discovery (big-picture mode)

```markdown
# Context Discovery — <product-slug>

## Candidate bounded contexts

### <Context Name> [core | supporting | generic]
**Working definition:** <one-sentence description of what this context is responsible for>
**Language anchors:** <words/terms that mark this context — e.g. "subscriber", "plan", "ledger entry">
**Primary actor(s):** <who or what drives events in this context>
**Sample events:** <3–5 events from Phase 1 that belong here>
**Integration points:** <where this context exchanges data or events with others>

[repeat per candidate context]

## Relationships

| From | To | Pattern |
|------|-----|---------|
| <Context A> | <Context B> | customer-supplier / conformist / ACL / shared kernel / partnership |
| ... | ... | ... |

## Core domain rationale

<one paragraph explaining why the named core domain is the differentiator and why the others are supporting or generic>

## Cross-cutting events

<events from Phase 1 that don't sit cleanly in one context — surface for focused storms to resolve>

## Open questions for focused storms

- <questions to resolve in subsequent per-context storms>

## Recommended order of focused storms

1. **<core-context-slug>** — core domain; storm first
2. **<supporting-context-slug>** — supporting; storm next
3. ...
```

### Phase 3 aggregate entry

```markdown
## <Aggregate Name>

**Boundary:** <what's inside vs. what it references>

**Invariants:**
- <invariant 1>
- <invariant 2>

**Commands handled:**
- <command 1> → emits <event>

**Events emitted:**
- <event 1>

**Compliance / domain notes:** <any default-OFF, regulatory-line, or prohibited-term considerations>
```

### Phase 4 example card

```markdown
# Example: <name>

## Story
<one-paragraph user-facing narrative>

## Rules
- <rule 1>
- <rule 2>

## Examples
- <concrete example 1>
- <concrete example 2>

## Open questions
- <unresolved point>

## Trace
Aggregates touched: <list>
Events emitted: <list>
```

### ADR template

Use your project's standard ADR template. Sections at minimum: Status, Context, Decision, Consequences. Include a link to the storm folder.

### Role prompt (out-of-band / hybrid Stage 1)

```markdown
You are a [role — e.g. product owner, architect, subject-matter expert, compliance reviewer].

You are participating in an event storming exercise for a project described in the brief that follows. You have no other context — no codebase access, no prior conversations, no project memory. The brief is your only source of information.

Your task: produce a [scope-specific output, e.g. "candidate domain event timeline plus candidate bounded contexts" for big-picture scope, or "candidate aggregates with invariants" for focused scope].

Output sections:
1. Domain events (past tense, business language) you'd expect across the lifecycle described in the brief
2. [Scope-specific section — context candidates / aggregate candidates / etc.]
3. Open questions you couldn't answer from the brief alone
4. Assumptions you're making (so we can stress-test them)

Constraints:
- Do not invent product features beyond what the brief describes.
- Do not propose specific implementation choices — model only.
- Where the brief is ambiguous, say so explicitly under "Open questions".

The brief follows.
```

### Synthesis (out-of-band)

```markdown
# Synthesis — <slug>

## Strong agreement
<events / aggregates / contexts that ≥ N roles independently named>

## Divergence
| Topic | Role A position | Role B position | Implication |
|-------|-----------------|-----------------|-------------|

## Open questions raised by multiple roles
- <question> — raised by <roles>

## Vocabulary divergence
| Concept | Role A term | Role B term | Resolution |
```

### Delta (hybrid Stage 3)

```markdown
# Delta — <slug>

## Greenfield blind spots
<things brownfield caught that greenfield missed>

## Brownfield blind spots
<things greenfield saw that brownfield couldn't>

## Recommendations
| # | Recommendation | Greenfield support | Brownfield support | Cost | Decision |
|---|----------------|--------------------|--------------------|------|----------|
```

---

## Anti-patterns to watch for

| Anti-pattern | Symptom | Counter |
|--------------|---------|---------|
| Drifting to aggregate names in Phase 1 | "We need a `Subscription` entity..." | Phase 1 is events only. Postpone naming. |
| Naming aggregates in big-picture mode | "Let's group these as a `Membership` aggregate" | Big-picture mode produces candidate *contexts*, not aggregates. Aggregates are discovered in focused-mode Phase 3, one context at a time. |
| Scoping too narrow on the first pass | A focused storm is invoked for a topic that doesn't yet have known boundaries | If the bounded context isn't already settled, switch to `--mode=big-picture` and discover contexts first. |
| Missing hot-spots | Quiet consensus on a known-contentious area | Force a "what could break this?" round each phase. |
| One voice dominates | Same agent writes 80% of events | Round-robin: each agent contributes before any synthesis. |
| Skipping example mapping | Going Phase 3 → Phase 5 directly | Don't. Examples are where theoretical models break. |
| Talking about migration | "But we'd need to refactor X..." | Out of scope. File a follow-up issue. |
| Modelling around the UI | "This aggregate exists because the editor needs it." | Aggregates exist because of invariants, not UI symmetry. |
| Treating domain-expert input as optional | Calculation- or rule-impacting decisions made without a domain expert | Domain-expert is required for Phase 1 (any rule- or calc-touching topic) and Phase 4. |
| Labelling everything as core domain | All candidate contexts marked `core` in big-picture mode | One context is the differentiator. Others are supporting or generic. If everything is special, nothing is. |
| Asking for greenfield in-harness | "Just prompt them harder to ignore the codebase" | They can't. Agent definitions, working dir, memory, and tools all anchor them to the project. Use `--arch=out-of-band` if you want genuine independence. |
| Thin brief on out-of-band runs | A couple of paragraphs in the brief; positions come back generic and pattern-shaped | The brief IS the agent's context. If it's thin, the output is thin. Spend Stage 0 effort proportional to how seriously you want Stage 1 results. |
| Skipping Stage 2 in hybrid | Reading positions and acting on them directly | Positions are unanchored — they don't know what's already been ruled out. Stage 2 grounds them. Without it, you're acting on textbook DDD with confidence you haven't earned. |
| **Skipping canvas synthesis in hybrid** (Stage 2a) | Hybrid run produces only `brownfield-assessment.md` + `delta.md` + `recommendations.md`; no canonical event timeline, no unified context map, no discrete hot-spots register | The position docs are lenses, not the canonical map. Without `canvas-events.md` + `canvas-context-map.md` + `canvas-hot-spots.md`, Stage 4 ADRs reference a model that exists only in prose across multiple docs. **Always produce the canvas before brownfield assessment in Stage 2.** |
| Conflating scope and architecture | "Big-picture means greenfield, right?" | They're independent. You can run focused-mode out-of-band (stress-test one context against an independent reading) or big-picture in-harness (broad mixed-lens sweep). Pick each on its own merits. |

---

## Project-specific hooks

The skill is generic; your project will have specific guardrails it needs to enforce. Wire them in here:

- **Prohibited-terms list** — at the end of Phase 3 and again in Phase 5, run the proposed vocabulary against your project's prohibited-terms list (if any). Anything matching gets renamed before phase exit. Common prohibited-term sources: regulatory constraints (e.g. industry advice-versus-information lines), brand voice rules, deprecated internal terminology.
- **Default-OFF / opt-in invariants** — if your domain has a "no action without explicit user trigger" rule, surface it as a structural invariant on the aggregate map (Phase 3), not a runtime guard. If you can't express it structurally, the aggregate boundary is probably wrong.
- **Glossary integration** — Phase 5 glossary diff is applied directly to your project's glossary file. Keep entries terse and link to the ADR.
- **ADR numbering** — pick the next free number from your existing ADRs. Commit alongside the storm folder with message `event-storm: <slug> — adr-NNN`.
- **Brief regulatory section (out-of-band / hybrid)** — `brief/03-regulatory.md` must summarise any regulatory or compliance constraints with verbatim citations (the prohibited-terms list, the default-OFF rule, the user-agency framing — whatever your domain requires). The out-of-band agent has no access to the source files. A thin or absent brief here = positions miss the constraints and the whole exercise produces non-compliant proposals.

---

## Claude Team usage

The team is created once at Phase 1 kickoff and persists through Phase 5.

```
TeamCreate(name="event-storm-<topic-slug>", members=[
  product-owner, architect, domain-expert,
  compliance-reviewer, user-researcher, engineer
])
```

Each phase, the facilitator dispatches the relevant subset of team members in parallel for the round-robin step, then synthesises serially. Members can SendMessage to each other within a phase to riff (e.g. architect responds to PO's event proposal in real-time).

The decision-maker is not a team member but is the arbiter for unresolved hot-spots. Surface those explicitly between phases — never let an unresolved hot-spot bleed into the next phase.

After `wrap`, the team is deleted with `TeamDelete`.

---

## Wrap

Run `/event-storm wrap` when the storm's deliverables are ready. Wrap actions differ by mode.

### Focused mode wrap

Run when Phase 5 deliverables are ready.

1. Commit the storm folder + ADR to your project's docs root with message `event-storm: <topic-slug> — adr-NNN`.
2. Apply the glossary diff to your project's glossary file.
3. Write `retro.md` capturing what worked, what didn't, and any skill changes to make.
4. Delete the Claude Team.
5. Close the parent epic / issue with a link to the ADR.
6. File any follow-up implementation issues that fall out of the model — these are NOT part of the storm; they're downstream.

### Big-picture mode wrap

Run when `phase-2-context-discovery.md` is signed off.

1. Commit the storm folder to your project's docs root with message `event-storm: <product-slug> — context discovery`.
2. **No ADR is written at this stage** — strategic decisions belong in the focused storms that follow.
3. **No glossary diff is applied yet** — vocabulary stabilises during focused storms, not before.
4. Write `retro.md` for the big-picture pass.
5. Delete the Claude Team (a fresh team is created per focused storm).
6. **File the focused-storm follow-ups** — one issue per candidate context, in the recommended order from the discovery doc. These become children of the parent epic.
7. Leave the parent epic open until the focused storms have completed.

### Out-of-band wrap

Run when `synthesis.md` is signed off.

1. Commit the storm folder (`brief/`, `prompts/`, `positions/`, `synthesis.md`) from the clean cwd to your project's docs root at `event-storms/<YYYY-MM-DD>-<slug>/` with message `event-storm: <slug> — out-of-band`.
2. **No ADR** — out-of-band runs are exploratory by design. The synthesis informs subsequent decisions, but commits no model.
3. Write `retro.md`.
4. **File any follow-up storms or specific decisions** the synthesis surfaced. Common follow-up: an in-harness focused storm to act on a specific finding, or a hybrid run to stress-test the strongest-disagreement positions.
5. No Claude Team to delete — out-of-band uses none.

### Hybrid wrap

Run when `delta.md`, `recommendations.md`, and decision-maker decisions are in. The canvas (`canvas-events.md`, `canvas-context-map.md`, `canvas-hot-spots.md`) must exist before wrap can run; if they don't, return to Stage 2a.

1. Commit the full storm folder (brief, positions, **canvas-events, canvas-context-map, canvas-hot-spots**, brownfield-assessment, delta, recommendations) to your project's docs root at `event-storms/<YYYY-MM-DD>-<slug>/` with message `event-storm: <slug> — hybrid`.
2. **File ADRs for each accepted recommendation** in your project's ADR folder. One ADR per substantive decision; group only if they're tightly coupled.
3. Apply any glossary changes that fall out of accepted recommendations.
4. Write `retro.md`.
5. **File follow-up issues** — implementation work for accepted recommendations, plus any per-context focused storms triggered by the rethink.
6. Delete the in-harness Claude Team (the out-of-band stage didn't use one).
7. Update the parent epic with status; close once all follow-up issues are filed (epic is informational from this point — implementation tracks via the children).

---

## Common Mistakes

- **Running the storm without a domain-expert on calc-touching or rule-touching topics** — domain assumptions get baked into the model invisibly. Always include a domain-expert for Phase 1 if calculations or domain rules are involved.
- **Not amending the skill in retro** — every storm teaches you something about facilitation. The retro is mandatory, not optional.
- **Letting the storm drift across days without phase gates** — momentum dies. One phase per session, signed off before the next starts.
- **Confusing event storming with brainstorming** — events are observed past-tense facts in the domain, not ideas. "We could add an X aggregate" is not an event.
- **Hybrid runs that skip the canvas (Stage 2a)** — early hybrid runs sometimes jump from positions → brownfield-assessment → delta → recommendations without producing `canvas-events.md` / `canvas-context-map.md` / `canvas-hot-spots.md`. The strategic synthesis docs land but the canonical event/context model lives only in prose scattered across them. Going forward: canvas BEFORE brownfield assessment in Stage 2; gate enforced in skill (see Hybrid Stage 2a above). The canvas IS the model; everything else is commentary on it.
