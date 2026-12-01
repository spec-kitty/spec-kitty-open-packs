---
work_package_id: WP05
title: Docs and changelog
dependencies:
- WP04
requirement_refs:
- FR-012
- FR-013
- FR-014
- C-007
planning_base_branch: feat/pack-doctor-charter-main
merge_target_branch: feat/pack-doctor-charter-main
branch_strategy: Planning artifacts for this mission were generated on feat/pack-doctor-charter-main. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/pack-doctor-charter-main unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-pack-doctor-charter-main-01M8M3MJ
base_commit: ff9755604df46728b23600681f24ce3d03f65a18
created_at: '2026-12-01T18:30:09.892214+00:00'
subtasks:
- T021
- T022
- T023
- T024
phase: Phase 4 - Docs
agent: claude
history:
- at: '2026-12-01T16:29:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: scribe-sally
authoritative_surface: docs/guides/validate-a-pack.md
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- docs/guides/validate-a-pack.md
- docs/guides/contribute-a-pack.md
- docs/contracts/index.md
- docs/changelog/CHANGELOG.md
- scripts/ci/validate-packs.sh
role: implementer
tags: []
task_type: implement
---

# Work Package Prompt: WP05 - Docs and changelog

## ⚡ Do This First: Load Agent Profile

Use the `/spk-charter-profile-load` skill to load an agent profile for the role below, and behave according to its guidance before parsing the rest of this prompt. If your host cannot run skills, run `spec-kitty agent profile show <profile-id>` and apply the profile it prints.

- **Role**: `implementer`
- **Profile override**: `scribe-sally`
- **Agent/tool**: `claude`

---

## IMPORTANT: Review Feedback

Check `review_ref` with `spec-kitty agent tasks status --mission pack-doctor-charter-main-01M8M3MJ`. Address every item.

---

## Objectives & Success Criteria

The in-scope docs and the unreleased changelog describe the gate at charter main `acb4b140` (FR-012, FR-013, US6). The release-bump wording names YAML and Markdown (the docs part of FR-014).

**Done when:**
- No in-scope doc presents `f6f21e4c` as the current pin, says the gate runs four checks, or describes a retired rule as current. Released history entries in the changelog keep their text. The `[Unreleased]` entry is not history: its pin and its at-the-pin sentences are rewritten.
- The guide describes full-id directive references (FR-012, US6).
- The docs gates pass:
  - `python3 scripts/docs/check_docs_freshness.py --base origin/main`;
  - `python3 scripts/ci/check_vocabulary.py`;
  - `python3 scripts/docs/gen_pack_reference.py --check`;
  - `python3 -m unittest discover -s tests/docs`.

## Context & Constraints

- **Read:**
  - spec.md (FR-012, FR-013, FR-014, US6);
  - plan.md (IC-07);
  - WP03's and WP04's diffs (what changed: five checks, the retired rules, the remaining house rules).
- **Follow the writing pack's styleguides:** plain, concrete wording; no em-dashes, buzzwords or intensifiers.
- **Page dates:** every changed page bumps its `updated:` date to the day you edit it.
- **The changelog:** the `[Unreleased]` Breaking entry already has PR #361's sub-bullet ("Agent profiles name each directive by its id"). Extend that entry. Do **not** add a version bump (decision `01M8M3NQW4513JBF90VJH3EQEV`).
- **No closing keywords:** none in any text. Use "Refs" for issues.

## Branch Strategy

- **Planning base and merge target:** `feat/pack-doctor-charter-main`. Use the lane from `lanes.json`.
- **Signing:** sign every commit.

## Subtasks & Detailed Guidance

### Subtask T021 - `docs/guides/validate-a-pack.md`

- **The pin:** `acb4b140` (decision `01M8M3N7MQJD7118YGNTF0W5M2`). Replace every `f6f21e4c` in the guide: the charter permalinks (around lines 177, 209, 313 and 351), the lock example's `commit:` (around line 389, the full `acb4b140b0a69172556ad168fe66f54be82297d5`), and "The pin is on charter `main` at `f6f21e4c`" (around line 408). Afterwards `grep -n f6f21e4c docs/guides/validate-a-pack.md` is empty.
- **Five checks:** PACK, CLOSURE, REFERENCES, RELATIONS and ROUND_TRIP. RELATIONS is listed only when a root was judged.
- **Coverage table:** agent-profile references are now judged by REFERENCES.
- **Retired rules:** remove the "until pack-doctor judges them" list. Name the retirements, including the two stricter profile rules and the pooled specialization-cycle rule, by operator ruling, citing spec-kitty/spec-kitty-charter#685.
- **House rules that remain:** the C38 slot, the re-declared id (ADR-0053 d6), the unheld DRG endpoint (DIV-007), `unlisted_nodes`, and the missing manifest.
- **The release-bump bullet:** it accepts "any YAML or Markdown file inside a pack or valid fixture". Other file types are refused, and only a generated pack page may be deleted (FR-014).
- **Full-id directive references (FR-012, US6):** in the agent-profile part of the coverage section, say that a `directive-references` `code` is the directive's id, written `[<pack>::]DIRECTIVE_NNN` (for example `DIRECTIVE_010`, `foundation::DIRECTIVE_003`). A short code (`010`, `foundation::003`) is refused by the schema with `artifact_schema_error`. Cite the charter's #673.

### Subtask T022 - `contribute-a-pack.md` §5 and `docs/contracts/index.md`

- §5's service-check wording follows the main pin ("at the pinned charter release" → the pinned charter commit).
- The contracts page: if it describes directive references, name the full-id form. Otherwise, note it unchanged in the WP's history.

### Subtask T023 - `scripts/ci/validate-packs.sh` header

The header (around lines 28--41) lists the schema pass's remaining house rules and says that pack-doctor judges the rest. Drop "until charter #636" and the profile-reference lines.

### Subtask T024 - Changelog

1. Rewrite the stale parts of the unreleased Breaking entry:
   - the headline's pin ("the packs follow charter `main` at `f6f21e4c`") and the lock text's full commit become `acb4b140` (`acb4b140b0a69172556ad168fe66f54be82297d5`), with the ruling (decision `01M8M3N7MQJD7118YGNTF0W5M2`);
   - in #361's sub-bullet, "The pinned charter accepts both forms, so nothing changes at the pin" is false after WP03. Say instead that the pinned charter refuses a short code, so the rewrite is required;
   - every other sentence of the entry that states an `f6f21e4c` fact as current (for example "At `f6f21e4c` pack-doctor's round trip...", around line 76): restate it at `acb4b140`, or drop it if it no longer holds.
2. Extend the entry with one sub-bullet, "The gate follows charter `main` at `acb4b140`". It covers:
   - five checks, with RELATIONS;
   - the classifier following #661;
   - the retired Python rules (profile references, the specialization cycle) and the house rules that remain;
   - **What to do:** a consumer that reads the report accepts `RELATIONS` in `checks` and `skipped`.
3. FR-014: the existing bump sentence ("the bump accepts every pack file that `remediate` rewrites") gains "(YAML and Markdown only)".
4. Bump `updated:`.

## Definition of Done

- [ ] All four docs and the shell header are updated. No live doc, and no sentence of the `[Unreleased]` entry, names `f6f21e4c` as current.
- [ ] The guide names the full-id form and the short-code refusal.
- [ ] The docs gates pass.
- [ ] No closing keywords appear.
- [ ] Every commit is signed.

## Review Guidance

- The reviewer greps the in-scope docs for `f6f21e4c`, `four checks` and the retired rule names.
- The reviewer runs the docs gates, and reads the changelog sub-bullet against WP03's and WP04's diffs for accuracy.

## Progress & Status

Implement: `spec-kitty agent action implement WP05 --agent claude --mission pack-doctor-charter-main-01M8M3MJ`.
