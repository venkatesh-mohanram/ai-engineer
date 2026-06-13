# Creating a Jira for an Enhancement

## Estimated time impact

These are directional estimates for one engineer turning an observed product issue into a well-scoped Jira item.

| Measure | Approximate time |
| --- | ---: |
| Manual engineering time | 20-35 minutes |
| AI-assisted engineer time | 5-10 minutes |
| Estimated time saved | 15-25 minutes |

## Goal

Show how Codex can use the configured Atlassian Rovo plugin to turn an observed app behavior into a clear Jira item with context, desired behavior, acceptance criteria, and verification notes.

## Recommended use case

Create a Jira item for the Feedback Hub vote-inflation bug.

Current behavior:

- A user can click `Vote` repeatedly on the same idea.
- Each click increments the vote count.
- Voting does not require sign-in, even though submitting feedback already requires sign-in.
- This allows one person to artificially inflate demand.

Desired behavior:

- Voting should require sign-in.
- Each signed-in user should be able to vote only once per idea.
- The voted state should persist after refresh.
- The UI should clearly show when the user has already voted.
- Restoring sample data should reset the local vote ledger.

## Reference artifacts

Use [venkatesh-mohanram/feedback-hub](https://github.com/venkatesh-mohanram/feedback-hub) as the reference repository for this session.

The source code is available here:

[https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src)

## Before-state demo

Show the bug before creating the Jira item:

1. Open Feedback Hub.
2. Pick any idea card.
3. Click `Vote` multiple times.
4. Show that the vote count increases every time.
5. Explain that this makes voting unreliable as a product prioritization signal.

## Copy-ready prompt

Replace `<PROJECT_KEY>` with the Jira project you want to use.

```text
@Atlassian Rovo Create a Jira issue in project <PROJECT_KEY> for the Feedback Hub vote-inflation bug.

Issue type: Bug
Summary: Prevent repeated votes on the same Feedback Hub idea

Context:
Feedback Hub is a browser-based product feedback prototype. It lets users submit product ideas, vote on ideas, search/filter/sort requests, and track item status.

Current behavior:
- A user can click Vote repeatedly on the same idea.
- Each click increments the vote count.
- Voting does not require sign-in, even though submitting feedback already requires sign-in.
- This allows one person to artificially inflate demand and makes vote counts unreliable.

Expected behavior:
- If the user is not signed in, clicking Vote should open the existing sign-in modal and should not increment the vote count.
- Once signed in, a user can vote only once per idea.
- Votes should be tracked in localStorage using a vote ledger keyed by signed-in user email and idea id.
- After voting, the Vote button should become disabled, visually look completed, and show "Voted".
- The voted state should persist after page refresh and after signing out and signing back in with the same email.
- Restoring sample ideas should also clear the vote ledger so the demo can be reset.

Acceptance criteria:
- Signed-out users cannot vote.
- Signed-in users can vote once per idea.
- A repeat click does not change the vote count.
- The voted state survives refresh.
- Signing out and signing back in with the same email preserves the voted state.
- Restoring sample data clears the vote ledger.
- Existing submit, search, filter, sort, status update, sign-in, and sample data behavior still works.

Implementation notes:
- Likely update src/app.js for the vote ledger, sign-in guard, single-vote check, persistence, and reset behavior.
- Likely update src/styles.css for the disabled/completed vote button state.
- Only update src/index.html if a small accessibility or label change is needed.

Before creating the issue, show me the exact Jira fields you plan to use and ask for confirmation.
```

## Confirmation prompt

Use this only after reviewing the preview and confirming the project/key/details are correct:

```text
Create the Jira issue exactly as previewed.
```

## Expected outcome

The created Jira issue should include:

- Clear title and bug/enhancement context.
- Current and expected behavior.
- Acceptance criteria.
- Implementation notes.
- Enough detail for Codex to use the Jira item as the source of truth in the next session.

## Takeaways

- Codex can turn observed behavior into a structured Jira item.
- The Jira item becomes a durable handoff between product observation and implementation.
- Asking for a preview before creation keeps live demos safer when using write-capable plugins.

