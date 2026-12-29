# Agent Workflow for Claude Code

A small Claude Code marketplace for a reusable workflow. Claude routes a task, starts a bounded Codex job when appropriate, and comes back with the diff, actual check results, and review findings. The workflow also includes a read-only test planning subagent.

## How delegation works

| Task | Default |
| --- | --- |
| One localized edit or a quick question | Keep it in the main Claude session. |
| Multi-file change or difficult regression | Claude can load the workflow from a normal request. |
| Isolated implementation or second diagnosis | Claude can start OpenAI's Codex rescue agent if installed. |
| Unclear regression coverage | Claude can start the test-planning agent and use its findings to guide checks. |
| Concurrent editing | Limit edits to one writer per checkout or use separate Git worktrees. |

Subagents are fresh worker sessions with a task brief. The installed definitions are reusable. Only persistent, recurring specialties need a new definition.

Claude chooses the route based on the request and the current context. To explicitly run the workflow, enter `/agent-workflow:ship <task>`. To explicitly send a job to Codex, use `/codex:rescue` or ask Claude to use Codex. Each run should summarize delegation, the commands actually run, results, and any remaining checks. The workflow can run with Claude alone when Codex is unavailable.

## Install once per machine

Keep the Claude Code extension as your main UI if you use VS Code. For Codex delegation, install Node.js 18.18 or higher, Git for Windows on native Windows, and the local Codex CLI. Verify the sign-in with `codex login status`. Muse remains optional for a separate acceptance or test-gap review.

Use the following in an interactive Claude Code session. Replace the GitHub owner and repo if you publish your own copy. Choose user scope for both plugins.

```text
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/plugin marketplace add aporiya07/agent-workflow
/plugin install agent-workflow@aporiya07-workflows
/reload-plugins
/codex:setup
```

In the VS Code Claude panel, you can use `/plugins` to add both GitHub repositories under Marketplaces and install both plugins with **Install for you**. Start a new chat after installation.

A separate, optional user-level rule makes the workflow's routing preferences visible in every Claude session. From the extracted or cloned marketplace root in PowerShell, copy it to your user rules. Merge the short template manually if the file already exists.

```powershell
$workflowRuleDirectory = Join-Path $env:USERPROFILE '.claude/rules'
$workflowRulePath = Join-Path $workflowRuleDirectory 'agent-workflow.md'
New-Item -ItemType Directory -Path $workflowRuleDirectory -Force | Out-Null
if (-not (Test-Path -LiteralPath $workflowRulePath)) {
    [System.IO.File]::Copy(
        (Resolve-Path 'templates/agent-workflow.md').Path,
        $workflowRulePath
    )
}
```

## Verify the workflow

1. In a trusted Git checkout, enter `/agents` and check that Claude sees the Codex rescue and test-planning agents.
2. Ask for a regular coding task, such as “Diagnose the two failing paths in this test suite. Identify the common cause and the minimal fix.” For an independent diagnosis, expect Claude to delegate a scoped read-only question when another pass would help.
3. To prove the plumbing is working independently of Claude's routing decision, run `/codex:rescue --fresh --wait Read only. Find the documented test command and cite its source file.`
4. Try `/agent-workflow:ship <your task>` with a small test branch. Check the returned file list, test results, review findings, and any Codex job details. Use `/codex:status` and `/codex:result` to inspect delegated jobs when applicable.

## Troubleshooting

**Codex reports that a model "is not supported when using Codex with a ChatGPT account".** The Codex CLI may be older than the model in your Codex configuration requires. Run `codex update`, confirm the new version with `codex --version`, and retry. If the error remains, choose a model your account can use.

**A Codex job stops at "Turn started" and never returns a result.** Check whether another Claude session in the same checkout ended while the job was running. When a session ends, the Codex plugin's `SessionEnd` hook tries to shut down the Codex runtime shared by that checkout without checking whether another session is using it. Run the job again with one Claude session per checkout, or give each session its own Git worktree.

**Codex starts its own Claude session, and the job runs long or times out.** This can happen when your Codex instructions, such as `~/.codex/AGENTS.md`, tell Codex to delegate work to Claude Code. The ship skill begins its Codex requests with "Claude Code started this task." To make Codex act on that, add this line to the same instructions file:

```text
If Claude Code started this task, do the work directly and don't call Claude.
```

When you run `/codex:rescue` yourself, begin the request with "Claude Code started this task."

## Use it in new and existing projects

Install the marketplace at user scope once. Open any repo in a local Claude Code session and the plugin is available, subject to project settings. Add a short root `AGENTS.md` to each new project, or merge the template's useful sections with existing instructions. Verify dependencies, working directories, test commands, and CI checks in the actual repository. If Claude's project `CLAUDE.md` takes precedence, add an `@AGENTS.md` import there or enable reading both.

For a team repo that should opt into the plugin, use project scope. Each contributor registers the marketplace and installs the plugin locally. For personal use, user scope keeps the shared workflow out of application repos.

After releases, use the Claude Code plugin UI to update the marketplace, then start a new session. From the Claude CLI, validate both manifests and test the actual installation before publishing a new version. Keep the plugin version in `plugins/agent-workflow/.claude-plugin/plugin.json` current for releases.

## Validate and publish

From this directory, run the following with a current Claude Code CLI if available.

```powershell
claude plugin validate .
claude plugin validate ./plugins/agent-workflow
```

To test the marketplace locally, add its absolute directory via `/plugin marketplace add <path>` from Claude Code, install the plugin at user scope, and run the smoke tests above.

To release a change, update the plugin version and review the staged files before committing. Publish only the workflow files and templates. Keep private project instructions, CLI state, credentials, and real project data in their existing locations.

```powershell
git add -- .claude-plugin plugins templates README.md
git diff --cached
git commit -m "Describe the change"
git push
```

To publish your own copy from a directory without a Git repo, run `git init -b main` first. In place of `git push`, run `gh repo create <owner>/agent-workflow --public --source . --remote origin --push`.

To use the same marketplace name and commands from another GitHub address, change the GitHub source in the add command. The marketplace identifier `aporiya07-workflows` comes from its manifest.

## References

- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Claude Code marketplace authoring](https://code.claude.com/docs/en/plugins/create-marketplace)
- [Claude Code plugin installation](https://code.claude.com/docs/en/plugins/install)
- [OpenAI Codex plugin for Claude Code](https://github.com/openai/codex-plugin-cc)
- [Codex in non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- [GitHub CLI repository creation](https://cli.github.com/manual/gh_repo_create)
