# Quick start

*Add a provider, run a prompt, and start an interactive session.*

This page assumes malac is [installed](Installation).

## 1. Add a provider

If `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` is already set in your environment, you can skip this step: malac has built-in `anthropic` and `openai` providers that read those variables.

Otherwise, add a provider. The key is read from stdin and stored in `~/.malac/credentials.toml`, readable only by you:

```bash
printf '%s' "$OPENAI_API_KEY" | malac provider add openai \
  --base-url https://api.openai.com/v1 --model gpt-5 --api-key-stdin --set-default
```

`--set-default` makes `openai/gpt-5` the default model. Check what you have:

```bash
malac provider list
malac models
```

[Configure a provider](Configure-a-provider) covers Anthropic, gateways and local models.

## 2. Run a prompt

Everything after the options is the prompt. Quotes are optional:

```bash
malac explain how requests are routed in this repo
```

malac starts working right away. In the default `ask` mode, it asks before it edits a file or runs a command. Reading and searching never ask.

To let it work without asking, use autopilot:

```bash
malac -y add a --json flag to the export command and test it
```

> [!WARNING]
> **Autopilot means autopilot**
> With `-y`, the agent runs commands and edits files without asking. Deny rules still apply, but they are pattern matches, not a sandbox. Use it in repositories you can restore. See [Permissions and autopilot](Permissions-and-autopilot).

## 3. Pipe input in

Piped stdin becomes part of the prompt:

```bash
git diff | malac review this change
```

With `-p`, malac answers and exits, which is handy in scripts. See [Plain mode and scripting](Plain-mode-and-scripting).

## 4. Work interactively

```bash
malac              # interactive: reopens your last workspace
malac -n           # a fresh workspace
malac -c           # continue the last session in this directory
malac web --open   # the same sessions in your browser
```

Interactive sessions run in the malac daemon, which starts by itself: quitting leaves the agents working, and `malac` brings you back to them from any folder. A workspace holds tabs, one per project folder; `malac <prompt>` adds a tab for the folder you are in. See [Workspaces, tabs and the daemon](Workspaces-tabs-and-the-daemon).

In a session, type a prompt and press Enter. The full-screen UI has menus (<kbd>F9</kbd>), a model picker (<kbd>F4</kbd>) and help (<kbd>F1</kbd>); see [The terminal UI](The-terminal-UI). Slash commands work in both interfaces:

| Command | What it does |
|---|---|
| `/model` | Show or switch the model |
| `/mode` | Show or change the permission mode |
| `/agents` | Show subagents and what they are doing |
| `/cost` | Token usage and cost of this session |
| `/help` | List every command |

Ctrl+C interrupts the current turn and every subagent it started. See [Slash commands](Slash-commands) for the full list.

## Prompts that look like subcommands

If a prompt starts with a subcommand name, malac still treats it as a prompt when it does not parse as that subcommand: `malac web scraper for the docs` is a prompt. `malac -- <prompt>` always is.

## Next

- [Your first task](Tutorial-1-Your-first-task): a guided bug fix, start to finish.
- [The terminal UI](The-terminal-UI): menus, tabs and keys.
- [Configuration reference](Configuration): every setting.
