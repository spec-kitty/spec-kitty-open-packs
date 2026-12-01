# What charter `main` judges over the rewritten tree (FR-003, IC-03)

Measured on 2026-12-01 by WP02 (researcher-robbie), before the pin moves. The lock still pins `f6f21e4c`.

## What was measured

- **The tree:** this Mission's tree at `ebfc6ec1` on `feat/pack-doctor-charter-main`, which carries PR #361 merged at `2cc55025`. The set is 20 roots: 19 packs under `packs/` and `tests/fixtures/valid/example-pack`.
- **The jars:** built from a scratch clone of `spec-kitty/spec-kitty-charter` outside the repository. `git rev-parse HEAD` in the clone is `acb4b140b0a69172556ad168fe66f54be82297d5`. The build command is `./gradlew --console=plain --no-daemon :pack-doctor:packDoctorJar :deployable:bootJar`, the same tasks as `scripts/ci/charter_pack_doctor_jar.sh` and the service-jar step, run on OpenJDK 25.0.5.

| Jar | sha256 |
|---|---|
| `service/pack-doctor/build/pack-doctor/pack-doctor-0.1.0-SNAPSHOT.jar` | `1a9aea274d21cdd2782106577307caa7c248998b3ef48213df401c909ebf4060` |
| `service/deployable/build/libs/deployable-0.1.0-SNAPSHOT.jar` | `42c11744d318fb8f99470fb6db051bb59e3e9ffe978a7ce9a308e13da5a26f57` |

- **The environment:** every command ran with `_JAVA_OPTIONS= env -u GITHUB_TOKEN`, and pack-doctor ran with `LC_ALL=C.UTF-8`.

## Result: no problem, so no C-004 stop

pack-doctor at `acb4b140` reports **0 problems** over the full set, with all five checks run and nothing skipped. No problem needs an owner, and nothing stops for the operator. CLOSURE and REFERENCES report nothing, so RELATIONS judged every root (the B1 rule holds).

## A-1: what changed in the charter after `4a88dc66`

`git diff --stat 4a88dc66 acb4b140 -- contracts service/pack-doctor service/packs`:

```
 .../packs/application/RegistrationJobs.java        |  18 ++-
 .../charter/packs/infra/api/SlowUploadTest.java    | 179 +++++++++++++++++----
 2 files changed, 161 insertions(+), 36 deletions(-)
```

The range holds the four #677 commits (`ad2ab9c9`, `fa56cb08`, `3eacdac1`, `acb4b140`), which touch 4 files across the whole repository. Neither changes a contract, a schema or pack-doctor. **A-1: confirmed.**

## pack-doctor at `acb4b140` over the full set (T007.1)

The command, run from the repository root, with one `--pack` per root:

```
java -jar pack-doctor-0.1.0-SNAPSHOT.jar validate --pack packs/architecture/ … --pack packs/writing/ \
  --pack tests/fixtures/valid/example-pack/ --round-trip --full --report <scratch>/report-acb4.yaml
```

| Field | Value |
|---|---|
| exit code | 0 |
| `checks` | `[PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP]` |
| `skipped` | absent |
| `packs` | 20 |
| problems | 0 (none by code) |
| `summary` | `{packs: 20, violations: 0, warnings: 19, notices: 0, exit_code: 0}` |
| warnings | 19, all `file_not_held`: 17 README orientation notes (such as `foundation: agent_profiles/README.md`), plus `foundation: missions/plan/templates/.gitkeep` and `qa: missions/qa/templates/plan-field-declaration.yaml` |

- **REFERENCES and RELATIONS both ran**, and `skipped` is absent. So the census's 0 `pack_reference_unqualified` below is a real answer, not an unjudged one.
- **Which roots RELATIONS judged** (inferred): the report's `packs[]` holds only `name`, `level` and `path`, so the judged roots are inferred. A root is judged when its closure has no CLOSURE or REFERENCES problem. With 0 problems, RELATIONS judged all 20 roots.
- **A-2** (the 101 ids resolve, and no other list needs qualifying): **confirmed**, by a direct resolution check and the old-pin schema pass. REFERENCES alone cannot show it.
  - At `acb4b140`, REFERENCES accepts a bare reference that no pack holds (see the scratch rows below). So it vouches for the 80 qualified ids, but not for the 21 bare ones among the 101.
  - A direct check resolves every profile's directive references: a qualified code in the pack it names, a bare code in the pack whose profile writes it. It finds `117 directive references (37 bare, resolved in the pack whose profile writes it); 0 not held by the pack they name`.
  - The old-pin `--cross-pack` pass also reports 0 violations with the Python profile-reference rule in place (`ic01-pr361.md`).
  - The script is `resolve.py`, kept with the WP's scratch outputs.
- **A-3** (RELATIONS is clean over this tree: 0 `overrides` edges, 5 grounded step enhancements, 7 acyclic specializations): **confirmed**. RELATIONS ran over every root and reports nothing. A count of every edge in `drg/fragment.yaml` and `*.graph.yaml` gives 0 `overrides`, 5 `enhances` (all in `spdd/drg/fragment.yaml`, from `step_enhancement` to `foundation::action:software-dev/*`) and 7 `specializes_from`.
- **A-4** (the 11 `round_trip_red` were knock-ons of the unreadable profiles): **confirmed**. ROUND_TRIP ran and reports 0 `round_trip_red`.

### Today's gate against this report

`python3 scripts/ci/charter_pack_doctor.py --jar <acb4b140 pack-doctor>` exits 1, with one fault:

```
::error::pack-doctor: the report's checks ['PACK', 'CLOSURE', 'REFERENCES', 'RELATIONS', 'ROUND_TRIP'] are not a subset of ['PACK', 'CLOSURE', 'REFERENCES', 'ROUND_TRIP'] in that order
```

All 5 invalid fixtures are still refused as expected: `case_variant`, `artifact_schema_error`, `pack_version_invalid`, `retired` and `pack_dependency_unknown`. This is the fault WP03 removes (FR-005), not a problem in the packs.

## The service check at `acb4b140` (T007.2)

The command:

```
CHARTER_CONTRACT_DIR=<scratch clone>/contracts/packs \
  python3 scripts/ci/charter_service_check.py --jar deployable-0.1.0-SNAPSHOT.jar
```

`CHARTER_CONTRACT_DIR` makes the `file_not_held` policy use `acb4b140`'s classifier rules, not the lock's. The command exits 0:

- **Registration:** every org pack (14) is registered and read back; the 6 built-in packs come from the service's scratch root. Two notices are expected: `qa`'s `missions/qa/templates/README.md` and `plan-field-declaration.yaml` are not held.
- **Composition:** `GET /offering composes 20 packs`, with each pack at its level and its dependencies resolved.
- **Non-vacuity:** each of the 5 invalid fixtures is refused at registration (`validation_failed`, or `pack_dependency_unknown` for `unknown-dependency`) and at composition (`pack_unreadable`, or `pack_dependency_unknown`).
- **The last line:** `ok: the charter service accepts every pack and refuses every invalid fixture`.

Two assumptions follow:
- **A-5** (no new refusal from charter #639's edge-index rules): **confirmed**.
- **A-6** (`unknown-dependency` composition is refused with `pack_dependency_unknown`): **confirmed**.

## The CI suite and the schema pass under `acb4b140`'s contract (T007.5)

The CI suite ran with today's classifier mirror, unchanged:

```
CHARTER_CONTRACT_DIR=<scratch clone>/contracts/packs python3 -m unittest discover -s tests/ci -v
```

It ran 357 tests, with `FAILED (failures=18, skipped=15)`; the 15 skips are RealPackDoctor, with no jar set. **This is the expected failing set WP03 compares against by name.** It is all `test_validate_pack_schemas.ClassifierConformance.test_every_case_is_classified_as_the_charter_states`, with these 18 `subTest` paths, sorted:

```
core/Assets/.DS_Store
core/Assets/logos/README.md
core/Mission-Steps/a.tactic.yaml
core/Mission-Steps/plan/specify.md
core/Mission_Step_Contract.graph.yaml
core/Missions/Mission-Steps/README.md
core/PRESETS/a.guard.yaml
core/a.Step-Contract.yaml
core/assets/.X.Asset.yaml
core/assets/a.Directive.yaml
core/assets/a.Step-Contract.yaml
core/assets/logos/ReadMe.md
core/mission-steps/templates/Plan-Field-Declaration.yaml
core/missions/mission-steps/ReadMe.md
core/missions/plan/Templates/README.md
core/missions/plan/templates/sub/ReadMe.md
core/presets/a.Directive.yaml
core/templates/Plan-Field-Declaration.yaml
```

No other test fails or errors. The squad, and WP02's reviewer, measured the same set independently.

**With the real jar.** The run above sets no `PACK_DOCTOR_JAR`, so `RealPackDoctor` is skipped. The "Charter service validation" job sets that jar, so WP03 also meets this run:

```
cd tests/ci && PACK_DOCTOR_JAR=<acb4b140 pack-doctor> CHARTER_CONTRACT_DIR=<scratch clone>/contracts/packs \
  python3 -m unittest test_charter_pack_doctor -v
```

It ran 60 tests, with `FAILED (failures=24)`, all in `RealPackDoctor`. Most fail on today's gate or on `judge`'s `checks == ALL_CHECKS`, whose four checks lack RELATIONS. Seven are the tripwire `test_pack_doctor_does_not_yet_judge_agent_profile_references`, whose rows charter main now judges. WP03 rewrites or flips each of these, so this list is its starting point, not its expected end state:

```
RealPackDoctor.test_a_graph_node_no_file_declares_is_left_to_open_packs
RealPackDoctor.test_a_must_have_item_no_pack_of_its_closure_holds_as_a_file_is_preset_item_not_held
RealPackDoctor.test_a_pack_without_a_manifest_is_left_to_open_packs
RealPackDoctor.test_a_preset_item_no_pack_of_its_closure_declares_is_preset_item_undeclared
RealPackDoctor.test_a_stale_content_hash_or_manifest_hash_is_manifest_stale [stale-content-hash]
RealPackDoctor.test_a_stale_content_hash_or_manifest_hash_is_manifest_stale [stale-manifest-hash]
RealPackDoctor.test_a_stray_note_and_an_unmodelled_stray_file_pass_as_notices (name='notes.md')
RealPackDoctor.test_a_stray_note_and_an_unmodelled_stray_file_pass_as_notices (name='notes.txt')
RealPackDoctor.test_a_target_step_whose_prompt_cannot_be_read_is_artifact_schema_error
RealPackDoctor.test_a_target_step_without_a_prompt_path_is_left_to_open_packs [no-prompt-path-file-beside]
RealPackDoctor.test_a_target_step_without_a_prompt_path_is_left_to_open_packs [no-prompt-path]
RealPackDoctor.test_an_anti_pattern_file_the_manifest_does_not_list_is_manifest_membership
RealPackDoctor.test_an_enhancement_whose_target_step_does_not_exist_is_pack_reference_artifact_missing
RealPackDoctor.test_an_undeclared_prompt_slot_is_left_to_open_packs
RealPackDoctor.test_every_invalid_fixture_is_refused_as_its_expected_code_says
RealPackDoctor.test_pack_doctor_does_not_yet_judge_agent_profile_references [edge-not-held]
RealPackDoctor.test_pack_doctor_does_not_yet_judge_agent_profile_references [edge-outside-the-closure]
RealPackDoctor.test_pack_doctor_does_not_yet_judge_agent_profile_references [held-by-no-pack]
RealPackDoctor.test_pack_doctor_does_not_yet_judge_agent_profile_references [held-only-by-another]
RealPackDoctor.test_pack_doctor_does_not_yet_judge_agent_profile_references [not-held-by-the-named-pack]
RealPackDoctor.test_pack_doctor_does_not_yet_judge_agent_profile_references [outside-the-closure]
RealPackDoctor.test_pack_doctor_does_not_yet_judge_agent_profile_references [own-pack-qualifier]
RealPackDoctor.test_the_gate_passes_this_checkout
RealPackDoctor.test_the_set_report_parses_and_holds_only_the_curation_codes
```

WP03's end state for `RealPackDoctor` is "OK at `acb4b140`" (its Done list). Only the jar-less run above is its expected red.

One limit applies. `CHARTER_CONTRACT_DIR` swaps only the contract. It does not move the lock or the gate's `CHECKS`. Tests that read the lock itself are not simulated here, so WP03's "stop if your failing set differs" clause stays in force.

`CHARTER_CONTRACT_DIR=… bash scripts/ci/validate-packs.sh` exits 0: every pack has 0 violations, the cross-pack rules over 20 packs report 0 violations, and the 5 invalid fixtures behave as at the old pin. So moving the lock does not break the schema job.

## The #356 census (T008.1)

| Item | Expected | Measured | How |
|---|---|---|---|
| Agent profiles enhanced across packs (#356 item 3) | 0 | 0 | every `enhances` edge, in `drg/fragment.yaml` and `*.graph.yaml` of the 20 roots, whose target is a qualified `agent_profile` |
| `excluding` keys | 0 | 0 at any depth | a recursive walk of every loaded `*.yaml` under `packs/` and `tests/fixtures/valid/`, counting each mapping key `excluding` at any depth; `grep -rnE "^\s*-?\s*excluding\s*:" packs tests/fixtures/valid --include='*.yaml'` also prints nothing. (`census.py` itself checks only a top-level key.) |
| Pack names over 63 characters | none | none (the longest is 19) | `name` in each root's `pack.yaml` |
| `pack_reference_unqualified` (#356 item 2) | 0 | 0 | the report above, counting problems and violations, with REFERENCES in `checks` |

## The charter's answers on scratch sets (T008.2 and T008.3)

The sets are built the way `RealPackDoctor` builds them: org packs `base` and `other`, and `top`, which depends on `base`. The directives are `B_001`, `O_001` and `T_001`. `top` holds the profile `tester`.

Every pack in a set is a root, and RELATIONS is listed when any root's closure passes REFERENCES. A one-pack set could therefore answer differently from these three-pack sets.

The command for each set is `charter_pack_doctor.run(java_command(None), <acb4b140 jar>, packs, report)`, the gate's own runner.

| Set | Exit | `checks` | `skipped` | Problems |
|---|---|---|---|---|
| clean (`top` names `base::B_001`) | 0 | all five | absent | none |
| **REFERENCES refuses** (`top` names `other::O_001`; `other` is outside `top`'s closure) | 1 | all five | absent | `pack_reference_pack_missing`: "pack `top` … writes the reference `other::directive:O_001`, but the compose holds no pack named `other`" |
| **PACK refuses a short code** (`top` writes `code: '003'`) | 1 | `[PACK, ROUND_TRIP]` | CLOSURE, REFERENCES, RELATIONS: "needs the composition facts … it has none for top (… 'code' does not match its pattern)" | `validation_failed`, holding one violation, `artifact_schema_error` at `agent_profiles/tester.agent.yaml#/directive-references/0/code` |
| PACK refuses a qualified short code (`base::003`) | 1 | `[PACK, ROUND_TRIP]` | the same three | the same: `validation_failed` / `artifact_schema_error` at the same pointer |
| **Cross-closure cycle** (US4 scenario 7; packs `a` and `b`, never in one closure; `amy` specializes from `agent_profile:bob` and `bob` from `agent_profile:amy`, bare) | 0 | all five | absent | none |
| **Cycle within one closure** (one pack holds `amy` and `bob`, each specializing from the other, bare) | 1 | all five | absent | `specialization_cycle`: "specializes_from edges among agent profiles form a cycle: amy -> bob -> amy; a profile's lineage ends at a root" |
| Its positive control (the same pack without the closing edge) | 0 | all five | absent | none |
| **Control: a dangling specialization** (one pack; `amy` specializes from bare `agent_profile:nobody`, which nothing holds; no cycle) | 0 | all five | absent | none |
| **Control: a dangling `requires`** (one pack; `directive:T_001` requires bare `directive:NOWHERE_001`) | 0 | all five | absent | none |
| Profile, bare, held by no pack (`top` names `NOWHERE_001`) | 0 | all five | absent | none |
| Profile, bare, held only by `base` (`top` names `B_001`) | 1 | all five | absent | `pack_reference_unqualified` |
| Profile, bare, held by `top` itself (`T_001`) | 0 | all five | absent | none |
| A two-pack cycle (`b` depends on `a`; `a`'s `amy` → bare `bob`, `b`'s `bob` → `a::agent_profile:amy`) | 1 | all five | absent | `pack_reference_unqualified`: "pack `a` … writes the bare reference `agent_profile:bob`, which resolves only in pack `b`" |

### Notes for WP03

- **A REFERENCES refusal keeps RELATIONS.** `judge`'s default `checks == ALL_CHECKS` holds for the REFERENCES-refused rows. No `expected_checks` is needed there.
- **A short code is refused at PACK.**
  - For the `003` and `base::003` rows, `judge` needs `expected_checks = [PACK, ROUND_TRIP]`, with `skipped` naming CLOSURE, REFERENCES and RELATIONS.
  - The rows are asserted as the not-a-list row is: problem `validation_failed`, violation `artifact_schema_error` at the pointer.
  - Today's gate accepts this report shape (no gate fault).
- **The cross-closure cycle is clean, but not because the charter judged a cycle and tolerated it.**
  - From each root, the other pack's profile is not in the closure, so the bare endpoint names nothing that root holds.
  - `acb4b140` accepts an unheld bare endpoint whatever the relation, as the two dangling controls show.
  - With qualified endpoints, REFERENCES refuses first (`pack_reference_pack_missing`). So a cycle across closures cannot be written in a form RELATIONS judges.
  - The clean answer is therefore the unheld-bare-endpoint acceptance: the DIV-007 family, which spec-kitty/spec-kitty-charter#685 asks about.
  - WP03's pin test must say that is what it pins, and carry the dangling-specialization control beside the cycle row. Then a charter that starts refusing unheld bare endpoints turns both rows red together, and the reason is plain.
- **The bare profile reference held by no pack is accepted** (`NOWHERE_001`, the `held-by-no-pack` row). The Python rule that refused it retires by operator ruling `01M8M3NHYPEKR3B1NMKQ0C0SPE`, not on this evidence. FR-008's test pins the charter's acceptance, citing #685.
- **A within-closure cycle has to sit in one pack.** The depended-on pack cannot qualify a reference into the pack that depends on it, so a two-pack version is refused at REFERENCES (`pack_reference_unqualified`) before RELATIONS can judge the cycle. FR-010's within-closure test therefore builds one pack holding both profiles, and its positive control drops the closing edge.

## Assumptions

| Assumption | Status | Evidence |
|---|---|---|
| A-1: no pack-facing change after `4a88dc66` | confirmed | the A-1 diff above |
| A-2: the 101 ids resolve, and no other list needs qualifying | confirmed | the direct resolution check (117 held, 0 missing) and the old-pin `--cross-pack` pass (`ic01-pr361.md`). REFERENCES at `acb4b140` covers the qualified ids only. |
| A-3: RELATIONS is clean over this tree | confirmed | RELATIONS ran over all 20 roots with no problem; 0 `overrides`, 5 `enhances`, 7 `specializes_from` |
| A-4: the 11 `round_trip_red` were knock-ons | confirmed | ROUND_TRIP reports 0 `round_trip_red` |
| A-5: no new service refusal from charter #639 | confirmed | the service check exits 0 |
| A-6: `unknown-dependency` composition is refused with `pack_dependency_unknown` | confirmed | the non-vacuity lines above |
