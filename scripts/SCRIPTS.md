# Project scripts

Run these commands from the repository root. Each translation skill ships with the two document helpers. Use the path for the installed skill and pass `--lang de-DE` for German or `--lang en-US` for US English when injecting DOCX text.

| Script | Purpose | Example |
| --- | --- | --- |
| `docx_text.py extract` | Extract labeled DOCX segments as JSON. | `python skills/translate-english-to-german/scripts/docx_text.py extract SOURCE.docx -o segments.json` |
| `docx_text.py inject` | Build a translated DOCX and set its proofing language. | `python skills/translate-english-to-german/scripts/docx_text.py inject SOURCE.docx translation.json FINAL.docx --lang de-DE` |
| `check_structure.py` | Check structure and flag digit differences. Final mode also checks for unresolved markers and missing DOCX segment IDs. | `python skills/translate-english-to-german/scripts/check_structure.py SOURCE.docx FINAL.docx --final` |
| `benchmark_language_pairs.py` | Local fixture script that runs matched Codex CLI benchmarks on a supplied public excerpt and saves timing and root token telemetry. | `python data/translation-test-scripts/benchmark_language_pairs.py CODEX_EXE tmp/translation/RUN --direction de-en --excerpt "PUBLIC_GERMAN_TEXT" --format pasted` |
