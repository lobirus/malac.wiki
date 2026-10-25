# VS Code

*The malac extension for VS Code embeds the web UI in an editor panel and adds two commands.*

The extension in [`editors/vscode`](https://github.com/lobirus/malac/tree/main/editors/vscode) runs the malac [web UI](Web-UI) in an editor panel, so you can watch agents and their subagents work, answer permission requests and send prompts without leaving VS Code.

## Commands

| Command | What it does |
|---|---|
| **Malac: Open** | Starts `malac web` for the first workspace folder (once per window) and shows the UI in a panel |
| **Malac: Ask About Selection** | Asks a question about the selected code. The prompt includes the file path, the line range and the code. Also in the editor context menu. |
| **Malac: Run in Terminal** | Opens the malac terminal interface in the workspace folder |

The server stops when the window closes.

Under the hood, the extension starts `malac web --port 0 --json-ready --cwd <folder>`, reads the URL and token from the JSON line malac prints, and embeds the page in a webview.

## Settings

| Setting | Default | Meaning |
|---|---|---|
| `malac.path` | `malac` | Path to the malac binary. Set it if `malac` is not on your `PATH`. |
| `malac.extraArgs` | `[]` | Extra arguments for `malac web`, for example `["-y"]` or `["--profile", "fast"]` |

## Install from source

The extension lives in the malac repository. To try it, open `editors/vscode` in VS Code and press <kbd>F5</kbd>, or:

```bash
cd editors/vscode && npm install && npx tsc -p . \
  && code --extensionDevelopmentPath="$PWD" /path/to/project
```

malac itself must be [installed](Installation) and configured with a [provider](Configure-a-provider).
