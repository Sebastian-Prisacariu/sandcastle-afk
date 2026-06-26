# Sandcastle AFK Agent Workflow

This directory was scaffolded by [`sandcastle-afk`](https://github.com/Sebastian-Prisacariu/sandcastle-afk).
All knobs live in `.sandcastle/.env` — `main.ts` is generic and identical across every project.

## Default flow

1. `/triage` (or you) prepares a GitHub issue: add an `## Agent Brief` and the `ready-for-agent` label.
2. `<pkg-manager> run sandcastle` finds open `ready-for-agent` issues that have an Agent Brief.
3. Sandcastle creates one `afk-agent/issue-<number>-<slug>` branch per issue.
4. Pi runs the implementer model. The prompt tells it: `Use the /tdd skill for this task.`
5. A fresh Pi reviewer reviews the branch.
6. If changes are requested, a fresh implementer loop receives the review feedback.
7. If approved, Sandcastle pushes only the created feature branch and opens a PR prefixed with `[afk-agent]`.
8. A human reviews and merges the PR.

## Requirements

- GitHub CLI (`gh`) installed and authenticated on the host.
- A GitHub remote named `origin`.
- Pi auth at `~/.pi/agent/auth.json` with access to the configured model.
- Local Pi skills at `~/.pi/agent/skills` so the implementer can use `/tdd`.
- Labels: `ready-for-agent`, `agent-running`, `agent-pr-opened`, `agent-blocked` (created automatically on first run).

## First-time setup

```sh
<pkg-manager> install                 # pulls in @ai-hero/sandcastle
<pkg-manager> run sandcastle:build-image   # builds the sandbox Docker image
```

## Config — `.sandcastle/.env`

| Variable | Default | Meaning |
| --- | --- | --- |
| `SANDCASTLE_BASE_BRANCH` | `main` | PR base branch. |
| `SANDCASTLE_INSTALL_CMD` | `npm install` | Command run inside the sandbox once it is ready. |
| `SANDCASTLE_MODEL` | `openai-codex/gpt-5.5` | Pi model for implementer and reviewer. |
| `SANDCASTLE_THINKING` | `high` | Pi thinking budget (`high` / `medium` / `low`). |
| `SANDCASTLE_MAX_PARALLEL` | `2` | Ready issues to pick per run. |
| `SANDCASTLE_MAX_REVIEW_LOOPS` | `3` | Implement/review loops before marking blocked. |
| `SANDCASTLE_PROTECTED_BRANCHES` | _(built-in set)_ | Extra branch names that must never be pushed (comma-separated). |
| `SANDCASTLE_COPY_TO_WORKTREE` | `node_modules` | Paths copied into each worktree (comma-separated). |

The built-in protected set (`main, master, dev, develop, development, trunk, release, staging`) is always
enforced; `SANDCASTLE_PROTECTED_BRANCHES` only adds to it.

## Audit trail

- Sandcastle logs: `.sandcastle/logs/issue-*-*.log`
- Pi session files: captured in the PR body when available
- PR body: includes logs, Pi session IDs/files, and the latest review result

## Lint & format

`.sandcastle/` is vendored tooling that `init` regenerates, so it is excluded from the app's
own ESLint and Prettier (the installer adds it to `.eslintignore` / the flat config's `ignores`
and to `.prettierignore`). Don't lint or reformat these files — your edits would be overwritten
on the next `init` anyway. Change behavior via `.sandcastle/.env` instead.

## Upgrading

Re-run `sandcastle-afk init` from the repo root. It refreshes the generic files
(`main.ts`, prompts, this README) and leaves your `.sandcastle/.env` and `Dockerfile` untouched
unless you pass `--force`.
