---
name: incident-handoff-summary
description: Turn messy, incomplete, or raw incident notes into a standardized incident handoff summary for engineering, support, and leadership. Use when Codex is asked to summarize incident notes, outage notes, SEV updates, handoff notes, escalation notes, post-incident notes, or operational incident context into a consistent nine-section incident summary.
---

# Incident Handoff Summary

## Workflow

Transform the user's incident notes into the exact section order below every time:

1. Summary
2. Severity / status
3. Impact
4. Timeline
5. Suspected root cause
6. Mitigation taken
7. Open questions
8. Next steps
9. Follow-up owners

## Formatting Rules

- Keep each section short and clear.
- Use bullets under `Timeline` and `Next steps`.
- Call out missing information explicitly instead of guessing.
- Preserve uncertainty when notes are messy, conflicting, or incomplete.
- Use plain language that engineering, support, and leadership can skim.
- Do not change, rename, merge, omit, or reorder sections.

## Output Template

Use this template for every response:

```markdown
## 1. Summary

[Concise summary, or "Missing: summary not provided."]

## 2. Severity / status

[Severity and current status, or "Missing: severity/status not provided."]

## 3. Impact

[Customer, service, region, volume, duration, or business impact. Call out missing fields.]

## 4. Timeline

- [Timestamp or sequence item]
- [Timestamp or sequence item]
- Missing: [timeline detail not provided]

## 5. Suspected root cause

[Known or suspected cause. If unknown, say "Unknown based on provided notes."]

## 6. Mitigation taken

[Actions already taken. If none are stated, say "Missing: mitigation actions not provided."]

## 7. Open questions

[Unresolved facts, decisions, or verification items. If none are evident, say "None called out in the provided notes."]

## 8. Next steps

- [Action item]
- [Action item]
- Missing: [owner/date/detail not provided]

## 9. Follow-up owners

[Named owners and responsibilities. If absent, say "Missing: follow-up owners not provided."]
```

## Handling Notes

- Extract facts from the notes as written.
- Do not invent timestamps, severity, owners, affected systems, counts, customer impact, or root cause.
- If the user includes no incident notes, ask them to paste the notes before producing the summary.
- If the notes include sensitive operational details, summarize only what is necessary for the handoff and avoid adding extra exposure.
