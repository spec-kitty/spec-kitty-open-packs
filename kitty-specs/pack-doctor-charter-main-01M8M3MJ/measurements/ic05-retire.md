# WP04 evidence: the classifier at charter `acb4b140` and the retired Python rules (IC-04 classifier, IC-05)

Written from WP04's independent review (reviewer-renata, 2026-12-01).
- **Commits:** on `kitty/mission-pack-doctor-charter-main-01M8M3MJ-lane-b`:
  - `6a5bc6e3`: the classifier port, the conformance test and the house cases;
  - `307e1ff1`: the retirements, the help and the docstring;
  - `e1bc4a05`: the review's fold, which asserts a payload case's kind.
- **Lane base:** `54bb1797`, which carries WP03.
- **Charter:** the contract and the jar at `acb4b140b0a69172556ad168fe66f54be82297d5`.
- **Environment:** `_JAVA_OPTIONS= env -u GITHUB_TOKEN`, with `LC_ALL=C.UTF-8` for pack-doctor.

## The gates (FR-011, NFR-005)

| Check | Result |
|---|---|
| `python3 -m unittest discover -s tests/ci -v`, with `PACK_DOCTOR_JAR` and `CHARTER_CONTRACT_DIR` at `acb4b140` | `Ran 363 tests … OK`. Both `ClassifierConformance` tests pass, so WP03's 18 expected failures are cleared. All `RealPackDoctor` tests pass. |
| The same run, without the jar | `OK (skipped=18)`, after the fold |
| `bash scripts/ci/validate-packs.sh` | exit 0: `ok: cross-pack rules over 20 packs (0 violations)`; every invalid fixture fails as expected |
| The retired-name `git grep` from WP04's prompt, over `scripts/` and `tests/ci/` | empty; no deleted symbol appears elsewhere in the repository outside `kitty-specs/` |

`ClassifierConformance` asserts at least 100 cases, which are fetched from the pinned commit. For every case it checks `expect` and `rule`. For a mapped case it also checks `content_form`, plus `kind` and `schema` for a files rule, and `kind` for a payload rule.

## The port follows the charter's classifier

- **Faithfulness:** the Python `classify` and `_exact` follow the `classifier-cases.yaml` header, steps 1–7, and the Java `PackFileKind.classify`, `classifyFolded`, `caseVariant` and `ignored` at `acb4b140`, branch for branch.
- **Against the real jar:** the review compiled a probe against the `acb4b140` jar, whose bundled `file-kinds.yaml` is identical to the contract. It classified 31,066 generated paths both ways.
  - **The paths:** every case path, this repository's files, and a grid of 24 directories by 32 file names.
  - **The variants:** upper case, lower case, title case, swapped case, random case per letter, one segment at a time, and as a hidden file. It also added 10 non-ASCII paths: the Kelvin sign, the dotted capital I, and the Greek capital M.

  The new Python classify differs from the Java one on **0** paths. The old Python classify differs on 4,060, so the path set does tell the two apart.

### Mutations (on a detached copy, each applied alone, then `ClassifierConformance`)

| Mutation | Result |
|---|---|
| step 3, exclusion branch: a folded files rule no longer overrides | killed (4) |
| step 3, exclusion branch: a folded payload also overrides | equivalent: unreachable, because a path excluded as written is also excluded in lower case, before payloads |
| step 3, files branch: retired no longer wins | killed (4) |
| step 3, files branch: a folded files rule no longer wins | killed (2) |
| step 3: the folded-exclusion clause dropped | killed (6) |
| step 3: the payload clause dropped | killed (2) |
| step 4 (root case variant) deleted | killed (2) |
| step 5 deleted | killed (3) |
| step 6 guard dropped | killed (3) |
| step 6 matches the path as written | killed (1) |
| step 4 no longer root-only | killed (2) |
| step 1: retired-beats-files dropped | killed (5) |
| step 1: retired also beats an exclusion | killed (4) |
| no lower-cased run at all | killed (28) |
| step 5 moved before step 4 | survives conformance (same verdict and rule); killed by the kept reason-text test |
| a payload rule's kind dropped (after the fold) | killed (4) |

### The 7 house cases (T017.2)

Each house case matches the table fixed in WP04's prompt (expect, rule, kind, schema, content_form), and the real jar gives the same verdict. The old classify gets all 7 wrong, so none is vacuous. For example:
- `core/Mission_Types/a.directive.yaml` was a file under `**/*.directive.yaml`;
- `core/templates/.A.Tactic.yaml` was excluded under `*/templates/**/.*`.

They are exactly the #661 changelog paths that no case holds: the set difference against the cases file is these 7 and nothing else.

### The single oracle (A5)

The hand-written `classify` assertions (old lines 489–566) were checked one by one against the cases file:
- **14 deleted.** Each is covered by a named case, for example `p/docs/A.MD` → ignored by `core/docs/NOTES.MD`, and `p/Missions/README.md` → excluded by `core/Missions/Mission-Steps/README.md`.
- **3 kept, each with a comment giving its reason:**
  - the empty contract: no case can drop the `ignored` rule;
  - the case-variant reason text: the cases leave reasons out of the contract, and this assertion kills the step-order mutant above;
  - a path that a files, an exclusion and a retired rule all take: a scan of all 100 cases, as written and in lower case, finds none that all three take.

## Before and after over this repository (FR-011, US5 scenario 2, A-7)

`compare_classify.py <repo> <old.py> <contract dir>` loads the lane base's `classify` (byte-identical to `git show 54bb1797:scripts/ci/validate_pack_schemas.py`) and the new one. It runs both under `acb4b140`'s contract over every file in `packs/` and `tests/fixtures/valid/`, and compares (verdict, rule) per file. The review re-ran it:

```
files classified: 1021 (packs/ and tests/fixtures/valid/)
verdicts after the port: {'excluded': 17, 'file': 938, 'ignored': 7, 'payload': 59}
changed verdicts: 0
```

**A-7: confirmed.** #661 changes only mixed-case spellings of retired, hidden or excluded paths, and this repository's packs and valid fixtures hold none.

## The retirements (FR-007, FR-009, FR-010, C-003)

| Rule retired | Its real-jar proof (WP03, `ic04-pin.md`) |
|---|---|
| `profile_reference_violations` (three branches the charter now judges), with `PROFILE_REFERENCE_FIELDS`, `_reference_keys` (the short-code shim) and `profile_references` | `test_agent_profile_references_are_judged_by_pack_doctor`: the refusals on directive, operating-procedure, tactic and edge lists, and the short codes `003` and `base::003` (FR-009) |
| the two stricter profile house rules (a bare reference no pack holds; an own-pack qualifier) | the same table's FR-008 rows, pinning the charter's acceptance (#685), retired by ruling `01M8M3NHYPEKR3B1NMKQ0C0SPE` |
| `specialization_cycle_violations` (the pooled cycle rule) | `test_a_specializes_from_cycle_within_one_closure_is_specialization_cycle` and the cross-closure pin with its dangling control (#685), retired by ruling `01M8M3NX792SNKX0EYTHMNTS36` |

- **Proofs:** every proof passes with the `acb4b140` jar.
- **Kept:** `split_qualifier`, `graph_edges`, `held_artifacts`, `cross_pack_violations` and `--cross-pack`, each with live callers. The per-pack `held` index became one pooled `known` set, which behaves the same.
- **`--cross-pack`** runs exactly the 3 pooled house rules:
  - an id declared at another level (ADR-0053 decision 6);
  - a bare DRG endpoint that resolves to no node (DIV-007);
  - a prompt-fragment slot the target step's prompt does not declare (C38).

  The help and the `cross_pack_violations` docstring list exactly those, each with its ruling. The trimmed `test_cross_pack_runs_every_house_rule` still asserts all 3 messages.
- **Removed tests:**
  - the 6 profile-reference tests in `CompositionChecks`, and the `profile_file` helper;
  - the 2 specialization tests;
  - `test_the_ignored_rule_comes_after_every_other_rule`, whose assertions are covered by cases.

  The house-case test was added. No other test was lost.

**FR-009, the reference parsers that remain.** No profile-reference parser remains. Two parsers do:
- `split_qualifier(reference)` splits only at the first `::`, so `base::directive:X` gives `("base", "directive:X")` and the `kind:` infix stays intact.
- The DRG endpoint parse in `cross_pack_violations` and `prompt_fragment_composition_violations` takes `split_qualifier(urn)`, then splits kind from id at the first `:`.

## #356 item 4 and #348's "Done when" (SC-006)

- **#356 item 4, "retire the Python rules once the tripwire fails":** done.
  - WP03 flipped the tripwire `test_pack_doctor_does_not_yet_judge_agent_profile_references` into `test_agent_profile_references_are_judged_by_pack_doctor`, against the jar (FR-006).
  - WP04 deleted the Python rules it proved (FR-007), as in the table above.
- **#348's bullets:**
  - **Bullet 1, the retired rows:** the profile-reference rule and the specialization-cycle rule are gone from `cross_pack_violations`, each with its proof or ruling (FR-007, FR-010).
  - **Bullet 2, the house rules remain:** exactly 3 pooled house rules remain in `--cross-pack`. The C38 slot, `unlisted_nodes` and the missing manifest stay judged per pack. Each of the 5 has a real-jar tripwire (`ic04-pin.md`).
  - **Bullet 3, the help and guide split:** the `--cross-pack` help names the 3 rules and sends everything else to `charter_pack_doctor.py`. The guide's half is WP05's (FR-012).
  - **Bullet 4, the gate runs `validate --round-trip --full`:** yes, with five checks at `acb4b140` (`ic04-pin.md`, NFR-001).

## Commits

`6a5bc6e3`, `307e1ff1` and `e1bc4a05` each carry an SSH signature. None has a closing keyword, and the model name appears only in the `Co-Authored-By` trailer. `6a5bc6e3` on its own passes `test_validate_pack_schemas`, so no commit of the lane is red.
