
![Layout](images/layout-new.png)

Welcome to the Imza user wiki. Imza is a terminal-based coding agent: open
it in a project directory, connect any OpenAI-compatible or
Anthropic-compatible model, and describe the outcome you want. Imza reads
your project instructions, gathers context, asks questions when needed, and
works through the task with visible reasoning, tool calls, diffs, and
approval prompts.

| | |
|---|---|
| **[1. Installation](01_Installation)** | Get a binary, build from source, first launch, updates. |
| **[2. Connecting a model](02_Connecting-a-Model)** | Providers, API keys, subscriptions, local models, model & reasoning selection. |
| **[3. The workflow](03_Workflow)** | Plan → Build → Review: the plan document, the chat tab, prompt syntax, and the review pane. |
| **[4. MCP servers](04_MCP-Servers)** | Connect external services: catalog, browser sign-in, custom endpoints, agent tool access. |
| **[5. Sessions](05_Sessions)** | Persistence, restoring, deleting chat sessions. |
| **[6. Skills & instructions](06_Skills-and-Instructions)** | `$skills`, project instruction files, skill policies. |
| **[7. Sidechat](07_Sidechat)** | A second Plan-pinned chat beside Build and Review: `Ctrl+S`, lazy context snapshot, no persistence. |
| **[8. Permissions & subagents](08_Permissions-and-Subagents)** | Approval prompts, directory & shell grants, delegation. |
| **[9. Advanced Features](09_Advanced-Features)** | Headless mode, per-role subagent models, prompt overrides. |
| **[10. FAQ](10_FAQ)** | Common questions and troubleshooting. |
| **[11. Features & roadmap](11_Features-and-Roadmap)** | The complete feature inventory and planned work. |
| **[12. Why Imza](12_Why-Imza)** | Why the project exists and the direction it takes. |

This wiki explains what Imza does and why. It does not list every keyboard
shortcut or command-line flag, because those change between releases. Press
`/` for the command list, read the footer of the pane you are in for its
keys, and run `imza --help` for the flags.

## Configuration File Locations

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

## Command Line

```
imza [directory] [options]
```

A positional directory selects the working directory. The flags otherwise
group into a few jobs: open a saved session (`--session`), override the model
or reasoning effort for one run (`--model`, `--variant`), pre-approve access
(`--allow-dir`, `--allow-cmd`), and run headless (`--ask`, `--exec`). See
[Advanced Features](09_Advanced-Features#headless-mode) for the headless
workflow and [Permissions](08_Permissions-and-Subagents) for grants.

Run `imza --help` for the full list of flags.
