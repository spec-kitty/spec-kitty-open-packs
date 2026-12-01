# WP03 evidence: the pin, the gate and the real-jar tests at charter `acb4b140` (IC-04)

Written from WP03's independent review (reviewer-renata, 2026-12-01).
- **Commits:** on `kitty/mission-pack-doctor-charter-main-01M8M3MJ-lane-a`:
  - `2691cfd2` (T009, at the old pin);
  - `7ace58e5` (T010–T015);
  - the review's folds, `9a51a170` and `40391ca5`.

  WP04's prompt grep was amended on the Mission branch in `92c6ec1a`.
- **Jars:** built at charter `acb4b140b0a69172556ad168fe66f54be82297d5`:
  - pack-doctor sha256 `1a9aea274d21cdd2782106577307caa7c248998b3ef48213df401c909ebf4060`;
  - service sha256 `42c11744d318fb8f99470fb6db051bb59e3e9ffe978a7ce9a308e13da5a26f57`.

  `charter_pin.py apply` built the same pack-doctor jar.
- **Environment:** `_JAVA_OPTIONS= env -u GITHUB_TOKEN`, with `LC_ALL=C.UTF-8` for pack-doctor.

## The pin (FR-004, NFR-004)

`CHARTER_WORK_DIR=<scratch> python3 scripts/ci/charter_pin.py apply --commit acb4b140b0a69172556ad168fe66f54be82297d5` exits 0. It changes only `charter.lock.yaml`:
- `commit: acb4b140b0a69172556ad168fe66f54be82297d5`;
- the release keys are empty (`""`);
- the comments name the relations check and cite decision `01M8M3N7MQJD7118YGNTF0W5M2`.

`remediate`'s lines, one per root:

```
packs/architecture: unchanged
packs/built-in: unchanged
packs/cave-kitty: unchanged
packs/drupal: unchanged
packs/event-driven: unchanged
packs/foundation: unchanged
packs/go: unchanged
packs/internal: unchanged
packs/java: unchanged
packs/javascript: unchanged
packs/pack-authoring: unchanged
packs/planning-analysis: unchanged
packs/python: unchanged
packs/qa: unchanged
packs/refactoring: unchanged
packs/rust: unchanged
packs/spdd: unchanged
packs/testing: unchanged
packs/writing: unchanged
tests/fixtures/valid/example-pack: unchanged
```

The pages report `Generated 19 pack page(s) (0 written, 19 unchanged).` No pack, digest or page file is in WP03's diff.

The restamp at `acb4b140` writes exactly what #361 wrote with the `f6f21e4c` jar, which closes analysis finding I1 (FR-002).

## The checks at `acb4b140`

| Check | Command | Result |
|---|---|---|
| The gate (NFR-001, SC-001) | `python3 scripts/ci/charter_pack_doctor.py --jar <pack-doctor>` | exit 0: `ok: pack-doctor passes every pack (PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP; 19 file_not_held notices)`; the 5 invalid fixtures are refused as expected: `case_variant`, `artifact_schema_error`, `pack_version_invalid`, `retired`, `pack_dependency_unknown` |
| RealPackDoctor (FR-006 to FR-010) | `PACK_DOCTOR_JAR=<pack-doctor> python3 -m unittest tests.ci.test_charter_pack_doctor.RealPackDoctor`, from the repository root, as CI runs it | `Ran 18 tests … OK` |
| The service check (NFR-002, SC-002) | `python3 scripts/ci/charter_service_check.py --jar <service>` | exit 0: `ok: the charter service accepts every pack and refuses every invalid fixture` |
| The schema job | `bash scripts/ci/validate-packs.sh` | exit 0, with the charter contract at `acb4b140` |
| The CI suite | `python3 -m unittest discover -s tests/ci -v` | `Ran 370 tests`, `FAILED (failures=18, skipped=18)` |
| The fixtures (C-009, SC-002) | `git diff f608be11 -- tests/fixtures/invalid` | empty |

**The expected red, by name.** All 18 failures of the CI suite are `ClassifierConformance` subtests. The diff of their paths against the 18 paths in `ic03-charter-main.md` is **empty**. The 18 skips are RealPackDoctor, with no jar set. WP04 clears this red.

## The real-jar proofs (FR-006 to FR-010; US4)

- **The profile-reference table.** `test_agent_profile_references_are_judged_by_pack_doctor` (formerly `test_pack_doctor_does_not_yet_judge_agent_profile_references`) is one table of 22 rows:
  - a clean run per source: `directive-references`, `collaboration.operating-procedures`, `tactic-references` and a DRG edge target;
  - the three refusals (`pack_reference_unqualified`, `pack_reference_pack_missing` and `pack_reference_artifact_missing`) on each list and on edges, plus a `parent_pack` row;
  - the not-a-list row;
  - the short codes `'003'` and `base::003`: `validation_failed` holding `artifact_schema_error` at `#/directive-references/0/code`, with `checks == [PACK, ROUND_TRIP]`.
- **FR-008.**
  - `held-by-no-pack` (`NOWHERE_001`) and `own-pack-qualifier` (`top::T_001`) each carry the sibling `base::B_404` and cite spec-kitty/spec-kitty-charter#685.
  - At `acb4b140`, a REFERENCES problem carries no violation or pointer, and each faulty reference is its own problem; the review probed this with the jar. So each row asserts:
    - exactly one problem, `pack_reference_artifact_missing`, whose detail names `base::directive:B_404`;
    - no violation;
    - that the reference under test (`NOWHERE_001`, `T_001`) appears in no problem.
  - **Mutations:** removing the sibling turns the row red ("0 != 1"). A refused reference under test also turns it red ("2 != 1").
- **FR-010.**
  - **Within one closure:** a single pack holding both profiles gives `specialization_cycle`. Its positive control (the same pack without the closing edge) is clean.
  - **Across closures:** the pin asserts RELATIONS is in `checks` and the set is clean. It states that the clean answer is the charter accepting an unheld bare endpoint (#685), and it carries the dangling-specialization control.
- **Tripwires (SC-004).** `test_house_rules_are_left_to_open_packs` holds two:
  - the re-declared id at another level (`level=built-in`);
  - the bare `directive:NOWHERE` endpoint (DIV-007).

  The C38-slot, `unlisted_nodes` and missing-manifest tripwires are kept. Each judges, then `assert_clean`. The review confirmed both new fixtures do fire the Python house rules, so the tripwires are not vacuous.

## The gate's faults (FR-005, US1)

The merged "not a subset" fault is split into separate faults:
- **unknown:** "the report lists check X, which the charter does not define";
- **order:** "the report's checks are out of the charter's order";
- **missing**, for the full set: "pack-doctor did not run Y";
- after a refusal, a missing check is worded as a consequence ("Y not run, because pack-doctor refused the packs"), not a second fault.

`skipped[].check` fails closed:
- outside `SKIPPABLE` (`CLOSURE, REFERENCES, RELATIONS`);
- when skipped twice;
- when both run and skipped.

## Mutations (review, on a detached copy)

| Mutation | Result |
|---|---|
| `CHECKS` back to four names | red: 13 failures, including the four-check refusal and EndToEnd green |
| unknown-check message broken or dropped | red (4 / 4) |
| order message broken or dropped | red (3 / 3) |
| missing message broken | red (7) |
| "not run, because" dropped, or `refused=False` | red (1 / 1) |
| `SKIPPABLE` with NONSENSE, with PACK, a check dropped, or the old-pin enum | red (2 / 1 / 4 / 2) |
| skipped message broken | red (4) |
| "more than once" or "both runs and skips" broken | red (1 / 1) |
| FR-008: both siblings removed | both rows red |
| FR-008: reference under test made refused | both rows red |

## Test names

There were 60 tests at the lane base and 74 after the folds. The only removed name is `test_pack_doctor_does_not_yet_judge_agent_profile_references`, replaced by `test_agent_profile_references_are_judged_by_pack_doctor`, which keeps every row. `test_the_set_report_parses_and_holds_only_the_curation_codes` became `test_the_set_report_is_clean_and_ran_every_check`, with the old name in a comment.
