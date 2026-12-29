---
name: ship
description: Use proactively when the user requests a multi-file implementation, a difficult bug fix, or a change that needs an independent review. Coordinate Claude and the installed Codex worker, verify with repository checks, and deliver a concise handoff. For small local edits or simple questions, use the normal conversation.
argument-hint: "[task and acceptance criteria]"
---

Coordinate the current coding task. If the skill is invoked with arguments, use them as the task brief.

$ARGUMENTS

1. Read repository instructions, inspect the current branch and diff, and identify the affected behavior. Preserve existing edits. Derive the acceptance criteria and use the documented check commands.
2. Pick one implementer for each checkout. Handle coupled decisions and small changes in Claude. Start the `agent-workflow:test-planner` agent for a separate read-only investigation when test coverage or acceptance criteria need clarification. Use the `codex:codex-rescue` subagent for a bounded implementation or a second diagnosis when available. Give it the scope, file ownership, input evidence, expected output, and checks. Use a fresh foreground handoff unless background work can proceed independently. Explicitly request read-only for diagnosis and keep writable tasks sequential when they share a checkout. Use separate Git worktrees for concurrent writers. While a Codex job is running, avoid starting or closing another Claude session in the same checkout, because a session that ends there can shut down the Codex runtime they share. Collect delegated output before finalizing.
3. Inspect any delegated changes and run the relevant project checks. For a substantive Claude-authored change, obtain one independent review by running `codex exec --sandbox read-only "<review brief>"` in the task checkout. Ask for actionable findings with file and line, impact, and a way to verify. Include the relevant committed and uncommitted changes in the brief and identify the correct base for branch comparisons. If Codex did the implementation, Claude should independently check it. Use a fresh Codex review only when it adds a distinct perspective.
4. If a provider or subagent is unavailable, finish verification with the tools on hand and disclose the gap. Correct confirmed issues within scope, then rerun affected checks. Prefer one useful handoff or independent review per concern and avoid repeated agent round trips. Use Muse for a narrowly scoped second opinion when the user requests it and the local setup is verified.
5. Report the outcome, changed files, each exact check and its result, delegated work and how it was verified, unresolved findings, and any remaining manual steps. For larger changes, include a suggested PR title and summary. Keep publishing actions such as commits, pushes, merges, and deploys subject to user authorization.
