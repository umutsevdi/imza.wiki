# ACP and Editor Integrations

Imza can run inside an editor that supports the Agent Client Protocol
(ACP). The editor starts `imza --acp` as a subprocess and talks to it over
standard input and output. Everything you can do in the terminal works the
same way: prompts, tool calls, approvals, the task list, compaction, and
saved sessions.

## Setup

Add the agent to your editor's settings. In Zed, open `settings.json` and
add an entry under `agent_servers`:

```json
{
  "agent_servers": {
    "imza": {
      "type": "custom",
      "command": "/path/to/imza",
      "args": ["--acp"]
    }
  }
}
```

Open the agent panel and pick imza. The panel shows the slash commands imza
advertises and the session settings below the chat.

## What the editor shows

The editor renders the same information the terminal does, sent as
`session/update` notifications:

- Assistant text and reasoning, streamed as they arrive.
- Tool calls with a status and a title. A Lua run is one tool call titled
  with what it did, for example `Executed · 2 reads · 1 command`.
- The output of a tool call, formatted the same way the terminal viewer
  formats it: the script in a fenced block, markdown output as markdown,
  errors quoted, and file changes as diffs.
- The task list, which is the same list `imza.todo.set` writes.
- Compaction, session title, and context usage.

## Approvals and questions

Imza asks for permission the same way it does in the terminal. The editor
shows the request with three choices where they apply: allow once, allow
for this session, or reject. "Allow for this session" installs a session
grant, exactly like the terminal button.

When the agent calls `imza.ask`, the editor shows a form instead of the
terminal question card. If the editor does not support forms, the question
is dismissed rather than left hanging.

## Sessions

Each editor conversation is a normal Imza session with one difference: it
is marked as created by an editor. The terminal lists only terminal
sessions, and the editor lists only editor sessions, so the two never mix.
Both count toward `/usage`.

The session id the editor receives is the id Imza saves under. That means
you can close the editor, reopen it later, and load the conversation back:
the editor asks for the same id, and Imza replays the transcript into the
panel.

## Modes and models

The session settings let you switch between Plan and Build, pick a model,
and set the reasoning effort. These are the same settings as `/model` and
`/variant` in the terminal, and they apply to the next turn.

## Stopping a turn

The editor's stop button sends `session/cancel`. Imza interrupts the turn
the same way Esc does in the terminal and reports the turn as cancelled.

## Limitations

Some terminal features have no protocol equivalent and stay in the
terminal:

- The plan document, build log, and review pane.
- The side panel and its widgets.
- Provider sign-in. Connect a provider in the terminal with `/connect`
  before starting an editor session.
- MCP server management. Imza uses the servers from its own configuration;
  servers the editor offers at session creation are ignored.
