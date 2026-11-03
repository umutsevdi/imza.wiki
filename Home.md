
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
| **[3. The workflow](03_Workflow)** | Plan → Build → Review: the plan document, the chat tab, prompt syntax, the review pane, and the sidechat. |
| **[4. Permissions](04_Permissions)** | Approval prompts, directory & shell grants, unattended runs. |
| **[5. Sessions](05_Sessions)** | Persistence, restoring, deleting chat sessions. |
| **[6. Skills & instructions](06_Skills-and-Instructions)** | `$skills`, project instruction files, skill policies. |
| **[7. Subagents](07_Subagents)** | Delegation to concurrent agents: roles, per-role models, transcripts. |
| **[8. MCP servers](08_MCP-Servers)** | Connect external services: catalog, browser sign-in, custom endpoints, agent tool access. |
| **[9. Headless mode](09_Headless-Mode)** | Run Imza from scripts and CI: `--ask`, `--exec`, pre-approved grants, exit codes. |
| **[10. Configuration](10_Configuration)** | Every option in `config.json`, the data directory, and prompt overrides. |
| **[11. FAQ](11_FAQ)** | Common questions and troubleshooting. |
| **[12. Features & roadmap](12_Features-and-Roadmap)** | The complete feature inventory and planned work. |
| **[13. Why Imza](13_Why-Imza)** | Why the project exists and the direction it takes. |
| **[14. ACP and Editor Integrations](14_ACP-and-Editor-Integrations)** | Run imza through code editors and IDEs over the Agent Client Protocol. |

This wiki explains what Imza does and how to use it; it does not list
every keyboard shortcut or command-line flag, because those change
between releases. Press `/` for the command list, read the footer of the
pane you are in for its keys, and run `imza --help` for the flags. For why
the project exists, see [Why Imza](13_Why-Imza).

## Configuration File Locations

Imza keeps everything it remembers between runs in a single JSON file,
`config.json`, in the platform data directory. Open it with
`imza --config`, which creates it when it is missing.
[Configuration](10_Configuration) documents the path for each platform,
every option in it, and the other files that live beside it.

## Command Line

```
imza [directory] [options]
```

A positional directory selects the working directory. The flags otherwise
group into a few jobs: open a saved session (`--session`), override the model
or reasoning effort for one run (`--model`, `--variant`), pre-approve access
(`--allow-dir`, `--allow-cmd`), and run headless (`--ask`, `--exec`). See
[Headless mode](09_Headless-Mode) for the scripting
workflow and [Permissions](04_Permissions) for grants.

Run `imza --help` for the full list of flags.
