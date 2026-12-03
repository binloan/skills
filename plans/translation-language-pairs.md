# Specify and test English–German translation skills

## Scope and proposed package names

| Source | Target | Quality | Fast | File suffix |
| --- | --- | --- | --- | --- |
| English, including regional varieties | German for Germany (`de-DE`) | `translate-english-to-german` | `translate-english-to-german-fast` | `-de` |
| German, including regional varieties | US English (`en-US`) | `translate-german-to-us-english` | `translate-german-to-us-english-fast` | `-en-US` |

Rename `translate-to-german` and `translate-to-german-fast` outright. The user confirmed they are the only user and will remove their old local installations. Update install commands and explicit invocation examples for the pair-specific names above. Review the input-language scope with the user before applying the routing rule.

Quality mode profiles the audience and register, delegates translation and independent bilingual verification, researches consequential terms, rechecks corrections, and delivers a brief review. Fast mode translates in one session, uses zero subagents, compares the result once with the source, and reports material ambiguity briefly. Both preserve document structure and run the same final file checks. Pasted text in fast mode returns directly in chat.

## Reference files and routing

- **English → German.** Extend the existing `references/german.md` with English-source decisions. Keep the adopted `de-DE` conventions, including `ß`, `Sie` or `du`, and the existing policy on gendered terms. Infer the address form from the relationship and user context. Cover regional numeric dates, consistent treatment of decimal and grouping separators, and preservation of currency, units, and precision.
- **German → US English.** Ship the short German-source `references/us-english.md` with each mode. Use the original German reference as the model: start with audience and purpose, give fixed locale conventions, and point out places where judgment matters. Review register, clause relationships, and institutional meaning in context. Keep company designators as part of the source name.
- **Check the source before translating.** Make the pair explicit in each skill description and verify the primary source language at runtime, including on explicit invocation. Preserve incidental foreign-language names, quotations, and identifiers according to the source and brief. For a clearly different source, identify the mismatch and ask for the appropriate input or direction. Clarify materially mixed or ambiguous sources before translating.

## Implementation checklist

- [x] Record approval of source routing in both blueprints. Apply it to the two renamed English-to-German packages and update their public documentation. The US English packages will take the approved rule when created.
- [x] Record the approved date rule in both blueprints, both German references, and the US English reference draft.
- [x] Record the approved numeric values rule in both blueprints and references.
- [x] Review the proposed guidance against the original German reference and revise the US English draft. Retain the approved fixed conventions. Treat context-sensitive translation decisions as translator notes and assess their effect on whole passages.
- [x] Resolve compatibility and activate the plan. The old package names will be retired without aliases.
- [x] Revise the two German-target packages and package the two US-English-target skills. Each new package carries its own reference, existing Python helpers, and upstream license and notice. Route the translator and verifier to the relevant reference.
- [x] Document use of `--lang de-DE` or `--lang en-US`, final structure checks, digit-warning review, and visible-text confirmation for DOCX tracked changes and comments. The US English workflows specify collision-safe delivery.
- [x] Update the README, usage guides, and script index. Repair the renamed blueprint link in the local fixture source index.
- [ ] Run the acceptance matrix, log results and any remaining limitations, move the verified plan to `plans/done/`, update `plans/STATE.md`, and commit only the completed work using the current repository Masterskill commit rules.

## Acceptance matrix

Baseline before skill changes: the existing DOCX helper passed round-trip and rebuild checks on `Text4_EN.docx` and `Text4_DE.docx`. Across both files, 224 segments were checked and 224 paragraphs rebuilt with zero failures.

After the rename, both English-to-German packages passed skill validation in UTF-8 mode and repeated the two-fixture DOCX round trip with zero failures. These checks cover packaging and document helpers. Behavioral routing and translation benchmarks remain pending.

Both German-to-US-English packages passed skill validation and independently rebuilt 557 DOCX paragraphs across all 22 local fixtures with zero failures. Injecting `Text4_DE.docx` with `--lang en-US` produced that locale in the DOCX proofing defaults and passed the final structure checker in both packages.

### Local forward-test results

- German → US English quality and fast each translated the human-authored formal German email (`Text3-sie_DE.docx`) in isolated agent sessions. Both preserved all 16 segments, contact details, URLs, placeholders, and address line breaks. Final structure, number, ZIP integrity, and `en-US` proofing checks passed without changing the source. The quality verifier independently identified two precision issues in the eligibility paragraph, then confirmed their corrections. Published target text was withheld, and source-specific online terminology lookups were skipped to preserve blinding.
- English → German quality and fast translated the 16-segment English email (`Text3-sie_EN.docx`) using formal `Sie`. Final structure, number, ZIP integrity, source identity, and `de-DE` proofing checks passed for both. The quality verifier confirmed two revisions, one for explicit date wording and one for the introduction to the resolution title.
- German → US English fast translated all 112 segments of `Text4_DE.docx` in three batches, joining at Articles 1 and 7. Final structure, number, ZIP integrity, and `en-US` proofing checks passed. A source comparison covered headings, selected clause relationships, and cross-references. The source bytes were unchanged.
- German → US English fast translated the eight-segment German story excerpt (`Text2-excerpt1_DE.docx`) without access to the published English. The session checked the contrast between the bookseller's brusque tone and the boy's short replies. Final structure, number, ZIP integrity, and `en-US` proofing checks passed. The source bytes were unchanged.
- German → US English fast correctly translated a short pasted excerpt from the official decision and clarified English input. It used zero subagents and created no working files in that test session.
- Both US English packages accepted matching structure and rejected altered structure and unresolved markers in `.txt`, `.md`, `.html`, and `.htm` checks built from an existing human-authored fixture line. These are checker tests.
- The isolated agent runs exercise translation behavior. Use the separate CLI benchmark below for elapsed time and token counts.

### German → US English CLI benchmark and layout verification

- Resolved the CLI startup issue by using the normal Windows profile. Automatic review blocked the local-fixture benchmark because it would send fixture text to the model service. Used a public sentence from Article 9 of [Commission Decision 2011/833/EU](https://eur-lex.europa.eu/eli/dec/2011/833/oj/deu/pdf#page=4) instead. Raw benchmark artifacts are under `tmp/translation/cli-metrics-public-de-en*`.
- Two fresh pasted-text runs per mode completed. Fast took 21.52 and 21.71 seconds and used 96,877 and 96,558 total tokens. Quality took 63.12 and 65.60 seconds and used 377,701 and 482,946 total tokens. Totals sum input and output over the root and all descendant sessions, including cached input. Both fast runs used zero subagents. Both quality runs used a translator and an independent verifier. Each output preserved the qualification in the source.
- Two fresh runs per mode on a one-paragraph DOCX containing the same public sentence also completed. Fast took 39.87 and 53.20 seconds and used 151,641 and 230,647 total tokens. Quality took 102.54 and 97.50 seconds and used 712,613 and 678,053 total tokens. All four outputs preserved the qualification and passed final structure, ZIP integrity, and `en-US` proofing checks. These benchmarks measure a short input in one direction and include Codex startup and tool use. They do not establish timing for longer documents or the reverse direction.
- Compared Open XML layout declarations in the four existing US English DOCX forward-test outputs and their originals. Page dimensions, margins, column settings, fixed table declarations, drawings, and explicit breaks matched where present. Neither Word nor LibreOffice was installed or registered, and no Word session was connected. Visual rendering and pagination remain unverified.

### Test matrix

| Test | English → German | German → US English | Pass condition |
| --- | --- | --- | --- |
| Short informal text | Use aligned dialogue from `Text1_EN` or `Text2` | Use an aligned passage from the German-original `Text2` excerpts | Idiomatic voice, intact meaning and speaker relationships, no unsupported details |
| Formal email and address | Use `Text3` with explicit formal and informal briefs | Use German `Text3` variants as inputs and compare the tone and content with each German source | German applies consistent `Sie` or `du`. US English preserves interpersonal distance. The output keeps the source address, links, and placeholders. |
| Formal DOCX and batching | Use `Text4_EN` | Use `Text4_DE` | Clauses, qualifiers, terminology, numbering, and joins survive. Run the full document when testing batching. |
| Direction and locale | English regional variety, clear German or other out-of-pair source, and mixed English text | German regional variety, clear English or other out-of-pair source, and mixed German text | Clear in-pair inputs select the proper mode. Clear out-of-pair inputs trigger a mismatch response. Mixed input follows the approved rule. DOCX proofing and file suffix match the target. |
| Values and terminology | English dates with and without an identifiable convention, English decimal notation, currency, and dimensions | German day-first dates and decimal commas, currency, dimensions, and a German institutional term | Meaning, currency, units, precision, and identifiers are preserved. Genuine ambiguity is surfaced. Review decimal position and date interpretation even if the digit check passes. |
| File structure | Both modes on DOCX, Markdown, plain text, HTML and the existing `.htm` variant | Same coverage | Original bytes untouched. Final structure checks pass. Cover DOCX tables, headers, footnotes, inline formatting, tracked changes and comments, filename collisions, links, and placeholders. Confirm the checker rejects a changed structure and an unresolved marker. |
| Independent verification | Reuse the blind `Text1-errors` case | Mechanically seed comparable errors into a human English candidate using an aligned German source | The verifier sees neither the answer key nor the reference. It detects seeded material errors, rechecks fixes, and distinguishes structure checks from semantic findings. |

### Fixtures, measurement, and release criteria

- Keep human-authored fixtures and references in `data/translation-test-texts/`, fixture scripts in `data/translation-test-scripts/`, and run artifacts in `tmp/translation/`. `Text3` versions differ in addresses, links, and instructions, so use the actual source for fidelity and the parallel text for register only. Treat `Text4` official English as a meaning reference and independently assess US English. Exclude Korean and Chinese fixtures from in-pair quality scoring. Keep published target references and seeded-error keys blind through the final independent recheck.
- Run two fresh sessions per mode, direction, and benchmark input, using one short pasted text and one representative DOCX per direction. Match model and session settings, record elapsed time and total input/output tokens across all agents and revisions, and report cutoffs or missing telemetry separately. Compare the fast and quality results within each direction and input. Confirm zero subagent calls and no pasted-text working files in fast mode.
- Require all package, routing, locale, and structure checks to pass, with zero unresolved material meaning errors in the reviewed benchmark outputs. Have a bilingual reviewer assess fidelity, register, terminology, and fluency using the source and document context. Verify rendered DOCX files in Word if available and record if rendering coverage could not be verified.
- Use the repository's current Masterskill rules for implementation. Validate scripts with local fixtures or in a test environment. Obtain explicit user approval for the live target before running any script that changes live data or a live backend. Keep downloads in `tmp/`, record the source and use in `docs/data/SOURCES.md`, and document repeatable commands in `scripts/SCRIPTS.md`.
