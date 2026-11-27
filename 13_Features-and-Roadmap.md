# Features and Roadmap

The complete inventory of what Imza does today and what is planned next.
For day-to-day usage, start with the [user guide](Home).

## Workflow and Review

- Plan, Build, and Review modes
- Interactive diffs
- Generated and manual review comments
- Review → Plan handoff
- Handoff report: a written account of what was planned and how it turned out
- Viewer export: save any open document under `.imza/` and open it in your editor (see [Reading the conversation](03_Workflow#reading-the-reply))
- `/undo`: revert the last file change, one step per press
- Staging and committing from the side panel, with or without a push (see
  [Staging and Committing](03_Workflow#staging-and-committing))
- Structured questions and task tracking
- Prompt queueing and generation interruption
- Sidechat

## Agent Execution

- File reading, editing, and shell execution
- Composable tool execution behind a single permission gate
- Concurrent subagents
- Persistent subagent transcripts
- Configurable subagents
- Web search and page fetching
- Skills and project instructions
- Bundled `imza-docs` skill: the agent answers questions about Imza itself
- `@file` file attachments
- `$skill` skill mentions
- Image and multimodal prompt attachments (see [`@file` attachments](03_Workflow#prompt-syntax-and-autocomplete))
- `imza.fs.copy` / `imza.fs.move` file transfers through the permission gate

## MCP Servers

- Remote MCP servers (HTTP) via the `/mcp` dialog
- Local MCP servers (stdio) that run as child processes
- Curated catalog of popular services, plus custom endpoints
- Browser sign-in (OAuth) for services like Cloudflare, Linear, and Slack,
  with background token renewal
- Live tool updates and automatic reconnection
- Per-server timeouts and `${VAR}` environment references
- Connected servers surfaced in the side panel and to the agent

## Permissions and Control

- Tool approval flows
- Scoped filesystem and skill permissions
- Shell-aware program and subcommand grants
- `/permissions`: manage the persistent grant list in a dialog
- `/auto`: turn approval prompts on or off mid-session

## Models and Context

- OpenAI-compatible APIs
- Anthropic Messages API
- Local OpenAI-compatible servers
- Streaming Markdown and reasoning
- Automatic context compaction
- Repository, context, token, and cost usage information
- `/usage`: spending dashboard with per-model and per-day token and cost
  charts for this session and all saved sessions

## Sessions and Interface

- Persistent local sessions
- Syntax highlighting
- Headless mode
- Automatic transcript saving for one-shot runs (`--ask` / `--exec`) and
  `--output-json`: a machine-readable result record for scripts and CI
- Agent Client Protocol (`--acp`): drive imza from editors and desktop
  assistants over stdio, with live progress and client-answered approvals
- Notification overlay for background activity and errors
- Terminal notifications (OSC 9 / bell)

## What's Next

The next planned piece of work is an extension system. The list above is the
current inventory; this section names only what is actively planned.
