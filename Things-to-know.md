# Things to know

*Practical notes and frequently asked questions about malac.*

## Before you rely on it

**malac is early software.** It is at 0.1. macOS is the primary platform, Linux works, and Windows is untested. Expect rough edges and breaking configuration changes before 1.0.

**Autopilot means autopilot.** With `-y`, the agent runs commands and edits files without asking. Deny rules still apply, but they are pattern matches, not a sandbox. Use it in repositories you can restore. See [Permissions and autopilot](Permissions-and-autopilot).

**Project config is restricted.** A repository's `.malac/config.toml` cannot set the mode, providers, MCP servers, control service, permissions, memory, web UI, update settings or profiles unless you set `trust_project_config = true`. Cloning a repository is never enough to make malac run its commands. See [Security model](Security-model).

**Your data stays local.** Transcripts are JSONL files in `~/.malac/sessions` and memories are Markdown files, both readable and deletable. Anything you paste into a prompt, including an API key, ends up in that session's transcript. Prefer `api_key_env` or `malac provider add --api-key-stdin`.

**Desktop control needs macOS permissions.** macOS grants Screen Recording and Accessibility to the app that started `malac-control`, usually your terminal. Grant both to the terminal you use, or run `malac-control serve` in one that has them; malac connects to it automatically.

**Browsers run in their own profiles.** Each malac browser profile is a separate Chrome data directory under `~/.malac/browser`. Chrome does not allow remote control of your everyday profile, so log in once inside the malac profile, or use `clone_from` to copy an existing profile.

**The web UI is local unless you say otherwise.** It needs the per-run token in the URL. `--web-remote` listens on your network over plain HTTP; use an SSH tunnel or a TLS proxy outside trusted networks.

**Updating is safe while agents run.** Binaries are replaced with an atomic rename. Running sessions keep their version until you restart them.

**Models without vision** get screenshots described by `vision_model` when you mark them `vision = false`.

**Inside tmux or byobu**, mouse clicks reach the terminal UI only with `set -g mouse on`, and copying needs `set -g set-clipboard on`. Everything also works from the keyboard.

**Alt shortcuts on macOS** need the Option key to send Meta (a setting in Terminal.app and iTerm2), and the function keys may need <kbd>Fn</kbd>. See [Terminal notes](The-terminal-UI#terminal-notes).

## Questions

### Which models work best?

Any model with reliable tool calling. malac sends the same tools to every model, so stronger models make better decisions about when to read, edit, test and delegate. Use a cheaper `small_model` for compaction summaries, and cheaper models for mechanical subagent work.

### Does malac work without an internet connection?

Yes, with a [local model](Running-models-locally) and local embeddings. Update checks fail quietly when offline; turn them off with `update.check = false`.

### Why does it say `no model configured`?

No provider has a usable model. Set `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`, or run `malac provider add … --set-default`. See [Configure a provider](Configure-a-provider).

### My prompt starts with "web" (or "memory", "config", …) and malac ran a subcommand.

A prompt is only taken as a subcommand when it parses as one. `malac web scraper for the docs` is a prompt, but `malac web --open` is the web UI. To be sure, write `malac -- <prompt>`.

### Calls are denied and nobody asked me.

malac had no terminal to ask: stdin was not a terminal (a pipe, CI, an IDE task) and no web UI was attached. Use `-y` with deny rules, or allow rules for exactly what the job needs. See [Running malac unattended](Tutorial-5-Running-malac-unattended).

### A command was allowed in the past, why does it ask again?

"Always" lasts for one session. Make it permanent with an allow rule in `~/.malac/config.toml`, or ask malac: "allow cargo commands without asking".

### Where are my settings?

```bash
malac config path    # where the files are
malac config show    # the merged result, defaults included
```

### Why did malac ignore a key in my project's `.malac/config.toml`?

The key is one a project may not set (`mode`, `providers`, `mcp`, `control`, `permissions`, `memory`, `web`, `update`). Move it to `~/.malac/config.toml`. The warning names the key and the file.

### How do I see what a subagent did?

In the terminal UI, <kbd>F3</kbd> (or `/agents`) opens the agents view, and every subagent card opens its transcript; in the line mode, `/agents` prints the tree; in the web UI, click it in the agent tree; afterwards, `malac sessions show <id>` prints a session with all of its subagents.

### The conversation got long. Do I need to start over?

No. malac compacts automatically at 80% of the model's context window, and `/compact` does it on demand. Set `context_window` for your model if it is not 200,000 tokens.

### How do I uninstall malac?

Delete the two binaries (`malac` and `malac-control`, in `~/.local/bin` by default, or `brew uninstall malac`), and `~/.malac` if you want to remove configuration, sessions, memories and browser profiles too. Project files live in each repository's `.malac/` directory.
