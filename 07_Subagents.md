# Subagents

Imza can delegate work to concurrent sub-agents. Subagents have their own
session and transcript, run inside the same working directory, and share
your permission grants, operating under the same boundaries as the
main agent.

![Subagent run view](images/subagents.png)

## Role Types

| Role | Used for | Mode |
|---|---|---|
| **Research** | read-only discovery and code review | Plan |
| **Builder** | edits code and runs build tasks | Build |
| **Basic** | one-shot passes: session titles, AI Review, and Handoff | follows the task |

The main agent decides when to delegate; it can launch one to eight tasks
in a single delegation, mixing research and build tasks. Build delegation
is only allowed from a Build parent, and subagents cannot delegate further
or manage todos themselves.

To limit or disable delegation, adjust **Delegation limit** (0 to 8) in
`/subagents`, set `capabilities.subagents` in `config.json`, or pass
`--max-subagents <0-8>` on the command line (which wins for that process). The
limit scopes to parallel delegation only: session titles, AI Review, and
Handoff keep running even at 0.

## Configuring Subagents

`/subagents` (or `/agents`) opens the **Subagents** tab of Settings. It holds
the **Delegation limit** stepper at the top and the three role rows below it.
Builder and Research take their own model and reasoning effort (`←`/`→` steps
the limit or effort; `Enter` picks a model); a role without an explicit model
falls back to the main selection.

Basic covers the one-shot passes: session titles, AI Review, and Handoff. It
takes a model only. Its passes are extraction tasks with self-contained
instructions, so it runs without reasoning by default. Set an effort for it
by hand in the configuration file if you want one.

The editor writes `capabilities.subagents` and the `models` section. See
[Configuration](11_Configuration#models-and-reasoning-effort) for the
keys, the per-role defaults, and how reasoning effort is applied.

## What You See

- Delegated tasks appear in the side panel's **Subagents** widget with
  **running**, **completed**, or **failed** state.
- Click a row in the **Subagents** widget to open its Markdown transcript in a
  viewer, **even while it is still running**.
- Completion reports are collected into the parent tool result, so the
  main agent summarizes them for you.
- Subagent approvals surface through the same modal queue as yours,
  labeled with the child agent's name.
- The [status line](03_Workflow#status-line) shows how
  many agents are running.

Cancellation is cooperative: interrupting the turn stops subagents at
safe boundaries.
