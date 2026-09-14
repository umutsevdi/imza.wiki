# Sessions

Every conversation is a session. Sessions persist automatically and can be
restored later, including their mode, todos, title, and workspace.

## What is saved

The conversation (user and assistant turns, tool calls and results),
todos, compacted-context metadata, the session mode (Plan/Build), the
title, and the working directory it belongs to.

Runtime-only state is never saved: permission grants, running subagents,
pending modals, and interrupt state start fresh on restore. Provider
credentials and preferences live in configuration, not in sessions.

## In the TUI

- Exiting Imza saves the session automatically, then lists recent
  sessions.
- `/sessions` opens the session manager: `↑↓` choose, `Enter` load, `d`
  delete (with confirmation), `Esc` close.
- `/new` saves the current session and starts a fresh one.
- Loading is refused while the current session still has pending work —
  finish or interrupt first.
- Loading a session switches to its saved working directory; a workspace
  path that no longer exists falls back to the current directory.

## From the command line

```sh
imza --session ls            # list saved sessions
imza --session <id>          # open a session by ID
imza --session rm <id>       # delete a session
```

The listing shows session ID, save time, and title. Restoring switches to
the session's saved working directory unless you pass a directory
argument. `--session <id>` combines freely with the headless flags — see
[Advanced Features](07_Advanced-Features.md#headless-mode).

## Storage

Sessions live in the platform data directory (see
[Home](Home.md#configuration-file-locations)) behind a cross-process file
lock, so concurrent Imza instances cannot corrupt each other's data. A
background-loaded session index keeps listings fast. Only meaningful
unsaved sessions are written — opening and quitting without prompting does
not litter the list with empty sessions.
