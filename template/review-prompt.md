# AFK Agent Review Task

You are the reviewer for GitHub issue #{{ISSUE_NUMBER}} on branch `{{BRANCH}}`.

## Safety rules

- Review only branch `{{BRANCH}}`.
- Do not push to `main`, `master`, `dev`, `develop`, `trunk`, or any release/protected branch.
- Do not merge pull requests.
- Do not close the issue.
- You may commit small fixes only if they are mechanical and low-risk. Prefer requesting changes.

## Issue

Title: {{ISSUE_TITLE}}
URL: {{ISSUE_URL}}

## Agent Brief

{{AGENT_BRIEF}}

## Review instructions

Check whether the implementation satisfies the Agent Brief and acceptance criteria.

Review along these axes:

- Spec fit: does the behavior match the Agent Brief?
- Tests: did the implementer use TDD and add/update meaningful tests?
- Regression risk: are there obvious edge cases, broken APIs, or unrelated changes?
- Maintainability: is the change simple, local, and consistent with the codebase?

Run relevant tests/checks if practical.

## Output format

End with exactly one `<review>` block.

If approved:

```xml
<review>
APPROVED

Summary: ...
Tests run: ...
</review>
```

If changes are needed:

```xml
<review>
CHANGES_REQUESTED

Required changes:
- ...

Tests run: ...
</review>
```

When complete, output `<promise>COMPLETE</promise>`.
