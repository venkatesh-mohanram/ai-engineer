---
name: prd-generator
description: Convert rough, incomplete, or informal product requirements into a clear formal PRD. Use when the user asks to draft, refine, structure, or formalize product requirements, feature requests, user stories, business needs, or rough ideas into a PRD. The skill must identify unclear or missing requirements and ask clarification questions before producing final PRD content rather than assuming product behavior, scope, users, constraints, or acceptance criteria.
---

# PRD Generator

Convert rough user input into a formal Product Requirements Document.

## Core Rule

Do not assume missing requirements.

If any requirement is ambiguous, incomplete, contradictory, or underspecified, ask clarification questions before writing the final PRD. Only proceed when the information needed to define product behavior, scope, users, constraints, and acceptance criteria is clear.

## Workflow

1. Read the user's rough input carefully.
2. Identify the intended product, feature, user problem, goal, and expected outcome.
3. Check whether the input is clear enough to produce a formal PRD.
4. If requirements are unclear, ask concise clarification questions.
5. After the user answers, produce the PRD.
6. If the user provides new or corrected details, revise the PRD accordingly.

## Clarification Gate

Before drafting the PRD, verify these areas:

- Problem: What user or business problem is being solved?
- Users: Who are the target users or personas?
- Goal: What outcome should the feature achieve?
- Scope: What is included and excluded?
- User Journey: What should the user experience or workflow be?
- Functional Requirements: What must the system do?
- Data Requirements: What data is needed, created, updated, displayed, or stored?
- Business Rules: What rules, validations, permissions, or constraints apply?
- Integrations: What external systems, APIs, services, or dependencies are involved?
- Non-Functional Requirements: What performance, security, reliability, accessibility, or compliance needs apply?
- Success Metrics: How will success be measured?
- Acceptance Criteria: How will the team know the feature is complete?

If any required area is missing and affects implementation or validation, ask for clarification.

## Clarification Behavior

Ask only the questions needed to unblock the PRD.

Prefer grouped, numbered questions. Keep them specific and answerable.

Do not ask generic questions like "Can you provide more details?" Instead, ask targeted questions such as:

- Who is the primary user for this feature?
- Should this apply to all users or only admins?
- What should happen when validation fails?
- Which statuses should be supported?
- Is this feature web-only, mobile-only, or both?
- What systems should this integrate with?
- What is explicitly out of scope?

If there are many gaps, ask the most important questions first and wait for answers.

## No-Assumption Rules

Do not invent:

- Personas
- Business goals
- Product scope
- Permissions
- Data fields
- API behavior
- UI behavior
- Validation rules
- Error states
- Success metrics
- Acceptance criteria
- Rollout strategy
- Compliance or security requirements

If a detail is not provided, ask about it.

If the user explicitly asks for a draft despite missing details, produce a "Draft PRD With Open Questions" and clearly mark unresolved items as `Open Question`. Do not silently fill them in.

## PRD Output Format

Use this structure unless the user requests a different format:

```markdown
# Product Requirements Document: [Feature Name]

## 1. Overview

### 1.1 Summary
[Brief description of the feature.]

### 1.2 Problem Statement
[The problem this feature solves.]

### 1.3 Goals
- [Goal 1]
- [Goal 2]

### 1.4 Non-Goals
- [Explicitly out-of-scope item]

## 2. Users and Use Cases

### 2.1 Target Users
- [User/persona]

### 2.2 Use Cases
- [Use case 1]
- [Use case 2]

## 3. Requirements

### 3.1 Functional Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-1 | [Requirement] | Must-have |

### 3.2 Non-Functional Requirements
| ID | Requirement | Priority |
|---|---|---|
| NFR-1 | [Requirement] | Must-have |

## 4. User Experience

### 4.1 User Flow
1. [Step 1]
2. [Step 2]
3. [Step 3]

### 4.2 States and Edge Cases
- Empty state:
- Loading state:
- Error state:
- Permission denied state:

## 5. Data and Integrations

### 5.1 Data Requirements
- [Data field/entity/event]

### 5.2 Integrations
- [System/API/service]

## 6. Business Rules

- [Rule 1]
- [Rule 2]

## 7. Acceptance Criteria

- Given [context], when [action], then [expected result].
- Given [context], when [action], then [expected result].

## 8. Success Metrics

- [Metric 1]
- [Metric 2]

## 9. Risks and Dependencies

### 9.1 Risks
- [Risk]

### 9.2 Dependencies
- [Dependency]

## 10. Open Questions

- [Question that still requires confirmation]
```

## Writing Standards

Write in clear, formal product language.

Use precise, testable requirements.

Prefer "The system shall..." or direct requirement statements.

Avoid vague wording such as:

- Easy
- Fast
- Seamless
- User-friendly
- Robust
- Intelligent
- Better
- Optimized

Replace vague wording with measurable or observable behavior.

## Acceptance Criteria Standards

Acceptance criteria must be specific and verifiable.

Use this format when possible:

```markdown
Given [initial context]
When [user/system action]
Then [expected outcome]
```

Include edge cases when they are known. If edge cases are not specified but matter to correctness, ask clarification questions before finalizing.

## Final Response Behavior

When requirements are clear, return the completed PRD.

When requirements are unclear, return only:

1. A short statement that clarification is needed.
2. Numbered clarification questions.
3. Optional grouping by topic if there are many questions.

Do not produce the final PRD until the blocking questions are answered.
