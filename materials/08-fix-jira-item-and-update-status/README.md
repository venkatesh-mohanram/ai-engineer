# Fix Jira Item and Update Status

## Estimated time impact

These are directional estimates for one engineer implementing, verifying, and updating a small Jira-backed frontend fix.

| Measure | Approximate time |
| --- | ---: |
| Manual engineering time | 75-150 minutes |
| AI-assisted engineer time | 25-50 minutes |
| Estimated time saved | 50-100 minutes |

## Goal

Show how Codex can use a Jira item as the implementation source of truth, fix the app, verify behavior, and update Jira with the result.

## Recommended use case

Use the Jira issue from session `07` to fix the Feedback Hub vote-inflation bug.

The before/after behavior remains visually obvious:

- Before: repeated clicks on `Vote` keep increasing the count.
- After: signed-out users are prompted to sign in, signed-in users can vote once, and the button changes to `Voted`.

## Reference artifacts

Use [venkatesh-mohanram/feedback-hub](https://github.com/venkatesh-mohanram/feedback-hub) as the reference repository for this session.

The source code is available here:

[https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src)

## Run the app locally

From a local clone of the Feedback Hub repository:

```bash
cd <feedback-hub-repo>/src
python3 -m http.server 5173
```

Then open:

```text
http://127.0.0.1:5173/
```

Keep the terminal running while showing the before and after states. If port `5173` is already in use, use another port, such as `5174`, and update the browser URL accordingly.

## Before-state demo

Show the bug before applying the fix:

1. Start the local server with `python3 -m http.server 5173`.
2. Open `http://127.0.0.1:5173/`.
3. Pick any idea card.
4. Click `Vote` multiple times.
5. Show that the vote count increases every time.

## Copy-ready implementation prompt

Replace `<ISSUE_KEY>` with the Jira issue created in session `07`.

```text
@Atlassian Rovo Use Jira issue <ISSUE_KEY> as the source of truth for this implementation.

Task:
Fix the Feedback Hub vote-inflation bug in the local codebase.

Workflow:
1. Read Jira issue <ISSUE_KEY> and summarize the required behavior.
2. Inspect the Feedback Hub source code.
3. Before editing files, summarize the implementation plan and identify which files you will change.
4. Implement the fix.
5. Preserve the existing layout, search, filter, sort, status update, sign-in, and sample data behavior.
6. Explain how to manually verify the before/after behavior.

Expected behavior:
- If the user is not signed in, clicking Vote opens the existing sign-in modal and does not increment the vote count.
- Once signed in, a user can vote only once per idea.
- Track votes in localStorage using a vote ledger keyed by signed-in user email and idea id.
- After the user votes on an idea, that idea's Vote button becomes disabled, visually looks completed, and shows "Voted".
- The voted state persists after page refresh and after signing out and signing back in with the same email.
- Restoring sample ideas also clears the vote ledger so the demo can be reset.

Do not update Jira status or add Jira comments until you show me the code changes, verification result, and the exact Jira update you plan to make.
```

## After-state demo

Show the fixed behavior after applying the prompt:

1. Refresh `http://127.0.0.1:5173/` while signed out.
2. Click `Vote` on an idea.
3. Confirm the sign-in dialog opens and the vote count does not change.
4. Sign in with the prototype email flow.
5. Click `Vote` once.
6. Confirm the vote count increases once and the button changes to `Voted`.
7. Click the same button again.
8. Confirm the count does not increase.
9. Refresh the page.
10. Confirm the same idea still shows as already voted for that signed-in email.
11. Restore sample ideas.
12. Confirm the demo resets cleanly.

## Copy-ready Jira update prompt

Use this after the code change has been reviewed and verified. Replace `<ISSUE_KEY>` and `<TARGET_STATUS>` with the correct Jira values for your workflow.

```text
@Atlassian Rovo Update Jira issue <ISSUE_KEY> with the implementation result.

Add this comment:
Implemented the Feedback Hub vote-inflation fix.

Verification performed:
- Signed-out users cannot vote and are prompted to sign in.
- Signed-in users can vote once per idea.
- Repeat clicks do not change the vote count.
- The voted state persists after refresh.
- Signing out and signing back in with the same email preserves the voted state.
- Restoring sample ideas clears the vote ledger.
- Existing submit, search, filter, sort, status update, sign-in, and sample data behavior still works.

Then move the issue to <TARGET_STATUS>.

Before making the Jira update, show me the exact comment and status transition you plan to apply and ask for confirmation.
```

## Confirmation prompt

Use this only after reviewing the Jira update preview:

```text
Apply the Jira comment and status transition exactly as previewed.
```

## Acceptance checks

- Jira issue details were used as source context.
- The code fix satisfies the issue acceptance criteria.
- The app works before and after refresh.
- Existing app workflows still work.
- Jira is updated only after the implementation and verification are complete.

## Takeaways

- A Jira item can drive implementation context instead of relying on an ad hoc prompt.
- Codex can connect issue context, source edits, verification, and work tracking.
- Previewing Jira comments and status transitions keeps write actions controlled.

