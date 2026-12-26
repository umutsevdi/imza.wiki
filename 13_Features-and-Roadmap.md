# Features and Roadmap

The complete inventory of what Imza does today and what is planned next.
For day-to-day usage, start with the [user guide](Home).

## Workflow and Review

- [Plan, Build, and Review modes](03_Workflow)
- [Plan document](03_Workflow#the-plan-document) with block annotations and revision history
- Interactive diffs, generated and manual review comments, and Review → Plan handoff
- [Handoff report](03_Workflow#handoff-report): a written account of what was planned and how it turned out
- Viewer export: save any open document under `.imza/` and open it in your editor (see [Reading the conversation](03_Workflow#reading-the-reply))
- [`/undo`](03_Workflow#undoing-a-change): revert the last file change, one step per press
- [Staging and committing](03_Workflow#staging-and-committing) from the side panel, with or without a push
- Structured questions and task tracking
- Prompt queueing and generation interruption
- [Sidechat](03_Workflow#the-sidechat) for side questions without polluting main context

## Agent Execution

- File reading, editing, and shell execution in a sandboxed Lua runtime behind a single permission gate
- [Concurrent subagents](07_Subagents) with configurable per-role models, delegation limit, and live transcripts
- Web search and page fetching
- [Skills and project instructions](06_Skills-and-Instructions), plus the bundled `imza-docs` skill
- `@file` attachments (including images and PDFs) and `$skill` mentions
- `imza.fs.copy` / `imza.fs.move` file transfers through the permission gate

## MCP Servers

- Remote HTTP and local stdio [MCP servers](08_MCP-Servers) via Settings → MCP (`/mcp`)
- Curated catalog of popular services, custom endpoints, and per-server `Autoload` toggle
- Browser sign-in (OAuth) with background token renewal
- Live tool updates, automatic reconnection, per-server timeouts, and `${VAR}` environment references

## Permissions and Control

- [Tool approval modals](04_Permissions) (including `stdin` display for shell commands)
- Scoped filesystem, shell, and skill permissions
- Persistent grants in Settings → Permissions (`/permissions`)
- `/auto` to toggle approval prompts mid-session

## Models and Context

- [OpenAI-compatible APIs, Anthropic Messages API, OpenAI subscriptions, and local servers](02_Connecting-a-Model)
- First-launch [migration wizard](02_Connecting-a-Model#migrating-from-opencode-or-codex) for OpenCode and Codex
- Streaming Markdown and reasoning with automatic context compaction
- [`/usage`](05_Sessions#analytics) spending dashboard with per-model and per-day charts

## Sessions and Interface

- Unified `/settings` modal with six tabs (Preferences, Permissions, Connections, MCP, Skills, Subagents)
- Configurable [side panel](03_Workflow#side-panel) (`Always on`, `Adaptive`, `Off`) with `Ctrl+B` mid-session toggle
- [Persistent local sessions](05_Sessions) with automatic retention cleanup (always keeping the newest 30)
- Tree-sitter syntax highlighting
- [Headless mode](09_Headless-Mode) (`--ask` / `--exec`), saved unattended transcripts, and `--output-json`
- [Agent Client Protocol (`--acp`)](10_ACP-and-Editor-Integrations) for Zed, JetBrains, Neovim, and other editors
- Notification overlay and terminal notifications (OSC 9 / bell)

## What's Next

The next planned piece of work is an extension system.
