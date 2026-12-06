# Stakeholder Persona: {{ name }}

<!--
  Design Template: Stakeholder Persona
  
  Purpose: Full profile of an actor who participates in or is affected by a
  design decision. This is the deep companion to the Actor table in
  user-journey-template.md.

  Provenance (recovered for #363; structure and guidance kept, adaptations
  listed below):
  - Recovered from spec-kitty core, src/charter/offering/templates/architecture/
    stakeholder-persona-template.md (added e4adfd7c8f, 2026-02-22). That copy
    shipped in no pack.
  - Core's copy merged two templates from the earlier agent-augmented-development
    framework: the architecture PERSONA.md template and the documentation
    audience-persona-template.md.
  - Adaptations (neutral examples, #274): "Design Mission Template" became
    "Design Template", and the design mission's Discover and Validate phases
    became the discovery and validation of the design (no pack ships a design
    mission).
  - Companion, when the architecture pack is installed: its template
    user-journey-template.md (the Actor table links here). For a *reader* of prose, use the writing pack's
    audience-persona-template.md instead: this template is for a *stakeholder of
    a design decision* (see the stakeholder-alignment tactic).

  Adaptations for design context:
  - Added "Design Impact" section (how design decisions affect this persona)
  - Added "Decision Authority" to Desiderata (maps to Decision Boundary concept)
  - Retained Behavioral Cues (critical for anticipating design friction)
  - Simplified Cross-Context to focus on design-relevant domains
  - Added explicit link back to the User Journey actor table

  When to create:
  - While discovering the design's context and stakeholders
  - When an actor in a user journey needs deeper understanding
  - When stakeholder motivations would change the design direction

  When NOT to create (too heavyweight):
  - Well-understood internal roles (e.g., "CI server")
  - Actors with no design influence (pure observers)
-->

| Field | Value |
|---|---|
| **Category** | `INTERNAL Stakeholder` or `EXTERNAL Stakeholder` |
| **Actor Type** | `human`, `llm`, or `system` |
| **Primary Goal** | [What outcome are they seeking?] |
| **Persona ID** | `[UUID or short identifier]` |
| **Created / Updated** | `YYYY-MM-DD` |
| **Domain / Context** | [Project / Organization] |
| **Status** | `canonical` |

---

## Overview

- **Role Focus**: [Primary domain — business, technical, operational, service]
- **Primary Function**: [How this persona interacts with the system]
- **Environment / Context**: [Where they operate — org type, maturity, sector]

---

## Core Motivations

- **Professional Drivers**: [Why this role exists; what success looks like]
- **Emotional or Cognitive Drivers**: [Mindset that shapes decisions]
- **Systemic Positioning**: [Influencer, operator, consumer, maintainer, governor]

---

## Desiderata

| Category | Expectation / Need | Description |
|----------|-------------------|-------------|
| Information | | [Data, metrics, or insights they depend on] |
| Interaction | | [Touchpoints or communication needs] |
| Support | | [Tools, documentation, or training requirements] |
| Governance | | [Compliance, risk, or accountability expectations] |
| Decision Authority | | [What they can decide autonomously vs. what needs escalation] |

---

## Frustrations and Constraints

- **Pain Points**: [Recurring challenges or inefficiencies]
- **Trade-Off Awareness**: [Compromises they routinely make]
- **Environmental Constraints**: [Budget, time, policy, or cultural barriers]

---

## Behavioral Cues

<!--
  Critical for design: anticipates how this persona will react to proposed
  changes, new workflows, or architectural shifts.
-->

| Situation | Typical Behavior | Interpretation |
|-----------|-----------------|----------------|
| Stable / Routine | | |
| Change / Uncertainty | | |
| Under Pressure | | |

---

## Collaboration Preferences

- **Decision Style**: [Data-driven, consensus-seeking, intuitive, precedent-based]
- **Communication Style**: [Brief updates, detailed analysis, async, face-to-face]
- **Feedback Expectations**: [What form and tone of feedback they find constructive]

---

## Design Impact

<!--
  Design-specific section. Captures how design decisions affect this
  persona and what they need from the design process.
  
  This section bridges the persona to validating the design:
  "Does this design serve this stakeholder's needs?"
-->

- **Affected By**: [Which design decisions directly impact this persona?]
- **Needs From Design**: [What must the design provide for this persona to succeed?]
- **Risk If Ignored**: [What happens if this persona's needs aren't considered?]
- **Acceptance Signal**: [How do we know the design works for them?]

---

## Measures of Success

| Dimension | Indicator | Type |
|-----------|-----------|------|
| Performance | | [Quantitative — metrics, KPIs] |
| Quality | | [Qualitative — usability, satisfaction, accuracy] |
| Growth | | [Learning, autonomy, collaboration depth] |

---

## Narrative Summary

<!--
  A concise, humanizing synthesis (1-2 paragraphs). Combine motivation,
  constraint, and relational context. This is what helps designers empathize
  and make trade-offs around this persona.
-->

[Write a brief story-form summary that captures this persona's relationship
to the system being designed. What do they care about? What frustrates them?
What would delight them?]

---

