---
title: 'E3 draft: safe-to-fail-experiment (tactic)'
description: A representative revised artefact for strand E3. It recovers the Pragmatic Penguin Patterns forces, consequences and the safety-critical clarification for the safe-to-fail experiment tactic.
doc_status: draft
updated: '2026-12-12'
related:
- research/e3
---
# E3 draft: `safe-to-fail-experiment` (tactic)

> This is a draft proposal; the released pack is unchanged. The knowledge markers
> [S] [C] [D] [?] [∅] are defined in the [E3 index](../README.md#knowledge-markers).

## Sources

| Ref | Source |
| --- | --- |
| C | `spec-kitty-open-packs@4f61fe7` `packs/foundation/tactics/analysis/safe-to-fail-experiment.tactic.yaml` (fields: `purpose`, `steps`) |
| PPP | `penguin-pragmatic-patterns@fbffe04` `content/practices/safe_to_fail.md`. Its problem statement: "You have troubles learning new skills or techniques, as you are afraid it will be more trouble than it's worth." |
| LED | `spec-kitty@623057f97` `…/penguin-pragmatic-patterns/candidates/safe-to-fail-experiment.import.yaml`, adaptation note: "Safety-critical and regulatory domains require simulation/sandbox adaptations — note in tactic guards." |
| PROV | Open-packs PR #386 (U-1) |

## Fidelity assessment

| Fidelity | Verdict | Evidence |
| --- | --- | --- |
| **Artefact** | Preserved | The tactic exists. |
| **Semantic** | Method preserved, forces lost | The solution steps are well kept and sometimes improved: the hypothesis examples in C are better than PPP's. All 5 Enablers, all 4 Deterrents, the 5 Consequences and the safety-critical clarification are absent, against LED's explicit intent. Matches for "safety-critical", "regulat" and "sandbox" in C: 0. |
| **Expressive** | Shifted domain emphasis | PPP frames the practice around **personal and team learning**; C frames it around technical decisions ("the framework reduces boilerplate"). This is a legitimate extension, not a distortion, but the learning-environment forces matter more under the PPP framing. [D] |

## Proposed content (representation-neutral)

### Applicability (machine-evaluable)

- **Activity:** exploration, learning, spikes, and choosing between unproven technical options. [C, S]
- **Language:** not language-specific. [∅]

### Suitability: environmental forces

**Enabling forces [S: PPP Enablers]:**
- Learning goals are clear and motivating.
- The environment values gaining and sharing knowledge.
- A safe environment, "where failure is not punished".
- Results can be applied to the work.
- Goals can be broken into small, achievable steps.

**Resisting forces [S: PPP Deterrents]:**
- Lack of interest in learning.
- The environment devalues learning or will not invest in it.
- An expert is present in the subject. PPP's footnote: the organisation is "tempted to ask them to pick up the work", so the learner learns to ask rather than to do.
- The environment "prioritizes optics over results, punishing failure".

**Domain constraint [S: PPP Criticism & Clarifications, LED]:** "Some domains (safety-critical,
regulatory) cannot absorb repeated failures—adapt the pattern with simulations or sandboxes."
- This is **not a prohibition**. It changes the **form** of the experiment: simulation or a
  sandbox instead of the real system.
- C's step "must not touch production data or critical paths" partly anticipates it. [C]

### Benefits [S: PPP Rationale]

"reframes failure as signal instead of shame". Failure surfaces assumptions earlier, collects
evidence faster and normalises sharing.

### Disadvantages and consequences [S: PPP Consequences]

- No immediate results.
- Increased resource consumption.
- Spreading too thin across several experiments.
- Possible misalignment with organisational goals.
- The psychological toll of repeated failures.

**Mitigations [S]:** set clear expectations, plan resources, keep a few key experiments, align
with goals, balance experiments with proven approaches, support resilience.

### Rationale and trade-offs

The trade-off is learning speed against delivery predictability and resource use. [D, from PPP
consequences]

### Alternatives

- Seek out or consult an expert. PPP notes this is sometimes right, "but it is not what you set out
  to do". [S]
- Adopt a proven approach without experimenting. [S, "Balance Experimentation with Proven Approaches"]

### Failure modes [S: PPP Criticism]

- "Safe-to-fail does not mean low accountability". Guardrails, budgets and review points come first.
  [S; also C, step 3]
- Experiment notes not archived, so future teams repeat the experiment blindly. [S; also C, step 5]

### Normative character

- **Kind:** a tactic, advisory by nature. There is no force field. [C]
- **Proposal:** add forces, consequences and the domain clarification. **No change of obligation.**

### Discretion and exceptions

The form of the experiment is adapted to the domain (simulation or sandbox). [S]

## Scenario check (E1 scenario 2: safety-critical or regulated work)

| Question | Answer |
| --- | --- |
| Applicable? | Yes, if the activity is exploration. |
| Suitable as-is? | No. A resisting force is present (failure is not absorbable). The practice stays usable in adapted form (simulation or sandbox). |
| Can Charter decide? | Only if the environment declares "safety-critical" or "regulated", and the artefact states the adaptation as a condition. Otherwise the actor decides. |
| Is it prohibited? | No. Unfavourable circumstances are not a prohibition. A **separate** organisational obligation, for example "no experiments on certified systems", would be a different artefact with its own force (scenario 5). |

## Option A: expressible in today's schema

Not applied. It appends one paragraph to `purpose` and adds `failure_modes` (a field the tactic
schema allows; 101 of 148 tactics use it). Provenance is in #386.

```yaml
purpose: |
  <current purpose unchanged>
  Works best where learning goals are clear and can be broken into small steps, the environment values sharing knowledge, failure is not punished, and results can be applied to the work. It struggles where the environment devalues learning or rewards optics over results, or where an expert's presence pulls the work away from the learner. Safety-critical and regulated domains cannot absorb repeated failures: run the experiment in a simulation or sandbox instead. Costs to expect: no immediate results, extra time and resources, focus spread too thin across too many experiments, and the morale cost of repeated failure.
failure_modes:
- Treating "safe to fail" as "no accountability" — run without a budget, guardrails or review points.
- Running experiments on production data or critical paths, or, in safety-critical and regulated work, outside a simulation or sandbox.
- Not archiving negative results, so the next team repeats the experiment blindly.
- Running so many experiments at once that none is analysed properly.
```
