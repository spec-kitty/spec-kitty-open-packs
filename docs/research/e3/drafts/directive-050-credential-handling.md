---
title: 'E3 draft: DIRECTIVE_050 Credential Handling Discipline (directive)'
description: A representative E3 artefact for an obligation that binds whatever an actor prefers (E1 scenario 5). It shows "none declared" allowances (ruling D10) as distinct from unspecified ones.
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

### Discretion and exceptions: **none declared** (revised for ruling D10)

The Architect ruled on this on 2026-12-12 (D10). There are three states: allowances unspecified,
explicitly none declared, and specified. "None declared" does **not** establish that no governing
authority can grant an exception, because authorship and governance authority are distinct. It is
also **not** an attestation that the author considered every case.

For DIRECTIVE_050:
- **Proposed representation:** `explicit_allowances: {none_declared: {note: …}}`. The note quotes
  the author's own integrity rule, which excludes one specific practice: "Never write a working
  credential into a durable artifact (file, commit, log) even temporarily 'to debug and remove
  later.'"
- **Why the quote is a note, not a claim:** it records what the author *wrote*, not a guarantee
  that no exception exists.
- **Who can still grant an exception:** a governing authority, for example an organisation's
  charter. Whether one should is outside E3's scope.
- **Contrast with DIRECTIVE_001:** it has no allowances and no such rule. Its allowances are
  **unspecified**: not recorded. It is not claimed that the author considered the question.

*Superseded wording:* an earlier version of this draft called 050's state "[∅] established
absence" or "author-foreclosed discretion". That framing went further than D10 permits and is withdrawn.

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
| Applicability undetermined | Would arise if 050 carried a condition and the task did not say whether external calls are made: Charter would report it as potentially applicable with its condition open (D3). **Avoided by keeping 050 unconditional** (see below). |
| Authorised exception | **None declared by the author** (D10). The author's rule names the debug case. A governing authority's power to authorise an exception is not settled by authorship. |
| Unauthorised circumvention | Printing the token "to debug and remove later", or misstating the environment (claiming no external call) to make the directive not pertain. Stating the environment *accurately* is not circumvention (D1). |

## Content decision: no machine-evaluable applicability condition (E3, 2026-12-12)

E1 raised this point (charter `claude/e1-applicable-environments@1d5f375`). A condition such as
"external authentication involved" would make every read that does not state that facet answer
**"undetermined: binding if applicable"** (D3). Most reads will not state it, so the condition would
add noise rather than information.

**Decision: DIRECTIVE_050 stays unconditional.** The obligation scopes itself. "Never surface a
credential" is trivially met when no credential is in use, so it is always safe to present it as
applicable. The `scope` prose keeps saying when it bites.

**Rule of thumb for other directives:** put a machine-evaluable condition on an obligation only
when (a) the condition is likely to be stated by the reader (activity, language), and (b) presenting
the obligation where it does not pertain would mislead or burden the actor.
