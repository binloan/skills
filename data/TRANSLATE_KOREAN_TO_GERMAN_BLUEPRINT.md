# Translate Korean to German blueprint

The two packages, `translate-korean-to-german` and `translate-korean-to-german-fast`, translate Korean into German for Germany (`de-DE`). Apply the [project translation guidance](../docs/agent/rules.md#writing-translation-guidance) and the established German date, number, and style conventions. Use the [Korean-to-German reference](translate-korean-to-german/references/german.md) for source-specific guidance.

## Workflows

- **Quality.** Profile the document and its relationships. Use a translator and an independent verifier. Research consequential terminology, revise material findings, and deliver a short review.
- **Fast.** Translate and self-check in the active session with zero subagents. Keep pasted text in chat and flag material uncertainty briefly.
- **Both modes.** Clarify mismatched or materially mixed input. Preserve the source file, structure, and exact identifiers. Keep the established visible-text confirmation for DOCX comments and tracked changes. Support DOCX, Markdown, plain text, HTML, and HTM. Set DOCX proofing to `de-DE`, run the final structure check, and deliver a sibling file with `-de` in its name.

## Reference and packaging

Ship the same language reference and copies of the existing document helpers and license files in both packages. Treat Korean speech levels, omitted actors, address terms, and clause relationships as context cues. Evaluate the meaning of a whole passage and allow different natural renderings. Keep date and number conventions fixed, and inspect Korean numeral units and date fields before reformatting them.

Background for the context notes includes research on [addressee and subject honorification](https://aclanthology.org/C96-2117/) and [omitted participants in Korean conversation](https://doi.org/10.3390/languages11060110).

## Validation

Use `Text5_KO.docx` for formal treaty language and `Text6_KO.docx` for informal dialogue. Keep the published German texts out of translator and verifier sessions. Judge fidelity against the Korean input, since parallel editions can differ. Keep fixtures and artifacts in the [existing ignored paths](TRANSLATE_TO_GERMAN_BLUEPRINT.md#test-material) and record results in the implementation plan.
