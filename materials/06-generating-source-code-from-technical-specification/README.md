# Generating Source Code from Technical Specification

## Estimated time impact

These are directional estimates for one engineer implementing a small static prototype from an existing technical specification.

| Measure | Approximate time |
| --- | ---: |
| Manual engineering time | 4-8 hours |
| AI-assisted engineer time | 60-120 minutes |
| Estimated time saved | 3-6 hours |

## Goal

Show how Codex can use implementation-ready technical specifications as the working contract for generating source code, instead of relying only on an informal feature description.

## Reference artifacts

Use [venkatesh-mohanram/feedback-hub](https://github.com/venkatesh-mohanram/feedback-hub) as the reference repository for this session.

The specification package and source implementation are available here:

- Spec: [https://github.com/venkatesh-mohanram/feedback-hub/tree/main/spec/feedback-hub](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/spec/feedback-hub)
- Code: [https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src)

The example source includes:

```text
src/index.html
src/styles.css
src/app.js
```

## Copy-ready prompt

```text
Generate the source code for Feedback Hub using the technical specification in:
https://github.com/venkatesh-mohanram/feedback-hub/tree/main/spec/feedback-hub

Implement it as a static browser-based prototype under src/ with:
- index.html
- styles.css
- app.js

Use the spec files as the source of truth. Implement the feedback submission flow, local browser persistence, feedback cards, voting, search, empty states, seed/sample data behavior, and responsive desktop/mobile layout.

If you see behavior in the example source or PRD that is not represented in the technical spec, call it out as an optional extension before adding it.

Before editing files, summarize the implementation plan and call out any conflicts or missing details in the spec.
```

## Expected outcome

Codex should generate or update a working static prototype with:

- A usable first screen for submitting and browsing feedback.
- Client-side data model and persistence.
- Search, vote, empty-state, and local persistence behavior.
- Responsive HTML/CSS/JavaScript implementation.
- Source code aligned to `design.md`, `tasks.md`, `acceptance.md`, and `tests.md`.

## Example output

The reference repo contains an implemented static source set here:

[https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src)

Use it as an example implementation after the live code-generation flow, not as the only valid output.

## Takeaways

- A technical spec gives the agent a stronger implementation contract than a short prompt.
- The generated code can be reviewed against acceptance criteria and test expectations.
- The workflow demonstrates an end-to-end chain: requirement -> PRD -> technical spec -> source code.
