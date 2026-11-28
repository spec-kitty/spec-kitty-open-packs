---
affected_files: []
cycle_number: 2
mission_slug: pack-doctor-alignment-01M88RH1
reproduction_command:
reviewed_at: '2026-11-28T19:36:53Z'
reviewer_agent: claude::reviewer-renata
wp_id: WP11
---

# WP11 review cycle 2: changes requested

Reviewer: claude::reviewer-renata, an in-session reviewer subagent. Reviewed the fold b744ab07, d645a826.

## Required

R4. The fold weakened `tests/ci/test_validate_pack_schemas.py:618` (`test_pack_level_structure_needs_a_descriptor_and_a_preset_id_equal_to_its_stem`).
- `write_pack` now writes a manifest by default, so the README branch of the descriptor rule (`validate_pack_schemas.py:1012`) is no longer tested.
- Evidence: mutating the condition to `(MANIFEST_NAME,)` passes the new suite, while the old test file fails on it.
- Fix: pass `validator.MANIFEST_NAME: None` in that `write_pack` call.

## Nits

- N8: `CHANGELOG.md:59` says "#343 closes on the next green nightly run". Decision 01M8HSQ6A1D8XX13E0WZ9ZST1J says it stays open until the follow-up Mission brings the gate up to charter main.
- N9: `docs/contracts/index.md:66-71` should also name the missing-manifest refusal (house rule, decision 01M8HRXNHS6BR5NMN4JDW7FC7X).

## Verified
- R1-R3, N1-N7 and the decisions are fixed or respected, with evidence:
  - the house rule refuses real packs and valid fixtures and exempts only `tests/fixtures/invalid/*`;
  - the new real-jar tests are non-vacuous (proven by mutation);
  - 132 links, 0 broken;
  - all gates are green.
