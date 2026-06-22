# Codex Skills Creation and Usage

## Estimated time impact

These are directional estimates for one engineer creating, installing, and using reusable prompt workflows as Codex skills.

| Measure | Approximate time |
| --- | ---: |
| Manual engineering time | 90-150 minutes |
| AI-assisted engineer time | 25-40 minutes |
| Estimated time saved | 65-110 minutes |

## Goal

Show how Codex skills package repeatable workflows as small local folders, install them into Codex, and use them for common engineering/product tasks. This session demonstrates incident-summary usage and keeps the PRD/spec generator prompts for the follow-on sessions.

## Included skills

This folder includes three copied local skills:

| Skill | Purpose |
| --- | --- |
| `incident-handoff-summary` | Turn messy incident notes into a consistent nine-section handoff summary. |
| `prd-generator` | Convert rough product ideas or incomplete requirements into a formal PRD after asking clarification questions. |
| `spec-generator` | Convert an existing PRD into implementation-ready specs: `design.md`, `tasks.md`, `acceptance.md`, and `tests.md`. |

## Skill anatomy

Open any copied skill folder:

```bash
materials/01-codex-skills-creation-and-usage/incident-handoff-summary/
materials/01-codex-skills-creation-and-usage/prd-generator/
materials/01-codex-skills-creation-and-usage/spec-generator/
```

Each folder contains:

```text
<skill-name>/
+-- SKILL.md
+-- agents/
    +-- openai.yaml
```

The important file is `SKILL.md`. For example, `incident-handoff-summary/SKILL.md` starts with:

```markdown
---
name: incident-handoff-summary
description: Turn messy, incomplete, or raw incident notes into a standardized incident handoff summary for engineering, support, and leadership. Use when Codex is asked to summarize incident notes, outage notes, SEV updates, handoff notes, escalation notes, post-incident notes, or operational incident context into a consistent nine-section incident summary.
---
```

Key points:

- `name` is the explicit invocation handle.
- `description` is what helps Codex decide when to use the skill.
- The body of `SKILL.md` defines the required section order and rules.
- `agents/openai.yaml` improves the UI metadata, but the core behavior lives in `SKILL.md`.

## Create a similar skill

To create a skill from scratch, start with the built-in creator:

```text
$skill-creator
```

Copy-ready creation prompt:

```text
Create a new Codex skill named incident-handoff-summary.

The skill should turn messy incident notes, outage notes, escalation notes, or SEV handoff notes into a standardized nine-section summary for engineering, support, and leadership.

It should always output these sections in order:
1. Summary
2. Severity / status
3. Impact
4. Timeline
5. Suspected root cause
6. Mitigation taken
7. Open questions
8. Next steps
9. Follow-up owners

It should preserve uncertainty, call out missing information explicitly, avoid inventing facts, and keep the result easy to skim.
```

This repo already contains prepared skill folders:

```bash
materials/01-codex-skills-creation-and-usage/incident-handoff-summary/SKILL.md
materials/01-codex-skills-creation-and-usage/prd-generator/SKILL.md
materials/01-codex-skills-creation-and-usage/spec-generator/SKILL.md
```

## Install the skills locally

From the repo root:

```bash
mkdir -p ~/.codex/skills
cp -R materials/01-codex-skills-creation-and-usage/incident-handoff-summary ~/.codex/skills/
cp -R materials/01-codex-skills-creation-and-usage/prd-generator ~/.codex/skills/
cp -R materials/01-codex-skills-creation-and-usage/spec-generator ~/.codex/skills/
```

Then reload Codex:

```text
Restart Codex, or use the app command palette to force reload skills if available.
```

If a skill already exists locally, inspect the folder contents instead of copying it again.

## Verify discovery

Use one of these:

```text
/skills
```

```text
$incident-handoff-summary
$prd-generator
$spec-generator
```

If your Codex build supports slash aliases, the example prompts below can start with `/incident-handoff-summary`. If it expects skill mentions, replace the leading slash with `$incident-handoff-summary`.

## Without the skill: prompt required

Without the skill, the engineer has to include the structure, section order, and behavioral rules in every prompt.

Copy-ready prompt:

```text
Turn the incident notes below into a standardized incident handoff summary.

Use exactly these sections, in this order:

1. Summary
2. Severity / status
3. Impact
4. Timeline
5. Suspected root cause
6. Mitigation taken
7. Open questions
8. Next steps
9. Follow-up owners

Rules:
- Keep each section short and clear.
- Use bullets under Timeline and Next steps.
- Do not invent missing facts.
- Call out missing information explicitly.
- Preserve uncertainty where the notes are incomplete.
- Use plain language for engineering, support, and leadership.

Incident notes:
[paste notes here]
```

## Demo example 1: checkout incident

Copy-ready prompt:

```text
/incident-handoff-summary 10:03 UTC - Support started receiving multiple reports that users in EU-West could not complete checkout.
10:06 UTC - Monitoring showed checkout failure rate rising from 0.8% to 12% and climbing. Latency also increased on the payment confirmation endpoint.
10:09 UTC - On-call checked the application logs and saw repeated 502 responses from the payments service. The issue seemed isolated to the EU-West cluster at first, but a few retries were also failing in US-East.
10:12 UTC - Recent deploy 1842 was identified as the most likely change. No database alerts, infra alerts, or network alarms were active.
10:15 UTC - Incident declared. Customer support was notified to stop suggesting "try again later" and instead direct users to the status page.
10:19 UTC - Payment team confirmed elevated error rates on the downstream auth dependency. They suspected the new request timeout setting was too aggressive under peak load.
10:27 UTC - Rollback of deploy 1842 began.
10:34 UTC - Error rate dropped significantly, but some users were still seeing intermittent checkout failures due to retries in the queue.
10:41 UTC - Checkout errors returned to baseline. Team kept monitoring for 20 more minutes before closing the incident.
Notes:
- Impact was limited mainly to checkout completion, not browsing or cart creation.
- Roughly 18% of checkout attempts failed during peak.
- Root cause is not fully confirmed yet, but the timeout change plus downstream auth slowness looks likely.
- Follow-up items: confirm root cause, write a customer update, add an alert on auth dependency latency, and review timeout defaults in the next release.
```

Expected output:

```markdown
## 1. Summary

Users mainly in EU-West experienced elevated checkout completion failures tied to payment confirmation errors. Deploy 1842 was rolled back, after which checkout errors returned to baseline.

## 2. Severity / status

Incident declared at 10:15 UTC. Status: closed after checkout errors returned to baseline and the team monitored for 20 additional minutes. Missing: severity level not provided.

## 3. Impact

Checkout completion was affected, while browsing and cart creation were not. Impact was mainly EU-West, with some retry failures also seen in US-East. Peak failure rate was roughly 18% of checkout attempts. Missing: exact customer count and business/revenue impact not provided.

## 4. Timeline

- 10:03 UTC - Support received multiple EU-West checkout failure reports.
- 10:06 UTC - Checkout failure rate rose from 0.8% to 12% and continued climbing; payment confirmation latency increased.
- 10:09 UTC - On-call found repeated 502 responses from the payments service; issue appeared mostly EU-West with some US-East retry failures.
- 10:12 UTC - Deploy 1842 identified as the most likely recent change; no database, infrastructure, or network alerts were active.
- 10:15 UTC - Incident declared; Support redirected users to the status page.
- 10:19 UTC - Payment team confirmed elevated errors on downstream auth dependency and suspected timeout settings were too aggressive under peak load.
- 10:27 UTC - Rollback of deploy 1842 began.
- 10:34 UTC - Error rate dropped significantly, but queued retries still caused intermittent failures.
- 10:41 UTC - Checkout errors returned to baseline; team continued monitoring for 20 minutes before closing.
- Missing: exact incident closure timestamp not provided.

## 5. Suspected root cause

Root cause is not fully confirmed. The likely cause is the timeout change in deploy 1842 interacting poorly with downstream auth dependency slowness under peak load.

## 6. Mitigation taken

Deploy 1842 was rolled back. Customer support messaging was updated to direct users to the status page instead of advising users to retry later.

## 7. Open questions

Root cause still needs confirmation. Exact scope across US-East retries, customer count, and business impact were not provided.

## 8. Next steps

- Confirm the root cause.
- Write a customer update.
- Add an alert on auth dependency latency.
- Review timeout defaults in the next release.
- Missing: owners and due dates for follow-up items not provided.

## 9. Follow-up owners

Payment team is associated with investigating downstream auth errors and timeout behavior. Missing: named follow-up owners for root cause confirmation, customer update, alerting, and timeout default review.
```

## Demo example 2: search latency incident

Copy-ready prompt:

```text
/incident-handoff-summary 13:42 PST - Search latency complaints started coming in through Slack and the customer support queue. Users reported that customer lookup and order history pages were taking 10 to 20 seconds to load.
13:45 PST - Grafana showed p95 latency for search increasing from 420 ms to 6.8 s shortly after the morning index refresh completed. Error rate stayed low, but requests were timing out more often than usual.
13:49 PST - On-call reproduced the issue using the customer lookup endpoint and saw the slowdown primarily on queries with multiple filters. Simple lookups were less affected.
13:52 PST - First suspicion was the new index configuration pushed at 09:30 PST. There was also a node restart in the same window, so the exact trigger was unclear.
13:57 PST - One search node was restarted manually as a test. Latency improved briefly, then degraded again within a few minutes.
14:04 PST - The team compared the new config against the previous version and found a change to shard allocation and refresh interval settings.
14:11 PST - Traffic from the mobile app represented the majority of affected requests, but web traffic was also impacted. No data loss or incorrect results were reported.
14:18 PST - Partial mitigation applied by reverting the config on two nodes. Latency began improving but was still above baseline.
14:26 PST - A broader rollback was started across the remaining nodes.
14:38 PST - Search latency returned close to normal. Team kept the incident open to verify stability and to identify which exact config field caused the regression.

Notes:
- Impact was performance degradation, not a hard outage.
- Customer support estimated about 35 to 40 tickets affected, mostly from active users on the mobile app.
- Open questions: which config change caused the regression, why only multi-filter queries were heavily impacted, and whether the index refresh process needs additional safeguards.
- Follow-up owners: search platform owner, release manager, and support lead.
```

Expected output:

```markdown
## 1. Summary

Search latency degraded after the morning index refresh, causing customer lookup and order history pages to load slowly. Latency returned close to normal after rolling back the new search configuration across nodes, but the incident remained open for stability verification and root cause isolation.

## 2. Severity / status

Status: open for verification as of 14:38 PST. Missing: severity level not provided.

## 3. Impact

Performance degradation, not a hard outage. Users saw 10 to 20 second loads on customer lookup and order history pages, especially for multi-filter queries. Mobile app traffic represented most affected requests, though web traffic was also impacted. Support estimated about 35 to 40 affected tickets. No data loss or incorrect results were reported.

## 4. Timeline

- 13:42 PST - Search latency complaints began through Slack and customer support.
- 13:45 PST - Grafana showed p95 search latency rising from 420 ms to 6.8 s after the morning index refresh; error rate stayed low, but timeouts increased.
- 13:49 PST - On-call reproduced the issue on customer lookup, mostly with multi-filter queries.
- 13:52 PST - New index config from 09:30 PST was suspected; a node restart in the same window made the trigger unclear.
- 13:57 PST - One search node was manually restarted; latency improved briefly, then degraded again.
- 14:04 PST - Team found shard allocation and refresh interval changes compared with the previous config.
- 14:11 PST - Mobile app traffic was the majority of affected requests; web also impacted.
- 14:18 PST - Config reverted on two nodes; latency improved but remained above baseline.
- 14:26 PST - Broader rollback began across remaining nodes.
- 14:38 PST - Search latency returned close to normal; incident remained open for stability verification.
- Missing: final closure timestamp not provided.

## 5. Suspected root cause

Not fully confirmed. The likely cause is a regression from the new index configuration, specifically around shard allocation and/or refresh interval settings. The exact triggering field is still unknown.

## 6. Mitigation taken

One node was restarted as a test, but the improvement did not hold. The team then partially reverted the config on two nodes and started a broader rollback across the remaining nodes, which brought latency close to normal.

## 7. Open questions

Which config change caused the regression, why multi-filter queries were heavily impacted, whether the index refresh process needs additional safeguards, and whether the same issue could recur on future refreshes.

## 8. Next steps

- Identify the exact config field that caused the latency regression.
- Investigate why multi-filter queries were disproportionately affected.
- Verify stability after rollback.
- Review whether the index refresh process needs additional safeguards.
- Missing: due dates for follow-up items not provided.

## 9. Follow-up owners

Search platform owner, release manager, and support lead. Missing: specific named individuals and exact responsibility breakdown not provided.
```

## Takeaways

Repeatable engineering benefits:

- The skill turns messy operational notes into a predictable handoff.
- The same template works across support, engineering, and leadership audiences.
- The skill preserves uncertainty instead of filling gaps with guesses.
- The prompt becomes shorter over time because the workflow is encoded in the skill.
