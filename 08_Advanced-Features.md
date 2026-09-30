# Advanced Features
This page contains workflows and special configurations `imza` allows.

## Configuring Subagent Models

`/subagents` opens the role editor: `↑↓` move between roles, `←→` adjust
the role's reasoning effort (`off low medium high`), `Enter` pick a model
(filterable like `/model`, plus `<Default>` = the main chat model), `Esc`
close. Roles without an explicit model fall back to the main selection.

## Headless Mode

Headless mode runs Imza without the terminal UI. It uses the same core, tools,
providers, and permission logic as the TUI; there is simply no modal front-end
attached.

```sh
imza --ask "summarize the architecture of this repo"

# Restore a session and continue it non-interactively
imza --session my-session-id --exec "finish the TODOs in NOTES.md"
```

`--ask` runs one Plan-mode turn (read-only: no edits, no shell); `--exec`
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
  [Skills](05_Skills-and-Instructions)).
- The interactive question tool is unavailable.
- Headless runs never emit terminal notifications.

### Exit codes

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

See [Permissions](07_Permissions-and-Subagents).

## Prompt Fragment Overrides

Imza's built-in prompts can be replaced with
your own Markdown files in a `prompts` directory inside the platform data
directory (see [Home](Home#configuration-file-locations)):

| File | Overrides |
|---|---|
| `system.md` | The main agent system prompt |
| `subagent.md` | Shared subagent system prompt |
| `subagent_research.md` | Research subagent prompt |
| `subagent_build.md` | Build subagent prompt |
| `title.md` | Session title generation prompt |
| `compaction.md` | History compaction prompt |
| `review.md` | AI review prompt |
| `review_plan.md` | Review → Plan handoff prompt |
| `plan_annotations.md` | Revise-plan prompt (applies the notes you pinned to the plan document) |

Ready-made copies of the default fragments ship in the repository under
[`misc/prompts/`](https://github.com/umutsevdi/imza/tree/main/misc/prompts).
Copy the ones you want to tweak into your `prompts/` directory as a starting
point.

A blank or missing file falls back to the embedded default, so you can
override just the fragments you care about. Imza picks up the files the
next time it starts.
