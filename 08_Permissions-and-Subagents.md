# Permissions and Subagents

## The Permission Model

Imza asks before doing anything potentially destructive, and remembers
approvals for the session. It is an approval and policy layer, **not** an
operating-system sandbox: it does not make arbitrary shell behavior safe
or isolate processes from the rest of your machine. Treat approvals the
way you would treat running a command yourself.

Three separate decisions:

1. **Runtime flags** decide whether a tool exists at all this run
   (`--web false`, `--shell false`, attended vs. headless).
2. **Session mode** applies Plan/Build restrictions.
3. **Permission policy** accepts, asks about, or rejects the specific
   request.

A grant cannot re-enable a disabled tool or override a mode restriction.
Malformed requests fail closed, and every request is re-checked
immediately before execution.

### Filesystem Rules

- The **trusted roots** are the enclosing Git repository root (or the
  working directory when there is no repository) and Imza's private
  temporary directory.
- **Reading** inside trusted roots is automatic. **Editing and writing**
  there are automatic in `Build` mode only.
- Access **outside** the trusted roots asks, unless a directory grant
  already covers the target. Approving one grants **that directory and
  all descendants** for the session.
- **Listing and searching** are read-only discovery and allowed for any
  valid target.
- **Deleting** a file or an empty directory always asks for approval, even
  inside the trusted roots, and is only available in `Build` mode.
- Approving a single-file request installs a grant for its **parent
  directory**, so siblings stop asking too.
- Paths are normalized and symlinks resolved before checks, so lexical
  bypasses (`link/../../../etc/passwd`) do not sneak through.

### Shell Rules

- Each platform ships a catalog of common **inspection commands** that run
  without approval, plus read-only command/subcommand pairs (`git status`,
  `npm ls`, `docker ps`, …) with their exact allowed flags.
- Anything not covered (a mutating flag like `git branch -D`, an operand
  like `git remote add`, output redirection, or unrecognized syntax)
  asks.
- **Deleting commands** (`rm`, `rmdir`, `del`, …) are refused outright, even
  with a grant. The agent removes files through its own tool instead, so
  every deletion stays visible and goes through the permission check.
- Approving a command typically grants that **command/subcommand pair**.
  Later approval of the same program with a different subcommand proposes
  a **whole-program grant**, which covers every subcommand and replaces
  narrower grants for that program.
- **Compound commands** (`a && b`, `a; b`, pipes) must be fully covered
  before any part runs; approving one installs all required grants
  atomically.
- Output redirection and dynamically composed commands can never produce
  reusable grants; they ask on every execution.

### Persistent Grants

Grants you approve during a session are forgotten when it ends. To approve
the same things on every run, list them in your configuration — open it
with `imza --config` and add an `allow` section:

```json
{
  "allow": {
    "directories": ["/home/me/notes", "scratch"],
    "commands": [
      { "program": "rg" },
      { "program": "git", "subcommand": "push" }
    ]
  }
}
```

- `directories` covers each directory and everything beneath it. Paths can
  be absolute, or relative to the directory you start Imza in. Entries that
  no longer exist are ignored rather than stopping startup.
- `commands` names a program, optionally narrowed to one subcommand. Omit
  the `subcommand` field to approve every subcommand of that program, just
  as approving them one by one eventually would.

These grants are loaded at startup alongside `--allow-dir` and
`--allow-cmd`. They still only authorize what they name: everything else is
evaluated exactly as before, and Plan mode, disabled tools, and malformed
requests are unaffected.

### Grant Lifetime

Grants last for the **current chat session and working directory** and are
cleared when you start or open a different session, successfully change
directory, or exit.
Active grants are visible in the
[side panel](03_Workflow#status-line-and-side-panel).

### `--skip-permissions` and Unattended Runs

`--skip-permissions` automatically accepts ask-decisions **for this
process only**, without storing grants. Hard restrictions (disabled
tools, Plan mode, malformed requests) still apply. Headless runs have no
approval frontend at all. See
[Advanced Features](09_Advanced-Features#headless-mode) for
pre-installing grants.

## Subagents

Imza can delegate work to concurrent sub-agents. Subagents have their own
session and transcript, run inside the same working directory, and share
your permission grants, operating under the same boundaries as the
main agent.

![Subagent run view](images/subagents.png)

### Role Types

| Role | Used for | Mode |
|---|---|---|
| **Research** | read-only discovery and code review | Plan |
| **Builder** | edits code and runs build tasks | Build |
| **Basic** | one-shot passes: session titles, AI Review, and Handoff | follows the task |

Basic's passes are extraction tasks with self-contained instructions, so they
always run without reasoning and take a model only, with no
reasoning-effort setting. Configure it in `/subagents`.

The main agent decides when to delegate; it can launch one to five tasks
in a single delegation, mixing research and build tasks. Build delegation
is only allowed from a Build parent, and subagents cannot delegate further
or manage todos themselves.

### What You See

- Delegated tasks appear in the conversation with **running**,
  **completed**, or **failed** state.
- A subagent's Markdown transcript can be opened from its tool call in the
  chat **even while it is still running**.
- Completion reports are collected into the parent tool result, so the
  main agent summarizes them for you.
- Subagent approvals surface through the same modal queue as yours,
  labeled with the child agent's name.
- The [status line](03_Workflow#status-line-and-side-panel) shows how
  many agents are running.

Cancellation is cooperative: interrupting the turn stops subagents at
safe boundaries.
