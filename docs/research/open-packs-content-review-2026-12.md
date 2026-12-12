---
title: Open-Packs content review (2026-12)
description: "A sampled content-quality review of the doctrine in packs/ at f3349a7: what to preserve, what to revise, what to consolidate or retire, judged through DIRECTIVE_056 Purpose before Proxy, with content findings kept apart from limitations of the format and software."
doc_status: draft
updated: '2026-12-12'
related:
- research
- architecture/adr/2026-11-18-1-directive-enforcement-is-a-pack-supplied-default
- glossary
---
# Open-Packs content review (2026-12)

> **Research record.** Dated findings, not decisions. Every citation is evidence at
> `spec-kitty/spec-kitty-open-packs@f3349a7` (main, 2026-12-10) unless stated otherwise. Nothing in
> the packs was changed by this review. Which findings to act on is the Architect's and the pack
> maintainers' decision.

## Commission, method and independence

- **Commission.** The Wayfinder dispatcher, under the Architect's authority, asked for a review of
  the content Open-Packs provides: its purpose, quality and usefulness, semantic consistency,
  redundancy and contradictions, the honesty of declared force, contextual applicability,
  proportionality, and alignment with emerging Charter semantics.
- **Lens.** `packs/foundation/directives/056-purpose-before-proxy.directive.yaml` (DIRECTIVE_056).
  Practices serve their benefits, and observable adherence is not a substitute for them. Wayfinder
  `5722e8f` adopts it as its engineering directive (`AGENTS.md`). For Charter semantics, this review
  uses the candidate "kinds of statement" in Wayfinder
  `docs/plans/charter-composition/terms-and-boundaries.md`: constraint, obligation, preference,
  value and contextual fact.
- **Scope and sampling.** The packs hold roughly 1,000 files: foundation 279, writing 148,
  internal 140, and the rest below 70 each.
  - Read in full:
    - all 63 directives;
    - the built-in presets and `foundation/policy.yaml`;
    - about 30 foundation tactics and procedures;
    - the base agent profiles;
    - the software-dev mission steps;
    - every stack styleguide;
    - about 60 of the 265 anti-patterns.
  - For the rest, only titles and purposes were inventoried.
- **Independence.** The directive and preset findings are the reviewing session's own. Three
  delegated reviewers covered the other families. They were separate subagents of the same model,
  briefed by this session, so they shared its training and briefing but not its working context.
  The reviewing session re-checked every quotation marked ✔ below against the file. Findings without
  ✔ come from the sampled reviewers and were not re-checked one by one.
- **Not covered.**
  - Content was not checked against the current core CLI, so CLI staleness claims are unverified.
  - Graph edges (`*.graph.yaml`, `drg/`) were not traced.
  - The research and plan mission prompts were sampled only.

## Headline findings

1. **The best content is excellent and already reflects DIRECTIVE_056.** DIRECTIVE_034, 054 and 056
   are clear examples. The most recent folds have moved the core testing doctrine from ritual to
   purpose. The problems are mostly older material that did not get the same fold.
2. **Declared force is often dishonest, and nearly always too high.** 47 of 63 directives ship
   `enforcement: required`. 24 of the 25 required foundation directives carry no
   `explicit_allowances`. Under the glossary (`docs/glossary/index.md`, *Enforcement level*), "under
   `required`, a deviation outside the directive's own `explicit_allowances` is a defect". Several
   of these are preferences, value statements or context-dependent heuristics, not obligations.
3. **Activation makes applicability conditions moot.** `packs/built-in/presets/default.yaml` says
   "Every built-in artifact is effective" ✔. Directives that describe themselves as situational are
   therefore in force for every default adopter.
4. **Rules are stated many times over.** Each rule should have one authoritative representation.
   Instead, directives are paraphrased in procedures, tactics, profiles and mission prompts, and the
   copies have begun to diverge, including copies that contradict the directive they restate.
5. **Spec Kitty-specific and one-team content sits in packs offered as general.** This is most
   visible in foundation (71 of 279 files name `spec-kitty` commands, `kitty-specs` or `.kittify`)
   and in writing (the minutes pipeline).
6. **Proxy artefacts are prescribed widely.** Several directives, procedures and mission prompts
   require tables, matrices, catalogues, checklists or records whose existence stands in for the
   benefit. DIRECTIVE_056 names exactly this pattern.

## 1. Valuable content to preserve

| Content | Why it is worth keeping |
| --- | --- |
| `foundation/directives/056-purpose-before-proxy.directive.yaml` | Its rule "distinguish the importance of an expectation from the appropriate consequence of deviation" is the single most useful idea in the packs. |
| `foundation/directives/054-mock-only-at-the-responsibility-boundary.directive.yaml` | An exhaustive, reasoned allow-list. "Allowed, never required." Boundary drawn by responsibility, not by layer. |
| `foundation/directives/034-test-first-development.directive.yaml` | Test-first where useful. Honest reporting of the development sequence. An evidence route for glue work. Dense, but sound (see §2.4). |
| `foundation/directives/050-credential-handling-discipline.directive.yaml`, `051-supply-chain-install-safety.directive.yaml` | Prevention-first. A threat-class model, not a denylist. |
| DIRECTIVE_018 / DIRECTIVE_048 | A clean write-side/read-side boundary, stated in both directives. |
| `foundation/directives/053-choose-op-or-mission-before-starting.directive.yaml` | The one required foundation directive with real `explicit_allowances`, including "overhead is not a violation". A model for the rest. It is Spec Kitty-specific, though (§3.4). |
| `foundation/directives/disciplined-refactoring.directive.yaml`, `041-tests-as-scaffold-not-friction.directive.yaml` | Purpose-led and actionable. |
| `event-driven/directives/evd-001…006` | Tight, one rule each, each with an allowance. |
| `qa/directives/qa-003-no-fake-green.directive.yaml`, `qa-008-reproductions-gate-releases.directive.yaml` | Rigorous on vacuity. Waivers stay visible. |
| `cave-kitty/directives/cave-001-terse-output.directive.yaml` | Its safety design is exemplary: keep negations, keep exact payloads, break character at a "cliff edge". Its force is not (§2.1). |
| `foundation/tactics/testing/acceptance-criteria-non-vacuity.tactic.yaml`, `architectural-gate-non-vacuity`, `failing-test-triage` (procedure), `delete-the-assertion-not-the-test`, `test-scaffolding-as-design-smell`, `canonical-source-unification`, `clean-linear-commit-history`, `analysis/forensic-repository-audit` | Concrete, technically sound how-tos, each with honest caveats. |
| `foundation/procedures/adversarial-squad-deployment.procedure.yaml` | Says "Optional … it does not gate", and asks each lens to concede where it does not apply. |
| `foundation/missions/software-dev/steps/specify.prompt.md` (scope-proportionality tiers), `plan.prompt.md` (interrogation scaled to risk), `analyze.prompt.md` (coherence findings capped at MEDIUM) | Proportionality done well in the prompts themselves. |
| `foundation/routing_catalogs/default.routing-catalog.yaml` | Honest that its scores are "editorial judgment, not benchmarked". |
| `testing/directives/use-mutation-testing-to-validate-test-quality.directive.yaml` with `mutation-testing-workflow` | The mutation score is treated as a signal, not a target. Its styleguide contradicts this (§2.3). |
| Go, Rust and Java convention styleguides; Drupal anti-patterns and `drupal-review-checks` | Concrete and current. All stack anti-patterns carry a good example. |

## 2. Material needing revision

### 2.1 Declared force that does not match the content

The ADR [2026-11-18-1](../architecture/adr/2026-11-18-1-directive-enforcement-is-a-pack-supplied-default.md)
makes `enforcement` a *pack-supplied default* that the adopting charter can lower. The finding is
about how the defaults are calibrated. A general-audience distribution should not default
preferences and personas to `required`.

| Artefact | Declared | Evidence | Problem |
| --- | --- | --- | --- |
| DIRECTIVE_039 `039-lynn-cole-engineering-culture` | required, no allowances | "Strong typing is a requirement on all projects" ✔; "Treat all generated code as a living thing … you can also cause it pain" ✔; "Your code will be reviewed by the meanest, most inconsiderate QA agent" ✔; intent: "Select this directive when the user names Lynn Cole's rules" ✔ | A persona and value bundle written as an obligation. It is situational by its own text, yet the default preset puts it in force everywhere (§3.1). "Remember the three rules of TDD, and hold them sacred" ✔ fights DIRECTIVE_034, even with its pointer. |
| DIRECTIVE_032 `032-conceptual-alignment` | required, no allowances | "An agent may not proceed to implementation while unresolved ambiguities exist" ✔; "must restate the interpretation … and wait for explicit confirmation" ✔ | Read literally, it applies to every task that contains a domain term. That is disproportionate, and it contradicts 056: "Escalate *consequential* ambiguity rather than inventing additional obligations". |
| DIRECTIVE_028 `028-search-tool-discipline` | required | All rules say "should"/"prefer" ✔; validation requires `.kittify/memory/available_tooling.md` ✔ (and `procedures/local-tooling-selection`) | The ADR kept it `required` on purpose. Even so, the only checkable criterion is a compliance file, which is a 056 proxy. It is also in the `minimal` preset (§3.1). |
| CAVE_001 | required | A voice | This is a preference (opt-in pack). `required` adds nothing, since activating the pack is the choice. |
| DIRECTIVE_052 `052-prefer-durable-fixes` | advisory | "is non-compliant" appears in two integrity rules ✔ | Prose overrides the field, the exact drift ADR 2026-11-18-1 removed from other directives. |
| DIRECTIVE_047 (writing) | advisory | A missing audience makes an artifact "incomplete"; `professional-communications` styleguide: "Every artifact names its target persona" | The styleguide escalates an advisory directive. |
| QA_005, QA_006 | lenient-adherence | "FAIL when no written charter exists, regardless of findings" ✔; "out of policy outright" ✔ | The text binds harder than `required`. |
| SPDD 038 with `spdd/tactics/reasons-canvas-review` | lenient-adherence | The review tactic marks "unrecorded scope drift (block)" | A tactic turns a lenient directive into a gate. Its own paradigm says "Match ceremony to risk". |
| `ACTION_ITEM_ATTRIBUTION` (writing) | required | "The em-dash separator (—) is canonical" ✔ | A formatting preference inside a required rule. It also contradicts `writing/styleguides/ai-writing-tells` on em-dashes. |
| `procedures/agent-self-declaration` | (procedure) | Applies to any agent "about to begin substantive work" and requires a closing constraint-by-constraint confirmation | The directive it implements, DIRECTIVE_049, is *advisory* and scoped to specialist profiles. The procedure claims more than the directive, and its output is an attestation. |

Pattern: for tactics, procedures, styleguides, mission prompts and profiles, force lives only in
prose ("MUST", "hard stop", "blocks approval"). These are the places where advisory guidance turns
into gates (§4).

### 2.2 Contradictions with current doctrine (verified)

- **Tests are optional in task generation.**
  - `foundation/missions/software-dev/steps/tasks.prompt.md:342`: "**Tests remain optional**. Only include testing tasks/steps if the mission spec or user explicitly demands them." ✔
  - `foundation/missions/software-dev/templates/tasks-template.md:10` ✔ says the same.
  - Both contradict DIRECTIVE_034, which the implement and review steps apply. This is the
    highest-priority inconsistency found: the plan omits the work that review then requires.
- **Where a rejected work package goes.** `review.guidelines.md:30` says "move WP back to `planned`" ✔.
  `review.prompt.md` and `foundation/lifecycles` send a rejected WP back to `in_progress`.
- **Coverage used as a target, against 056 and `DIRECTIVE_030`'s own validation criterion:**
  - `foundation/procedures/test-and-typecheck-gate-run`: "meet the repository coverage expectation for new code" ✔;
  - `testing/tactics/testing/test-minimisation`: "Any removal that drops coverage below the baseline must be reconsidered" ✔;
  - `internal/anti_patterns/uniform-standards-across-all-packages`: "Core modules … require >=85%" ✔;
  - `java/agent_profiles/java-jenny.agent.yaml:138`: "typically ≥80%" ✔;
  - `javascript/agent_profiles/node-norris.agent.yaml`: "full test coverage before handoff" ✔.
- **Mutation score used as a target.** `testing/styleguides/mutation-aware-test-design.styleguide.yaml:79`:
  "Any surviving mutant … must be killed by a new or strengthened test" ✔. This contradicts 056, the
  lenient mutation directive and the styleguide's own "triage signal" principle. It also leaks the
  Spec Kitty lane name `for_review`.
- **Strict TDD stated as dogma.**
  - `foundation/tactics/testing/tdd-red-green-refactor`: "so every line exists because a test asked for it" ✔.
  - `testing/procedures/test-first-bug-fixing`: "no exceptions, even under time pressure" ✔.
  - The language profiles: "TDD red-green-refactor is the default implementation rhythm".
  - DIRECTIVE_034 has since relaxed all of these to test-first "where it provides useful feedback".
- **Mock interactions.** `foundation/anti_patterns/assert-on-mock-interactions` is `severity: breaking` ✔.
  Its bad example `verify(repository, times(2)).save(any())` ✔ asserts on a database seam, which
  DIRECTIVE_054 explicitly allows a spy to assert on.
- **Proxy cadences and sizes.**
  - `tasks.prompt.md` "If any WP >700 lines: **STOP and split it**" ✔ and "happy agents" ✔.
  - `foundation/tactics/autonomous-operation-protocol`: "commit every 15–30 minutes".
  - `frozen-baseline-shrink-only-ratchet`: "MUST shrink by >= 2 entries per major release" ✔. This
    sits in a comment that tells the reader what to assert, and it invents an obligation.
- **Full-suite stop against pre-existing failures.** `foundation/tactics/work-package-completion-validation`
  ("a failing check is a hard stop") conflicts with the pre-existing-failure separation in
  `quality-gate-verification` and in `touched-area-cleanup`.
- **Heavy local runs.** `foundation/anti_patterns/concluding-flake-without-running-ci-only-shards-locally`
  is in tension with `internal/directives/no-full-heavy-suites-in-mission`.

### 2.3 Proxy artefacts prescribed as obligations

Each item below requires a record whose existence is checked, rather than the benefit it serves.
Several are sound practices when risk warrants them. The finding is that they are unconditional.

- DIRECTIVE_040: a parent issue with "a structural fix plan, a falsified-hypothesis catalog, a
  divergence matrix including dormant masks, and a bisection timeline" ✔. It also requires the
  matrix from "The Matrix-Maker", a named persona.
- DIRECTIVE_035: "The occurrence map covers at least 3 distinct categories" ✔. This is a numeric
  floor with no stated benefit.
- DIRECTIVE_037: every behaviour change updates examples, specs, user docs, code docs,
  architecture records and the glossary "in the same change", or records a no-example rationale
  "approved in review" ✔.
- DIRECTIVE_043: "for each identified recurrent defect class there exists a CI gate" ✔. This sets
  the mechanism before asking whether a gate is the right one. 056 asks whether "an existing actor,
  mechanism or boundary already provides the necessary protection".
- `review.prompt.md` §4a:
  - A PASS/FAIL/N/A table over about 15 items for every WP, and "A FAIL on any item blocks approval" ✔.
  - A grep recipe for dead code.
  - A deletion test applied as a checkbox.
- `implement.prompt.md` §5: a "MANDATORY" lint sweep and pasted commands with exit codes.
  `implement.guidelines.md`: `feat(WP##):` commit format and `pwd`/`ls -la` pre-read rituals.
- Procedures:
  - `specification-traceability-check` (every requirement ID mapped in a table);
  - `tech-debt-point-cut-triage` (a table at every point-cut);
  - `change-scope-tension-resolution` ("record the resolution" for every change);
  - `small-explicit-code-shaping` (a recorded checklist);
  - `five-paradigm-structural-intervention`.
- Tactics: `secure-design-checklist` ("A blank entry is never acceptable").
- QA directives:
  - QA_001: a multiset/regex algorithm in directive prose. It cites "after Step 3 only" ✔, but no
    Step 3 exists.
  - QA_001: "an honest `measured: no` is a FAIL".
  - QA_002: seven mandatory defect fields "with no partial-credit reading".

### 2.4 Clarity

- **DIRECTIVE_034 is correct but hard to read.** One integrity rule runs to about 250 words, with
  nested exceptions and labels. Its validation criteria restate the rules. The content is the best
  testing doctrine in the packs, and it deserves a plainer statement.
- **Similar density elsewhere.** DIRECTIVE_055 (28 lines, with sentences truncated across
  sub-rules) and DIRECTIVE_046 are equally dense. Spreading 046's intent over numbered properties
  (1)–(3) inside prose makes it hard to cite.
- **"split-brain" means two things.** In `tactics/analysis/split-brain-authority-detection` it is
  distributed authority (epochs and fencing). In `canonical-source-unification` and DIRECTIVE_044
  it is duplicated surfaces. It needs a glossary entry or a rename.
- **Dangling cross-reference.** Four profiles (ivan, pedro, alphonso, daphne) say "(mirrors Rule 3's
  missing-command remedy)", a reference that no longer resolves.
- **Stale version headers.** The step prompts carry "**Version**: 0.11.0+/0.12.0+" headers.
  The root `AGENTS.md` orientation block says "Spec Kitty v3.2.5", while the repository is stamped
  3.10.0 / 5.10.0.

## 3. Candidates for consolidation or retirement

### 3.1 Activation and presets (Charter-relevant)

- **`default`** activates everything: "Every built-in artifact is effective" ✔. Everything in force
  for every adopter includes:
  - DIRECTIVE_039 (situational by its own text);
  - DIRECTIVE_055, the Build Identity Contract, a product-family API contract with exact field
    names, endpoints and collector envelopes;
  - DIRECTIVE_035 and the Spec Kitty-maintainer material in §3.4.
- **`minimal`** activates DIRECTIVE_001, 010, 024, 028 and 030 ✔. It does not activate 056, which
  claims to prevail over other doctrine, nor 050 (credentials) or 051 (supply chain). A minimal
  baseline that includes the tooling-record directive but not the credential directive looks
  miscalibrated.
- **Recommendation.** Move DIRECTIVE_055 to an opt-in pack, and DIRECTIVE_039 to an opt-in pack or
  persona. Reconsider what `minimal` holds. In Charter terms, these are *recommendations*. Applying
  them silently through a default is the confusion of *recommendation* with *default* that Wayfinder
  `terms-and-boundaries.md` warns against.

### 3.2 Overlapping directives

| Group | Overlap | Suggested direction |
| --- | --- | --- |
| DIRECTIVE_040, 043, 052 (+ `durable-fix-investigation`, `defect-class-construction-gate`, `five-paradigm-*`) | Three framings of "a recurring defect class needs a structural response": the diagnosis depth (052), the mechanism (043) and the ceremony (040). | One directive on purpose and diagnosis, with the mechanisms and the five-paradigm method left as optional tactics. |
| DIRECTIVE_001, 031 | Both forbid shared mutable state across boundaries ✔ and require explicit interfaces. | 031 is the DDD specialisation. Make 001 the general rule and cite it from 031. |
| DIRECTIVE_024, 025, `RECONCILE_CHANGE_SCOPE_TENSIONS`, plus `change-apply-smallest-viable-diff`, `keep-change-local`, `touched-area-cleanup`, `change-scope-tension-resolution`, `tidy-first-campsite-clean` | Seven artefacts on change size. One directive exists only to arbitrate between the others ("by design they are not fully compatible" ✔). | This is the compensating mechanism 056's complexity rule warns about. One change-scope directive with explicit allowances, and one procedure. |
| DIRECTIVE_046, `readable-pr-preparation`, `clean-linear-commit-history` | 046 requires linear, rebased, compacted history. | That is a team *preference* (squash-merge teams have no need for it). The tactic is valuable. Compaction may also erase the development sequence that DIRECTIVE_034 asks to be reported; keep that sequence in the PR body. |
| DIRECTIVE_033 | Bans `git add -A` / `git add .` ✔, which is a mechanism. The guarantee is that only deliverables are staged, and a pre-commit diff review already provides it. | Restate it as the guarantee. |

### 3.3 Restated rules (single authoritative representation)

- Directive text is paraphrased in one-to-one procedures:
  - 024 ↔ `keep-change-local`
  - 033 ↔ targeted staging
  - 029 ↔ agent commit signing
  - 049 ↔ `agent-self-declaration`, which has already drifted (§2.1).
- DIRECTIVE_051 wording is paraphrased about 40 times, across 9 profiles and 7 mission files.
- The "Issue-Matrix Approval Heads-Up" appears in specify, plan, tasks and analyze.
- The "Governance Payload Contract" appears in both implement and review.
- `review.prompt.md` duplicates `review.guidelines.md`, and `implement.prompt.md` duplicates
  `implement.guidelines.md`.
- Tactic clusters that say the same thing:
  - gate verification: `quality-gate-verification`, `test-and-typecheck-gate-run`,
    `work-package-completion-validation`;
  - bug reproduction: `red-first-bug-reproduction`, `test-first-bug-fixing`,
    `durable-fix-investigation`, `disciplined-defect-diagnosis`;
  - black-box testing: tactic and procedure;
  - over-mocking: `observable-contract-test-authoring`, `unfake-an-over-mocked-test`,
    `function-over-form-testing`;
  - test level: `testing-select-appropriate-level`, `test-boundaries-by-responsibility`,
    `test-pyramid-progression`.
- Anti-pattern clusters:
  - implementation leakage (foundation, writing, planning-analysis);
  - mocking (4, which should hang off 054);
  - global mutable state (refactoring, go, testing);
  - writing audience (4);
  - fact drift (3);
  - action items (2, plus the directive);
  - triage-as-verdict (4);
  - rubber-stamping (qa, testing).
- `internal/anti_patterns/tests-for-the-sake-of-tests` is now covered by DIRECTIVE_056.

### 3.4 Content outside its context

- **Spec Kitty process content in general packs.** It belongs in a Spec Kitty-workflow pack or in
  `internal`.
  - Foundation directives: 044 ("No agent may copy a spec … from kitty-specs/" ✔), 045, 053.
  - Foundation tactics and procedures: `lane-recovery`, `op-or-mission-*`,
    `post-merge-arch-gate-adjudication`, `wp-prompt-readiness-review`, `ownership-map-leeway`.
  - Foundation toolguides: `execution-lanes`, `powershell-syntax`.
  - Foundation anti-patterns: the lane base, activity log, squad-as-gate and casting entries.
  - Testing: `keep-the-wp-nfr-label-on-a-promoted-test`.
  - Issue numbers in prompts ("issue #765", "#3469").
  - `review.prompt.md`'s hard-coded `docs/adr/4.x/`.
- **Tool- or team-specific content.**
  - `pr-agent-worktree-isolation`, tied to one agent harness and bundled with an unrelated rule.
  - SonarCloud named in general tactics.
  - The meeting-minutes pipeline (`MINUTES_STAND_ALONE`, `ACTION_ITEM_ATTRIBUTION`, minutes-mahad
    and three pipeline anti-patterns), scoped to one agent in a general writing pack.
- **Procedure-local notes filed as general anti-patterns.**
  - `planning-analysis/anti_patterns/substituting-triage-for-deeper-investigation` ("This
    procedure… issue #665/#666").
  - `internal/anti_patterns/restating-report-writing-here`.
- **House vocabulary in general examples.** Teaching examples in general packs use WP, lane and
  `spec-kitty doctor` as their example domain: the event-driven pack,
  `writing/styleguides/plain-language` and `chain-of-responsibility-rule-pipeline`. This is
  acceptable, but it reads as house vocabulary.

### 3.5 Smaller corrections

- `python/styleguides/python-conventions`: "f-strings only … no %-formatting" ignores lazy
  logging arguments.
- `drupal/styleguides/drupal-security-performance`: the accessCheck rule appears twice.
- `java/anti_patterns/jqwik-as-a-test-dependency`: an upstream claim tied to a particular version,
  with no date it was verified.
- `minutes-mahad.agent.yaml`: operational numbers ("14 words", "80,000 characters") belong in the
  styleguide, not in the profile.

## 4. Limitations of the format and software (kept apart)

These are not content defects. They make the content defects above easier to introduce and
harder to detect.

- **No force field outside directives.** Tactics, procedures, styleguides, toolguides, profiles
  and mission prompts have no field for force. Force lives in prose, and advisory guidance hardens
  into gates there unseen (§2.1, §2.3).
- **The Charter has no carrier for a preference.** This matches Wayfinder `terms-and-boundaries.md`
  ("Preference … None. Presets carry no settings"). Authors who want to express a team preference
  have only a directive to put it in, and the schema then forces them to pick an enforcement
  level. That is likely the root cause of several §2.1 findings.
- **No applicability field.** Nothing marks an artefact as product-, harness- or tool-specific
  ("applies to Spec Kitty Missions"). Applicability is either prose that activation ignores
  (DIRECTIVE_039), or missing.
- **Allowances are optional on `required`.** The schema requires allowances only on
  `lenient-adherence`. An authoring check that asks a `required` directive to justify having no
  allowances would surface the miscalibration in §2.1.
- **`exit_condition` invites recorded artefacts.** The field is required on procedures and nudges
  authors to phrase outcomes as "a record exists".
- **Anti-patterns have no remedy field.** `good_example` is optional, and 131 of 265 anti-patterns
  lack one. The severity scale (`breaking`/`severe`/`smell`) is not defined in-pack, and 142 of 265
  are `severe`, which looks inflated.
- **Mixed identifier schemes.** `DIRECTIVE_0xx` numbers are spread across packs (spdd 038,
  writing 042/047), alongside `QA_00x`, `EVD_00x` and bare slugs. IDs are also kept after the
  content they name has changed (`tdd-red-green-refactor` no longer includes refactoring in its
  loop).
- **056's precedence clause hides contradictions.** 056 says "Where other doctrine contradicts it,
  this directive prevails" ✔. That resolves conflicts at runtime, but it leaves contradicting text
  in place (§2.2), which works against 056's own "single authoritative representation" rule. The
  clause is a sensible bridge, but the contradictions still need folding.

## 5. Bearing on Charter and Wayfinder work

- **Kinds of statement.** The packs show the cost of having no preference carrier (§4). Candidates
  to re-home if a preference or value carrier appears:
  - preferences: DIRECTIVE_046, 033, CAVE_001, and parts of 039 and `ACTION_ITEM_ATTRIBUTION`;
  - values and persona content: 039.
- **Recommendation versus default.** `default` activates the whole built-in offering (§3.1). That
  is the "recommendation silently applied becomes a decision" confusion, at pack scale.
- **Self-description.** Pack READMEs could carry applicability ("for Spec Kitty Mission workflows",
  "for teams that rebase") once a field exists. Today that information is missing or in prose.
- **No material conflict found between repository and Wayfinder guidance.** One note: this
  repository's `AGENTS.md` makes `spec-kitty dispatch` mandatory for "spec kitty …" requests,
  whereas Wayfinder prescribes no workflow. They govern different repositories and different
  triggers, so this review records the difference without choosing.

## Suggested order of work

1. Fix the verified contradictions in the mission prompts and templates (§2.2): the plan omitting
   tests, and the rejection lane. These cost little, and adopters meet them on every Mission.
2. Re-calibrate default force and allowances on DIRECTIVE_032, 039, 028, 052, QA_005 and QA_006,
   and move DIRECTIVE_055 and 039 out of the default activation (§2.1, §3.1).
3. Fold the coverage, mutation and TDD-dogma residues into the DIRECTIVE_034/056 line (§2.2).
4. Consolidate the change-scope and recurring-defect clusters (§3.2).
5. Replace paraphrases with pointers (§3.3).
6. Relocate the Spec Kitty-specific content (§3.4) once a home is agreed.
