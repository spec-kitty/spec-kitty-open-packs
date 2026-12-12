---
title: 'E3 draft: DIRECTIVE_047 Audience-Oriented Writing (directive, writing)'
description: A representative E3 artefact in the writing domain. It recovers the Target Audience Personas forces and consequences for DIRECTIVE_047, and tests it against editorial work on a book chapter.
doc_status: draft
updated: '2026-12-12'
related:
- research/e3
---
# E3 draft: DIRECTIVE_047 Audience-Oriented Writing (directive, writing domain)

> This is a draft proposal; the released pack is unchanged. Knowledge markers are defined in the
> [E3 index](../README.md#knowledge-markers).

## Sources

| Ref | Source |
| --- | --- |
| C | `spec-kitty-open-packs@4f61fe7` `packs/writing/directives/047-audience-oriented-writing.directive.yaml` (`enforcement: advisory`). It says: "An artifact with no identifiable target audience is incomplete, not merely stylistically weak"; validation: "The artifact names its target persona." |
| UP | `quickstart_agent-augmented-development@141d273` `doctrine/directives/022_audience_oriented_writing.md`: "Ensure every written artifact explicitly targets the correct reader persona, leveraging the 'Target-Audience Fit' approach"; "Reject drafts that lack a clear persona framing". |
| PPP | `penguin-pragmatic-patterns@fbffe04` `content/practices/target_audience_personas.md`. It has Enablers, Deterrents, Consequences, Mitigations, and Criticism & Clarifications. |

## Fidelity assessment

| Fidelity | Verdict | Evidence |
| --- | --- | --- |
| **Artefact** | Preserved | The directive exists. The upstream "approach" `target-audience-fit` and the PPP practice have no open-packs counterpart of their own (§CA.3 of the transfer section: "NOT FOUND"). |
| **Semantic** | Rule preserved, circumstances lost | The PPP deterrents qualify the practice, but C treats every human-facing artefact as needing a named persona. |
| **Expressive** | **Force mismatch** | `advisory`, yet "incomplete, not merely stylistically weak". The ADR on enforcement defaults (2026-11-18-1) says prose should not restate force, and here it contradicts it. In UP the force was "Reject drafts …". |

## Proposed content (representation-neutral)

### Applicability (machine-evaluable)

- **Artefact audience:** a human reader, not machine-readable output. [C scope; ∅ for machine artefacts]
- **Activity:** drafting and revising human-facing text. [C]

### Suitability: environmental forces [S: PPP]

**Enabling:**
- a diverse audience (one text serves several roles);
- long-form content (courses, whitepapers, documentation);
- concepts that vary in technical complexity;
- clearly defined goals for the content.

**Resisting:**
- time constraints ("Crafting personas takes additional effort");
- highly specialised content for an ultra-niche audience;
- **audience homogeneity** ("If all readers share the same background and expertise, segmentation may not add value").

**Interpretation [D].** Under homogeneity, *naming* the one audience is still cheap and useful. What
the deterrents argue against is *segmenting* into personas. The rule "name the audience" survives
every deterrent; "write per persona" does not.

### Benefits [S: PPP Rationale]

- Aligns the text with real reader expectations.
- Prevents misalignment across skill levels.
- Keeps content consistent across types.

### Disadvantages and consequences [S: PPP]

- Over-segmentation.
- Misalignment when personas are not validated.
- Inflexibility as audiences change.
- Duplication from over-personalising.
- Cognitive load on writers.

**Mitigations [S]:**
- 2–4 core personas;
- test personas against real readers;
- treat personas as living artefacts;
- progressive disclosure;
- signposting;
- feedback loops;
- layered writing.

### Failure modes [S: PPP Criticism & Clarifications]

- Personas based on stereotypes or "political game-play" instead of research.
- Several contradicting persona sources, where a single source of truth is needed.
- No flexibility for readers who fit no persona.

### Normative character

- **Current:** `advisory`, with integrity-rule prose that reads as an obligation. [C]
- **E3 proposal**, a wording change only, **not applied**:
  - restate the integrity rule as the author's *importance* ("a missing audience is the most common
    reason a text misses its reader");
  - leave the declared default `advisory` unchanged.
- That removes a prose claim of force, with **no change of declared obligation**. It still touches
  how strictly the text reads, so → Referral **R-E3-4** (a small one).

### Discretion

The writer decides whether segmentation is worth it. Naming the audience is the low-cost floor. [D, from PPP]

## Scenario check (E1 scenario 4: writing and revising a book chapter)

| Phase | Applicable | Suitability | Note |
| --- | --- | --- | --- |
| Drafting a chapter of a technical book | Yes | Enablers: long-form, varied complexity, possibly a mixed audience | Name the book's primary persona or personas once, at book level. A chapter inherits them. [D] |
| Revising for a copy editor | Yes | Mostly homogeneous audience; time constraints | Check alignment, don't re-segment. |
| Can Charter decide? | Applicability, yes (human-facing text, writing activity) | Only if the environment declares the audience or the deadline. Otherwise the writer judges. | Charter can supply the PPP forces as decision support. |

A mixed-domain undertaking, such as the COBOL-to-Java migration book, has both a writing and a
software activity. This directive applies to the writing activity only. [C scope; D]

**D4 (Architect, 2026-12-12): adoption is separate from operational applicability.** In the book
undertaking, DIRECTIVE_047 is adopted once, in the established Charter:
- it **pertains** to chapter drafting and revision;
- it **does not pertain** to COBOL analysis or Java implementation.

Moving between these activities changes what pertains, not the activation.
