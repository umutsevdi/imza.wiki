# The Workflow

Imza organizes development around three modes; the intended loop is:

**Plan → Build → Review → Plan → Build → …**

`Tab` cycles the workflow tabs; `Ctrl+C` exits.

![Layout](images/layout.png)

## Plan and Build

**Plan** is for understanding and designing: the agent can inspect the
project, read files, search, fetch web pages, ask structured questions,
and delegate research; but the mutation tools (edit, write, shell) are
not offered to the model at all. New sessions start in Plan mode.

**Build** exposes the full mutation workflow: editing and writing files,
running shell commands, managing a todo list, and delegating build tasks.
Mutations are subject to the permission system (see
[Permissions](07_Permissions-and-Subagents)): inside the trusted
workspace, reads are always automatic and edits/writes are automatic in
Build mode; anything outside asks for approval.

Moving between Plan and Build changes which tools the *next* turn
receives. Permission grants cannot override mode restrictions.

## The Chat Tab

The chat pane is shared by Plan and Build; the mode only changes which
tools the agent may use.

![Chat pane](images/chat.png)

### Writing Prompts

- **Enter** submits. **Esc** cancels autocomplete → cancels the newest
  queued message → interrupts the running turn.
- Multi-line pastes stay one prompt (bracketed paste); **Alt+Enter**
  inserts a manual line break.
- While the agent works, new prompts are **queued** and sent when the
  turn finishes.
- `Ctrl+Up`/`Ctrl+Down` recall the last 100 submitted prompts (persisted
  across runs). With a single-line input, plain `Up`/`Down` scroll the
  conversation.

### Reading the Conversation

Replies stream as Markdown with syntax highlighting.
- **Reasoning** gets its own collapsible row.
- **Tool calls** render as compact per-tool views. Click one to open its full
output in a viewer; nothing opens automatically.
- Editing tools include a structured diff view.
- Session errors and rate-limit retry countdowns appear inline.

### Approvals and Questions

When the agent needs permission, an approval modal shows exactly what will run. 

![Tool approval](images/approval.png)

- **Allow once**: run only this request.
- **Allow for this session**: install the grants this request needs.
- **Reject**: optionally with a reason that is returned to the model.

`Esc` rejects. Structured questions (single-choice, multiple-choice, free
text) arrive as their own modal. Subagent approvals surface through the
same queue, labeled with the child agent. Modals are presented one at a
time.

### Prompt Syntax and Autocomplete

Three trigger characters open inline autocomplete (`↑`/`↓` select, Enter
accepts, Esc closes):

**Slash commands**: type `/` as the first character:

| Command | Action |
|---|---|
| `/new` | Save this session and start a new one |
| `/exit` | Quit Imza |
| `/connect` | Manage provider connections |
| `/model` | Pick the active model |
| `/variant` | Pick reasoning effort |
| `/subagents` | Configure subagent models |
| `/sessions` | Load or delete saved sessions |
| `/skills` | Manage discovered skills |
| `/changelog` | Show the version history |

**`$skill` mentions**: type `$` to complete skill names (see
[Skills](05_Skills-and-Instructions)). A mentioned skill is activated
*before* your turn starts: its instructions are appended to the system
prompt for the session. With *ask* policy an approval modal appears first.
Project skills beat global ones on name clash.

**`@file` attachments**: type `@` to complete file and directory paths
relative to the working directory. Accepting a file attaches its text
content to the prompt; binary, oversized, and duplicate attachments are
refused. Only attachments your final prompt text still references are
retained on submit.

### Interrupting and Finishing

`Esc` during a turn requests a cooperative interrupt; workers stop at safe
boundaries. When the session goes idle (or a modal needs attention) Imza
emits a terminal notification (OSC 9, falling back to BEL).

`Ctrl+S` opens a second, Plan-pinned chat beside this one for side
questions; see [the Sidechat](06_Sidechat).

### Context Compaction

Long histories are summarized automatically before a request when prompt
usage reaches ~80% of the model's context limit. Only the provider-side
context is replaced. Models without known pricing have no known context limit
and are never compacted.

## Review

Review inspects the Git working tree; the pane appears only when Git and a
project root are available.

![Review pane](images/review.png)

Changed files are listed with structured hunks (binary, renamed, deleted,
and untracked files included; wide terminals get a side-by-side diff).
Navigate with `↑↓` (rows), `PageUp`/`PageDown` (10 rows), `[` / `]`
(previous/next file), `Enter`/`Space` (collapse/expand hunk), mouse wheel
or click.

**Comments**: `c` add at the selected line, `e` edit, `d` delete, `Enter`
save, `Alt+Enter` newline in the editor. Comments anchor to file content
and line positions and can go stale when the diff moves.

**AI Review** asks the active model to review the diff as an invisible
subagent under prompt/token/time caps; findings arrive structured
(severity + anchor on a changed line), are de-duplicated, and join the
same list as manual comments. You can watch its live transcript or cancel
it while it runs.

**Plan** hands all comments back: they are formatted as a planning prompt,
the chat opens in Plan mode, and the prompt is submitted (comments clear).
You need at least one comment and an active model first.

Review is a view over the repository, it never commits or changes files.

## Status Line and Side Panel

The status line shows, left to right: the mode chip (` PLAN `/` BUILD `/`
REVIEW `), the active model and reasoning effort, prompt tokens against
the context limit with percentage (or raw tokens without known pricing),
total session cost, running subagents (or `Caching…` during discovery),
the working directory with Git branch, and the version.

The side panel collects the agent's **todos**, **changed files** (linking
into review), **review comments**, **context** (instruction file,
attachments, loaded skills), **permission grants**, and an **update
notice**. The narrow layout trims it to todos and review comments.
