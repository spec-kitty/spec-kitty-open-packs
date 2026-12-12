---
title: 'E3: Open-Packs intellectual and structural evolution'
description: Operation Enlightened Kitty strand E3. Recovery findings on the lost deterrents, DIRECTIVE_007, the five-of-seven gate, lenient adherence and fidelity; a representative set of revised artefacts; and a proportionate pack-update strategy. Drafts only, with no change to released packs.
doc_status: draft
updated: '2026-12-12'
related:
- research
---
# E3: Open-Packs intellectual and structural evolution

**Commission.** Operation Enlightened Kitty §5 (Architect via K4, 2026-12-12; Wayfinder
`claude/confident-sagan-5q30br@76fb46f`, `dispatch/2026-12-12-operation-enlightened-kitty.md`),
relayed by the dispatcher.

**Authority.**
- Draft content on a branch only.
- No change to released packs.
- No merge, no release.
- Obligation and schema changes are referred to the dispatcher.
- No historical representation is restored, and no retired directive is reintroduced.

**Status.** These are research findings and proposals. None is approved direction.

**Baselines:**

| Repository | Commit |
| --- | --- |
| `spec-kitty-open-packs` | `4f61fe7` (main, 2026-12-12) |
| `spec-kitty` (core) | `623057f97`, `3e09226fb`, `db451b8fe`, `28b723b0c`, `e4adfd7c8` |
| `sddevelopment-be/quickstart_agent-augmented-development` (UP) | `141d273` |
| `sddevelopment-be/penguin-pragmatic-patterns` (PPP), default branch `develop` | `fbffe04` |
| `spec-kitty-charter` contract | `acb4b14` |

**Earlier evidence.** The transfer section and content review on branch
`claude/open-packs-content-review`.

## Knowledge markers

Every claim in the drafts carries one of these:

| Marker | Meaning |
| --- | --- |
| **[S]** | Stated by a named source (UP, PPP, a core ledger or commit). Quoted. |
| **[C]** | In the current artefact. |
| **[D]** | Derived by E3. An interpretation that needs the author's confirmation. |
| **[?]** | Not known. No source says. Left empty on purpose and never filled by invention. |
| **[∅]** | None stated. A source explicitly says something does not apply (for example "not language-specific"). For allowances, see ruling D10: "none declared" is not an attestation and does not bind governing authority. |

Keeping **[?]** separate from **[∅]** is the commission's "missing knowledge must remain
distinguishable from established absence". `directive-050` shows "none declared" allowances, as opposed to unspecified ones (D10), and replaces the earlier "author-stated absence of
discretion. `easy-to-change` shows suitability that Charter cannot determine.

## Fidelity: three independent dimensions

| Dimension | Question | Can fail while the others hold |
| --- | --- | --- |
| **Artefact fidelity** | Does the artefact, or a declared successor, persist (id, kind, file)? | Yes. A retired tactic's content can live on in a successor. |
| **Semantic fidelity** | Do what it asks, its scope, its conditions and its rationale survive? | Yes. A tactic can keep its id and its method, and lose its forces. |
| **Expressive fidelity** | Do its register and form survive: may / should / must, a reflective question or a gate, examples, voice? | Yes. The same seven questions can turn from a prompt into a gate. |

Worked examples:

| Case | Artefact | Semantic | Expressive |
| --- | --- | --- | --- |
| Seven-question checklist (avoid-gold-plating) | Retired with a successor | Scope widened | Prompt became a gate |
| PPP deterrents (10 tactics) | Preserved | Circumstances lost | — |
| Quadruple-A | Name preserved | Fourth "A" changed meaning | Rich |
| DIRECTIVE_032 | Preserved | Faithful, including an upstream disproportion | Faithful |
| Lenient adherence | Name preserved | Meaning changed | — |

## Findings on the specified items

### (1) Deterrents lost at import (core `623057f97`)

Established in the transfer section §CA.3 for ten PPP-derived artefacts, re-read for this strand:

- **Enablers and Deterrents:** not carried as such by any of the ten. One deterrent survives in
  avoid-gold-plating's reversibility step. One guard survives in eisenhower-prioritisation.
- **PPP Consequences and Mitigations:** not carried.
- **When it happened:** at adoption. The material was absent at S0 and S1, although the ledgers
  asked for some of it ("Include the deterrents … as step guards").

New in this strand:
- **Writing.** The PPP practice `target_audience_personas` has its Deterrents (time constraints, a
  highly specialised audience, a homogeneous audience) and five Consequences. None reached
  DIRECTIVE_047, which descends from UP 022 → `drafts/directive-047-audience-oriented-writing.md`.
- **Quad-A.** The PPP and UP Quad-A differs semantically from open-packs → `drafts/quadruple-a-test-format.md`.

### (2) DIRECTIVE_007 Trade-off Assessment Protocol: content and disposition

**Content** (`spec-kitty@623057f97`, `src/doctrine/directives/_proposed/007-trade-off-assessment-protocol.directive.yaml`):

- `enforcement: required`.
- **Scope:** "architectural proposals, ADRs, design reviews, and any task that introduces or
  substantially modifies a component boundary, data model, integration pattern, or cross-cutting
  concern."
- **Intent:** identify the quality attributes at stake, assess impact, and document the accepted
  trade-offs.
- **Proportionality guidance**, quoted:
  > "Assessments must resist over-engineering: attributes and trade-offs are enumerated to the degree the decision warrants, not to every conceivable degree. … over-elaborating it wastes capacity on gold-plating the analysis itself."

  > "For high-stakes decisions, apply an AMMERSE impact analysis … For routine decisions, first-order reasoning is sufficient."

  > "The depth of analysis must match the risk profile of the decision. Do not apply full AMMERSE analysis to low-stakes or easily reversible choices."
- **Also:** "Record project constraints (budget, timeline, team size, regulatory requirements) …
  Constraints that override attribute preferences must be stated, not assumed." These are
  environmental forces, in today's terms.
- **Stricter elements:** "An assessment without a trade-off is considered incomplete", and the
  validation requires "at least two quality attributes".
- **Linked tactics:** premortem, adr-drafting-workflow, ammerse, avoid-gold-plating, easy-to-change,
  safe-to-fail. LED names it the governing directive for the PPP imports.

**Disposition.**
- Removed in `spec-kitty@db451b8fe` (2026-04-14, "Phase 1 excision: remove doctrine curation and
  inline references (EPIC #461)").
- That mission's spec required "zero `_proposed/` directories" (FR-001) and counted "Ten proposed
  YAML artifacts remain". All ten were deleted with the pipeline.
- **No content judgement on DIRECTIVE_007 is recorded.**
- Classification: **removed as a side effect of mechanism retirement. Whether the content was meant
  to be retired is uncertain.**
- It never reached open-packs. U-1 independently confirmed this.

**Proposal.**
- **Do not reintroduce the directive.**
- Its proportionality guidance is content that stands on its own. It is carried into the
  avoid-gold-plating draft as rationale ([S]-marked).
- Whether the ecosystem wants a **trade-off assessment obligation** for architectural decisions
  (DIRECTIVE_003 covers documenting decisions, not assessing trade-offs) is an obligation question
  → **R-E3-5**.

### (3) The five-of-seven gate in avoid-gold-plating

Its lineage:

1. UP `doctrine/directives/021_locality_of_change.md` and `doctrine/approaches/locality-of-change.md`:
   "Use this checklist **before proposing architectural changes** … If 5+ boxes cannot be checked,
   **pause and reassess the problem framing**."
2. Core `locality-of-change` tactic (`spec-kitty@3e09226fb^`): "Decision checklist — **proceed only
   if 5+ of 7 apply**". In the same tactic, the anti-pattern note "Each small addition seems
   reasonable" became the instruction "apply this tactic for small changes too".
3. `spec-kitty@3e09226fb` (2026-09-28, "give every … rule one owner") retired `locality-of-change`
   and folded the checklist into avoid-gold-plating: "the **single threshold** this tactic owns …
   **Apply this gate to small additions too, not only large ones**", with recording per DIRECTIVE_003.

**Assessment.**
- The questions are faithful.
- The **register** changed: a prompt became a permission gate.
- The **scope** changed: architectural changes became every addition.
- The **consequence** changed: "reassess" became "do not proceed".
- The count itself (5 of 7) is upstream's. The quantitative threshold is the author's, but it was
  written as a reflection trigger.

Proposal and referral → `drafts/avoid-gold-plating.md`, **R-E3-1**.

### (4) From requester-controlled lenient adherence to author-defined enforcement

| Date | Event | Source |
| --- | --- | --- |
| 2025-11-28 | UP 020 Lenient Adherence v1.0.0. The **requester** states a 0–4 strictness level per task (default 2). It covers **structural** adherence to templates and checklists. "Leniency governs structural adherence, not overall integrity". "When leniency contradicts safety/ethical rules, safety wins." | UP `doctrine/directives/020_lenient_adherence.md` |
| 2026-02-22 | The first core doctrine schema has `enforcement: required \| advisory`, with one directive. | `spec-kitty@e4adfd7c8` `src/doctrine/schemas/directive.schema.yaml` |
| 2026-03-30 | `lenient-adherence` is added to the enum, with the rule "if lenient-adherence then `explicit_allowances` required". 17 of 19 imported directives are `required`. No design record was found for the term's reuse. | `spec-kitty@623057f97` |
| 2026-11-18 | ADR: the field is a **pack-supplied default**, and "the adopting charter decides the level that applies". The levels are defined in the glossary. | open-packs `docs/architecture/adr/2026-11-18-1-…` |
| Now | 50 of 63 directives are `required`, 28 of the 29 foundation `required` directives carry no allowances, and there is no requester-side preference carrier. | `spec-kitty-open-packs@4f61fe7` |

**What survived:** the idea that permitted deviation should be explicit (`explicit_allowances`), and
that the level is not fixed by the author (the 2026-11-18 ADR moves it to the adopter).

**What did not survive:**
- the **requester's** per-task discretion. The adopter is an organisation or charter, not the
  requester of a task;
- the separation of **structural fidelity** (how closely a template is followed) from **integrity**;
- the graded scale.

This bears directly on D-C (normative force, contextual preferences and requester discretion). E3
proposes no representation for it.

### (5) Fidelity

See above. Proposed to E5 for the reference.

## Representative revised artefacts (`drafts/`)

| Draft | Kind | Domain | E1 scenario | What it exercises | Referral |
| --- | --- | --- | --- | --- | --- |
| [avoid-gold-plating](drafts/avoid-gold-plating.md) | tactic | design | 1 | PPP forces and consequences; the gate's register and scope; DIRECTIVE_007 proportionality | R-E3-1 |
| [safe-to-fail-experiment](drafts/safe-to-fail-experiment.md) | tactic | learning, experimentation | 2 | An unfavourable domain changes the **form** of the practice, not whether it is permitted | — |
| [easy-to-change](drafts/easy-to-change.md) | tactic | architecture | 6 | Suitability Charter cannot determine (cultural and organisational forces) | — |
| [quadruple-a-test-format](drafts/quadruple-a-test-format.md) | styleguide | testing | — | Semantic divergence under a preserved name | R-E3-2 |
| [DIRECTIVE_032](drafts/directive-032-conceptual-alignment.md) | directive | agent collaboration | — | Normative character; the author's own calibration (UP 023); discretion with a record | R1 (U-1) and R-E3-3 |
| [DIRECTIVE_047](drafts/directive-047-audience-oriented-writing.md) | directive | writing, editorial | 4 | Prose force contradicting the declared default; PPP persona forces; mixed-domain undertakings | R-E3-4 |
| [DIRECTIVE_050](drafts/directive-050-credential-handling.md) | directive | security | 5 | A binding obligation; allowances "none declared" (D10); forces shape how, not whether | — |
| [assert-on-mock-interactions](drafts/assert-on-mock-interactions.md) | anti-pattern | testing | — | Remedy, alternatives and authorised exception; aligning severity with DIRECTIVE_054 | — |

**Scenario 3, COBOL analysis and Java implementation.**
- `applies_to_languages` exists on 9 styleguides (java ×5, python ×6, … ✔). No open-packs artefact
  names COBOL ✔.
- That is **absence of content**, not author-stated inapplicability. Charter can resolve the Java
  guidance for the implementation activity and nothing for COBOL analysis.
- The go and rust READMEs cite a separate repository, `spec-kitty/charter-cobol-migrations@2c4ce2a`
  (`charter-packs/`), as a draft source. **It was not examined.** It may hold the COBOL-side
  material. → for E1 and E2.

**Validation.**
- The "expressible today" (Option A) YAML of avoid-gold-plating, safe-to-fail-experiment and
  assert-on-mock-interactions was substituted into a scratch copy of `packs/foundation` and checked
  with `scripts/ci/validate_pack_schemas.py --contract` against charter `acb4b14`: **0 violations**,
  the same as the baseline.
- The check caught and fixed one YAML quoting error in the anti-pattern draft.
- Manifests and digests were not restamped. That is out of scope for drafts.

## Alignment with E1's candidate representation

E1's candidate is at charter `claude/e1-applicable-environments@e3e562e`: requirements FR-5, FR-13
and FR-15, and `artefacts.md`. It adopts four E3 requests:
- `failure_modes` is kept separate from `drawbacks`;
- an `importance` section;
- `absent: {text, basis, ref}` for established absence;
- a per-item `basis`: source-stated, current or derived. These match the [S], [C] and [D] markers here.

How the draft sections map to E1's names:

| Draft section | E1 name |
| --- | --- |
| Suitability: enabling forces | `forces.enabling` |
| Suitability: resisting forces | `forces.resisting` |
| Benefits | `consequences.benefits` |
| Disadvantages and consequences | `consequences.drawbacks` |
| Mitigations | `mitigations`, with `addresses: [id]` |
| Rationale | `rationale` |
| Alternatives | `alternatives` |
| Failure modes | `failure_modes` |
| Normative character, the author's designed adherence | `importance` |
| Discretion and exceptions | **`explicit_allowances`** (see the first difference below) |

Two differences affect how the drafts read:

- **Exceptions are force, not judgement support.** E1 moves discretion and exceptions out of the
  considerations and into `explicit_allowances`, which gains a considered-absent form. That fits
  DIRECTIVE_050's foreclosed debug exception and DIRECTIVE_032's proposed allowances (R-E3-3).
- **Conditions express pertinence only.** Facts such as expected lifespan, a safety-critical
  domain or audience homogeneity are **forces**, so the drafts' scenario rows become judgement
  support for the actor, not machine evaluation. Applicability (activity, language, artefact kind)
  stays machine-evaluable, with three outcomes: pertains, does not pertain, undetermined.

### Further alignment: rulings D5–D10 (2026-12-12)

Source: Wayfinder `dispatch/2026-12-12-architect-rulings-intellectual-representation.md`.

- **D7.** E1 renames `drawbacks` to **`disadvantages`** and adds **`qualifications`**. The split
  E3 proposed:
  - **qualifications** state what a practice does and does not claim (corrections of meaning,
    limits of scope);
  - **failure_modes** describe observable wrong behaviour while applying it.

  PPP's "Criticism & Clarifications" items do not all map to qualifications. They split three ways:
  corrections of meaning are qualifications; preconditions are enabling forces; domain adaptations
  are a resisting force plus a mitigation. The drafts' "Failure modes" sections that quote PPP
  Criticism (avoid-gold-plating: "not a license to ignore architecture"; safe-to-fail: "does not
  mean low accountability"; easy-to-change: "validate that potential variability is real") are
  **qualifications** under this split.
- **D10.** Allowances have three states (unspecified, none declared, specified), and "none
  declared" is not an attestation. The DIRECTIVE_050 draft was revised and its earlier
  "established absence" wording withdrawn. The convention for considerations is now omitted or
  `none_stated: {note?}`, with no claim of diligence.
- **D5.** Facets are qualified by pack (`foundation::activity`). Foundation's declarations become
  the canonical shared facets.
- **D8, D9.** No inference of forces, and no conditional steps or forms, in the immediate
  increment. The drafts' observation that a resisting force changes the *form* (safe-to-fail
  sandbox) stays as judgement support: a resisting force plus a mitigation.

## Referrals (to the dispatcher, for the Architect)

| Id | Question | E3 recommendation |
| --- | --- | --- |
| **R-E3-1** | Restore the seven questions to a reflection prompt scoped to architectural changes (option A), or keep the gate but restore its upstream scope (option B)? Option A also makes DIRECTIVE_003 recording "proportionate to stakes". | A |
| **R-E3-2** | Quad-A: say that the open-packs form (Assumption checks) differs from the published one (After), and restore teardown (option 1); align (option 2); or five parts (option 3)? | 1 |
| **R-E3-3** | DIRECTIVE_032: add `explicit_allowances` from UP 023's "Should NOT ask" tier and the proposed-assumption fallback? This adds detail to U-1's R1. | Yes, option A |
| **R-E3-4** | DIRECTIVE_047: rephrase "incomplete, not merely stylistically weak" as the author's importance, keeping `advisory`? | Yes |
| **R-E3-5** | Is a trade-off assessment **obligation** (the DIRECTIVE_007 idea) wanted? If yes, as a new or extended directive, with its proportionality guidance? | Decide later. Its content is already carried as rationale. |

## Proportionate wider pack-update strategy

This is conditional. The tiers depend on the representation being agreed (E1), except tier 0.

| Tier | Scope | Representation needed? | Who and how | Size |
| --- | --- | --- | --- | --- |
| **0. Clarity fixes** | Contradictions, prose force claims, remedies folded into descriptions, provenance | No | U-1 PR stream (#369–#387). Continue. | In flight |
| **1. Source-backed recovery** | Artefacts with a reachable authored source that carries forces and consequences. **PPP-derived:** 7 by ledger and #386, plus about 3 by name. **UP-derived:** the quickstart imports in #374, which need an equivalent check of UP's "Application Guidance" and exceptions. | No for prose carriers (Option A pattern: `purpose` paragraph and `failure_modes`). Yes for structured carriers. | One PR per artefact family, coordinated with U-1. Text is quoted, marked [S] in the PR body, with no invention. | About 20 artefacts |
| **2. Structured carriers** | Move tier-1 material into whatever E1 agrees (applicability conditions for machine evaluation; suitability information for actors). | Yes | After the E1 decision. Mechanical from tier 1, because tier 1 keeps the material separable. | Same set |
| **3. Unsourced artefacts** | Artefacts whose forces no source states (most of the roughly 1,000) | — | **Leave [?].** Do not generate forces. Gather them from authors only when an artefact is revised for another reason, or by an author interview for the top-traffic artefacts (directives in the `minimal` and `default` presets first). | Incremental |
| **4. Normative recalibration** | Force, allowances, gates | — | **Only by referral**, artefact by artefact (as with R-E3-1, -3, -4). Never in bulk. Never a mechanical downgrade. | Per decision |

**Why this is proportionate.**
- The recoverable intellectual capital is concentrated in about 20 artefacts with authored sources.
- Everything else either has no source to recover from, or needs a decision rather than a recovery.
- Tier 1 can proceed **before** the representation is agreed without creating rework, because the
  Option A pattern keeps forces, consequences and failure modes in separate, quotable prose.
