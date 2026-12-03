# Add Korean-to-German translation skills

Add `translate-korean-to-german` and `translate-korean-to-german-fast` for Korean input and German for Germany (`de-DE`). Both use the existing translation rules, document checks, and `-de` delivery suffix. Quality delegates translation and independent verification. Fast translates and self-checks in the active session.

## Implementation

- [x] Write a pair-specific blueprint and a compact language reference. Carry over the established German conventions. Use Korean-specific notes for interpreting speech levels, implied actors, titles and kinship terms, dates, and quantities.
- [x] Package the quality and fast workflows independently with the shared reference, existing helpers, license, and notice. Update the README, usage guide, and script index.
- [x] Validate both packages and test DOCX extraction, injection with `de-DE`, and final structure. Run behavioral tests on local human-authored samples and record the results.

## Tests

| Fixture | Workflow | Inspect |
| --- | --- | --- |
| `Text5_KO.docx`, official treaty excerpt | Quality | Clause scope, units and dates, official titles, paragraph IDs, independent review and recheck if findings require revision |
| `Text6_KO.docx`, family dialogue excerpt | Fast | Family register, speaker and actor continuity, faithful details, zero subagents, `de-DE` proofing, and final structure |
| Short Korean excerpt and out-of-pair input | Fast, pasted | Direct output without working files and clarification for language mismatch |

Keep published German parallel texts out of the translation and review until the run finishes. Use the Korean source to evaluate fidelity. The `Text6` parallel edition differs in some details, including the basket description. Use ignored fixture and artifact paths and report any limitations on external terminology, Word rendering, or timing separately.

Both packages passed skill validation. The packaged DOCX helpers independently rebuilt 557 paragraphs across all 22 local fixtures with zero failures. Both installed references match the maintained copy.

- Fast mode translated all five paragraphs of the family story with natural informal address. It kept the large basket as described in the Korean text and followed the child's perspective through the dialogue. Final structure, number, ZIP integrity, `de-DE` proofing, and source-byte checks passed. The run used zero subagents.
- The pasted-text check translated a child's Korean question to their grandmother and requested clarification when given English. The fast test used zero working files and zero subagents.
- Quality mode translated all 20 treaty paragraphs. The independent verifier caught a clause whose German draft conveyed an aim while the Korean called for an effort. The translator corrected it and the verifier confirmed the final version. Final structure, ZIP integrity, `de-DE` proofing, and source-byte checks passed. The verifier reconciled the two number warnings against the original dates, where October and April appeared as digits.
- The blind translation tests withheld the parallel German text and skipped searches that might expose it. Official treaty wording was checked against the Korean excerpt only. Visual Word rendering and comparative speed and token use were outside these checks.
