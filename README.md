# Skills

Skills for building features, reorganizing existing projects, and translating documents from English or Korean into German and from German into US English.

## Install

Run the command for the skill you want in your project.

```sh
npx skills add binloan/skills --skill masterskill
npx skills add binloan/skills --skill masterskill-migration
npx skills add binloan/skills --skill translate-english-to-german
npx skills add binloan/skills --skill translate-english-to-german-fast
npx skills add binloan/skills --skill translate-german-to-us-english
npx skills add binloan/skills --skill translate-german-to-us-english-fast
npx skills add binloan/skills --skill translate-korean-to-german
npx skills add binloan/skills --skill translate-korean-to-german-fast
```

To install from a local checkout, replace `binloan/skills` with the path to that checkout.

## Use

### masterskill

> Use masterskill to add CSV export to the reports page.

The agent records the export plan in `plans/`, tracks its status in `plans/STATE.md`, and follows the project’s coding conventions. When the feature is complete, it commits the feature’s changes automatically.

To resume in a later session, ask the next agent to continue the CSV export plan. It checks the recorded progress against the implementation before picking up the next step.

### masterskill-migration

> Use masterskill-migration to move the build scripts into `scripts/` and keep CI working.

The agent maps script callers, records the current checks, and verifies each reversible stage against that baseline.

### translate-english-to-german

> Use translate-english-to-german to translate this English document into German.

The skill translates the text, checks the result independently, and returns it with a review. See the [translation guide](docs/translate-to-german.md) for supported formats.

### translate-english-to-german-fast

> Use translate-english-to-german-fast to translate this English text into German.

Get a direct translation in the active session with a brief self-check and structure checks for files. See the [translation guide](docs/translate-to-german.md) for both workflows.

### translate-german-to-us-english

> Use translate-german-to-us-english to translate this German document into US English.

Get a translation with an independent review. See the [US English translation guide](docs/translate-to-us-english.md) for supported formats.

### translate-german-to-us-english-fast

> Use translate-german-to-us-english-fast to translate this German text into US English.

Get a direct translation with a brief self-check. See the [US English translation guide](docs/translate-to-us-english.md) for both workflows.

### translate-korean-to-german

> Use translate-korean-to-german to translate this Korean document into German.

Get a translation with an independent review. See the [Korean-to-German translation guide](docs/translate-korean-to-german.md) for supported formats.

### translate-korean-to-german-fast

> Use translate-korean-to-german-fast to translate this Korean text into German.

Get a direct translation with a brief self-check. See the [Korean-to-German translation guide](docs/translate-korean-to-german.md) for both workflows.

## Rules

See [masterskill](skills/masterskill/SKILL.md) for the development workflow and [masterskill-migration](skills/masterskill-migration/SKILL.md) for structural migrations. The [blueprint](data/MASTERSKILL_BLUEPRINT.md) holds the approved rules and review process.
