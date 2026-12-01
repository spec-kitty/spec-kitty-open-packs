# Decision Moment `01M8SNNT5FWVS6TWVA55TCZC1W`

- **Mission:** `pack-doctor-charter-main-01M8M3MJ`
- **Origin flow:** `plan`
- **Slot key:** `plan.landing.symlink-guard`
- **Input key:** `symlink_guard`
- **Status:** `resolved`
- **Created:** `2026-12-01T20:45:25.551104+00:00`
- **Resolved:** `2026-12-01T20:45:30.699729+00:00`
- **Opened by:** `claude::implementer-ivan`
- **Other answer:** `false`

## Question

The schema pass refuses a symlinked file; pack-doctor also refuses it (pack_entry_linked). Keep the guard as the pass's read guard, or retire it?

## Options

- Keep as a read guard
- Retire it too

## Final answer

Retire it too, after a real-jar proof that pack-doctor refuses a linked entry (pack_entry_linked).

## Rationale

_(none)_

## Change log

- `2026-12-01T20:45:25.551104+00:00` - opened
- `2026-12-01T20:45:30.699729+00:00` - resolved (final_answer="Retire it too, after a real-jar proof that pack-doctor refuses a linked entry (pack_entry_linked).")
