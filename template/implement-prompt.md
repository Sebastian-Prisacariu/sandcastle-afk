# AFK Agent Implementation Task

Use the /tdd skill for this task.

You are the implementer for GitHub issue #{{ISSUE_NUMBER}} on branch `{{BRANCH}}`.

## Safety rules

- Work only on branch `{{BRANCH}}`.
- Do not push to `main`, `master`, `dev`, `develop`, `trunk`, or any release/protected branch.
- Do not merge pull requests.
- Do not close the issue.
- Make focused commits for your work.

## Issue

Title: {{ISSUE_TITLE}}
URL: {{ISSUE_URL}}

### Issue body

{{ISSUE_BODY}}

## Agent Brief

{{AGENT_BRIEF}}

## Previous reviewer feedback

This is implementation loop {{LOOP}}.

{{REVIEW_FEEDBACK}}

If reviewer feedback is present, address it directly and preserve already-correct work.

## Required workflow

1. Confirm you are on branch `{{BRANCH}}`.
2. Use `/tdd`.
3. Implement only the Agent Brief acceptance criteria.
4. Run the relevant tests/checks.
5. Commit all changes you make.
6. End with a concise summary and the exact tests/checks run.

When complete, output `<promise>COMPLETE</promise>`.
