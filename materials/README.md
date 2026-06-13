# AI Engineer Presentation Materials

This folder collates live-demo material for AI use cases that help engineers in day-to-day work.

## Sessions

1. [Codex Skills creation and usage](./01-codex-skills-creation-and-usage/README.md)
   - Shows the anatomy of a Codex skill.
   - Includes copied `incident-handoff-summary`, `prd-generator`, and `spec-generator` skills.
   - Includes copy-ready install commands, demo prompts, and expected outputs.

2. [Codex plugin configuration](./02-codex-plugin-configuration/README.md)
   - Shows how to install and connect the Atlassian Rovo plugin for Jira and Confluence.
   - Includes read-only demo prompts and write-safe prompting patterns.

3. [Summarize PRD in Confluence](./03-summarize-prd-in-confluence/README.md)
   - Shows Codex reading a Confluence PRD through the configured Atlassian Rovo plugin.
   - Includes the source page URL, copy-ready prompt, expected summary, and follow-up prompts.

4. [Creating a PRD from a requirement](./04-creating-a-prd-from-a-requirement/README.md)
   - Shows `prd-generator` converting a rough requirement into a structured PRD.
   - References the Feedback Hub PRD example.

5. [Creating technical specification from PRD](./05-creating-technical-specification-from-prd/README.md)
   - Shows `spec-generator` converting a PRD into design, task, acceptance, and test specs.
   - References the Feedback Hub spec package example.

6. [Generating source code from technical specification](./06-generating-source-code-from-technical-specification/README.md)
   - Shows Codex using technical specs as the contract for implementation.
   - References the Feedback Hub source example.

7. [Creating a Jira for an enhancement](./07-creating-a-jira-for-an-enhancement/README.md)
   - Shows Codex creating a Jira item for a visible Feedback Hub vote-inflation bug.
   - Includes a copy-ready Jira creation prompt, preview guidance, and acceptance criteria.

8. [Fix Jira item and update status](./08-fix-jira-item-and-update-status/README.md)
   - Shows Codex using the Jira item as implementation context, fixing the app, and updating Jira status.
   - Includes before/after demo steps, implementation prompt, Jira update prompt, and acceptance checks.

9. [Creating Draw.io and SVG diagrams](./09-creating-drawio-and-svg-diagrams/README.md)
   - Shows Codex creating the same Feedback Hub workflow diagram as `.drawio` and `.svg`.
   - Includes a fast copy-ready prompt and preview instructions.
