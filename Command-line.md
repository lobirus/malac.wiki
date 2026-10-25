# Command line

| Flag | |
|---|---|
| `-m, --model provider/model` | Model for this session |
| `-y, --autopilot` | Never ask for permission |
| `--mode ask\|edits\|autopilot` | Permission mode |
| `-p, --print` | Answer the prompt and exit |
| `--json` | Stream events as JSON lines |
| `-c, --continue` / `-r, --resume <id>` | Continue a session |
| `--profile <name>` | Apply `[profiles.<name>]` from the config |
| `--web` / `--no-web` | Serve the web UI for this session too, or not (default: `web.enabled`) |
| `--web-remote` | Serve it to other machines as well (default: `web.remote`) |
| `--web-port <port>` | Web UI port (default: `web.port`, or any free port) |
| `--no-control` | Do not connect the control service |
| `-v, --verbose` | Show model reasoning |

| Subcommand | |
|---|---|
| `malac web` | Web UI (`--port`, `--remote`, `--open`, `--json-ready`) |
| `malac models` | Every model your providers offer |
| `malac sessions [list\|show <id>\|delete <id>]` | Saved transcripts, including subagents |
| `malac provider add\|list\|models` | Providers and keys |
| `malac config [path\|show]` | Configuration files and the merged result |
| `malac memory [list\|search\|reindex]` | Long-term memory |
| `malac mcp` | Connected MCP servers and their tools |
| `malac control ...` | Run `malac-control` |

In a session: `/model`, `/mode`, `/agents`, `/compact`, `/clear`, `/resume`, `/cost`, `/mcp`, `/memory`, `/web`, `/exit`. Ctrl-C interrupts the current turn and every subagent it started.
