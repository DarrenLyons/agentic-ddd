# Further Reading

An opinionated reading list, not a bibliography. Each entry says what the work is
good for, why I recommend it, who it isn't for, and one caveat. If a book is on
this list, it's because it earned its place by changing how I work — not because
it's the canonical citation.

The list is short on purpose. A long list reads as comprehensive and is rarely
read. A short list reads as opinionated and gets used.

---

## DDD foundations

### Eric Evans — *Domain-Driven Design: Tackling Complexity in the Heart of Software* (2003)

**What it's good for:** the foundational vocabulary of strategic DDD — bounded
context, ubiquitous language, aggregate, anti-corruption layer, core domain,
context map. Almost every DDD term you'll encounter elsewhere traces back here.

**Why I recommend it:** the strategic patterns chapters (Part IV) hold up
remarkably well twenty years on. The implementation patterns are dated; the
strategic ones are not. Read for the framing, not the code.

**Who it's not for:** anyone looking for an "implement DDD in week one" guide.
The book is long, dense, and not designed to be read cover-to-cover.

**Caveat:** skip Part III on the first read. Come back to it when you have a
project that actually needs aggregate-design discipline.

### Vaughn Vernon — *Implementing Domain-Driven Design* (2013)

**What it's good for:** the practitioner's bridge between Evans's strategic
patterns and shippable code. Concrete examples, real trade-offs, and a working
sample application.

**Why I recommend it:** it gives you the "what does this actually look like in
a codebase" answer that Evans largely sidesteps. Useful when your team has read
Evans and is asking "now what?"

**Who it's not for:** anyone allergic to enterprise-Java-shaped code samples.
The principles are universal; the syntax is dated.

**Caveat:** the book is long. The first hundred pages and the bounded-context
chapter (Chapter 2) are the highest-value sections.

### Vaughn Vernon — *Domain-Driven Design Distilled* (2016)

**What it's good for:** a 150-page distillation of strategic DDD. The book to
hand a new team member who needs the vocabulary fast.

**Why I recommend it:** it's the shortest DDD book that actually says something.
Most "DDD in a weekend" books drop the strategic patterns and become aggregate
tutorials; this one keeps the strategic frame and trims the implementation noise.

**Who it's not for:** anyone who wants the canonical-source citation. Cite Evans
for that; use this for onboarding.

**Caveat:** treat it as a primer, not a reference. The deeper questions still
need Evans or Vernon's longer book.

---

## Event storming

### Alberto Brandolini — *Introducing EventStorming* (Leanpub, ongoing)

**What it's good for:** the canonical introduction to the event-storming format
from the person who invented it. Sticky-note colours, phase progression,
big-picture vs design-level distinction, common pitfalls.

**Why I recommend it:** there's no substitute for reading Brandolini's own
account. Other write-ups simplify or specialise; this one is the source.

**Who it's not for:** anyone expecting a finished textbook. The book has been
"in progress" on Leanpub for years and reads like it. Skip in-progress chapters
and read the stable ones.

**Caveat:** the book assumes a co-located physical workshop. The translation to
remote-first or AI-assisted storming is something you have to do yourself —
which is part of what this codebook is about.

### Avraham Poupko — selected essays and conference talks

**What it's good for:** the most thoughtful working practitioner of event
storming and DDD discovery techniques in the public conversation. Writes and
speaks about the *facilitation* of discovery — how to make storms productive,
where they fail, what to do when they get stuck.

**Why I recommend it:** facilitation is the underrated craft. Brandolini gives
you the format; Poupko gives you the moves that make a session work.

**Who it's not for:** anyone looking for a single canonical reference. Poupko's
work is scattered across talks, blog posts, and conference videos. Treat it as
a reading project.

**Caveat:** start with the most recent talks. The earlier work is good; the
recent work is sharper.

---

## Strategic patterns and architectural thinking

### Gregor Hohpe — *The Software Architect Elevator* (2020)

**What it's good for:** the framing that strategic technical decisions are
movements between altitudes — penthouse to engine room and back — and that the
architect's job is to ride the elevator, not to live on one floor. Sharp,
opinionated, and full of metaphors that stick.

**Why I recommend it:** it's the best book I've found on what strategic
technical leadership actually looks like as a working practice. DDD's strategic
patterns are most useful when paired with this kind of altitude awareness.

**Who it's not for:** anyone who wants implementation patterns. This book is
about decision-making and communication, not about code.

**Caveat:** the book is structured as a series of essays. Read the table of
contents and pick the chapters that match your current problem rather than
reading cover-to-cover.

### Sam Newman — *Building Microservices* (2nd ed., 2021)

**What it's good for:** pragmatic context-mapping. The book is nominally about
microservices, but the most valuable chapters are the ones on splitting
monoliths, identifying seams, and thinking about service boundaries — which is
context mapping by a different name.

**Why I recommend it:** the strategic-DDD content is excellent and largely
hidden inside a microservices wrapper. Read it for the boundary thinking;
ignore the parts where it's selling microservices as such.

**Who it's not for:** anyone looking for a microservices advocacy piece.
Newman is balanced enough that pure advocates find him insufficiently
enthusiastic.

**Caveat:** the architectural chapters are the load-bearing ones. The
operational chapters (deployment, observability) are good but less unique.

---

## AI agentic engineering

### Anthropic — *Claude Code documentation*

**What it's good for:** the load-bearing prior art for the agent / skill / hook
architecture this codebook uses as its reference shape. Read the agent definitions
section, the skills section, and the hooks section; the rest is reference material.

**Why I recommend it:** this codebook isn't claiming to invent agentic
engineering — it's claiming that DDD's strategic patterns translate well to it.
Reading the underlying architecture makes the claim checkable.

**Who it's not for:** anyone who's already fluent in another agentic harness
(Cursor, Cline, Aider, Codex CLI) and just wants the methodology — the patterns
generalise, but the docs lean Claude-Code-specific. The methodology essays and
the case study are the harness-agnostic reading.

**Caveat:** the docs change. Reference the version-tagged URL where it matters,
not the rolling-latest one.

### Documentation for other agentic harnesses

If you're using something other than Claude Code, the equivalent documentation is
worth the same read for your own harness's agent / skill / context conventions.
The methodology in this codebook applies to any of them; only the file shapes
differ. Cursor's rules documentation, Cline's rule format reference, and Aider's
conventions guide are the natural companions for those ecosystems. Codex CLI and
the OpenAI agent SDKs document their own equivalents.

### *Selected essays from the field*

**What it's good for:** the best writing on AI-agentic engineering is currently
in essays, blog posts, and conference talks rather than books. The field is
moving too fast for books to catch up.

**Why I recommend it:** pick three or four practitioners whose writing has
changed how you work, and follow them. The signal-to-noise ratio in this corner
of the field is better in long-form posts than in the book market.

**Who it's not for:** anyone who needs a single canonical reference. There
isn't one yet.

**Caveat:** AI-agentic-engineering writing aged faster than I expected to write
this list. Treat anything more than 12 months old as historical context, not
current practice.

---

## OSS reference repos

This section is honestly thin. Most public agent / skill repos are either too
new to have proven their patterns or too narrow to read for general lessons.
The handful below are worth a look as reference architectures, not as
templates to copy.

- **Anthropic's `superpowers` skill collection** — opinionated, well-structured,
  and useful as a reference for how skills can compose. Read for the
  meta-patterns (skill-creator, writing-skills) more than for the individual
  skills.
- **Pick your own.** I'd rather under-recommend here than fill the section with
  repos that don't earn the slot. If you find one that does, open a Discussion
  and propose adding it.

**Caveat:** OSS skill repos are a young category. Expect this section to grow
in v1.1 once the dust has settled on what good looks like.

---

## What I deliberately left off

- **Cargo-cult DDD blog posts.** There's a vast ecosystem of "DDD in 5 minutes"
  posts that mostly teach aggregate-design as if it were the whole of DDD.
  They're not on this list because they actively mislead about where the value
  is (strategic, not tactical).
- **Books that are mostly Spring/Java tutorials with DDD vocabulary.** Useful if
  you work in that ecosystem; not generalisable enough to recommend broadly.
- **Anything I haven't read.** The list is what I've actually used, not what's
  reputed to be good. If something obvious is missing, the most likely reason
  is I haven't got to it yet.

If you've read something that should be on this list and isn't, open a
Discussion. The bar is high but not closed.
