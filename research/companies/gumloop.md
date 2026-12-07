# Gumloop

- **Website:** https://www.gumloop.com
- **Category:** No-code AI automation and agent builder
- **Agent relevance:** Highly agentic — agents and subagents can choose tools within configured authority and budget limits.
- **Interaction model:** Workflow-based / workspace-based.
- **Long-running work:** Moderate to extensive: run logs, non-blocking subagents, pausing for approval or budget, and resumption.

## UX observations

- The run log exposes agent activity and tool execution rather than only a final answer.
- Users can configure tool permissions and require approval for actions; budget limits can pause work.
- Context compaction and non-blocking subagents address longer task execution.
- Current official changelog and docs were checked on 2026-12-07; no additional distinct UX pattern beyond the established authority, budget, trace, and async-control behavior was verified.

## Reusable pattern mapping

- **Scoped tool authority**; **side-effect-aware approval gate**; **budget-triggered pause**; **inspectable execution trace**; **durable async task control plane**.

## Evidence

- https://docs.gumloop.com
- https://www.gumloop.com/changelog

## Screenshot candidates

Manual capture metadata target: `AI Agents UX Landscape/Gumloop/screenshots/index.md`.
- **Agent run log and approval request** — show current tool, pending decision, and configured authority.
