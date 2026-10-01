
![Layout](images/layout-new.png)

Welcome to the Imza user wiki. Imza is a terminal-based coding agent: open
it in a project directory, connect any OpenAI-compatible or
Anthropic-compatible model, and describe the outcome you want. Imza reads
your project instructions, gathers context, asks questions when needed, and
works through the task with visible reasoning, tool calls, diffs, and
approval prompts.

| | |
|---|---|
| **[10. Features & roadmap](10_Features-and-Roadmap)** | The complete feature inventory and planned work. |
| **[1. Installation](01_Installation)** | Get a binary, build from source, first launch, updates. |
| **[2. Connecting a model](02_Connecting-a-Model)** | Providers, API keys, subscriptions, local models, model & reasoning selection. |
| **[3. The workflow](03_Workflow)** | Plan → Build → Review: the plan document, the chat tab, prompt syntax, and the review pane. |
| **[4. Sessions](04_Sessions)** | Persistence, restoring, deleting chat sessions. |
| **[5. Skills & instructions](05_Skills-and-Instructions)** | `$skills`, project instruction files, skill policies. |
| **[6. Sidechat](06_Sidechat)** | A second Plan-pinned chat beside Build and Review: `Ctrl+S`, lazy context snapshot, no persistence. |
| **[7. Permissions & subagents](07_Permissions-and-Subagents)** | Approval prompts, directory & shell grants, delegation. |
| **[8. Advanced Features](08_Advanced-Features)** | Headless mode, per-role subagent models, prompt overrides. |
| **[9. FAQ](09_FAQ)** | Common questions and troubleshooting. |

## Configuration file locations

Configuration is a JSON file named `config.json` in the platform data
directory, resolved at runtime:

- **Linux**: `$XDG_DATA_HOME/imza/config.json` when `$XDG_DATA_HOME` is set,
  otherwise `$HOME/.local/share/imza/config.json`.
- **macOS**: `$HOME/Library/Application Support/imza/config.json`.
- **Windows**: `%APPDATA%\imza\config.json`.

Files that live beside it:

| File | Purpose |
|---|---|
| `presets.json` | Cached model catalog. |
| `input-history.json` | Last 100 submitted prompts. |
| `update.json` | Cached update-check results. |
| `sessions/` | Saved sessions. |
| `prompts/` | Optional Markdown prompt overrides. |

`$XDG_CONFIG_HOME` is only used for discovering project instruction files
(`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`) and project skills.

Edit the config file directly with `imza --config` (opens it in `$VISUAL` or
`$EDITOR`).

## Command line reference

```
imza [directory] [options]
```

A positional directory argument selects the working directory (it must
exist).

| Option | Description |
|---|---|
| `-c`, `--config` | Open the configuration file in `$VISUAL` or `$EDITOR` (creating it first if missing). |
| `-s`, `--session <id>\|ls\|rm <id>` | Open a saved session by ID, list sessions, or delete one. See [Sessions](04_Sessions). |
| `-M`, `--model <model>` | Override the active model for this run (requires an existing connection). |
| `-V`, `--variant <off\|low\|default\|high>` | Override the reasoning effort for this run. |
| `-W`, `--web <bool>` | Enable or disable the web tool family (default `true`). |
| `-S`, `--shell <bool>` | Enable or disable the shell tool (default `true`). |
| `-D`, `--allow-dir <directory>` | Install a startup directory grant; may be repeated. |
| `-C`, `--allow-cmd <command>` | Install a startup shell grant; may be repeated (see [Advanced Features](08_Advanced-Features#headless-mode)). |
| `--skip-permissions` | Automatically allow permission prompts for this process. |
| `-a`, `--ask <query>` | Run a one-shot read-only **Plan** query and exit. See [Advanced Features](08_Advanced-Features#headless-mode). |
| `-e`, `--exec <query>` | Run a one-shot **Build** task and exit. See [Advanced Features](08_Advanced-Features#headless-mode). |
| `--update` | Check for, download, and install the latest release. |
| `-v`, `--version` | Print the version. |

`--ask` and `--exec` are mutually exclusive, but each combines freely with
`--session`, `--model`, `--variant`, the grant flags, and a directory.
