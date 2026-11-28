# Decision Moment `01M8HRXNHS6BR5NMN4JDW7FC7X`

- **Mission:** `pack-doctor-alignment-01M88RH1`
- **Origin flow:** `plan`
- **Slot key:** `plan.retire.manifest_presence`
- **Input key:** `manifest_presence`
- **Status:** `resolved`
- **Created:** `2026-11-28T19:08:13.241315+00:00`
- **Resolved:** `2026-11-28T19:08:15.978369+00:00`
- **Resolved by:** `operator (in the implementer session)`
- **Opened by:** `claude::implementer-ivan`
- **Other answer:** `false`

## Question

Since WP10 retired --derived-manifests, nothing refuses a pack with no pack-manifest.yaml (pack-doctor treats it as optional; the schema pass skips manifest checks without one). How is it handled?

## Options

- Add a house rule
- Accept, document it
- Charter issue + accept

## Final answer

Add a house rule: validate_pack_schemas.py refuses a pack without pack-manifest.yaml (fix: pack-doctor remediate <pack>), with a test and a house-rule comment naming this decision; carried by WP11's fold as a recorded edit of WP10's file; the docs say it is enforced. (operator answer in the implementer session, 2026-11-28)

## Rationale

_(none)_

## Change log

- `2026-11-28T19:08:13.241315+00:00` - opened
- `2026-11-28T19:08:15.978369+00:00` - resolved (final_answer="Add a house rule: validate_pack_schemas.py refuses a pack without pack-manifest.yaml (fix: pack-doctor remediate <pack>), with a test and a house-rule comment naming this decision; carried by WP11's fold as a recorded edit of WP10's file; the docs say it is enforced. (operator answer in the implementer session, 2026-11-28)")
