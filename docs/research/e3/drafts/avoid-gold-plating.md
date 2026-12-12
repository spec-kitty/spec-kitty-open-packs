---
title: 'E3 draft: avoid-gold-plating (tactic)'
description: A representative revised artefact for Operation Enlightened Kitty strand E3. It recovers the Pragmatic Penguin Patterns forces and consequences, and the original register of the evidence checklist, without changing the released pack.
doc_status: draft
updated: '2026-12-12'
related:
- research/e3
---
# E3 draft: `avoid-gold-plating` (tactic)

> **This is a draft proposal, not pack content.** The released artefact
> `packs/foundation/tactics/avoid-gold-plating.tactic.yaml` is unchanged. Each claim carries a
> knowledge marker:
>
> | Marker | Meaning |
> | --- | --- |
> | **[S]** | Stated by a named source |
> | **[C]** | In the current artefact |
> | **[D]** | Derived by E3, needs the author's confirmation |
> | **[?]** | Not known; no source says |
> | **[∅]** | Established absence; a source says it does not apply |
>
> See the [E3 index](../README.md).

## Sources

| Ref | Source |
| --- | --- |
| C | `spec-kitty-open-packs@4f61fe7` `packs/foundation/tactics/avoid-gold-plating.tactic.yaml` |
| PPP | `sddevelopment-be/penguin-pragmatic-patterns@fbffe04` `content/practices/avoid_gold_plating.md` (published at patterns.sddevelopment.be) |
| LED | `spec-kitty@623057f97` `src/doctrine/_reference/penguin-pragmatic-patterns/candidates/avoid-gold-plating.import.yaml`. Its adaptation note reads "Include the deterrents (long-term projects, safety-critical contexts) as step guards." |
| UP | `sddevelopment-be/quickstart_agent-augmented-development@141d273`: `doctrine/directives/021_locality_of_change.md` and `doctrine/approaches/locality-of-change.md` (the origin of the seven-question checklist) |
| CORE | `spec-kitty@3e09226fb^` `packs/built-in/tactics/locality-of-change.tactic.yaml` (the checklist in its gate form). It was folded into this tactic in `spec-kitty@3e09226fb` (2026-09-28). |
| PROV | Provenance lines are U-1's, in open-packs PR #386. Not duplicated here. |

## Fidelity assessment

| Fidelity | Verdict | Evidence |
| --- | --- | --- |
| **Artefact** | Preserved | The tactic exists. The checklist's original carrier, the `locality-of-change` tactic, was retired with this tactic named as its successor (CORE). |
| **Semantic** | Partly lost | The PPP Enablers, Deterrents and Consequences are absent from C. Only one deterrent survives, as the reversibility step. The checklist's **scope widened**: UP says "Use this checklist before proposing architectural changes"; C says "Apply this gate to small additions too, not only large ones". |
| **Expressive** | Lost for the checklist | UP: "If 5+ boxes cannot be checked, **pause and reassess the problem framing**" (a prompt to reflect). CORE: "Decision checklist — **proceed only if 5+ of 7 apply**". C: "This is the single threshold this tactic owns … **Proceed with the added complexity only if 5+ of these 7 apply** … **Apply this gate to small additions too**". A reflection prompt became a permission gate. |

**How the gate came about.** UP's "Complexity Creep" bullet, "Each small addition seems reasonable
in isolation", describes an anti-pattern. In CORE it became an instruction ("apply this tactic for
small changes too"), and in C it attached to the gate.

## Proposed content (representation-neutral)

### Purpose

Challenge a proposed design or implementation for complexity that no current, observed need
demands. This keeps the refinement of the work proportional to the problem's scope and expected
lifespan. [C, S: PPP Rationale "The level of refinement of a codebase should match the problem scope and expected lifespan."]

### Applicability

These conditions can be evaluated by machine.

- **Activity:** design, implementation and review, whenever an abstraction, generalisation,
  configuration hook or feature beyond the stated requirements is proposed. [C purpose; D as an
  activity binding]
- **Language:** not language-specific. [S: PPP "software development projects"; ∅ for any language
  restriction]

### Suitability: environmental forces

This information supports the actor's judgement. Charter cannot evaluate it unless the environment
declares it.

**Enabling forces (favourable circumstances), [S] PPP Enablers:**
- Clear immediate requirements: "the problem at hand is well-defined and unlikely to change drastically in the short term".
- Cost-sensitive work, where development time is expensive.
- Readability and maintainability are priorities.
- Limited lifespan: the code is "expected to be decommissioned in the short- to midterm".

**Resisting forces (unfavourable circumstances), [S] PPP Deterrents:**
- Long-term projects, where scalability and extensibility are major concerns.
- Future-proofing is needed, because anticipating significant future requirements is crucial.
- High-complexity systems, "where thinking ahead can prevent larger issues down the line".
- Unclear requirements, which are vaguely described or likely to change significantly.
- [S, PPP Criticism & Clarifications] "Teams in safety-critical or highly regulated domains may
  need more upfront investment—adapt the heuristic to match compliance or risk thresholds."
- [C, reversibility step] Changes that calcify quickly (public API, database schema, wire format)
  may justify a small upfront investment.

**What an unfavourable circumstance means here.** It does **not** prohibit the practice. It moves
the threshold for accepting upfront investment. The tactic still applies; its default conclusion
changes. [D, consistent with PPP's "decrease the viability" and the Architect's distinction]

### Benefits [S: PPP Rationale]

- Complexity proportional to the problem.
- Code that is easier to understand and maintain.
- No time spent on optimisations "that never materialize".

### Disadvantages and consequences [S: PPP Consequences]

- A short-term focus may neglect future needs and lead to frequent refactoring.
- "Cleverness and ego" can still over-complicate the work.
- Technical debt from consistent under-design, leaving the codebase fragile when new requirements emerge.
- Team demotivation when better design ideas are repeatedly postponed.

**Mitigations [S: PPP]:** regular reviews, refactoring, flexible design principles, developer
education, and future-proofing guidelines for when to anticipate needs.

### Rationale and trade-offs

- The trade-off is present simplicity against future flexibility. **Reversibility** decides it
  [C]: defer what is easily reversed, and invest early in what calcifies.
- How much analysis to do should match the stakes. Core's retired proposal DIRECTIVE_007 said
  "attributes and trade-offs are enumerated to the degree the decision warrants … over-elaborating
  it wastes capacity on gold-plating the analysis itself." [S: `spec-kitty@623057f97`
  `_proposed/007-trade-off-assessment-protocol.directive.yaml`; see the E3 index for its
  disposition]

### Alternatives and related practices

- `easy-to-change`: verify that the simpler design still supports expected change. [C, graph]
- `RECONCILE_CHANGE_SCOPE_TENSIONS`: scope tensions with locality and the Boy Scout rule. [C, graph]
- `premortem-risk-identification` and `adr-drafting-workflow`, for high-impact or irreversible
  decisions. [C, graph edge `when: Decision has high impact or limited reversibility.`]

### Failure modes (misapplication)

From UP 021, "Anti-Patterns to Avoid", plus C and PPP:

- **Gold plating:** adding features "just in case". [S UP]
- **Premature abstraction:** "Creating lookup tables before patterns stabilize". [S UP]
- **Complexity creep:** "Each small addition seems reasonable in isolation". [S UP, C]
- **Using the practice as a licence to ignore architecture,** or as complacency. [S PPP Criticism:
  "Avoiding gold plating is not a license to ignore architecture … the goal is sequencing
  improvements, not abandoning quality altogether."]

### Normative character

- **Kind:** a tactic. There is no declared force field. [C]
- **Designed adherence, as the author stated it:** the checklist is a *reflection prompt* ("pause
  and reassess the problem framing") for architectural changes. [S UP]
- **Current wording:** reads as a permission gate for every addition, small ones included. [C]
- **Proposal (E3):** restore the upstream register, as in option A below. This is **referred, not
  applied**. The tactic declares no force, but the gate wording works as an obligation in practice,
  and Part 3 §1 forbids silently changing established obligations. → Referral **R-E3-1**.

### Legitimate discretion and authorised exceptions

- [S PPP] "adapt the heuristic to match compliance or risk thresholds".
- [?] Whether small, easily reversible additions may skip the reflection. No source says.
  UP's complexity-creep warning argues against a blanket exemption.

## Scenario check (E1 scenario 1: short-lived and long-lived undertakings)

| | Short-lived (prototype, temporary tool) | Long-lived (platform, public API) |
| --- | --- | --- |
| Applicable? | Yes (activity) | Yes (activity) |
| Suitability | Enablers dominate (limited lifespan) | Deterrents present (long-term, future-proofing, calcifying interfaces) |
| Who decides | Charter can only resolve "applicable". Expected lifespan is a force, not a condition (E1 FR-5 at charter `claude/e1-applicable-environments@e3e562e`). Charter passes it to the actor as judgement support, and the actor judges. | Same. The tactic's own reversibility step guides the actor. |
| Obligation | None from this tactic in either case. | None from this tactic. |

## Option A: expressible in today's schema

This is not applied. It changes `purpose`, the gate step and `failure_modes` only. The other steps
are as in C, and provenance comes from #386.

```yaml
id: avoid-gold-plating
schema_version: '1.0'
name: Avoid Gold Plating
purpose: |
  Challenge a proposed implementation or design for complexity that no current, observed need demands, so the refinement of the work matches the problem's scope and expected lifespan. Keeps effort proportional, reduces accidental complexity, and guards against speculative over-engineering that wastes time and calcifies into technical debt.
  Suits work with clear immediate requirements, cost-sensitive delivery, a priority on readability and maintainability, or a limited expected lifespan. Weighs less, without ceasing to apply, in long-term projects where scalability and extensibility are major concerns, where significant future requirements must be anticipated, in high-complexity systems where thinking ahead prevents larger problems, and where requirements are unclear or volatile; safety-critical and regulated domains may need more upfront investment. Applied consistently, it can also bring frequent refactoring, under-design that leaves code fragile when new requirements arrive, and frustration when design ideas are repeatedly postponed; regular review and refactoring keep those in check.
steps:
# ... steps 1-5 unchanged from the current artefact ...
- title: Reflect on the evidence before accepting added complexity
  description: |
    For an architectural change, or any addition whose stakes warrant it, ask: (1) Can you point to real instances where the current, simpler approach failed? (2) Have you quantified the impact (frequency, cost, risk)? (3) Have you evaluated "do nothing"? (4) Have you explored simpler alternatives, such as documentation or a convention, first? (5) Does the change preserve or enhance core architectural values? (6) Are you prescribing too early instead of letting the pattern emerge? (7) Does it achieve significant value at proportional cost? If most of these cannot be answered yes, pause and reassess the problem framing before adding the complexity. Match the depth of this reflection, and of any record of it, to the stakes and reversibility of the decision; an added complexity that conflicts with an existing ADR proposes to supersede it or is dropped.
failure_modes:
- Gold plating — adding features "just in case" or "for completeness", or solving hypothetical future problems.
- Premature abstraction — building lookup tables, frameworks or automation before the pattern or the manual process has proved itself.
- Complexity creep — each small addition looks reasonable in isolation, but the cumulative effect degrades simplicity.
- Using the tactic as a licence to ignore architecture or to postpone quality indefinitely; the goal is sequencing improvements, not abandoning them.
```

**Option B** keeps the gate wording but restores its upstream scope: "before proposing
architectural changes".

**What option A does to fidelity:**
- Semantic and expressive fidelity are recovered.
- Nothing upstream said is lost.
- The DIRECTIVE_003 recording requirement becomes "proportionate to the stakes", which is a change
  of obligation strength and is **part of R-E3-1**.

Validated against the pinned charter tactic schema; see the E3 index for the check.
