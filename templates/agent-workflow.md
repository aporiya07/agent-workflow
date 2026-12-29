# When to delegate

For a multi-file implementation, difficult diagnosis, or a change that needs an independent review, invoke the installed `agent-workflow:ship` skill proactively. Use `codex:codex-rescue` for a clearly scoped handoff when it can contribute a bounded implementation or a second diagnosis. Use the available read-only test planner for a separate investigation when test coverage is unclear. For small changes and simple questions, handle the request directly.

Keep one writer per checkout at a time. Assign separate Git worktrees to concurrent writers. Collect agent results, inspect any changed files, and report exact test commands and outcomes. Preserve existing instructions and user changes.
