# Research: Bring the pack gate up to charter main

The sources are the pre-spec squad (2026-11-29: researcher, architect and planner lenses) and the post-spec squad (2026-12-01: reviewer and analyst lenses). Each decision below is grounded in a measurement or a cited charter source.

## R1: Pin `acb4b140`, charter main HEAD

- **Decision:** pin `acb4b140` (operator ruling `01M8M3N7MQJD7118YGNTF0W5M2`).
- **Rationale:**
  - `git diff --stat 4a88dc66 acb4b140` touches four files, all #677 (`RegistrationJobs.java`, `SlowUploadTest.java`, an ADR-0065 note and an Op record). It changes no contract, schema or pack-doctor.
  - The nightly builds charter `main`, so pinning HEAD lets the nightly go green after merge.
  - **Consequence:** a lock with no `release_tag` is never replaced by the release track (`charter-track.yml`). The pin moves by hand until a `service-v*` release carries pack-doctor (#345 follow-up), and the nightly stays green only while charter `main`'s later commits are pack-neutral.
- **Alternatives:**
  - `4a88dc66` exactly: the nightly would still build a newer main.
  - Waiting for a `service-v*` release: none exists past `rc.3`.

## R2: The directive-code rewrite is mechanical, and valid at both pins

- **Decision:** rewrite `[<pack>::]NNN` → `[<pack>::]DIRECTIVE_NNN` with the qualifier kept. Do not add the kind infix. This is delivered by PR #361 (decision `01M8S5Y6GQKTNWR9NJZGMYMV6V`).
- **Writer parity, measured:** `remediate` at `f6f21e4c` and at `4a88dc66` leaves every pack byte-identical on #361's tree. The YAML emitter, the bindings and `Remediate` itself are unchanged between the pins. Read-side code changed (`FilesystemPackStore`, `StoreRead`, `FileSystemPackInspector`, `CompositionFactsBuilder`, `PackFileKind`), so the claim rests on the measurement. IC-04's `apply` reporting every pack unchanged (NFR-004) is the proof at the new pin.
- **Rationale:**
  - **The schemas:**
    - Charter main's `agent-profile.schema.json` patterns `DirectiveRef.code` as `^([a-z0-9]+(-[a-z0-9]+)*::)?(directive:)?[A-Z][A-Z0-9_-]*$`.
    - At `f6f21e4c`, `code` is an unpatterned string.
  - **The census:** 101 codes, all 3-digit; 80 qualified and 21 bare. No directive id is held by two packs, and each rewritten id resolves in the pack it names.
  - **Source:** the charter's migration draft (`kitty-ops/research/issue-673-open-packs-profile-references.md`, `e0ad0e27`) gives this form.
- **Alternatives:**
  - Writing the kind infix (`foundation::directive:DIRECTIVE_010`): it is legal, but it adds noise, and the Python parser would need it everywhere.

## R3: RELATIONS in the gate

- **Decision:**
  - `CHECKS = (PACK, CLOSURE, REFERENCES, RELATIONS, ROUND_TRIP)`, the charter's order.
  - The full set requires all five. An invalid fixture's run may list an ordered subset.
  - The gate fails closed on an unknown name in `checks` or `skipped[].check`.
  - `REPORT_KEYS` is unchanged.
- **Rationale:**
  - Charter main's `PackDoctorReport.yaml` adds RELATIONS to `checks.enum` and `skipped[].check.enum`, and raises `checks.maxItems` from 4 to 5. The top-level keys are unchanged.
  - RELATIONS "is listed in `checks` only when at least one root was judged" (`docs/guides/check-packs.md`; the change note `2026-11-27-pack-doctor-judges-relations.md` says "listed only when at least one root was judged").
  - `skipped[].check` is one of `CLOSURE`, `REFERENCES` or `RELATIONS`, and `skipped` is absent when empty (`ReportWriter`). A clean full set always lists all five checks, because every pack is a root.
  - On the invalid fixtures at `4a88dc66`, RELATIONS appears in `skipped` or is absent.
- **Alternative:** a gate that tolerates either pin. Rejected, because it weakens fail-closed.

## R4: The fixture `expected-code` files do not change

- **Decision:** no fixture edit; this is assumption A-6, checked at FR-003.
- **Rationale:**
  - pack-doctor at `4a88dc66` refuses all five invalid fixtures with their current codes.
  - The nightly's `unknown-dependency composition refused 'pack_unreadable'` comes from `charter_service_check.py::check_invalid`, which composes the fixture beside the built-in packs (`stage(compose_root, [*built_in, fixture])`). Those packs were unreadable at main.
  - This supersedes the "fixture updates" item of decision `01M8HSQ6A1D8XX13E0WZ9ZST1J`.

## R5: The classifier mirror must follow #661

- **Decision:** port #661's steps 3, 5 and 6 (the `classifier-cases.yaml` header) into `classify`, using the existing folded `_exact`. The conformance test asserts at least 100 cases, and the 7 changelog paths not in the cases (listed in plan IC-04) become house cases. `file-kinds.yaml` changed only in comments since `f6f21e4c`.
- **Rationale:**
  - Charter main's `classifier-cases.yaml` holds 100 cases; at `f6f21e4c` it held 81.
  - Today's mirror under main's contract fails 18 of the 100, for example `core/assets/a.Directive.yaml`, `core/Assets/.DS_Store` and `core/Mission_Step_Contract.graph.yaml`.
  - The charter's packs changelog says a consumer's classifier must follow.
- **Alternative:** retire the mirror. Rejected, because the schema pass (`validate_pack_schemas.py`) and `charter_service_check.py` still use it.

## R6: Retiring the profile-reference rules

- **Decision:** retire all five branches.
  - **The three copies:** the charter now refuses them (`pack_reference_unqualified`, `_pack_missing`, `_artifact_missing`; ADR-0064 d11; `check-packs.md` "Check what registration checks" item 2).
  - **The two house rules:** retired by operator ruling `01M8M3NHYPEKR3B1NMKQ0C0SPE`. Their acceptance is pinned, citing spec-kitty/spec-kitty-charter#685.
- **Rationale:** C-003. The proofs cover three lists: directive references, operating procedures, and one tactic, toolguide or styleguide list. `AgentProfile.selectionEntries` lists all five, plus `excluding` values. All are judged on one path (`writtenReferences` → `CompositionFactsBuilder` → `PackRulesets.references`). Operating procedures differ in how they are read (a nested `collaboration` mapping), in their schema pattern, and in rebasing on merge.
- **Note:** after retirement, a bare reference held only outside the closure is accepted. This is recorded in #685.

## R7: Retiring the specialization-cycle rule

- **Decision:** retire it by operator ruling `01M8M3NX792SNKX0EYTHMNTS36`.
  - Prove that RELATIONS refuses a within-closure cycle (`specialization_cycle`).
  - Pin the cross-closure answer.
- **Rationale:**
  - Charter #632 (`db7c8327`) has `pack-doctor validate --full` judge `specialization_cycle` per closure.
  - Per `check-packs.md`, a cycle a dependent closes across its dependency is found from the dependent's root. A cycle across packs that are never in one closure exists only when ids are pooled unqualified.
  - **Predicted answer**, from `ComposedRelations.specializations()`, which builds per closure: clean (exit 0, RELATIONS in `checks`, no problem). The test uses bare endpoints, because a qualified endpoint outside the closure is refused by REFERENCES first, and then RELATIONS never judges that root.

## R8: The #357 landing-review fixes

- **Decision:**
  - The 5 ledger rows follow their files.
  - `--check` gains a source-scoped orphan-edge rule.
  - The guide and changelog bump wording names YAML and Markdown.
- **Rationale:**
  - The reviewer's evidence at `f608be11`: `apply_curation.py --check` exits 1 on 5 rows, from the landing commits `11b12181` and `21ee9c4d`.
  - 22 hand-written `rejects` edges all target ledger anti-patterns, but none has a ledger-owning source.
  - The source `procedure:issue-triage-pass` of the `35e0107c` edge owns ledger rows.

## R9: The landing

- **Decision:** consolidate with `--strategy merge --keep-branch`, fold to one commit per WP, re-sign, then rebase onto `main` if it moved. Force-push `feat` only with the operator's approval in session (`01M8M3P78VTTHK398D783QBA14`).
- **Lessons from the previous Mission:**
  - Do not rebuild the CLI's lane merges, because approval stamps are lane commits.
  - Land the planning records on the target branch (spec-kitty/spec-kitty#7860).
  - Never write a closing keyword in the PR body.
