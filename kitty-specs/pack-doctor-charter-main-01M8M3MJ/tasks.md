# Work Packages: Bring the pack gate up to charter main

**Mission**: `pack-doctor-charter-main-01M8M3MJ` · **Planning base**: `feat/pack-doctor-charter-main` · **Merge target**: `feat/pack-doctor-charter-main`
**Inputs**: [spec.md](spec.md), [plan.md](plan.md), [research.md](research.md), [data-model.md](data-model.md), [quickstart.md](quickstart.md), [occurrence_map.yaml](occurrence_map.yaml), [squads/](squads/)

**Prerequisite, already delivered:** PR #361 rewrote the 101 short directive codes and restamped the packs (FR-001, FR-002; decision `01M8S5Y6GQKTNWR9NJZGMYMV6V`). Its branch is merged into the Mission branch at `2cc55025` (C-010), so every lane starts from rewritten profiles.

**WP slicing against the plan's ICs.** Work-package ownership must not overlap by file, so the plan's concerns map to WPs by the files they own:

| WP | Plan concern | Owns |
|---|---|---|
| WP01 | IC-02: #357 curation findings | the previous Mission's `curation/**` |
| WP02 | IC-03: measure at charter main, plus #361's evidence record | `measurements/ic01-pr361.md`, `measurements/ic03-charter-main.md` |
| WP03 | IC-02b, IC-04 gate, lock and real-jar tests, and IC-05's real-jar proofs | `charter_pack_doctor.py`, `test_charter_pack_doctor.py`, `charter.lock.yaml`, `validate-packs.yml` |
| WP04 | IC-04 classifier port, and IC-05's Python retirements | `validate_pack_schemas.py`, `test_validate_pack_schemas.py` |
| WP05 | IC-07 docs and changelog, plus FR-014's docs wording | the docs, the changelog, `validate-packs.sh` |

**WP03 and WP04 run back to back, in two chained lanes.** The lane tool keeps them in `lane-a` and `lane-b` because their files are disjoint (plan, Merge bar).
- WP03 moves the pin. Its definition of done names the one expected red by name: the failing set WP02 records (predicted: `ClassifierConformance`, 18 of 100 cases). WP04 clears it.
- The red never reaches `feat`. Consolidate merges both lanes before `feat` moves.
- WP03 writes the real-jar proofs, and WP04 then deletes the Python copies. A proof always lands before its deletion (C-003).

**Evidence records (C-008).** WP02 writes `measurements/ic01-pr361.md` and `ic03-charter-main.md`. A code WP may not own a Mission path, so the reviews write the other records: WP01's review writes `ic02-curation.md`, WP03's `ic04-pin.md`, and WP04's `ic05-retire.md`. The orchestrator commits each on the Mission branch.

**Owned by the landing, not a WP:** the acceptance matrix (filled before accept), A-8, SC-005's run URL, SC-006's PR-body quotes, C-005 and C-006.

## Subtask Index

| ID | Description | WP | Parallel |
|----|-------------|----|----------|
| T001 | Ledger rows follow the 5 restored anti-pattern files; the files stay byte-identical | WP01 | |
| T002 | `apply_curation.py --check`: refuse an unaccounted `rejects` edge from a ledger-owning styleguide or procedure | WP01 | |
| T003 | Tests: negative control (the `35e0107c` edge) and positive control (the 22 hand-written edges) | WP01 | |
| T004 | `--check` green on the tree; pytest of the curation tests | WP01 | |
| T005 | Build pack-doctor and the service at charter `main` `acb4b140` in a scratch clone; record A-1's `git diff 4a88dc66 acb4b140` | WP02 | |
| T006 | `measurements/ic01-pr361.md`: #361's evidence (NFR-003, old-pin gate, main 0 violations, `/offering` before and after) | WP02 | [P] |
| T007 | `measurements/ic03-charter-main.md`: pack-doctor over the full set (checks, skipped, problems, which roots RELATIONS judged); service check; `tests/ci`'s failing set under `acb4b140`'s contract, by name | WP02 | |
| T008 | #356 census, the cross-closure cycle answer, and a REFERENCES-refused set's checks; owners per problem (C-004 stop) | WP02 | |
| T009 | Gate faults by kind (missing, order, unknown); `skipped[].check` at the pinned enum; "did not run" as a consequence | WP03 | |
| T010 | Move the pin: `charter_pin.py apply --commit acb4b140...`; lock comments; `validate-packs.yml` and docstring prose | WP03 | |
| T011 | `CHECKS` gains RELATIONS; the `skipped` enum gains RELATIONS; full set requires five; fixture subset accepted | WP03 | |
| T012 | RealPackDoctor builders: `referencing(source, reference)`, `ARTIFACTS`, `pack(level=...)` | WP03 | |
| T013 | Profile-reference table: final shape; flip the 5 rows (3 refusals, 2 acceptances) | WP03 | |
| T014 | Append rows: other lists, short codes, the #685 acceptances with a sibling, the specialization cycles | WP03 | |
| T015 | Tripwires for all 5 remaining house rules; flip or re-measure every other old-pin test | WP03 | |
| T016 | Port `classify` to #661 steps 3, 5 and 6; the `classify` comment for the end state | WP04 | |
| T017 | `ClassifierConformance`: at least 100 cases, `expect` and `rule`; 7 house cases; retire the hand-written classify oracle | WP04 | |
| T018 | Delete the profile-reference rule, its symbols and its tests | WP04 | |
| T019 | Delete the specialization-cycle rule and its tests; trim `test_cross_pack_runs_every_house_rule` | WP04 | |
| T020 | `--cross-pack` help and the `cross_pack_violations` docstring list exactly the 3 rules it runs | WP04 | |
| T021 | `validate-a-pack.md`: pin, permalinks, five checks, retired rules, the remaining house rules, the bump allowlist (YAML and Markdown) | WP05 | |
| T022 | `contribute-a-pack.md` §5 and `docs/contracts/index.md` | WP05 | [P] |
| T023 | `validate-packs.sh` header | WP05 | [P] |
| T024 | Changelog: extend the unreleased entry, with "What to do"; the release-bump wording (FR-014) | WP05 | |

## Work Packages

### WP01 -- Fold the #357 curation findings (IC-02)

- **Prompt:** [tasks/WP01-curation-landing-findings.md](tasks/WP01-curation-landing-findings.md)
- **Goal:** the previous Mission's curation records stay true: `apply_curation.py --check` is green, and it refuses an unaccounted `rejects` edge.
- **Priority:** P2. **Independent test:** `apply_curation.py --root . --check` exits 0; the curation pytest passes; re-adding the `35e0107c` edge turns `--check` red.
- **Subtasks:**
  T001 Ledger rows follow the 5 restored files (WP01)
  T002 `--check` orphan-edge rule, source-scoped (WP01)
  T003 Negative and positive controls (WP01)
  T004 Green on the tree (WP01)
- **Dependencies:** none. **Runs at:** the old pin.
- **Risks:** "fixing" `--check` by reverting the restored files. C-009 and the occurrence map forbid it.

### WP02 -- Measure what charter main newly judges (IC-03)

- **Prompt:** [tasks/WP02-measure-charter-main.md](tasks/WP02-measure-charter-main.md)
- **Goal:** a recorded, owned measurement of charter `main`'s pack-doctor and service over the rewritten tree, before the pin moves.
- **Priority:** P1. **Independent test:** the two measurement files exist, each with commands, the jar commit and outputs, and every problem has an owner.
- **Subtasks:**
  T005 Build the `acb4b140` jars; A-1 diff (WP02)
  T006 `ic01-pr361.md` (WP02)
  T007 `ic03-charter-main.md`: pack-doctor and service (WP02)
  T008 Census, cross-closure answer, REFERENCES-refused checks; C-004 stop (WP02)
- **Dependencies:** none (the lane base carries #361). **Stops for the operator:** any problem that is not a #356 or #632 shape.

### WP03 -- Gate, pin and real-jar tests at charter main (IC-02b, IC-04, IC-05 proofs)

- **Prompt:** [tasks/WP03-gate-pin-real-jar-tests.md](tasks/WP03-gate-pin-real-jar-tests.md)
- **Goal:** the lock pins `acb4b140`; the gate judges the five-check report fail-closed; RealPackDoctor tests charter main's real answers, including every retirement proof.
- **Priority:** P1. **Independent test:**
  - the gate at `acb4b140` exits 0 over the full set;
  - RealPackDoctor is OK;
  - `tests/ci`'s failing set equals WP02's recorded list, by name (predicted: `ClassifierConformance`, 18 of 100); WP04 clears it.
- **Subtasks:**
  T009 Faults by kind; pinned `skipped` enum (WP03)
  T010 Move the pin; prose (WP03)
  T011 RELATIONS in `CHECKS` and `skipped` (WP03)
  T012 Builders (WP03)
  T013 Profile-reference table: shape and flips (WP03)
  T014 Appended rows: proofs and pins (WP03)
  T015 Tripwires; other old-pin tests (WP03)
- **Dependencies:** WP02.
- **Risks:**
  - The atomicity with WP04: the expected red is stated exactly.
  - A RELATIONS skip after a REFERENCES refusal: WP02 records the shape, and `judge` takes `expected_checks` if needed.

### WP04 -- Schema pass at charter main: classifier and retirements (IC-04, IC-05)

- **Prompt:** [tasks/WP04-schema-pass-classifier-retirements.md](tasks/WP04-schema-pass-classifier-retirements.md)
- **Goal:** the Python classifier mirror matches charter main on all 100 cases; no Python copy of a charter-judged rule, nor a ruled-away house rule, remains.
- **Priority:** P1. **Independent test:**
  - `tests/ci` passes in full at `acb4b140`;
  - the retired-name grep over `scripts/` and `tests/ci/` returns nothing (the pattern is in the prompt);
  - `validate-packs.sh` exits 0.
- **Subtasks:**
  T016 Port `classify` (WP04)
  T017 Conformance test and the single oracle (WP04)
  T018 Delete the profile-reference rule (WP04)
  T019 Delete the cycle rule; trim the house-rule test (WP04)
  T020 Help and docstring (WP04)
- **Dependencies:** WP03.

### WP05 -- Docs and changelog (IC-07, FR-014 docs)

- **Prompt:** [tasks/WP05-docs-and-changelog.md](tasks/WP05-docs-and-changelog.md)
- **Goal:** the in-scope docs and the unreleased changelog describe the gate at charter main, and the release-bump wording names YAML and Markdown.
- **Priority:** P3. **Independent test:** no in-scope doc presents `f6f21e4c` as current or says four checks; the docs gates pass.
- **Subtasks:**
  T021 The validate-a-pack guide (WP05)
  T022 Contributing §5 and the contracts page (WP05)
  T023 `validate-packs.sh` header (WP05)
  T024 Changelog (WP05)
- **Dependencies:** WP04.

## Parallel opportunities

- WP01 and WP02 own disjoint files, but both are planning WPs, so they share `lane-planning` (the main checkout) and run one after the other.
- WP03 → WP04 → WP05 run in sequence.
