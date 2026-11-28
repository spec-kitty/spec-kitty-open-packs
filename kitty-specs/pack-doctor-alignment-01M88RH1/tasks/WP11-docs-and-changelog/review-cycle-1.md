---
affected_files: []
cycle_number: 1
mission_slug: pack-doctor-alignment-01M88RH1
reproduction_command:
reviewed_at: '2026-11-28T06:49:38Z'
reviewer_agent: claude::reviewer-renata
wp_id: WP11
---

# WP11 review cycle 1: changes requested

Reviewer: claude::reviewer-renata, an in-session reviewer subagent. Reviewed b741d200..15820475 on lane-e.

## Required

R1. `docs/guides/author-a-charter-pack.md:65-66` says the gate fails a pack whose manifest is "missing or differs". That is false for a missing manifest.
- The pinned jar exits 0 on example-pack with `pack-manifest.yaml` deleted; the charter's `LoadedPack` treats the manifest as Optional.
- In open-packs, `validate_pack` skips every manifest check when there is none. Since WP10 retired `--derived-manifests`, nothing enforces that a manifest is present.
- `validate-a-pack.md:141` is true of the tree but no longer enforced.
- This is a WP10 gap for the operator.

R2. `validate-a-pack.md:177-182` tells authors to list a fileless graph node as a constituent, and the gate refuses that fix:
- `manifest_membership` refuses listed entries the pack does not hold;
- a constituent needs a `path`;
- `remediate` drops such an entry.
- The code's remedy is "declare it in a file the pack holds, or drop the node". The comment at `validate_pack_schemas.py:75-76` repeats the wrong wording.

R3. `validate-a-pack.md:294-295` claims every table row was tried with RealPackDoctor. These rows have no case:
- `manifest_stale`;
- the graph-edge `pack_reference_pack_missing` and `pack_reference_artifact_missing`;
- the step-enhancement `pack_reference_pack_missing`.
- Narrow the claim, or cite check-packs.md for the untested rows.

## Nits

- N1: write `collaboration.operating-procedures`.
- N2: the rule-coverage.md path is `kitty-specs/pack-doctor-coverage-01M7YMQK/research/rule-coverage.md` at the pin.
- N3: name the check-packs.md vs jar disagreement on profile references (spec-kitty-charter#673) where the guide points to check-packs.md.
- N4: `remediate` also drops null and empty keys (decision 01M8A5ZN).
- N5: `docs/artefacts/index.md:136-144` leaves out a line of the real file; copy it in full or mark it as an excerpt.
- N6: the invalid-fixture check runs in step 2 (charter_pack_doctor.py), not step 5.
- N7, writing:
  - the roadmap's "waits on it" sentence is vague;
  - the terms drift (graph edge end / endpoint, the jar of the pin / the pinned jar);
  - the check-packs.md links point at blob/main, not the pin.

## Verified
- Commands, flags, keys, jobs, steps, artifacts, exit codes and report keys match the code and workflows.
- The house rules match WP10's code.
- The numbers 273/15/265 are correct.
- Pin and issue status are correct.
- No protected path is touched, and the kept ADR anchor is justified.
- 0 broken links; the gates are green; the Docs-Freshness-Unchanged trailer is legitimate.
