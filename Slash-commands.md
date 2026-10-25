# Slash commands

*Commands you can type in an interactive malac session.*

Type a slash command at the prompt of an interactive session. They work the same in the [terminal UI](The-terminal-UI) and the [line mode](Plain-mode-and-scripting).

| Command | Aliases | What it does |
|---|---|---|
| `/model [provider/model]` | | Show the models of every provider, numbered, or switch the model |
| `/model <number>` | | Switch to a model from the last `/model` listing |
| `/mode [ask\|edits\|autopilot]` | | Show or change the permission mode |
| `/agents` | | Show subagents, their status and what they are doing |
| `/compact` | | Summarize the conversation to free context |
| `/clear` | `/new` | Start a new session |
| `/resume [id]` | | List recent sessions, or resume one |
| `/sessions` | | List recent sessions |
| `/cost` | `/usage` | Token usage and cost of this session |
| `/mcp` | | Connected tool servers and their tool counts |
| `/memory` | | Saved memories |
| `/web [remote]` | | Serve the web UI for this session; `remote` serves it to other machines too |
| `/help` | `/?` | List commands |
| `/exit` | `/quit`, `/q` | Quit |

## Notes

- In the full-screen UI, `/model` without an argument opens the model picker, `/resume` without an id and `/sessions` open the session list, `/agents` opens the agents view, and `/help` the key reference. Typing `/` shows matching commands as you type.
- `/model` with a new model applies from the next message. The model picker in the terminal UI and the model menu in the web UI do the same.
- `/mode` changes the mode for the whole session, subagents included. `/mode yolo` and `/mode auto` mean `autopilot`.
- `/cost` prints input, cached and output tokens and the cost: `input 3312 · cached 0 · output 366 · $0.0024`.
- `/web` prints the URL with its token. Once serving, approvals appear in the terminal and the web UI, and the first answer wins.
- `/resume` without an id lists the 10 most recent sessions; `/sessions` lists 20.

## Keys

| Key | Effect |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>C</kbd> | Interrupt the current turn and every subagent it started |
| <kbd>Ctrl</kbd>+<kbd>D</kbd> | Exit (line mode) |

The full-screen UI handles <kbd>Ctrl</kbd>+<kbd>C</kbd> differently: it stops a running turn, clears a prompt with text, and quits when pressed twice on an empty prompt. It has many more keys for its menus, tabs and transcript; see [The terminal UI](The-terminal-UI).
