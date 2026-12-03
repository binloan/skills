---
name: translate-english-to-german-fast
description: Quickly translate English text or a DOCX, Markdown, plain text, or HTML file into German for Germany (de-DE) with a brief self-check and structure checks for files.
---

# Translate English to German Fast

## 1. Translate

**Source routing.** Translate English → German (`de-DE`). Clarify mismatched or materially mixed input.

**Work in this session.** Read the source and translate it directly with zero subagents. Keep decisions about register and terminology in context.

**Match the reader.** Use the user's preferences and infer the audience, tone, and `Sie` or `du` from the source. Follow [German conventions](references/german.md). Phrase each passage as a German writer would in that situation and use consistent terminology.

> ✅ “Dear Ms Taylor” becomes “Sehr geehrte Frau Taylor” in a formal letter.
>
> ❌ “Liebe Frau Taylor” adds familiarity the source does not convey.

**Keep the facts.** Preserve meaning, qualifiers, names, quantities, references, URLs, code, and template placeholders. Keep unfamiliar proper names as supplied. Use German number and date formats where appropriate.

> ✅ “Up to 20 guests” becomes “bis zu 20 Gäste”.
>
> ❌ “20 Gäste” turns a limit into a fixed number.

## 2. Keep the format

**Pasted text.** Translate and check it in chat. Create working files only for file inputs.

**Files.** Keep the original intact and use a unique working folder under `tmp/translation/`. Use Python 3 for the scripts, with paths relative to this skill directory. For `.md`, `.txt`, `.html`, and `.htm`, edit a copy and preserve syntax, markup, and layout. For `.docx`:

1. Run `python scripts/docx_text.py extract SOURCE.docx -o segments.json`. If extraction reports tracked changes or comments, ask before translating visible text only. Keep comments and deleted text as supplied.
2. Write `translation.json` as an ID-to-text map containing every extracted ID. Preserve formatting tags such as `<t1>…</t1>` and structural markers such as `<o1/>`, `<tab/>`, and `<br/>`.
3. Run `python scripts/docx_text.py inject SOURCE.docx translation.json FINAL.docx --lang de-DE`.

> ✅ Translate each table cell under its own segment ID and keep its formatting tags.
>
> ❌ Merge two cells into a single translated paragraph.

**Long files.** Work through consecutive batches in this session. End batches at headings outside tables and keep terms, numbering, and references consistent across joins.

## 3. Check and deliver

**Check meaning once.** Compare the translation with the source for omissions, changed meaning, numbers, and consistent address. Correct issues you find. Put material assumptions or unresolved terms in a brief delivery note, outside the translation.

**Check files before delivery.** Run `python scripts/check_structure.py SOURCE FINAL --final`. Review number warnings against the source, fix failures, and rerun the check. Save the result next to the source as `name-de.ext`, adding a numeric suffix if needed to avoid overwriting a prior output. For pasted text, return the German in chat. For other file formats, ask for DOCX, Markdown, plain text, or HTML.
