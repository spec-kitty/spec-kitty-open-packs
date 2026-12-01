# Decision Moment `01M8M3N7MQJD7118YGNTF0W5M2`

- **Mission:** `pack-doctor-charter-main-01M8M3MJ`
- **Origin flow:** `specify`
- **Slot key:** `specify.pin.commit`
- **Input key:** `pin_commit`
- **Status:** `resolved`
- **Created:** `2026-11-29T16:54:20.055387+00:00`
- **Resolved:** `2026-11-29T16:54:22.868101+00:00`
- **Resolved by:** `operator (in the implementer session)`
- **Opened by:** `claude::implementer-ivan`
- **Other answer:** `false`

## Question

Which charter commit should the lock pin? Main is at acb4b140; only #677 (service upload limits) landed after 4a88dc66; no service-v release past rc.3.

## Options

- acb4b140, main HEAD
- Exactly 4a88dc66
- Wait for a release

## Final answer

acb4b140, charter main HEAD (operator, 2026-11-29). Re-measured at implement time (C-002).

## Rationale

_(none)_

## Change log

- `2026-11-29T16:54:20.055387+00:00` - opened
- `2026-11-29T16:54:22.868101+00:00` - resolved (final_answer="acb4b140, charter main HEAD (operator, 2026-11-29). Re-measured at implement time (C-002).")
