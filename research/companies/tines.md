# Tines — AI Agent / Tines 3B

## Product
- **Website:** https://www.tines.com/product/ai
- **Category:** Workflow automation and security operations
- **Primary use case:** Run tool-using AI agents inside controllable operational and security workflows.
- **Agent relevance:** **Highly agentic.** Task Mode supports a self-directed tool-use loop; Tines 3B adds personal-agent and browser/chat surfaces around workflow execution.
- **Interaction model:** Mixed workflow-based and conversational.

## Observed agent UX
- The AI Agent action supports Task Mode for autonomous tool use and Chat Mode for user-facing conversations, with explicit goal completion.
- Tines 3B releases add a built-in browser, personal-agent interaction from the builder context, cross-conversation context retrieval, AI cost monitoring by member and agent step, and expanded failed-tool-call details.
- Recent 3B releases show separate agent-run Input and Output views, HTTP-request visibility, activity preview, and approval-constrained publishing of drafts created by agents or MCP clients.
- Existing workflow-level controls remain the main recovery and governance surface; token thresholds can notify or stop further AI work.

## Lifecycle evidenced
Define instructions/tools/limits → provide workflow data or chat context → autonomous tool loop → inspect input/output and tool activity → handle errors/approval → route output or recover in workflow.

## Long-running work
**Moderate.** Durable Story workflows, run monitoring, and scheduled-action health are documented. An agent-specific universal pause/resume control was not verified.

## Refresh check — 2026-12-23
Checked official What’s New, AI Agent docs, and current official announcements. Materially new evidence is Tines 3B’s browser/personal-agent experience and more explicit run input/output and failed-tool visibility. No duplicate feature or pattern was created.

## Evidence
- https://www.tines.com/stories/whats-new/
- https://www.tines.com/stories/docs/actions/types/ai-agent/
- https://docs.3b.tines.com/en/articles/18335918-release-notes
- https://community.tines.com/t/the-weekly-scoop-december-16-2026/817

## Screenshot candidates
1. **AI agent run input/output** — separated input and output with HTTP activity.
2. **Personal agent in builder** — contextual agent chat and workflow actions.
3. **Failed tool-call expansion** — error detail available from collapsed tool activity.

## Verification boundary
The sources do not verify pre-tool-call approval on every action or durable end-user memory across all agent experiences.