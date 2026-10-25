# malac

**Multi-Agent Loop for Autonomous Coding.** An autonomous coding agent for the terminal, with a web UI, a VS Code extension, and a control service for the desktop and browser. Written in Rust. (*Malac* is also Hungarian for pig.)

Source code and releases: https://github.com/lobirus/malac

Created by [lobirus](https://github.com/lobirus) and released under the MIT license.

## Why malac

malac is opinionated: it is built around its author's workflow and changes whenever that workflow does, to make everyday work faster and more comfortable. It is open source so anyone can use it without wondering what runs under the hood, and it is shared as is rather than run as a community project. The name is Hungarian for pig, and it is quick to type: five letters, three of them on the home row.

## Getting started

- [Introduction](Introduction): What malac is, what it can do, and where to start.
- [Installation](Installation): Install malac with the install script, Homebrew, a release archive or the macOS installer, or build it from source.
- [Quick start](Quick-start): Add a provider, run a prompt, and start an interactive session.
- [Configure a provider](Configure-a-provider): Connect malac to OpenAI, Anthropic, an LLM gateway or a local model, and pick the default model.

## Tutorials

- [Tutorials](Tutorials): Hands-on, step-by-step walkthroughs of malac, from a first bug fix to unattended runs.
- [Tutorial 1: Your first task](Tutorial-1-Your-first-task): Install malac, add a provider, have it fix a bug, and review what it did.
- [Tutorial 2: Delegating to subagents](Tutorial-2-Delegating-to-subagents): Run a read-only research task and a refactor in parallel, and watch the agent tree in the terminal and the web UI.
- [Tutorial 3: Automating a browser](Tutorial-3-Automating-a-browser): Set up the control service and a browser profile, log in once, and let malac scrape a site that needs the login.
- [Tutorial 4: Long-term memory with Milvus](Tutorial-4-Long-term-memory-with-Milvus): Run Milvus in Docker, configure embeddings, and watch malac save and recall memories across sessions.
- [Tutorial 5: Running malac unattended](Tutorial-5-Running-malac-unattended): Use autopilot with deny rules, run malac in CI with JSON output, and review the session afterwards.
- [Tutorial 6: Customizing malac](Tutorial-6-Customizing-malac): Write an agent type and a skill, connect MCP servers, and change settings by asking malac.

## Using malac

- [Workspaces, tabs and the daemon](Workspaces-tabs-and-the-daemon): How malac keeps your work in a per-user daemon, organised as workspaces of tabs, so agents outlive the terminal and every client shares them.
- [The terminal UI](The-terminal-UI): malac's full-screen terminal interface, with a menu bar, workspace tabs, agents per tab, a status line and a function-key bar.
- [Plain mode and scripting](Plain-mode-and-scripting): The line-based interface, one-shot prompts with -p, piping stdin, and JSON output for scripts and CI.
- [Sessions](Sessions): Where malac keeps transcripts, how to continue and resume sessions, and how compaction works.
- [Jobs](Jobs): Background processes that agents start, such as dev servers and watchers, and how to watch and stop them.
- [Permissions and autopilot](Permissions-and-autopilot): Permission modes, allow and deny rules, and what autopilot does and does not protect you from.
- [Subagents](Subagents): How malac delegates work to subagents that run in parallel, and how to watch and steer them.
- [Memory](Memory): Long-term memory as Markdown files, with optional semantic search and automatic recall through Milvus.
- [Computer and browser control](Computer-and-browser-control): malac-control exposes the desktop and Chrome as MCP tools, with isolated browser profiles.
- [Web UI](Web-UI): The daemon's web UI - workspaces, tabs, agents, jobs, approvals and every setting, in the browser.
- [VS Code](VS-Code): The malac extension for VS Code and compatible editors embeds the web UI in an editor panel and adds two commands.
- [MCP servers](MCP-servers): Connect Model Context Protocol servers over stdio, streamable HTTP or WebSocket.
- [Configure malac by asking](Configure-malac-by-asking): malac can inspect and change its own configuration, store API keys and install updates when you ask.
- [Updating](Updating): How malac checks for and installs new releases without interrupting running agents.

## Reference

- [CLI](CLI): Every malac and malac-control command, flag and subcommand.
- [Slash commands](Slash-commands): Commands you can type in an interactive malac session.
- [Configuration](Configuration): Every malac configuration key, with its type, default and meaning.
- [Tools](Tools): The built-in tools malac's agents use, their arguments and their permission kinds.
- [Control service tools](Control-service-tools): The computer_* and browser_* tools served by malac-control.
- [JSON events](JSON-events): The event stream printed by malac --json, one JSON object per line.
- [Protocol](Protocol): A summary of the malac daemon's WebSocket and HTTP API, for people writing clients.
- [Environment variables](Environment-variables): Environment variables read by malac, malac-control and the install script.

## Guides

- [Using an LLM gateway](Using-an-LLM-gateway): Use a LiteLLM-style gateway with malac, through the OpenAI or the Anthropic wire format.
- [Running models locally](Running-models-locally): Use malac with local models through Ollama or vLLM, including local embeddings for memory.
- [Vector memory with Milvus](Vector-memory-with-Milvus): Set up semantic memory search and automatic recall with a local Milvus in Docker or with Zilliz Cloud.
- [Controlling a remote machine](Controlling-a-remote-machine): Run malac-control on a remote machine with a desktop and connect malac to it, to test GUIs and websites there.
- [Writing agent types and skills](Writing-agent-types-and-skills): Reusable subagent roles, instruction packs for specific tasks, and standing instructions in AGENTS.md.
- [Security model](Security-model): What protects you when malac runs commands, opens a web UI, or works in a repository you just cloned, and what does not.
- [Things to know](Things-to-know): Practical notes and frequently asked questions about malac.

## Project

- [Architecture](Architecture): How malac's crates, runtime, agents, events, providers and services fit together.
- [Contributing](Contributing): Build malac from source, run the tests, and work on the web UI, the VS Code extension and these docs.
- [Releasing](Releasing): How malac releases are tagged, built, signed and published.
