# Web UI

*Watch and steer agents in the browser, answer approvals and change every setting.*

malac includes a web UI, served by the `malac` binary itself. It shows live sessions, the subagent tree, streaming transcripts, tool calls and approval prompts, and every setting can be changed from it.

## Start it

```bash
malac web            # web UI only
malac web --open     # and open it in your default browser
malac --web          # an interactive terminal session, with the web UI attached
```

`malac web` listens on `127.0.0.1:7700` and prints the URL, which includes a random per-run token:

```text
malac web UI: http://127.0.0.1:7700/?token=3f9c…
```

In a terminal session, `/web` starts serving it at any time; in the full-screen UI, so does **Web → Serve on this machine** (or **Serve on the network**). The address, with its token, then shows in the Web menu, the sidebar and the welcome screen, and a click on `web` in the status line copies it. To serve it with every interactive terminal session, in your user configuration (a project file cannot set `[web]`):

```toml
[web]
enabled = true
```

`--no-web` turns it off for one run.

## What you can do

- **Sessions.** Recent sessions in the sidebar, filterable; open a saved transcript, continue it, or delete it. Start a new session by describing a task.
- **Agent tree.** The main agent and its subagents, with their status. Click a subagent to see its full live transcript.
- **Transcripts.** Streaming text, tool calls with their inputs and outputs, todo lists and usage.
- **Approvals.** Permission requests appear with **Allow**, **Always allow** and **Deny**. When the UI is attached to a terminal session, the request shows in both places and the first answer wins.
- **Model and mode.** Pick the model for the next turn and cycle the permission mode.
- **Stop.** Cancel the current turn and its subagents.
- **Settings.** General, Providers (including API keys), Models, Permissions, MCP servers, Control service (browser profiles, `control.toml`), Memory, Agents, Profiles, Interface, Advanced (the raw TOML files) and About (version and updates).
- **Updates.** The UI shows when a newer malac is available and can install it.

The UI follows your system's light or dark setting and has a theme switch. Press <kbd>?</kbd> for its keyboard shortcuts.

### Applying settings

Settings are saved to the configuration files. A standalone `malac web` can apply them right away by rebuilding its runtime, once no agent is running. A UI attached to a terminal session saves them, and the terminal session picks them up when you restart it.

## Options

| Option | Default | Meaning |
|---|---|---|
| `--host <addr>` | `web.host` (`127.0.0.1`) | Bind address |
| `--remote` | `web.remote` (`false`) | Listen on all interfaces and print a LAN URL too |
| `--port <port>` | `web.port` (`7700`) | Port; `0` picks a free one |
| `--token <token>` | random | Use this token. Also read from `MALAC_WEB_TOKEN`. |
| `--open` | off | Open the UI in the default browser |
| `--json-ready` | off | Print one JSON line with `url`, `token` and `urls` once listening |

`malac web` also takes the session options `-m`, `--profile`, `--mode`, `-y`, `--cwd`, `--no-control` and `-v`. From a terminal session, use `--web-port` and `--web-remote`. A terminal session falls back to a free port when the configured one is taken; `malac web` reports an error instead.

## Security

- **Token.** Every API request and the event stream need the per-run token, as a bearer token or a `token` query parameter. The URL printed at start-up includes it.
- **Local by default.** The server binds to `127.0.0.1`. When bound to a loopback address, requests must name a loopback host (`localhost`, `127.0.0.1` or `[::1]`), which blocks DNS rebinding attacks.
- **Remote is plain HTTP.** `--remote` (or `--web-remote`, or `web.remote = true`) listens on every interface and prints a LAN URL. The token is still required, but traffic is not encrypted, and anyone with the URL can control malac. On untrusted networks, use an SSH tunnel or a reverse proxy with TLS instead:

```bash
ssh -L 7700:127.0.0.1:7700 devbox     # then open the printed URL locally
```

## Developing the UI

The UI is a set of static files compiled into the binary. Set `MALAC_WEB_DIR` to a checkout's `web/` directory to serve the files from disk instead, so changes show up on reload without rebuilding:

```bash
MALAC_WEB_DIR=$PWD/web cargo run -p malac -- web --open
```

## VS Code

The [VS Code extension](VS-Code) runs `malac web` and shows this UI in an editor panel.
