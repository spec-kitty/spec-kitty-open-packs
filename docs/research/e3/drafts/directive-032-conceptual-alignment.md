---
title: 'E3 draft: DIRECTIVE_032 Conceptual Alignment (directive)'
description: A representative E3 artefact about normative character and legitimate discretion. It shows how the upstream MUST / MAY / Should-NOT calibration could inform DIRECTIVE_032, as material for the Architect's decision.
doc_status: draft
updated: '2026-12-12'
related:
- research/e3
---
# E3 draft: DIRECTIVE_032 Conceptual Alignment (directive)

> This is a draft proposal; the released pack is unchanged. **This draft touches an obligation.**
> U-1 has already referred it to the Architect as R1. E3 adds evidence and a worded option and
> decides nothing. Knowledge markers are defined in the [E3 index](../README.md#knowledge-markers).

## Sources

| Ref | Source |
| --- | --- |
| C | `spec-kitty-open-packs@4f61fe7` `packs/foundation/directives/032-conceptual-alignment.directive.yaml` (`enforcement: required`, no `explicit_allowances`). PR #374 (U-1) adds quickstart provenance to `intent`. |
| UP-038 | `quickstart_agent-augmented-development@141d273` `doctrine/directives/038_ensure_conceptual_alignment.md`: "**Never assume understanding.** … Wait for confirmation of correct understanding … Don't proceed with assumptions." Also "All Agents (Mandatory Before Task Execution)". |
| UP-023 | Same repository: `doctrine/directives/023_clarification_before_execution.md`. Never imported. It has three tiers: "MUST Request Clarification When", "MAY Request Clarification When … (judgment call)", and "Should NOT Request Clarification When". It also has a fallback, "Proposed Assumptions (if you must proceed)". |
| LED | `spec-kitty@623057f97` `…/directive-038-conceptual-alignment.import.yaml`: "Retain the core principle: never assume understanding." |
| D056 | `packs/foundation/directives/056-purpose-before-proxy.directive.yaml`: "Escalate consequential ambiguity rather than inventing additional obligations." |

## Fidelity assessment

| Fidelity | Verdict |
| --- | --- |
| **Artefact** | Preserved. |
| **Semantic** | **Faithful to UP-038**, including its absolute force. The disproportion is upstream's, not a loss in transfer. |
| **Expressive** | Template streamlined (LED: "Streamline the confirmation template into a concise procedure"). Faithful. |

**What is missing is a calibration the author wrote but that never travelled.** UP-023 gives
graded thresholds for exactly this behaviour, including when **not** to ask:

> "Should NOT Request Clarification When: … Minor stylistic preferences are unspecified (follow project conventions) · Implementation details are left to agent's judgment · Edge cases are rare and well-handled by defensive programming · Prompt is complete and unambiguous"

## Proposed content (representation-neutral)

### Applicability (machine-evaluable)

- **Activity:** receiving a task before execution. [C]
- **Content trigger:** domain-specific, ambiguous or overloaded terms. [C, S UP-038 lists the term types]

### Suitability: environmental forces [S UP-038 / UP-023, D where marked]

- **Enabling: confirmation pays off** in cross-team integration, a first contact with a new
  domain, high-stakes production changes, and terms with several valid meanings. [C scope "Critical for …"]
- **Resisting: confirmation costs more than it saves** when the prompt is complete and unambiguous,
  when terms carry the project's established glossary meaning, when the requester is not
  available synchronously (an autonomous run) [D], and when the detail is left to the agent's
  judgement. [S UP-023]

### Benefits and costs

- **Benefit:** "Misaligned understanding discovered after implementation is far more costly than a
  brief clarification exchange." [C]
- **Cost:** blocking on confirmation stalls autonomous or asynchronous work. [D] UP-023's
  "Proposed Assumptions (if you must proceed)" exists for exactly this case. [S]

### Normative character: the referral (R1, U-1; E3 adds R-E3-3)

| | Text |
| --- | --- |
| **Current** | `required`. "An agent may not proceed to implementation while unresolved ambiguities exist"; "wait for explicit confirmation". It applies to every task containing domain terms. [C] |
| **Option A**, worded by E3, **not applied** | Keep `required`. Add `explicit_allowances` from UP-023, so the obligation binds where ambiguity is consequential. **This narrows an obligation, so it is the Architect's decision.** |

```yaml
explicit_allowances:
- The agent proceeds without a confirmation exchange when the task's key terms carry their established meaning in the project's glossary or the task is complete and unambiguous; it still states its interpretation of the most domain-specific term.
- Where details are left to the agent's judgement, or the unresolved term is a minor stylistic preference covered by project conventions, the agent decides and records the reading it used.
- When the requester cannot answer before the work must proceed, the agent states the ambiguity, its proposed assumption and its consequence, proceeds on that assumption, and surfaces it for confirmation at the first opportunity; a consequential ambiguity (one that changes scope, data, or an external contract) still waits.
```

**Option B:** add the same text to `scope` as guidance, without allowances. This is a weaker
change, but it leaves the "may not proceed" rule unqualified.

**Option C:** keep the directive as is. The tension with D056's "consequential ambiguity" stays
unresolved.

**E3 recommendation:** option A. It is the author's own calibration (UP-023), and it is consistent
with D056.

### Discretion

Under option A, the agent's judgement is exercised and recorded, not assumed silently. That
preserves UP-038's "never assume understanding" in the form "never assume *silently*". [D]
