---
title: Research
description: "Pre-decision investigations for spec-kitty-open-packs: feasibility studies, blocker analysis, and structural advice grounding the decisions recorded under docs/architecture/adr."
doc_status: active
updated: '2026-12-12'
related:
- architecture
- architecture/vision
- packs/catalog-proposal
---
# Research

Investigations that precede and justify design decisions for this repository. Each research
document is a **findings capture** — grounded in the actual code and tracker state at the time
of writing — that feeds the decisions recorded under
[`docs/architecture/adr/`](../architecture/adr/index.md).

> Research is dated and immutable-ish: it records what was true when the investigation ran.
> When reality moves, supersede a finding with a newer document rather than silently editing
> the old one.

## Docsite feasibility investigation (2026-07-18)

A three-lens research squad investigated whether `spec-kitty-open-packs` can host a **published
docsite that pulls its reference content from the actual code structure** (packs, validator),
with **checksum-tagged packs** for verifiable distribution.

| Lens | Question | Document |
| --- | --- | --- |
| Feasibility & tooling | Can pack/validator pages be generated from source? Which generator? | [Docsite feasibility & generator](docsite-feasibility-and-generator.md) |
| Blockers & dependencies | What missing Spec Kitty core functionality blocks this? | [Blockers & core dependencies](blockers-and-core-dependencies.md) |
| Information architecture | How should the docsite be structured for its audiences? | [Docsite information architecture](docsite-information-architecture.md) |

**Headline conclusion:** the direction is **feasible and largely unblocked for authored + per-artifact
content today**, but the *checksum-tagging* and *stable pack manifest* halves depend on core work
that is planned-but-not-landed. The recommended path decouples the docsite from core's internal
packages and generates its own interim integrity tags. See the
[docsite design](../architecture/docsite-design.md) and the
[ADRs](../architecture/adr/index.md) for the decisions this research produced.

## Open-Packs content review (2026-12-12)

A sampled content-quality review of the doctrine in `packs/` at `f3349a7`, commissioned through the
Wayfinder dispatcher and read through DIRECTIVE_056 (Purpose before Proxy). It names the content to
preserve, the material to revise (force calibration, contradictions with DIRECTIVE_034/056, proxy
artefacts) and the candidates for consolidation or relocation, and keeps format and software
limitations apart: [Open-Packs content review](open-packs-content-review-2026-12.md).
