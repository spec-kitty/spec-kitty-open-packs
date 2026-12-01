---
work_package_id: WP02
title: Measure what charter main newly judges
dependencies: []
requirement_refs:
- FR-001
- FR-002
- FR-003
- NFR-003
- SC-006
- C-004
- C-008
- C-010
- SC-003
planning_base_branch: feat/pack-doctor-charter-main
merge_target_branch: feat/pack-doctor-charter-main
branch_strategy: Planning artifacts for this mission were generated on feat/pack-doctor-charter-main. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/pack-doctor-charter-main unless the human explicitly redirects the landing branch.
subtasks:
- T005
- T006
- T007
- T008
phase: Phase 1 - Measure before the pin moves
agent: claude
history:
- at: '2026-12-01T16:29:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: researcher-robbie
authoritative_surface: kitty-specs/pack-doctor-charter-main-01M8M3MJ/measurements/
create_intent:
- kitty-specs/pack-doctor-charter-main-01M8M3MJ/measurements/ic01-pr361.md
- kitty-specs/pack-doctor-charter-main-01M8M3MJ/measurements/ic03-charter-main.md
execution_mode: planning_artifact
model: ''
owned_files:
- kitty-specs/pack-doctor-charter-main-01M8M3MJ/measurements/ic01-pr361.md
- kitty-specs/pack-doctor-charter-main-01M8M3MJ/measurements/ic03-charter-main.md
role: researcher
tags: []
task_type: implement
---

# Work Package Prompt: WP02 - Measure what charter main newly judges

## ⚡ Do This First: Load Agent Profile

Use the `/spk-charter-profile-load` skill to load an agent profile for the role below, and behave according to its guidance before parsing the rest of this prompt. If your host cannot run skills, run `spec-kitty agent profile show <profile-id>` and apply the profile it prints.

- **Role**: `researcher`
- **Profile override**: `researcher-robbie`
- **Agent/tool**: `claude`

---

## IMPORTANT: Review Feedback

Check `review_ref` with `spec-kitty agent tasks status --mission pack-doctor-charter-main-01M8M3MJ`. Address every item.

---

## Objectives & Success Criteria

This WP measures, for the first time, what charter `main` reports over the rewritten tree, and records it **before** the pin moves (FR-003, US3; assumptions A-1 to A-6; the SC-006 census).

Two new files land under `kitty-specs/pack-doctor-charter-main-01M8M3MJ/measurements/`:
- **`ic01-pr361.md`:** PR #361's evidence, copied with its commands and outputs.
- **`ic03-charter-main.md`:**
  - pack-doctor at `acb4b140` over the full set: its `checks`, `skipped`, problems by code, and **which roots RELATIONS judged**;
  - the service check at `acb4b140`;
  - the #356 census;
  - the charter's answer to a cross-closure `specializes_from` cycle;
  - the `checks` and `skipped` of a set that REFERENCES refuses;
  - an **owner** for every problem.

Each file names the jar commit, the command and the date for every result.

**C-004 stop:** this WP fixes nothing. If pack-doctor or the service reports **any** problem, stop, write it in the record with its owner, and report it so the operator can rule. A fix that would touch `packs/**` is always a stop. Do not fix by guess. This WP does not close while CLOSURE or REFERENCES reports any problem, because RELATIONS never judges a root whose closure failed REFERENCES (researcher B1).

## Context & Constraints

- **Read:**
  - spec.md (FR-003, US3, A-1 to A-6, SC-006);
  - plan.md (IC-03, "Jars before the pin moves");
  - data-model.md ("Measurement records");
  - research.md (R1, R3, R7).
- **The lane base carries PR #361**, merged at `2cc55025`. The profiles already use full ids.
- **The lock still pins `f6f21e4c`.** Do **not** edit `charter.lock.yaml`; WP03 moves the pin.
- **Environment:** run every Python and Java command with `_JAVA_OPTIONS= env -u GITHUB_TOKEN`, and run pack-doctor under `LC_ALL=C.UTF-8`.
- **A `planning_artifact` WP:** it owns only its two new files, `ic01-pr361.md` and `ic03-charter-main.md`; the bulk-edit gate allows additions. The other files under `measurements/` are written at the reviews of WP01, WP03 and WP04 (plan, IC map).

## Branch Strategy

- **Planning base and merge target:** `feat/pack-doctor-charter-main`. Use the lane worktree from `lanes.json`.
- **Signing:** sign every commit.

## Subtasks & Detailed Guidance

### Subtask T005 - Build the `acb4b140` jars; A-1 diff

1. Clone charter into a scratch directory outside the repository (for example `$TMPDIR/charter-acb4`): `git clone https://github.com/spec-kitty/spec-kitty-charter.git`, then `git checkout acb4b140b0a69172556ad168fe66f54be82297d5`.
2. Build `./gradlew :pack-doctor:packDoctorJar :deployable:bootJar`. These are the same tasks `scripts/ci/charter_pack_doctor_jar.sh` and the service-jar step use. Record each jar's path and sha256.
3. A-1: `git diff --stat 4a88dc66 acb4b140 -- contracts service/pack-doctor service/packs` must show no pack-facing change: only #677's files (the squad measured 2 on these paths; 4 over the whole repository). Record the output.

### Subtask T006 - `measurements/ic01-pr361.md`

Copy PR #361's evidence:
- NFR-003: 24 files, 101 values;
- the old-pin gate, RealPackDoctor, the service check, `validate-packs.sh` and the unittest suites, all green at `f6f21e4c`;
- charter main: 0 violations with five checks;
- `remediate` idempotent at both pins;
- `GET /offering` 500 before and all 20 packs composed after.

Re-run the cheap ones on the lane tree to confirm, and record each with its output:
- **NFR-003 and SC-003:** a YAML-load comparison of every `packs/*/agent_profiles/*.agent.yaml` and `tests/fixtures/valid/*/agent_profiles/*.agent.yaml` against `git show f608be11:<path>`. Walk both loaded trees, and list each changed value's path, old and new. Expect exactly 24 files and 101 values, each `[q::]NNN` → `[q::]DIRECTIVE_NNN`. Paste the script you ran into the record. Also record `grep -rnE "code: ['\"]?([a-z0-9-]+::)?[0-9]{3}['\"]?$" packs tests/fixtures/valid --include='*.agent.yaml'` (expected empty).
- **US2 scenario 2:** `bash scripts/ci/validate-packs.sh` at the old pin. Record the whole output, including the `--cross-pack` lines.

Link the PR and its review comment. This file carries US2 scenario 2's evidence.

### Subtask T007 - `measurements/ic03-charter-main.md`: pack-doctor and service

1. Run pack-doctor with the `acb4b140` jar: `java -jar <jar> validate --pack ... (every packs/*/ and tests/fixtures/valid/*/) --round-trip --full --report <scratch>/report.yaml`. Record:
   - the exit code;
   - `checks`;
   - `skipped`, which is absent when empty;
   - problems by code;
   - which roots RELATIONS judged. The report's `packs[]` holds only `name`, `level` and `path`, so infer it: a root is judged when its closure has no CLOSURE or REFERENCES problem. Say that it is inferred.

   The expected result (from #361's measurement) is exit 0, five checks, nothing skipped, 0 violations. Confirm that REFERENCES and RELATIONS are both in `checks` and that `skipped` is absent. Otherwise the census's 0 `pack_reference_unqualified` means nothing, and this is a stop.
2. Run `CHARTER_CONTRACT_DIR=<scratch clone>/contracts/packs python3 scripts/ci/charter_service_check.py --jar <acb4 service jar>`. The variable makes its `file_not_held` policy use `acb4b140`'s classifier rules, not the lock's. Record the registration, composition and non-vacuity lines. Assumption A-6: `unknown-dependency` composition is refused with `pack_dependency_unknown`.
3. A-4: confirm 0 `round_trip_red`.
4. Give every problem an owner. Every problem is a **C-004 stop**, because this WP fixes nothing.
5. **The expected red of WP03, by name.** Run the CI suite with today's mirror under the new contract:
   `CHARTER_CONTRACT_DIR=<scratch clone>/contracts/packs python3 -m unittest discover -s tests/ci -v 2>&1 | tee <scratch>/ci-acb4.log`.
   Record the exact list of failing and erroring test ids, including each `subTest` path, sorted, one per line. The prediction (research R5) is `ClassifierConformance` with 18 of 100 cases, and nothing else. WP03's definition of done compares its failing set with this list by name.
   Also run `CHARTER_CONTRACT_DIR=... bash scripts/ci/validate-packs.sh` and record its exit code and any lines it prints for failing files. WP03 names the expected state of `validate-packs.sh` from this.

### Subtask T008 - Census, cross-closure answer, REFERENCES-refused shape

1. **#356 census** over `packs/` and `tests/fixtures/valid/`:
   - agent profiles enhanced across packs (expected 0);
   - `excluding` keys (expected 0);
   - pack names over 63 characters (expected none);
   - `pack_reference_unqualified` in the report (expected 0).

   Record each with the command.
2. **Cross-closure cycle (US4 scenario 7, research R7):** in a scratch directory, build two org packs, A and B, that are never in one closure. Their agent profiles form a `specializes_from` cycle **with bare endpoints** (qualified endpoints are refused by REFERENCES first). Run pack-doctor over A and B. Record the exit code, `checks` (RELATIONS present?) and problems. The prediction is clean: exit 0, RELATIONS listed, no problem. Record the actual answer, because WP03's pin test uses it.
3. **Refused shapes (randy-reducer C9), for WP03's `judge`:** use the same three-pack shape WP03's builder makes (`base`, `other`, and `top` depending on `base`; see `profiled` in `tests/ci/test_charter_pack_doctor.py`). Every pack is a root, and RELATIONS is listed when any root's closure passes REFERENCES, so a one-pack set would give a different answer. Record `checks` and `skipped` for:
   - a set where REFERENCES refuses one profile reference (`top`'s profile names `other::O_001`);
   - a set where PACK refuses a short code (`top`'s profile writes `code: '003'`), the shape WP03's short-code rows meet.

   State the rule each answer follows. If RELATIONS, REFERENCES or CLOSURE is then absent or skipped, say so.

## Definition of Done

- [ ] Both measurement files exist, each with commands, the jar commit, dates and outputs.
- [ ] Every problem has an owner, or the work stopped at C-004 and the stop is recorded.
- [ ] A-1, A-2, A-3, A-4, A-5 and A-6 are each marked confirmed or refuted, with evidence. A-2 is checked by the old-pin `validate-packs.sh` run and by REFERENCES at `acb4b140`.
- [ ] REFERENCES and RELATIONS are in the full set's `checks`, and `skipped` is absent.
- [ ] The failing set of `tests/ci` under `acb4b140`'s contract is recorded by name.
- [ ] No file outside `measurements/` changed. `charter.lock.yaml` is untouched.
- [ ] Every commit is signed.

## Risks & Mitigations

- **Hidden RELATIONS faults:** do not close while CLOSURE or REFERENCES has any problem.
- **A wrong jar commit:** record the sha256 and `git rev-parse HEAD` of the scratch clone.

## Review Guidance

- The reviewer re-runs one pack-doctor command and the service check from the record, and compares the outputs.
- The reviewer checks that each problem has an owner, and that the census commands really count what they claim.

## Progress & Status

Implement: `spec-kitty agent action implement WP02 --agent claude --mission pack-doctor-charter-main-01M8M3MJ`.
