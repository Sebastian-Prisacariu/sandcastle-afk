---
name: sandcastle-afk
description: Set up the Sandcastle AFK agent workflow in a repository — a hands-off loop where labeling a GitHub issue 'ready-for-agent' (with an Agent Brief) makes Pi implement it TDD-style in a Docker sandbox, self-review, and open a PR. Use when the user asks to "set up sandcastle", "add the AFK agent workflow", "wire up ready-for-agent", "scaffold .sandcastle", or run sandcastle init in a project.
---

# Sandcastle AFK agent setup

The AFK ("away from keyboard") workflow lets a repo pick up GitHub issues labeled
`ready-for-agent` (that contain an `## Agent Brief`), implement each one with Pi in an
isolated Docker sandbox using `/tdd`, run an implement→review loop, and open a `[afk-agent]`
PR — all without a human at the keyboard.

Setup is one command. **Do not hand-copy files from another project** — always use the installer
so projects stay consistent and upgradeable.

## Setup procedure

1. Make sure you're in the target repo (it must be a git repo with a `package.json` and a
   GitHub `origin` remote).
2. Run the installer from the repo root:

   ```sh
   sandcastle-afk init
   ```

   It auto-detects the package manager, Node version, and base branch; scaffolds `.sandcastle/`
   (generic `main.ts` + prompts + a generated `.env` and `Dockerfile`); and patches
   `package.json` with the `sandcastle` / `sandcastle:build-image` scripts and the
   `@ai-hero/sandcastle` + `tsx` devDependencies.

   - Pass `--base <branch>` if the PR target differs from the repo's default branch.
   - Re-running is safe: it refreshes the generic files and leaves `.env`/`Dockerfile` alone
     unless you pass `--force`.

3. Follow the printed next steps: install deps, build the sandbox image
   (`<pm> run sandcastle:build-image`, Docker must be running), then `<pm> run sandcastle`.

4. Confirm the detected **base branch** with the user if the repo uses a non-default PR target
   (e.g. `dev` or `staging`).

## If `sandcastle-afk` is not on PATH

The canonical source lives at https://github.com/Sebastian-Prisacariu/sandcastle-afk. Clone it
and run the installer by path, or symlink `bin/sandcastle-afk` into a directory on PATH
(e.g. `~/.local/bin`):

```sh
git clone https://github.com/Sebastian-Prisacariu/sandcastle-afk ~/projects/sandcastle-afk
~/projects/sandcastle-afk/bin/sandcastle-afk init
```

## Prerequisites the user must have

- `gh` authenticated, with an `origin` remote.
- Docker running (for `sandcastle:build-image` and the sandboxes).
- Pi auth at `~/.pi/agent/auth.json` with access to the configured model, and Pi skills at
  `~/.pi/agent/skills` (so the sandboxed implementer can use `/tdd`). Both are mounted read-only
  into the sandbox by `main.ts`.

## The issue contract

The workflow only picks up issues that are **open**, labeled `ready-for-agent`, and contain an
`## Agent Brief` heading. The Agent Brief is the spec the implementer and reviewer both work
from — acceptance criteria, scope, and constraints. Use `/triage` (if available) or write the
brief by hand.

## Tuning

All knobs live in `.sandcastle/.env` (base branch, install command, model, thinking budget,
max parallel issues, review-loop cap, extra protected branches). See `.sandcastle/README.md`
in the scaffolded repo for the full table.
