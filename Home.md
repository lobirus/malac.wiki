# malac

**Multi-Agent Loop for Autonomous Coding.** An autonomous coding agent for the terminal, with a web UI, a VS Code extension, and a control service for the desktop and browser. Written in Rust. (*Malac* is also Hungarian for pig.)

```
$ malac -y calc.py has a bug in add, fix it and verify with a python one-liner
● read calc.py
  ⎿ 1	def add(a, b): (+1 lines)
● edit calc.py
  ⎿ Edited calc.py: (+2 lines)
● bash python3 -c "import calc; assert calc.add(2,3)==5; assert calc.add(-1,1)==0; print('ok')"
  ⎿ ok
Fixed `calc.py:2`: `add` returned `a - b`, now returns `a + b`. Verified with
`python3 -c "..."` → `ok`.
─ lora/default · 3.3k context · 366 out · $0.0024 · 2.2s
```

- **CLI first.** `malac <prompt>` starts working immediately. `malac` alone opens an interactive session.
- **Any provider.** OpenAI-compatible and Anthropic-compatible APIs, several providers at once, per-model settings, profiles. Works with gateways such as LiteLLM, OpenRouter or Together, and with local models through Ollama or vLLM.
- **Autopilot.** `-y` runs without asking for permission. Deny rules still apply.
- **Subagents.** The agent delegates self-contained work to subagents that run in parallel, and you can watch each one live in the terminal, the web UI or the session log.
- **Memory.** Markdown memory files, optionally indexed in Milvus (self-hosted or remote) for semantic recall.
- **Computer and browser control.** `malac-control` is a separate MCP service for screenshots, mouse and keyboard, and Chrome automation with isolated profiles. malac starts it automatically.
- **MCP.** Connect any MCP server over stdio, streamable HTTP or WebSocket.

## Getting started

- [Installation](Installation): release downloads, the install script, Homebrew, building from source
- [Quick start](Quick-start): add a provider and run your first task
- [Command line](Command-line): flags, subcommands and slash commands

## Using malac

- [Permissions](Permissions): ask, edits and autopilot modes, allow and deny rules
- [Subagents](Subagents): delegation, parallel agents and how to watch them
- [Memory](Memory): Markdown memories and the optional Milvus index
- [Computer and browser control](Computer-and-browser-control): `malac-control`, browser profiles, macOS permissions
- [Web UI and VS Code](Web-UI-and-VS-Code)
- [Updating](Updating)
- [Using an LLM gateway](Using-an-LLM-gateway)

## Reference

- [Configuration](Configuration): every setting, plus configuring malac by asking it
- [Things to know](Things-to-know)

## Project

- [Architecture](Architecture)
- [Development](Development)
- [Releasing](Releasing)

Source code: https://github.com/lobirus/malac
