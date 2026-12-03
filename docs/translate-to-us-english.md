# Translate German to US English

Install either skill using the commands in the [README](../README.md).

- `translate-german-to-us-english` uses a translator and an independent verifier. It returns the translation with a brief review of the checks and any open points. Have subagent support available.
- `translate-german-to-us-english-fast` translates directly with a brief self-check. Material ambiguities appear in a short note alongside the translation.

Both accept German pasted text or a DOCX, Markdown, plain text, or HTML file. Pasted text comes back in chat. For files, have Python 3 available. The skill saves a copy with `-en-US` appended to the filename and sets US English proofing for DOCX.

You can specify the intended audience, tone, or house style when you supply the source.
