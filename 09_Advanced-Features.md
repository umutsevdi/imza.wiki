# Advanced Features

This page covers workflows and configuration that go beyond the default setup.

## Configuring Subagent Models

`/subagents` opens the role editor. Builder and Research take their own
reasoning effort and model; a role without an explicit model falls back to
the main selection. Basic covers the one-shot passes (session titles, AI
Review, and Handoff), which always run without reasoning, so it takes a model
only. The footer shows the keys for the focused control.

## Headless Mode

Headless mode runs Imza without the terminal UI. It uses the same core, tools,
providers, and permission logic as the TUI; there is no modal front-end
attached.

```sh
imza --ask "summarize the architecture of this repo"

# Restore a session and continue it non-interactively
imza --session my-session-id --exec "finish the TODOs in NOTES.md"
```

`--ask` runs one Plan-mode turn (read-only: no edits or writes, shell
limited to read-only commands); `--exec`
runs one Build-mode turn subject to permissions. Final assistant content
goes to **stdout**, diagnostics to **stderr**, and update banners are
suppressed.

### Grant Only What the Task Needs

Because no one is present to approve requests, unresolved approvals are
returned to the model as rejections. Pre-install the permissions the task
requires:

```sh
imza --exec "build the project and summarize the changes" \
  --allow-dir ../shared-assets \
  --allow-cmd "git status" "cmake --build"
```

- `--allow-dir <dir>` grants read access beneath that directory for the
  session.
- `--allow-cmd` accepts a bare program name (grants the whole program,
  every subcommand) or a quoted pair like `"git status"` (grants only that
  pair). Anything else is rejected at startup.

Notes for scripts:

- A `$skill` mention whose policy would ask is refused outright;
  pre-approve such skills in `/skills` (see
  [Skills](06_Skills-and-Instructions)).
- The interactive question tool is unavailable.
- Headless runs never emit terminal notifications.

### Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Provider failure |
| `3` | A required permission could not be presented (unattended) |
| `4` | Tool failure |
| `130` | Interrupted |

```sh
imza --exec "update the changelog for this release" \
    --allow-cmd "git log" "git diff" || {
  code=$?
  [ "$code" -eq 3 ] && echo "missing permissions" \
    || echo "imza failed with $code"
  exit "$code"
}
```

Startup grants go into the same in-memory store as TUI approvals: they
last for the session (or the one-shot run) and are cleared on directory
change or exit. They never override disabled tools or mode restrictions.

See [Permissions](08_Permissions-and-Subagents).

## Prompt Fragment Overrides

Imza's built-in prompts can be replaced with your own Markdown files in a
`prompts` directory inside the platform data directory (see
[Home](Home#configuration-file-locations)). Each file overrides one prompt
fragment: the main system prompt, the subagent prompts, title generation,
history compaction, AI review, the handoff document, the Review → Plan
handoff, and the revise-plan prompt.

Ready-made copies of every default fragment ship in the repository under
[`misc/prompts/`](https://github.com/umutsevdi/imza/tree/main/misc/prompts).
That directory is the current list; copy the ones you want to tweak into your
`prompts/` directory as a starting point.

A blank or missing file falls back to the embedded default, so you can
override just the fragments you care about. Imza picks up the files the
next time it starts.

### Sidebar widgets

Every sidebar widget is shown by default. The optional `sidebar` object hides
individual ones when a flag is `false`; the setting is read once at startup.

```json
{
  "sidebar": {
    "documents": false,
    "review_comments": true,
    "tasks": true,
    "changed_files": true,
    "context": true,
    "permissions": true,
    "update": true
  }
}
```

`documents`, `review_comments`, and `tasks` are always eligible;
`changed_files`, `context`, and `permissions` appear only in wide layouts.
Omitting a key keeps that widget visible. Older configs that used `plans` for
the documents widget still load.

