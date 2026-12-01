---
schema_version: 1
artifact_type: spec-kitty.analysis-report
command: /spec-kitty.analyze
mission_slug: pack-doctor-charter-main-01M8M3MJ
mission_id: 01M8M3MJYJT572KY6H37VK4VN9
generated_at: '2026-12-01T16:52:12.517435+00:00'
analyzer_agent: unknown
input_artifacts:
  spec.md:
    path: .worktrees/pack-doctor-charter-main-01M8M3MJ-coord/kitty-specs/pack-doctor-charter-main-01M8M3MJ/spec.md
    sha256: 264e19649403754ec0814b7ff6eeb25c07f7d4c79383dc815f350e1a370d0056
  plan.md:
    path: .worktrees/pack-doctor-charter-main-01M8M3MJ-coord/kitty-specs/pack-doctor-charter-main-01M8M3MJ/plan.md
    sha256: 9967c92788cd37872a0391cf58f5386b1b40df8a33aa1c8bfc11de02d977f79f
  tasks.md:
    path: .worktrees/pack-doctor-charter-main-01M8M3MJ-coord/kitty-specs/pack-doctor-charter-main-01M8M3MJ/tasks.md
    sha256: b1194250d437a65181c3a0251329ce7d849959b6f40fb066486c3e17eef68d02
  charter:
    path: .kittify/charter/charter.yaml
    sha256: efcfe1f5ac18032e213f3962fe660e8ea93b377b55562edf5265c2f6d8ac3ce7
verdict: ready
issue_counts:
  low: 5
  high: 0
  critical: 0
  medium: 1
  info: 0
findings:
- id: I1
  severity: medium
  category: inconsistency
  summary: "FR-002 says the packs are restamped with acb4b140's remediate; PR #361 restamped with the f6f21e4c jar, so the claim rests on writer parity (research R2), which NFR-004 checks only in WP03."
- id: I2
  severity: low
  category: inconsistency
  summary: 'C-004 stops only on a problem without a #356 or #632 shape; WP02 and plan IC-03 stop on every problem. The tasks are stricter than the spec.'
- id: U1
  severity: low
  category: underspecification
  summary: FR-009 names foundation::003; the real-jar fixture has no foundation pack and uses base::003 as a stand-in (documented in WP03 T014.2 and plan IC-05).
- id: U2
  severity: low
  category: underspecification
  summary: FR-009's kind-infix clause is checked only by WP04's history note and the ic05 record, not by a test.
- id: C1
  severity: low
  category: coverage
  summary: C-001, C-005 and C-006 map to no WP; tasks.md and plan assign them to the landing, so they are tracked but not task-covered.
- id: A1
  severity: low
  category: ambiguity
  summary: plan.md's Performance Goal ('the real-jar tests add at most about 30 s') is approximate, and no requirement or matrix row measures it.
---

## Specification Analysis Report

Mission `pack-doctor-charter-main-01M8M3MJ` at `bfbb88d5`. The inputs are spec.md, plan.md, tasks.md, WP01 to WP05, acceptance-matrix.json and `.kittify/charter/charter.md`. The post-tasks squad (planner, reviewer and implementer) returned READY on these artifacts before this pass.

| ID | Category | Severity | Location(s) | Summary | Recommendation |
|----|----------|----------|-------------|---------|----------------|
| I1 | Inconsistency | MEDIUM | spec.md FR-002 (L173); plan Prerequisite | FR-002 says the restamp used `acb4b140`'s `remediate`. PR #361 restamped with the `f6f21e4c` jar. That is equivalent only if `remediate` writes the same output at both pins (R2, B7). | Proceed. WP03's T010 and NFR-004 (`apply` at `acb4b140` leaves every pack `unchanged`) prove the parity, and `ic04-pin.md` records it. If it fails, it is a C-004 stop. Optionally reword FR-002 at landing. |
| I2 | Inconsistency | LOW | spec.md C-004 (L204); WP02 C-004 stop; plan IC-03 Gate | The spec stops only on problems without a #356 or #632 shape. The tasks stop on any problem, because WP02 owns no fix surface. | Proceed. The tasks are stricter, so the risk is covered. |
| U1 | Underspecification | LOW | spec.md FR-009; WP03 T014.2 | `foundation::003` is replaced by `base::003` in the fixture. | Proceed. The stand-in is stated in the plan and in WP03. |
| U2 | Underspecification | LOW | spec.md FR-009; WP04 T018 | No test covers "a remaining parser accepts the optional kind infix". Only the reviewer's record does. | Proceed. `ic05-retire.md` lists the remaining parsers, and the matrix's FR-009 row cites it. |
| C1 | Coverage | LOW | spec.md C-001, C-005, C-006 | These constraints have no WP `requirement_refs`. | Proceed. tasks.md ("Owned by the landing") and the plan's landing steps own them. |
| A1 | Ambiguity | LOW | plan.md Technical Context, Performance Goals | "About 30 s" is not measured anywhere. | Proceed. It is a plan goal, not a requirement. The pre-PR squad can compare the CI job durations. |

**Coverage Summary Table:**

| Requirement Key | Has Task? | Task IDs | Notes |
|-----------------|-----------|----------|-------|
| FR-001 short-codes-become-full-ids | yes | WP02 (T006) | Delivered by #361; evidence in `ic01-pr361.md` |
| FR-002 restamp-after-the-rewrite | yes | WP02 (T006), WP03 (T010) | See I1 |
| FR-003 measure-charter-main | yes | WP02 (T005, T007, T008) | `[evidenced-by-run]` |
| FR-004 pin-charter-main | yes | WP03 (T010) | |
| FR-005 gate-accepts-relations | yes | WP03 (T009, T011) | |
| FR-006 real-jar-tests-follow-pin | yes | WP03 (T012, T013, T015) | |
| FR-007 retire-profile-reference-rules | yes | WP03 (T013, T014), WP04 (T018) | Proof before deletion (C-003) |
| FR-008 pin-charter-acceptances | yes | WP03 (T014) | Sibling pointer is mandatory |
| FR-009 retire-short-code-shim | yes | WP03 (T014), WP04 (T018) | `_reference_keys` at validate_pack_schemas.py:1172; U1, U2 |
| FR-010 retire-specialization-cycle | yes | WP03 (T014), WP04 (T019) | |
| FR-011 classifier-follows-661 | yes | WP04 (T016, T017) | 7 house cases fixed |
| FR-012 docs-follow-pin | yes | WP04 (T020), WP05 (T021–T023) | |
| FR-013 changelog-unreleased | yes | WP05 (T024) | |
| FR-014 fold-357-findings | yes | WP01 (T001–T004), WP05 (T021, T024) | |
| NFR-001 clean-gate | yes | WP03 | |
| NFR-002 clean-service-check | yes | WP02 (T007), WP03 | |
| NFR-003 exactly-the-rewrite | yes | WP02 (T006) | |
| NFR-004 idempotent-restamp | yes | WP03 (T010) | |
| NFR-005 classifier-conformance | yes | WP04 (T017) | |
| SC-001 to SC-004, SC-006 | yes | WP02 to WP05 | SC-006 is split across three records |
| SC-005 nightly-green | no (landing) | — | `[evidenced-by-run]`, closeout |
| C-002, C-003, C-004, C-007, C-008, C-009, C-010 | yes | WP01 to WP04 | |
| C-001, C-005, C-006 | no (landing) | — | C1 |

**Charter Alignment Issues:** none.
- **The pin:** it names charter `main` on demand by operator ruling `01M8M3N7MQJD7118YGNTF0W5M2`, which the charter allows ("the charter's `main` HEAD only on demand").
- **ADRs:** no new architectural decision is made. The retirements follow ADR 2026-11-19-3 and the operator rulings recorded under `decisions/`, and no ADR is edited (plan, Charter Check).
- **Gates:** they stay fail-closed. The changelog entry for the user-facing change is WP05's job.

**Unmapped Tasks:** none. T001 to T024 each map to at least one requirement.

**Metrics:**
- Total requirements: 14 FR, 5 NFR, 10 C, 6 SC (35)
- Total tasks: 24 subtasks in 5 WPs
- Coverage: 31 of 35 have at least one task (89%). The 4 without (C-001, C-005, C-006, SC-005) are owned by the landing.
- Ambiguity count: 1
- Duplication count: 0
- Critical issues count: 0

### Next Actions
- No CRITICAL or HIGH findings: the verdict is **ready**. Proceed to `/spec-kitty.implement`, starting with lane-planning (WP01 and WP02).
- I1 is checked during implementation by WP03's NFR-004 run. A failure there is a C-004 stop for the operator.
