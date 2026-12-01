# Post-tasks squad: findings and dispositions (2026-12-01)

The lenses were planner-priti, reviewer-renata and implementer-ivan. All three were in-session subagents, read-only, working on the tasks at deb09802. Every finding is accepted and folded. One HIGH (P1) is folded with a different remedy, recorded below with its reason.

## planner-priti (CHANGES REQUESTED)

| # | Sev | Finding | Disposition | Where |
|---|---|---|---|---|
| P1 | HIGH | WP03 ends red, and WP03 and WP04 sit in two lanes, so the red can land alone; the plan still says every WP ends green. | accepted, other remedy | The lane tool keeps disjoint WPs in separate lanes, and a recompute cannot join them, so `lanes.json` is not hand-edited. Instead, the plan's Merge bar states the red exists only on `lane-a`'s branch and inside the consolidate merge, never on `feat`, and nothing fast-forwards `feat` between the two lane merges. The red is stated by name (R4). |
| P2 | MED | WP02's `measurements/**` ownership is wider than its two files; WP04's evidence has no file. | accepted | WP02 owns its two files. The reviews write `ic02-curation.md`, `ic04-pin.md` and `ic05-retire.md` (plan IC map; a code WP may not own a Mission path). The plan's tree comment is fixed. |
| P3 | MED | Any `packs/**` fix must be an explicit C-004 stop. | accepted | plan IC-03 Gate; WP02 C-004 stop (WP02 fixes nothing) |
| P4 | MED | Measure `tests/ci` and `validate-packs.sh` under `acb4b140`'s contract; WP03 names the expected state. | accepted | WP02 T007.5; WP03 Done when |
| P5 | MED | The landing steps: fast-forward `feat` before accept (#7860), the pre-check `git log`, freeze the C-010 rebase, no fast-forward between lane merges. | accepted | plan, Landing steps and Merge bar |
| P6 | MED | WP01's DoD: `--check` is a manual tool, not run in CI. | accepted | WP01 DoD |
| P7 | LOW | WP01's title is truncated by YAML. | accepted | quoted |
| P8 | LOW | WP05's WP01 dependency has no reason. | accepted | dropped; WP01 owns only curation records. plan IC-07 Ordering. |
| P9 | LOW | WP03 may lack `ic03` in its lane. | accepted | WP03 Context: `git show feat:...` |
| P10 | LOW | Fill the acceptance matrix. | accepted | done now (R1) |
| P11 | LOW | Run `validate-encoding`. | accepted | run before commit |

## reviewer-renata (CHANGES REQUESTED)

| # | Sev | Finding | Disposition | Where |
|---|---|---|---|---|
| R1 | HIGH | The acceptance matrix is a stub. | accepted | one real row per FR, NFR and SC, with proof type and evidence; 6 negative invariants (retired names, C-009 files, invalid fixtures, closing keywords, old pin in docs, short codes), deferred to post-consolidation because a recorded judgement is frozen |
| R2 | MED | FR-003's path differs from WP02's. | accepted | spec FR-003 and Key Entities name `ic03-charter-main.md` |
| R3 | MED | The per-IC evidence files were dropped; SC-006 and #348 have no collector. | accepted | plan IC map table; SC-006 names each file; `ic05-retire.md` collects item 4 and #348's bullets |
| R4 | MED | WP03's red is a count, not an identity. | accepted | WP02 records the failing set by name; WP03's DoD compares by name; its review writes the diff into `ic04-pin.md` |
| R5 | MED | The 7 house cases have no fixed verdicts. | accepted | WP04 T017.2 table: `expect`, `rule`, kind, and the changelog line, fixed before the port |
| R6 | MED | WP01's controls cannot catch a narrowed rule; the accounting list is incomplete. | accepted | WP01 T002 (owner edge, `also_rejects`, `also_rejected_by`; the writer's own edges) and T003 (real-tree mutation, styleguide control, both layouts, the fault's names) |
| R7 | MED | The unreleased changelog headline and #361's sub-bullet still describe the old pin. | accepted | WP05 T024.1 |
| R8 | MED | FR-012's full-id references have no docs home. | accepted | WP05 T021 |
| R9 | MED | The grep misses names the deletions leave behind. | accepted | WP04 grep over `scripts/` and `tests/ci/` with the extra patterns; WP03 T013 owns the line 868 header |
| R10 | LOW | WP02's DoD omits A-2, REFERENCES and RELATIONS having run, the `--cross-pack` output, and the comparison command. | accepted | WP02 T006, T007, DoD |
| R11 | LOW | Requirement refs do not match the work. | accepted | SC-003 moved to WP02; WP04 gains FR-012 and C-003; WP03 gains SC-004 |
| R12 | LOW | WP03 tests missing or vague (US1 s3 `assertNotIn`, s5 skipped variant, consequence wording, `parent_pack`, the tripwire table, the mandatory pointer). | accepted | WP03 T009, T011, T012, T014, T015 |
| R13 | LOW | WP03 prose and fixture checks left out. | accepted | WP03 T010 (line 214), DoD (`tests/fixtures/invalid` diff), NFR-004's `unchanged` lines |
| R14 | LOW | WP04 T017.3 is vague. | accepted | WP04 T017.3: delete when covered, keep with a reason, listed |
| R15 | LOW | FR-009's kind-infix clause has no recorded check. | accepted | WP04 T018 history note; `ic05-retire.md` |
| R16 | LOW | WP01 title. | accepted | as P7 |
| R17 | LOW | tasks.md says WP01 and WP02 run in parallel. | accepted | tasks.md: they share `lane-planning` and run one after the other |
| R18 | LOW | Landing requirements have no owner. | accepted | tasks.md and plan: owned by the landing |

## implementer-ivan (implementable after fixes)

| # | Sev | Finding | Disposition | Where |
|---|---|---|---|---|
| I1 | HIGH | The EndToEnd `STUB` writes a four-check literal; WP03 ends red. | accepted | WP03 T011.4 |
| I2 | HIGH | The short-code rows meet a PACK refusal whose `checks` shape is unmeasured. | accepted | WP02 T008.3 measures it; WP03 T012.3 `expected_checks` covers it |
| I3 | MED | No `parent_pack` builder. | accepted | WP03 T012.2 |
| I4 | MED | The REFERENCES-refused shape depends on the set. | accepted | WP02 T008.3 uses the three-pack shape and records the rule |
| I5 | MED | The re-declared-id tripwire does not fit the reference table. | accepted | WP03 T015: its own table |
| I6 | MED | Four-check and release prose missed in the workflow and the docstring. | accepted | WP03 T010.3 |
| I7 | MED | Two `f6f21e4c` spots missed in the guide. | accepted | WP05 T021; NI-005 |
| I8 | MED | The unreleased headline contradicts the new sub-bullet. | accepted | WP05 T024.1, including line 76 |
| I9 | MED | The report holds no per-root verdict. | accepted | WP02 T007.1: inferred, and said so |
| I10 | LOW | The faults do not name a field; name the grounding fields. | accepted | WP01 T001 |
| I11 | LOW | WP01 title. | accepted | as P7 |
| I12 | LOW | The A-1 diff count is 2 on those paths. | accepted | WP02 T005.3 |
| I13 | LOW | The service check reads the lock's classifier. | accepted | WP02 T007.2 sets `CHARTER_CONTRACT_DIR` |
| I14 | LOW | The jar is built twice. | accepted | WP03 T010.4 `CHARTER_WORK_DIR` |
| I15 | LOW | The not-a-list control's fate. | accepted | WP03 T013: kept as a row |
| I16 | LOW | "Separate constants" does not match the code. | accepted | WP03 T012.1 |
| I17 | LOW | The grep matches `.pyc` files. | accepted | WP04 uses `git grep` |
| I18 | LOW | `classify`'s callers are incomplete; the `CompositionChecks` docstring. | accepted | WP04 T016, T018 |
| I19 | LOW | Synthetic asserts turn red with the port. | accepted | WP04 T016: T016 and T017.3 in one commit |

## Re-check (c6586a91)

- **planner-priti: READY.** P1's other remedy closes the risk: `feat` sees either no code lane or both. Two LOW fixes are folded:
  - **P12:** WP03's fallback `git show` reads the Mission branch, not `feat`, because `feat` moves only before accept.
  - **P13:** the plan's Merge bar says that the Mission branch may carry the red between the lane merges, and that this starts no CI run.
- **implementer-ivan: READY.** I1 to I19 are folded, and all 7 house-case verdicts are confirmed against charter `acb4b140`'s rules (steps 1, 3 and 5). Its optional LOW fix and a wording nit are folded:
  - **I20:** WP03 T014.2 asserts the short codes as the not-a-list row does: problem `validation_failed`, violation `artifact_schema_error` at the pointer.
  - **I21:** T011.4 quotes the real message, "pack-doctor did not run RELATIONS".
- **reviewer-renata: CHANGES REQUESTED, then folded.**
  - **R19:** the matrix rows for NFR-001, NFR-002 and NFR-005 are copied from the spec.
  - **R20:** FR-012 is split: the help lists the 3 pooled rules, and the guide names all 5. FR-013 is rewritten from the spec.
  - **R21:** tasks.md names WP02's two files.
  - **R22:** NI-004 also catches the colon form and the repository-qualified form.
  - **R23:** a WP02 failing set that the lock-reading tests could change is handled by WP03's stop clause. No change was needed.
