# Stack AI

## Product
- **Website:** https://www.stack-ai.com
- **Category:** Enterprise AI workflow and agent platform
- **Primary use case:** Build agents and workflows connected to enterprise knowledge, tools, and browser tasks.
- **Agent relevance:** **Highly agentic.** Agents can use tools, spawn parallel sub-agents, work in browser environments, and run under organizational service accounts.
- **Interaction model:** Workflow-based and workspace-based, with conversational browser-agent execution.

## Observed agent UX
- Parallel sub-agents are surfaced as live cards and can be enabled or disabled per agent.
- Browser agents can use saved profiles and explicitly request human help for confirmation, 2FA, or judgment calls rather than silently failing.
- Version history now provides a timeline, a change preview between versions, and one-click restore. Ask AI preserves an undo point before applying draft edits.
- Run and analytics filters support investigation by user, run type, feedback, and version.

## Lifecycle evidenced
Configure context/tools → plan or delegate → execute in browser/workflow → expose sub-agent or run state → request help if blocked → inspect versioned result → restore or iterate.

## Long-running work
**Moderate.** Parallel sub-agent and browser work are documented; a complete general pause/resume model for all end-user tasks was not verified.

## Refresh check — 2026-12-23
Checked the official changelog, December update, browser-use announcement, and current official search. New evidence strengthens existing patterns for inspectable execution, human takeover at blocked browser steps, and versioned recovery; no duplicate record was created.

## Evidence
- https://web.dev.stack-ai.com/changelog
- https://web.dev.stack-ai.com/changelog/december-product-update
- https://web.dev.stack-ai.com/changelog/november-product-update
- https://web.dev.stack-ai.com/blog/stackai-browser-use-ai-agents-that-work-on-any-website-no-integration-required

## Screenshot candidates
1. **Live sub-agent cards** — parallel workers and their statuses.
2. **Browser help request** — a paused 2FA/confirmation step with human intervention.
3. **Version history preview** — version timeline, delta preview, and restore action.

## Verification boundary
Persistent user-editable task plans and a platform-wide durable pause/resume control were not verified.