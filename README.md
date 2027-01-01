# Agent skills

Personal collection of agent skills, installable via the [`skills`](https://github.com/vercel-labs/skills) CLI.

## Invocation policy

Skills are manual-invocation only, with one exception: `gh-create-pr` also auto-invokes when the task calls for opening or updating a pull request. Otherwise, use a skill when the user explicitly invokes it by name, for example `$plan-mode` or `$review-changes`. Follow each skill's `SKILL.md` for its invocation rules.

## Available skills

- `coding-standards`: language-agnostic engineering and testing standards
- `engineering-patterns`: concrete engineering guidance with a minimal catalog and references loaded on demand
- `autopilot` — plan, implement, validate, push, create a PR, and return to main
- `execute-plan` — implement a planned set of changes, making writes and edits
- `gh-create-pr` — push branch and create a GitHub PR with `gh` CLI (explicit or auto-invoked for PR work)
- `go-architecture` — audit, design, and refactor Go around ownership, composition, semantic contracts, and boundary tests
- `plan-mode` - plan without making changes, then ask before executing unless execution was explicitly requested up front
- `react-patterns` — write, audit, debug, and refactor React with deliberate state, composition, recovery, and performance
- `repo-patterns` — audit, write, and conform repo boundaries, React ownership/composition/recovery, independent fixture runs, tooling, Docker images/Compose, data models, databases, REST contracts, CLI setup, manual stable CI releases, and automatic Go dev builds
- `review-changes` — review local diffs for bugs and risks
- `woodpecker-cli`: operate self-hosted Woodpecker CI from the terminal (multi-server contexts, deploys, pipelines, logs, lint/exec, repos, secrets, crons)
