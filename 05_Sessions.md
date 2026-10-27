# Sessions

Every conversation is a session; sessions persist automatically and can be
restored later.

## What Is Saved

The conversation (user and assistant turns, tool calls and results),
todos, every revision of the session's
[plan document](03_Workflow#the-plan-document), compacted-context
metadata, the session mode (Plan/Build), the title, the usage totals
and the per-request usage log each turn records, and the working
directory it belongs to.

Runtime-only state is never saved: permission grants, the `/undo` history,
running subagents, pending modals, and interrupt state start fresh on
restore. Provider
credentials and preferences live in configuration, not in sessions.

## In the TUI

- Exiting Imza saves the session automatically, then lists recent
  sessions.
- `/sessions` opens the session manager: `↑↓` choose, `Enter` load, `DEL`
  delete (with confirmation), `Esc` close.
- `/new` saves the current session and starts a fresh one.
- `/cd <path>` switches the working directory mid-session; see
  [Workflow](03_Workflow#prompt-syntax-and-autocomplete).
- Loading is refused while the current session still has pending work. Finish or interrupt first.
- Loading a session switches to its saved working directory; a workspace
  path that no longer exists falls back to the current directory.

## From the Command Line

```sh
imza --session ls            # list saved sessions
imza --session <id>          # open a session by ID
imza --session rm <id>       # delete a session
```

Restoring switches to the session's saved working directory unless you
pass a directory argument. `--session <id>` combines freely with the
headless flags.

See [Headless mode](09_Headless-Mode).

## Storage

Sessions live in the platform data directory (see
[Configuration](10_Configuration#the-data-directory)) behind a cross-process file
lock, so concurrent Imza instances cannot corrupt each other's data. A
background-loaded session index keeps listings fast. Only meaningful
unsaved sessions are written.

## Analytics

`/usage` opens a spending dashboard: a per-day chart of tokens by model,
per-model tables, and totals, for this session alone or for all saved
sessions combined. The `Session` and `Total` tabs switch between them.

