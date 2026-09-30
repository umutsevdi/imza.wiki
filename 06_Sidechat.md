# The Sidechat

The Sidechat is a second, read-only chat pane during Build and Review modes. 
`Ctrl+S` toggles it. On the Plan tab the companion pane is the
[plan document](03_Workflow#the-plan-document) instead, and `Ctrl+S`
moves focus between it and the chat.

Use it for quick side questions (*"what does this error mean?", "find
where X is implemented"*) without polluting the main conversation or
spending its context.

![Sidechat open beside the main chat](images/sidechat.png)

## First Prompt Loads the Context

When you send your **first prompt**, sidechat imports a bounded summary of the
main conversation. 

The snapshot is then **fixed**: later main-chat messages are *not*
imported. `Ctrl+R` clears the sidechat: its own history and the imported
context are dropped, and the next prompt loads a fresh snapshot of the
current main conversation.

## What the Sidechat Can Do

It is a real conversation, not a viewer: replies stream with reasoning and
tool-call views, you can queue prompts while it works, recall input
history, and click tool calls to inspect their output; everything the
main chat offers.

Two deliberate restrictions:

- **Plan-pinned.** The sidechat runs in Plan mode: it can read files,
search, fetch web pages, run shell commands, ask you questions, and load
skills, but it never edits or writes files. `Tab` keeps cycling the
*main* pane's mode; nothing moves the sidechat out of Plan.
- **No delegation.** The sidechat has no subagents and no todo list.

For the permission angle (approvals, grants shared with the main
session), see [Permissions](07_Permissions-and-Subagents).

## Persistence and Cost

- Sidechat messages are not stored in session and are erased immediately with
`Ctrl+R`.
- The sidechat header shows its own running usage so you can keep an eye on it.
