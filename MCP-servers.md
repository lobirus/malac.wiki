# MCP servers

*Connect Model Context Protocol servers over stdio, streamable HTTP or WebSocket.*

malac can use tools from any [Model Context Protocol](https://modelcontextprotocol.io) server. Each server is a `[mcp.<name>]` table in your configuration. malac connects to all enabled servers when a tab loads (or when a run in its own process starts), and their tools join the built-in ones. In the daemon, identical servers are started once and shared by the tabs that use them.

## Configure a server

```toml
# A local server over stdio
[mcp.files]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "${HOME}/notes"]
env = { DEBUG = "0" }

# A remote server over streamable HTTP
[mcp.github]
url = "https://api.githubcopilot.com/mcp/"
headers = { Authorization = "Bearer ${GITHUB_TOKEN}" }

# A server over WebSocket, with a bearer token from the environment
[mcp.tools]
url = "wss://tools.example.com/mcp"
token_env = "TOOLS_TOKEN"
```

The transport follows from the keys:

| Keys | Transport |
|---|---|
| `command` (+ `args`, `env`) | stdio: malac starts the process |
| `url` starting with `http://` or `https://` | streamable HTTP |
| `url` starting with `ws://` or `wss://` | WebSocket |

| Key | Type | Default | Meaning |
|---|---|---|---|
| `command` | string | none | Program to start for a stdio server |
| `args` | array of strings | `[]` | Its arguments |
| `env` | table | `{}` | Extra environment variables for it |
| `url` | string | none | Endpoint of a remote server |
| `headers` | table | `{}` | Extra HTTP headers |
| `token_env` | string | none | Variable whose value is sent as a bearer token |
| `enabled` | bool | `true` | Set `false` to keep the entry but not connect |
| `prefix` | bool | `true` | Name tools `<server>__<tool>` |

`${VAR}` is expanded from the environment in `command`, `args`, `env` and `headers`.

## Tool names and permissions

With `prefix = true` (the default), tools are named `<server>__<tool>`, for example `github__create_issue`. Names are limited to letters, digits, `_` and `-`, as provider APIs require; other characters become `_`.

Tools that the server marks as read-only are Safe and never ask. All other MCP tools are Execute tools: they ask in `ask` and `edits` mode. Allow a whole server with a tool-name rule:

```toml
[permissions]
allow = ["github__*"]
deny = ["github__delete_*"]
```

MCP tools have no argument key, so only rules without parentheses match them.

If a server sends instructions when it connects, they are added to the system prompt.

## Check connections

```bash
malac mcp
```

```text
● github (41 tools)
✗ files
  <why it could not connect>
```

The command lists each server with its tool count or its error, then the names of all MCP tools. In a session, `/mcp` shows the same status. Servers that fail do not stop malac; it warns on stderr (the terminal UI lists them itself) and carries on without them.

## The control service

malac's own [computer and browser control](Computer-and-browser-control) is an MCP server too, connected as `control` with `prefix = false`. Defining your own `[mcp.control]` replaces it.

## Project configuration

A project's `.malac/config.toml` cannot add MCP servers unless you set `trust_project_config = true` in your user config, because a server is a program malac would start. See [Security model](Security-model).
