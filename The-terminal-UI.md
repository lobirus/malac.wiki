# The terminal UI

*malac's full-screen terminal interface, with a menu bar, session tabs, a status footer and a function-key bar.*

(New) The full-screen terminal UI is the default when you run `malac` in a terminal. It is inspired by Midnight Commander and byobu: a menu bar at the top, tabs for sessions, a status line and a function-key bar at the bottom. Everything works from the keyboard, and everything can be clicked.

> [!WARNING]
> **Work in progress**
> The terminal UI is being built right now. The layout below describes what it is designed to do; the precise keybindings may change before the release.

## When it is used

malac starts the full-screen UI when all of these hold:

- stdin and stdout are terminals,
- you did not pass `-p`, `--json` or `--plain`,
- `ui.tui` is `true` (the default),
- `TERM` is set and is not `dumb`.

Otherwise it uses the line-based interface, described in [Plain mode and scripting](Plain-mode-and-scripting). To make the line mode your default:

```toml
# ~/.malac/config.toml
[ui]
tui = false
```

Or for one run: `malac --plain`.

## Layout

A sketch of the screen, from top to bottom:

```text wrap=false
 Session  Model  Mode  Agents  View  Web  Help        menu bar
 1 fix-tests │ 2 docs │ 3 review                     session tabs

 › fix the failing parser tests
 ● read src/parser.rs                                 tool card
 ● bash cargo test parser
   ⎿ test result: FAILED. 3 passed; 1 failed
 ↳ tests · bash cargo test                            subagent card

 lora/smart · ask · 41k · $0.04 · 2 agents · main     status line
 1Help 2Menu … 10Quit                                 function keys
```

### Menu bar

An mc-style header menu with **Session**, **Model**, **Mode**, **Agents**, **View**, **Web** and **Help**. <kbd>F9</kbd> opens it; arrow keys move between menus and items, <kbd>Enter</kbd> picks, <kbd>Esc</kbd> closes. The menus collect what the [slash commands](Slash-commands) do: new and resumed sessions, the model picker, the permission mode, the agent tree, view options and the web UI.

### Session tabs

Each session gets a tab, so you can keep several conversations open side by side.

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>T</kbd> | New session tab |
| <kbd>Alt</kbd>+<kbd>←</kbd> / <kbd>Alt</kbd>+<kbd>→</kbd> | Previous or next tab |
| <kbd>Alt</kbd>+<kbd>1</kbd> … <kbd>Alt</kbd>+<kbd>9</kbd> | Jump to tab 1 to 9 |
| <kbd>Ctrl</kbd>+<kbd>W</kbd> | Close the tab |

### Footer status line

A byobu-style status line, always visible:

| Segment | Shows |
|---|---|
| Model | The session's model, as `provider/model` |
| Mode | `ask`, `edits` or `autopilot` |
| Context | Tokens in the current context |
| Tokens and cost | Usage and cost of the session |
| Agents | Subagents that are running |
| Approvals | Permission requests waiting for you |
| Web | Whether the web UI serves this session |
| Git branch | The branch of the working directory |
| Clock | The time |
| Update | Shown when a newer malac is available or installed |

### Function-key bar

An mc-style bar along the bottom, from <kbd>F1</kbd> Help and <kbd>F2</kbd> Menu to <kbd>F10</kbd> Quit. Every key is also a button you can click.

## Model picker

Choose a model from every configured provider, the same list as `malac models` and `/model`. The choice applies from the next message.

## Permission dialogs

When a tool call needs approval, a dialog shows the tool, a one-line summary (the command, the path or the URL) and which agent asks. Answer with:

- **Allow**: run this call.
- **Always**: allow this program, or this tool, for the rest of the session.
- **Deny**: refuse; the agent is told and tries something else.

See [Permissions and autopilot](Permissions-and-autopilot) for what "always" remembers.

## Tool cards and subagent cards

Each tool call is a card with its summary and the first line of its result. Expand a card to see the full input and output. Subagents get their own cards that stream their steps live; expand one to follow its transcript. The **Agents** menu shows the whole tree, like `/agents`.

## Welcome screen

A new session opens on a welcome screen with a realistic pig. The line mode shows a smaller ASCII pig with the version, the model, the mode and the working directory.

## Mouse and clipboard

The UI captures the mouse so you can click menus, tabs, cards, dialogs and function keys. Capturing the mouse stops the terminal's own text selection, so mouse capture can be toggled off when you want to select text natively.

Copying text from the UI goes through **OSC 52**, the terminal escape sequence for the system clipboard. Ghostty, Kitty, WezTerm and tmux (with clipboard support enabled) handle it; inside tmux, malac wraps the sequence so tmux passes it on.

### tmux and byobu

Inside tmux or byobu, mouse clicks reach the terminal UI only when tmux forwards them:

```bash
# ~/.tmux.conf
set -g mouse on
```

Everything also works from the keyboard without it.

## The line mode

`--plain` (or `ui.tui = false`) gives the line-based interface: streamed output, a `›` prompt with history in `~/.malac/history.txt`, and permission prompts that you answer with a single key. See [Plain mode and scripting](Plain-mode-and-scripting).
