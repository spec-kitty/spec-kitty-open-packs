# Implementation Plan: Bring the pack gate up to charter main

**Branch**: `kitty/mission-pack-doctor-charter-main-01M8M3MJ` → `feat/pack-doctor-charter-main` | **Date**: 2026-12-01 | **Spec**: [spec.md](spec.md)
**Input**: Mission specification from `kitty-specs/pack-doctor-charter-main-01M8M3MJ/spec.md`

## Summary

Move the open-packs gate from charter pin `f6f21e4c` to charter `main` `acb4b140`, in this order:
1. **Content first.** Rewrite the 101 short directive codes as full ids. This is valid at both pins, so the tree stays green at the old pin.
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
- Every jar is built at the commit the lock names.
- Main is never merged into a lane.
- Commits are signed.
- The planning and measurement records land on the target branch (C-008).
**Scale/Scope**:
- 24 agent profiles in 11 packs;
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
| Gates are fail-closed (pack validation errors=0, built-in parity) | The gate stays fail-closed throughout. RELATIONS is accepted strictly (FR-005), and no tolerance for two pins is added. Built-in parity (`BUILT_IN_DIGEST`) is re-derived by `charter_pin.py apply`. |
| Identity discipline (`pack_id` minted once) | No `pack_id` changes. No artifact id is renamed: directive ids are unchanged; only the references that name them change form. |

No violation, so nothing goes in Complexity Tracking.

## Project Structure

### Documentation (this mission)

```
kitty-specs/pack-doctor-charter-main-01M8M3MJ/
├── spec.md
├── plan.md               # this file
├── research.md           # decisions R1–R9
├── data-model.md         # report, rewrite mapping, retirements
├── quickstart.md         # how to run every check locally
├── occurrence_map.yaml   # bulk-edit classification
├── decisions/            # operator rulings
├── squads/               # squad findings and dispositions per phase
├── measurements/         # FR-003's record (written in WP03)
└── tasks/                # written by /spec-kitty.tasks
```

`contracts/`: none. This Mission defines no interface of its own. It consumes the charter's contracts (PackDoctorReport, `agent-profile.schema.json`, the classifier cases and the pack-doctor command line), so `meta.json` records `contracts: none`.

### Source Code (repository root)

```
packs/<11 packs>/agent_profiles/*.agent.yaml     # FR-001: 24 files, directive codes only
packs/<11 packs>/pack-manifest.yaml, packs/*.source.yaml, docs/packs/*.md   # FR-002: restamp and derive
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

```mermaid
flowchart LR
  IC1[IC-01 Rewrite codes<br/>+ restamp] --> IC3[IC-03 Measure<br/>at charter main]
  IC3 --> IC4[IC-04 Pin + gate<br/>+ real-jar tests]
  IC4 --> IC5[IC-05 Retire rules<br/>with real-jar proofs]
  IC4 --> IC6[IC-06 Classifier<br/>#661 port]
  IC2[IC-02 #357 landing<br/>findings] --> IC7
  IC5 --> IC7[IC-07 Docs<br/>+ changelog]
  IC6 --> IC7
```

### IC-01: Rewrite the short directive codes, then restamp

- **Requirements:** FR-001, FR-002, NFR-003, NFR-004, US2 scenarios 1 and 2.
- **Rewrite:** a mechanical edit of `directive-references[].code` in the 24 profiles, `[<pack>::]NNN` → `[<pack>::]DIRECTIVE_NNN`. Only those 101 values change.
- **Restamp:** with charter main's `remediate` (the `4a88dc66` or `acb4b140` jar). Regenerate the digests and the pack pages.
- **Proof:** NFR-003's every-profile comparison against `f608be11`; the old-pin Python schema pass (US2 scenario 2), written into the measurement record.
- **Risk:** `remediate` at main may canonicalise more than the manifests. FR-002 bounds the diff; anything outside it goes to IC-03's record.

### IC-02: Fold the #357 landing-review findings

- **Requirements:** FR-014, C-009.
- **Docs wording:** the guide's and the changelog's release-bump wording names YAML and Markdown.
- **Ledger rows:** the 5 rows follow their restored files. The files themselves stay byte-identical.
- **`--check` rule:** refuses a `rejects` edge whose source is a ledger-owning styleguide or procedure, when no row accounts for it.
- **Controls:** a negative control (the `35e0107c` edge) and a positive control (the 22 hand-written edges).
- **Dependencies:** none. It can run in parallel with IC-01.

### IC-03: Measure what charter main newly judges

- **Requirements:** FR-003; assumptions A-1, A-2, A-3, A-4, A-5, A-6; SC-006 census; US4 scenario 7's answer.
- **Inputs:** the IC-01 tree, pack-doctor and the service at `acb4b140`, `git diff 4a88dc66 acb4b140` over contracts and pack-doctor.
- **Output:** `measurements/charter-main.md`, holding:
  - each command, jar commit and output;
  - an owner per problem;
  - the #356 census (0 enhancers, 0 `excluding`, no pack name over 63 characters, 0 `pack_reference_unqualified`);
  - the classifier before-and-after comparison, if IC-06 has landed; otherwise IC-06 adds it;
  - the charter's answer to a cross-closure `specializes_from` cycle.
- **Gate:**
  - any problem with a #356 or #632 shape is fixed in this WP or assigned to IC-05;
  - any other shape stops for the operator (C-004).

### IC-04: Move the pin and the gate to charter main

- **Requirements:** FR-004, FR-005, FR-006; US1 scenarios 1–5.
- **Lock:** `charter_pin.py apply --commit acb4b140…`. It re-derives the manifests, digests, pack pages and built-in digest.
- **Gate:** `CHECKS` gains RELATIONS in the charter's order. The full set requires all five, and an invalid fixture's run may list an ordered subset. The gate fails closed on an unknown name in `checks` or `skipped[].check`, and fault messages name their kind.
- **Tests:**
  - The tests' expected check list stays a literal.
  - Every real-jar test that pinned an old-pin answer is flipped or re-measured, and none is deleted without a replacement.
  - Each remaining house rule keeps a live tripwire.
- **Why atomic:** the lock, `CHECKS` and the real-jar tests cannot be valid at both pins.

### IC-05: Retire the rules with real-jar proofs

- **Requirements:** FR-007, FR-008, FR-009, FR-010; US4 scenarios 1–7.
- **Profile-reference rules:** remove the five profile-reference branches and their own tests.
  - Each of the three copies gets a real-jar refusal test on `directive-references`, `collaboration.operating-procedures` and one of the tactic, toolguide or styleguide lists, each with a positive control.
  - The two house rules get FR-008's acceptance pins, citing #685, with REFERENCES shown to have run plus a sibling refusal.
- **Short-code shim:** remove it from `_reference_keys`. Any remaining parser accepts the kind infix. A real-jar test shows `003` and `foundation::003` are refused.
- **Specialization-cycle rule:** retire it. Add a within-closure RELATIONS refusal with a positive control, and pin the cross-closure answer from IC-03's record, citing #685.

### IC-06: Port the classifier mirror to #661

- **Requirements:** FR-011, NFR-005, US5.
- **Port:** `_exact` and `classify` follow charter main's lower-case run.
- **Test:** `ClassifierConformance` asserts at least 100 cases at the pin and matches `expect` and `rule` on all of them.
- **Before-and-after comparison:** over this repository's packs and valid fixtures, recorded in `measurements/charter-main.md`.
- **Dependency:** the contract it tests is the pin's, so it lands after IC-04.

### IC-07: Docs and changelog

- **Requirements:** FR-012, FR-013; US6.
- **In-scope docs:** the pin, five checks, full-id references, the retired rules and the house rules that remain.
- **Changelog:** the `[Unreleased]` entry gains this Mission's changes and a consumer "What to do" note. There is no new version bump.

## Engineering Alignment

The operator delegated planning ("run the mission semi-autonomously; escalate significant decisions"). This plan takes the squad's slicing with no new decision.
- **Content first.** It is valid at both pins, so the old-pin gate stays green through IC-01 and IC-02.
- **Measure before moving.** IC-03 is the stop point for any unknown problem (C-004).
- **One step for the pin.** The lock, the gate and the real-jar tests move together in IC-04. The retirements (IC-05) and the classifier port (IC-06) follow on the new pin.
- **Merge bar.** The merge bar is the pull request head. Intermediate WP commits may be red at the new pin until IC-05 and IC-06 land, as the operator ruled for the previous Mission's landing.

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
