---
title: 'E3 draft: assert-on-mock-interactions (anti-pattern)'
description: A representative E3 artefact for anti-patterns. It adds the remedy, alternatives and the authorised exception from DIRECTIVE_054, and recalibrates a severity that contradicts that directive.
doc_status: draft
updated: '2026-12-12'
related:
- research/e3
---
# E3 draft: `assert-on-mock-interactions` (anti-pattern)

> This is a draft proposal; the released pack is unchanged. The artefact is not among U-1's
> remedy PRs #372, #375, #376 or #380–#385. Knowledge markers are defined in the
> [E3 index](../README.md#knowledge-markers).

## Sources

| Ref | Source |
| --- | --- |
| C | `spec-kitty-open-packs@4f61fe7` `packs/foundation/anti_patterns/assert-on-mock-interactions.anti-pattern.yaml`. Fields: `description` ("… Test outcomes, not mechanisms."), `severity: breaking`, `bad_example: 'verify(repository, times(2)).save(any());'`, `good_example: assertThat(repository.findAll()).hasSize(2);` |
| D054 | `packs/foundation/directives/054-mock-only-at-the-responsibility-boundary.directive.yaml` (`required`). Its allow-list includes "a database" and "the network to external APIs". It also says: "A spy on an allow-listed seam may assert what crossed the boundary, for example the set of paths handed to a git write, because that is an outcome at the boundary." |
| D056 | "Do not assert incidental implementation names, private structure or interaction sequences **unless they represent an intentional guarantee**." |
| Related | Sibling anti-pattern `mock-owned-logic-to-pin-a-call-contract` (remedy in PR #376); procedure `unfake-an-over-mocked-test`; tactic `function-over-form-testing` (per the content review §3.3). |

## Fidelity assessment

| Fidelity | Verdict | Evidence |
| --- | --- | --- |
| **Artefact** | Preserved | — |
| **Semantic** | **Over-broad, and contradicts D054 and D056** | It condemns every interaction assertion. D054 explicitly authorises asserting what crossed an allow-listed boundary, and D056 allows interaction assertions that are an intentional guarantee. The bad example is a call on a *repository*, which D054 classes as a database seam where substitution is allowed. Whether `times(2)` is wrong depends on whether "saved twice" is the guarantee. |
| **Expressive** | The remedy is in place | The good example exists. The *alternatives* and the *exception* are missing. |

## Proposed content (representation-neutral)

### What it is [C]

The test verifies call counts, order or arguments on doubles of **owned** logic. That tests how a
result was produced, not what was produced.

### Applicability (machine-evaluable)

- **Artefact kind:** automated tests that use doubles. [C, D054 scope]
- **Language:** any. [∅] The example happens to be Java/Mockito.

### When it is *not* this anti-pattern: authorised exception [S: D054, D056]

Asserting what crossed an **allow-listed boundary** is an outcome at the boundary, not a mechanism.
Examples:
- the message sent to an external API;
- the paths handed to a git write;
- the event published.

So is an interaction that *is* the intentional guarantee, such as "charge the card exactly once"
on a payment gateway double.

### Remedy

- Assert the observable outcome: returned value, persisted state, emitted event. [C good_example]
- When no outcome is observable without the double, the boundary is drawn wrong. Widen the slice,
  or extract a pure seam (D054: "Do not add the double"). [S D054]

### Alternatives

| Situation | Alternative |
| --- | --- |
| A real collaborator is cheap | Use the real thing: an in-memory database or a temp-dir git. D054: "Running a real collaborator from the list … is always allowed". [S] |
| A boundary call must be checked | Use a fake with state and assert on its state, not on the calls. [D, consistent with D054] |

### Consequences of the anti-pattern [C description]

- Breaks on refactoring when behaviour is unchanged (false friction).
- Stays green when the outcome is wrong (false confidence).

### Normative character

- **Severity:** `breaking`, unconditionally. [C] The scale (breaking, severe, smell) is not defined
  in the packs. [?]
- **Proposal:** keep the severity for interactions on **owned** logic, and state the boundary
  exception. Change the bad example to an owned collaborator, for example
  `verify(priceCalculator).applyDiscount(any())`.

  This narrows what is condemned to what D054 already condemns, so it aligns with a `required`
  directive rather than changing any obligation. → Note to U-1 to avoid overlap. **Not a referral**,
  unless the dispatcher judges otherwise.

## Option A: expressible in today's schema (not applied)

```yaml
schema_version: '1.0'
id: assert-on-mock-interactions
title: Assert on mock interactions
description: >-
  Verifying call counts, order or arguments of doubles of logic the system under test owns tests how a result was produced, not what was produced; the test breaks on refactoring even when observable behavior is unchanged, and stays green when the outcome is wrong. Test outcomes, not mechanisms — assert the returned value, persisted state or emitted event; where no outcome is observable without the double, widen the slice or extract a pure seam instead (DIRECTIVE_054). Not this anti-pattern: asserting what crossed an allow-listed boundary (the request sent to an external API, the paths handed to a git write), or an interaction that is itself the intended guarantee, such as charging a payment gateway exactly once.
severity: breaking
bad_example: 'verify(priceCalculator).applyDiscount(any());  // pins a call on owned logic, not the price the customer pays'
good_example: 'assertThat(order.total()).isEqualTo(Money.of(90)); // observable outcome'
```
