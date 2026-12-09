---
name: woodpecker-cli
description: "Operate self-hosted Woodpecker CI servers from the terminal with woodpecker-cli: connect to custom server URLs and multiple instances, trigger deployments, inspect, trigger, restart, approve and debug pipelines, read logs, lint or run pipeline configs locally, and manage repos, secrets, registries, crons and contexts. Use only when the user explicitly invokes `woodpecker-cli` or `$woodpecker-cli`; do not auto-invoke from context."
---

# Woodpecker CLI

Manual invocation only: use this skill only when the user explicitly invokes `woodpecker-cli` or `$woodpecker-cli`; do not auto-invoke from task context.

Drive a Woodpecker CI server with the `woodpecker-cli` binary. Full command and flag catalog: `references/commands.md`. Read it before using a command not shown here. When a flag or argument is uncertain, run `woodpecker-cli <command> [subcommand] --help` instead of guessing; the installed version wins over this skill.

## Preflight

1. Confirm the binary: `woodpecker-cli --version`. If missing, tell the user; do not install it unasked. Install options are in `references/commands.md`.
2. Confirm auth and target server: `woodpecker-cli info` and `woodpecker-cli context ls`. State which server/context you are acting on before any mutating command.
3. If not authenticated, ask the user to run `woodpecker-cli setup --server <url>` themselves (browser login; token stored in the OS keyring). See "Self-Hosted Servers" for headless login, multiple instances and TLS. Never ask for, echo, log or paste a token. In CI or containers, auth comes from `WOODPECKER_SERVER` and `WOODPECKER_TOKEN` env vars.
4. Resolve the repo argument. Commands take `<repo-id|repo-full-name>`, e.g. `owner/name` or numeric ID. Derive `owner/name` from `git remote get-url origin` when the user means the current repo, then verify with `woodpecker-cli repo show <repo>`. Omitted repos fall back to the `upstream` then `origin` remote of the current directory; always pass the repo explicitly.

Precedence: flags > env vars > stored context > legacy `config.json`.

## Self-Hosted Servers

Woodpecker is self-hosted; there is no default server. Never assume a server URL. Take it from the user, the current context (`context ls`), or project docs (CI badge or link in README, contributing docs), and confirm it with the user if inferred.

Server URL:

- Use the full base URL including scheme and any sub-path the server is mounted under (`WOODPECKER_ROOT_PATH`), e.g. `https://example.com/ci`. Trailing slashes are trimmed.
- A URL without a scheme gets `https://` prepended by `setup`. For plain-HTTP internal servers, pass `http://` explicitly.
- Check reachability and server version without auth: `curl -fsS <server>/version` (also `<server>/healthz`). Keep the CLI on the same major version as the server; `woodpecker-cli update` always fetches the latest GitHub release, so on an older server install the matching version instead.

Login:

- `woodpecker-cli setup --server <url> --context <name>` opens `<server>/cli/auth` in a browser and receives the token on a random loopback port. The browser must run on the same machine as the CLI, so this fails over SSH, in containers, and in agent sandboxes without a browser.
- Headless: the user creates a personal access token in the server UI (user settings, "CLI & API") and runs `woodpecker-cli setup --server <url> --context <name> --token <token>` themselves. Prefer the user running it so the token never passes through the agent.
- `setup` prompts interactively when the context already exists or no server is given; agents cannot answer those prompts. Use a new context name or let the user run it.

Multiple instances:

- One context per server: `setup --context work --server https://ci.work.example`, `setup --context home --server https://ci.home.example`.
- `context use <name>` changes the global current context for every shell. There is no per-command context flag. Note the previous context and restore it when done if you switched it.
- For a one-off command against another server, set both `WOODPECKER_SERVER` and `WOODPECKER_TOKEN` (or `--server` and `--token`). Overriding only the server sends the current context's token to the other server; never do that.

Network:

- Private CA or self-signed cert: add the CA to the system trust store, or point `SSL_CERT_FILE`/`SSL_CERT_DIR` at it. `--skip-verify` disables TLS verification; use it only when the user explicitly accepts that.
- HTTP(S) proxies: `HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY` are honored. SOCKS5 (e.g. an SSH tunnel `ssh -D 1080 bastion`): `--socks-proxy localhost:1080`.
- `lint` and `exec` need no server or token.

Pipeline steps calling the CLI against the same server: use the `woodpeckerci/woodpecker-cli` image (an `-alpine` tag for `commands`), with `WOODPECKER_SERVER` and `WOODPECKER_TOKEN` from secrets; containers have no keyring.

Deployments to custom environments: `pipeline deploy <repo> <pipeline|last> <environment>` fires a `deployment` event with `CI_PIPELINE_DEPLOY_TARGET=<environment>`; the target workflow must match `when: event: deployment`, and selects the environment with `evaluate: 'CI_PIPELINE_DEPLOY_TARGET == "production"'`. Confirm the environment name against the repo's `.woodpecker` config before deploying; if no workflow matches, nothing deploys. `-p KEY=value` passes extra step env vars.

## Safety

Read-only, run freely:

- `info`, `context ls`, `repo ls|show`, `pipeline ls|show|last|ps|queue`, `pipeline log show`
- `repo|org secret ls|show`, `repo|org registry ls|show`, `repo cron ls|show` (values are never returned)
- `lint`
- `pipeline purge --dry-run`

Confirm with the user first, naming server, repo and exact command:

- Pipeline actions: `pipeline create|start|stop|approve|decline|deploy|purge`, `pipeline log purge`
- Repo changes: `repo add|rm|chown|repair|update|sync`
- Secret, registry and cron `add|update|rm` at any scope
- Everything under `admin`
- `exec` (runs pipeline containers locally with Docker or the local backend; can execute arbitrary commands and use real secrets)
- `setup`, `context use|rm|rename`, `update`

Never use the hidden `pipeline kill` unless the user asks for a force kill after `pipeline stop` failed.

## Pipeline Arguments

- `<pipeline>` is the pipeline number shown in `pipeline ls`. `last` is accepted by `show`, `ps`, `start` and `deploy`.
- `pipeline show` and `pipeline ps` default to the last pipeline when the number is omitted.
- `pipeline log show` and `pipeline log purge` take an optional step as number or name; get step names from `pipeline ps`.

## Common Workflows

Inspect status:

```sh
woodpecker-cli pipeline last owner/repo --branch main
woodpecker-cli pipeline ls owner/repo --branch feat-x --status failure --limit 10
woodpecker-cli pipeline show owner/repo 123
woodpecker-cli pipeline ps owner/repo 123
woodpecker-cli pipeline queue
```

Debug a failure: find the pipeline, list steps, read the failing step's log.

```sh
woodpecker-cli pipeline ls owner/repo --status failure --limit 5
woodpecker-cli pipeline ps owner/repo 123
woodpecker-cli pipeline log show owner/repo 123 <step-name|step-number>
```

Logs can be large; pipe through `tail -n 200` or `grep` before reading.

Trigger and control (confirm first):

```sh
woodpecker-cli pipeline create owner/repo --branch main --var KEY=value   # new manual pipeline
woodpecker-cli pipeline create owner/repo --branch main --workflow build  # one workflow plus hard deps
woodpecker-cli pipeline start owner/repo 123 -p KEY=value                 # restart existing pipeline
woodpecker-cli pipeline stop owner/repo 123
woodpecker-cli pipeline approve owner/repo 123                            # or decline
woodpecker-cli pipeline deploy owner/repo last production -p KEY=value    # deployment event
```

After triggering, poll with `pipeline show` or `pipeline ps` at a sensible interval; do not spin in a tight loop.

Validate config locally (no server needed):

```sh
woodpecker-cli lint                      # auto-detects .woodpecker/ or .woodpecker.yaml|.yml
woodpecker-cli lint .woodpecker/ci.yaml --strict
woodpecker-cli exec .woodpecker/ci.yaml --pipeline-event push --commit-branch main   # confirm first
```

`exec` secrets: prefer `--secrets-file <yaml>` over inline `--secrets` so values stay out of shell history.

Secrets (confirm first). Prefix `--value` with `@` to read the value from a file instead of the command line; same for registry `--password`:

```sh
woodpecker-cli repo secret ls owner/repo
woodpecker-cli repo secret add owner/repo --name deploy_key --value @./key.pem --event push --event tag
woodpecker-cli repo secret update owner/repo --name deploy_key --value @./key.pem
woodpecker-cli repo secret rm owner/repo --name deploy_key
```

Org scope: `org secret ... --org <org-id|org-full-name>`. Global scope: `admin secret ...` (admin only).

Crons (confirm first):

```sh
woodpecker-cli repo cron ls owner/repo
woodpecker-cli repo cron add owner/repo --name nightly --branch main --schedule "@daily"
```

## Output And Scripting

Commands with `--output` (default `table`) accept:

- `table=Col1,Col2` to pick columns; add `--output-no-headers` for parsing.
- `go-format=<template>` applies the Go template to each item, e.g. `--output 'go-format={{.Number}} {{.Status}} {{.Branch}}'`.
- `go-template=<template>` applies the template once to the whole list.

`--format` on older commands is deprecated; prefer `--output` where available.

## Reporting

Report the server/context, repo, command run, and the relevant result (pipeline number, status, failing step and the key log lines). For mutating actions, report the resulting state from a follow-up read, not from the command's exit code alone.
