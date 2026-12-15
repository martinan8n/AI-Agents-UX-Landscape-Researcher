# Gumloop

- **Website:** https://www.gumloop.com
- **Category:** No-code AI automation and agent builder
- **Agent relevance:** Highly agentic — agents and subagents can choose tools within configured authority and budget limits.
- **Interaction model:** Workflow-based / workspace-based.
- **Long-running work:** Moderate to extensive: run logs, non-blocking subagents, pauses for approval or budget, resumption, and unattended-work escalation.

## UX observations

- The run log exposes agent activity and tool execution rather than only a final answer.
- Users can configure tool permissions and require approval for actions; budget limits can pause work.
- Context compaction and non-blocking subagents address longer task execution.
- When users are not watching a task, Gumloop can route the agent’s questions to Slack or Microsoft Teams; pending questions and approvals are surfaced in a dedicated inbox above the composer. This makes the next required human action visible without requiring continuous run-log monitoring.

## Reusable pattern mapping

- **Scoped tool authority**; **side-effect-aware approval gate**; **budget-triggered pause**; **inspectable execution trace**; **durable async task control plane**.

## Evidence

- https://docs.gumloop.com
- https://www.gumloop.com/changelog

## Screenshot candidates

Manual capture metadata target: `AI Agents UX Landscape/Gumloop/screenshots/index.md`.
- **Agent run log, pending question, and approval request** — show current tool, a task waiting for human input, and configured authority.