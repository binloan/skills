---
name: translate-korean-to-german-fast
description: Quickly translate Korean text or files into German for Germany (de-DE) in the active session with a brief self-check and structure checks for files.
---

# Translate Korean to German Fast

## 1. Translate

**Source routing.** Translate Korean → German (`de-DE`). Clarify mismatched or materially mixed input before translating.

**Work in this session.** Read the entire source and translate directly with zero subagents. Use the [Korean-to-German reference](references/german.md). Let the audience, speaker relationships, and surrounding passage guide the wording. Preserve meaning, tone, qualifiers, names and company designators, quantities, links, code, and placeholders. Keep unfamiliar names as supplied unless the user gives an approved form.

## 2. Keep the format

**Pasted text.** Translate and check it in chat without creating working files.

**Files.** Keep the original intact. Use a unique working folder under `tmp/translation/` and Python 3 with the scripts in this skill. Edit a copy of `.md`, `.txt`, `.html`, or `.htm` files and preserve syntax and structure. For `.docx`:

1. Run `python scripts/docx_text.py extract SOURCE.docx -o segments.json`. If extraction reports tracked changes or comments, ask before translating visible text only. Preserve comments and deleted text.
2. Write `translation.json` as an ID-to-text map containing every extracted ID. Preserve `<t1>…</t1>`, `<o1/>`, `<tab/>`, and `<br/>` markers.
3. Run `python scripts/docx_text.py inject SOURCE.docx translation.json FINAL.docx --lang de-DE`.

For other formats, ask for DOCX, Markdown, plain text, or HTML. For long files, work in consecutive batches with joins at headings outside tables. Keep terms and cross-references consistent.

## 3. Check and deliver

**Check once.** Compare the translation with the source for omissions, changed meaning, numbers, and tone. Fix errors and note material uncertainties briefly outside the translation.

**Check files.** Run `python scripts/check_structure.py SOURCE FINAL --final`. Review digit warnings against the source and resolve errors before delivery. Save the checked file next to the source as `name-de.ext`, adding a numeric suffix if needed. Return pasted text directly in chat.
