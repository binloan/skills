# Translate to US English blueprint

This draft specifies `translate-german-to-us-english` and `translate-german-to-us-english-fast`. Review the [US English reference](translate-to-us-english/references/us-english.md) before packaging either skill. Follow the [skill production rules](MASTERSKILL_BLUEPRINT.md#skill-production-rules).

## Workflows

| Skill | Use | Workflow |
| --- | --- | --- |
| `translate-german-to-us-english` | Professional, official, or publication work where independent review matters | Profile audience, purpose, and register. Use a translator and an independent verifier. Research consequential terminology, record the sources and wording decisions, and check the translation in both directions against the original. Revise and independently recheck reported issues. Deliver a short review that identifies material uncertainties and the checks performed. |
| `translate-german-to-us-english-fast` | Everyday translation or requests that prioritize turnaround and token use | Translate in the active session with zero subagents. Keep routine decisions in context. Return pasted text in chat without working files. Make one brief source comparison and flag only uncertainties that affect meaning or use. Preserve unfamiliar names as supplied unless the user provides an approved form. |

## Source routing

**Source routing.** Translate German → US English (`en-US`). Clarify mismatched or materially mixed input.

> ✅ Flag French input and ask how to proceed.
>
> ❌ Translate it under German → US English.

## Dates

**Make dates unambiguous.** Spell out the month in prose when a numeric date could be misread. Keep required field formats. Flag unresolved dates without guessing.

> ✅ Keep `03/04/2026` and flag it when the source gives no date convention.
>
> ❌ Assume it means March 4.

## Numbers

**Preserve numeric values.** Use target-locale separators in prose. Preserve the value, precision, currency, and units. Keep numeric IDs as written.

> ✅ `1.250,00 EUR` → `1,250.00 EUR`.
>
> ❌ `1.250,00 EUR` → `1,250.00 USD`.

## Translator guidance

Use the [German-to-US-English reference](translate-to-us-english/references/us-english.md) to flag decisions that benefit from context, such as choosing a verb's sense, carrying register, and preserving attribution and practical requirements when restructuring sentences. Preserve company designators within the original names. Evaluate the guidance on whole passages for accuracy and naturalness.

## Packaging and delivery

- **Package each skill independently.** Use the corresponding [German workflow](TRANSLATE_TO_GERMAN_BLUEPRINT.md) as the starting point. Ship a copy of `references/us-english.md`, both Python helpers, and the upstream license and notice in each package. Keep `SKILL.md` short and link the locale reference where translation and review occur.
- **Preserve the supplied format.** Accept pasted text, DOCX, Markdown, plain text, and HTML. For DOCX, keep segment IDs and formatting markers, retain the existing visible-text confirmation when tracked changes or comments are present, and pass `--lang en-US` to `docx_text.py inject`. Keep source files intact. Run `check_structure.py SOURCE FINAL --final` on every file, review number warnings, and deliver a sibling copy named `name-en-US.ext` with a numeric suffix if necessary.
- **Check meaning separately from structure.** Compare dates, quantities, units, and currencies against the original. The structure check compares digit sequences after stripping separators. It can miss decimal-position changes and warn on correct date reformatting.

## Validation

- **Use blind, human-authored fixtures.** Start with German source material and aligned English references. Record original direction and known adaptations, and check whether the English reference follows US conventions. Hold back the English references until translation and review are complete. Store fixtures and published references under `data/translation-test-texts/`, fixture scripts under `data/translation-test-scripts/`, and run artifacts under `tmp/translation/`.
- **Compare the workflows.** Run both on the same pasted text and representative DOCX with comparable settings. Record elapsed time and input and output tokens across the full run, including agents and revisions. Record any incomplete runs. Have a bilingual reviewer compare the outputs for fidelity, register, terminology, and US English fluency.
- **Check file behavior.** Validate both packages and exercise supported formats, final structure checks, DOCX proofing language, and filename collision handling. Check that fast runs use zero subagents and create no working files for pasted text. Verify Word rendering separately if available.
