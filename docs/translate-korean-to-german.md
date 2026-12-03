# Translate Korean to German

Install either skill using the commands in the [README](../README.md).

- `translate-korean-to-german` uses a translator and an independent verifier, then returns the translation with a brief review. Have subagent support available.
- `translate-korean-to-german-fast` translates directly and compares the result with the source once. Material ambiguities appear in a short note alongside the translation.

Both accept Korean pasted text or a DOCX, Markdown, plain text, or HTML file. The output uses German for Germany (`de-DE`). Pasted text comes back in chat. For files, have Python 3 available. The skill saves a copy with `-de` appended to the filename and sets German proofing for DOCX.

When you provide the source, you can also specify the audience, tone, or preferred form of address.
