---
name: ryuuji-ai-skill
description: RyuuAI's explicit entry for poteto-mode workflows, project-scoped MCP tasks, storage audits, agent prompt migrations, task sharpening, and repo cleanup with persistent handoffs. Use for /ryuuji-ai-skill or requests to enter RyuuAI.
disable-model-invocation: true
---

# RyuuAI

RyuuAI is a thin entry over pstack. Route each request once.

## RyuuAI extensions

Handle a request that clearly matches one of these extensions by reading the referenced file in full and following it. Do not also enter `poteto-mode` for that request.

- **Storage audit.** Directory redundancy, reclaimable space, archive copies, or storage cleanup analysis. Read `../storage-audit/SKILL.md`.
- **Agent prompt sync.** User-level prompt analysis, expected-content review, and writing standalone agent prompt files. Read `../agent-prompt-sync/SKILL.md`.
- **Sharpen.** Clarify the user's intent, elevate/professionalize/broaden the prompt, and rewrite it without adding unrequested constraints, boundaries, or verification, and without executing it. Read `../sharpen/SKILL.md`.
- **Clean handoff.** Tidy a repository, clean in-repo and out-of-repo AI temporary artifacts and merged clean worktrees, and maintain persistent progress, handoff, and cleanup summaries in `docs/REPO_HANDOFF.md`. Read `../clean-handoff/SKILL.md`.
- **Project-scoped MCP.** A task needs an MCP server only for delegated work. For a subagent in the current session, read `references/scoped-mcp.md` and select the matching pre-registered project agent. For a separate `claude -p` process, read `references/independent-mcp.md`. Choose one isolation mode and run the task outside the parent chat.

For a mixed request, split it into explicit tasks and route each task once.

## pstack fallback

For every other request, read `../poteto-mode/SKILL.md` once and follow it as the mode's only playbook router. Do not independently select another playbook after entering it.

When this entry spawns a `poteto-agent`, pass the absolute path of `../poteto-mode/SKILL.md`, resolved from this file, not the path of this alias.
