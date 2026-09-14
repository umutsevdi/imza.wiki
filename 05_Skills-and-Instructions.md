# Skills and Instructions

Imza's behavior is shaped by Markdown you control: per-task **skills**
(`$name`) and a project-wide **instruction file**.

## Skills

Skills are reusable instruction bundles.

Skills are discovered during workspace scanning from `SKILL.md` files,
each inside its own named directory:

```
<parent>/<skill-name>/SKILL.md
```

| Scope | Locations |
|---|---|
| Global | `~/.claude/skills`, `~/.codex/skills`, `~/.opencode/skills`, `~/.grok/skills`, `~/.gemini/skills`, `~/.agents/skills`, `~/.cursor/skills`, `~/.openclaw/skills`, and `<config-dir>/agents/skills` |
| Project | the same directory names, inside the project root (e.g. `<project>/.claude/skills`) |

`<config-dir>` is `$XDG_CONFIG_HOME` (or `~/.config`) on Linux,
`~/Library/Application Support` on macOS, `%APPDATA%` on Windows.

The display name is the directory name. A `description:` field in YAML
front matter gives the short text shown in the skills list; the rest of
the file is the instruction body, loaded only on activation. When a skill
name exists in both scopes and no scope is given, the **project** skill
wins.

### Activating a Skill

Two paths, same behavior:

- **You mention it**: type `$name` in the prompt (autocomplete on `$`)
  see [the workflow page](03_Workflow.md).
- **The model requests it** through its `skill` tool, optionally with an
  explicit `project` or `global` scope.

Activation loads the instruction text and appends it to the system prompt
of subsequent turns for the session. Loaded skills clear when you start a
new session or load a different one.

### Policies

Each skill has a policy of **allow**, **ask**, or **deny**:

| Policy | Effect |
|---|---|
| `Allow` | Activates immediately when mentioned or requested. |
| `Ask` | An approval modal appears first (attended runs only). Refusing cancels the load. |
| `Deny` | Excluded; the model is told it is unavailable. |

Skills without an explicit policy default to **ask**. Policies persist in
your configuration. Manage them in `/skills`: `↑↓` rows · `←→`/`Space`
cycle policy · `Enter` save · `Esc` close without saving.

## Project instructions

When Imza opens a project it looks for an agent instruction file at the
project root:

```
AGENTS.md
CLAUDE.md
GEMINI.md
```

The first non-empty file wins (capped in size). Its content becomes part
of the system prompt for every turn in that workspace.

The project root is the enclosing Git repository root, or the working
directory itself when no repository is found. Changing the working
directory rescans instructions, skills, and repository state.
