# Post-spec squad: findings and dispositions (2026-12-01)

The lenses were reviewer-renata and analyst-annie. Both are in-session subagents, read-only, working on spec.md at 7355ae1a. Every finding is dispositioned below.

## reviewer-renata (CHANGES REQUESTED)

| # | Sev | Finding | Disposition | Where |
|---|---|---|---|---|
| R1 | HIGH | NFR-005's "82 subtests" contradicts the baseline: there are 100 cases, 18 fail, and 82 already pass, so a no-op passes it. | accepted | Baseline; NFR-005 is "100 of 100" with a case-count assert; US5; FR-011 |
| R2 | HIGH | NFR-003 and SC-003 hold vacuously when nothing is rewritten, and can be faked by deletion. | accepted | NFR-003 compares every profile against f608be11: exactly 24 files, exactly 101 values; SC-003 |
| R3 | HIGH | NFR-004 passes without a committed restamp. | accepted | NFR-004 requires the committed tree and a clean `git status` |
| R4 | HIGH | FR-014's ledger-row fix has no direction; reverting the files weakens them. | accepted | FR-014 makes the rows follow the files; C-009 keeps the 5 files byte-identical |
| R5 | HIGH | FR-014's `rejects` check has no scope, which collides with the 22 hand-written edges. | accepted | FR-014 is scoped, with a negative control (the 35e0107c edge) and a positive control (the 22 edges) |
| R6 | HIGH | FR-007 needs a real-jar proof per reference list, not only per code. | accepted | FR-007; US4 scenario 4 (directive plus operating-procedures plus one other list, each with a positive control) |
| R7 | MED | FR-008 is a blind probe. | accepted | FR-008 asserts REFERENCES ran and adds a sibling refusal; US4 scenario 5 |
| R8 | MED | FR-010 has no control for the dropped cross-closure case. | accepted | FR-010 adds a within-closure positive control and a cross-closure pin citing charter#685; US4 scenario 7 |
| R9 | MED | FR-005's misorder test passes a no-op for the wrong reason. | accepted | FR-005 requires fault messages that name their kind, a non-RELATIONS unknown name, and a literal expected list; US1 scenarios 2-4 |
| R10 | MED | FR-006 allows deleting tripwires. | accepted | FR-006 flips or re-measures each test and deletes none without a replacement; SC-004 requires live tripwires |
| R11 | MED | Nothing proves the bare codes resolve once the Python rule is gone. | accepted | US2 scenario 2 is an ordering gate before FR-007; A-2 |
| R12 | MED | FR-014's allowlist-comment item is already met at f608be11. | accepted | FR-014 says no change is needed |
| R13 | MED | FR-002's jar and its collateral rewrites are unbounded. | accepted | FR-002 names acb4b140 and bounds the diff |
| R14 | MED | SC-006 can pass vacuously, and its numbering is ambiguous. | accepted | SC-006 lists items by text, cites its numbering source, allows no deferral without the operator, and evidences item 2 by census |
| R15 | MED | The NFR table has no labels; SC-005 and FR-003 are runs. | accepted | The NFR table gains the Delivery and No-op columns. SC-005 and FR-003 are `[evidenced-by-run]` · `n-a` (the repository's tactic defines this label; the first disposition read the CLI's older copy, corrected at the re-check), each naming its evidence |
| R16 | LOW | FR-011 checks only `expect` and `rule`. | accepted | FR-011 is narrowed to "expect and rule" |
| R17 | LOW | "Live doc" is undefined. | accepted | FR-012 lists the in-scope docs; US6 |
| R18 | LOW | `expected-code` could be edited to make the check pass. | accepted | C-009; SC-002 |

## analyst-annie (CHANGES REQUESTED)

| # | Sev | Finding | Disposition | Where |
|---|---|---|---|---|
| A1 | HIGH | C-003, SC-004 and the Intent contradict FR-007 and FR-009 (house rules have no refusal to prove). | accepted | The Intent rules, C-003 and SC-004 now separate copies from house rules; FR-009 gets a real-jar refusal |
| A2 | MED | "Closure" is used two ways. | accepted | Key Entities defines the root's closure and the writer's `depends_on` closure; US4 scenario 2; a `parent_pack` edge case |
| A3 | MED | The Domain Language merges three terms; "full set" is undefined. | accepted | Domain Language and Key Entities |
| A4 | MED | No "Supersedes" for #348 bullet 2 and the earlier FR-015; the cross-closure loss and #685 are untraced. | accepted | The Supersedes note lists the remaining house rules; FR-010 states the loss; FR-008 and FR-010 tie #685 to both rulings |
| A5 | MED | SC-006 numbering; item 2 has no FR; the census in the PR body breaks C-008; the 63-char and `excluding` items are missing. | accepted | SC-006; FR-003 owns item 2; the census goes in the measurement record (C-008); the 63-char and `excluding` items are added |
| A6 | MED | The assumptions name no checking step; the A-6 knock-on is stated as fact. | accepted | Assumptions A-1 to A-8 each name a step; A-6 is an assumption checked at FR-003 |
| A7 | MED | FR-014 has no source and its allowlist item is already done. | accepted | FR-014 names the #357 landing-commit review and says no change is needed for the comment (as R12) |
| A8 | LOW | FR-005 does not cover `skipped[].check`, and its "closure" wording is off. | accepted | FR-005; US1 scenarios 4 and 5; Key Entities |
| A9 | LOW | The release-pin ruling and the tripwire are uncited. | accepted | C-002 cites the 2026-11-25 ruling; FR-006 names the test |
| A10 | LOW | FR-013's version wording is wrong for 5 packs; no consumer note. | accepted | FR-013: the entry's bumps cover all 11, plus a "What to do" note (DIRECTIVE_018) |
| A11 | LOW | "Live doc" is undefined, and contribute-a-pack §5 is missing. | accepted | FR-012 lists both |
| A12 | LOW | "Pack-facing" is undefined. | accepted | The edge case reuses the Baseline's test |

## Re-check of fcea4866

- analyst-annie: READY. Four LOW findings, all accepted:
  - N1: "Full-id reference" is added to the Domain Language, and US2 uses it.
  - N2: "Tripwire" is defined, and FR-006 covers the 5 remaining house rules.
  - N3: the fixture shape for US4 scenario 7 is described, and its answer is recorded first.
  - N4: SC-006 reports #348's "Done when" bullets.
- reviewer-renata: CHANGES REQUESTED, all accepted:
  - HIGH: FR-014's scope drops "or to a ledger-created anti-pattern". All 22 hand-written edges point at ledger anti-patterns, so the scope is now the edge's source only.
  - MED: R15's disposition is corrected, and SC-005 and FR-003 are relabelled `[evidenced-by-run]` · `n-a`.
  - MED: US2 scenario 2 now runs the old-pin Python schema pass. The full old-pin gate would need an f6f restamp; A-2 follows.
  - LOW: US4 scenario 4 and FR-007 name the three lists exactly.
