---
title: 'E3 draft: quadruple-a-test-format (styleguide)'
description: A representative E3 artefact that shows a semantic divergence under a preserved name. Open-Packs' Quad-A (Arrange, Assumption checks, Act, Assert) differs from the Architect's published Quad-A (Arrange, Act, Assert, After).
doc_status: draft
updated: '2026-12-12'
related:
- research/e3
---
# E3 draft: `quadruple-a-test-format` (styleguide)

> This is a draft proposal; the released pack is unchanged. Knowledge markers are defined in the
> [E3 index](../README.md#knowledge-markers).

## Sources

| Ref | Source |
| --- | --- |
| C | `spec-kitty-open-packs@4f61fe7` `packs/testing/styleguides/quadruple-a-test-format.styleguide.yaml`: "A test has four phases: Arrange, Assumption checks, Act, Assert." |
| PPP | `penguin-pragmatic-patterns@fbffe04` `content/practices/quad_A_test_structure.md` (front matter `draft = true`): "Adopt a four-step Arrange–Act–Assert–After structure so every automated test spells out its setup, behaviour, verification, and clean-up." Step 4: "**After** — clean up anything the test dirtied". |
| UP | `quickstart_agent-augmented-development@141d273` `doctrine/directives/017_test_driven_development.md`: "Structure every test with Arrange–Act–Assert–After." |
| CORE | `spec-kitty@28b723b0c` (2026-07-29) introduced the styleguide as "styleguide:quadruple-a-test-format (Arrange/Assumption-check/Act/Assert)". The commit message says the family was the "Operator interview outcome". |

## Fidelity assessment

| Fidelity | Verdict | Evidence |
| --- | --- | --- |
| **Artefact** | Name preserved | "Quadruple-A" is used by PPP, UP and C. |
| **Semantic** | **Diverged** | The fourth A means *After* (teardown) in PPP and UP, and *Assumption checks* (a precondition assertion) in C. C has no After or teardown phase. PPP names forgetting After as a consequence: "**Teardown drift:** Forgetting the After step can still leak state, creating a false sense of safety." |
| **Expressive** | Rich, in a different frame | C is well written and has good examples, including the "assumption check preceding Arrange" pattern. |

**Disposition: uncertain.** CORE records an operator interview for this family, so the choice of
Assumption checks may be deliberate. No record says whether dropping *After* was deliberate. PPP's
page is itself marked draft.

## Proposal

**Do not change this styleguide on E3's authority.** It is a semantic choice of the author, the
Architect. → Referral **R-E3-2**. The options:

1. **Keep C, and say that it differs.** Add one sentence naming the published Arrange–Act–Assert–After
   form and why C chose Assumption checks. Restore teardown as a pattern ("clean up what the test
   dirtied").
2. **Align with PPP and UP.** Make the fourth A *After*, and keep assumption checks as a recommended
   pattern inside Arrange.
3. **A five-part form** (Arrange, Assumption check, Act, Assert, After). This breaks the name.

**E3 recommendation:** option 1. It changes the least and recovers the lost teardown guidance. It
also keeps "missing knowledge" (the rationale for the change, which is unknown) separate from
"established absence" (none is claimed).

## Recovered material, independent of the option chosen

**Suitability [S: PPP]:**
- Enablers:
  - a growing automated suite where test readability matters;
  - a team that embraces code review and lightweight conventions;
  - tooling that makes fixtures and builders cheap.
- Deterrents:
  - legacy tests built on complex shared state;
  - runtimes that heavily penalise repeated setup or teardown, which encourages bundled tests;
  - a team with no appetite for refactoring test code.

**Consequences [S: PPP]:**
- teardown drift (above);
- the tension in the deterrents: per-test setup and teardown cost against isolation. [D]

**Normative character:** a styleguide, with no force field. [C] Nothing proposed changes an obligation.
