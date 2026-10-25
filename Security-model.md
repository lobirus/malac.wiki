# Security model

*What protects you when malac runs commands, opens a web UI, or works in a repository you just cloned, and what does not.*

malac is an agent that edits files and runs commands **as your user**. Its safety features decide what it may do without asking you; they are not a sandbox. This page lists what each layer does, so you can decide how much to trust a given setup.

## Permissions

- Every tool call is checked against the [permission mode and rules](Permissions-and-autopilot) before it runs. Reading, searching, memory and delegation never ask; edits and commands ask unless the mode or an allow rule says otherwise.
- **Deny rules are checked first and apply in every mode**, autopilot included.
- Shell commands are split on `&&`, `||`, `;`, `|` and newlines, and every segment must be allowed, so a harmless prefix cannot smuggle in a second command.
- "Always" answers last for the session only and are generalized to the program (`bash(cargo *)`), not to the shell.

What rules do **not** do: they match the text of a call, not its effect. An agent can write a script and run it, or reach the network through a tool you allowed. In autopilot, assume the agent can do anything your user can. Use autopilot in repositories you can restore, ideally in a container or a dedicated machine for unattended runs.

## Cloned repositories

A repository can contain a `.malac/config.toml`. To keep "clone and run malac" safe, a project file **cannot set** `mode`, `providers`, `mcp`, `control`, `permissions`, `memory`, `web`, `update`, `daemon` or `profiles`. malac ignores those keys and prints a warning. The first five could run programs or widen permissions; `memory`, `web`, `update` and `daemon` could, for example, point memory recall at another host with a key from your environment as its token, or expose the web UI on your network; and a project profile could carry any of these into `--profile`. Only `trust_project_config = true` in your user config lifts this, for every project, so leave it off unless you trust every repository you work in.

A project can still contribute:

- other configuration keys, such as `model`, `small_model`, `[models.…]`, `[agents]` and `[ui]`,
- instruction files (`AGENTS.md`, `MALAC.md`, `CLAUDE.md`), agent types, skills and project memories, which become part of the prompt.

Instructions in a repository can steer the model like any text it reads, and the permission checks are what stand between them and your machine. In a repository you don't trust, read its `.malac/` directory and instruction files first, and stay in `ask` mode.

## Secrets

- `malac provider add --api-key-stdin` and the `set_api_key` tool write keys to `~/.malac/credentials.toml` with mode 0600. `malac_settings` reports which providers have a key, never the key.
- Prefer `api_key_env` and `token_env`, which keep secrets in your environment.
- **Everything you type is in the session transcript.** A key pasted into a prompt is stored in `~/.malac/sessions/<id>.jsonl` and sent to the model. Delete the session if that happens.
- Commands the agent runs inherit your environment, including any keys in it.

## Your data

- Transcripts (`~/.malac/sessions`) and memories (Markdown files) stay on your machine, readable and deletable.
- Prompts, file contents the agent reads and tool results go to the model provider you configured.
- With vector memory, Milvus stores embeddings plus each memory's name, scope and project path; the text stays in the files. The embedding provider receives the memory text.

## The daemon and the web UI

The [daemon](Workspaces-tabs-and-the-daemon) runs as your user and holds every interactive session, so it can do whatever those sessions can. It serves the web UI and its API:

- Bound to `127.0.0.1` by default. Every API call and the event stream need a token, which the daemon keeps in `~/.malac/daemon.token` (mode 0600) so open pages survive a restart; delete the file to rotate it. `~/.malac/daemon.json`, which also holds it, is readable only by you.
- When bound to loopback, requests must name a loopback host, which blocks DNS rebinding. WebSocket connections are accepted from the daemon's own pages and VS Code webviews.
- Any client with the token can answer a permission request for any agent; the first answer wins.
- The daemon keeps the environment it was started with, including any API keys in it, until it restarts.
- `web.remote = true` (or `malac daemon start --remote`) listens on all interfaces over **plain HTTP**. The token still protects it, but anyone who sees the URL can control malac, and traffic is not encrypted. Use an SSH tunnel or a TLS reverse proxy instead on networks you don't control.

## Control service

- `malac-control serve` binds to `127.0.0.1` and requires a token (random unless you set one). The discovery file `~/.malac/control.json`, which holds the token, is readable only by you and removed when the service stops.
- Desktop tools act with the macOS permissions granted to the app that started the control service: the terminal or editor that started the daemon, or the terminal running `malac-control serve`; `malac-control permissions` names it. Browser tools run in separate Chrome profiles under `~/.malac/browser`, so they never touch your everyday profile, but they do have whatever you logged into inside them.
- Read-only tools (screenshots, snapshots, listings) never ask. Clicking, typing, navigation and `browser_eval` follow the permission mode. Deny `computer_*` or `browser_eval` if you don't want them at all.

## MCP servers

A stdio MCP server is a program malac starts with your environment; a remote one receives your tool calls. Only add servers you trust. Their tools are Execute tools unless the server marks them read-only, so they ask in `ask` and `edits` mode.

## Subagents

Subagents share the session's permission policy and ask through the same prompts, labelled with their name. `read_only` limits a subagent to Safe tools, and every subagent it starts is read-only too, so it cannot get around the limit by delegating. Agent types with a `tools` list are limited to those tools.

## Updates

`malac update` and the install script download from GitHub releases over HTTPS and check each archive against the release's `SHA256SUMS`. The checksum file comes from the same release, so it protects against corrupted downloads, not against a compromised release. Binaries are swapped with an atomic rename, and a lock prevents concurrent updates.

## Reporting a vulnerability

Please report security issues privately to the maintainers through [GitHub](https://github.com/lobirus/malac/security) rather than in a public issue.
