# CLI

*Every malac and malac-control command, flag and subcommand.*

```text
malac [OPTIONS] [PROMPT]...
malac <COMMAND>
```

`malac <prompt>` starts working on the prompt right away. `malac` alone opens an interactive session. Everything after the options is the prompt; quoting it is optional.

If the prompt starts with a subcommand name but does not parse as that subcommand, it is still a prompt: `malac web scraper for the docs` runs a prompt, `malac web --open` runs the web UI. `malac -- <prompt>` is always a prompt.

## Options

### Session options

These apply to `malac` and to `malac web`.

| Option | Meaning |
|---|---|
| `-m, --model <provider/model>` | Model for this session, for example `lora/smart` |
| `--profile <name>` | Apply `[profiles.<name>]` from the configuration |
| `--mode <ask\|edits\|autopilot>` | Permission mode |
| `-y, --autopilot` | Never ask for permission; same as `--mode autopilot`. Deny rules still apply. |
| `--cwd <dir>` | Working directory |
| `--no-control` | Do not connect the computer and browser control service |
| `-v, --verbose` | Show model reasoning as it streams |

### Run options

| Option | Meaning |
|---|---|
| `-p, --print` | Answer the prompt and exit instead of staying interactive |
| `--json` | Stream events as JSON lines instead of rendering them; exits after the turn |
| `--plain` | Use the line-based interface instead of the full-screen one |
| `-c, --continue` | Continue the most recent session in this directory |
| `-r, --resume <id>` | Resume a session by id |
| `--web` | Also serve the web UI for this session (default: `web.enabled`) |
| `--no-web` | Do not serve the web UI, even if `web.enabled` is set |
| `--web-remote` | Serve the web UI to other machines too; implies `--web` (default: `web.remote`) |
| `--web-port <port>` | Port for the web UI (default: `web.port`, or any free port if it is taken) |
| `-h, --help` | Print help |
| `-V, --version` | Print the version |

Piped stdin is added to the prompt. See [Plain mode and scripting](Plain-mode-and-scripting).

### Exit status

| Status | When |
|---:|---|
| 0 | The prompt was answered, or the interactive session ended normally |
| 1 | The turn failed in a non-interactive run, or malac could not start (for example `no prompt given` or `no model configured`) |

## Commands

| Command | What it does |
|---|---|
| `malac web` | Serve the web UI |
| `malac sessions` | List, show or delete saved sessions |
| `malac provider` | Add or list model providers |
| `malac models` | List the models every configured provider offers |
| `malac config` | Show configuration paths and the resolved configuration |
| `malac memory` | List, search or reindex long-term memory |
| `malac mcp` | Show connected MCP servers and their tools |
| `malac update` | Update malac to the latest release |
| `malac control` | Run the computer and browser control service (`malac-control`) |

### `malac web`

```text
malac web [--host <addr>] [--remote] [--port <port>] [--token <token>] [--open] [--json-ready] [SESSION OPTIONS]
```

| Option | Meaning |
|---|---|
| `--host <addr>` | Bind address (default `127.0.0.1`, or `0.0.0.0` with `--remote`) |
| `--remote` | Accept connections from other machines. The token is still required. |
| `--port <port>` | Port to listen on; `0` picks a free one (default `web.port`, `7700`) |
| `--token <token>` | Use this token instead of a random one. Env: `MALAC_WEB_TOKEN`. |
| `--open` | Open the UI in the default browser |
| `--json-ready` | Print one JSON line with the URL and token once listening, for editor integrations |

See [Web UI](Web-UI).

### `malac sessions`

```text
malac sessions [list [--all] [-n <limit>] | show <id> | delete <id>]
```

| Subcommand | Meaning |
|---|---|
| `list` (default) | Recent sessions, newest first. `--all` includes subagent sessions; `-n, --limit` sets how many (default `20`). |
| `show <id>` | Print a session's transcript and those of its subagents |
| `delete <id>` | Delete a session file |

See [Sessions](Sessions).

### `malac provider`

```text
malac provider add <name> --base-url <url> [--kind openai|anthropic] [--model <id>]
                   [--api-key-env <VAR>] [--api-key-stdin] [--set-default]
malac provider list
malac provider models <name>
```

| Subcommand | Meaning |
|---|---|
| `add <name>` | Add or replace a provider in `~/.malac/config.toml` |
| `list` | List configured providers, their kind, base URL and whether a key is set, plus the default model |
| `models <name>` | List the models a provider serves |

Options of `add`:

| Option | Meaning |
|---|---|
| `--base-url <url>` | Endpoint. Required. |
| `--kind <kind>` | `openai` (chat completions, the default) or `anthropic` (Messages API) |
| `--model <id>` | Model to list for this provider, and to use with `--set-default` |
| `--api-key-env <VAR>` | Read the API key from this environment variable |
| `--api-key-stdin` | Read the API key from stdin and store it in `~/.malac/credentials.toml` |
| `--set-default` | Make `<name>/<model>` the default model. Needs `--model`. |

See [Configure a provider](Configure-a-provider).

### `malac models`

Lists every model of every configured provider, as `provider/model`, marking the default with `*`. Providers that cannot be reached are listed with their error.

### `malac config`

| Subcommand | Meaning |
|---|---|
| `path` (default) | Print the locations of the home directory, user config, project config, credentials and sessions |
| `show [--profile <name>]` | Print the merged configuration for this directory, optionally with a profile applied |

### `malac memory`

| Subcommand | Meaning |
|---|---|
| `list` (default) | List saved memories with scope, name, description and path |
| `search <query>...` | Search memories; prints a score per match |
| `reindex` | Re-embed every memory file into the vector store |

See [Memory](Memory).

### `malac mcp`

Connects to every configured MCP server and prints each one's status and tool count, then the MCP tool names. See [MCP servers](MCP-servers).

### `malac update`

| Option | Meaning |
|---|---|
| `--check` | Only check whether an update is available |

See [Updating](Updating).

### `malac control`

```text
malac control [ARGS]...
```

Runs `malac-control` (found next to `malac` or on `PATH`) with the given arguments and exits with its status.

## `malac-control`

```text
malac-control [--config <path>] <COMMAND>
```

| Command | Meaning |
|---|---|
| `stdio` | Serve MCP on stdin and stdout. This is how malac spawns it. |
| `serve` | Serve MCP over WebSocket and advertise it in `~/.malac/control.json` |
| `profiles` | List configured and system browser profiles |

| Option | Meaning |
|---|---|
| `--config <path>` | Config file (default `~/.malac/control.toml`) |

Options of `serve`:

| Option | Default | Meaning |
|---|---|---|
| `--host <addr>` | `127.0.0.1` | Bind address |
| `--port <port>` | `7878` | Port |
| `--token <token>` | random | Token clients must present. Env: `MALAC_CONTROL_TOKEN`. |

`malac-control` logs to stderr at `info` level; set `RUST_LOG` to change it. See [Computer and browser control](Computer-and-browser-control).
