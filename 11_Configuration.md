# Configuration

Imza's configuration lives in `config.json`. Almost every option can be changed
from the unified Settings modal (`/settings`, with tabs for Preferences,
Permissions, Connections, MCP, Skills, and Subagents), or edited directly with
the `imza --config` command.

The configuration file references the <https://imza.run/config.schema.json>
schema. If the JSON file is invalid, Imza exits immediately with an error code.
Default configuration values are omitted automatically.

## The Data Directory

`config.json` and Imza's runtime data (sessions, input history, update state,
prompt overrides) live in the platform data directory:

- Linux: `$XDG_DATA_HOME/imza/config.json`, or `$HOME/.local/share/imza/config.json` when unset
- macOS: `$HOME/Library/Application Support/imza/config.json`
- Windows: `%APPDATA%\imza\config.json`

## Capabilities

```json
{ "capabilities": { "web": true, "subagents": 8 } }
```

Run-level switches read once at startup. `web: false` disables the agent's
web access for the run (also configurable under **Settings → Preferences**);
`subagents` caps how many concurrent tasks one subagent call may delegate, with
`0` disabling delegation entirely (also configurable under **Settings →
Subagents**; review passes and session titles are unaffected). The `--web` and
`--max-subagents` command-line flags override these values for that process.

## Credentials

API keys and subscription tokens are not stored in `config.json`. They live in
your operating system's keychain: Secret Service on Linux, Keychain on macOS,
Credential Manager on Windows by default.

On a machine with no keychain, Imza keeps secrets inside the configuration file
in plain-text and shows a security warning on each run. To choose plaintext
deliberately and silence the warning, set:
```json
{ "preferences": { "credentials": "plaintext" } }
```

## Update Checks

```json
{ "preferences": { "update_checks": "weekly" } }
```

Installed builds look for a newer release in the background and show a
notice when one is available. `daily` (the default) checks at most once a
day, `weekly` at most once a week, and `off` disables both the check and
the notice. Also configurable under **Settings → Preferences**. `imza --update`
always checks, regardless of this setting.

## Session Retention

```json
{ "preferences": { "trim_frequency": "weekly" } }
```

How long saved sessions and one-shot transcripts are kept: `weekly` (7
days), `monthly` (30, the default), or `never`. Cleaned up in the
background at startup, while always keeping at least the newest 30 regular
sessions regardless of age. Also configurable under **Settings → Preferences**
(**Keep sessions**); see [Sessions](05_Sessions#storage) for what else is
never deleted.

## Sidebar

```json
{ "preferences": { "sidebar": "adaptive" } }
```

Controls the visibility of the left side panel: `adaptive` (the default) shows
it when it has content and hides it while the Plan document or Sidechat is open
on terminals narrower than 130 columns; `always_on` keeps it visible on wide
terminals even when empty; `off` hides it. Also configurable under
**Settings → Preferences** (applies immediately). Press `Ctrl+B` to toggle the
panel mid-session without changing the saved setting.

## Models and Reasoning Effort

```json
{
  "models": {
    "main":       { "provider": "openai", "model": "gpt-5.2", "reasoning_effort": "high" },
    "builder":    { "provider": "openai", "model": "gpt-5.2", "reasoning_effort": "default" },
    "researcher": { "reasoning_effort": "low" },
    "basic":      { "provider": "anthropic", "model": "claude-haiku-4-5" }
  }
}
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `models.main` | object | none | Active model for the conversation. Set it with `/model` and `/variant`. |
| `models.builder` | object | main model | Model for Builder subagents, which edit files. |
| `models.researcher` | object | main model | Model for Research subagents, which are read-only. |
| `models.basic` | object | main model | Model for the one-shot passes: session titles, AI Review, and handoff. |
| `<role>.provider` | string | none | Connection identity, `id` or `id/label`. Must match an entry in `providers`. |
| `<role>.model` | string | none | Model identifier as the provider reports it. Requires `provider`. |
| `<role>.reasoning_effort` | string | per role | `off`, `low`, `default` or `high`. `medium` is accepted as the wire spelling of `default`. For a subagent role, anything else is a configuration error. |

Per-role effort defaults are `default` for builder, `low` for researcher, and
`off` for basic. A role with no `provider` falls back to the main model and
keeps its own effort.

An effort on `models.main` is not checked at startup, so a typo there is
ignored rather than reported. The subagent roles are checked, and a rejected
value fails the load.

See [Connecting a model](02_Connecting-a-Model#reasoning-effort) and
[Subagents](07_Subagents).

## Skill Policies

```json
{
  "skills": {
    "global":  { "code-review": "allow", "unslop": "ask" },
    "projects": { "/home/me/Source/work/secrets-tool": { "deploy-helper": "deny" } }
  }
}
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `skills.global` | object | empty | Skill name to policy, for skills discovered outside the project. |
| `skills.projects` | object | empty | Project root path to its own skill name to policy map. |
| policy | string | `ask` | `allow` activates silently, `ask` opens an approval modal, `deny` hides the skill from the model. |

A project entry overrides the global entry for the same skill name. Keys in
`skills.projects` are matched against the detected project root, so a policy
written on one machine needs the same path to apply on another.

Bundled skills, such as the `imza-docs` manual, ignore this section.

See [Skills and instructions](06_Skills-and-Instructions#policies).

## MCP Servers

```json
{
  "mcp_servers": {
    "github": { "catalog_id": "github", "bearer_token": "${GITHUB_TOKEN}" },
    "docs":   { "url": "https://mcp.example.com/docs", "autoload": true,
                "timeout_secs": 60, "headers": { "x-api-key": "${DOCS_KEY}" } },
    "local":  { "type": "stdio", "command": "npx",
                "args": ["-y", "@modelcontextprotocol/server-filesystem"],
                "env": { "DEBUG": "1" }, "working_directory": "/tmp" }
  }
}
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `type` | string | `http` | `http` connects to an endpoint; `stdio` launches `command` as a child process. Any other value is a configuration error. |
| `catalog_id` | string | none | Entry in the bundled catalog. Its URL and label resolve at use time. |
| `url` | string | none | Endpoint for a custom HTTP server. Plain `http://` is upgraded to `https://`. |
| `command` | string | none | Program to launch for a `stdio` server, looked up on `PATH` and run without a shell. Required when `type` is `stdio`. |
| `args` | array of string | empty | Arguments for `command`, passed verbatim. |
| `env` | object | empty | Extra environment variables for the child process. |
| `working_directory` | string | inherited | Working directory for the child process. |
| `headers` | object | empty | Extra HTTP request headers. A name must be non-empty and contain no colon. |
| `bearer_token` | string | none | Sent as the request bearer token. |
| `enabled` | boolean | `true` | A disabled server never connects and is hidden from the agent. |
| `autoload` | boolean | `false` | Connect at startup. Only an `enabled` server can autoload. |
| `timeout_secs` | integer | `0` | Per-request timeout in seconds. `0` uses the client default of 25 seconds; a negative value is a configuration error. |
| `label` | string | catalog or id | Display name in the `/mcp` list. |
| `description` | string | catalog | Description shown in the `/mcp` list. |
| `oauth` | object | none | Browser sign-in state. Imza writes and refreshes it. |

An `http` entry needs a `url` or a `catalog_id`, and an explicit `url` wins. An
entry with neither is a configuration error.

`url`, `bearer_token`, header names and values, `args`, and `env` values expand
`${NAME}` and `${NAME:-fallback}` from the environment when the connection is
made, so a secret can stay out of the file. Treat `oauth` as Imza-managed state
rather than something to hand-edit.

See [MCP servers](08_MCP-Servers).

## Permission Grants

```json
{
  "allow": {
    "directories": ["/home/me/Source/shared-assets", "scratch"],
    "commands": [
      { "program": "rg" },
      { "program": "git", "subcommand": "push" }
    ]
  }
}
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `allow.directories` | array of string | empty | Directories the agent may read and edit without asking, including everything beneath them. Absolute, or relative to the directory Imza starts in. |
| `allow.commands` | array of object | empty | Shell programs the agent may run without asking. |
| `allow.commands[].program` | string | required | Executable name. Empty is a configuration error. |
| `allow.commands[].subcommand` | string | all | Narrows the grant to one subcommand. Omit it to approve every subcommand. An empty string is a configuration error. |

A grant authorizes exactly what it names. Deletion commands such as `rm` cannot
be granted at all. A `directories` entry that is missing is skipped rather than
failing startup; an empty string is a configuration error.

Only this section persists. Grants you approve in a session live in memory and
are cleared when you switch sessions, change directory, or exit.

See [Permissions](04_Permissions#persistent-grants).

## Instruction Files

```json
{ "instructions": ["CONTRIBUTING.md", "docs/style.md", "/home/me/rules.md"] }
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `instructions` | array of string | empty | Extra Markdown files appended to the system prompt after the project instruction file. |

Paths are relative to the project root, or to the working directory when there
is no project root. An absolute path is used as given. Files load in the listed
order, each capped at 32 KiB. A file that does not exist is skipped, so one
config can name files that only exist on some machines. An empty entry is a
configuration error.

These files are added to the prompt; they do not replace the project
instruction file. You can also add or remove them under **Settings →
Preferences** (**Instruction files**).

See [Skills and instructions](06_Skills-and-Instructions#additional-instruction-files).

## Prompt Fragment Overrides

Imza's built-in prompts can be replaced with your own Markdown files in a
`prompts` directory inside the data directory (see
[The data directory](#the-data-directory)). Each file overrides one prompt
fragment. The fragments are the main system prompt, the subagent prompts,
title generation, history compaction, AI review, the handoff document, the
Review to Plan handoff, and the revise-plan prompt.

Ready-made copies of every default fragment ship in the repository under
[`misc/prompts/`](https://github.com/umutsevdi/imza/tree/main/misc/prompts).
That directory is the current list; copy the ones you want to tweak into your
`prompts/` directory as a starting point.

A blank or missing file falls back to the embedded default, so you can
override just the fragments you care about. Imza picks up the files the
next time it starts.

## Legacy Keys

Older files can still contain these. Imza reads them and rewrites them in the
current spelling on the next save, so prefer the modern key when you edit by
hand.

| Old key | Replacement |
|---|---|
| `providers[].provider_id` | `providers[].id`, used only when `id` is absent |
| `models.reviewer` | `models.basic`, used only when `basic` is absent |

## Full Configuration

```json
{
  "$schema": "https://imza.run/config.schema.json",
  "preferences": { "credentials": "os", "update_checks": "daily", "trim_frequency": "monthly" },
  "capabilities": { "web": true, "subagents": 8 },
  "providers": [
    { "id": "openai" },
    { "id": "custom", "label": "ollama", "endpoint": "http://localhost:11434/v1" }
  ],
  "models": {
    "main":       { "provider": "openai", "model": "gpt-5.2", "reasoning_effort": "high" },
    "builder":    { "reasoning_effort": "default" },
    "researcher": { "provider": "custom/ollama", "model": "qwen3-coder", "reasoning_effort": "low" },
    "basic":      { "reasoning_effort": "off" }
  },
  "skills": {
    "global": { "code-review": "allow" },
    "projects": { "/home/me/Source/work/secrets-tool": { "deploy-helper": "deny" } }
  },
  "mcp_servers": {
    "github": { "catalog_id": "github", "bearer_token": "${GITHUB_TOKEN}", "autoload": true },
    "local":  { "type": "stdio", "command": "npx", "args": ["-y", "some-mcp-server"] }
  },
  "allow": {
    "directories": ["scratch"],
    "commands": [{ "program": "rg" }, { "program": "git", "subcommand": "status" }]
  },
  "instructions": ["CONTRIBUTING.md", "/home/me/rules.md"]
}
```
