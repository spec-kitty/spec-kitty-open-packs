# Decision Moment `01M8SPC3274JKBSQ8Z3R0GWZ92`

- **Mission:** `pack-doctor-charter-main-01M8M3MJ`
- **Origin flow:** `plan`
- **Slot key:** `plan.landing.symlink-guard-after-proof`
- **Input key:** `symlink_guard_after_proof`
- **Status:** `resolved`
- **Created:** `2026-12-01T20:57:35.559540+00:00`
- **Resolved:** `2026-12-01T20:57:38.411133+00:00`
- **Opened by:** `claude::implementer-ivan`
- **Other answer:** `false`

## Question

The real-jar proof passes (pack-doctor refuses every symlinked entry with pack_entry_linked and never follows it), but deleting the schema pass's guard makes the pass follow a file link outside the pack and read it. Skip links silently, or keep the guard? This amends 01M8SNNT5FWVS6TWVA55TCZC1W.

## Options

- Skip links silently
- Keep the guard after all

## Final answer

Keep the guard after all: it is the schema pass's own read guard (it never reads through a link), not a mirror of a pack rule. The docs name it as a read guard, not a house rule; the real-jar proof of pack_entry_linked stays. Amends 01M8SNNT5FWVS6TWVA55TCZC1W.

## Rationale

_(none)_

## Change log

- `2026-12-01T20:57:35.559540+00:00` - opened
- `2026-12-01T20:57:38.411133+00:00` - resolved (final_answer="Keep the guard after all: it is the schema pass's own read guard (it never reads through a link), not a mirror of a pack rule. The docs name it as a read guard, not a house rule; the real-jar proof of pack_entry_linked stays. Amends 01M8SNNT5FWVS6TWVA55TCZC1W.")
