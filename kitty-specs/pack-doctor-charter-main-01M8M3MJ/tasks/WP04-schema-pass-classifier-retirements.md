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
- NFR-005
- SC-003
- SC-004
planning_base_branch: feat/pack-doctor-charter-main
merge_target_branch: feat/pack-doctor-charter-main
branch_strategy: Planning artifacts for this mission were generated on feat/pack-doctor-charter-main. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/pack-doctor-charter-main unless the human explicitly redirects the landing branch.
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
- `grep -nE "_reference_keys|PROFILE_REFERENCE_FIELDS|profile_references|profile_reference_violations|specialization_cycle_violations" scripts/` returns nothing.
- `bash scripts/ci/validate-packs.sh` exits 0, and `python3 scripts/ci/validate_pack_schemas.py --cross-pack …` runs exactly the 3 pooled house rules.
- The before-and-after classifier verdicts over this repository's packs and valid fixtures are recorded in the WP's history note, with any changed verdict explained (A-7). The evidence file was WP02's; do not modify it.

## Context & Constraints

- **Read:**
  - plan.md: IC-04's classifier part and IC-05's deletion part, including the keep and delete lists;
  - research.md: R5, R6, R7;
  - `squads/post-plan.md`: C1–C10, B3, A5.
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

Rewrite the `classify` comment (around lines 693–695) for the end state. Its users are `unlisted_nodes` and the bare-endpoint rule (both via `held_artifacts`), plus `charter_service_check.py`'s `file_not_held` policy.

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

   Derive each expected verdict from the charter's changelog text.
3. Retire the hand-written `classify` assertions (around lines 491–566), each one a conformance case covers. Re-derive the rest from the rules, with a comment. The pin's cases are the only oracle (A5).
4. **Record** the before-and-after verdicts over every file in `packs/` and `tests/fixtures/valid/`.

### Subtask T018 - Delete the profile-reference rule

Delete these symbols, and their call from `cross_pack_violations`:
- `profile_reference_violations`
- `PROFILE_REFERENCE_FIELDS`
- `_reference_keys`
- `profile_references`

Delete their own tests:
- the profile-reference tests in `CompositionChecks`, around lines 959, 984, 996, 1004, 1021 and 1043;
- the `profile_file` helper.

No profile-reference parser remains, so FR-009's kind-infix clause has nothing to apply to.

### Subtask T019 - Delete the specialization-cycle rule; trim the house-rule test

1. Delete `specialization_cycle_violations` and its comment.
2. Delete `test_a_specializes_from_cycle_among_agent_profiles_is_named_in_order` and `test_a_long_specialization_chain_does_not_exhaust_the_recursion_limit`.
3. In `test_cross_pack_runs_every_house_rule`, delete the `"specializes_from cycle among agent profiles: a -> b -> a"` row and the `"bare tactic reference 'nowhere-held' …"` row. Also delete the profile fixture and the `a<->b` `specializes_from` edges that only fed them.
4. **Optional:** replace the per-pack `held` index with one pooled `known` set, if you are rewriting those lines anyway.

### Subtask T020 - The help and the docstring

The `--cross-pack` help in `main` and the `cross_pack_violations` docstring list **exactly** the 3 rules it runs, each with its ruling. Remove the comments that named the retired test. Do not touch `validate-packs.sh`; WP05 owns it.

## Definition of Done

- [ ] `tests/ci` passes in full, and `validate-packs.sh` exits 0, at `acb4b140`.
- [ ] The grep for the deleted symbols is empty.
- [ ] The classifier before-and-after verdicts are recorded, with changes explained.
- [ ] `ClassifierConformance` asserts at least 100 cases, and has the 7 house cases.
- [ ] Every commit is signed.

## Risks & Mitigations

- **Over-deletion:** the keep list above is binding. `prompt_fragment_composition_violations` uses `split_qualifier`.
- **Classifier drift on this repository's files:** the recorded comparison shows it.

## Review Guidance

- The reviewer runs `tests/ci` and `validate-packs.sh`, and the grep.
- The reviewer checks each deleted rule against WP03's real-jar proof.
- The reviewer mutates one ported precedence step and confirms a conformance case fails.

## Progress & Status

Implement: `spec-kitty agent action implement WP04 --agent claude --mission pack-doctor-charter-main-01M8M3MJ`.
