# User Journey: [Journey Title]

<!--
  Design Template: User Journey
  
  Purpose: Capture a structured, end-to-end user journey that spans actors,
  system boundaries, and coordination concerns. Unlike a User Story (single
  slice of value), a User Journey maps the full flow across phases, actors,
  and responsibilities.

  When to use:
  - Multi-actor workflows (humans + AI agents + services)
  - Flows that cross system boundaries (client ↔ service, local ↔ remote)
  - Collaborative or concurrent scenarios requiring coordination rules
  - Features where observability, presence, or governance matter

  When NOT to use (use a User Story in spec.md instead):
  - Single-actor, single-system interactions
  - Simple CRUD operations
  - Features fully captured by a BDD acceptance scenario

  Provenance (recovered for #363; structure and guidance kept, adaptations
  listed below):
  - Recovered from spec-kitty core, src/charter/offering/templates/architecture/
    user-journey-template.md (added e4adfd7c8f, 2026-02-22). That copy shipped
    in no pack. Core derived it from a public worked journey dated 2026-02-14
    ("Mission Collaboration with N Developers and One or More LLM Contexts");
    core anonymised the reference in 4faa384999 (2026-04-06).
  - Adaptations (neutral examples, #274): "Design Mission Template" became
    "Design Template" (no pack ships a design mission); the CLI / SaaS /
    EventBridge examples became generic boundary and event-transport examples;
    "the gist" became "the source example".
  - New authoring, not recovered (operator ruling on #363, 2026-12-05): the
    "Alternative Paths and Failure Conditions" section and the boundary
    identifiers (BND-n). No historical source has them; their precedent is the
    Happy / Alternative / Error / Edge scenario split of the earlier framework's
    feature-spec template, and analyst-annie's "happy paths, alternate paths,
    and edge cases".
  - Companion: the writing pack's stakeholder-persona-template.md (the deep
    profile behind each row of the Actor table).
  Doctrine alignment: Traceable Decisions (decision capture), Human In Charge
  (actor attribution), Locality of Change (scope boundaries)
-->

**Status**: DRAFT | REVIEW | ACCEPTED
**Date**: YYYY-MM-DD
**Primary Contexts**: [Domain contexts this journey lives in]
**Supporting Contexts**: [Domain contexts this journey touches]
**Related Spec**: [Link to spec.md or domain spec, if applicable]

---

## Scenario

<!--
  One paragraph framing what this journey accomplishes and why it matters.
  Include the initial product slice or MVP scope if applicable.
-->

[Describe the end-to-end scenario in 2-4 sentences. What are participants
trying to achieve? What is the initial scope boundary?]

---

## Actors

<!--
  List every participant type. Annotate with role classification:
  - `human`  — a person (developer, reviewer, admin, end user)
  - `llm`    — an AI/LLM execution context
  - `system` — an automated service, daemon, or infrastructure component

  For each actor, one line: what they do in this journey.

  PERSONA LINK: Each actor maps to a full stakeholder persona. If the persona
  doesn't exist yet, create one using the companion `stakeholder-persona-template.md`
  (writing pack).
  The Actor table here is the inline summary; the Persona file is the deep profile.

  Relationship:
    Actor table (this file)     →  lightweight, inline, journey-scoped
    stakeholder-persona-template.md  →  full profile: motivations, frustrations,
                                        behavioral cues, collaboration preferences,
                                        measures of success

  Use Persona ID to cross-reference. When an actor's behavior in a journey phase
  seems surprising, the full persona explains why (via Behavioral Cues and
  Frustrations sections).
-->

| # | Actor | Type | Persona | Role in Journey |
|---|-------|------|---------|-----------------|
| 1 | [Actor Name] | `human` | [Persona ID or link] | [What they do] |
| 2 | [Actor Name] | `llm` | [Persona ID or link] | [What they do] |
| 3 | [Actor Name] | `system` | [Persona ID or link] | [What they do] |

---

## Preconditions

<!--
  What must be true before this journey can begin?
  Include technical prerequisites, access requirements, and state assumptions.
-->

1. [Precondition 1]
2. [Precondition 2]
3. [Precondition 3]

---

## Journey Map

<!--
  The core of the template. Each row is a phase in the journey.
  
  Columns:
  - Phase:        Sequential phase name (verb-based: Start, Observe, Decide...)
  - Actor(s):     Who is active in this phase (reference actor table)
  - System:       What the system/service does in this phase
  - Boundary:     NEW (see Provenance). Identifier of the system boundary
                  the System column acts in (BND-n, from Responsibilities)
  - Key Events:   Domain events emitted (use PascalCase event names)
  
  Adapt column headers to your domain. The source example used "Local
  Participant(s)" and a hosted service — rename to match your system
  boundaries.
-->

| Phase | Actor(s) | System | Boundary | Key Events |
|-------|----------|--------|----------|------------|
| 1. [Phase Name] | [Who acts] | [What system does] | BND-1 | `EventName1`, `EventName2` |
| 2. [Phase Name] | [Who acts] | [What system does] | BND-1 | `EventName3` |
| 3. [Phase Name] | [Who acts] | [What system does] | BND-2 | `EventName4`, `EventName5` |
| 4. [Phase Name] | [Who acts] | [What system does] | BND-2 | `EventName6` |
| 5. [Phase Name] | [Who acts] | [What system does] | BND-1 | `EventName7`, `EventName8` |

---

## Alternative Paths and Failure Conditions

<!--
  NEW (not in the recovered template; see Provenance). The Journey Map is the
  happy path. List here every way a phase can branch away from it: an
  alternative an actor chooses, an error, a timeout, a boundary that is
  unreachable, a conflict the Coordination Rules must settle.
  - Branches From: the Journey Map phase where the path leaves the happy path
  - Kind:          alternative | error | edge
  - Condition:     what triggers the branch (observable, not a guess)
  - Boundary:      BND-n where the condition is detected
  - Handling:      what the actors and the system do instead
  - Outcome:       where the journey ends up (rejoins phase N, ends, retries)
  Give each path an Acceptance Scenario below when it matters to delivery.
-->

| # | Branches From | Kind | Condition | Boundary | Handling | Outcome |
|---|---------------|------|-----------|----------|----------|---------|
| A1 | [Phase #] | alternative | [Trigger] | BND-n | [What happens instead] | [Rejoins phase N / ends] |
| E1 | [Phase #] | error | [Failure condition] | BND-n | [Detection and recovery] | [Retries / ends with state X] |

---

## Coordination Rules

<!--
  How do actors coordinate when their actions overlap or conflict?
  
  Choose a default posture:
  - **Advisory** (soft): Warnings emitted, no blocking. Actors decide.
  - **Gated** (medium): Progression paused until acknowledgement.
  - **Locked** (hard): Exclusive access enforced via leases.
  
  List the rules as numbered statements. Be explicit about defaults.
-->

**Default posture**: [Advisory | Gated | Locked]

1. [Rule 1 — e.g., "Multiple active drivers are valid state"]
2. [Rule 2 — e.g., "Overlap on same artifact emits warning; default is advisory"]
3. [Rule 3 — e.g., "Progression continues after explicit acknowledgement"]
4. [Rule 4]

---

## Responsibilities

<!--
  Split responsibilities by system boundary. Adapt headers to your domain.
  Examples: Client / Service, Frontend / Backend, Agent / Orchestrator, Local / Remote
  Give each boundary a stable identifier (BND-1, BND-2, ...) so the Journey
  Map, the alternative paths and the event set can name it (NEW; see
  Provenance).
-->

### BND-1: [Boundary A] (e.g., Local Runtime)

1. [Responsibility 1]
2. [Responsibility 2]
3. [Responsibility 3]

### BND-2: [Boundary B] (e.g., Hosted Service)

1. [Responsibility 1]
2. [Responsibility 2]
3. [Responsibility 3]

---

## Scope: [Milestone Name] (e.g., M1, MVP, Phase 1)

<!--
  Define what's IN and OUT of the initial delivery scope.
  Use two sections: Observe (read-only capabilities) and Decide (write/action capabilities).
  Adapt categories to your domain.
-->

### In Scope

1. **Observe**:
   - [What participants can see/monitor]
   - [What state is projected/visible]

2. **Decide**:
   - [What actions participants can take]
   - [What decisions are captured]

### Out of Scope (Deferred)

- [Capability deferred to future milestone]
- [Capability deferred to future milestone]

---

## Required Event Set

<!--
  List all domain events this journey requires. These become the contract
  between system boundaries. Use PascalCase naming.
  
  Group by phase or concern if the list is long (>10 events).
  This section directly informs the event transport / telemetry implementation.
  Boundary (NEW, see Provenance): the BND-n where the event is emitted.
-->

| # | Event | Emitted By | Boundary | Phase |
|---|-------|-----------|----------|-------|
| 1 | `EventName` | [Actor/System] | BND-n | [Phase #] |
| 2 | `EventName` | [Actor/System] | BND-n | [Phase #] |

---

## Acceptance Scenarios

<!--
  BDD-style Given/When/Then scenarios that validate the journey.
  Each scenario should be independently testable.
  Number them for traceability (link from work packages).
-->

1. **[Scenario Title]**
   Given [precondition],
   when [action],
   then [expected outcome].

2. **[Scenario Title]**
   Given [precondition],
   when [action],
   then [expected outcome].

3. **[Scenario Title]**
   Given [precondition],
   when [action],
   then [expected outcome].

---

## Design Decisions

<!--
  Link to ADRs or decision markers relevant to this journey.
  If no ADRs exist yet, capture inline decisions with rationale.
  
  Doctrine alignment: Traceable Decisions — every design choice recorded.
-->

| Decision | Rationale | ADR |
|----------|-----------|-----|
| [What was decided] | [Why] | [Link or "pending"] |

---

## Product Alignment

<!--
  How does this journey align with broader product principles?
  Keep to 3-5 bullet points. Reference governance principles if applicable.
-->

1. [Alignment statement 1]
2. [Alignment statement 2]
3. [Alignment statement 3]
