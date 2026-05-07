# Canvas — Context Map

> Stage 2a output. The bounded contexts and their relationships as the room ratified them after walking the five OOB positions and producing [`canvas-events.md`](./canvas-events.md). Three cores plus a Compliance overlay; seven supporting contexts; relationships drawn explicitly.

## The decomposition

Three cores carry the load. Each owns aggregates with their own consistency boundaries, vocabulary, and team-ownership shape. A Compliance overlay observes the cores. Seven supporting contexts surround the cores: Tax Computation, Tax Rules, Payment Pipeline, Customer Profile, Plan Catalog, Default Assumptions, Onboarding.

### Cores

**Subscription Lifecycle.** Owns the Subscription aggregate, the Subscription state machine, plan changes, pause/resume, cancellation, transitions. Publishes events: `Subscription created`, `Trial period started`, `Trial converted to paid`, `Subscription upgraded`, `Subscription downgraded`, `Subscription paused`, `Subscription resumed`, `Subscription cancelled`. Does not own billing; does not produce invoices.

**Billing Outcome.** Owns BillingRun, Invoice, CreditMemo as aggregates. Owns the act of billing (BillingRun) and the customer-visible records (Invoice, CreditMemo). Listens to Subscription Lifecycle's events; decides when a BillingRun fires; produces zero or more Invoices per BillingRun (the reshape).

**Tax & Proration Tracking.** Owns ProrationLine and TaxLine as aggregates. Invoked by Billing Outcome at line-creation time. Reads Tax Rule (from Tax Rules context) and Customer (from Customer Profile context) and produces lines. Pins the Tax Rule version at compute time on every TaxLine.

### Compliance overlay

Cross-cutting. Subscribes to a published event stream from the cores. Owns audit-evidence aggregates (audit-log entries, evidence records). Does not own business decisions. Produces real-time signals (Compliance flags) and historical records (audit log).

### Supporting contexts

**Tax Computation.** Stateless from the domain perspective. Given (Tax Rule version, transaction, customer status), produces a TaxLine. Invoked by Tax & Proration Tracking. Lives in `lib/tax/computation.py`.

**Tax Rules.** Versioned canonical record (under the recommendation, currently isn't). Owns the Tax Rule aggregate with effective-from/effective-until dates and a version identifier. Read-mostly from the cores' perspective; writes happen only when authoritative rule sources update. The recommendations argue this earns peer canonical-record context status.

**Payment Pipeline.** Downstream of Billing Outcome. Receives Invoice; attempts payment; writes outcome back. Separate aggregate, separate consistency boundary, separate team-ownership in the medium term.

**Customer Profile.** Upstream-shared-kernel for the cores. Identity, address, tax status (with version history under the recommendation). Read by every core; written rarely (registration, status confirmation, address change).

**Plan Catalog.** Upstream of Subscription Lifecycle. Read-mostly. Owns Plan and Plan version.

**Default Assumptions.** Sits between Onboarding and the cores. Applies fallback values when a Customer record is incomplete. Specifically risky around the B2B/B2C VAT case.

**Onboarding.** Upstream of Customer Profile. Captures the data the cores need before billing can start. Includes the VIES validation flow for EU B2B customers.

## The relationship pattern

Drawing each contract explicitly. The patterns are the standard DDD context-map vocabulary: upstream-shared-kernel, customer-supplier, conformist, partner, separate-ways, anticorruption-layer, published-language.

### Cores ↔ Compliance overlay

**Pattern: published-language (cores publish, Compliance consumes).** The cores commit to a stable event vocabulary. Compliance subscribes. The cores can evolve their internal aggregates without breaking the audit log, provided the published events stay backward-compatible.

This contract is new under the recommendation. Currently the audit log reads directly into the cores' state, which is fragile in two distinct ways. First, an internal rename in a core (a column renamed, an aggregate split) silently breaks the audit log until someone notices the audit trail going thin. Second, the audit log's read pattern competes with the cores' write pattern at the same table; the contention has been a source of latency complaints from both directions.

The reshape changes this to a published-event subscription. The cores publish to a dedicated event stream, indexed by sequence number; Compliance consumes from the stream. Internal core changes do not propagate to the audit log unless they change the published event shape — which is itself a deliberate, contract-aware change. The latency contention disappears because Compliance reads from a separate store.

### Subscription Lifecycle ↔ Billing Outcome

**Pattern: customer-supplier (Subscription Lifecycle is upstream).** Billing Outcome subscribes to Subscription Lifecycle's events. When a `Subscription upgraded` event fires, Billing Outcome decides whether and how to bill. Subscription Lifecycle does not know whether Billing Outcome reacted; it just announces.

The subscription state at the moment of billing is the load-bearing fact. Billing Outcome's BillingRun captures the Subscription state version it acted on, so a replay can reproduce what was billed against what state.

### Billing Outcome ↔ Tax & Proration Tracking

**Pattern: partner (peer cores with bidirectional contract).** Billing Outcome invokes Tax & Proration Tracking at line-creation time. Tax & Proration Tracking produces ProrationLines and TaxLines and writes them back to the Invoice through a defined interface. Both cores own data; both have invariants the other has to respect.

This is the relationship Product Owner and User Research wanted folded into a single core. The canvas keeps them separate. The argument: the consistency boundary of an Invoice (line-item totals match charge total) is owned by Billing Outcome; the consistency boundary of tax computation (rule version pinned to TaxLine) is owned by Tax & Proration Tracking. Folding them merges the consistency arguments and leaks one into the other.

### Tax & Proration Tracking ↔ Tax Computation

**Pattern: customer-supplier (Tax Computation is downstream-supplier).** Tax & Proration Tracking calls Tax Computation when it needs to compute a TaxLine amount. Tax Computation is stateless; the call passes (Tax Rule version, transaction, customer status) and returns the line amount.

### Tax Computation ↔ Tax Rules

**Pattern: conformist (Tax Computation conforms to Tax Rules' shape).** Tax Computation reads from Tax Rules with whatever shape Tax Rules publishes. There is no anticorruption layer; the rule shape is the contract. Tax Rules' versioning model is what the recommendation argues should be promoted to canonical-record status.

### Customer Profile ↔ everyone

**Pattern: upstream-shared-kernel.** Customer Profile is upstream of every core that needs to read customer attributes. Customer ID, address, jurisdiction, tax status. Every core reads; only Onboarding writes (with rare exceptions).

The shared-kernel risk: every core depends on Customer Profile's shape. Changes to Customer Profile cascade. The in-flight Customer / CustomerProfile split is exactly this kind of change, which is why the storm's recommendations sequence after it.

### Onboarding ↔ Customer Profile

**Pattern: upstream-supplier.** Onboarding writes to Customer Profile. Onboarding owns the capture flow (including VIES validation for EU B2B and the equivalent HMRC API check for UK B2B); Customer Profile owns the resulting record. Validation timestamps are pinned, not just validation outcomes — a VAT number that was valid in 2024 may not be valid in 2026, and the audit chain has to know when SnazzyPay last looked.

### Default Assumptions ↔ Customer Profile

**Pattern: anticorruption-layer.** Default Assumptions sits between an incomplete Customer record and the cores that read Customer Profile. The cores see a complete-looking Customer, with the fallback applied. Default Assumptions records that the fallback ran (in `Default assumption applied` events), which is what lets Compliance distinguish a confirmed B2C customer from a B2C-by-default one.

The anticorruption-layer label is deliberate. The cores should not be aware that a fallback was applied; they should treat the Customer record as authoritative. Default Assumptions does the work of making an incomplete record appear authoritative *and* logs the fallback for downstream observers.

### Plan Catalog ↔ Subscription Lifecycle

**Pattern: customer-supplier (Plan Catalog upstream).** Subscription Lifecycle reads Plan to validate Subscription creation. Plan changes cascade through Subscription state.

### Billing Outcome ↔ Payment Pipeline

**Pattern: customer-supplier (Billing Outcome upstream).** Billing Outcome publishes "Invoice ready for payment" events. Payment Pipeline consumes, attempts payment, publishes outcome events back. Each side has its own aggregates and its own consistency boundary; the seam is the event contract.

## Diagram — context map

```mermaid
flowchart TB
    subgraph Cores
        SL["Subscription Lifecycle<br/>(structural core)"]:::core
        BO["Billing Outcome<br/>(experiential core)"]:::core
        TPT["Tax and Proration<br/>Tracking (calc. core)"]:::core
    end

    subgraph "Compliance overlay"
        CO["Compliance<br/>(cross-cutting)"]:::overlay
    end

    subgraph "Supporting contexts"
        TC["Tax Computation"]:::supporting
        TR["Tax Rules<br/>(canonical-record candidate)"]:::candidate
        PP["Payment Pipeline"]:::supporting
        CP["Customer Profile"]:::supporting
        PC["Plan Catalog"]:::supporting
        DA["Default Assumptions"]:::supporting
        Onb["Onboarding"]:::supporting
    end

    Onb -->|writes| CP
    DA -.fallback.-> CP
    PC -->|read by| SL
    SL -->|events| BO
    BO -->|invokes| TPT
    TPT -->|reads| TR
    TPT -->|invokes| TC
    TC -->|reads| TR
    CP -->|shared kernel| SL
    CP -->|shared kernel| BO
    CP -->|shared kernel| TPT
    BO -->|publishes| PP
    PP -.outcome.-> BO

    SL -.published events.-> CO
    BO -.published events.-> CO
    TPT -.published events.-> CO
    DA -.fallback events.-> CO
    Onb -.confirmation events.-> CO

    classDef core fill:#FF6B35,stroke:#333,color:#fff,stroke-width:3px
    classDef overlay fill:#A569BD,stroke:#333,color:#fff,stroke-width:2px
    classDef supporting fill:#5DADE2,stroke:#333,color:#fff
    classDef candidate fill:#FCF3CF,stroke:#333,color:#000,stroke-dasharray: 5 3
```

## What this map argues

The cores carry the business decisions; the overlay observes them; the supporting contexts feed and consume. The two contracts that earn the most weight are the published-event vocabulary between cores and Compliance, and the partner relationship between Billing Outcome and Tax & Proration Tracking.

Two relationships in the map are recommendations rather than current state:

1. **Tax Rules earning peer canonical-record context status.** Currently Tax Rules is treated as a read-only configuration source; the recommendation argues for it to be a versioned canonical record on equal footing with Subscription Lifecycle's event history. The map shows the relationship as the recommendation argues for; the brownfield assessment will name the gap.
2. **The published-event vocabulary between cores and Compliance.** Currently the audit log reads into core state; the recommendation argues for cores publishing events that Compliance subscribes to. The map shows this as the target state.

## See also

- [`canvas-events.md`](./canvas-events.md) — the timeline of events these contexts produce and consume.
- [`canvas-hot-spots.md`](./canvas-hot-spots.md) — where contexts collide.
- [`brownfield-assessment.md`](./brownfield-assessment.md) — where the implied codebase agrees and disagrees with this map.
- [`recommendations.md`](./recommendations.md) — what the team carries forward, including the Tax Rules promotion.
