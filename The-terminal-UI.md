# The terminal UI

*malac's full-screen terminal interface, with a menu bar, session tabs, a sidebar, a status line and a function-key bar.*

(New in 0.1) `malac` opens a full-screen terminal UI in the spirit of Midnight Commander and byobu. It has a menu bar and session tabs at the top, a transcript with an optional sidebar, and a status line and function-key bar at the bottom. Everything works from the keyboard alone, and everything can also be clicked.

Press <kbd>F1</kbd> (or <kbd>?</kbd> on an empty prompt) at any time for the built-in list of keys, mouse actions and commands.

## When it is used

malac starts the full-screen UI when all of these hold:

- stdin and stdout are terminals,
- you did not pass `-p`, `--json` or `--plain`,
- `ui.tui` is `true` (the default),
- `TERM` is set and is not `dumb`.

Otherwise it uses the line-based interface described in [Plain mode and scripting](Plain-mode-and-scripting). To make the line mode your default:

```toml
# ~/.malac/config.toml
[ui]
tui = false
```

Or for one run: `malac --plain`.

While the full-screen UI owns the terminal, log output goes to `~/.malac/malac.log` instead of stderr, so warnings cannot draw over the screen (`MALAC_LOG` still sets the level). When you quit, malac prints how to come back: `resume this session with: malac -r <id>`.

## Layout

```text wrap=false
 Session  Model  Mode  Agents  View  Web  Help │ 1 fix-tests *  2 docs ✓ ×   malac 0.1.2

 › fix the failing parser tests                    │ Agents
 ● read src/parser.rs                              │ * main
 ● bash cargo test parser                          │   * tests
   └ test result: FAILED. 3 passed; 1 failed       │     bash cargo test
 * tests  lora/fast                          12s › │
   └ bash cargo test                               │ Usage
                                                   │ in 41.2k · out 2.1k
 > Ask malac to do something · / for commands · F1 help
 * bash cargo test · 14s │ lora/smart │ ask │ ctx 41% │ $0.04 │ 1 agent │ 14:32
 1Help 2Copy 3Agents 4Model 5Mode 6Tabs 7Resume 8Stop 9Menu 10Quit
```

A sketch, not a screenshot (`*` stands for the animated spinner): the header, the transcript with a tool card and a running subagent card, the sidebar on the right, the prompt, the status line and the function-key bar.

### Header

The menu bar comes first, then one tab per open session, then the version on the right.

Each tab shows its number, a label and a mark: a spinner while it works, `?` while it waits for your approval, `✓` when its last turn finished and `✗` when it failed. When more than one tab is open, the active one has a `×` that closes it. If the tabs do not fit, `‹` and `›` show that there are more around the active one.

### Menu bar

<kbd>F9</kbd>, <kbd>Ctrl</kbd>+<kbd>O</kbd> or <kbd>Alt</kbd>+<kbd>M</kbd> highlights the menu bar; the underlined letter opens a menu (**S**ession, **M**odel, M**o**de, **A**gents, **V**iew, **W**eb, **H**elp). <kbd>←</kbd> and <kbd>→</kbd> move between menus, <kbd>↑</kbd> and <kbd>↓</kbd> between items, <kbd>Enter</kbd> or the item's underlined letter chooses, and <kbd>Esc</kbd>, <kbd>F9</kbd> or <kbd>F10</kbd> closes. With the mouse, click a title; once a menu is open, moving over the other titles opens them.

| Menu | Items |
|---|---|
| Session | New tab (<kbd>Ctrl</kbd>+<kbd>T</kbd>), Rename tab…, Open session… (<kbd>F7</kbd>), Compact conversation, Start over, Close tab (<kbd>Ctrl</kbd>+<kbd>W</kbd>), Quit (<kbd>F10</kbd>) |
| Model | All models… (<kbd>F4</kbd>), then up to 12 configured models, the current one checked |
| Mode | Ask, Edits, Autopilot (the current one checked), Cycle (<kbd>F5</kbd>) |
| Agents | Agents… (<kbd>F3</kbd>), Back to parent (<kbd>Esc</kbd>), Stop (<kbd>F8</kbd>), then the tab's agent tree |
| View | Sidebar (<kbd>Ctrl</kbd>+<kbd>G</kbd>), Mouse (<kbd>Ctrl</kbd>+<kbd>S</kbd>), Thinking, Usage and cost, MCP servers, Memories |
| Web | Serve on this machine, Serve on the network, Copy URL, then the address while it serves |
| Help | Keys and commands (<kbd>F1</kbd>), Check for updates, Install update, the version |

**Start over** begins a new session in the current tab. **Thinking** expands or collapses model reasoning in every transcript. The **Web** menu starts the [web UI](Web-UI) for this session, locally or for other machines, and shows its address (with the token) once it serves.

### Session tabs

Each tab is a session with its own conversation; all tabs share the configuration, the permission mode and the web UI.

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>T</kbd> | New tab |
| <kbd>Ctrl</kbd>+<kbd>W</kbd> | Close the tab. Its session keeps running; reopen it with <kbd>F7</kbd>. The last tab cannot be closed. |
| <kbd>Alt</kbd>+<kbd>←</kbd> / <kbd>Alt</kbd>+<kbd>→</kbd>, <kbd>Ctrl</kbd>+<kbd>PgUp</kbd> / <kbd>Ctrl</kbd>+<kbd>PgDn</kbd> | Previous or next tab |
| <kbd>Alt</kbd>+<kbd>1</kbd> … <kbd>Alt</kbd>+<kbd>9</kbd> | Go to tab 1 to 9 |
| <kbd>F6</kbd> | Tab menu: every tab, New tab, Rename tab…, Close tab |
| <kbd>F7</kbd> | Open a saved session in a tab; type to filter |

Click a tab to switch to it; click its `×` or middle-click it to close it.

A subagent can be opened in a tab of its own (Tab in the agents view, or **Open in a new tab** on its card). Such a tab watches the subagent; prompts go to session tabs.

### Transcript

The transcript streams the conversation as Markdown. Tool calls are cards with a one-line summary and the first line of the result; expand one to see its full input and output, with edits shown as a diff. Model reasoning appears as collapsed thinking cards. Subagents appear as live cards that stream their current step; open one to follow its own transcript, with a breadcrumb above it, and press <kbd>Esc</kbd> to go back to the parent.

<kbd>Tab</kbd> moves the focus from the prompt to the transcript:

| Keys | Action |
|---|---|
| <kbd>↑</kbd> <kbd>↓</kbd> (or <kbd>k</kbd> <kbd>j</kbd>) | Select the previous or next entry |
| <kbd>Home</kbd> <kbd>End</kbd> (or <kbd>g</kbd> <kbd>G</kbd>) | First or last entry |
| <kbd>Enter</kbd> or <kbd>Space</kbd> | Expand a card, or open a subagent |
| <kbd>y</kbd> | Copy the entry |
| <kbd>b</kbd> | Copy its code block |
| <kbd>o</kbd> | Open the selected subagent in a new tab |
| <kbd>Tab</kbd> or <kbd>Esc</kbd> | Back to the prompt; typing also returns there |

<kbd>PgUp</kbd> and <kbd>PgDn</kbd> scroll at any time. On an empty prompt, <kbd>Home</kbd> and <kbd>End</kbd> jump to the top and the bottom.

### Sidebar

<kbd>Ctrl</kbd>+<kbd>G</kbd> shows or hides the sidebar. It appears by itself on terminals at least 120 columns wide and never below 80. It lists the tab's agent tree with each agent's status and current step (click one to open it), the todo list, token usage and cost, the MCP servers, and the web UI address (click to copy).

### Status line

The left side shows the working directory, or while the agent works, what it is doing, for how long, how many prompts are queued, and that <kbd>F8</kbd> stops it. The segments on the right are clickable:

| Segment | Shows | Click |
|---|---|---|
| Model | The model, as `provider/model` | Model picker |
| Mode | `ask`, `edits` or `autopilot` (highlighted) | Cycle the mode |
| Context | `ctx ▰▰▱▱▱ 41%`: the share of the model's context window in use | |
| Tokens and cost | Tokens used by the tab and its subagents, and the cost when the provider reports it | Usage and cost |
| Agents | Subagents that are running | Agents view |
| Approvals | `? 2 waiting` when permission requests are pending | Show them |
| Web | `web` or `web remote` while the web UI serves | Copy the URL |
| Update | `update 0.2.0`, or `restart for 0.2.0` once installed | Update dialog |
| Git branch | The working directory's branch | |
| Clock | The time | |

On narrow terminals, the less important segments are dropped first: the clock, then the branch, the web segment and so on. The mode always stays.

### Function-key bar

Each key is also a button.

| Key | Label | Also | Action |
|---|---|---|---|
| <kbd>F1</kbd> | Help | <kbd>?</kbd> on an empty prompt | Keys, mouse actions and commands |
| <kbd>F2</kbd> | Copy | <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Copy the last answer |
| <kbd>F3</kbd> | Agents | | Agents view: <kbd>Enter</kbd> opens, <kbd>Tab</kbd> opens in a new tab, <kbd>Ctrl</kbd>+<kbd>X</kbd> stops |
| <kbd>F4</kbd> | Model | <kbd>Ctrl</kbd>+<kbd>P</kbd> | Model picker |
| <kbd>F5</kbd> | Mode | <kbd>Shift</kbd>+<kbd>Tab</kbd> | Cycle ask → edits → autopilot |
| <kbd>F6</kbd> | Tabs | | Tab menu |
| <kbd>F7</kbd> | Resume | | Open a saved session |
| <kbd>F8</kbd> | Stop | <kbd>Esc</kbd>, <kbd>Ctrl</kbd>+<kbd>C</kbd> while running | Stop the turn and its subagents, and drop queued prompts |
| <kbd>F9</kbd> | Menu | <kbd>Ctrl</kbd>+<kbd>O</kbd>, <kbd>Alt</kbd>+<kbd>M</kbd> | Menu bar |
| <kbd>F10</kbd> | Quit | <kbd>Ctrl</kbd>+<kbd>D</kbd> on an empty prompt, <kbd>Ctrl</kbd>+<kbd>C</kbd> twice | Quit |

If agents are still working when you quit, malac asks you to press quit again, which stops them and exits.

## Other keys

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>G</kbd> | Show or hide the sidebar |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Turn mouse capture off, to select text with the terminal; again to turn it back on |
| <kbd>Ctrl</kbd>+<kbd>L</kbd> | Redraw the screen |
| <kbd>Esc</kbd> | Back from a subagent's view first; otherwise stop the running turn |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> | Stop while running; clear the prompt when it has text; on an empty prompt, press twice to quit |

## The prompt

| Keys | Action |
|---|---|
| <kbd>Enter</kbd> | Send, or run the highlighted `/command` |
| <kbd>Shift</kbd>+<kbd>Enter</kbd>, <kbd>Alt</kbd>+<kbd>Enter</kbd>, <kbd>Ctrl</kbd>+<kbd>J</kbd> | New line. <kbd>Shift</kbd>+<kbd>Enter</kbd> needs a terminal with the kitty keyboard protocol. |
| <kbd>↑</kbd> <kbd>↓</kbd> | Move between lines, then through the prompt history |
| <kbd>Ctrl</kbd>+<kbd>←</kbd> / <kbd>→</kbd>, <kbd>Alt</kbd>+<kbd>B</kbd> / <kbd>F</kbd> | Word left or right |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> / <kbd>E</kbd>, <kbd>Home</kbd> / <kbd>End</kbd> | Start or end of the line |
| <kbd>Ctrl</kbd>+<kbd>U</kbd> / <kbd>K</kbd> | Delete to the start or the end of the line |
| <kbd>Alt</kbd>+<kbd>Backspace</kbd>, <kbd>Ctrl</kbd>+<kbd>Backspace</kbd> | Delete the word before the cursor (<kbd>Alt</kbd>+<kbd>D</kbd> deletes the next one) |

Typing `/` lists the matching [slash commands](Slash-commands): <kbd>↑</kbd> <kbd>↓</kbd> choose, <kbd>Tab</kbd> completes, <kbd>Enter</kbd> runs, <kbd>Esc</kbd> hides the list. In the full-screen UI, `/model` without an argument opens the model picker and `/resume` or `/sessions` the session list; `/cost`, `/mcp` and `/memory` print into the transcript.

Pasted text, newlines included, goes into the prompt as is. Prompts you send while the agent works are queued and sent in order. The prompt history is shared with the line mode, in `~/.malac/history.txt`.

## Model picker

<kbd>F4</kbd>, <kbd>Ctrl</kbd>+<kbd>P</kbd>, a click on the model in the status line or `/model` opens a list of every model from every provider. malac asks each provider for its models in the background (`asking providers…`); configured models are marked, and providers that cannot be reached show their error. Type to filter, then press <kbd>Enter</kbd>: the tab switches to that model from the next message.

## Permission dialogs

When a tool call needs approval, a dialog shows which agent wants to run which tool, a one-line summary (the command, the path or the URL) and the call's input.

| Keys | Action |
|---|---|
| <kbd>y</kbd> | **Allow** this call |
| <kbd>a</kbd> | **Always**: allow this program, or this tool, for the rest of the session |
| <kbd>n</kbd>, <kbd>Esc</kbd>, <kbd>Ctrl</kbd>+<kbd>C</kbd> | **Deny** |
| <kbd>←</kbd> <kbd>→</kbd> <kbd>Tab</kbd>, then <kbd>Enter</kbd> | Move between the buttons and press one |
| <kbd>d</kbd> | Show the call's full input |
| <kbd>h</kbd> | Hide the dialog; the status line keeps `? 1 waiting`, and a click there brings it back |

Several requests queue up as "Permission 1 of 3". For a moment after a dialog appears, keys are ignored, so a keystroke meant for the prompt cannot answer it by accident. When the web UI is attached and answers first, the dialog disappears. See [Permissions and autopilot](Permissions-and-autopilot) for what "always" remembers.

## Welcome screen

A new tab opens on a welcome screen with a pixel-art pig, drawn with half-block characters (a smaller line-art pig on short terminals). It shows the version, the model (click to pick another), the mode (click to cycle), the working directory, the web UI address while it serves (click to copy), a note when an update is available, a few tips, and the recent sessions in this directory (click one to resume it).

## Mouse

Mouse capture is on by default. You can click:

- the menu titles and items, and the tabs (`×` or a middle click closes one),
- every status line segment and every function key,
- tool and thinking cards, to expand them, and subagent cards, to open them,
- the breadcrumb above a subagent's transcript,
- agents and other entries in the sidebar,
- the recent sessions on the welcome screen,
- rows in the pickers and the buttons in dialogs.

A right click on a transcript entry opens a menu with **Copy**, **Copy code block**, **Expand** (or **Collapse**), and for subagents **Open**, **Open in a new tab** and **Stop**. The wheel scrolls the transcript or the open list, and menu items highlight as you move over them.

<kbd>Ctrl</kbd>+<kbd>S</kbd> (or **View → Mouse**) turns capture off so you can select text with the terminal itself; press it again to turn capture back on.

## Copying

Copy actions (<kbd>F2</kbd>, <kbd>y</kbd>, <kbd>b</kbd>, **Copy URL**, the context menu) go through OSC 52, the terminal escape sequence for the system clipboard, which Ghostty, Kitty, WezTerm and tmux support. Inside tmux, malac also sends the sequence through tmux to the outer terminal when tmux allows passthrough. On a local Mac (not over SSH), it also copies with `pbcopy`, which covers Terminal.app and iTerm2 with their default settings.

## Terminal notes

- **Colors.** malac uses 24-bit color when `COLORTERM` is `truecolor` or `24bit`, and the 256-color palette otherwise, which tmux and screen render faithfully. `NO_COLOR` turns colors off.
- **tmux and byobu.** Clicks reach malac only with `set -g mouse on`, and copying through tmux needs `set -g set-clipboard on`:

  ```bash
  # ~/.tmux.conf
  set -g mouse on
  set -g set-clipboard on
  ```

- **Alt on macOS.** The <kbd>Alt</kbd> shortcuts need the Option key to send Meta: in Terminal.app, **Settings → Profiles → Keyboard → Use Option as Meta key**; in iTerm2, set the Option key to **Esc+** under **Profiles → Keys**.
- **Function keys on Mac keyboards** may need <kbd>Fn</kbd>, unless the keyboard settings use F1, F2 and so on as standard function keys. Every function key also has a keyboard alternative (see the table above) and a button.
- **Shift+Enter** is only distinguishable in terminals that support the kitty keyboard protocol; <kbd>Alt</kbd>+<kbd>Enter</kbd> and <kbd>Ctrl</kbd>+<kbd>J</kbd> work everywhere.
- **Size.** The UI needs at least 20 columns by 8 rows.

## The line mode

`--plain`, `ui.tui = false`, or a `TERM` that is `dumb` or unset gives the line-based interface: streamed output, a `›` prompt with the same history, and permission prompts you answer with a single key. See [Plain mode and scripting](Plain-mode-and-scripting).
