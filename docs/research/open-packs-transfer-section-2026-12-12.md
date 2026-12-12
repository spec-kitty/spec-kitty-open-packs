---
title: Open-Packs integrity — transfer section (2026-12-12)
description: "Self-contained transfer section for the consolidated research report (Part 3 §4.E and §5): Open-Packs intellectual and structural integrity with before/after evidence, and existing findings on contextual applicability, written for a reader without access to the originating sessions."
doc_status: draft
updated: '2026-12-12'
related:
- research
- research/open-packs-content-review-2026-12
---
# Open-Packs integrity — transfer section (2026-12-12)

> **Purpose.** This section is written for transfer to Kira (K4::Navigator), who cannot read this
> branch, the dispatcher session or the runner conversations. The substance is included here
> rather than pointed to. It answers Part 3 §4.E and §5 of the Architect's instruction of
> 2026-12-12 (batch 2), and draws on Part 1.
>
> **Status.** These are research observations and interpretations. They are not decisions, and
> they are not current architectural direction. The **Recommendation** lines are the specialist's
> recommendations only.
>
> **Terminology.** The section uses the Architect's distinctions:
> - environmental forces (enabling and resisting);
> - applicability ≠ suitability;
> - suitability ≠ obligation;
> - unfavourable circumstances ≠ prohibition;
> - recommendations confer no authority.
>
> Existing technical identifiers (`enforcement`, `required`, `lenient-adherence`, `when`,
> `scope`) are quoted as they are and are not renamed.

## 0. Provenance and limits

### 0.1 Sources

| Ref | Source | Baseline | Used for |
| --- | --- | --- | --- |
| **UP** | `sddevelopment-be/quickstart_agent-augmented-development`, `doctrine/` (the Architect's original agent doctrine) | `141d273` (2026-02-14) | Upstream originals |
| **LED** | `spec-kitty/spec-kitty`, `src/doctrine/_reference/` import ledgers | `623057f97` (2026-03-30) | Recorded adaptation intent per import |
| **S0** | `spec-kitty/spec-kitty`, `src/doctrine` (first schema-based doctrine) | `623057f97` (2026-03-30) | First shipped versions |
| **S1** | `spec-kitty/spec-kitty`, `src/doctrine` (before the move to `packs/built-in`) | `cb5ebd98d` (2026-08-01) | Snapshot |
| **S2** | `spec-kitty/spec-kitty`, `packs/built-in` (before sourcing from open-packs) | `35c092e28` (2026-10-19) | Snapshot |
| **NOW** | `spec-kitty/spec-kitty-open-packs`, `packs/` | `f3349a7` (2026-12-10) | Current content |
| **H** | `spec-kitty/spec-kitty-open-packs` full history (827 commits from 2026-07-12) | to `f3349a7` | Deletions, renames, restructurings |
| **WF** | `spec-kitty/wayfinder` `docs/plans/charter-composition/terms-and-boundaries.md` | `5722e8f` | Candidate "kinds of statement" |

The full specialist record is `docs/research/open-packs-content-review-2026-12.md` on
`spec-kitty-open-packs` branch `claude/open-packs-content-review`, commits `901c5c3`, `39827ef`
and `213ce9d`. Everything Kira needs from it is reproduced below.

### 0.2 Evidence markers and independence

- **✔** marks a quotation the specialist session re-read in the file at the stated commit.
- **(S)** marks a finding from one of three delegated reviewers. They were subagents of the same
  model, briefed by the specialist, so they shared its training and briefing but not its working
  context. Their findings were spot-checked, not each re-verified.
- No finding was reproduced by running Spec Kitty or Charter. All findings come from inspecting
  source and history.

### 0.3 Not reachable

- **The Pragmatic Penguin Patterns library (PPP).** This was unreachable in the first pass. It has
  since been reached: the environment now allows `patterns.sddevelopment.be`, and the source
  repository `sddevelopment-be/penguin-pragmatic-patterns@fbffe04` (2026-02-08) was read. See §CA.3.
- **example-zombies.** Not reached.
- **Discussions held outside git.**
- **Core's upgrade migration** that retires ids in consumer projects. It is named in core
  `3e09226fb` but was not read.
- **Upstream file paths** in LED point to a local disk (`/home/stijnd/…`), not to a repository.

### 0.4 Method

1. Diff the inventory by id across S1, S2 and NOW.
2. Trace every id that disappeared to its removal commit.
3. For a representative set of about 15 artefacts, compare meaning rather than text across UP,
   LED, S0/S1 and NOW.

This was not a census.

## E.1 Lenient adherence and requester-controlled strictness

**Before (UP `doctrine/directives/020_lenient_adherence.md` ✔).** The directive defined a dial
of five levels:

> "Define five leniency levels so agents and humans can calibrate how strictly they must follow templates, checklists, or procedures when responding to a task. Leniency governs structural adherence, not overall integrity—Operational and Strategic rules always apply."

| Level | Label | Expectation (excerpt) |
| --- | --- | --- |
| 0 | Freeform | "Treat templates as inspiration only." |
| 2 | Balanced Fidelity | "Small deviations must be justified in-line." |
| 4 | Ultra Rigid | "Copy the template verbatim … Any divergence requires explicit approval." |

Its usage rules:
- "**Requester Duty:** State the leniency level (0–4) when assigning template-sensitive work. Defaults to 2 if unspecified."
- "**Conflicts:** When leniency contradicts safety/ethical rules, safety wins."

**After (S0 `623057f97` onward; NOW).** `lenient-adherence` is one value of a fixed three-value
`enforcement` enum that the **author** sets on each directive. The current glossary
(`docs/glossary/index.md` ✔) defines it:

> "ranked `required` > `lenient-adherence` > `advisory`: under `required`, a deviation outside the directive's own `explicit_allowances` is a defect; a `lenient-adherence` directive must also list at least one such allowance".

ADR `2026-11-18-1` makes the field a "pack-supplied default" that the adopting charter can
override.

**Interpretation: semantic distortion.** The name survived and the meaning changed in four ways:

| Aspect | UP 020 | NOW |
| --- | --- | --- |
| Who chooses | The requester | The author |
| Granularity | Per task | Per directive |
| Scale | Five levels | One of three enum values |
| Domain | Structural or template fidelity only | Force of an integrity rule |

Two things the original had are now absent:
- **A requester-side preference carrier.** It was close to what Part 1 calls an "authorised
  contextual preference", and to the Preference kind for which WF records "None. Presets carry no
  settings".
- **The qualification "structural adherence, not overall integrity".**

No decision record for the repurposing was found. Whether it was deliberate is **uncertain**.

**Related, and also lost at that transition.** UP graded force in prose and headers, not with a
field:

- UP `023_clarification_before_execution.md` ✔ uses three tiers: "MUST Request Clarification
  When", "MAY Request Clarification When … (judgment call)" and "Should NOT Request
  Clarification When: … Implementation details are left to agent's judgment". It also offers a
  fallback: "Proposed Assumptions (if you must proceed)".
- UP `036_boy_scout_rule.md` ✔: "**Priority:** HIGH - Mandatory pre-task check".
- UP `017_test_driven_development.md` ✔ opens with "<!-- The following information is to be
  interpreted literally -->".

## E.2 Introduction and use of `required`

`required` was dominant from the moment the field was introduced, and it has not grown since.
Directive counts by `enforcement` value:

| Snapshot | Required | Lenient | Advisory |
| --- | --- | --- | --- |
| S0 `623057f97` (2026-03-30, the first schema with the field) | **17 of 19 (89%)** | 1 | 1 |
| S1 `cb5ebd98d` (2026-08-01) | 22 of 29 (76%) | 6 | 1 |
| S2 `35c092e28` (2026-10-19) | 28 of 38 (74%) | 7 | 3 |
| NOW `f3349a7`, all packs | 50 of 63 (79%) | — | — |
| NOW, built-in members only | 32 of 41 (78%) | — | — |

At NOW, 28 of the 29 `required` foundation directives carry no `explicit_allowances`. *Corrected 2026-12-12: earlier counts said 47 of 63 and 24 of 25; the recount over `packs/**/*.directive.yaml` gives the figures here.*

Before S0, the first doctrine schema (core `e4adfd7c8`, 2026-02-22) had the enum `required | advisory`. `lenient-adherence` was added at S0, together with the rule that a lenient directive must list `explicit_allowances`. No design record for that addition was found.

**Counterexample to the "inflation" hypothesis.** The share dipped after S0 and then rose slightly (89%, 76%, 74%, then 78–79%); it was high from the start. Several later changes deliberately softened force:

- **Boy Scout.**
  - UP 036: "Priority: HIGH - Mandatory".
  - NOW `foundation/directives/025-boy-scout-rule.directive.yaml` ✔: `enforcement: lenient-adherence`, with three allowances, for example "Deferring an adjacent fix is allowed when it is genuinely large, risky, or out of scope".
- **Test-first.**
  - UP 017: "Applies to all executable code … Exception: trivial shell utilities or disposable scripts".
  - NOW DIRECTIVE_034 ✔: "Test-first where it provides useful feedback, design discovery or defect reproduction (DIRECTIVE_056)", with a recorded-run evidence route for configuration and glue work.

**Interpretation.** The schema had no place for graded or requester-set force, so authors set
nearly everything to `required` and pushed qualification into prose. Examples of that prose:

- `foundation/directives/039-lynn-cole-engineering-culture.directive.yaml` ✔ is `required`, yet its intent says "Select this directive when the user names Lynn Cole's rules".
- DIRECTIVE_028 ✔ is `required`, yet every rule says "should"/"prefer". ADR 2026-11-18-1 kept it `required` deliberately.
- DIRECTIVE_052 ✔ is `advisory`, yet two integrity rules say "is non-compliant".
- QA_005 and QA_006 ✔ are `lenient-adherence`, yet they say "FAIL when no written charter exists, regardless of findings" and "out of policy outright".

**Recommendation.** No mechanical downgrade, consistent with Part 3 §1. State the importance and
rationale in the content, so an adopter can set the consequence of deviation.

## E.3 Anti-pattern remedies before and after extraction

**What happened (H `a645ee6`, 2026-11-28, "WP08: apply the curation to packs/").** The commit:

> "Move every inline anti_patterns entry to anti_patterns/<id>.anti-pattern.yaml in its home pack, with rejects edges from former owners"

It touched 348 files and produced 265 anti-pattern files.

**Before the extraction (`a645ee6^`).** The remedy sat in the reason of the owner's edge
(`packs/architecture/drg/fragment.yaml`):

```yaml
- source: paradigm:c4-incremental-detail-modeling
  target: anti_pattern:big-upfront-design
  relation: rejects
  reason: Big Upfront Design attempts to specify every architectural detail before implementation
    begins. C4 incremental detail modeling favours progressive discovery -- start with a context
    diagram and add lower levels only when they earn their keep.
```

**After (NOW `packs/architecture/anti_patterns/big-upfront-design.anti-pattern.yaml` ✔).** The
file holds the description and the bad example, but no remedy:

```yaml
description: Big Upfront Design attempts to specify every architectural detail before implementation begins.
severity: smell
bad_example: Before the first sprint, the team signs off a 120-page design that fixes every container, component and class of the system.
```

The remedy survives only in the graph edge reason, now at
`packs/architecture/drg/fragment.yaml:346` ✔.

**Interpretation.** The substance is preserved, but it now depends on the relation
representation, and a reader of the artefact cannot see it.
- 131 of 265 anti-patterns have no `good_example` (S). Some of those may carry a remedy in an edge
  reason, as this one does. That has not been counted.
- The anti-pattern format has no remedy field.
- `severity` is `breaking`/`severe`/`smell`, and 142 of 265 are `severe` (S). The scale is not
  defined in the packs.

**Counterexample: a stack anti-pattern that does carry its remedy.** All 49 stack-pack
anti-patterns carry a `good_example` (S).

## E.4 Content dispositions, with examples

**Inventory by id.** Comparing ids from S1 and S2 to NOW:

- 0 directives are missing.
- 1 procedure was re-kinded.
- 6 tactics and 1 styleguide were folded.
- 4 paradigms were reclassified or folded.

Every disappearance traces to a commit that states the action.

| Disposition | Example | Evidence |
| --- | --- | --- |
| **Faithfully preserved** | DIRECTIVE_032 Conceptual Alignment | UP `038_ensure_conceptual_alignment.md` ✔: "Wait for confirmation of correct understanding … Don't proceed with assumptions", "All Agents (Mandatory Before Task Execution)". LED: "Retain the core principle: never assume understanding." NOW ✔: "An agent may not proceed to implementation while unresolved ambiguities exist"; "must restate the interpretation … and wait for explicit confirmation." The force is faithful. **The disproportion criticised in E.11 is inherited from UP, not introduced by reorganisation.** |
| **Deliberately revised** | Test-first; Boy Scout | See E.2. Both revisions are recorded and both improve proportionality. |
| **Consolidated without meaningful loss** | `bug-fixing-checklist` tactic → `testing/procedures/test-first-bug-fixing` | Core `3e09226fb` "give every squad, testing, docs, scope and supply-chain rule one owner". NOW notes ✔: "Folds in the retired bug-fixing-checklist tactic … a post-fix test is a confirmation test, not a regression test." |
| | `shared-branch-ci` paradigm → `trunk-based` | H `9f9bf06`. Before: "integrate through a shared branch protected by continuous integration, staging hygiene, and explicit commit attribution". NOW ✔ keeps "Teams may integrate through a shared branch protected by continuous integration" and adds the principle "Shared state is earned". |
| | `boring-code-review` tactic → styleguide; `iterative-deepening-review` → `internal/tactics/tracker-backlog-iterative-deepening` | Ring calibration and examples kept ("widening", "older-than-month"). |
| | Paradigm reclassifications | H `a6e11d9` git-flow → procedure; `7174cc9` execution-lanes → toolguide; `b73432c` extract-then-publish folded into the minutes pipeline; `865f39c` red-main-release-discipline procedure → directive. |
| **Deliberately retired / not adopted** | UP directives never imported (for example 014 work-log creation, 015 store prompts, 024 self-observation protocol) | LED lists only import waves 1–2. Not importing them looks deliberate, but no rationale was recorded. Most would now conflict with DIRECTIVE_056 (no compliance artefacts). |
| **Accidentally lost or distorted** | (A) Lenient adherence | E.1. |
| | (B) Directive procedures extracted into procedure files | H `6aa70d9` (2026-11-06): "Turns the directives' inline `procedures` prose into standalone procedure artifacts … Thin procedures thickened with a method and a checkable exit". Procedures went from 23 to 89. The sampled extraction is faithful and even narrows the obligation: `term-interpretation-alignment` ✔ exit is "real ambiguity was settled by the requester". But "checkable exit" added recorded-artefact outcomes. `procedures/agent-self-declaration` (S) applies to any agent and demands a closing "constraint by constraint" confirmation, while its source DIRECTIVE_049 ✔ is `advisory` and scoped to specialist profiles. |
| | (C) Anti-pattern remedies moved into edge reasons | E.3. |
| | (D) Penguin-pattern "deterrents" never carried | LED `penguin-pragmatic-patterns/candidates/avoid-gold-plating.import.yaml` ✔ adaptation note: "Include the deterrents (long-term projects, safety-critical contexts) as step guards." `safe-to-fail-experiment.import.yaml` ✔: "Safety-critical and regulatory domains require simulation/sandbox adaptations — note in tactic guards." The shipped tactics at S0, S1 and NOW contain **none** of "safety-critical", "regulat", "sandbox", "long-term" or "deterr" ✔ (0 matches in each). These unfavourable circumstances were lost at adoption, not in later reorganisation. The PPP source text has since been read and confirms them (§CA.3). |
| | (E) Quantitative gate added beyond the import intent | NOW `foundation/tactics/avoid-gold-plating.tactic.yaml` ✔: "Proceed with the added complexity only if 5+ of these 7 apply: (1) Can you point to 3+ real instances …" and "Apply this gate to small additions too". LED's intent was "self-assessment questions". A count threshold turns judgement questions into a score. |
| **Continuity uncertain** | UP 023's "Should NOT ask" tier | Not in LED waves, with no current equivalent. This is relevant to DIRECTIVE_032's disproportion. |
| | DIRECTIVE_007 Trade-off Assessment Protocol | S0 `src/doctrine/directives/_proposed/007-trade-off-assessment-protocol.directive.yaml` ✔: "attributes and trade-offs are enumerated to the degree the decision warrants … over-elaborating it wastes capacity on gold-plating the analysis itself." LED named it the governing directive for avoid-gold-plating and safe-to-fail. It was removed with the curation pipeline (core `db451b8fe`, 2026-04-14, "Phase 1 excision …"). It is not in NOW. Whether the content was retired on purpose or dropped with the pipeline is **uncertain**. |
| | Provenance | LED stayed in core and was not carried to open-packs. Only 6 NOW files cite `sddevelopment`. The procedure `test-first-bug-fixing` replaced the attribution "Adapted from patterns.sddevelopment.be" with a LinkedIn article reference. |

## E.5 Contradictions and duplication

**Contradictions with current doctrine.**

- **The tasks step against DIRECTIVE_034.**
  - `foundation/missions/software-dev/steps/tasks.prompt.md:342` ✔: "**Tests remain optional**. Only include testing tasks/steps if the mission spec or user explicitly demands them."
  - `.../templates/tasks-template.md:10` ✔: "Only include explicit testing work when stakeholders request it."
  - DIRECTIVE_034 is `required` and is applied at implement and review. The plan omits the work
    that review then requires.
- **Rejection lane.**
  - `.../steps/review.guidelines.md:30` ✔: "move WP back to `planned`".
  - The review prompt and lifecycle (S) say `in_progress`.
- **Coverage as a target, against DIRECTIVE_056** ("Do not introduce tests solely to increase coverage, mutation scores …" ✔):
  - `foundation/procedures/test-and-typecheck-gate-run` ✔: "meet the repository coverage expectation for new code";
  - `testing/tactics/testing/test-minimisation` ✔: "Any removal that drops coverage below the baseline must be reconsidered";
  - `java/agent_profiles/java-jenny.agent.yaml:138` ✔: "typically ≥80%";
  - `javascript/agent_profiles/node-norris.agent.yaml` ✔: "full test coverage before handoff";
  - `internal/anti_patterns/uniform-standards-across-all-packages` ✔: ">=85%".
- **Mutation score as a target.** `testing/styleguides/mutation-aware-test-design.styleguide.yaml:79` ✔: "Any surviving mutant that is not annotated as equivalent must be killed by a new or strengthened test."
- **TDD stated as dogma.**
  - `foundation/tactics/testing/tdd-red-green-refactor` ✔: "so every line exists because a test asked for it".
  - `testing/procedures/test-first-bug-fixing` ✔: "no exceptions, even under time pressure".
  - Language profiles (S): "TDD red-green-refactor is the default implementation rhythm".
- **Mock spies.** `foundation/anti_patterns/assert-on-mock-interactions` ✔ is `severity: breaking` with the bad example `verify(repository, times(2)).save(any())`, a database seam. DIRECTIVE_054 ✔ allows a spy on an allow-listed seam to "assert what crossed the boundary".
- **Formatting preference against a styleguide.** The writing directive `ACTION_ITEM_ATTRIBUTION` ✔ (`required`) says "The em-dash separator (—) is canonical". That contradicts the `ai-writing-tells` styleguide (S) on em-dashes.

**Overlap and duplication.**

- **DIRECTIVE_040, 043 and 052.** Three framings of "a recurring defect class needs a structural response":
  - 052 ✔ (advisory) covers depth of diagnosis.
  - 043 ✔ fixes the mechanism: "for each identified recurrent defect class there exists a CI gate".
  - 040 ✔ prescribes the ceremony: "a parent issue with: a structural fix plan, a falsified-hypothesis catalog, a divergence matrix including dormant masks, and a bisection timeline".
- **DIRECTIVE_001 and 031.** Both forbid shared mutable state across boundaries ✔.
- **Change scope.** DIRECTIVE_024 and 025, `RECONCILE_CHANGE_SCOPE_TENSIONS` ✔ ("by design they are not fully compatible"), plus five tactics and procedures (S). Seven artefacts, one of which exists only to arbitrate between the others.
- **DIRECTIVE_051 paraphrases.** The supply-chain wording is paraphrased about 40 times across 9 profiles and 7 mission files (S). For example "an unexamined default is a gap, not a pass" recurs.
- **One-to-one directive/procedure pairs.** 024 ↔ `keep-change-local`, 033 ↔ targeted staging, 029 ↔ agent commit signing, 049 ↔ `agent-self-declaration` (drifted, see E.4 B).
- **Repeated mission-prompt blocks** (S). "Issue-Matrix Approval Heads-Up" appears in specify, plan, tasks and analyze. The "Governance Payload Contract" appears in both implement and review.
- **Anti-pattern clusters** (S):
  - implementation leakage, three times across foundation, writing and planning-analysis;
  - mocking, four (should hang off 054);
  - global mutable state, three;
  - triage-as-verdict, four.
- **"split-brain" with two meanings** (S). In `tactics/analysis/split-brain-authority-detection` it means distributed authority. In `canonical-source-unification` it means duplicated surfaces.

## E.6 Relation representations

There are two representations of relations:

- `foundation` and `writing` keep per-kind shards at the pack root (`foundation/directive.graph.yaml`, `tactic.graph.yaml`, …).
- The other 17 packs keep one `drg/fragment.yaml`, declared by `pack_drg:` in `pack.yaml` ✔.

They hold 2,657 and 5,681 lines respectively.

The relation vocabulary at NOW ✔, by edge count:

| Relation | Edges |
| --- | --- |
| `suggests` | 646 |
| `requires` | 506 |
| `scope` | 331 |
| `rejects` | 299 |
| `refines` | 26 |
| `instantiates` | 11 |
| `specializes_from` | 7 |
| `tension` | 6 |
| `reconciles_tension` | 6 |
| `enhances` | 5 |

Edges also carry 716 `reason` and 477 `when` fields. Much of the content's rationale and
conditional applicability lives in these edge fields (see §CA), so the intellectual content depends
on the graph representation.

At S1 some artefacts still carried inline `references:` lists with a `when:` per reference, for
example the `boring-code-review` tactic ✔, although core's README at S1 already described
relations as graph edges (core ADR 2026-07-26-1). The inline form has since gone.

## E.7 Integrity layers

There are four layers, each added for a stated reason:

1. Per-constituent `content_hash` plus `manifest_hash` in `pack-manifest.yaml` ✔.
2. A tree digest in `packs/<pack>.source.yaml` ✔. Its header says it is "not interchangeable with core's pin digests".
3. Release archives with `.sha256` (README ✔).
4. `charter.lock.yaml`, which pins the charter service.

Whether all four are still needed has not been shown. **Open question for maintainers.**

## E.8 Version coupling

- The six built-in member packs depend on each other at `==3.10.0` (15 ranges ✔).
- `built-in` runs its own 5.x line (`5.10.0` ✔).
- Every change restamps the set. 22 commits are titled "restamp", for example the baseline
  `f3349a7` "chore(landing): restamp to 3.10.0 / 5.10.0 after #364".
- Pack independence inside the built-in bundle is therefore nominal.
- Opt-in packs use open ranges, for example `'>=3.8,<4'`.

## E.9 Breaking restructurings

These are the commits with `!:` in open-packs H, all between 2026-11-05 and 2026-11-11:

| Date | Commit | Subject |
| --- | --- | --- |
| 11-05 | `dad323f` | feat(packs)!: strict pack composition, ending as-is CLI compatibility (#121) |
| 11-08 | `a6e11d9` | refactor(built-in)!: reclassify git-flow as a procedure |
| 11-08 | `9f9bf06` | refactor(built-in)!: fold shared-branch-ci into trunk-based |
| 11-08 | `7174cc9` | refactor(built-in)!: reclassify execution-lanes as a toolguide |
| 11-08 | `b73432c` | refactor(built-in)!: fold publish separation into minutes pipeline |
| 11-08 | `170dbc3` | refactor(spdd)!: move REASONS guidance into prompt fragments |
| 11-10 | `2459088` | feat(styleguides)!: adopt named principles |
| 11-11 | `91b603f` | feat(packs)!: split built-in into foundation, writing and nine opt-in bundles (#73) |
| 11-11 | `2d79563` | feat(packs)!: aggregate testing, refactoring, architecture and planning-analysis in built-in |
| 11-11 | `a0419d9` | feat(packs)!: bump dependants, align core bundle descriptors and add their manifests |

That is ten `!:` commits. The specialist record's "seven" counted only 11-05 to 11-08 plus the
split, so **ten is the correct count**.

Non-breaking reshapes add to the churn:
- the directive-procedure extraction (`6aa70d9`);
- the anti-pattern extraction (`a645ee6`);
- the mission tier reshaped at least three times, the latest being `86d9284` "one mission-type file per type".

In all, 69 commit subjects describe a split, fold, move, reclassification, extraction or rename.

## E.10 Foundation content against tool-specific material

**Coupling to Core in general packs.**
- In foundation, 71 of 279 files name `spec-kitty` commands, `kitty-specs` or `.kittify` ✔.
- Most frequent strings across all packs ✔:

| String | Occurrences |
| --- | --- |
| "spec-kitty charter context" | 98 |
| "kitty-specs/" | 72 |
| "spec-kitty agent tasks" | 57 |
| "spec-kitty agent mission" | 52 |
| "spec-kitty agent action" | 37 |
| `.kittify/charter/charter.md` | 15 |
| "spec-kitty consolidate" | 14 |

**Format features that serve Core's workflow rather than carry the content's meaning**
(foundation, NOW ✔):

- **Whole artefact kinds:**
  - `guards/*.guard.yaml` (`implemented_by: builtin:review-approved`, citing charter ADR-0054);
  - `lifecycles/work-package.lifecycle.yaml` (the lane state machine);
  - `missions/*/…mission-type.yaml`, with steps, `requires_substantive_spec`, `path_conventions` (`src/`, `tests/`) and `expected_output_artifacts` (including `runtime.charter-lint.decay` → `lint-report.json`);
  - `action.graph.yaml` (`action:plan/specify`, `generated_by: drg-migration-v1`);
  - step prompts and guidelines, and the spec/plan/tasks templates.
- **Fields:**
  - in `pack.yaml`: `fallback_profile`, `mutability_policy`, and `policy.yaml` locks;
  - in presets: `activated_mission_types`, `activated_routing_catalogs`;
  - in the routing catalog: model ids;
  - in agent profiles: `routing-priority`, `max-concurrent-tasks`, `mode-defaults`, `initialization-declaration`, and file patterns with `kitty-specs/**`;
  - DIRECTIVE_035's scope `change_mode: bulk_edit` with `occurrence_map.yaml`;
  - DIRECTIVE_028's validation file `.kittify/memory/available_tooling.md`.
- **Spec Kitty process content in foundation, a pack offered as general** (S):
  - directives 044 ✔ ("No agent may copy a spec, plan, or tasks artifact from kitty-specs/"), 045 and 053;
  - tactics and procedures `lane-recovery`, `op-or-mission-*`, `post-merge-arch-gate-adjudication` and `wp-prompt-readiness-review`;
  - toolguides `execution-lanes` and `powershell-syntax`;
  - issue numbers inside prompts ("issue #765", "#3469").
- **One-team content in the general writing pack** (S). The meeting-minutes pipeline
  (`MINUTES_STAND_ALONE` ✔, `ACTION_ITEM_ATTRIBUTION` ✔, `minutes-mahad`) is scoped to a single
  agent persona.

**Carries meaning and should stay portable:**
- directive intent, scope, integrity rules, validation criteria and allowances;
- tactic steps and `failure_modes`;
- paradigm principles;
- anti-pattern examples;
- glossary terms;
- edge `reason` and `when` prose.

**Also a consumer constraint carried into the provider.** `scripts/ci/check_vocabulary.py` ✔
enforces core's retired-name rules ("Keep the rules in step with core's guards"). It is cheap and
may protect adopters, but it is the kind of transfer commission §2.3 asks to scrutinise.

## E.11 Findings from the first content review (2026-12-12, NOW)

- **Force calibration.**
  - 50 of 63 directives are `required`.
  - Directives whose content is a preference, a persona or a heuristic:
    - DIRECTIVE_039 ✔: "Strong typing is a requirement on all projects"; "Treat all generated code as a living thing … you can also cause it pain"; "Your code will be reviewed by the meanest, most inconsiderate QA agent".
    - DIRECTIVE_032 (see E.4).
    - `CAVE_001`, a voice.
    - DIRECTIVE_046's linear-history and rebase requirement.
    - DIRECTIVE_033, which bans `git add -A` as a mechanism rather than stating the guarantee that only deliverables are staged.
  - In WF terms, these are preferences (and values) written as obligations. WF records "Preference … None. Presets carry no settings".
- **Activation is not applicability.**
  - `packs/built-in/presets/default.yaml` ✔: "Every built-in artifact is effective". DIRECTIVE_039 (situational by its own text) and DIRECTIVE_055 (a product-family build-identity API contract, 28 lines) are therefore in force for every default adopter.
  - `minimal.yaml` ✔ activates DIRECTIVE_001, 010, 024, 028 and 030 and the tactic `acceptance-test-first`. It leaves out DIRECTIVE_056 (which claims to prevail), 050 (credentials) and 051 (supply chain).
- **DIRECTIVE_056 residue.** See the coverage, mutation and TDD items in E.5. DIRECTIVE_056's own precedence clause, "Where other doctrine contradicts it, this directive prevails" ✔, resolves conflicts at runtime but leaves the contradicting text in place.
- **Proxy ceremony.**
  - `review.prompt.md` §4a (S): a pass/fail table of about 15 items per work package, and "A FAIL on any item blocks approval" ✔.
  - `tasks.prompt.md` ✔: "If any WP >700 lines: **STOP and split it**" and "happy agents".
  - `frozen-baseline-shrink-only-ratchet` ✔: "MUST shrink by >= 2 entries per major release".
  - DIRECTIVE_035 ✔: "The occurrence map covers at least 3 distinct categories".
  - DIRECTIVE_040 (see E.5).
  - QA_001 ✔ cites "after Step 3 only", but no Step 3 exists.
- **Keep.**
  - Directives: DIRECTIVE_056, 054 (an exhaustive allow-list: "The allow-list permits a substitute; it never requires one" ✔), 034, 050, 051 (a threat-class model, not a denylist), the 018/048 write/read boundary, 041, `DISCIPLINED_REFACTORING`, and 053 (real allowances).
  - Other packs: the event-driven `EVD_001…006`, QA_003 and QA_008.
  - Tactics and procedures: `acceptance-criteria-non-vacuity`, `failing-test-triage` and `adversarial-squad-deployment` ("Optional … it does not gate" (S)).
  - Mission steps: the scope-proportionality tiers in `specify.prompt.md` (S).
  - The routing catalog ✔: "Task-fit scores are editorial judgment, not benchmarked."

## E.12 Counterexamples that challenged the hypotheses

1. **Content loss is largely not borne out.** No directive was lost. Every removal traces to a
   stated fold or reclassification, and the sampled folds kept their substance (E.4).
2. **The strongest normative problems are upstream, not reorganisation damage.** DIRECTIVE_032's
   force is faithful to UP 038. UP 017 TDD was stricter than DIRECTIVE_034 is today.
3. **Some changes moved force downward and improved proportionality:** 025 and 034 (E.2), and the
   056 fold.
4. **`required` did not inflate steadily.** It was high from the start (89%), dipped to 74% and stands at 78–79% now (E.2).
5. **One extraction narrowed an obligation instead of widening it:** the `term-interpretation-alignment` exit "real ambiguity" (E.4 B).
6. **Distortions concentrate at three mechanical transitions**, not in editorial revision:
   - the schema introduction (S0, E.1 and E.2);
   - bulk extractions (`6aa70d9`, `a645ee6`);
   - adoption from external sources (E.4 D and E).

## CA. Contextual applicability: existing findings (Part 1 and Part 3 §5)

This section is drawn from existing findings, plus one targeted comparison against the Pragmatic
Penguin Patterns source (§CA.3), made once the site became reachable.

### CA.1 Examples in current and historical artefacts

**Favourable and unfavourable circumstances, written as allowances or scope exclusions:**
- DIRECTIVE_024 ✔ allowance: "Preparatory cleanup may extend beyond the immediate target diff when it removes failing-test noise or existing local breakage … applies only when the extra cleanup is proportional, directly connected to the target behavior, and documented."
- `DISCIPLINED_REFACTORING` ✔: "On a throwaway spike or exploratory branch whose output will be discarded, the small-step discipline may be relaxed".
- DIRECTIVE_043 ✔ scope: "Does not apply to one-off mistakes that have a clear root cause unrelated to a missing structural constraint."
- DIRECTIVE_052 ✔ scope: "It does not apply to greenfield feature work with no defect under repair".
- DIRECTIVE_053 ✔: "A trivial edit made when nobody has asked for Spec Kitty involvement may skip both units."

**Applicability written into purpose prose:**
- `testing/tactics/testing/bdd-scenario-formulation` ✔: "Apply when: a feature or business rule is being defined and stakeholders are available … Not applicable: implementation-only tasks with no behavioral ambiguity, purely technical refactoring, or when behavior is already unambiguously specified."
- Only 13 files in all packs use phrasing like "Apply when", "Not applicable" or "Do not use when" ✔.

**Selection conditions written as prose:**
- DIRECTIVE_039 ✔: "Select this directive when the user names Lynn Cole's rules or expresses concern that coding agents produce excessive, bloated … code."
- UP 036 ✔: "**Applies To:** All agents (especially coding and documentation agents)".
- UP 023 ✔: the MUST / MAY / Should-NOT tiers (E.1).

**Conditional relations on graph edges** (`when`, 477 edges ✔):
- `tactic:acceptance-test-first` `suggests` `tdd-red-green-refactor` "when: After the acceptance test fails for the right reason, drive implementation detail with red-green cycles".
- `tactic:adr-drafting-workflow` `suggests` `premortem-risk-identification` "when: Decision has high impact or limited reversibility."

**Rationale and trade-offs:**
- Paradigm principles with a reason, for example `trunk-based` ✔: "Small changes — A small change is easier to review, verify and undo."
- `rejects` edge reasons (E.3).
- `tension` edges ✔ (6), for example: "Change locality keeps opportunistic cleanup out of functional work, while point-cut triage folds debt matching the mission's domain into its scope."
- The avoid-gold-plating reversibility step ✔: "For changes that calcify quickly (public API, database schema, wire format), a small upfront investment may be justified despite current absence of need." This is an enabling force for doing more up front, and it was kept.

**Disadvantages and misapplication.** Tactic `failure_modes` (present on 101 of 148 tactics ✔).
For example, S1 `bug-fixing-checklist`: "Writing the test after the fix — tests written after a
passing fix are confirmation tests, not regression tests".

**Calibration and uncertainty stated honestly:**
- S1 `iterative-deepening-review` ✔: "a starting calibration, not a fixed law".
- The routing catalog ✔: "editorial judgment, not benchmarked".

**Lost or never carried:**
- The PPP deterrents (safety-critical, long-term, regulatory) for avoid-gold-plating and safe-to-fail (E.4 D).
- UP 020's requester-set strictness (E.1).
- UP 023's "Should NOT ask" tier (E.4).
- DIRECTIVE_007's proportionality clause for trade-off analysis (E.4).

### CA.2 Where the current format can and cannot carry these

| Aspect (Architect's distinction) | Carrier today (NOW ✔) | Gap observed |
| --- | --- | --- |
| **Relevance to the current activity** | Edge `scope` (331); action and mission-step bindings; `applies_to_languages` on 9 styleguides | Tied to Core's action and step vocabulary (E.10). There is no structured description of the environment beyond language. |
| **Suitability under circumstances** (favourable and unfavourable, enabling and resisting forces) | Directive `scope` prose, `explicit_allowances`, edge `when`, purpose prose | No dedicated field. Mostly prose that activation ignores (039 is in force through `default` despite its "select when"). The only structured form is the edge `when`, which conditions the relation, not the artefact. |
| **Intended benefits and disadvantages** | Directive `intent`; paradigm principles; tactic `failure_modes`; anti-pattern `bad_example` / `good_example` | Procedures have no failure-mode field. Anti-patterns have no remedy field (E.3). Benefits are rarely stated as such. |
| **Rationale and trade-offs** | Edge `reason` (716); `tension` / `reconciles_tension` edges; prose | Rationale sits in the graph rather than the artefact (E.3, E.6). The trade-off directive was never shipped (DIRECTIVE_007). |
| **Normative force** | Directive `enforcement` only (a three-value default; the charter overrides it per ADR 2026-11-18-1) | No force field on tactics, procedures, styleguides, profiles or prompts, so force lives in prose ("MUST", "blocks approval"). Importance and consequence of deviation are merged (DIRECTIVE_056: "Distinguish the importance of an expectation from the appropriate consequence of deviation" ✔). |
| **Authorised contextual preferences** | None (WF: "Presets carry no settings") | UP 020 had requester-set strictness. The current format has no equivalent. Authors compensate with `required` plus prose (E.2). |
| **Mechanical enforcement** | Guards (`implemented_by: builtin:*`); `policy.yaml` locks; preset `must_have` (none used in built-in presets ✔); CI gates prescribed in content (043) | Guards are Core workflow semantics (E.10). Content sometimes prescribes enforcement mechanisms itself (043 "there exists a CI gate"), which DIRECTIVE_056 cautions against ("Do not introduce additional enforcement merely because an expectation exists" ✔). |

**Interpretation, for Kira's scoping and not a proposal.** The hypothesis that contextual
applicability is "absent, insufficiently represented or insufficiently exposed" is **partly
supported**:

- **Represented, not exposed.** Material exists in prose, allowances, edge `when`/`reason` and
  `failure_modes`, but in no form that deterministic resolution can use beyond the edge `when`.
- **Not represented at all.** Some was never carried: the PPP deterrents and the UP 023 and 020
  calibration.
- **Exposed but conflated.** Normative force is merged with importance, and an authorised
  preference has no carrier.

Under the Architect's ruling that Charter is purely deterministic, the prose-carried suitability
material can only inform actors' judgement. It cannot be resolved by Charter unless it is made
explicit as applicability conditions. Doing that is a design question (D-C), and nothing here
recommends a schema.

### CA.3 Pragmatic Penguin Patterns compared with the derived open-packs artefacts

**Source.** `sddevelopment-be/penguin-pragmatic-patterns@fbffe04`, published at
`https://patterns.sddevelopment.be/` (HTTP 200 once allowed). Of its 132 content pages, 37 are
under `content/practices/`.

**The PPP form.** The practice archetype (`archetypes/practice.md` ✔) prescribes these sections:

- Context
- Problem statement
- Intent
- **Contextual forces**, split into **Enablers** ("Contextual factors that increase the viability of implementing the pattern") and **Deterrents** ("Contextual factors that decrease the viability …")
- Solution
- **Rationale**
- **Consequences** ("highlight potential unintended effects")
- Examples

Most practices also carry **Mitigation strategies** and **Criticism & Clarifications**. Of the 36
practices other than the index and the template:
- all 36 have both Enablers and Deterrents;
- 32 have Rationale;
- 34 have Consequences (✔, by section heading).

This is close to the Architect's Part 1 list: favourable and unfavourable circumstances,
enabling and resisting forces, benefits and disadvantages, rationale and trade-offs.

**Comparison method.** Each PPP practice with an identifiable open-packs counterpart was paired
with it. Pairs come from LED `resulting_artifacts`/`adaptation`, or are matched by name and marked
"name". For each pair the counterpart's fields were listed, and it was searched for the PPP
deterrent and consequence vocabulary and for any citation of PPP.

| PPP practice (Enablers / Deterrents / Consequences, as bullet counts) | Open-packs artefact (NOW `f3349a7`) | Mapping | Fields | Forces carried? |
| --- | --- | --- | --- | --- |
| `avoid_gold_plating` (4/4/4) | `foundation/tactics/avoid-gold-plating.tactic.yaml` | LED | purpose, steps, failure_modes (1) | **Partly, one deterrent only.** The step "Assess reversibility … For changes that calcify quickly (public API, database schema, wire format), a small upfront investment may be justified" echoes "Future-Proofing Needed". Absent: "Long-Term Projects", "High-Complexity Systems", "Unclear Requirements"; all 4 enablers; all 4 consequences (technical debt, team demotivation …); "Criticism & Clarifications" ("Teams in safety-critical or highly regulated domains may need more upfront investment"). |
| `safe_to_fail` (5/4/5) | `foundation/tactics/analysis/safe-to-fail-experiment.tactic.yaml` | LED | purpose, steps | **No.** The guardrails are kept ("'Safe to fail' does not mean no accountability"). Absent: the deterrents (for example "Environment prioritizes optics over results, punishing failure"; "Presence of an expert …"), the consequences ("Psychological Impact of Repeated Failures" …) and the safety-critical/regulatory clarification. |
| `easy_to_change` (4/4/4) | `foundation/tactics/easy-to-change.tactic.yaml` | LED | purpose, steps | **No.** Absent: the deterrents ("Legacy monoliths with deep coupling …", "Teams measured purely on feature output …", "High regulatory friction …") and the enablers ("A culture that budgets for refactoring …"). |
| `AMMERSE_impact_analysis` (4/4/3) | `architecture/tactics/analysis/ammerse-impact-analysis.tactic.yaml` | LED | purpose, steps | No circumstance or consequence vocabulary found. |
| `how_do_we_make_this_fail` (4/2/3) | `foundation/tactics/analysis/premortem-risk-identification.tactic.yaml` | LED | purpose, steps | No circumstance or consequence vocabulary found. |
| `do_the_important_things` (4/4/5) | `foundation/tactics/eisenhower-prioritisation.tactic.yaml` | LED | purpose, steps | **One guard kept** ("Do not adopt someone else's importance framing as your own", as LED asked). The circumstances are absent. |
| `quad_A_test_structure` (3/3/3) | `testing/styleguides/quadruple-a-test-format.styleguide.yaml` | name | principles, patterns | **No.** Absent: the deterrents ("Legacy tests rely on complex shared state …", "The runtime heavily penalises repeated setup or teardown …"). |
| `define_test_boundaries` (6/7/6) | `foundation/tactics/testing/test-boundaries-by-responsibility.tactic.yaml` | name (LED shows it came via the quickstart import) | purpose, steps, failure_modes (5) | **No** circumstances. Absent: the deterrents ("Unstructured or monolithic system architecture", "High reliance on external services … with limited internal functionality"). Its failure_modes describe misapplication, not PPP's consequences (not compared item by item). |
| `fail_fast` (5/5/6) | `foundation/tactics/input-validation-fail-fast.tactic.yaml` | name | purpose, steps, failure_modes (5) | No circumstance vocabulary found. |
| `traceable_decisions` (6/6/–) | `foundation/tactics/communication/traceable-decisions.tactic.yaml` | name | purpose, steps, failure_modes (3) | No circumstance vocabulary found. |

**Observations, all ✔ at NOW `f3349a7`:**

1. **Enablers and deterrents.** In all ten pairs, no counterpart carries PPP's Enablers or
   Deterrents as such. One deterrent survives as a step (avoid-gold-plating, reversibility). One
   guard survives (eisenhower).
2. **Consequences and mitigations.** These, the PPP's statement of disadvantages and unintended
   effects, were not carried as such. `failure_modes` exist on three counterparts, but they
   describe *misapplying the tactic*, not the *consequences of applying it well*. The tactic schema
   has no field for consequences, and none for favourable or unfavourable circumstances (§CA.2).
3. **Citations.** None of the ten counterparts cites PPP or `sddevelopment`. The six NOW files that
   do cite `sddevelopment` are different artefacts.
4. **Where the loss happened.** The PPP deterrents were already absent in S0 and S1 (E.4 D), so
   they were lost **at adoption**, not by later reorganisation. LED shows the adopters meant to
   keep some of them ("Include the deterrents … as step guards").
5. **Counter-evidence.** PPP's *Solution* content is generally well represented as tactic
   `steps`, sometimes with better worked examples (for example the safe-to-fail hypothesis
   examples). The loss is specific to environmental forces, consequences and clarifications,
   not to the method.
6. **Unmatched practices.** PPP practices with no counterpart found by name or LED include
   `target_audience_personas` (writing has persona-oriented directives and styleguides; not
   compared) and `keep_a_changelog`.

**Interpretation, under the Architect's distinctions.** PPP expresses the **suitability** of a
practice under circumstances, as enabling and resisting forces, plus its **benefits and
disadvantages** (rationale, consequences). It deliberately says nothing about obligation: a
deterrent "decrease[s] the viability", which is not a prohibition. The derived artefacts keep the
**method** and drop the **suitability** material. Meanwhile some acquired **normative force** or
quantitative gates that PPP does not have (avoid-gold-plating's "5+ of these 7 … Apply this gate
to small additions too"). That reverses the Architect's ordering: suitability was lost, and
obligation was added.

Because Charter is deterministic, PPP-style suitability material would serve actors' judgement
(an offering to discover and assess), not Charter resolution, unless parts of it are made explicit
as applicability conditions. **The hypothesis in Part 3 §5 is supported for the matched set:**
this material is absent from the current offering. Whether to carry it, and in what form, is left
to Kira's scoping (D-C). No schema is proposed here.

## Outstanding questions

Questions answerable from existing evidence, which maintainers can check:
- **(a)** Were UP 014, 015 and 024 and DIRECTIVE_007 retired deliberately?
- **(b)** Do all four integrity layers still have a consumer?
- **(c)** How many of the 131 remedy-less anti-patterns carry their remedy in an edge reason?

Questions that need new access or research:
- **(d)** ~~What the PPP articles say about forces and circumstances.~~ Answered for the matched set in §CA.3. Not yet checked: the PPP *concepts* and *pillars*, and whether anything in open-packs maps to the PPP practices that have no counterpart.
- **(e)** Whether core's id-retirement migration preserved meaning for adopters. This needs that migration read.
- **(f)** Who owns retirement and rename history as a guarantee to adopters: the content
  publisher, Charter or the consumer. This connects to D-M.
