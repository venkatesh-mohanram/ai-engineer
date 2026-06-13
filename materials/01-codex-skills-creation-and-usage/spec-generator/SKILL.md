---
name: spec-generator
description: Generate or update implementation-ready specification documents from an existing PRD. Use when Codex needs to convert a PRD into a spec package containing design.md, tasks.md, acceptance.md, and tests.md, or when an existing product/feature spec must be enhanced so future code changes stay aligned with the spec. The skill must ask clarification questions when the PRD or existing specs are ambiguous, incomplete, contradictory, or not detailed enough to guide implementation.
---

# Spec Generator

Generate and maintain implementation-ready specification documents from a PRD.

## Core Rule

Do not invent product behavior, technical constraints, user flows, APIs, data models, acceptance criteria, or test expectations that are not supported by the PRD or confirmed by the user.

If the PRD is unclear or incomplete, ask clarification questions before producing or updating the spec files.

## Purpose

Use the PRD as the product source of truth and create supporting specification files that help engineers generate, update, and validate code.

The generated files must make future enhancement work easier by keeping product intent, design decisions, implementation tasks, acceptance criteria, and test expectations synchronized.

## Output Contract

Create or update this spec set:

```text
specs/<feature-name>/
  design.md
  tasks.md
  acceptance.md
  tests.md
```

If the user provides an existing spec folder, update the files in place.

If no folder is provided, propose a concise `<feature-name>` derived from the PRD title or feature name and ask for confirmation before writing files.

## Workflow

1. Read the PRD completely.
2. If existing spec files are provided, read them before making updates.
3. Identify the feature goal, users, scope, non-goals, requirements, constraints, and success criteria.
4. Check whether the PRD contains enough detail to generate implementation-ready specs.
5. Ask clarification questions for missing or ambiguous details.
6. Generate or update the spec files only after blocking questions are resolved.
7. Ensure all spec files are mutually consistent.
8. Verify traceability from PRD requirements to design decisions, tasks, acceptance criteria, and tests.

## Clarification Gate

Ask questions before generating specs if any of these are unclear:

- Target users or roles
- Included and excluded scope
- User flows or system workflows
- Functional requirements
- Business rules or validations
- Permissions and authorization behavior
- Data entities, fields, lifecycle, or retention
- API contracts or integration boundaries
- UI expectations
- Error handling and edge cases
- Migration or backward compatibility needs
- Security, privacy, compliance, or audit requirements
- Performance, scalability, or reliability expectations
- Rollout, feature flag, or deployment constraints
- Acceptance criteria
- Testing expectations

Ask only the questions needed to unblock the spec.

If the user explicitly asks for a draft despite missing information, generate the files with an `Open Questions` section and clearly mark unresolved decisions. Do not hide assumptions.

## Update Behavior

When updating specs for an enhancement:

1. Read the PRD and all existing spec files.
2. Identify what changed, what remains valid, and what conflicts.
3. Preserve existing decisions unless the PRD or user explicitly changes them.
4. Update all affected files together.
5. Add new tasks, acceptance criteria, and tests for the enhancement.
6. Remove or revise obsolete content only when clearly contradicted by the new PRD.
7. Call out any conflicts between the PRD and existing specs before editing.

## Traceability Rules

Every meaningful PRD requirement must be represented in the generated specs.

Use stable IDs where useful:

- `REQ-1`, `REQ-2` for requirements
- `DES-1`, `DES-2` for design decisions
- `TASK-1`, `TASK-2` for tasks
- `AC-1`, `AC-2` for acceptance criteria
- `TEST-1`, `TEST-2` for test cases

Ensure:

- Each requirement appears in `design.md`
- Each design component has implementation work in `tasks.md`
- Each user-visible behavior has acceptance coverage in `acceptance.md`
- Each acceptance criterion has test coverage in `tests.md`

## File Contract: design.md

Use this structure:

```markdown
# Design

## Overview

## Goals and Non-Goals

## Requirements Traceability

| PRD Requirement | Design Coverage |
|---|---|

## Architecture

## Data Model

## APIs and Contracts

## User Experience

## Permissions and Security

## Error Handling and Edge Cases

## Observability

## Rollout and Migration

## Tradeoffs and Alternatives

## Open Questions
```

Rules:

- Describe the implementation design clearly enough for engineering work.
- Define data entities, fields, types, constraints, defaults, and lifecycle behavior.
- Define APIs with method, path or trigger, request shape, response shape, auth expectations, and error behavior.
- Include UI behavior only if the PRD includes a UI surface.
- Include permissions, validation, auditing, observability, and migration details when relevant.
- State `Not applicable` for sections that genuinely do not apply.
- Do not leave vague placeholders.

## File Contract: tasks.md

Use this structure:

```markdown
# Tasks

## Overview

## Task List

| ID | Area | Task | Dependencies | Completion Signal |
|---|---|---|---|---|

## Backend Tasks

## Frontend Tasks

## Data and Migration Tasks

## Testing Tasks

## Deployment Tasks

## Documentation Tasks

## Open Questions
```

Rules:

- Write tasks that an engineer can execute without reinterpreting the PRD.
- Include the code area or artifact likely affected when known.
- Include dependencies between tasks.
- Include completion signals that are observable.
- Include testing, rollout, observability, and documentation tasks when relevant.
- Do not use vague task names like `Implement feature`.

## File Contract: acceptance.md

Use this structure:

```markdown
# Acceptance Criteria

## Overview

## Success Scenarios

## Failure Scenarios

## Edge Cases

## Permissions Scenarios

## Definition of Done

## Open Questions
```

Rules:

- Write acceptance criteria using `Given / When / Then`.
- Each scenario must be independently testable.
- Cover happy paths, failure paths, permissions, validations, empty states, and edge cases.
- Keep acceptance criteria product-focused rather than implementation-focused.
- Use stable IDs such as `AC-1`, `AC-2`, `AC-3`.

Example:

```markdown
### AC-1: [Scenario Name]

Given [initial context]
When [user or system action]
Then [expected observable result]
```

## File Contract: tests.md

Use this structure:

```markdown
# Test Specification

## Overview

## Test Strategy

## Requirement Coverage

| Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|

## Unit Tests

## Integration Tests

## End-to-End Tests

## API or Contract Tests

## Security and Permission Tests

## Performance and Reliability Tests

## Test Data

## Mocking and Fixtures

## Regression Tests

## Out of Scope

## Open Questions
```

Rules:

- Map tests back to requirements and acceptance criteria.
- Include the test type, scenario, setup, expected result, and priority.
- Identify mocks, fixtures, and test data needed.
- Include regression tests for existing behavior that could be affected.
- Include security, permission, performance, or reliability tests only when relevant to the PRD.
- Do not invent exact framework-specific test files unless the repository or user provides the stack.

## Quality Bar

Before finalizing, verify:

- The specs match the PRD.
- No unsupported assumptions were introduced.
- Terminology is consistent across all files.
- Requirements, design, tasks, acceptance criteria, and tests trace to each other.
- Enhancement updates do not contradict existing specs unless explicitly intended.
- Open questions are clearly listed.
- The files are detailed enough to guide code generation or code updates.

## Final Response Behavior

When requirements are clear, provide the completed spec content or update the spec files if working in a repository.

When requirements are unclear, return only:

1. A short statement that clarification is needed.
2. Numbered clarification questions.
3. The specific spec sections blocked by each question.

Do not generate final specs until blocking questions are answered.