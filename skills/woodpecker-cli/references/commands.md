# woodpecker-cli Command Reference

Source: https://woodpecker-ci.org/docs/cli/reference (docs 3.21.x) plus argument usage from the CLI source. Confirm against the installed version with `--help`.

```text
woodpecker-cli [GLOBAL OPTIONS] [command [COMMAND OPTIONS]] [ARGUMENTS...]
```

Argument notation: `<required>`, `[optional]`. `<repo>` means `<repo-id|repo-full-name>` (`owner/name` or numeric ID). When the repo is omitted, the CLI tries the `upstream` then `origin` Git remote of the current directory; pass it explicitly to avoid acting on the wrong repo.

## Global Options

| Flag | Default | Env | Purpose |
| --- | --- | --- | --- |
| `--server`, `-s` | | `WOODPECKER_SERVER` | Server address |
| `--token`, `-t` | | `WOODPECKER_TOKEN` | Server auth token |
| `--config`, `-c` | | `WOODPECKER_CONFIG` | Legacy config file path (does not select a context) |
| `--log-level` | `info` | `WOODPECKER_LOG_LEVEL` | Log level |
| `--log-file` | `stderr` | | Log destination; `stdout`/`stderr` are keywords |
| `--pretty` | `true` | | Pretty debug output |
| `--nocolor` | `false` | | Disable colored debug output |
| `--skip-verify` | `false` | | Skip TLS verification |
| `--socks-proxy` | | | SOCKS proxy address |
| `--socks-proxy-off` | `false` | | Ignore SOCKS proxy |
| `--disable-update-check` | `false` | | Skip update check |

## Install, Setup, Contexts

- Install: release archives `woodpecker-cli_<os>_<arch>.tar.gz` (verify with `checksums.txt`), distro packages (`/usr/local/bin/woodpecker-cli`), container image `woodpeckerci/woodpecker-cli` (use an `-alpine` tag for `commands` steps), or `make build-cli` from source.
- `woodpecker-cli update [--force]`: self-update (not on Windows).
- `woodpecker-cli setup [server] [--server <url>] [--token <token>] [--context|--ctx <name>]`: browser login, saves a context. Default context name `default`. Use `--token` (personal access token from user settings, "CLI & API") on headless machines.
- `woodpecker-cli context|ctx`:
  - `ls|list [--output table] [--output-no-headers]`
  - `use <context-name>`
  - `rm|delete <context-name>`
  - `rename <old-name> <new-name>`
- Storage: `contexts.json` under the user config dir (`~/.config/woodpecker/` on Linux, `~/Library/Application Support/woodpecker/` on macOS, `%LOCALAPPDATA%\woodpecker\` on Windows; `XDG_CONFIG_HOME` overrides). Tokens live in the OS keyring keyed by server URL, never in the file. Containers have no keyring: use env vars.
- Legacy `config.json` is used only when no current context loads; slated for removal.
- `completion`: shell completion for bash, zsh, fish, PowerShell.

## info

`info`: current user. `--format` (deprecated).

## pipeline

| Command | Args | Flags |
| --- | --- | --- |
| `ls` | `<repo>` | `--branch`, `--event`, `--status`, `--before <RFC3339>`, `--after <RFC3339>`, `--limit` (25), `--output` (table), `--output-no-headers` |
| `last` | `<repo>` | `--branch` (main), `--output`, `--output-no-headers` |
| `show` | `<repo> [pipeline\|last]` | `--output`, `--output-no-headers`; default last |
| `ps` | `<repo> [pipeline\|last]` | `--format`; lists workflows/steps with PID and state; default last |
| `queue` | | `--format` |
| `create` | `<repo>` | `--branch`, `--var KEY=value` (repeatable), `--workflow <name>` (that workflow plus hard deps), `--output`, `--output-no-headers` |
| `start` | `<repo> <pipeline\|last>` | `--param`, `-p KEY=value`; restarts an existing pipeline |
| `stop` | `<repo> <pipeline>` | |
| `approve` | `<repo> <pipeline>` | |
| `decline` | `<repo> <pipeline>` | |
| `deploy` | `<repo> <pipeline\|last> <environment>` | `--branch`, `--event` (push), `--status` (success) filters for `last`; `--param`, `-p KEY=value`; `--format` |
| `purge` | `<repo>` | `--older-than` (0s), `--keep-min` (10), `--branch`, `--dry-run` |
| `log show` | `<repo> <pipeline> [step-number\|step-name]` | |
| `log purge` | `<repo> <pipeline> [step-number\|step-name]` | |
| `kill` (hidden) | `<repo> <pipeline>` | force kill |

## repo

| Command | Args | Flags |
| --- | --- | --- |
| `ls` | | `--all` (include inactive), `--org`, `--output`, `--output-no-headers`, `--format` (deprecated) |
| `show` | `<repo>` | `--output`, `--output-no-headers` |
| `add` | `<forge-remote-id>` | activate a forge repo |
| `rm` | `<repo>` | |
| `chown` | `<repo>` | take ownership |
| `repair` | `<repo>` | repair webhooks |
| `sync` | | sync repo list from forge; `--format` |
| `update` | `<repo>` | `--config <path>`, `--require-approval`, `--timeout`, `--trusted-network`, `--trusted-security`, `--trusted-volumes`, `--visibility`, `--visibility-sync` |

### repo secret

Args `[repo]` or `--repository|--repo <repo>`.

- `ls [--format]`
- `show --name`
- `add --name --value [--event ...] [--image ...]`
- `update --name [--value] [--event ...] [--image ...]`
- `rm --name`

`--event` and `--image` are repeatable; with no `--event`, `add` defaults to push, tag, release, deployment. Names are lowercased. `--value @path` reads the value from a file.

### repo registry

Args `[repo]` or `--repository|--repo <repo>`. `--hostname` defaults to `docker.io`.

- `ls`, `show --hostname`, `add|update --hostname --username --password`, `rm --hostname`
- `--password @path` reads from file.

### repo cron

Args `[repo]` or `--repository|--repo <repo>`.

- `ls`, `show --id`, `rm --id`
- `add --name --schedule <cron-expr> [--branch] [--enabled=true]`
- `update --id [--name] [--schedule] [--branch] [--enabled]`

## org

Target org with `--organization|--org <org-id|org-full-name>` (or the positional arg).

- `org secret ls|show|add|update|rm`: same flags as `repo secret`.
- `org registry ls|show|add|update|rm`: same flags as `repo registry`.

## admin

Requires server admin.

- `admin log-level [level]`: get or set server log level.
- `admin org ls`
- `admin user ls|show <username>|add <username>|rm <username>`
- `admin secret ls|show|add|update|rm`: global secrets, same flags as `repo secret` minus repo.
- `admin registry ls|show|add|update|rm`: global registries.

## lint

`lint [path ...]`: file or directory; no args auto-detects `.woodpecker/` (all `.yaml`/`.yml`) or `.woodpecker.yaml|.yml`.

- `--strict`: warnings are errors
- `--plugins-privileged`: plugins allowed privileged mode
- `--plugins-trusted-clone`: plugins trusted with Git credentials in clone steps

## exec

`exec [path ...]`: run a pipeline locally; same path detection as `lint`. Main flags:

- Backend: `--backend-engine` (auto: docker, local, kubernetes), `--backend-docker-*` (host, network, volumes, limits), `--backend-local-*`, `--backend-k8s-*`, `--backend-http(s)-proxy`, `--backend-no-proxy`
- Run: `--local` (true), `--repo-path`, `--timeout` (1h), `--workspace-base` (/woodpecker), `--workspace-path` (src), `--volumes`, `--network`, `--plugins-privileged`
- Secrets and env: `--secrets 'a="1",b="2"'`, `--secrets-file <yaml>`, `--env`
- Metadata to emulate events: `--pipeline-event` (manual), `--pipeline-number`, `--pipeline-changed-files`, `--pipeline-deploy-to`, `--pipeline-deploy-task`, `--pipeline-release`, `--commit-branch` (main), `--commit-sha`, `--commit-ref`, `--commit-message`, `--commit-author-*`, `--commit-pull-*`, `--prev-commit-*`, `--prev-pipeline-*`, `--repo` (`owner/name`), `--repo-url`, `--repo-clone-url`, `--repo-default-branch` (main), `--repo-private`, `--repo-trusted-*`, `--system-*`, `--forge-type`, `--forge-url`, `--netrc-machine|username|password`
- `--metadata-file`: metadata JSON downloaded from the UI; only reliable with the same Woodpecker version.

## Output Formats

`--output` values:

- `table` (default) or `table=Col1,Col2`; `--output-no-headers` drops the header row.
- `go-format=<tmpl>`: template per item.
- `go-template=<tmpl>`: template over the whole list.

`--format` is the older Go-template flag; deprecated where `--output` exists.
