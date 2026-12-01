# Implementation Plan: Bring the pack gate up to charter main

**Branch**: `kitty/mission-pack-doctor-charter-main-01M8M3MJ` → `feat/pack-doctor-charter-main` | **Date**: 2026-12-01 | **Spec**: [spec.md](spec.md)
**Input**: Mission specification from `kitty-specs/pack-doctor-charter-main-01M8M3MJ/spec.md`

## Summary

Move the open-packs gate from charter pin `f6f21e4c` to charter `main` `acb4b140`, in this order:
1. **Content first, in its own PR.** PR #361 rewrites the 101 short directive codes as full ids and restamps the packs (FR-001, FR-002; decision `01M8S5Y6GQKTNWR9NJZGMYMV6V`). It is valid at both pins, so the tree stays green at the old pin. The Mission builds on it.
2. **Measure.** Run what charter main newly judges (CLOSURE, REFERENCES and RELATIONS on the profiles, and the service check), and record the results with an owner per problem.
3. **Move the pin.** Move the lock and the gate to charter main: accept RELATIONS, re-measure the real-jar tests, and port the classifier mirror to #661.
4. **Retire.** Remove the Python rules the charter judges and the house rules the operator ruled away. Each retirement comes with a real-jar test of the charter's answer.
5. **Finish.** Fold the #357 landing-review findings, then the docs and the changelog.

The engineering approach follows the pre-spec squad's slicing (architect lens), adjudicated against the researcher lens. Its record is under `squads/`.

## Technical Context

**Language/Version**: Python 3.12 (CI scripts and tests: standard library plus PyYAML/jsonschema, as today); Bash (`validate-packs.sh`, the jar scripts); Java 25 (runs pack-doctor and the service); YAML pack content.
**Primary Dependencies**:
- spec-kitty-charter `main` at `acb4b140`: the pack-doctor jar and the service jar, built from source by the existing main-pin path;
- the GitHub Actions workflows `validate-packs.yml` and `charter-track.yml`, unchanged in structure.

No new third-party dependency, so the supply-chain controls (DIRECTIVE_051) have nothing to evaluate.
**Storage**: files: `packs/**`, `tests/fixtures/**`, `charter.lock.yaml`, `scripts/ci/**`, `tests/ci/**`, `docs/**`, and the previous Mission's curation records `kitty-specs/pack-doctor-alignment-01M88RH1/curation/**` (FR-014).
**Testing**:
- pytest under `tests/ci` and `tests/docs`;
- the real-jar `RealPackDoctor` suite (`PACK_DOCTOR_JAR=<jar>`);
- `validate-packs.sh` and `--cross-pack`;
- `pack-doctor validate --round-trip --full` over the full set;
- `charter_service_check.py`;
- `apply_curation.py --check`;
- the docs gates (vocabulary, docs freshness, `gen_pack_reference.py --check`).
**Target Platform**: GitHub Actions `ubuntu-latest`, and a local Linux checkout with Java 25.
**Project Type**: single (a content repository with CI tooling).
**Performance Goals**: the pack-doctor run over 19 packs and the valid fixtures stays within the gate's existing timeout (measured at about 25 s today). The real-jar tests add at most about 30 s.
**Constraints**:
- No in-tree build of the charter, beyond the existing jar scripts.
- Every gate run uses jars built at the commit the lock names. IC-03 builds `acb4b140` jars from a scratch clone before the pin moves.
- Main is never merged into a lane.
- Commits are signed.
- The planning and measurement records land on the target branch (C-008).
**Scale/Scope**:
- 24 of the 33 agent profiles (11 of 14 packs with profiles), delivered by PR #361;
- about 6 scripts and test modules;
- 100 classifier conformance cases;
- 6 docs pages;
- 5 curation ledger rows.

## Charter Check

| Charter policy | How this plan meets it |
|---|---|
| Docs are a first-class deliverable | FR-012 and FR-013 update the in-scope docs and the unreleased changelog entry; the docs gates run in every WP that touches docs. |
| Decisions are recorded as ADRs | No new architectural decision. The retirements follow ADR 2026-11-19-3 ("charter owns pack logic") and are recorded as Mission decisions by operator ruling. ADR 2026-11-11-1's example `foundation::010` is history and is not edited (DIRECTIVE_003). The changelog notes the new form. |
| BDD is first-class for pack behaviour | Each behaviour change is pinned by a test written first: real-jar refusal and acceptance tests, gate fault tests, and classifier conformance. |
| Gates are fail-closed (pack validation errors=0, built-in parity) | The gate stays fail-closed throughout. RELATIONS is accepted strictly (FR-005), and no tolerance for two pins is added. Built-in parity: `BUILT_IN_DIGEST` is a literal in `tests/ci/test_pack_digest.py`, expected unchanged (built-in holds no profiles), and `test_real_tree_parity_with_core_pin` proves it. |
| Identity discipline (`pack_id` minted once) | No `pack_id` changes. No artifact id is renamed: directive ids are unchanged; only the references that name them change form. |

No violation, so nothing goes in Complexity Tracking.

## Project Structure

### Documentation (this mission)

```
kitty-specs/pack-doctor-charter-main-01M8M3MJ/
├── spec.md
├── plan.md               # this file
├── research.md           # decisions R1--R9
├── data-model.md         # report, rewrite mapping, retirements
├── quickstart.md         # how to run every check locally
├── occurrence_map.yaml   # bulk-edit classification
├── decisions/            # operator rulings
├── squads/               # squad findings and dispositions per phase
├── measurements/         # evidence, one new file per step (WP02 writes ic01 and ic03; the WP01, WP03 and WP04 reviews write ic02, ic04 and ic05)
└── tasks/                # written by /spec-kitty.tasks
```

`contracts/`: none. This Mission defines no interface of its own. It consumes the charter's contracts (PackDoctorReport, `agent-profile.schema.json`, the classifier cases and the pack-doctor command line), so `meta.json` records `contracts: none`.

### Source Code (repository root)

```
packs/<11 packs>/agent_profiles/*.agent.yaml     # FR-001: delivered by PR #361 (not in this Mission's diffs)
packs/<11 packs>/pack-manifest.yaml, packs/*.source.yaml, docs/packs/*.md   # FR-002: delivered by PR #361
charter.lock.yaml                                # FR-004
scripts/ci/charter_pack_doctor.py                # FR-005: CHECKS, report_faults, judge_set, judge_invalid
scripts/ci/validate_pack_schemas.py              # FR-007, FR-009, FR-010 retirements; FR-011 classify and _exact
scripts/ci/validate-packs.sh                     # FR-012 header
tests/ci/test_charter_pack_doctor.py             # FR-005, FR-006, FR-007, FR-008, FR-009, FR-010 real-jar tests
tests/ci/test_validate_pack_schemas.py           # retirements and ClassifierConformance (FR-011)
kitty-specs/pack-doctor-alignment-01M88RH1/curation/{ledger-*.yaml,apply_curation.py,test_apply_curation.py}  # FR-014
docs/guides/validate-a-pack.md, docs/guides/contribute-a-pack.md, docs/contracts/index.md, docs/changelog/CHANGELOG.md  # FR-012, FR-013, FR-014
```

**Structure Decision**: no new modules. Every change lands in an existing file, as listed above.

## Complexity Tracking

None.

## Implementation Concern Map

This is the re-plan of 2026-12-01. FR-001 and FR-002 are delivered by PR #361 (C-010). The post-plan squad's findings are folded in (`squads/post-plan.md`).

```mermaid
flowchart LR
  P[PR #361<br/>rewrite + restamp] --> IC3
  IC2[IC-02 #357 landing<br/>findings] --> IC7
  IC2b[IC-02b Gate faults<br/>by kind, pre-pin] --> IC4
  IC3[IC-03 Measure<br/>at charter main] --> IC4[IC-04 Pin + gate + tests<br/>+ classifier #661]
  IC4 --> IC5[IC-05 Retire rules<br/>with real-jar proofs]
  IC5 --> IC7[IC-07 Docs<br/>+ changelog]
```

Each step's evidence is a new file under `measurements/`. An evidence file is only ever added, never modified later (C-008; the bulk-edit gate).

| File | Written by | Holds |
|---|---|---|
| `ic01-pr361.md` | WP02 | PR #361's evidence: NFR-003, the old-pin runs, US2 scenario 2 |
| `ic03-charter-main.md` | WP02 | FR-003's record: pack-doctor and the service at `acb4b140`, the #356 census, the cross-closure answer, the REFERENCES-refused shape, and the exact failing set of `tests/ci` with today's mirror under `acb4b140`'s contract |
| `ic02-curation.md` | WP01's review | the `--check` runs, the controls, the C-009 diff |
| `ic04-pin.md` | WP03's review | the gate, RealPackDoctor and the service at `acb4b140`; `tests/ci`'s failing set by name, diffed against `ic03-charter-main.md`'s list; NFR-004's `unchanged` lines |
| `ic05-retire.md` | WP04's review | the classifier before-and-after verdicts (FR-011, A-7); the reference parsers that remain (FR-009); SC-006 item 4 and #348's four bullets |

A code WP may not own a Mission path, so the reviews of WP01, WP03 and WP04 write their records. A reviewer re-runs the commands and writes the outputs, so each record is independent of the implementer. The orchestrator commits each record on the Mission branch, as it does the squad records.

**Jars before the pin moves.** IC-03 builds pack-doctor and the service from a scratch clone of charter `main` at `acb4b140`, using the same Gradle tasks as `charter_pack_doctor_jar.sh` and the service-jar step. It records the jar commit in its evidence. The constraint "every jar is built at the commit the lock names" applies to gate runs.

### Prerequisite: PR #361 (FR-001, FR-002)

- **Status:** delivered in its own PR, ready on green (R2's hold dropped, decision `01M8S6WVJAGBM78QBN8NAT34G2`).
- **How #358 gets it:** `feat/pack-doctor-charter-main` merges #361's branch while #361 is based on `f608be11`, and rebases onto it if #361 moves (C-010).
- **Evidence** (the PR body, copied into `measurements/ic01-pr361.md` by IC-03): NFR-003 (24 files, 101 values), the old-pin gate, RealPackDoctor, the service check and validate-packs green at `f6f21e4c`, charter main 0 violations with five checks, and `remediate` idempotent at both pins.

### IC-02: Fold the #357 landing-review findings

- **Requirements:** FR-014, C-009.
- **Docs wording:** the guide's and the changelog's release-bump wording names YAML and Markdown.
- **Ledger rows:** the 5 rows follow their restored files. The files stay byte-identical, and the occurrence map enforces it.
- **`--check` rule:** refuses a `rejects` edge whose source is a ledger-owning styleguide or procedure, when no row accounts for it.
- **Controls:** a negative control (the `35e0107c` edge) and a positive control (the 22 hand-written edges).
- **Dependencies:** none; it runs at the old pin.

### IC-02b: Gate faults by kind (pre-pin)

- **Requirements:** FR-005, the parts valid at both pins; US1 scenarios 2--4.
- **Fault messages:** split by kind (missing, order, unknown). Today one message merges unknown and order.
- **`skipped[].check`:** fail closed on a name outside the pinned charter's enum. At `f6f21e4c` that is `CLOSURE, REFERENCES`; IC-04 widens it to add `RELATIONS`, so no tolerance for two pins is added.
- **Noise:** when `problems` is non-empty, word the "did not run" line as a consequence, not a second fault.
- **Tests:** the expected check list stays a literal. This lands green at `f6f21e4c`.

### IC-03: Measure what charter main newly judges

- **Requirements:** FR-003; assumptions A-1, A-2, A-3, A-4, A-5, A-6; the SC-006 census; US4 scenario 7.
- **Inputs:** the tree with #361 merged; pack-doctor and the service built at `acb4b140`; `git diff 4a88dc66 acb4b140` over contracts and pack-doctor.
- **Output:** `measurements/ic03-charter-main.md`, holding:
  - commands, jar commit and outputs;
  - which roots RELATIONS judged;
  - an owner per problem;
  - the #356 census (0 enhancers, 0 `excluding`, no pack name over 63 characters, 0 `pack_reference_unqualified`);
  - the charter's answer to a cross-closure `specializes_from` cycle, read from `ComposedRelations` and checked: predicted clean (exit 0, RELATIONS in `checks`, no problem) with bare endpoints;
  - the `checks` and `skipped` of a REFERENCES-refused set (for the test helper `judge`).
- **Gate:** IC-03 does not close while CLOSURE or REFERENCES reports any problem, because RELATIONS does not judge a root whose closure failed REFERENCES. IC-03 owns only its records, so it fixes nothing. Any problem stops for the operator (C-004), and so does any fix that would touch `packs/**`. #361 is expected to leave none.

### IC-04: Move the pin, the gate, the real-jar tests and the classifier together

- **Requirements:** FR-004, FR-005 (the pin-bound part), FR-006, FR-011, NFR-005; US1 scenarios 1 and 5; US5.
- **Lock:** `charter_pin.py apply --commit acb4b140...`. It re-derives the manifests, digests and pack pages; after #361 the packs are expected unchanged.
- **Gate:** `CHECKS` gains RELATIONS in the charter's order, the full set requires all five, and the `skipped[].check` enum gains `RELATIONS`.
- **Real-jar tests:**
  - **Profile-reference table:** `test_pack_doctor_does_not_yet_judge_agent_profile_references` becomes its final shape: a table of (list, reference, expected) driven through one `referencing(source, reference)` builder, with one clean run per source as the same-fixture positive control. Its 5 existing directive-reference rows flip to charter main's answers: 3 refusals, and 2 acceptances, `held-by-no-pack` (`NOWHERE_001`) and `own-pack-qualifier` (`top::T_001`). IC-05 only appends rows, or adds to those two rows.
  - **Other old-pin answers:** every other test that pinned one is flipped or re-measured, and none is deleted without a replacement.
  - **Missing tripwires:** add the two not yet present, the re-declared id at another level (a `level` parameter on `pack()`) and the bare DRG endpoint no pack resolves (a table row). That makes all five house rules tripwired.
- **Classifier port (FR-011):** `_exact` and `classify` follow #661's steps 3, 5 and 6 in `classifier-cases.yaml`'s header:
  - step 3: the lower-cased run with precedence;
  - step 5: retired by the lower-cased run;
  - step 6: the `ignored` exception now keyed to "mapped".

  `ClassifierConformance` asserts at least 100 cases and matches `expect` and `rule`. The 7 changelog paths the cases do not cover become house cases citing the charter's packs changelog: `core/Mission_Types/a.directive.yaml`, `core/Missions/mission-steps/a.skill.yaml`, `core/glossaries/x.Glossary-Pack.yaml`, `core/templates/.A.Tactic.yaml`, `core/missions/plan/.A.Tactic.yaml`, `core/missions/plan/steps/.X.Prompt.md` and `core/missions/plan/templates/Plan-Field-Declaration.yaml`. The hand-written `classify` assertions in `tests/ci/test_validate_pack_schemas.py` (about lines 491--566) are retired where a conformance case covers them, and the rest are re-derived, so the pin's cases are the only oracle. IC-04 also owns the `classify` comment, written for the end state.
- **Prose:** IC-04 owns the four-check prose in `validate-packs.yml` (about line 149) and `charter_pack_doctor.py` (about line 16), and the lock comments.
- **Evidence:** WP03's review writes `measurements/ic04-pin.md`. WP04's review writes the classifier's before-and-after verdicts over the packs and valid fixtures into `measurements/ic05-retire.md`.
- **Why atomic:** the lock, `CHECKS`, the flipped real-jar tests and the classifier port are each valid at one pin only. One case, `core/Mission-Steps/plan/specify.md`, flips between the pins.

### IC-05: Retire the rules with real-jar proofs

- **Requirements:** FR-007, FR-008, FR-009, FR-010; US4 scenarios 1--7.
- **Delete:**
  - `profile_reference_violations`, `PROFILE_REFERENCE_FIELDS`, `_reference_keys` and `profile_references`. No profile-reference parser remains, so FR-009's kind-infix clause has nothing to apply to. Review asserts that a grep for these names in `scripts/` returns nothing.
  - `specialization_cycle_violations`.
  - Their own tests: `test_a_specializes_from_cycle...`, `test_a_long_specialization_chain...`, and the profile-reference tests and the `profile_file` helper in `CompositionChecks`.
  - Two rows of `test_cross_pack_runs_every_house_rule`, the `"specializes_from cycle among agent profiles: a -> b -> a"` row and the `"bare tactic reference 'nowhere-held' ..."` row, and its profile fixture.
- **Keep:** `split_qualifier`, `graph_edges`, `held_artifacts`, `cross_pack_violations` and `--cross-pack`. They serve the three pooled house rules.
- **Append rows to IC-04's table:**
  - the other two lists (`collaboration.operating-procedures` and one tactic, toolguide or styleguide list);
  - the short codes `003` and `base::003` (`artifact_schema_error`). The fixture has no `foundation` pack, so `base::003` stands in for the spec's `foundation::003` form;
  - FR-008: add the #685 citation and a sibling refusal (`base::B_404` on the same profile) to IC-04's two existing acceptance rows. Add no new acceptance rows. With the sibling present, those rows expect `assert_refused(pack_reference_artifact_missing, <the sibling's pointer>)`: exactly one problem, the sibling's, which shows the acceptance. `judge` already asserts that REFERENCES ran.
- **Cycles:** a within-closure `specialization_cycle` refusal with a positive control. A cross-closure pin uses bare endpoints, asserts RELATIONS is in `checks`, and cites #685.
- **Owns every in-code string describing what it deletes:** the `--cross-pack` help (it lists exactly the 3 rules `cross_pack_violations` runs), the `cross_pack_violations` docstring, and the comments naming the retired test.
- **Optional:** a pooled `known` set may replace the per-pack `held` index, if those lines are already being rewritten.

### IC-07: Docs and changelog

- **Requirements:** FR-012, FR-013; US6.
- **In-scope docs:**
  - `docs/guides/validate-a-pack.md`: the `f6f21e4c` permalinks (about lines 177, 209, 313 and 351), five checks, the retired rules, and the house rules that remain;
  - `docs/guides/contribute-a-pack.md` §5;
  - `docs/contracts/index.md`;
  - the `validate-packs.sh` header;
  - the unreleased changelog entry, which adds to #361's sub-bullet.
- **Not here:** IC-05 owns the in-code help.
- **Ordering:** IC-07 runs after IC-05, so it describes what IC-04 and IC-05 changed. It does not depend on IC-02: IC-02 touches only the curation records.
- **The `[Unreleased]` entry is not history.** Its pin and #361's at-the-pin sentence are rewritten for `acb4b140`.
- **Full-id directive references (FR-012):** the guide names the `[<pack>::]DIRECTIVE_NNN` form and the short-code refusal.

## Engineering Alignment

The operator delegated planning ("run the mission semi-autonomously; escalate significant decisions"). This plan takes the squad's slicing with no new decision.
- **Content first.** PR #361 is valid at both pins, so the old-pin gate stays green through IC-02 and IC-02b.
- **Measure before moving.** IC-03 is the stop point for any unknown problem (C-004).
- **One step for the pin.** The lock, the gate, the real-jar tests and the classifier port move together in IC-04. The retirements (IC-05) follow on the new pin.
- **Merge bar.** The merge bar is the pull request head.
  - WP01 and WP02 end green at `f6f21e4c`, and WP05 at `acb4b140`.
  - The classifier port lives in WP04, not WP03, because the two own disjoint files. So WP03 ends with one expected red: `tests/ci`'s failing set must equal, by name, the set WP02 recorded. WP04 clears it.
  - The lane tool gives WP03 and WP04 two chained lanes, `lane-a` then `lane-b`, because their files are disjoint. A recompute cannot join them, and the plan does not hand-edit `lanes.json`.
  - So the red may exist on `lane-a`'s branch, and on the Mission branch between the `lane-a` and `lane-b` merges, but it must never reach `feat`. CI runs only on pull requests and on pushes to `main`, so a push of the Mission branch starts no run; `feat` is the pull request's head. Nothing fast-forwards `feat` between the `lane-a` and `lane-b` merges, and consolidate merges both lanes before `feat` moves.
- **Landing steps (spec-kitty/spec-kitty#7860).**
  1. Before accept, fast-forward `feat` to the Mission branch, so the accept guard sees every record.
  2. Then check that `git log feat -- kitty-specs/pack-doctor-alignment-01M88RH1/curation kitty-specs/pack-doctor-charter-main-01M8M3MJ/measurements` shows WP01's and every record's commit.
  3. The C-010 rebase is frozen during implementation. `feat` moves onto #361 on `main` only in the post-consolidation landing.
- **Owned by the landing, not a WP:**
  - A-8: no `service-v*` release appears before ready;
  - SC-005: the run URL in the closeout;
  - SC-006: the quotes in the PR body;
  - C-005: the reviews and the PR comment;
  - C-006: delivery hygiene;
  - the acceptance matrix: filled before accept, with real checks and negative invariants.

## Operator decisions (resolved 2026-11-29)

All are recorded under `decisions/`. They cover:
- the pin (`acb4b140`);
- #343 (reopened, referred to only with "Refs");
- the profile house rules (dropped, charter#685);
- the version (folded into 3.8.0);
- the specialization-cycle rule (retired, charter#685);
- review recording (allowed for every WP);
- the landing (fold as last time);
- the confirmed intent.
