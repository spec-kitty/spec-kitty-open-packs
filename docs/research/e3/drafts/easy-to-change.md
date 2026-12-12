---
title: 'E3 draft: easy-to-change (tactic)'
description: A representative E3 artefact for a practice whose suitability Charter cannot determine from the information it holds (E1 scenario 6). It recovers the Pragmatic Penguin Patterns forces and consequences.
doc_status: draft
updated: '2026-12-12'
related:
- research/e3
---
# E3 draft: `easy-to-change` (tactic)

> This is a draft proposal; the released pack is unchanged. Provenance is in PR #386 (U-1).
> Knowledge markers are defined in the [E3 index](../README.md#knowledge-markers).

## Sources

| Ref | Source |
| --- | --- |
| C | `spec-kitty-open-packs@4f61fe7` `packs/foundation/tactics/easy-to-change.tactic.yaml` (fields: `purpose`, `steps`) |
| PPP | `penguin-pragmatic-patterns@fbffe04` `content/practices/easy_to_change.md` |

## Fidelity assessment

| Fidelity | Verdict | Evidence |
| --- | --- | --- |
| **Artefact** | Preserved | — |
| **Semantic** | Method preserved (good examples); forces, consequences and clarifications lost | C carries none of PPP's Enablers or Deterrents (matches for legacy, monolith, regulat or budget: 0). The step "Assess abstraction debt" keeps one clarification ("Over-engineering in the name of flexibility is as harmful as hardcoding"). |
| **Expressive** | Faithful | — |

## Proposed content (representation-neutral)

### Applicability (machine-evaluable)

- **Activity:** design review, of proposed or existing designs. [C]
- **Language:** any. [∅]

### Suitability: environmental forces [S: PPP]

**Enabling:**
- "A culture that budgets for refactoring and treats it as feature work";
- modular deployment or service boundaries;
- strong automated test suites;
- product partners who articulate how business rules vary and evolve.

**Resisting:**
- "Legacy monoliths with deep coupling between UI, logic, and persistence";
- "Teams measured purely on feature output rather than sustainable pace";
- "High regulatory friction that slows schema or API changes";
- painful dependency tooling.

### Benefits and consequences [S: PPP Consequences]

- Benefits:
  - more predictable maintenance as change sets shrink;
  - faster time to first value by extending seams;
  - clarity that helps onboarding.
- Costs:
  - "investment in clean contracts can slow teams that only need throwaway prototypes";
  - inconsistent discipline across teams can reintroduce coupling.

**Mitigations [S]:** architecture syncs, a refactoring budget, fitness functions or architecture
tests, and pairing during refactoring.

### Failure modes and clarifications [S: PPP Criticism & Clarifications]

- Over-engineering in the name of flexibility: "validate that potential variability is real". [S; also C]
- "Change-friendliness depends on operational excellence": without observability and deployment
  discipline, modular code still causes outages.

### Alternatives [S]

"Some legacy systems cannot be made nimble overnight. Use strangler or façade patterns" to carve out
change-friendly fronts incrementally. → Relates to the refactoring pack's strangler-style tactics. [?]
The exact open-packs counterpart was not checked.

### Normative character

A tactic, with no force field. **No change of obligation is proposed.**

## Scenario check (E1 scenario 6: suitability Charter cannot determine)

| Question | Answer |
| --- | --- |
| Applicable? | **Yes, deterministically:** a design-review activity. |
| Suitable? | **Not determinable by Charter.** The decisive forces are organisational and cultural: whether refactoring is budgeted, how teams are measured, how much regulatory friction there is, whether a legacy monolith is involved. An environment declaration could carry some of these, such as "legacy monolith" or "regulated". "How teams are measured" is unlikely ever to be declared. |
| Charter's honest answer | "Applicable. Suitability depends on these named forces, which Charter cannot evaluate." The forces themselves are supplied as decision support. |
| Who decides | The actor or team, within its delegated authority. |

This is the case for keeping **"suitability not determinable"** as a first-class answer, distinct
from both "suitable" and "unknown because the author said nothing" (see `directive-050`, where the
author *did* speak).
