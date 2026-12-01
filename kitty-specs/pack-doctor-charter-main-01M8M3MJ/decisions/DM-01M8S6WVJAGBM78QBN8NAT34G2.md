# Decision Moment `01M8S6WVJAGBM78QBN8NAT34G2`

- **Mission:** `pack-doctor-charter-main-01M8M3MJ`
- **Origin flow:** `plan`
- **Slot key:** `plan.landing.r2_compat_hold`
- **Input key:** `r2_compat_hold`
- **Status:** `resolved`
- **Created:** `2026-12-01T16:27:07.722229+00:00`
- **Resolved:** `2026-12-01T16:27:10.762388+00:00`
- **Resolved by:** `operator (in the implementer session)`
- **Opened by:** `claude::implementer-ivan`
- **Other answer:** `false`

## Question

Ruling R2 (relayed by the dispatcher, 2026-12-01) would keep PR #361 a draft until a charter-side Core and Legacy rc9 compatibility study (S1) reports. That conflicts with AGENTS.md's alignment rule (do not block, defer or reshape pack work because core cannot yet load or render it). How is R2 scoped?

## Options

- R2 holds #361 only
- R2 holds #361 and #358
- Drop R2; AGENTS.md wins

## Final answer

Drop R2; AGENTS.md wins. Core compatibility is not this repository's concern: #361 is marked ready on green, as first agreed (decision 01M8S5Y6GQKTNWR9NJZGMYMV6V). The S1 study proceeds charter-side without gating open-packs. Measured: #361 clears charter main's GET /offering 500 (before 500; after all 20 packs compose).

## Rationale

_(none)_

## Change log

- `2026-12-01T16:27:07.722229+00:00` - opened
- `2026-12-01T16:27:10.762388+00:00` - resolved (final_answer="Drop R2; AGENTS.md wins. Core compatibility is not this repository's concern: #361 is marked ready on green, as first agreed (decision 01M8S5Y6GQKTNWR9NJZGMYMV6V). The S1 study proceeds charter-side without gating open-packs. Measured: #361 clears charter main's GET /offering 500 (before 500; after all 20 packs compose).")
