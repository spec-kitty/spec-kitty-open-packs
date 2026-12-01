# Post-plan squad: findings and dispositions (2026-12-01)

The lenses were architect-alphonso, researcher-robbie and randy-reducer (refactoring). All three are in-session subagents, read-only, working on the plan at a6303386. The re-plan also folds the I0 split (decision 01M8S5Y6GQKTNWR9NJZGMYMV6V): FR-001 and FR-002 are delivered by PR #361.

## architect-alphonso (CHANGES REQUESTED)

| # | Sev | Finding | Disposition | Where |
|---|---|---|---|---|
| A1 | HIGH | The occurrence map blocks every modification of this Mission's own records. | accepted | `kitty-specs/pack-doctor-charter-main-01M8M3MJ/**` is manual_review before `kitty-specs/**`, the reason text is corrected, and each IC writes its own new evidence file |
| A2 | HIGH | IC-04's atomic set leaves out the classifier port; no mirror passes both pins' cases. | accepted | IC-04 now includes the classifier port, and the former IC-06 is merged into it |
| A3 | MED | The spec and plan contradict each other on the old-pin gate. | accepted | US2 scenario 2's parenthetical says PR #361 restamps at the pin and runs the full old-pin gate green; writer parity is in R2 |
| A4 | MED | The plan does not say how the pre-pin acb4 jars are obtained. | accepted | IC-03 builds them from a scratch clone at acb4b140 and records the commit; the Technical Context constraint is scoped to gate runs |
| A5 | MED | A second, hand-written classifier oracle exists. | accepted | IC-04 retires or re-derives the hand-written `classify` assertions, so the pin's cases are the only oracle |
| A6 | LOW | The `BUILT_IN_DIGEST` mechanism is described wrongly. | accepted | The Charter Check says it is a literal, expected unchanged, proven by its test |
| A7 | LOW | The four-check prose in `validate-packs.yml`, `charter_pack_doctor.py` and the guide permalinks is not in scope. | accepted | IC-04 owns the code prose and IC-07 the guide permalinks |
| A8 | LOW | C-009's 5 files are not protected mechanically. | accepted | The occurrence map adds per-file do_not_change exceptions |
| A9 | LOW | The quickstart commands do not match the gate. | accepted | The quickstart runs unittest discover per suite and documents the pre-pin jars |

## researcher-robbie (no blocker; three MED amendments)

| # | Sev | Finding | Disposition | Where |
|---|---|---|---|---|
| B1 | MED | RELATIONS faults can hide behind REFERENCES or CLOSURE problems. | accepted | IC-03 does not close while CLOSURE or REFERENCES reports a problem, and it records which roots RELATIONS judged |
| B2 | MED | The cross-closure answer is readable from the code. | accepted | R7 records the prediction (clean); IC-05 uses bare endpoints and asserts RELATIONS is in checks |
| B3 | MED | The #661 port is steps 3, 5 and 6, and 7 changelog paths are not covered by the cases. | accepted | IC-04 and R5 |
| B4 | LOW | The `skipped` rules are misstated. | accepted | data-model.md, R3, and IC-02b (fail closed outside the three names) |
| B5 | LOW | The R3 quote is attributed to the wrong file. | accepted | R3 |
| B6 | LOW | R6 mixes listing with judging. | accepted | R6 |
| B7 | LOW | `remediate` writes identically at both pins. | accepted | R2 (writer parity); #361 restamps at the pin |
| B8 | LOW | R1 leaves out the consequence for the release track. | accepted | R1 |
| B9 | LOW | A failing gate repeats RELATIONS' absence as a second fault. | accepted | IC-02b words it as a consequence |
| B10 | LOW | "24 profiles in 11 packs" reads as the whole set. | accepted | Scale/Scope says 24 of 33 |

## randy-reducer (approve with changes)

| # | Sev | Finding | Disposition | Where |
|---|---|---|---|---|
| C1 | HIGH | IC-04 and IC-05 make conflicting rewrites of the profile-reference real-jar method. | accepted | IC-04 gives it its final table shape and flips its rows; IC-05 only appends rows |
| C2 | HIGH | The `classify` comment is a conflict hotspot. | accepted | IC-04 owns it, written for the end state (C2 and A2 together) |
| C3 | MED | Ownership of the `--cross-pack` help and the docstrings is split. | accepted | IC-05 owns the in-code strings it makes false; IC-07 owns the shell header and docs |
| C4 | MED | The shim is described as an edit to dead code. | accepted | IC-05 deletes the four symbols, and review greps for them |
| C5 | MED | The real-jar builders would multiply. | accepted | One `referencing()` builder, one clean run per source |
| C6 | MED | Two of the five house-rule tripwires are missing. | accepted | IC-04 adds them (re-declared level, DRG endpoint) |
| C7 | MED | Orphan test helpers and tests are left behind. | accepted | IC-05's delete list |
| C8 | LOW | The pooled `known` set. | accepted (optional) | IC-05 |
| C9 | LOW | `judge`'s strict checks assertion is an assumption at the new pin. | accepted | IC-03 records a REFERENCES-refused set's checks |
| C10 | LOW | The retired-test comment dangles between WPs. | accepted | IC-05 owns it (C3) |

## Re-check of 338d22fe

- **randy-reducer: READY once the FR-008 bullet is reworded.** Accepted:
  - IC-04 flips the two existing acceptance rows, and IC-05 adds the #685 citation and a sibling refusal to them, with no new rows.
  - The delete-list rows are anchored by content.
  - IC-02b uses the pinned `skipped` enum, and IC-04 widens it.
- **researcher-robbie: READY.** Optional LOWs, all accepted:
  - IC-02b uses the pinned enum.
  - The 7 changelog paths are named in IC-04.
  - data-model item 2 points at #361's evidence.
- **architect-alphonso: CHANGES REQUESTED.** Accepted:
  - MED, the R2 hold against the AGENTS.md alignment rule: asked the operator, who dropped R2 (decision `01M8S6WVJAGBM78QBN8NAT34G2`). C-010 and the plan match the decision: #361 is ready on green, and #358 still waits for #361 to be on `main`, because it builds on that content.
  - LOW: #361 is merged into `feat` only while based on `f608be11`; otherwise `feat` rebases onto it.
  - LOW: IC-02b uses the pinned enum.
  - LOW: R2 writer parity is restated as a measurement, with NFR-004 as the proof.
  - LOW: the Source Code list marks FR-001 and FR-002's files as delivered by #361.
- randy-reducer and architect-alphonso: READY at cb018d65. Notes for the task writer are folded into IC-05: the acceptance rows with a sibling expect exactly one problem, and the short-code row uses `base::003`.
