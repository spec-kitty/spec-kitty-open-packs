---
title: 'E3 draft: DIRECTIVE_050 Credential Handling Discipline (directive)'
description: A representative E3 artefact for an obligation that binds whatever an actor prefers (E1 scenario 5). It shows established absence of discretion as distinct from missing knowledge.
doc_status: draft
updated: '2026-12-12'
related:
- research/e3
---
# E3 draft: DIRECTIVE_050 Credential Handling Discipline (directive)

> This is a draft proposal; the released pack is unchanged. Knowledge markers are defined in the
> [E3 index](../README.md#knowledge-markers).

## Source

`spec-kitty-open-packs@4f61fe7` `packs/foundation/directives/050-credential-handling-discipline.directive.yaml`
(`enforcement: required`, no `explicit_allowances`):

> "must never log, echo, or otherwise surface that credential in output, error messages, or artifacts … prevention-first"
>
> "Never write a working credential into a durable artifact (file, commit, log) even temporarily 'to debug and remove later.'"

## Fidelity assessment

**Artefact, semantic and expressive fidelity are all preserved.** No upstream or historical
variant was found. This is the control case: a well-calibrated `required` directive.

## Proposed content (representation-neutral)

Nothing here is a revision; the content is annotated only.

### Applicability (machine-evaluable)

Any action that authenticates to an external system on the human's behalf. [C scope]

### Suitability

**Not a suitability question.** No environmental force makes leaking a credential suitable. [D]
This is the case the Architect's distinction exists for: *environmental forces shape how the
obligation is met, not whether it binds.*

Forces that shape **how** it is met [D, illustrative, not authored]:
- the tool's logging defaults;
- error messages that echo request headers;
- CI that prints environment variables.

E3 does **not** propose adding these as authored forces. They are not established by any source,
and the commission forbids manufacturing forces to fill fields. They are recorded here as **[?]
author did not say**.

### Rationale [C]

Prevention-first, because a surfaced credential cannot be un-surfaced. Redaction after the fact is
too late.

### Normative character

`required`. The obligation is binding.

### Discretion and exceptions: **[∅] established absence**

- The directive carries no `explicit_allowances`, and its integrity rule *forecloses* the obvious
  exception ("even temporarily 'to debug and remove later'").
- That is an **author-stated absence of discretion**, which is different from "no one thought about
  exceptions". A representation should be able to tell the two apart. The second case is, for
  example, DIRECTIVE_001, which also has no allowances but has no rule that forecloses one. [?]

## Scenario check (E1 scenario 5: an obligation that binds despite an actor's preference)

| Situation | Outcome |
| --- | --- |
| An actor prefers to print a token while debugging a 401. | The preference is **not authorised** against this obligation. The directive's own rule names this exact case. |
| An organisation's charter lowers the level, as ADR 2026-11-18-1 allows. | That is the organisation's authority, not the actor's. E3 records no opinion on whether it should. |
| The deterministic answer Charter can give | "Applies; `required`; no allowances; the debug case is explicitly excluded." |
| Judgement still left to the actor | How to diagnose without the token, for example "Authentication/transport errors are surfaced with enough non-sensitive detail to diagnose the failure". [C validation] |

## Alignment with the Architect's ruling D1 (2026-12-12)

Source: Wayfinder `dispatch/2026-12-12-architect-rulings-applicable-environment-semantics.md`.

| D1 category | DIRECTIVE_050 example |
| --- | --- |
| Applicable obligation | An action authenticates to an external system: the directive binds. |
| Inapplicable obligation | A purely local refactor with no external authentication. The directive does not pertain. That is **not an exemption**: the directive stays adopted, and it pertains again the moment a credential is used. |
| Applicability undetermined | A task description that does not say whether external calls are made. Charter reports the directive as potentially applicable with its condition open (D3). It neither drops it nor treats it as binding. The actor resolves the question, or refers it. |
| Authorised exception | **None.** The author forecloses the debug case explicitly (considered-absent allowance, quoted above). |
| Unauthorised circumvention | Printing the token "to debug and remove later", or misstating the environment (claiming no external call) to make the directive not pertain. Stating the environment *accurately* is not circumvention (D1). |
