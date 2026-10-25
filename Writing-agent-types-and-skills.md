# Writing agent types and skills

*Reusable subagent roles, instruction packs for specific tasks, and standing instructions in AGENTS.md.*

Three kinds of Markdown files shape how malac works, without any code:

| File | What it is | Where |
|---|---|---|
| Agent type | A reusable subagent role: instructions, tools, model | `~/.malac/agents/*.md`, `<project>/.malac/agents/*.md` |
| Skill | Instructions for a specific kind of task, read when it applies | `…/skills/<name>/SKILL.md` |
| Instructions | Standing rules for every session | `AGENTS.md`, `MALAC.md` or `CLAUDE.md` |

malac reads them when a tab loads. After changing them, open a new tab for the folder (<kbd>Ctrl</kbd>+<kbd>T</kbd> in the terminal UI) or run `malac daemon restart`.

## Agent types

An agent type is a role the agent can hand work to with `agent_spawn`. Here is the reviewer from the repository's examples:

```markdown
---
name: reviewer
description: Reviews uncommitted changes for bugs, missing tests and unclear code
tools: read, grep, glob, bash
---
You review the uncommitted changes in this repository. Start with `git diff` and
`git status`, then read enough of the surrounding code to judge each change in context.

Report only real problems, most severe first. For each one give the file and line,
what goes wrong and in which situation, and a concrete fix. Skip style preferences the
codebase does not already follow. If the change looks correct, say so in one sentence.

Do not modify any files.
```

Save it as `.malac/agents/reviewer.md` in a project (or `~/.malac/agents/reviewer.md` for all projects).

### Frontmatter

| Key | Required | Meaning |
|---|---|---|
| `name` | no | The type's name. Defaults to the file name without `.md`. |
| `description` | yes, in practice | One line. The agent sees it and uses it to decide when to delegate. |
| `model` | no | Model for this role, as `provider/model`, for example `lora/smart` |
| `tools` | no | Comma-separated tool names. A name ending in `*` matches by prefix, such as `browser_*`. Without it, the role gets every tool. |

Frontmatter is simple `key: value` lines; write `tools` on one line.

The body becomes a **Role** section of the subagent's system prompt, after malac's own instructions.

### How it is used

Agent types are listed (name and description) in the system prompt of every agent that may still delegate. The agent picks one by passing `agent: "reviewer"` to `agent_spawn`, usually when the task matches the description, or when you ask: "have the reviewer look at my changes".

- The subagent's model is the `model` argument of the call, else the type's `model`, else the main model.
- `tools` limits what the role can use. Permission checks still apply on top: a reviewer with `bash` still asks before running commands in `ask` mode.
- A project type with the same name as a user type wins.

### Ideas

- `tester`: runs the test suite, reports failures with the failing assertion and a likely cause. `tools: read, grep, glob, bash`.
- `researcher`: answers questions about the codebase without changing anything. `tools: read, grep, glob, web_fetch`.
- `browser`: drives a web app through the control service. `tools: browser_*, read`.

## Skills

A skill is a folder with a `SKILL.md` file: instructions for one kind of task, plus any files it refers to. Its name and description are listed in the system prompt with the file's path, and the agent reads the file when a task matches.

```markdown
---
name: release-notes
description: Write release notes from the git log since the last tag
---
# Release notes

1. Find the last tag with `git describe --tags --abbrev=0`.
2. Collect commits since then with `git log <tag>..HEAD --oneline`.
3. Group them under Added, Changed and Fixed. Drop merge commits and chores.
4. Write the notes to `CHANGELOG.md` under a new heading with today's date.
```

malac looks for skills in, in this order:

1. `~/.malac/skills/<name>/SKILL.md`
2. `~/.claude/skills/<name>/SKILL.md`
3. `<project>/.malac/skills/<name>/SKILL.md`
4. `<project>/.claude/skills/<name>/SKILL.md`

When two skills have the same `name`, the later one wins, so project skills override yours. `name` defaults to the folder name. Skills written for Claude Code in `.claude/skills` work as they are.

## Instructions: AGENTS.md

Standing instructions go in `AGENTS.md` (or `MALAC.md`, or `CLAUDE.md`). malac reads the first of these it finds in each of:

- `~/.malac/`, for instructions that apply everywhere,
- every directory from the project root down to the working directory.

All of them are added to the system prompt, user-wide first, each marked as coming from the user and taking precedence over malac's defaults. Each file is limited to 30,000 characters.

```markdown
# AGENTS.md

- Run `cargo clippy --all-targets` and `cargo test` before saying a change is done.
- Never edit files under `vendor/`.
- Commit messages: imperative mood, no trailing period.
```

## Choosing between them

| Use | When |
|---|---|
| `AGENTS.md` | A rule that applies to every task in a project |
| A skill | A procedure for one kind of task that the main agent should follow |
| An agent type | Work you want done in a separate context, often in parallel, with its own tools or model |
| [Memory](Memory) | A fact the agent learned and should remember, saved by the agent itself |

The tutorial [Customizing malac](Tutorial-6-Customizing-malac) builds an agent type and a skill step by step.
