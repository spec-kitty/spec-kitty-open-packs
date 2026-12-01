# Decision Moment `01M8SJ3BTTP00SNQ9Y8FGBC6WB`

- **Mission:** `pack-doctor-charter-main-01M8M3MJ`
- **Origin flow:** `plan`
- **Slot key:** `plan.landing.per-file-mirrors`
- **Input key:** `per_file_mirrors`
- **Status:** `resolved`
- **Created:** `2026-12-01T19:42:55.322739+00:00`
- **Resolved:** `2026-12-01T19:43:02.918829+00:00`
- **Opened by:** `claude::implementer-ivan`
- **Other answer:** `false`

## Question

The per-pack schema pass mirrors per-file charter rules that pack-doctor's PACK check also judges (preset id is its file stem, sidecar payloads, step-enhancement id/slot/companion, prompt slots and fragments). How is this resolved?

## Options

- Rule mirrors OK; reword
- Reword and retire later
- Retire them in this PR

## Final answer

Retire them in this PR: write real-jar proofs that pack-doctor judges each per-file case, then delete the Python copies; another review cycle follows.

## Rationale

_(none)_

## Change log

- `2026-12-01T19:42:55.322739+00:00` - opened
- `2026-12-01T19:43:02.918829+00:00` - resolved (final_answer="Retire them in this PR: write real-jar proofs that pack-doctor judges each per-file case, then delete the Python copies; another review cycle follows.")
