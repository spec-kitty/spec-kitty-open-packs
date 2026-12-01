---
work_package_id: WP01
title: 'Fold the #357 curation findings'
dependencies: []
requirement_refs:
- FR-014
- C-009
planning_base_branch: feat/pack-doctor-charter-main
merge_target_branch: feat/pack-doctor-charter-main
branch_strategy: Planning artifacts for this mission were generated on feat/pack-doctor-charter-main. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/pack-doctor-charter-main unless the human explicitly redirects the landing branch.
subtasks:
- T001
- T002
- T003
- T004
phase: Phase 1 - Independent fixes
agent: claude
history:
- at: '2026-12-01T16:29:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: python-pedro
authoritative_surface: kitty-specs/pack-doctor-alignment-01M88RH1/curation/
create_intent: []
execution_mode: planning_artifact
model: ''
owned_files:
- kitty-specs/pack-doctor-alignment-01M88RH1/curation/**
role: implementer
tags: []
task_type: implement
---

# Work Package Prompt: WP01 - Fold the #357 curation findings

## ⚡ Do This First: Load Agent Profile

Use the `/spk-charter-profile-load` skill to load an agent profile for the role below, and behave according to its guidance before parsing the rest of this prompt. If your host cannot run skills, run `spec-kitty agent profile show <profile-id>` and apply the profile it prints.

- **Role**: `implementer`
- **Profile override**: `python-pedro`
- **Agent/tool**: `claude`

---

## IMPORTANT: Review Feedback

Check `review_ref` with `spec-kitty agent tasks status --mission pack-doctor-charter-main-01M8M3MJ`. Address every item.

---

## Objectives & Success Criteria

This WP keeps the previous Mission's curation records true (FR-014; the #357 landing review).

- `python3 kitty-specs/pack-doctor-alignment-01M88RH1/curation/apply_curation.py --root . --check` exits 0. On `main` `f608be11` it exits 1 with 5 "differs from the row" faults.
- `--check` refuses a `rejects` edge whose **source** is a styleguide or procedure that owns a ledger row, when no ledger row accounts for that edge.
- Re-adding the edge that commit `35e0107c` removed turns `--check` red. This is the negative control.
- The 22 hand-written `rejects` edges stay green. This is the positive control.
- The 5 anti-pattern files restored by #357's landing stay **byte-identical** to `f608be11` (C-009). The occurrence map marks them `do_not_change`.

## Context & Constraints

- **Read first:**
  - spec.md (FR-014, C-009);
  - plan.md (IC-02);
  - research.md (R8);
  - `kitty-specs/pack-doctor-charter-main-01M8M3MJ/squads/post-spec.md` (R4, R5).
- **The 5 rows that differ:** the landing commits `11b12181` and `21ee9c4d` restored content in these files without updating their ledger rows:
  - `ledger-a-foundation.yaml`: `storage-or-wire-format-on-domain-types`, `unowned-asynchronous-work`;
  - `ledger-b-testing-writing.yaml`: `multiple-whens-in-one-scenario`, `shared-mutable-state-between-scenarios`;
  - `ledger-e-internal-qa.yaml`: `rewriting-history-to-make-every-commit-green`.
- **The fix direction is fixed:** the **rows follow the files**. Never revert or edit the anti-pattern files.
- **The `35e0107c` edge:** `procedure:issue-triage-pass` → `planning-analysis::anti_pattern:child-ticket-checklist-in-the-epic-body`, in `packs/internal/drg/fragment.yaml`. Decision `01M89PV9YNGP5YCABX4HJ8Y1MW` merged that entry into `meta-tracker-as-canonical-parent` only. `procedure:issue-triage-pass` owns ledger rows in ledger-c and ledger-e.
- **The 22 hand-written edges:** they come from paradigms, tactics, `DIRECTIVE_054` and `procedure:unfake-an-over-mocked-test` (architecture 6, foundation 9, refactoring 7). They all target ledger-created anti-patterns. **None has a source that owns a ledger row**, which is why the scope is the **source** only.
- **This is a `planning_artifact` WP.** Every owned file is under `kitty-specs/pack-doctor-alignment-01M88RH1/curation/`, which the occurrence map marks `manual_review`.

## Branch Strategy

- **Planning base and merge target:** `feat/pack-doctor-charter-main`.
- **Workspace:** the lane worktree assigned in `lanes.json` (`spec-kitty agent action implement WP01 --agent claude --mission pack-doctor-charter-main-01M8M3MJ`). Do not pick a base yourself.
- **Signing:** sign every commit (`git commit -S`). No model names in commits.

## Subtasks & Detailed Guidance

### Subtask T001 - Ledger rows follow the 5 restored files

1. Run `apply_curation.py --root . --check` and capture the 5 faults. Each names the ledger file, the row and the file ("... differs from the row"), not the field. The squad measured the fields that differ:
   - ledger-a `storage-or-wire-format-on-domain-types`: `description`, `good_example`;
   - ledger-a `unowned-asynchronous-work`: `description`;
   - ledger-b `multiple-whens-in-one-scenario`: `bad_example`, `good_example`;
   - ledger-b `shared-mutable-state-between-scenarios`: `description`;
   - ledger-e `rewriting-history-to-make-every-commit-green`: `description`.

   Confirm each by diffing the row against its file.
2. For each fault, update **the ledger row** so it equals the anti-pattern file's current content. That is the `description`, `bad_example`, `good_example` or merged text, as the check compares it. Keep the row's grounding fields (`description_source`, `good_example_source`, `bad_example_source`), and re-check that each still grounds the restored text. If the restore changed the grounding's basis, add one sentence citing the landing commit (`11b12181` or `21ee9c4d`).
3. Do **not** touch `packs/**`. Confirm with `git diff --stat -- packs/` (empty).
4. **Validation:** `--check` reports none of those 5 faults.

### Subtask T002 - `--check` refuses an unaccounted `rejects` edge (source-scoped)

1. Read how `apply_curation.py` builds its expected graph from the ledgers: the owner edge for each row, plus `also_rejects`.
2. Add a check over every pack's DRG fragment (both graph layouts, as `apply_curation.py` already handles them). For each `rejects` edge whose **source** is a styleguide or procedure that **owns at least one ledger row**, require a ledger row that accounts for it. A row accounts for an edge in any of these ways (see `owner_urn`, `edge_target` and `extra_edges`, about lines 374--503):
   - the row's owner edge;
   - an `also_rejects` entry;
   - an `also_rejected_by` entry (an extra edge with its own owner, pack and reason).

   Build the accounted set from exactly the edges `apply_curation.py` itself would write, so the check and the writer cannot disagree. Otherwise report a fault naming the pack, the source, the target, and "no ledger row accounts for this rejects edge".
3. Do **not** scope by target. All 22 hand-written edges target ledger-created anti-patterns, so a target scope would refuse legitimate edges (post-spec R5 re-check).
4. **Validation:** `--check` on the tree stays green.

### Subtask T003 - Tests: negative and positive controls

In `test_apply_curation.py`, with pytest, as the file already is:
1. **Negative control on the real tree:** copy the repository's `packs/` and the ledgers to a temporary directory, re-add the `35e0107c` edge `procedure:issue-triage-pass` → `planning-analysis::anti_pattern:child-ticket-checklist-in-the-epic-body` to `packs/internal/drg/fragment.yaml`, and run `--check --root <copy>`. Assert it fails, and that the fault names the pack (`internal`), the source and the target.
2. **Negative control, styleguide source:** in the copy, add a `rejects` edge from a styleguide that owns a ledger row to an anti-pattern no row of it names. Assert the fault. (A rule that only looks at procedures, or at one id, fails this.)
3. **Negative control, per layout:** one case for a `drg/fragment.yaml` pack and one for a per-kind `*.graph.yaml` pack. If the tree has only one layout among ledger-owning sources, build the other in the copy.
4. **Positive controls:**
   - a hand-written edge whose source owns no ledger row (for example a tactic → a ledger anti-pattern) passes;
   - an edge that an `also_rejected_by` entry accounts for passes;
   - the unmodified tree passes (the 22 hand-written edges).
5. **Row-follows-file:** one test showing a row that differs from its file is reported. This exists already; keep it.

### Subtask T004 - Green on the tree

- Run `python3 kitty-specs/pack-doctor-alignment-01M88RH1/curation/apply_curation.py --root . --check` (exit 0) and `python3 -m pytest kitty-specs/pack-doctor-alignment-01M88RH1/curation/test_apply_curation.py -q`.
- Confirm C-009: `git diff f608be11 -- packs/foundation/anti_patterns/storage-or-wire-format-on-domain-types.anti-pattern.yaml packs/foundation/anti_patterns/unowned-asynchronous-work.anti-pattern.yaml packs/testing/anti_patterns/multiple-whens-in-one-scenario.anti-pattern.yaml packs/testing/anti_patterns/shared-mutable-state-between-scenarios.anti-pattern.yaml packs/internal/anti_patterns/rewriting-history-to-make-every-commit-green.anti-pattern.yaml` is empty.

## Definition of Done

- [ ] `--check` exits 0 on the tree. It is a manual tool, not run in CI, so the reviewer's run and the pytest are the evidence. The review records both in `measurements/ic02-curation.md`.
- [ ] The negative control fails `--check`, and the positive control passes.
- [ ] The 5 restored files are byte-identical to `f608be11`.
- [ ] Only files under `kitty-specs/pack-doctor-alignment-01M88RH1/curation/` changed.
- [ ] Every commit is signed.

## Risks & Mitigations

- **Weakening by reverting files:** forbidden (C-009). The reviewer diffs the 5 files.
- **An over-broad edge rule:** scope by source, and prove it with the 22-edge positive control.

## Review Guidance

- The reviewer re-runs `--check`, the curation pytest, and the C-009 diff.
- The reviewer mutates the tree to re-add the `35e0107c` edge, confirms red, then reverts.
- The reviewer narrows the new rule (procedures only), and confirms the styleguide control fails.
- The reviewer writes `measurements/ic02-curation.md` with the commands and outputs, and the orchestrator commits it on the Mission branch.
- The reviewer checks that the row edits copy the files verbatim and add no new grounding claims.

## Progress & Status

Implement: `spec-kitty agent action implement WP01 --agent claude --mission pack-doctor-charter-main-01M8M3MJ`.
