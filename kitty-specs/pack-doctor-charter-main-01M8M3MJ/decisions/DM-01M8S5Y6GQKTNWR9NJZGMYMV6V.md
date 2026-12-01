# Decision Moment `01M8S5Y6GQKTNWR9NJZGMYMV6V`

- **Mission:** `pack-doctor-charter-main-01M8M3MJ`
- **Origin flow:** `plan`
- **Slot key:** `plan.landing.split_rewrite_pr`
- **Input key:** `split_rewrite_pr`
- **Status:** `resolved`
- **Created:** `2026-12-01T16:10:23.127301+00:00`
- **Resolved:** `2026-12-01T16:10:25.972680+00:00`
- **Resolved by:** `operator (relayed by the dispatcher as I0, confirmed in the implementer session)`
- **Opened by:** `claude::implementer-ivan`
- **Other answer:** `false`

## Question

Split FR-001 (the directive-code rewrite) and FR-002 (restamp) out into their own PR to main, landed first (operator ruling I0 relayed by the dispatcher, 2026-12-01: charter main's GET /offering answers 500 pack_unreadable until the short codes are rewritten)?

## Options

- Confirm split as described
- Confirm, restamp at acb4b140
- Don't split

## Final answer

Confirm split as described: a new branch off main carries only the rewrite plus a restamp with the pinned f6f21e4c remediate, so it passes main's old-pin gate; the main-pin answer (acb4b140/4a88dc66 jar) is shown in its PR body. Signed, changelog in the unreleased entry, Refs #356 and Refs #343 only, its own adversarial review comment, ready on green, dispatcher told. #358 rebases on top; the Mission's FR-001/FR-002 are delivered by that PR.

## Rationale

_(none)_

## Change log

- `2026-12-01T16:10:23.127301+00:00` - opened
- `2026-12-01T16:10:25.972680+00:00` - resolved (final_answer="Confirm split as described: a new branch off main carries only the rewrite plus a restamp with the pinned f6f21e4c remediate, so it passes main's old-pin gate; the main-pin answer (acb4b140/4a88dc66 jar) is shown in its PR body. Signed, changelog in the unreleased entry, Refs #356 and Refs #343 only, its own adversarial review comment, ready on green, dispatcher told. #358 rebases on top; the Mission's FR-001/FR-002 are delivered by that PR.")
