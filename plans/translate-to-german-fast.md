# Add translate-to-german-fast

The existing skill delegates translation and independent verification, then sends fixes back through both agents. It also writes a profile, glossary, and review, and researches unfamiliar names. These steps add work before delivery.

## Proposed workflow

- **Use the active session.** Translate directly with zero subagents. Infer the audience, register, and `Sie` or `du` from the source and follow any user preferences. Keep the German language conventions, idiomatic phrasing, consistent terms, and fidelity to names, numbers, qualifiers, and placeholders. Preserve unfamiliar names as supplied and flag material uncertainty briefly. Apply the same terminology across consecutive batches of long files.
- **Return pasted text directly.** Do a brief inline check for missing content, changed meaning, numbers, and register. Return the translation in chat with a short note only when an assumption or ambiguity materially affects it. Keep routine profile, glossary, and review work in the active session.
- **Keep the instructions lean.** Use short named rules and paired ✅/❌ examples where they clarify what the translator should do.
- **Keep the file workflow.** Support DOCX, Markdown, plain text, and HTML. Use the existing extract and inject scripts for DOCX, preserve the source and its structure, and keep the visible-text confirmation for tracked changes or comments. Run `check_structure.py --final` on every file, review any number warnings, and resolve hard failures before delivery. Save with the existing `-de` filename convention and avoid overwriting a prior output. Report material open points alongside the file.

## Implementation and acceptance

- [x] Add `skills/translate-to-german-fast/` with a concise `SKILL.md` for quick translation requests. Package copies of the existing German reference, file helpers, licence, and notice so the new skill installs independently. Keep the existing skill files and invocation intact.
- [x] Add the new install command and usage example to the README. Update the translation guide and script index to cover both skills and identify the original skill as the option for independent review.
- [x] Validate the skill package and exercise pasted text and each file format. Check DOCX segment IDs and tags, Markdown and HTML structure, placeholders, and numbers. Confirm zero subagent calls and that pasted text produces no working files. Reuse the repository’s human-authored fixtures where available.
- [x] Benchmark both workflows on the same short text and representative DOCX in fresh sessions with comparable settings. Record wall-clock time from request to final result and compare completed runs. Hold back published German references until the final outputs are available. Compare fidelity, omissions, register, and fluency.

## Verification

- Skill validation passed. The packaged DOCX helper rebuilt 557 segments across 22 local fixtures with zero failures.
- Delivered translations passed the final checker for DOCX, Markdown, plain text, HTML, and HTM. The DOCX smoke check also matched segment IDs, line break tags, and template placeholders. A deliberately changed Markdown structure and unresolved marker failed as expected.

## Benchmark

Two fresh Codex CLI sessions per skill and input used the same settings. Times include session startup and use a four-minute cutoff per run. The pasted text was the opening of the formal Wikimedia template. The DOCX was the five-paragraph Korean story excerpt `Text6_KO.docx`.

| Input | Fast runs | Fast median | Original runs |
| --- | ---: | ---: | ---: |
| Pasted text | 24.73 s, 24.25 s | 24.49 s | Cutoff, 229.23 s |
| DOCX | 80.77 s, 90.60 s | 85.69 s | Cutoff, 226.06 s |

The original medians could only be bounded because one run per input reached the cutoff. All four fast runs completed with zero subagent calls. Both fast pasted-text runs left no working files, and both fast DOCX outputs passed the final checker.

The fast outputs kept the formal address and placeholder in the pasted text and all five paragraphs and the informal voice in the story. The original pasted-text run researched the institutional term and used `Kuratorium`. One fast run used `Vorstand` and flagged it for review. The other kept the English resolution reference. The story versions differed mainly in phrasing, such as `lächelte` in the fast outputs and `grinste` in the original. Both workflows kept the source’s large basket without adopting the published German rendering’s added material detail.
