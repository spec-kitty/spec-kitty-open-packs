---
work_package_id: WP03
title: Gate, pin and real-jar tests at charter main
dependencies:
- WP02
requirement_refs:
- FR-004
- FR-005
- FR-006
- FR-007
- FR-008
- FR-009
- FR-010
- NFR-001
- NFR-002
- NFR-004
- SC-001
- SC-002
- SC-004
- C-002
- C-003
planning_base_branch: feat/pack-doctor-charter-main
merge_target_branch: feat/pack-doctor-charter-main
branch_strategy: Planning artifacts for this mission were generated on feat/pack-doctor-charter-main. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/pack-doctor-charter-main unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-pack-doctor-charter-main-01M8M3MJ
base_commit: ab32809e587c7cdbb117ef22b65240d1511339a1
created_at: '2026-12-01T17:26:54.114596+00:00'
subtasks:
- T009
- T010
- T011
- T012
- T013
- T014
- T015
phase: Phase 2 - Move the gate to charter main
agent: claude
history:
- at: '2026-12-01T16:29:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: python-pedro
authoritative_surface: scripts/ci/charter_pack_doctor.py
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- scripts/ci/charter_pack_doctor.py
- tests/ci/test_charter_pack_doctor.py
- charter.lock.yaml
- .github/workflows/validate-packs.yml
role: implementer
tags: []
task_type: implement
---

# Work Package Prompt: WP03 - Gate, pin and real-jar tests at charter main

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

This WP moves the lock to charter `main` `acb4b140` and makes the gate judge the five-check PackDoctorReport fail-closed. It also makes the real-jar suite (`RealPackDoctor`) test charter main's actual answers, including the proofs that let WP04 delete the Python rules.

Requirements: FR-004, FR-005, FR-006, plus the real-jar halves of FR-007, FR-008, FR-009 and FR-010. US1 scenarios 1--5; US4 scenarios 1--7; NFR-001, NFR-002 and NFR-004.

**Done when:**
- `charter.lock.yaml` pins `commit: acb4b140b0a69172556ad168fe66f54be82297d5`, with empty release keys.
- `python3 scripts/ci/charter_pack_doctor.py --jar <acb4b140 pack-doctor>` exits 0 over the full set, listing five checks.
- `PACK_DOCTOR_JAR=<that jar> python3 -m unittest tests.ci.test_charter_pack_doctor.RealPackDoctor` is OK.
- `charter_service_check.py --jar <acb4b140 service>` exits 0.
- `python3 -m unittest discover -s tests/ci -v` fails **exactly** the set WP02 recorded in `measurements/ic03-charter-main.md` (step T007.5), compared **by name**: the same test ids and the same `subTest` paths, not only the same count. The prediction is `ClassifierConformance`, 18 of 100 cases. WP04 clears them.
  - If your failing set differs from WP02's list in any way, stop and report it. Do not touch `validate_pack_schemas.py` or its tests to make it match; WP04 owns them.
- `bash scripts/ci/validate-packs.sh` is in the state WP02 recorded under `acb4b140`'s contract.
- `charter_pin.py apply` leaves every pack unchanged (NFR-004). Keep its per-pack `unchanged` lines.
- `git diff f608be11 -- tests/fixtures/invalid` is empty (C-009, SC-002).

## Context & Constraints

- **Read:**
  - plan.md (IC-02b, IC-04 and IC-05; the real-jar parts);
  - research.md (R3, R6, R7);
  - data-model.md (the PackDoctorReport table, and the rules retired and their replacements);
  - `measurements/ic03-charter-main.md` (WP02: the cross-closure answer, the REFERENCES-refused `checks`, and the expected failing set). If your lane worktree does not have it, read it with `git show kitty/mission-pack-doctor-charter-main-01M8M3MJ:kitty-specs/pack-doctor-charter-main-01M8M3MJ/measurements/ic03-charter-main.md`.
- **Ownership:** this WP owns `charter_pack_doctor.py`, `test_charter_pack_doctor.py`, `charter.lock.yaml` and `validate-packs.yml`.
  - `charter_pin.py apply` also re-derives `packs/*/pack-manifest.yaml`, `packs/*.source.yaml` and `docs/packs/*.md`. **They are expected unchanged** after #361. If any changes, stop and report.
  - Do **not** touch `validate_pack_schemas.py` or its tests; WP04 owns them.
- **Ownership rules from the post-plan squad:**
  - This WP gives the profile-reference real-jar test its **final table shape**.
  - Everything it adds to that table is a row.
  - The tests' expected check list stays a **literal**, never derived from `gate.CHECKS`.
- **Environment:** `_JAVA_OPTIONS= env -u GITHUB_TOKEN`, with `LC_ALL=C.UTF-8` for pack-doctor. Build the `acb4b140` jars with `scripts/ci/charter_pack_doctor_jar.sh`, once the lock names `acb4b140`, or reuse WP02's recorded jars and verify their sha256.

## Branch Strategy

- **Planning base and merge target:** `feat/pack-doctor-charter-main`. Use the lane from `lanes.json`; WP04 follows in the same lane.
- **Signing:** sign every commit.

## Subtasks & Detailed Guidance

### Subtask T009 - Gate faults by kind; the pinned `skipped` enum

Do this first, at the old pin, and keep the suite green before moving the lock.

1. In `charter_pack_doctor.py::report_faults` and `::judge_set`, split today's merged message ("are not a subset of ... in that order") into three faults:
   - **unknown:** "the report lists check X, which the charter does not define";
   - **order:** "the report's checks are out of the charter's order: ...";
   - **missing:** for the full set, "pack-doctor did not run Y".

   When `problems` is non-empty, word the missing-check line as a consequence ("not run, because ..."), not a second fault.
   - The rule applies to a report that is out of order **and** holds a name the charter does not define: both faults are named, each once.
2. `skipped[].check`: fail closed on a name outside the pinned enum, which at `f6f21e4c` is `CLOSURE, REFERENCES`. Keep it as a constant, `SKIPPABLE`.
3. **Tests** (in the stub classes `JudgeTheSet` and `JudgeAnInvalidFixture`):
   - the unknown-name case uses a name other than RELATIONS, such as `"NONSENSE"`;
   - misorder is asserted by the **order** message, and `assertNotIn` the unknown-check message (US1 scenario 3: "names the order, not an unknown check");
   - missing is asserted for the full set;
   - with `problems` non-empty and a check missing, the "not run, because ..." wording is asserted, and no second fault is reported;
   - an unknown `skipped[].check` is refused.

### Subtask T010 - Move the pin

1. `python3 scripts/ci/charter_pin.py apply --commit acb4b140b0a69172556ad168fe66f54be82297d5`. Check that only `charter.lock.yaml` changes. The packs, digests and pages should be unchanged; keep `remediate`'s per-pack `unchanged` lines for the review record.
2. Lock comments: name the relations check ("each pack, the closure, the references, the relations and the round trip"), and cite the ruling (decision `01M8M3N7MQJD7118YGNTF0W5M2`, 2026-11-29).
3. Update the four-check prose:
   - `.github/workflows/validate-packs.yml`, around line 149 ("each pack, the closure, the references and the round trip") and around line 214 ("the closure of the set, the references over depends_on, and the round trip");
   - `validate-packs.yml` around line 150 ("the jar the pinned release ships": the pin is a commit, not a release);
   - `charter_pack_doctor.py`'s module docstring: the first paragraph's check list, and "ran all four checks" (around line 16).
4. **One jar build:** run `apply` with `CHARTER_WORK_DIR=<scratch>` so the jar it builds is reused by the gate run.

### Subtask T011 - RELATIONS in the gate

1. `CHECKS = ("PACK", "CLOSURE", "REFERENCES", "RELATIONS", "ROUND_TRIP")`. Set `SKIPPABLE` to `CLOSURE, REFERENCES, RELATIONS`.
2. The full set requires all five. An invalid fixture's run may list an ordered subset (US1 scenario 5): `unknown-dependency` gives `[PACK, CLOSURE, ROUND_TRIP]`.
3. **US1 scenario 5, the skipped variant:** a stub test where an invalid fixture's report lists RELATIONS in `skipped[]` (with an ordered subset in `checks`) is accepted.
4. The tests' `ALL_CHECKS` literal becomes the five names. So does the EndToEnd stand-in's own `checks` literal (`STUB`, around line 322); keep it a literal. Without it, `test_green_when_the_set_is_clean_and_every_invalid_fixture_is_refused_as_named` fails with "did not run RELATIONS". Re-run the stub tests: a four-check full-set report is now refused with "pack-doctor did not run RELATIONS".

### Subtask T012 - RealPackDoctor builders

1. Generalise `profiled(reference)` (around line 870; its profile template is inline) into `referencing(source, reference)`, where `source` is one of:
   - `directive-references`;
   - `collaboration.operating-procedures`;
   - `tactic-references`;
   - a DRG edge target.

   One `ARTIFACTS = {kind: (path, template)}` dict replaces the `DIRECTIVE` constant (around line 545) and the inline profile template. Fold the inline `edged` (around lines 919--927) into it.
2. Add a `level` parameter to `pack()` (around line 640), for the re-declared-id tripwire, and a `parent_pack` parameter, for US4 scenario 2 (a pack reached only through `parent_pack`).
3. Keep `judge`, `assert_clean` and `assert_refused`. `judge` asserts `checks == ALL_CHECKS` by default. Add an `expected_checks` argument when WP02 recorded a different shape: after a REFERENCES refusal, and after a PACK refusal (the short-code rows of T014.2). The value is WP02's recorded literal. Do not add a second judge.

### Subtask T013 - The profile-reference table: shape and flips

Turn `test_pack_doctor_does_not_yet_judge_agent_profile_references` into `test_agent_profile_references_are_judged_by_pack_doctor` (keep a comment naming the old test). Keep the old test's "not-a-list" control as a row of the new table. Rewrite the section header above `profiled` (around line 868, "profile_reference_violations: kept (WP10 finding)") and the test's comment (around line 887) for the end state: pack-doctor judges these references, and the Python rule is gone after WP04. No comment in this file may name a symbol WP04 deletes as live code. It is one table of `(source, reference, expected)`, driven through `referencing`, with **one clean run per source** (every correct form on one profile) as the same-fixture positive control. Flip the 5 existing directive-reference rows to charter main's answers:
- held only by another pack of the closure → `pack_reference_unqualified`;
- a pack outside the writer's `depends_on` closure → `pack_reference_pack_missing` (include a pack reached only through `parent_pack`, per US4 scenario 2);
- the named pack does not hold it → `pack_reference_artifact_missing`;
- `held-by-no-pack` (`NOWHERE_001`) → accepted;
- `own-pack-qualifier` (`top::T_001`) → accepted.

### Subtask T014 - Appended rows: proofs and pins

Append rows. Do not restructure.
1. The three refusals of T013, also on `collaboration.operating-procedures` and on `tactic-references` (US4 scenario 4).
2. Short codes: `003` and `base::003` → `artifact_schema_error` (FR-009). Assert it as the not-a-list row does: problem `validation_failed`, holding the violation `artifact_schema_error` at `agent_profiles/<file>#/directive-references/<n>/code`. `assert_refused` matches the problem code, so do not pass `artifact_schema_error` as that code. The fixture has no `foundation` pack, so `base::003` stands in for the form.
3. FR-008, citing spec-kitty/spec-kitty-charter#685: add a sibling `base::B_404` to the two acceptance rows' profiles. They then expect `assert_refused(pack_reference_artifact_missing, <the sibling's pointer>)`: exactly one problem, the sibling's, which shows the acceptance. **Passing the sibling's pointer is mandatory.** Without it, one problem holding two violations (the sibling and the reference under test) would also pass.
4. FR-010:
   - **Within one closure:** a `specializes_from` cycle → RELATIONS `specialization_cycle`, with a positive control (the same fixture without the closing edge passes).
   - **Cross-closure:** the answer WP02 recorded, with **bare** endpoints, asserting RELATIONS is in `checks`, citing #685.

### Subtask T015 - Tripwires and the other old-pin tests

1. Every remaining house rule has a tripwire (`judge`, then `assert_clean`, showing pack-doctor leaves it to open-packs). Existing:
   - the C38 slot (`test_an_undeclared_prompt_slot_is_left_to_open_packs`);
   - `unlisted_nodes`;
   - the missing manifest.

   Add one table, `test_house_rules_are_left_to_open_packs`, of `(name, builder)` rows, each judged and then `assert_clean`:
   - **Re-declared id at another level:** two packs at different `pack(level=...)` that declare the same directive id.
   - **Bare DRG endpoint no pack resolves (DIV-007):** an edge to `directive:NOWHERE`.

   The existing three tripwires may stay where they are; name them in a comment above the table, so the five house rules are listed in one place.
2. Re-measure every other real-jar test that pinned an old-pin answer, and flip or keep it with the new answer. Delete none without a replacement. Update `test_a_stray_note...`'s comment ("#631 is in f6f21e4c") to the new pin.

## Definition of Done

- [ ] The lock is at `acb4b140`, with the comments updated. `apply` changed nothing else.
- [ ] Gate faults are split by kind. `skipped` is at the pinned enum. RELATIONS is required for the full set.
- [ ] RealPackDoctor is OK at `acb4b140`, with every proof and pin listed above present.
- [ ] `tests/ci`'s failing set equals WP02's recorded list, by name.
- [ ] `git diff f608be11 -- tests/fixtures/invalid` is empty.
- [ ] The gate and the service check are green at `acb4b140`.
- [ ] Every commit is signed.

## Risks & Mitigations

- **Atomicity with WP04:** the expected red is named exactly. WP04 follows in the same lane.
- **`judge` too strict after a refusal:** use WP02's recorded shape.

## Review Guidance

- The reviewer runs the gate, RealPackDoctor, the service check and `tests/ci` at `acb4b140`. The reviewer diffs the failing set against WP02's list by name.
- The reviewer writes `measurements/ic04-pin.md`: the commands and outputs, the failing-set diff (expected empty), the `apply` `unchanged` lines, and the `tests/fixtures/invalid` diff. The orchestrator commits it on the Mission branch.
- The reviewer mutation-checks a sample:
  - reverting `CHECKS` turns the full-set test red;
  - removing a sibling makes an FR-008 row fail.
- The reviewer confirms no test was deleted without a replacement: diff the test names.

## Progress & Status

Implement: `spec-kitty agent action implement WP03 --agent claude --mission pack-doctor-charter-main-01M8M3MJ`.
