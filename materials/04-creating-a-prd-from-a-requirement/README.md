# Creating a PRD from a Requirement

## Estimated time impact

These are directional estimates for one engineer turning a rough product idea into a structured PRD.

| Measure | Approximate time |
| --- | ---: |
| Manual engineering time | 60-120 minutes |
| AI-assisted engineer time | 15-30 minutes |
| Estimated time saved | 45-90 minutes |

## Goal

Show how the `prd-generator` skill can turn an informal feature request into a formal Product Requirements Document while asking clarification questions instead of inventing missing product decisions.

## Reference artifact

Use [venkatesh-mohanram/feedback-hub](https://github.com/venkatesh-mohanram/feedback-hub) as the reference repository for this session.

The example PRD is available here:

[https://github.com/venkatesh-mohanram/feedback-hub/tree/main/prd](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/prd)

## Copy-ready prompt

```text
$prd-generator Create a PRD for a lightweight Feedback Hub.

Requirement:
Product teams receive feature requests across email, chat, support calls, and spreadsheets. This makes it hard to understand demand, reduce duplicate requests, and communicate what is under review, planned, in progress, or shipped.

The first version should be a browser-based prototype where users can submit product ideas, vote on existing ideas, search and filter requests, sort by priority signals, and track each item through a simple lifecycle.

Keep the first version intentionally small. Use local browser persistence for the prototype and avoid backend services, accounts, permissions, integrations, comments, attachments, and moderation workflows.

If any product behavior, scope, data, UX, success metric, or acceptance criteria is unclear, ask clarification questions before writing the final PRD.
```

## Expected outcome

The skill should produce, or ask questions before producing, a structured PRD with:

- Overview and problem statement.
- Goals and non-goals.
- Target users and use cases.
- Functional and non-functional requirements.
- UX expectations and edge cases.
- Data and integration requirements.
- Acceptance criteria.
- Success metrics.
- Risks, dependencies, and open questions.

## Example output

The reference repo contains a completed PRD here:

[https://github.com/venkatesh-mohanram/feedback-hub/tree/main/prd](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/prd)

Use it as a comparison point after the live prompt response.

## Takeaways

- A rough requirement can be converted into a PRD structure quickly.
- The value is not just speed; the skill also forces missing requirements into explicit questions.
- A good PRD becomes the stable source of truth for the next technical-specification session.
