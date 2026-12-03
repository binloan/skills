---
name: translate-german-to-us-english
description: Translate German text or files into US English (en-US) with independent verification. Use for professional or official documents that need careful translation and preservation of format and tone.
---

# Translate German to US English

## 1. Prepare

**Source routing.** Translate German → US English (`en-US`). Read the entire source and clarify mismatched or materially mixed input before translating.

**Keep the original.** Use a unique working folder under `tmp/translation/` in the user's project. Keep a source copy for comparison. Use Python 3 and the scripts in this skill. Pass absolute paths to subagents.

- For `.docx`, run `python scripts/docx_text.py extract SOURCE.docx -o segments.json`. If extraction reports tracked changes or comments, ask before translating visible text only. Preserve comments and deleted text.
- For `.md`, `.txt`, `.html`, and `.htm`, edit a copy and preserve syntax, markup, and structure. For pasted text, save a source copy as `source.txt` and return the translation in chat.
- For other formats, ask for DOCX, Markdown, plain text, or HTML.

**Profile the source.** In `profile.md`, record who writes to whom, the intended audience, purpose, register, and any preferences the user gave. Ask about unresolved choices that materially affect the translation. Use the [German-to-US-English reference](references/us-english.md).

## 2. Translate

**Delegate translation.** Give a translator agent the source, profile, and language reference. For a long document, keep that translator across consecutive batches. Break at headings outside tables and check joins for terminology, numbering, and references.

- **Translate in context.** Preserve the intent, tone, and effect of each passage in natural US English. Use the whole document and the surrounding passage to resolve meaning. Rework sentences within their paragraph where it helps readability and preserves scope.
- **Preserve content.** Keep qualifiers, claims, names, quantities, references, URLs, code, and placeholders. Preserve company designators. Research unfamiliar names or terms when the choice matters. Record sources, consequential choices, and remaining uncertainties in `glossary.md`. Mark unresolved draft text with `[?]`.
- **Preserve structure.** Keep text in its original paragraph or cell. For DOCX, create an ID-to-text `translation.json` with every extracted ID. Preserve `<t1>…</t1>`, `<o1/>`, `<tab/>`, and `<br/>` markers. Run `python scripts/docx_text.py inject SOURCE.docx translation.json DRAFT.docx --lang en-US`. For other supported files, use the edited copy as the draft.

## 3. Verify and revise

**Delegate independent review.** Give a separate verifier the source, draft, profile, glossary, and language reference. Have it compare source to draft for omissions and draft to source for additions. Ask it to flag changed meaning, register, awkward phrasing, inconsistent terms, and any unresolved or incorrectly reformatted values. For files, have it run `python scripts/check_structure.py SOURCE DRAFT` and review digit warnings against the source.

**Resolve findings.** Ask the verifier for locations, proposed corrections, and severity. Have the translator fix material issues and consider style suggestions in context. Rebuild the draft and have the verifier recheck the corrections. Resolve `[?]` markers with faithful wording and report residual uncertainty outside the translation. If one further round leaves a material issue open, report it in the review.

## 4. Deliver

**Check and save.** For files, run `python scripts/check_structure.py SOURCE FINAL --final`, fix failures, and review digit warnings. Save the checked file next to the source as `name-en-US.ext`, using a numeric suffix if the name is already taken. For pasted text, return the checked translation in chat.

**Report the review.** Summarize the checks performed, any consequential wording decisions, and any open points. Identify what the scripts checked and what the verifier reviewed. If independent review is unavailable, disclose that limitation before presenting an unchecked translation as a draft.
