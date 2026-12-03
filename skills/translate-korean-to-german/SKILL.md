---
name: translate-korean-to-german
description: Translate Korean text or files into German for Germany (de-DE) with an independent verifier. Use for professional or official translation that needs careful review and preservation of format and tone.
---

# Translate Korean to German

## 1. Prepare

**Source routing.** Translate Korean → German (`de-DE`). Read the entire source and clarify mismatched or materially mixed input before translating.

**Keep the original.** Use a unique working folder under `tmp/translation/` in the user's project. Keep a source copy for comparison. Use Python 3 and the scripts in this skill. Pass absolute paths to subagents.

- For `.docx`, run `python scripts/docx_text.py extract SOURCE.docx -o segments.json`. If extraction reports tracked changes or comments, ask before translating visible text only. Preserve comments and deleted text.
- For `.md`, `.txt`, `.html`, and `.htm`, edit a copy and preserve syntax, markup, and structure. For pasted text, save a source copy as `source.txt` and return the translation in chat.
- For other formats, ask for DOCX, Markdown, plain text, or HTML.

**Profile the source.** Record the audience, purpose, tone, and forms of address in `profile.md`. Describe relevant speaker relationships and user preferences. Ask about unresolved choices that materially affect the translation. Use the [Korean-to-German reference](references/german.md).

## 2. Translate

**Delegate translation.** Give a translator agent the source, profile, and language reference. Keep that translator across consecutive batches of long documents. Break at headings outside tables and check joins for terminology, numbering, and cross-references.

- **Translate in context.** Use the whole document and surrounding passage to resolve what the source means and does. Write natural German that preserves the intent and tone. Restructure sentences within their paragraph when it helps and preserves scope.
- **Preserve content.** Keep claims, qualifiers, names, company designators, quantities, references, URLs, code, and placeholders. Research unfamiliar names or terms when the choice matters. Record sources, consequential choices, and remaining uncertainties in `glossary.md`. Mark unresolved draft text with `[?]`.
- **Preserve structure.** Keep text in its original paragraph or cell. For DOCX, create an ID-to-text `translation.json` with every extracted ID. Preserve `<t1>…</t1>`, `<o1/>`, `<tab/>`, and `<br/>` markers. Run `python scripts/docx_text.py inject SOURCE.docx translation.json DRAFT.docx --lang de-DE`. For other supported files, use the edited copy as the draft.

## 3. Verify and revise

**Delegate independent review.** Give a separate verifier the source, draft, profile, glossary, and language reference. Have it compare source to draft for omissions and draft to source for additions. Check clause scope, implied actors, register for each relationship, term choices, and original values. For files, have the verifier run `python scripts/check_structure.py SOURCE DRAFT` and review digit warnings against the source.

**Resolve findings.** Ask for locations, proposed corrections, and severity. Have the translator correct material issues and consider style suggestions in context. Rebuild the draft and have the verifier recheck the corrections. Resolve `[?]` markers with faithful wording and report any remaining ambiguity outside the translation. If one further round leaves a material issue open, report it in the review.

## 4. Deliver

**Check and save.** For files, run `python scripts/check_structure.py SOURCE FINAL --final`, fix failures, and review digit warnings. Save the checked file next to the source as `name-de.ext`, using a numeric suffix if needed. For pasted text, return the checked translation in chat.

**Report the review.** Summarize the checks, consequential choices, and material uncertainties, including legal or tax terms that need review. Distinguish script checks from the verifier's assessment. If independent review is unavailable, disclose that limitation and label any translation a draft.
