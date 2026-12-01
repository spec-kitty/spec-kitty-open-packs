# Mission Specification: Bring the pack gate up to charter main

**Mission Branch**: `kitty/mission-pack-doctor-charter-main-01M8M3MJ` (target `feat/pack-doctor-charter-main`, off `main` `f608be11`)
**Created**: 2026-11-29
**Status**: Accepted
**Input**: User description: "Follow-up to Mission pack-doctor-alignment-01M88RH1: bring the open-packs gate from charter pin f6f21e4c to charter main acb4b140 (#356, #343 Refs only, charter #673/#632/#661). Target branch feat/pack-doctor-charter-main off main f608be11."

## Intent Summary

The operator confirmed this summary in the implementer session on 2026-11-29 (decision `01M8M3PJZYD3A6GJQ271Z1SA0K`).

- **Actor**: the open-packs maintainer, through the PR gate.
- **Trigger**: charter `main` (`acb4b140`) now judges three things the packs and the gate do not yet follow:
  - agent-profile references (charter #673);
  - pack relations (charter #632);
  - file classification in every letter case (charter #661).

  The packs and the gate still follow pin `f6f21e4c`, so the nightly charter-main track is red (#343).
- **Outcome**: one reviewed pull request, after which the PR gate pins charter `main` `acb4b140` and passes. pack-doctor reports 0 violations, runs all five checks (PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP) and skips none.
- **Rules**: the charter's answer is the rule. Two kinds of retirement follow from it:
  - **A Python copy of a rule the charter judges** retires only after a real-jar test shows pack-doctor refuses the same case.
  - **A house rule** (a rule the charter does not have) retires only by operator ruling. A real-jar test then pins the charter's current answer, which for these cases is an acceptance.
- **Boundaries**:
  - Out of scope: the release pin (#345), #335, #161, and enhancer qualification, which is measured empty.
  - Fixture `expected-code` edits are out of scope by assumption A-6.
  - The pull request refers to #343 and never closes it.

### Baseline (measured 2026-11-29 and 2026-12-01 by the pre-spec and post-spec squads)

- **Charter `main` is `acb4b140`**, 74 commits after the pin `f6f21e4c`.
  - The only commits after `4a88dc66` are #677 (service upload limits). None of them changes a contract, a schema or pack-doctor.
  - No `service-v*` release exists past `rc.3`.
- **pack-doctor at `4a88dc66` over open-packs `main` `f608be11`** (the full set, `validate --round-trip --full`) exits 1 with 112 violations:
  - 101 `artifact_schema_error`, all at `directive-references[].code`;
  - 11 `round_trip_red`.

  Only PACK and ROUND_TRIP ran. CLOSURE, REFERENCES and RELATIONS were skipped, because 11 packs' agent profiles cannot be read. Those three checks have never judged the profiles, so 112 is a floor, not the size of the work.
- **The 101 short codes**:
  - sit in 24 agent profiles of 11 packs: architecture, drupal, foundation, java, javascript, pack-authoring, planning-analysis, python, refactoring, testing and writing;
  - are all 3-digit: 80 are qualified (`foundation::NNN`) and 21 are bare;
  - would each, rewritten as `DIRECTIVE_NNN` with its qualifier kept, resolve in the pack it names;
  - no directive id is held by two packs.
- **The other four reference lists already match charter main's patterns.** These are the tactic, toolguide and styleguide references and the operating procedures.
  - No agent profile is enhanced across packs.
  - No agent profile has an `excluding` key.
  - No pack name is longer than 63 characters.
  - The only relation edges are 5 step-enhancement `enhances` edges and 7 acyclic `specializes_from` edges.
- **The 5 invalid fixtures**: pack-doctor at `4a88dc66` refuses each with its current `expected-code` code.
- **The classifier mirror**: under charter main's contract, its conformance test fails 18 of charter main's 100 classifier cases. At the pin, which has 81 cases, it passes them all.
- **The gate**: with the `4a88dc66` jar it fails closed on every run, because every report lists `RELATIONS`, which the gate does not accept.
- **The curation ledger check** (`apply_curation.py --check`) exits 1 on `f608be11`. 5 ledger rows differ from their anti-pattern files, which the #357 landing commits deliberately restored. Also, 22 of the tree's 299 `rejects` edges are hand-written, and no ledger row accounts for them.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - The gate judges the packs at charter main (Priority: P1)

A maintainer opens a pull request. The gate runs charter `main`'s pack-doctor over the full set, with all five checks, and judges the report exactly as the charter writes it.

**Why this priority**: until this lands, every nightly charter-main run is red, and the gate checks the packs against a charter that no longer exists on `main`.

**Independent Test**: run the gate against the pinned jar. It exits 0, and the report lists checks `[PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP]` with an empty `skipped`.

**Acceptance Scenarios**:

1. **Given** the lock pins charter `main` `acb4b140`, **When** the gate runs over the full set, **Then** it exits 0 with 0 violations, lists all five checks in order, and `skipped` is empty.
2. **Given** a report for the full set that omits `RELATIONS`, **When** the gate judges it, **Then** the gate fails closed and names the missing check.
3. **Given** a report that lists the five checks out of order, **When** the gate judges it, **Then** the gate fails closed and names the order, not an unknown check.
4. **Given** a report that lists a check name the charter does not define, in `checks` or in `skipped[].check`, **When** the gate judges it, **Then** the gate fails closed and names the unknown check.
5. **Given** an invalid fixture's run that legitimately leaves `RELATIONS` out, or lists it in `skipped`, **When** the gate judges it, **Then** the gate accepts it as refused with its expected code.

---

### User Story 2 - Agent profiles name directives by their ids (Priority: P1)

A pack author reads or writes an agent profile. Each directive reference is a full-id reference (`DIRECTIVE_010`, or `foundation::DIRECTIVE_010` across packs), never a short code.

**Why this priority**: charter main refuses short codes. Any pack with such a profile is unreadable to it, and that blocks CLOSURE, REFERENCES and RELATIONS for the full set.

**Independent Test**: compare every agent profile under `packs/` and `tests/fixtures/valid/` with `f608be11`. Exactly the 24 profiles differ, and only in their 101 short directive codes.

**Acceptance Scenarios**:

1. **Given** the 24 profiles with short codes, **When** the codes are rewritten, **Then** each `[<pack>::]NNN` becomes `[<pack>::]DIRECTIVE_NNN` with its qualifier kept as written, and every other loaded value is unchanged.
2. **Given** the rewritten tree, **When** the Python schema pass runs at the old pin's contract with its profile-reference rules (`validate_pack_schemas.py --cross-pack`), before FR-007 retires those rules, **Then** it reports no profile-reference violation. The output is written to the measurement record. This proves every rewritten reference resolves before the rules retire. (PR #361 restamps with the pin's `remediate` and runs the full old-pin gate green; `remediate` writes identically at both pins.)
3. **Given** the rewritten tree, **When** pack-doctor at charter main judges it, **Then** REFERENCES reports no `pack_reference_*` problem on any agent profile.

---

### User Story 3 - What charter main newly judges is measured before the gate moves (Priority: P1)

After the profiles are readable, the maintainer measures, for the first time, what charter main's pack-doctor reports with CLOSURE, REFERENCES and RELATIONS, and what the charter service reports. This happens before the gate's pin moves.

**Why this priority**: those checks have never judged the profiles. A problem found only after the pin moves would surface mid-change, without a ruling.

**Independent Test**: a measurement record in the Mission directory holds the report of charter main's pack-doctor and the service check's output over the rewritten tree, and names an owner for every problem listed.

**Acceptance Scenarios**:

1. **Given** the rewritten and restamped tree, **When** charter main's pack-doctor and the service check run over it, **Then** their results are written to the measurement record.
2. **Given** a problem in that measurement that has a #356 or #632 shape, **When** it is found, **Then** it is fixed in this Mission, and the fix is recorded against the problem.
3. **Given** a problem of any other shape, **When** it is found, **Then** it is raised to the operator before work continues (C-004).

---

### User Story 4 - Copies of rules the charter now judges, and house rules ruled away, are retired (Priority: P2)

A maintainer reads the schema pass and finds no Python copy of a rule the charter judges at the pin. They also find none of the three house rules the operator ruled away. Each retirement has a real-jar test of the charter's answer.

**Why this priority**: two answers to one rule drift apart. The charter's answer is the rule.

**Independent Test**: for each retired rule, a real-jar test plants the case on a fixture and asserts the charter's answer. A same-fixture positive control shows the fixture without the planted case passes. The Python rule and its own tests are gone.

**Acceptance Scenarios**:

1. **Given** an agent-profile reference that is bare and held only by another pack of the root's closure, **When** pack-doctor judges it, **Then** it is refused with `pack_reference_unqualified` on that profile.
2. **Given** an agent-profile reference that names a pack outside the writer's `depends_on` closure, including a pack reached only through `parent_pack`, **When** pack-doctor judges it, **Then** it is refused with `pack_reference_pack_missing` on that profile.
3. **Given** an agent-profile reference that names an artifact the named pack does not hold, **When** pack-doctor judges it, **Then** it is refused with `pack_reference_artifact_missing` on that profile.
4. **Given** scenarios 1 to 3, **When** they are proven, **Then** each is proven on three lists: `directive-references`, `collaboration.operating-procedures` (a separate code path), and one of the tactic, toolguide or styleguide lists.
5. **Given** a bare profile reference no pack holds, or a reference qualified with the profile's own pack, **When** pack-doctor judges it, **Then** it is accepted, while REFERENCES is in `checks` and not in `skipped`. A sibling reference to a missing artifact on the same profile is refused. The test cites spec-kitty/spec-kitty-charter#685.
6. **Given** a `specializes_from` cycle within one closure, **When** pack-doctor judges it, **Then** RELATIONS refuses it with `specialization_cycle`, and the same fixture without the closing edge passes.
7. **Given** two packs that are never in one closure, whose profiles form a `specializes_from` cycle only when pooled by unqualified id (as the retired Python rule pooled them), **When** pack-doctor judges them, **Then** the test pins the charter's current answer, which is recorded in the measurement record before the test is written, and cites spec-kitty/spec-kitty-charter#685.

---

### User Story 5 - The classifier mirror follows the charter's letter-case rules (Priority: P2)

A maintainer's schema pass classifies each pack file as charter main's classifier does, in every letter case.

**Why this priority**: the classifier mirror decides which files the schema pass and the service check expect. A mirror that drifts from the charter gives wrong `file_not_held` verdicts.

**Independent Test**: the conformance test classifies all 100 of charter main's classifier cases and matches the charter's verdict on each. It asserts the case count at the pin, so trimming cases cannot pass it.

**Acceptance Scenarios**:

1. **Given** charter main's 100 classifier conformance cases, **When** the mirror classifies each one, **Then** every verdict and rule matches the charter's.
2. **Given** this repository's packs and valid fixtures, **When** the mirror classifies every file before and after the port, **Then** the before-and-after comparison is recorded, and any changed verdict is explained.

---

### User Story 6 - The docs say what the gate does at the new pin (Priority: P3)

A pack author reads the in-scope docs (defined in FR-012). They describe the gate at charter main:
- the pin and its five checks;
- full-id directive references;
- which rules stay in Python;
- which file types a release bump may rewrite.

**Why this priority**: the docs are how authors learn what the gate refuses.

**Independent Test**: no in-scope doc presents `f6f21e4c` as the current pin, says the gate runs four checks, or describes a retired rule as current, and the docs gates pass.

**Acceptance Scenarios**:

1. **Given** the validate-a-pack guide and the unreleased changelog entry, **When** a reader looks up the gate, **Then** they find the pin `acb4b140`, five checks, and the retired rules named as retired.
2. **Given** the guide's release-bump section and the changelog, **When** a reader looks up what a bump may write, **Then** they find "YAML and Markdown inside a pack or valid fixture".

### Edge Cases

- **Main moves again.** Charter `main` may move past `acb4b140` before the pull request lands. The pin stays at `acb4b140` unless the new commits change a contract, a schema or pack-doctor. Then the operator decides (C-002).
- **RELATIONS left out.** An invalid fixture's run may leave RELATIONS out, or list it in `skipped`, for example when REFERENCES refused the fixture. The fixture judgement accepts this; the full-set judgement does not.
- **Codes already full ids.** A directive code that is already a full id (`QA_*`, `ACTION_ITEM_ATTRIBUTION`) is left as written.
- **The kind infix.** A reference written with the optional kind infix (`foundation::directive:DIRECTIVE_003`) must still be parsed correctly by any Python code that reads references.
- **Restamp order.** `remediate` at charter main refuses a pack with a storage fault, so the restamp at the new pin runs only after the codes are rewritten.
- **`parent_pack` only.** A pack reachable only through `parent_pack` is in the root's closure, but not in the writer's `depends_on` closure. A reference naming it is `pack_reference_pack_missing`.

## Requirements *(mandatory)*

### Functional Requirements

| ID | Title | User Story | Priority | Status | Delivery | No-op passable? |
|----|-------|------------|----------|--------|----------|-----------------|
| FR-001 | Short codes become full ids | As a pack author, I want each of the 101 short directive codes in the 24 agent profiles rewritten as a full id (`[<pack>::]NNN` → `[<pack>::]DIRECTIVE_NNN`, qualifier kept), so that charter main can read every profile (#356 item 1: "rewrite every directive code as the directive's id"). | High | Delivered by PR #361 | [build] | no |
| FR-002 | Restamp after the rewrite | As a maintainer, I want the changed packs restamped with charter main `acb4b140`'s `pack-doctor remediate`, and their tree digests and pack pages regenerated. The resulting diff is bounded to manifests, digests, pack pages and the 24 profiles, and any other rewrite is reported through FR-003. Then the gate's manifest and digest checks agree with the rewritten files. | High | Delivered by PR #361 | [build] | no |
| FR-003 | Measure what charter main newly judges | As a maintainer, I want charter main's pack-doctor (`validate --round-trip --full` over the full set) and the charter service check run over the rewritten tree before the pin moves, so that every newly reported problem is known and owned. The evidence is the record named below, holding each tool's command, jar commit and output. Their results, with an owner per problem, go to `kitty-specs/pack-doctor-charter-main-01M8M3MJ/measurements/ic03-charter-main.md`. The record must show 0 `pack_reference_unqualified` (#356 item 2: "qualify every cross-pack reference in all five lists") and whether the 11 `round_trip_red` cleared. | High | Done | [evidenced-by-run] | n-a |
| FR-004 | Pin charter main `acb4b140` | As a maintainer, I want `charter.lock.yaml` to pin charter `main` `acb4b140`, with the release keys empty, so that the gate checks the packs against charter main. It is moved with `charter_pin.py apply`, after a recorded `git diff 4a88dc66 acb4b140` over the charter's contracts and pack-doctor confirms no pack-facing change. The lock's comments name the relations check and this ruling. | High | Done | [build] | no |
| FR-005 | The gate accepts RELATIONS | As a maintainer, I want the gate to judge the report as the charter writes it, so that a report missing, misordering or inventing a check is refused. In detail: <br>* the report's `checks` must be in the order `[PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP]`; <br>* the full set must list all five; <br>* an invalid fixture's run may list a subset; <br>* the gate fails closed on an unknown, missing or misordered check, in `checks` and in `skipped[].check`; <br>* each fault message names its own kind (missing, order, unknown); <br>* the tests' expected check list is a literal, not derived from the gate. | High | Done | [build] | no |
| FR-006 | Real-jar tests follow the new pin | As a maintainer, I want the real-jar tests to test charter main's actual answers, so that no old-pin answer is silently kept or silently deleted. Their check lists, stub reports and pin-specific assertions follow charter main. Each test that pinned an old-pin answer is either flipped to charter main's answer or kept with a re-measured answer, and none is deleted without a replacement. That covers `test_pack_doctor_does_not_yet_judge_agent_profile_references` and the `*_is_left_to_open_packs` tests. Each of the five house rules that remain (see Supersedes) has a tripwire asserting pack-doctor's current answer at the pin. | High | Done | [build] | no |
| FR-007 | Retire the profile-reference rules | As a maintainer, I want the five Python profile-reference branches retired with their own tests, so that no Python copy of these rules remains (#356 item 4, #348). <br>* Three branches copy rules the charter now judges. Each is replaced by a real-jar test of the charter's refusal on `directive-references`, on `collaboration.operating-procedures`, and on one of the tactic, toolguide or styleguide lists, each with a same-fixture positive control (US4 scenarios 1 to 4). <br>* Two branches are house rules, retired by operator ruling `01M8M3NHYPEKR3B1NMKQ0C0SPE`. FR-008 pins the charter's answer to them. | High | Done | [build] | no |
| FR-008 | Pin the charter's acceptances | As a maintainer, I want a real-jar test asserting that pack-doctor accepts a bare profile reference no pack holds, and accepts a reference qualified with the profile's own pack, so that a stricter charter turns this test red. On the same fixture it asserts that REFERENCES ran (in `checks`, not in `skipped`), and that a sibling reference to a missing artifact is refused. It cites spec-kitty/spec-kitty-charter#685, the issue both operator rulings asked for. | Medium | Done | [build] | no |
| FR-009 | Retire the short-code shim | As a maintainer, I want no Python code to read references in a form the charter refuses. The Python convention that reads a short code `NNN` as `DIRECTIVE_NNN` is removed. Any reference parser that remains accepts the optional kind infix. A real-jar test shows pack-doctor refuses `003` and `foundation::003` with `artifact_schema_error` at `#/directive-references/<n>/code`. | Medium | Done | [build] | no |
| FR-010 | Retire the specialization-cycle rule | As a maintainer, I want the Python `specializes_from` cycle house rule retired by operator ruling `01M8M3NX792SNKX0EYTHMNTS36`, so that the charter's answer is the rule. <br>* A real-jar test shows RELATIONS refuses a cycle within one closure (`specialization_cycle`), with a same-fixture positive control. <br>* The Python rule pooled every pack's edges, so it also caught cycles across closures. This retirement drops that strictness. <br>* A second real-jar test pins the charter's current answer on a cross-closure cycle, citing spec-kitty/spec-kitty-charter#685. | Medium | Done | [build] | no |
| FR-011 | The classifier mirror follows #661 | As a maintainer, I want the Python classifier mirror to give charter main's `expect` and `rule` verdict on all 100 of its classifier conformance cases, including the lower-case run, so that the schema pass and the service check expect the files the charter does. The test asserts at least 100 cases at the pin. A before-and-after verdict comparison over this repository's packs and valid fixtures is recorded. | High | Done | [build] | no |
| FR-012 | Docs follow the new pin | As a reader, I want the in-scope docs to describe the gate at charter main: the pin, five checks, full-id directive references, the retired rules, and the house rules that remain (C38 slot, re-declared id, unheld DRG endpoint, unlisted nodes, missing manifest). The in-scope docs are: <br>* `docs/guides/validate-a-pack.md`; <br>* `docs/guides/contribute-a-pack.md` §5; <br>* `docs/contracts/index.md`; <br>* `scripts/ci/validate-packs.sh`'s header; <br>* the `--cross-pack` help; <br>* the unreleased changelog entry. | Medium | Done | [build] | no |
| FR-013 | Changelog folded into the unreleased entry | As a reader, I want the change announced in the release it ships in, so that consumers know what to do. The `[Unreleased]` entry describes this Mission's changes, with a consumer "What to do" note for directive references written as full ids (DIRECTIVE_018). There is no new version bump: the entry's bumps already cover all 11 changed packs, by operator ruling `01M8M3NQW4513JBF90VJH3EQEV`. | Low | Done | [build] | no |
| FR-014 | Fold the #357 landing-review findings | As a maintainer, I want the merged Mission's records and docs to stay true, so these findings from the review of #357's landing commits get fixed: <br>* The guide's and the changelog's release-bump wording name "YAML and Markdown only". <br>* The 5 curation ledger rows `apply_curation.py --check` reports follow their anti-pattern files. The 5 files stay byte-identical to `f608be11`. <br>* `--check` refuses a `rejects` edge whose source is a styleguide or procedure that owns a ledger row, when no row accounts for it. <br>* Re-adding the edge `35e0107c` removed turns `--check` red, and the 22 hand-written edges stay green. <br>The charter-track allowlist comment needs no change, because `f608be11` already fixed it. | Medium | Done | [build] | no |

### Non-Functional Requirements

| ID | Title | Requirement | Category | Priority | Status | Delivery | No-op passable? |
|----|-------|-------------|----------|----------|--------|----------|-----------------|
| NFR-001 | A clean gate | pack-doctor at `acb4b140`, run with `validate --round-trip --full` over the full set, exits 0. It reports 0 violations, `checks` = `[PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP]`, and an empty `skipped`. | Correctness | High | Done | [build] | no |
| NFR-002 | A clean service check | The charter service check at `acb4b140` exits 0. Every registration and composition is accepted, and every non-vacuity case is refused with its expected code. | Correctness | High | Done | [build] | no |
| NFR-003 | Exactly the code rewrite | Every agent profile under `packs/` and `tests/fixtures/valid/` is compared with `f608be11` by YAML load. Exactly 24 files differ, exactly 101 values change, each `[q::]NNN` → `[q::]DIRECTIVE_NNN`, and every other loaded value is equal. | Correctness | High | Done | [build] | no |
| NFR-004 | A committed, idempotent restamp | `remediate` at `acb4b140` over the committed tree reports 100% of the packs and valid fixtures `unchanged`, and `git status` is clean afterwards. | Reliability | Medium | Done | [build] | no |
| NFR-005 | Classifier conformance | 100 of charter main's 100 classifier conformance cases pass against the Python mirror. The test asserts at least 100 cases at the pin. | Correctness | High | Done | [build] | no |

### Constraints

| ID | Title | Constraint | Category | Priority | Status |
|----|-------|------------|----------|----------|--------|
| C-001 | Base and target | Work is based on `main` `f608be11` and lands on `feat/pack-doctor-charter-main`. Main is merged into no lane, Mission or coordination branch. | Process | High | Done |
| C-002 | Main pin by ruling | Pin charter `main` `acb4b140` (operator ruling `01M8M3N7MQJD7118YGNTF0W5M2`), under the 2026-11-25 ruling that a main pin stands in for a release pin until a release carries pack-doctor. If charter `main` changes a contract, a schema or pack-doctor before the pull request lands, the operator decides whether to move again. The release pin stays deferred (#345). | Process | High | Done |
| C-003 | The charter's answer is the rule | Never reshape pack content to suit core. Never keep a Python copy of a rule pack-doctor judges. A copy retires only after a real-jar test proves pack-doctor refuses the case. A house rule retires only by operator ruling, with a real-jar test pinning the charter's current answer. | Technical | High | Done |
| C-004 | Unknown problems go to the operator | A problem found by the measurement (FR-003) that does not have a #356 or #632 shape is raised to the operator before work continues, never fixed by guess. | Process | High | Done |
| C-005 | Independent review | Each work package and the final result are reviewed by an in-session adversarial reviewer subagent. Its verdict is recorded unforced as `claude::reviewer-renata` (operator allowance `01M8M3P2B0B4W5DNTTWRCRCVBR`). The pull request carries a comment headed "Independent adversarial review (agent)". The implementer never approves its own work. | Process | High | Done |
| C-006 | Delivery hygiene | Commits are signed and carry no model names, and the CLI's commits are re-signed before each push. The landing is: consolidate, fold to one commit per WP, re-sign. A force-push of `feat` happens only with the operator's approval in session (`01M8M3P78VTTHK398D783QBA14`). A draft pull request opens first and is marked ready on green. The operator merges, and auto-merge is never armed. | Process | High | Done |
| C-007 | Keep #343 open | The pull request names #343 only with "Refs". Nothing it carries may read as a closing keyword for #343, #345, #348 or #356. The nightly shuts #343 on its first green run after merge (`01M8M3NCWJWGXVARCGWME33NKE`). | Process | High | Done |
| C-008 | Evidence on the target branch | Every work package's evidence lands in files on the target branch, including the measurement record and the #356 census, so the accept guard sees it (lesson of spec-kitty/spec-kitty#7860). | Process | Medium | Done |
| C-010 | The rewrite lands first, in PR #361 | By operator ruling (decision `01M8S5Y6GQKTNWR9NJZGMYMV6V`), FR-001 and FR-002 land first in their own PR to `main` (#361). The operator dropped ruling R2's hold (decision `01M8S6WVJAGBM78QBN8NAT34G2`: AGENTS.md's alignment rule wins), so #361 is marked ready on green. Until #361 is on `main`, `feat/pack-doctor-charter-main` carries #361's branch by merge, but only while #361 is based on `f608be11`. If #361 is rebased onto a newer `main`, `feat` is instead rebased onto #361's branch (C-001). The landing rebase drops #361's commit once it is on `main`. This Mission's pull request (#358) is not marked ready before #361 is on `main`. | Process | High | Done |
| C-009 | Fixtures and restored files untouched | The `tests/fixtures/invalid/*/expected-code` files and the 5 anti-pattern files restored by #357's landing stay byte-identical to `f608be11`, unless the operator rules otherwise. | Technical | Medium | Done |

**Supersedes.** By operator rulings `01M8M3NHYPEKR3B1NMKQ0C0SPE` and `01M8M3NX792SNKX0EYTHMNTS36`, this Mission reverses two earlier keeps for three rules:
- the two stricter profile-reference house rules ("no pack holds it", the own-pack qualifier);
- the `specializes_from` cycle rule.

Both #348 "Done when" bullet 2 ("the house rules remain") and the previous Mission's `pack-doctor-alignment-01M88RH1#FR-015` kept them. The house rules that remain are:
- the C38 slot;
- the id re-declared at another level (ADR-0053 d6);
- the unheld DRG endpoint (DIV-007);
- `unlisted_nodes` (`01M8BMA8`);
- the missing manifest (`01M8HRXN`).

### Key Entities

- **Agent profile**: a pack file `agent_profiles/<id>.agent.yaml`. This Mission changes only its `directive-references[].code` values.
- **The full set**: every pack under `packs/` plus every valid fixture under `tests/fixtures/valid/`, judged in one gate run.
- **Root's closure**: the packs a root pack reaches over `depends_on` and `parent_pack`. CLOSURE, REFERENCES and RELATIONS judge per root, over this closure.
- **Writer's `depends_on` closure**: the packs a writing pack reaches over `depends_on` only, without `parent_pack`. A reference naming a pack outside it is `pack_reference_pack_missing`.
- **The charter lock**: `charter.lock.yaml`, with `commit`, `release_tag`, `jar_sha256` and `pack_doctor_sha256`. At a main pin, only `commit` is set.
- **PackDoctorReport**: pack-doctor's report, with the top-level keys `tool`, `inputs`, `checks`, `packs`, `skipped`, `problems` and `summary`. At charter main, `checks` may hold five entries. `RELATIONS` is listed only when at least one root was judged, and it may appear in `skipped[].check`.
- **The classifier mirror**: open-packs' Python copy of the charter's file classifier, held to the charter's conformance cases. The schema pass and the service check use it.
- **House rule**: a rule the schema pass keeps because the charter leaves it to open-packs, each written beside its ruling.
- **Measurement record**: the files under `measurements/` in the Mission directory, one new file per step, never modified later. `ic03-charter-main.md` is FR-003's record: the reports, an owner per problem, and the #356 census. `ic01-pr361.md` holds PR #361's evidence. `ic04-pin.md` and `ic05-retire.md` hold the evidence of the pin move and the retirements, written at their reviews.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR gate at the new pin reports 0 violations over the full set, with all five checks run and none skipped. --- [build] · no-op passable: no · status: Done
- **SC-002**: The charter service check at the new pin accepts every pack and refuses every invalid fixture as expected, while the fixtures' `expected-code` files stay unchanged (C-009). --- [build] · no-op passable: no · status: Done
- **SC-003**: 0 agent profiles hold a short directive code, and NFR-003's comparison holds: exactly the 101 values changed in exactly 24 files. --- [build] · no-op passable: no · status: Done
- **SC-004**: 0 Python copies of rules pack-doctor judges at the pin remain. Each rule retired in this Mission has a real-jar test of the charter's answer: a refusal for each copy, and a pinned answer for each house rule ruled away. Each house rule that stays has a live tripwire test. --- [build] · no-op passable: no · status: Done
- **SC-005**: After merge, the next nightly charter-main track run is green in all three jobs, and the workflow then shuts issue #343. This is observed after the Mission, named by its run URL in the Mission's closeout. It is not a gate on the pull request. --- [evidenced-by-run] · no-op passable: n-a · status: Deferred (#343, observed after merge)
- **SC-006**: The #356 items listed below each have their evidence. All of it lands in the measurement records (`ic01-pr361.md` for item 1, `ic03-charter-main.md` for items 2 and 3, `ic05-retire.md` for item 4 and #348's bullets) and is quoted in the PR body. None of them may be deferred without the operator. The numbering follows #356's body as amended by its 2026-11-26 comment and the charter draft `kitty-ops/research/issue-673-open-packs-profile-references.md`. <br>* Item 1, "rewrite every directive code as the directive's id": FR-001 and NFR-003. <br>* Item 2, "qualify every cross-pack reference in all five lists": the FR-003 census, with 0 `pack_reference_unqualified`. <br>* Item 3, "qualify the restated references of cross-pack enhancers": the census shows 0 enhancers. The census also shows 0 `excluding` keys and no pack name over 63 characters. <br>* Item 4, "retire the Python rules once the tripwire fails": FR-006 and FR-007. <br>#348's "Done when" bullets are reported the same way: bullet 1 (the retired rows) by FR-007; bullet 2 (house rules remain) by the Supersedes note; bullet 3 (the help and guide split) by FR-012; bullet 4 (the gate runs `validate --round-trip --full`) by NFR-001. --- [build] · no-op passable: no · status: Done

## Assumptions

Each assumption names the step that checks it.

- **A-1**: The four commits after `4a88dc66` touch no pack-facing code, so `acb4b140`'s pack-doctor judges as `4a88dc66`'s does. *Checked at FR-004*, by a recorded `git diff 4a88dc66 acb4b140` over the charter's contracts and pack-doctor, before `charter_pin.py apply` runs.
- **A-2**: The 101 rewritten directive ids resolve in the packs they name, and no other reference list needs qualifying. *Checked by US2 scenario 2* (the old-pin schema pass, with the Python rules) and by FR-003's REFERENCES run.
- **A-3**: RELATIONS is clean over this tree: 0 `overrides` edges, 5 grounded step enhancements on an open mission type, and 7 acyclic specializations. *Checked at FR-003.*
- **A-4**: The 11 `round_trip_red` are knock-ons of the unreadable profiles, and they clear with the rewrite and restamp. *Checked at FR-003*, after FR-002.
- **A-5**: The service check reports no new refusal at charter main from #639's edge-index rules. *Checked at FR-003.*
- **A-6**: The nightly's `unknown-dependency composition refused 'pack_unreadable'` is the service check composing the fixture beside unreadable built-in packs. It is a knock-on, so no fixture edit is needed. This supersedes decision `01M8HSQ6A1D8XX13E0WZ9ZST1J`'s "fixture updates", which were based on that symptom. *Checked at FR-003* by the service check run (NFR-002). If it does not hold, the fixture edit goes to the operator (C-004, C-009).
- **A-7**: The classifier port changes no verdict on this repository's own files. *Checked at FR-011* by the recorded before-and-after comparison.
- **A-8**: Charter publishes no `service-v*` release during this Mission. *Checked* before the pull request is marked ready. If a release appears, the pin policy (C-002) still holds.

## Domain Language

- **Directive code**: the `code` field of a `directive-references` entry.
- **Directive reference**: the value written in that field, of the form `[<pack>::][directive:]<id>`.
- **Directive id**: the directive artifact's own id, such as `DIRECTIVE_010`. A qualified reference such as `foundation::DIRECTIVE_010` is a reference, not an id.
- **Full-id reference**: a directive reference whose id part is the directive's whole id (`DIRECTIVE_010`, `foundation::DIRECTIVE_010`), not a short code. FR-001, US2 and FR-012 say "full id" in this sense.
- **Tripwire**: a real-jar test that pins the charter's current answer to a case open-packs handles itself (a house rule) or that the charter does not yet judge. It fails when the charter's answer changes.
- **Short code**: a directive code written as a number (`010`, `foundation::010`). Charter main refuses it. Avoid "directive number".
- **The full set**: every pack and valid fixture in one gate run. It is distinct from `--full`, the pack-doctor flag, and from "full id".
- **pack-doctor**: the charter's whole-pack checker. Never "pack-check", the retired name.
- **Charter main pin**: a lock whose `commit` is a charter `main` commit and whose release keys are empty.
