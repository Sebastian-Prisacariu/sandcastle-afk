# sandcastle-afk

One-command setup for a hands-off ("away from keyboard") GitHub → PR agent loop, built on
[`@ai-hero/sandcastle`](https://www.npmjs.com/package/@ai-hero/sandcastle) and the
[Pi coding agent](https://www.npmjs.com/package/@earendil-works/pi-coding-agent).

Label a GitHub issue `ready-for-agent`, give it an `## Agent Brief`, and the workflow:

1. picks up the issue,
2. spins a Docker sandbox and has Pi implement it with `/tdd`,
3. runs an implement → review loop (fresh reviewer each round),
4. pushes only the feature branch and opens a `[afk-agent]` PR,
5. moves labels (`agent-running` → `agent-pr-opened` / `agent-blocked`) and comments back.

A human reviews and merges the PR.

## Install the CLI

```sh
git clone https://github.com/Sebastian-Prisacariu/sandcastle-afk ~/projects/sandcastle-afk
ln -sf ~/projects/sandcastle-afk/bin/sandcastle-afk ~/.local/bin/sandcastle-afk   # if ~/.local/bin is on PATH
```

## Use it in a project

From the repo root:

```sh
sandcastle-afk init
```

It auto-detects the package manager (pnpm/yarn/npm/bun), Node version, and base branch, then:

- scaffolds `.sandcastle/` — a **generic, env-driven** `main.ts`, the implement/review prompts,
  a README, plus a generated `.env` and `Dockerfile`;
- patches `package.json` with `sandcastle` / `sandcastle:build-image` scripts and the
  `@ai-hero/sandcastle` + `tsx` devDependencies.

Then: `<pm> install`, `<pm> run sandcastle:build-image`, `<pm> run sandcastle`.

`init` is idempotent — re-run it to upgrade the generic files. `.env` and `Dockerfile` are kept
unless you pass `--force`. Override the PR target with `--base <branch>`.

## Design

The only project-specific surface is `.sandcastle/.env` (knobs) and the generated `Dockerfile`
(Node version + package-manager bootstrap). Everything else — `main.ts`, the prompts — is
byte-identical across every project, so upgrades are a clean re-copy. `main.ts` reads every knob
from `.sandcastle/.env` via `process.loadEnvFile`.

```
sandcastle-afk/
├── bin/sandcastle-afk             # POSIX-sh installer (auto-detect + scaffold + patch)
├── template/                      # the generic .sandcastle/ payload
│   ├── main.ts                    # env-driven; identical in every repo
│   ├── implement-prompt.md
│   ├── review-prompt.md
│   ├── README.md
│   ├── gitignore                  # → .sandcastle/.gitignore
│   ├── env.example                # → .sandcastle/.env.example
│   ├── env.tmpl                   # → .sandcastle/.env       (token-substituted)
│   └── Dockerfile.tmpl            # → .sandcastle/Dockerfile (token-substituted)
└── skills/sandcastle-afk/SKILL.md # symlinked into PI, Codex, and Claude Code skill dirs
```

## Agent skill

`skills/sandcastle-afk/SKILL.md` teaches PI / Codex / Claude Code how to run this setup. All
three read the same `skills/<name>/SKILL.md` format, so it is symlinked into each agent's skill
directory from this one source — edit it here, every agent sees the change.

## Prerequisites

- `gh` authenticated; an `origin` remote.
- Docker running.
- Pi auth at `~/.pi/agent/auth.json` and skills at `~/.pi/agent/skills` (mounted read-only into
  the sandbox).
