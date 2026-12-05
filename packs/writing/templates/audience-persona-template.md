<!--
  Writing Template: Audience Persona (a reader of prose)

  Purpose: author a reusable writing-audience persona: who reads a piece of
  prose, and how to calibrate tone, depth and structure for them. The finished
  personas in assets/audiences/ follow exactly this shape. A blank or
  half-filled copy does not belong in that catalog (see its README); it belongs
  here, as the scaffold.

  This is not the stakeholder persona. For someone with a stake in a design
  decision, use stakeholder-persona-template.md and the stakeholder-alignment
  tactic.

  Provenance (recovered for #363; adaptations listed below):
  - Body: verbatim from the architecture PERSONA.md template of the earlier
    agent-augmented-development framework (created as
    docs/templates/automation/PERSONA.md in 9df0fd1, 2025-11-15; last changed
    at doctrine/templates/architecture/PERSONA.md in 15a1616, 2026-02-07). The
    shipped writing personas are filled-in copies of it.
  - Template Usage Notes below: verbatim from that framework's
    doctrine/templates/documentation/audience-persona-template.md (bf3d526,
    2026-02-08), except the one pointer it held (to the framework's
    target-audience-fit approach) now names this pack's artifacts.
  - Eliciting the persona below: excerpted and paraphrased from the
    framework's "Target Audience Personas" practice note (pubdate
    2025-03-09); the four step names are its own.
  - Adaptations: the notes sit in this comment so a copy starts clean. The
    `Category` line keeps the original INTERNAL/EXTERNAL "Stakeholder" wording
    that the shipped personas use; here it means whether the reader is inside
    or outside the organisation.

  Eliciting the persona (practice note, excerpted):
  1. Identifying the Primary Reader Groups: who will engage with the content;
     consider experience levels, roles and motivations.
  2. Creating Distinct Personas: for each reader group, its background,
     experience level, pain points, and what it seeks. A possible minimal
     template is a table of Name, Role, Experience, Pain Points, What They
     Seek, and How They Engage with Content; grow it into the sections below.
  3. Adapting Communication Based on Personas: adjust tone, depth and style;
     consider whether additional explanations, summaries or examples are
     needed.
  4. Split when Necessary: if personas have vastly different needs, develop
     multiple versions of the same core content rather than forcing one
     document to cater to all.

  Template Usage Notes (verbatim, without the Markdown emphasis):

  Filling out this template:
  1. Overview - Establish the persona's identity quickly. What role do they
     play? What context do they operate in?
  2. Core Motivations - Understand *why* they care. What drives their
     engagement with documentation?
  3. Desiderata - Be specific about needs. Vague "wants clear documentation"
     isn't actionable; "needs step-by-step examples with code snippets" is.
  4. Frustrations - Honest assessment of pain points guides empathy. What
     obstacles do they face?
  5. Behavioral Cues - How do they act in different scenarios? This guides
     tone and format choices.
  6. Collaboration Preferences - How do they work with others? This shapes
     interactive documentation patterns.
  7. Measures of Success - How do they define "done"? This clarifies what
     documentation should enable.
  8. Narrative Summary - Bring the persona to life. Make them memorable for
     content creators.

  Deletion-safe sections: If a section doesn't apply, delete it rather than
  leaving placeholder text.

  Voice: Write in clear, observational prose. Avoid stereotypes; base personas
  on research or real user feedback.

  How many personas? Start with 2-3 primary personas. More than 5 becomes
  unwieldy.

  Usage in practice:
  - Reference personas when planning documentation structure
  - Use desiderata table to audit existing documentation gaps
  - Cite personas in content reviews to justify tone/depth choices
  - Update personas quarterly based on user feedback

  Integration with writing workflow:
  1. Planning phase: Select target persona(s) for new documentation
  2. Drafting phase: Write for that persona's desiderata and communication
     preferences
  3. Review phase: Validate content against persona's behavioral cues and
     success measures
  4. Revision phase: Adjust tone/depth/structure based on persona fit
     assessment

  In this pack: select a persona before drafting (writing-audience-catalog
  tactic, audience-oriented-drafting procedure), and name it in the page's
  `audience:` frontmatter (declare-page-audience procedure).
-->

# Persona: {{ name }}

**Category:** `INTERNAL Stakeholder` / `EXTERNAL Stakeholder`  
**Audience Type:** What sort of person or system is this?  
**Primary Goal:** What is their main objective or purpose? Why do they do what they do? What outcome are they seeking?  
**Reading Context:** When and where will this persona description be used?  

---

## Overview

> **Purpose:** Describe the role or persona in context — who they are, what they do, and how they relate to the system, product, or service.
> Keep tone analytical, neutral, and empathetic.

* **Role Focus:**
  *Summarize primary domain (e.g., business, technical, operational, service).*

* **Primary Function:**
  *Describe how this persona interacts with the product, process, or system.*

* **Environment / Context:**
  *Where they operate (organization type, maturity level, sector, or domain).*

---

## Core Motivations

> *What drives this person in their role? Frame motivations as internal forces or priorities rather than job tasks.*

* **Professional Drivers:**
  *Why this role exists and what success looks like for them.*

* **Emotional or Cognitive Drivers:**
  *What mindset or outlook shapes their behavior and decisions.*

* **Systemic Positioning:**
  *Where they fit within the broader ecosystem (influencer, operator, consumer, maintainer).*

---

## Desiderata

> *What this persona needs from the system, service, or collaboration to succeed.*

| Category    | Expectation / Need | Description                                         |
|-------------|--------------------|-----------------------------------------------------|
| Information |                    | *Data, metrics, or insights they depend on.*        |
| Interaction |                    | *Touchpoints or communication needs.*               |
| Support     |                    | *Tools, documentation, or training requirements.*   |
| Governance  |                    | *Compliance, risk, or accountability expectations.* |

---

## Frustrations and Constraints

> *Describe systemic or behavioral constraints that make their work harder.*
> Use concrete, real-world phrasing — not caricature.

* **Pain Points:** *List recurring challenges or inefficiencies they face.*
* **Trade-Off Awareness:** *What compromises they routinely make.*
* **Environmental Constraints:** *Budget, time, policy, or cultural barriers.*

---

## Behavioral Cues

> *Describe how this persona behaves under normal and stressful conditions.*
> Useful for anticipating design, communication, or collaboration friction.

| Situation            | Typical Behavior | Interpretation |
|----------------------|------------------|----------------|
| Stable / Routine     |                  |                |
| Change / Uncertainty |                  |                |
| Under Pressure       |                  |                |

---

## Collaboration Preferences

> *How they prefer to work and communicate — essential for inter-role alignment.*

* **Decision Style:** *Data-driven, consensus-seeking, intuitive, etc.*
* **Communication Style:** *Brief updates, detailed analysis, face-to-face reflection.*
* **Feedback Expectations:** *What form and tone of feedback they find constructive.*

---

## Measures of Success

> *Define what “good” looks like for them, in both outcome and process.*

| Dimension   | Indicator | Type                                               |
|-------------|-----------|----------------------------------------------------|
| Performance |           | *Quantitative (metrics, KPIs).*                    |
| Quality     |           | *Qualitative (usability, satisfaction, accuracy).* |
| Growth      |           | *Learning, autonomy, collaboration depth.*         |

---

## Cross-Context Adaptation

> *If this persona appears in both technical and service contexts, note domain-specific behaviors.*

| Domain    | Specific Focus | Adaptation Notes                      |
|-----------|----------------|---------------------------------------|
| Technical |                | *E.g., developer, architect, tester.* |
| Service   |                | *E.g., customer, user, facilitator.*  |

---

## Narrative Summary

> *A concise, humanizing synthesis (1–2 paragraphs).*
> Combine motivation, constraint, and relational context into a single readable portrait.
> This is what helps others empathize and design around this persona.

---

## Metadata

| Field                 | Value                                                         |
|-----------------------|---------------------------------------------------------------|
| **Persona ID**        | `UUID`                                                        |
| **Created / Updated** | `YYYY-MM-DD`                                                  |
| **Domain / Context**  |                                                               |
| **Linked Artifacts**  | *Patterns, practices, or documents referencing this persona.* |

