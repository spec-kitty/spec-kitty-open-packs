# WP01 evidence: the #357 curation records (IC-02)

Written from WP01's independent review (reviewer-renata, 2026-12-01). The commits are `175bd470` and `ebfc6ec1` (the review's folds), on `feat/pack-doctor-charter-main`. The review ran every command below itself and did not edit the tree.

## Commands and outputs

| Check | Command | Result |
|---|---|---|
| `--check` on the tree | `python3 kitty-specs/pack-doctor-alignment-01M88RH1/curation/apply_curation.py --root . --check` | exit 0 (exit 1 with 5 "differs from the row" faults before WP01) |
| Curation tests | `python3 -m pytest kitty-specs/pack-doctor-alignment-01M88RH1/curation/test_apply_curation.py -q` | 47 passed at `175bd470`; 48 passed at `ebfc6ec1` |
| C-009 | `git diff f608be11 -- <the 5 restored anti-pattern files>` | empty |
| Scope | `git diff 175bd470~1 ebfc6ec1 --stat` | only files under `kitty-specs/pack-doctor-alignment-01M88RH1/curation/`; nothing under `packs/` |
| Rows equal files | YAML-load each file and compare it with `file_body(row)` | equal for all 5 rows |
| Negative control, real tree | `git archive` copy of the tree; re-add `procedure:issue-triage-pass` → `planning-analysis::anti_pattern:child-ticket-checklist-in-the-epic-body` to `packs/internal/drg/fragment.yaml`; run `--check` | exit 1: `internal: no ledger row accounts for this rejects edge procedure:issue-triage-pass -> planning-analysis::anti_pattern:child-ticket-checklist-in-the-epic-body`. The pre-WP01 `apply_curation.py` exits 0 on the same copy. |
| Positive control | the tree as it stands | 274 `rejects` edges from ledger-owning sources, all accounted. The 22 hand-written edges (architecture 6, foundation 9, refactoring 7) come from paradigms, tactics, `DIRECTIVE_054` and `procedure:unfake-an-over-mocked-test`, none of which owns a row, so they stay green. |

## The 5 rows (T001)

| Ledger | Row | Fields that follow the file | Landing commit |
|---|---|---|---|
| ledger-a | `storage-or-wire-format-on-domain-types` | `description`, `good_example`; `merge_note` corrected (the java fromByte comment was rewritten) | `11b12181` |
| ledger-a | `unowned-asynchronous-work` | `description` | `11b12181` |
| ledger-b | `multiple-whens-in-one-scenario` | `bad_example`, `good_example`; `bad_example_source` says each member's example | `11b12181` |
| ledger-b | `shared-mutable-state-between-scenarios` | `description` | `11b12181` |
| ledger-e | `rewriting-history-to-make-every-commit-green` | `description` | `11b12181`, `21ee9c4d` |

Each row carries a `landing_note` that cites its commit. The review checked each note against `git show 11b12181` and `git show 21ee9c4d`, and checked the restored clauses verbatim against the members at `a645ee6e~1`.

## Mutants of the new rule (T002, T003)

| Mutant | Result |
|---|---|
| procedures only | the styleguide-fragment test fails |
| styleguides only | the per-kind and real-tree tests fail |
| one id | 2 tests fail |
| fragment layout only | the per-kind test fails |
| rule off | 3 tests fail |
| no extra edges | 3 tests fail |
| no owner edge | 7 tests fail |
| scope by target instead of source | 7 tests fail, including the tactic positive control and the real tree |
| ignore the pack in the key | survived at `175bd470`; killed at `ebfc6ec1` by `test_a_ledger_written_edge_copied_into_another_pack_is_not_accounted_for` |

`--check` is a manual tool and does not run in CI. These runs and the pytest are its evidence.
