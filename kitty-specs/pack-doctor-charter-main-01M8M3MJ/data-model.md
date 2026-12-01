# Data Model: Bring the pack gate up to charter main

This Mission defines no new data. It changes how existing charter-owned shapes are written and judged.

## Directive reference (agent profile)

| Field | Before (`f608be11`) | After |
|---|---|---|
| `directive-references[].code` | `NNN` or `<pack>::NNN` (a short code), or an id such as `QA_*` | `DIRECTIVE_NNN` or `<pack>::DIRECTIVE_NNN`; existing ids unchanged |
| `directive-references[].name`, `.rationale` | unchanged | unchanged |

**Invariant:** the rewrite maps exactly 101 values in exactly 24 files, and changes no other loaded value (NFR-003). Each id resolves in the pack its qualifier names, or in the profile's own pack when bare.

## PackDoctorReport, as the gate judges it

| Key | Rule at `acb4b140` |
|---|---|
| top-level keys | exactly `tool, inputs, checks, packs, skipped, problems, summary` (unchanged) |
| `checks` | an ordered subsequence of `PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP`. The full set lists all five. An invalid fixture's run may list a subset. |
| `skipped[].check` | one of `CLOSURE`, `REFERENCES`, `RELATIONS` (the charter's enum). `skipped` is absent when empty; for the full set it is absent. |
| `problems`, `skipped` | lists (a non-list fails closed; #357 landing) |
| `summary.exit_code` | equals the process exit |

**State:** the gate's verdict is one of three: pass (exit 0), refused (exit 1, the fault named), or cannot judge (exit 2).

## Rules retired, and their replacements

| Python rule | Kind | Replaced by |
|---|---|---|
| A bare profile reference held only by another pack | copy | real-jar `pack_reference_unqualified`, on 3 lists |
| A profile reference to a pack outside the `depends_on` closure | copy | real-jar `pack_reference_pack_missing`, on 3 lists |
| A profile reference to an artifact the named pack does not hold | copy | real-jar `pack_reference_artifact_missing`, on 3 lists |
| A bare profile reference no pack holds | house rule (ruled away) | a real-jar acceptance pin, citing #685 |
| A profile reference qualified with its own pack | house rule (ruled away) | a real-jar acceptance pin, citing #685 |
| Short code `NNN` read as `DIRECTIVE_NNN` (`_reference_keys`) | shim | a real-jar `artifact_schema_error` at `#/directive-references/<n>/code` |
| A pooled `specializes_from` cycle | house rule (ruled away) | real-jar RELATIONS `specialization_cycle` within a closure, plus a cross-closure answer pin citing #685 |

**House rules that remain**, each with a live tripwire:
- the C38 slot;
- an id re-declared at another level (ADR-0053 d6);
- an unheld DRG endpoint (DIV-007);
- `unlisted_nodes` (`01M8BMA8`);
- a missing manifest (`01M8HRXN`).

## Measurement records (`measurements/`, one new file per step)

The plan's IC map names each file and its writer. Together the records hold the following sections, each with its command, jar commit, date and output (or a link to an attached file). Sections 1 and 3 to 6 are in `ic03-charter-main.md`, and section 7 is in `ic05-retire.md`:
1. A-1: `git diff 4a88dc66 acb4b140` over the charter's contracts and pack-doctor.
2. US2 scenario 2: delivered by PR #361 (the old-pin gate and schema pass green), recorded in `measurements/ic01-pr361.md`.
3. pack-doctor at `acb4b140` over the full set: its checks, `skipped`, and problems by code, each with an owner.
4. The service check at `acb4b140`: registration, composition and non-vacuity.
5. The #356 census: enhancers, `excluding` keys, pack-name length, and `pack_reference_unqualified`.
6. The charter's answer to a cross-closure `specializes_from` cycle (US4 scenario 7).
7. The classifier before-and-after verdicts over the packs and valid fixtures (FR-011), written by WP04's review.
