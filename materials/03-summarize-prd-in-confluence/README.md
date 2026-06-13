# Summarize PRD in Confluence

## Estimated time impact

These are directional estimates for one engineer reading a PRD, extracting the main points, and preparing a concise summary.

| Measure | Approximate time |
| --- | ---: |
| Manual engineering time | 25-40 minutes |
| AI-assisted engineer time | 3-7 minutes |
| Estimated time saved | 20-35 minutes |

## Goal

Show that Codex can use the configured Atlassian Rovo plugin to reach Confluence, read a PRD page, and summarize the content into a useful product/engineering brief.

Confluence source:

```text
https://venkateshm86.atlassian.net/wiki/spaces/MFS/pages/524289/PRD+Feedback+Hub
```

## What this proves

- The Atlassian Rovo plugin is configured and reachable.
- Codex can access Confluence content through the connected Atlassian account.
- Codex can read a PRD from a URL, extract the important requirements, and summarize it for engineering consumption.
- The same pattern can be reused for RFCs, launch plans, design docs, incident reviews, and backlog planning docs.

## Copy-ready prompt

```text
Can you summarize what this PRD says?
https://venkateshm86.atlassian.net/wiki/spaces/MFS/pages/524289/PRD+Feedback+Hub
```

## Expected response

```markdown
The PRD describes **Feedback Hub**, a lightweight browser-based product feedback prototype.

Its purpose is to centralize feature requests that would otherwise be scattered across email, chat, support calls, and spreadsheets. Users can submit ideas, vote on existing ideas, search/filter/sort requests, and track each item through a simple lifecycle: **Under review**, **Planned**, **In progress**, and **Shipped**.

The first version is intentionally small: a **static local prototype using `localStorage`**, with no backend, accounts, roles, permissions, integrations, comments, attachments, or moderation workflows. It is meant to validate the core workflow before investing in production infrastructure.

Key capabilities include:

- Submit feedback with title, details, category, and initial status.
- Show feedback cards with description, category, date, votes, and status.
- Upvote ideas, with vote totals updating immediately and persisting locally.
- Search across title, details, category, and status.
- Filter by lifecycle status.
- Sort by most votes, newest, or status.
- Update an idea's status directly from the card.
- Show dashboard metrics: total ideas, total votes, in-progress ideas, shipped ideas, and counts by status.
- Reset to sample data.
- Work cleanly on desktop and mobile.

The main users are **feedback submitters**, **product managers**, and **customer-facing teams**. The highest-priority workflows are submitting ideas, voting instead of creating duplicates, searching, filtering by status, sorting by votes, moving items through statuses, and seeing pipeline summaries.

The PRD also calls out important limitations and risks: `localStorage` is not shared across users/devices, voting can be abused because there is no identity layer, everyone can change statuses in the prototype, categories are static, and future scale may require duplicate detection, notifications, permissions, analytics, and integrations such as Jira or Slack.

In short: this PRD defines a polished, responsive **feedback intake and prioritization prototype** focused on validating the core feedback loop before building a real multi-user production system.
```

## Follow-up prompts

Extract acceptance criteria:

```text
Based on the same PRD, extract the acceptance criteria as a checklist grouped by user workflow.
```

Identify MVP scope:

```text
Based on the same PRD, separate MVP scope from explicit non-goals and future work.
```

Draft implementation tasks:

```text
Based on the same PRD, draft an engineering task breakdown. Do not create Jira tickets; just show the proposed backlog first.
```

Find risks:

```text
Based on the same PRD, summarize product, technical, and operational risks, then suggest mitigations.
```

## Takeaways

- A plain Confluence URL can become enough context for a focused product summary.
- Engineers can quickly turn long-form product docs into implementation-oriented summaries.
- Follow-up prompts can move from summary to acceptance criteria, scoping, risks, and backlog drafting.
- For write actions such as creating Jira tickets, ask for a draft first and confirm before creating anything.
