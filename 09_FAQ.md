# Frequently Asked Questions

## Getting Started

### Can I use a local model?

Yes. Add a **Custom** provider with a base URL such as
`http://localhost:1234/v1`. Any OpenAI-compatible server works, with no
API key if yours doesn't require one. Imza strips a trailing
`/chat/completions` segment automatically.

## Modes and workflow

### What is the difference between Plan and Build?

Plan offers the model no mutation tools: it can only read, search, ask,
and delegate research. What it can do is produce a
[plan document](03_Workflow#the-plan-document), the contract the
following Build turn (editing, writing, shell, todos, build subagents)
carries out. Permission grants never override mode restrictions.

### Where do I find my previous plans?

Every plan revision is kept for the session. The side panel's **Plans**
widget lists them (the current revision is marked live); clicking a row
opens that revision in a viewer. See
[The plan document](03_Workflow#the-plan-document).

### Why is the Review tab missing?

Review requires Git and a project root. Open Imza inside a Git repository
and it appears.

### My queued message never got sent

Queued messages are sent when the running turn finishes *and* session
state is idle. If an approval modal is waiting, resolve it first. `Esc`
cancels the newest queued message.

## Sessions

### Are my conversations saved?

Yes, automatically on exit and on `/new`, including todos, mode, title,
and workspace. Restore with `/sessions` in the TUI or `imza --session <id>`
from the shell. Permission grants, running agents, and pending modals are
never saved. See [Sessions](04_Sessions).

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
[Permissions](07_Permissions-and-Subagents).

### Can a directory grant make Plan mode edit files?

No. Plan mode simply does not offer edit/write tools to the model, and
grants cannot re-enable a mode-restricted tool.

### How do I run Imza from a script without approval prompts?

Pre-install grants with `--allow-dir` / `--allow-cmd`, and optionally use
`--skip-permissions` to auto-accept remaining ask-decisions for that run.
See [Advanced Features](08_Advanced-Features#headless-mode).

## Skills and instructions

### How do I teach Imza my project's conventions?

Put them in `AGENTS.md` (or `CLAUDE.md`/`GEMINI.md`) at the project root.
For reusable per-task guidance,
create skills (`<dir>/<name>/SKILL.md` under `(.agents|.claude)/skills/` and
friends) and mention them with `$name`. See
[Skills and instructions](05_Skills-and-Instructions).

### My `$skill` mention failed in a script

Headless runs have no approval frontend; a mention whose policy is *ask*
is refused. Set the skill's policy to *allow* via `/skills` first.

## Troubleshooting

### The model list is empty or a connection shows `✗`

Press `F5` (or `Ctrl+R`) in the model picker to re-fetch. Check the API
key and, for custom endpoints, the base URL and that the server is
running. Connection status is shown per connection in `/connect`.

### The app says "No model selected, run /model"

A main turn requires an active model selection. Open `/model` and pick
one (you need at least one connection, use `/connect`).

### Imza found an update, how do I install it?

Run `imza --update`. Checks happen at most once a day and never install
on their own. See [Installation](01_Installation).

### Something looks like a bug

Please [open an issue](https://github.com/umutsevdi/imza/issues) for anything
new.
