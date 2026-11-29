# Mission Specification: Bring the pack gate up to charter main

**Mission Branch**: `kitty/mission-pack-doctor-charter-main-01M8M3MJ` (target `feat/pack-doctor-charter-main`, off `main` `f608be11`)
**Created**: 2026-11-29
**Status**: Draft
**Input**: User description: "Follow-up to Mission pack-doctor-alignment-01M88RH1: bring the open-packs gate from charter pin f6f21e4c to charter main acb4b140 (#356, #343 Refs only, charter #673/#632/#661). Target branch feat/pack-doctor-charter-main off main f608be11."

## Intent Summary

Confirmed by the operator in the implementer session on 2026-11-29 (decision `01M8M3PJZYD3A6GJQ271Z1SA0K`).

- **Actor:** the open-packs maintainer, through the PR gate.
- **Trigger:** charter `main` (`acb4b140`) now judges three things the gate does not yet follow, so the nightly charter-main track is red (#343):
  - agent-profile references (charter #673);
  - pack relations (charter #632);
  - file classification in every letter case (charter #661).

  The packs and the gate still follow pin `f6f21e4c`.
- **Outcome:** one reviewed pull request after which the PR gate pins charter `main` `acb4b140` and passes. pack-doctor reports 0 violations, all five checks run (PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP), and nothing is skipped.
- **Rule:** the charter's answer is the rule. A Python rule retires only once the real pack-doctor jar is shown to refuse the same case.
- **Boundaries:**
  - out of scope: the release pin (#345), #335, #161, fixture code edits and enhancer qualification (both measured to be empty);
  - #343 is referenced, never closed, by this Mission's pull request.

### Baseline (measured 2026-11-29 by the pre-spec squad)

- **Charter `main` is `acb4b140`**, 74 commits after the pin `f6f21e4c`.
  - The only commits after `4a88dc66` are #677 (service upload limits), and none of them changes a contract, a schema or pack-doctor.
  - No `service-v*` release exists past `rc.3`.
- **pack-doctor at `4a88dc66` over open-packs `main` `f608be11`** (all packs plus the valid fixtures, `validate --round-trip --full`) exits 1 with 112 violations:
  - 101 `artifact_schema_error`, all at `directive-references[].code`;
  - 11 `round_trip_red`, all knock-ons of the unreadable profiles.

  Only PACK and ROUND_TRIP ran. CLOSURE, REFERENCES and RELATIONS were skipped, because 11 packs' agent profiles cannot be read. So these checks have never judged the profiles, and the count is a floor, not the work.
- **The 101 short codes** sit in 24 agent profiles of 11 packs:
  - packs: architecture, drupal, foundation, java, javascript, pack-authoring, planning-analysis, python, refactoring, testing, writing;
  - forms: 80 are qualified (`foundation::NNN`) and 21 are bare;
  - rewrite: each becomes `DIRECTIVE_NNN` with its qualifier kept, and every rewritten id resolves in the pack it names. No directive id is held by two packs.
- **The other four reference lists** (tactic, toolguide and styleguide references, and operating procedures) already match charter main's patterns.
  - No agent profile is enhanced across packs, so the restated references have nothing to qualify.
  - The only relation edges are 5 step-enhancement `enhances` edges and 7 acyclic `specializes_from` edges.
- **The invalid fixtures:** pack-doctor at `4a88dc66` refuses all five with their current `expected-code` codes. The nightly's `unknown-dependency composition refused 'pack_unreadable'` comes from the service check composing the fixture beside unreadable built-in packs. It is a knock-on, not a fixture change.
- **The classifier mirror:** under charter main's contract, the conformance cases of the Python classifier mirror fail 18 of 82 subtests (#661, lower-case judging). At the pin they pass in full.
- **The gate itself:** with the `4a88dc66` jar it fails closed on every run, because every report lists `RELATIONS`, which the gate does not accept.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - The gate judges the packs at charter main (Priority: P1)

A maintainer opens a pull request. The gate runs charter `main`'s pack-doctor over every pack and valid fixture, with all five checks, and judges the report exactly as the charter writes it.

**Why this priority**: until this lands, every nightly charter-main run is red, and the gate checks the packs against a charter that no longer exists on `main`.

**Independent Test**: run the gate against the pinned jar. It exits 0, and the report lists checks `[PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP]` with nothing skipped.

**Acceptance Scenarios**:

1. **Given** the lock pins charter `main` `acb4b140`, **When** the gate runs over this repository's packs and valid fixtures, **Then** it exits 0 with 0 violations, all five checks are listed in order, and `skipped` is empty.
2. **Given** a report that omits `RELATIONS` for the full set, or lists an unknown check, or lists the checks out of order, **When** the gate judges it, **Then** the gate fails closed and names the fault.
3. **Given** an invalid fixture whose run legitimately leaves out `RELATIONS`, **When** the gate judges it, **Then** the gate accepts it as refused, with its expected code.

---

### User Story 2 - Agent profiles name directives by their ids (Priority: P1)

A pack author reads or writes an agent profile, and each directive reference is the directive's id (`DIRECTIVE_010`, or `foundation::DIRECTIVE_010` across packs), never a short number.

**Why this priority**: charter main refuses short codes, and every pack with such a profile is unreadable to it. That blocks CLOSURE, REFERENCES and RELATIONS for the whole set.

**Independent Test**: no agent profile in any pack or valid fixture holds a directive code that is not a full id, and the schema pass at charter main's contract reports 0 errors.

**Acceptance Scenarios**:

1. **Given** the 24 profiles with short codes, **When** the codes are rewritten, **Then** each one becomes `DIRECTIVE_NNN` with its qualifier kept as written, and the profile's meaning is otherwise unchanged.
2. **Given** the rewritten tree, **When** the gate runs at the current pin, **Then** it still passes. The rewrite is valid at both pins.
3. **Given** the rewritten tree, **When** pack-doctor at charter main judges it, **Then** every reference resolves, with no `pack_reference_*` problem.

---

### User Story 3 - What charter main newly judges is measured before the gate moves (Priority: P1)

After the profiles are readable, the maintainer measures, for the first time, what charter main's pack-doctor reports with CLOSURE, REFERENCES and RELATIONS, and what the charter service reports, before the gate's pin moves.

**Why this priority**: those checks have never judged the profiles. A problem found only after the pin moves would surface mid-change, without a ruling.

**Independent Test**: a recorded measurement shows the report of charter main's pack-doctor and the service check over the rewritten tree. Every problem it lists has an owner.

**Acceptance Scenarios**:

1. **Given** the rewritten tree, **When** charter main's pack-doctor and the service check run over it, **Then** their results are recorded in the Mission.
2. **Given** a problem in that measurement that is a #356 or #632 shape, **When** it is found, **Then** it is fixed in this Mission.
3. **Given** a problem of any other shape, **When** it is found, **Then** it is raised to the operator before work continues.

---

### User Story 4 - Python copies of rules the charter now judges are retired (Priority: P2)

A maintainer reads the schema pass and finds no Python copy of a rule the charter judges at the pin. Each retirement is backed by a real-jar test showing pack-doctor refuses the same case.

**Why this priority**: two answers to one rule drift apart. The charter's answer is the rule.

**Independent Test**: for each retired rule, a real-jar test plants the case and pack-doctor refuses it with the charter's code. The Python rule and its tests are gone.

**Acceptance Scenarios**:

1. **Given** an agent profile reference that is bare and held only by another pack of the closure, or names a pack outside the closure, or names an artifact the named pack does not hold, **When** pack-doctor judges it, **Then** it is refused with `pack_reference_unqualified`, `pack_reference_pack_missing` or `pack_reference_artifact_missing` respectively.
2. **Given** a bare profile reference no pack holds, or a reference qualified with the profile's own pack, **When** pack-doctor judges it, **Then** it is accepted. A test pins that answer and cites spec-kitty/spec-kitty-charter#685, so a charter change turns it red.
3. **Given** a `specializes_from` cycle within one closure, **When** pack-doctor judges it, **Then** RELATIONS refuses it with `specialization_cycle`.

---

### User Story 5 - The classifier mirror follows the charter's letter-case rules (Priority: P2)

A maintainer's schema pass classifies each pack file as charter main's classifier does, in every letter case.

**Why this priority**: the classifier mirror decides which files the schema pass and the service check expect. A mirror that drifts from the charter gives wrong `file_not_held` verdicts.

**Independent Test**: the classifier conformance cases of charter main's contract all pass.

**Acceptance Scenarios**:

1. **Given** charter main's classifier conformance cases, **When** the mirror classifies each one, **Then** every verdict matches the charter's.

---

### User Story 6 - The docs say what the gate does at the new pin (Priority: P3)

A pack author reads the validate-a-pack guide, the contracts page and the changelog, and they describe the gate at charter main: five checks, full-id directive references, which rules stay in Python, and which file types a release bump may rewrite.

**Why this priority**: the docs are how authors learn what the gate refuses.

**Independent Test**: no live doc names the old pin `f6f21e4c`, says the gate runs four checks, or describes a retired rule as current, and the docs gates pass.

**Acceptance Scenarios**:

1. **Given** the guide and the changelog, **When** a reader looks up the gate, **Then** they find the pin `acb4b140`, five checks and the retired rules named as retired.
2. **Given** the guide's release-bump section, **When** a reader looks up what a bump may write, **Then** it names YAML and Markdown inside a pack or valid fixture.

### Edge Cases

- **Main moves again.** If charter `main` moves past `acb4b140` before the pull request lands, the pin stays at `acb4b140` unless the new commits are pack-facing. Then the operator decides (C-002).
- **Conditional RELATIONS.** An invalid fixture's run may leave RELATIONS out, for example when REFERENCES refused it. The fixture judgement accepts a subset, and the full-set judgement does not.
- **Already full ids.** A directive code that is already a full id (`QA_*`, `ACTION_ITEM_ATTRIBUTION`) is left as written.
- **The kind infix.** A reference written with the optional kind infix (`foundation::directive:DIRECTIVE_003`) must still be parsed correctly by any Python code that reads references.
- **Remediate refusals.** `remediate` at charter main refuses a pack with a storage fault, so the restamp at the new pin runs only after the codes are rewritten.

## Requirements *(mandatory)*

### Functional Requirements

| ID | Title | User Story | Priority | Status | Delivery | No-op passable? |
|----|-------|------------|----------|--------|----------|-----------------|
| FR-001 | Directive codes are full ids | As a pack author, I want every short directive code in an agent profile rewritten as the directive's id (`NNN` → `DIRECTIVE_NNN`, qualifier kept), so that charter main can read every profile (#356 Ask 1). | High | Open | [build] | no |
| FR-002 | Restamp after the rewrite | As a maintainer, I want the changed packs' manifests restamped with `pack-doctor remediate`, and their tree digests and pack pages regenerated, so that the gate's manifest and digest checks agree with the rewritten files. | High | Open | [build] | no |
| FR-003 | Measure what charter main newly judges | As a maintainer, I want charter main's pack-doctor (`validate --round-trip --full`) and the charter service check run over the rewritten tree, with their results recorded in the Mission, before the pin moves, so that every newly reported problem is known and owned. | High | Open | [build] | no |
| FR-004 | Pin charter main `acb4b140` | As a maintainer, I want `charter.lock.yaml` to pin charter `main` `acb4b140` (release keys empty), moved with `charter_pin.py apply`, and its comments to name the relations check and this ruling, so that the gate checks the packs against charter main. | High | Open | [build] | no |
| FR-005 | The gate accepts RELATIONS | As a maintainer, I want the gate to accept the report's checks `[PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP]` in that order, to require all five for the full set, and to accept a subset only for an invalid fixture's run, failing closed on an unknown, missing or misordered check, so that the gate judges the report as the charter writes it. | High | Open | [build] | no |
| FR-006 | Real-jar tests follow the new pin | As a maintainer, I want the real-jar tests' check lists, stub reports and pin-specific assertions updated to charter main, and the tests that pinned the old pin's gaps measured afresh, so that the suite tests charter main's actual answers. | High | Open | [build] | no |
| FR-007 | Retire the profile-reference rules | As a maintainer, I want the five Python profile-reference branches retired (the three the charter now judges, and the two stricter house rules by operator ruling `01M8M3NHYPEKR3B1NMKQ0C0SPE`), with their tests, each of the three replaced by a real-jar test of the charter's refusal, so that no Python copy of the rule remains (#356 Ask 4, #348). | High | Open | [build] | no |
| FR-008 | Pin the charter's acceptances | As a maintainer, I want a real-jar test asserting that pack-doctor accepts a bare profile reference no pack holds, and a reference qualified with the profile's own pack, citing spec-kitty/spec-kitty-charter#685, so that a stricter charter turns the test red. | Medium | Open | [build] | no |
| FR-009 | Retire the short-code shim | As a maintainer, I want the Python convention that reads a short code `NNN` as `DIRECTIVE_NNN` removed, and any reference parser that remains to accept the optional kind infix, so that no Python code reads references in a form the charter refuses. | Medium | Open | [build] | no |
| FR-010 | Retire the specialization-cycle rule | As a maintainer, I want the Python `specializes_from` cycle house rule retired, with a real-jar test showing RELATIONS refuses a cycle within one closure (`specialization_cycle`), by operator ruling `01M8M3NX792SNKX0EYTHMNTS36`, so that the charter's answer is the rule. | Medium | Open | [build] | no |
| FR-011 | The classifier mirror follows #661 | As a maintainer, I want the Python classifier mirror to classify every case of charter main's classifier conformance cases as the charter states, including the lower-case run, so that the schema pass and the service check expect the files the charter does. | High | Open | [build] | no |
| FR-012 | Docs follow the new pin | As a reader, I want the validate-a-pack guide, `validate-packs.sh`'s help text, the `--cross-pack` help and the contracts page to describe the gate at charter main: the pin, five checks, full-id directive references and the retired rules, so that authors learn what the gate refuses. | Medium | Open | [build] | no |
| FR-013 | Changelog folded into 3.8.0 | As a reader, I want the unreleased changelog entry for 3.8.0 / 5.8.0 to describe this Mission's changes, with no new version bump, by operator ruling `01M8M3NQW4513JBF90VJH3EQEV`, so that the change is announced in the release it ships in. | Low | Open | [build] | no |
| FR-014 | Fold the #357 landing-review findings | As a maintainer, I want the review findings on #357's landing commits fixed: the guide's and changelog's release-bump allowlist wording (YAML and Markdown only), the charter-track allowlist comment, the 5 curation ledger rows `apply_curation.py --check` reports as differing, and `--check` refusing a `rejects` edge no ledger row accounts for, so that the merged Mission's records and docs stay true. | Medium | Open | [build] | no |

### Non-Functional Requirements

| ID | Title | Requirement | Category | Priority | Status |
|----|-------|-------------|----------|----------|--------|
| NFR-001 | A clean gate | pack-doctor at `acb4b140`, `validate --round-trip --full` over every pack and valid fixture, exits 0. It reports 0 violations, `checks` = `[PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP]`, and an empty `skipped`. | Correctness | High | Open |
| NFR-002 | A clean service check | The charter service check at `acb4b140` exits 0: every registration and composition is accepted, and every non-vacuity case is refused with its expected code. | Correctness | High | Open |
| NFR-003 | Meaning kept by the rewrite | 0 agent profiles change meaning beyond the directive codes. A YAML-load comparison of each rewritten profile against its prior form differs only in `directive-references[].code` values, each `NNN` → `DIRECTIVE_NNN`. | Correctness | High | Open |
| NFR-004 | Idempotent restamp | A second `remediate` run at `acb4b140` over the restamped tree reports 100% of packs `unchanged`. | Reliability | Medium | Open |
| NFR-005 | Classifier conformance | 100% of charter main's classifier conformance cases (82 subtests at `acb4b140`) pass against the Python mirror. | Correctness | High | Open |

### Constraints

| ID | Title | Constraint | Category | Priority | Status |
|----|-------|------------|----------|----------|--------|
| C-001 | Base and target | Work is based on `main` `f608be11` and lands on `feat/pack-doctor-charter-main`. Main is merged into no lane, Mission or coordination branch. | Process | High | Open |
| C-002 | Main pin by ruling | Pin charter `main` `acb4b140` (operator ruling `01M8M3N7MQJD7118YGNTF0W5M2`). If charter `main` moves pack-facing before the pull request lands, the operator decides whether to move again. The release pin stays deferred (#345). | Process | High | Open |
| C-003 | The charter's answer is the rule | Never reshape pack content to suit core. Never keep a Python copy of a rule pack-doctor judges. Retire a rule only after a real-jar test proves pack-doctor refuses the case. | Technical | High | Open |
| C-004 | Unknown problems go to the operator | A problem found by the measurement (FR-003) that is not a #356 or #632 shape is raised to the operator before work continues, never fixed by guess. | Process | High | Open |
| C-005 | Independent review | Each work package and the final result is reviewed by an in-session adversarial reviewer subagent. Its verdict is recorded unforced as `claude::reviewer-renata` (operator allowance `01M8M3P2B0B4W5DNTTWRCRCVBR`). The pull request carries a comment headed "Independent adversarial review (agent)". The implementer never self-approves. | Process | High | Open |
| C-006 | Delivery hygiene | Commits are signed and carry no model names. The CLI's commits are re-signed before each push. The landing is consolidate, then fold to one commit per WP, then re-sign; a force-push of `feat` only with the operator's approval in session (`01M8M3P78VTTHK398D783QBA14`). A draft pull request opens first and is marked ready on green. The operator merges, and auto-merge is never armed. | Process | High | Open |
| C-007 | Keep #343 open | The pull request names #343 only with "Refs", and no text it carries may read as a closing keyword for #343, #345, #348 or #356. #343 closes on the first green nightly after merge (`01M8M3NCWJWGXVARCGWME33NKE`). | Process | High | Open |
| C-008 | No planning-only work packages | Every work package's evidence lands in files on the target branch, so the accept guard sees it (lesson of spec-kitty/spec-kitty#7860). | Process | Medium | Open |

### Key Entities

- **Agent profile:** a pack file `agent_profiles/<id>.agent.yaml`. This Mission changes only its `directive-references[].code` values.
- **Directive reference:** an entry naming a directive by its id, bare in the profile's own pack, or `<pack>::<id>` across packs, optionally with the kind written out (`<pack>::directive:<id>`).
- **The charter lock:** `charter.lock.yaml`, with `commit`, `release_tag`, `jar_sha256` and `pack_doctor_sha256`. At a main pin, only `commit` is set.
- **PackDoctorReport:** pack-doctor's report, with top-level keys `tool`, `inputs`, `checks`, `packs`, `skipped`, `problems` and `summary`. At charter main, `checks` may hold five entries, and `RELATIONS` is listed only when a closure was judged.
- **The classifier mirror:** open-packs' Python copy of the charter's file classifier, held to the charter's conformance cases.
- **House rule:** a rule the schema pass keeps because the charter leaves it to open-packs, each beside its ruling.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR gate at the new pin reports 0 violations, with all five checks run and none skipped, over every pack and valid fixture. — [build] · no-op passable: no
- **SC-002**: The charter service check at the new pin accepts every pack and refuses every invalid fixture as expected. — [build] · no-op passable: no
- **SC-003**: 0 agent profiles hold a directive code that is not a full id. — [build] · no-op passable: no
- **SC-004**: 0 Python rules remain that pack-doctor judges at the pin, and each rule retired in this Mission has a real-jar test of the charter's refusal. — [build] · no-op passable: no
- **SC-005**: After merge, the next nightly charter-main track run is green in all three jobs, and the workflow then shuts issue #343 itself. Observed after the Mission. Not a gate on its pull request. — [build] · no-op passable: no
- **SC-006**: #356's Asks 1, 2 and 4 are met, and Ask 3 is shown empty by a census in the PR body. Every "Done when" item in scope of #348 and #356 is met or deferred with a reason in the PR body. — [build] · no-op passable: no

## Assumptions

- **The pin after `4a88dc66`:** the four commits after it touch no pack-facing code, so `acb4b140`'s pack-doctor judges as `4a88dc66`'s does. This is re-measured at implement time.
- **The cross-pack census:** the 101 rewritten directive ids resolve in the packs they name, and no other reference list needs qualification. This is re-checked by REFERENCES in the measurement (FR-003).
- **The relations census:** RELATIONS is expected to be clean over this tree (0 `overrides` edges, 5 grounded step enhancements on an open mission type, 7 acyclic specializations), but that is unproven until FR-003 measures it.
- **The 11 `round_trip_red`:** they are knock-ons of the unreadable profiles, and they clear with the rewrite and restamp.
- **The service check:** it may report new refusals at charter main (#639's edge-index rules). None is expected, but FR-003 measures it.
- **The classifier port:** it changes no verdict on this repository's own files. The charter's changelog says so for the tree it measured, and FR-011's tests prove it here.
- **No new release:** charter publishes no `service-v*` release during this Mission. If one appears, the pin policy (C-002) still holds.

## Domain Language

- **Directive code / directive reference:** the `code` value of a `directive-references` entry. Canonical: "directive id". Avoid "directive number".
- **Full id:** `DIRECTIVE_NNN` (or another id the directive declares), as opposed to a short code `NNN`.
- **pack-doctor:** the charter's whole-pack checker. Never "pack-check", the retired name.
- **Charter main pin:** a lock whose `commit` is a charter `main` commit and whose release keys are empty.
