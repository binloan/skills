# Translate to German

Install either skill using the commands in the [README](../README.md).

- `translate-to-german` translates with subagents and returns an independent review. Have Python 3 and subagent support available.
- `translate-to-german-fast` translates in the active session with a brief self-check. Pasted text comes back in chat. For files, have Python 3 available for the final structure check. Any material ambiguity is noted alongside the translation.

Both accept pasted text or a DOCX, Markdown, plain text, or HTML file. For a file, the skill saves a copy with `-de` appended to the filename.

You can specify the intended audience or preferred form of address when you supply the source.
