---
work_package_id: WP04
title: 'Schema pass at charter main: classifier and retirements'
dependencies:
- WP03
requirement_refs:
- FR-007
- FR-009
- FR-010
- FR-011
- FR-012
- NFR-005
- SC-004
- C-003
planning_base_branch: feat/pack-doctor-charter-main
merge_target_branch: feat/pack-doctor-charter-main
branch_strategy: Planning artifacts for this mission were generated on feat/pack-doctor-charter-main. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/pack-doctor-charter-main unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-pack-doctor-charter-main-01M8M3MJ
base_commit: 2111b72a59f45e6ac7aeb263ce85e06c87867f7b
created_at: '2026-12-01T18:09:46.883370+00:00'
subtasks:
- T016
- T017
- T018
- T019
- T020
phase: Phase 3 - Schema pass and retirements
agent: claude
history:
- at: '2026-12-01T16:29:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: python-pedro
authoritative_surface: scripts/ci/validate_pack_schemas.py
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- scripts/ci/validate_pack_schemas.py
- tests/ci/test_validate_pack_schemas.py
role: implementer
tags: []
task_type: implement
---

# Work Package Prompt: WP04 - Schema pass at charter main: classifier and retirements

## ⚡ Do This First: Load Agent Profile

Use the `/spk-charter-profile-load` skill to load an agent profile for the role below, and behave according to its guidance before parsing the rest of this prompt. If your host cannot run skills, run `spec-kitty agent profile show <profile-id>` and apply the profile it prints.

- **Role**: `implementer`
- **Profile override**: `python-pedro`
- **Agent/tool**: `claude`

---

## IMPORTANT: Review Feedback

Check `review_ref` with `spec-kitty agent tasks status --mission pack-doctor-charter-main-01M8M3MJ`. Address every item.

---

## Objectives & Success Criteria

At the pin WP03 set, the Python classifier mirror matches charter main on all 100 conformance cases (FR-011, NFR-005, US5). No Python copy remains of a charter-judged rule, nor of a house rule the operator ruled away (FR-007, FR-009, FR-010, US4, C-003).

**Done when:**
- `python3 -m unittest discover -s tests/ci` passes **in full** at `acb4b140`. WP03's expected `ClassifierConformance` red is cleared.
- The retired-name grep returns nothing:
  `git grep -nE "_reference_keys|PROFILE_REFERENCE_FIELDS|\bprofile_references\b|profile_reference_violations|specialization_cycle_violations|profile_file|specializes_from cycle among|until pack-doctor judges|WP10 finding|def test_pack_doctor_does_not_yet_judge" -- scripts/ tests/ci/` (`git grep` skips the `__pycache__` files that a plain grep reports as binary matches). The pattern spares two names WP03 keeps on purpose: `test_agent_profile_references_are_judged_by_pack_doctor` (hence `\bprofile_references\b`) and its "Formerly test_pack_doctor_does_not_yet_judge_…" comment (hence `def test_…`). WP03's review measured both.
- `bash scripts/ci/validate-packs.sh` exits 0, and `python3 scripts/ci/validate_pack_schemas.py --cross-pack ...` runs exactly the 3 pooled house rules.
- The before-and-after classifier verdicts over this repository's packs and valid fixtures are produced by a script you keep in your scratch directory, with any changed verdict explained (A-7). Put the script and the summary in the WP's history note. Your reviewer re-runs it and writes `measurements/ic05-retire.md`. Do not write under `kitty-specs/`; this is a code WP.

## Context & Constraints

- **Read:**
  - plan.md: IC-04's classifier part and IC-05's deletion part, including the keep and delete lists;
  - research.md: R5, R6, R7;
  - `squads/post-plan.md`: C1--C10, B3, A5.
- **The proofs are already in place.** WP03 added real-jar proofs for every deletion here. Check they exist before deleting (C-003).
- **Keep:** `split_qualifier`, `graph_edges`, `held_artifacts`, `cross_pack_violations` and `--cross-pack`. They serve the three pooled house rules: the re-declared id, the DIV-007 bare endpoint and the C38 slot.
- **Environment:** `_JAVA_OPTIONS= env -u GITHUB_TOKEN`.

## Branch Strategy

- **Planning base and merge target:** `feat/pack-doctor-charter-main`. Use the same lane as WP03.
- **Signing:** sign every commit.

## Subtasks & Detailed Guidance

### Subtask T016 - Port `classify` to #661 (steps 3, 5, 6)

Read the header of `classifier-cases.yaml` at the pin (charter `contracts/packs/conformance/classifier-cases.yaml` at `acb4b140`). Port its precedence into `classify`, using the existing `_exact(folded=True)`.

- **Step 3: run steps 1 and 2 again in lower case**, with precedence:
  - an exclusion wins, unless a `files` rule mapped the path;
  - `retired` wins over a written `files` or `payloads` match;
  - `files` wins over `payloads`, exclusions or another `files` rule.
- **Step 5:** a path no rule takes as written, whose lower-cased run ends at a `retired` rule, is `retired` under it.
- **Step 6:** the `ignored` exception is keyed to "the lower-cased run makes it `mapped`".

Rewrite the `classify` comment (around lines 693--695) for the end state. Its users are:
- `unlisted_nodes` and the bare-endpoint rule (both via `held_artifacts`);
- `validate_pack` (the schema pick), `declared_nodes`, `companion_claims` and `missing_references`;
- `charter_service_check.py`'s `file_not_held` policy.

Some hand-written assertions on synthetic contracts turn red with this port (for example `("p/Missions/README.md", "ignored")` becomes `excluded` under step 3). Land T016 and T017.3 in one commit, so no commit of the lane is red.

### Subtask T017 - Conformance test, house cases, the single oracle

1. `ClassifierConformance`: assert `len(cases) >= 100` at the pin, replacing today's `> 50`. Match `expect` and `rule` on every case.
2. Add the 7 changelog paths as house cases, citing the charter's packs changelog (#661):
   - `core/Mission_Types/a.directive.yaml`
   - `core/Missions/mission-steps/a.skill.yaml`
   - `core/glossaries/x.Glossary-Pack.yaml`
   - `core/templates/.A.Tactic.yaml`
   - `core/missions/plan/.A.Tactic.yaml`
   - `core/missions/plan/steps/.X.Prompt.md`
   - `core/missions/plan/templates/Plan-Field-Declaration.yaml`

   Each expected `(expect, rule)` is fixed below, before the port. Do not change one to make the port pass; if you believe one is wrong, stop and report it.

   Derived from the charter's packs changelog at `acb4b140` (the #661 entry) and the rules of `file-kinds.yaml` at that commit:

   | Path | expect | rule | kind (when mapped) | Changelog line |
   |---|---|---|---|---|
   | `core/Mission_Types/a.directive.yaml` | `retired` | `*/mission_types/*.yaml` | | "A file a `files` rule maps under a retired directory spelled in another letter case was read as its kind; it is refused as retired" |
   | `core/Missions/mission-steps/a.skill.yaml` | `retired` | `*/missions/mission-steps/**/*` | | the same line |
   | `core/glossaries/x.Glossary-Pack.yaml` | `retired` | `**/*.glossary-pack.yaml` | | "`core/glossaries/x.Glossary-Pack.yaml` ... were unmodelled; they are refused as retired under their family's rule" |
   | `core/templates/.A.Tactic.yaml` | `mapped` | `**/*.tactic.yaml` | `tactic`, `schemas/tactic.schema.json`, `yaml` | "... were excluded as hidden files; they are judged as their kind" |
   | `core/missions/plan/.A.Tactic.yaml` | `mapped` | `**/*.tactic.yaml` | `tactic`, `schemas/tactic.schema.json`, `yaml` | the same line |
   | `core/missions/plan/steps/.X.Prompt.md` | `mapped` | `*/missions/*/steps/*.prompt.md` | `mission-step-prompt`, `schemas/mission-step-prompt.schema.json`, `markdown` | the same line |
   | `core/missions/plan/templates/Plan-Field-Declaration.yaml` | `excluded` | `**/templates/plan-field-declaration.yaml` | | "were `template` or `asset-payload` payloads, held as bytes; they are excluded under their exclusion" |

   Each house case asserts `expect`, `rule` and, when mapped, `kind`, `schema` and `content_form`, and cites `contracts/packs/CHANGELOG.md` at `acb4b140` (#661).
3. Retire the hand-written `classify` assertions (around lines 491--566).
   - Each assertion whose path and verdict a conformance case covers is deleted.
   - Each remaining assertion tests a synthetic contract the test builds, not the charter's rules. Keep it only if it tests something the cases do not (for example, the function's handling of an empty contract). Give it a comment naming what it tests and why no case covers it.
   - List each assertion with "deleted, covered by case <path>" or "kept, because ..." in the history note.

   The pin's cases are the only oracle for the charter's rules (A5).
4. **Record** the before-and-after verdicts over every file in `packs/` and `tests/fixtures/valid/`: the old `classify` (from `git show <lane base>:scripts/ci/validate_pack_schemas.py`) against the new, under `acb4b140`'s contract.

### Subtask T018 - Delete the profile-reference rule

Delete these symbols, and their call from `cross_pack_violations`:
- `profile_reference_violations`
- `PROFILE_REFERENCE_FIELDS`
- `_reference_keys`
- `profile_references`

Delete their own tests:
- the profile-reference tests in `CompositionChecks`, around lines 959, 984, 996, 1004, 1021 and 1043;
- the `profile_file` helper;
- the `CompositionChecks` class docstring's mention of agent-profile references.

No profile-reference parser remains, so FR-009's kind-infix clause has nothing to apply to. In the history note, list the reference parsers that remain (`split_qualifier`, the DRG endpoint parse in `graph_edges`) and show each keeps a `kind:` infix intact.

### Subtask T019 - Delete the specialization-cycle rule; trim the house-rule test

1. Delete `specialization_cycle_violations` and its comment.
2. Delete `test_a_specializes_from_cycle_among_agent_profiles_is_named_in_order` and `test_a_long_specialization_chain_does_not_exhaust_the_recursion_limit`.
3. In `test_cross_pack_runs_every_house_rule`, delete the `"specializes_from cycle among agent profiles: a -> b -> a"` row and the `"bare tactic reference 'nowhere-held' ..."` row. Also delete the profile fixture and the `a<->b` `specializes_from` edges that only fed them.
4. **Optional:** replace the per-pack `held` index with one pooled `known` set, if you are rewriting those lines anyway.

### Subtask T020 - The help and the docstring

The `--cross-pack` help in `main` and the `cross_pack_violations` docstring list **exactly** the 3 rules it runs, each with its ruling. Remove the comments that named the retired test. Do not touch `validate-packs.sh`; WP05 owns it.

## Definition of Done

- [ ] `tests/ci` passes in full, and `validate-packs.sh` exits 0, at `acb4b140`.
- [ ] The retired-name grep over `scripts/` and `tests/ci/` is empty.
- [ ] The classifier before-and-after verdicts are in the history note, with changes explained, and the reviewer has written `measurements/ic05-retire.md`.
- [ ] `ClassifierConformance` asserts at least 100 cases, and has the 7 house cases.
- [ ] Every commit is signed.

## Risks & Mitigations

- **Over-deletion:** the keep list above is binding. `prompt_fragment_composition_violations` uses `split_qualifier`.
- **Classifier drift on this repository's files:** the recorded comparison shows it.

## Review Guidance

- The reviewer runs `tests/ci` and `validate-packs.sh`, and the grep.
- The reviewer checks each deleted rule against WP03's real-jar proof.
- The reviewer mutates one ported precedence step and confirms a conformance case fails.
- The reviewer writes `measurements/ic05-retire.md`, and the orchestrator commits it on the Mission branch. It holds:
  - the classifier before-and-after verdicts, re-run;
  - the reference parsers that remain (FR-009);
  - SC-006 item 4, with FR-006 and FR-007's evidence;
  - #348's four "Done when" bullets, each with its evidence.

## Progress & Status

Implement: `spec-kitty agent action implement WP04 --agent claude --mission pack-doctor-charter-main-01M8M3MJ`.
