# Codex Plugin Configuration: Atlassian Rovo

## Estimated time impact

These are directional estimates for one engineer configuring Atlassian access and validating Jira/Confluence prompts.

| Measure | Approximate time |
| --- | ---: |
| Manual engineering time | 30-45 minutes |
| AI-assisted engineer time | 10-15 minutes |
| Estimated time saved | 20-30 minutes |

## Goal

Show how Codex can connect to Atlassian through the Atlassian Rovo plugin, then use Jira and Confluence as day-to-day engineering context.

Target Atlassian site:

```text
Jira:        https://venkateshm86.atlassian.net/jira/
Confluence: https://venkateshm86.atlassian.net/wiki
Cloud site: venkateshm86.atlassian.net
```

## What the plugin gives you

Atlassian Rovo is a Codex plugin for Jira and Confluence workflows. The local plugin metadata identifies it as:

```text
Plugin name: atlassian-rovo
Display name: Atlassian Rovo
Description: Manage Jira and Confluence fast
Capabilities: Interactive, Write
```

Useful bundled skills:

- `search-company-knowledge` - search Confluence, Jira, and internal docs.
- `triage-issue` - search for duplicate Jira issues and help file a bug.
- `capture-tasks-from-meeting-notes` - turn notes into Jira tasks.
- `generate-status-report` - summarize Jira status.
- `spec-to-backlog` - turn specs into epics and implementation tickets.

## Setup path in Codex App

Installation flow:

1. Open Codex App settings.
2. Go to Plugins.
3. Search for `Atlassian Rovo`.
4. Select `Add to Codex` or the install button.
5. Connect the Atlassian account when prompted.
6. During Atlassian authorization, allow access to the site `venkateshm86.atlassian.net`.
7. Start a new Codex thread after install.
8. Type `@` and confirm `Atlassian Rovo` appears.

Important setup details:

- The Jira and Confluence URLs are not raw `config.toml` values for this plugin path.
- The plugin owns the connector setup; the Atlassian authorization flow decides which cloud site Codex can access.
- The plugin has write capability, so start with read-only prompts for first-time verification.

## Setup path in Codex CLI

Use this path for terminal-based setup:

```text
codex
/plugins
```

Then:

1. Search for `Atlassian Rovo`.
2. Open the plugin details.
3. Install the plugin.
4. Complete the Atlassian connection when prompted.
5. Start a new Codex session or thread.

To inspect MCP servers after configuration:

```text
/mcp
```

## Read-only verification prompts

Use read-only prompts first so the session cannot accidentally create or update Jira content.

Copy-ready prompt for Confluence:

```text
@Atlassian Rovo Search Confluence at https://venkateshm86.atlassian.net/wiki for pages about engineering onboarding. Return the top 5 pages with title, short summary, and link. Do not create, update, or comment on anything.
```

Copy-ready prompt for Jira:

```text
@Atlassian Rovo Search Jira at https://venkateshm86.atlassian.net/jira for open issues assigned to me that were updated in the last 14 days. Return key, summary, status, priority, and link. Do not create, update, or comment on anything.
```

Copy-ready prompt for cross-system search:

```text
@Atlassian Rovo Search Jira and Confluence in venkateshm86.atlassian.net for references to checkout timeout or payment auth latency. Summarize the most relevant results with citations and links. Do not create, update, or comment on anything.
```

## Safe write pattern

Only use this if you intentionally want to show write capability.

Copy-ready prompt:

```text
@Atlassian Rovo Draft a Jira bug for the following issue, but do not create it yet. Show me the exact project, issue type, summary, description, priority, and labels you would use, then ask for confirmation before creating anything.

Issue:
Checkout completion intermittently fails when the payment auth dependency is slow. Users see a timeout on the payment confirmation page. The issue was observed mostly in EU-West during peak traffic.
```

Follow-up confirmation, only after reviewing the preview:

```text
Create the Jira issue exactly as previewed.
```

Write-safety details:

- Keep project key and assignee choices explicit when creating real tickets.
- For presentations or shared environments, prefer draft-only prompts unless you have a safe sandbox Jira project.
- If Codex asks for confirmation before a write, pause and show that approval boundary.

## Useful prompts by use case

Search company knowledge:

```text
@Atlassian Rovo Find everything we know in Confluence and Jira about payment auth latency. Summarize the answer and include source links.
```

Triage an issue:

```text
@Atlassian Rovo Triage this error against Jira and tell me whether it looks like a duplicate. Do not create or update any issues.

Error: Payment confirmation endpoint returns intermittent 502 responses when downstream auth latency exceeds 3 seconds.
```

Meeting notes to tasks:

```text
@Atlassian Rovo Extract action items from these notes and draft Jira tasks. Do not create them until I confirm.

Notes:
- Priya to verify timeout defaults before the next release.
- Arun will add an alert for auth dependency p95 latency.
- Maya should draft the customer update for support review.
```

Status report:

```text
@Atlassian Rovo Generate a status report for open Jira issues related to checkout reliability. Include blockers, recent movement, and next actions. Do not update any issues.
```

Spec to backlog:

```text
@Atlassian Rovo Turn this feature idea into a draft Jira backlog. Do not create tickets until I approve the proposed epic and task breakdown.

Feature: Add proactive alerts when payment auth dependency latency exceeds the checkout timeout budget.
```

## Troubleshooting talking points

Plugin does not appear:

```text
Restart Codex, then check Plugins again.
```

Atlassian site is missing during auth:

```text
Confirm the logged-in Atlassian account has access to venkateshm86.atlassian.net.
```

Jira searches return nothing:

```text
Try a broader query, remove project filters, or verify the account can see the target Jira project in the browser.
```

Confluence searches return nothing:

```text
Verify access to https://venkateshm86.atlassian.net/wiki and search for a known page title first.
```

Write action is risky:

```text
Add "do not create, update, or comment on anything" to the prompt, or ask Codex to show a draft first.
```

## Takeaways

Engineering value:

- Engineers can ask questions across Jira and Confluence without manually switching tools.
- Incident, backlog, and planning workflows become faster because context retrieval and drafting happen in one place.
- Read-only prompts are useful for safe discovery.
- Write prompts should be previewed and confirmed, especially in shared or production environments.
