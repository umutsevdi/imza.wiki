# Frequently asked questions

## Getting started

### Imza started but I see a Connections dialog — what do I do?

No provider is configured yet. Pick a provider (or **Custom** for any
OpenAI-compatible endpoint, e.g. a local server), paste your API key,
press **Test**, then **Save**. After that `/model` chooses which model to
use. See [Connecting a model](02_Connecting-a-Model.md).

### Can I use a local model?

Yes. Add a **Custom** provider with a base URL such as
`http://localhost:1234/v1` — any OpenAI-compatible server works, with no
API key if yours doesn't require one. Imza strips a trailing
`/chat/completions` segment automatically.

## Modes and workflow

### What is the difference between Plan and Build?

Plan offers the model no mutation tools — it can only read, search, ask,
and delegate research. Build enables editing, writing, shell, todos, and
build subagents. Permission grants never override mode restrictions. See
[The workflow](03_Workflow.md).

### Why is the Review tab missing?

Review requires Git and a project root. Open Imza inside a Git repository
and it appears.

### My queued message never got sent

Queued messages are sent when the running turn finishes *and* session
state is idle. If an approval modal is waiting, resolve it first. `Esc`
cancels the newest queued message.

## Sessions

### Are my conversations saved?

Yes — automatically on exit and on `/new`, including todos, mode, title,
and workspace. Restore with `/sessions` in the TUI or `imza --session <id>`
from the shell. Permission grants, running agents, and pending modals are
never saved. See [Sessions](04_Sessions.md).

### Why can't I load a session right now?

Loading is refused while the current session still has pending work.
Finish or interrupt the running turn (`Esc`) first.

## Models and cost

### The status line shows no cost / no percentage for my model

Cost and context-percentage need known pricing (and a known context
limit) for the model. Custom/local models without a catalog entry show
raw token counts instead. Missing pricing also quietly disables automatic
context compaction, since the trigger needs a known context limit.

### A provider request failed with a rate limit

Rate-limited requests are retried automatically (at most twice) with a
visible countdown, honoring the provider's retry hint. Other failures end
the turn with a diagnostic.

## Permissions

### Why does Imza ask again for something I already approved?

Grants are scoped to the current chat session and working directory; they
are cleared when you switch sessions, change directory, or exit. Also,
some shell constructs (output redirection, dynamic syntax) can never
produce reusable grants and ask every time. See
[Permissions](06_Permissions-and-Subagents.md).

### Can a directory grant make Plan mode edit files?

No. Plan mode simply does not offer edit/write tools to the model, and
grants cannot re-enable a mode-restricted tool.

### How do I run Imza from a script without approval prompts?

Pre-install grants with `--allow-dir` / `--allow-cmd`, and optionally use
`--skip-permissions` to auto-accept remaining ask-decisions for that run.
See [Advanced Features](07_Advanced-Features.md#headless-mode).

## Skills and instructions

### How do I teach Imza my project's conventions?

Put them in `AGENTS.md` (or `CLAUDE.md`/`GEMINI.md`) at the project root —
it is included in every system prompt. For reusable per-task guidance,
create skills (`<dir>/<name>/SKILL.md` under `.claude/skills/` and
friends) and mention them with `$name`. See
[Skills and instructions](05_Skills-and-Instructions.md).

### My `$skill` mention failed in a script

Headless runs have no approval frontend; a mention whose policy is *ask*
is refused. Set the skill's policy to *allow* via `/skills` first.

## Troubleshooting

### The model list is empty or a connection shows `✗`

Press `F5` (or `Ctrl+R`) in the model picker to re-fetch. Check the API
key and, for custom endpoints, the base URL and that the server is
running. Connection status is shown per connection in `/connect`.

### The app says "No model selected — run /model"

A main turn requires an active model selection. Open `/model` and pick
one (you need at least one connection — `/connect`).

### Imza found an update — how do I install it?

Run `imza --update`. Checks happen at most once a day and never install
on their own. See [Installation](01_Installation.md).

### Something looks like a bug

Confirmed open defects are tracked in
[`docs/8_BUGS.md`](../docs/8_BUGS.md); please
[open an issue](https://github.com/umutsevdi/imza/issues) for anything
new.
