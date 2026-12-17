# Tines — AI Agent

## Product
- **Website:** https://www.tines.com/product/ai
- **Category:** Workflow automation and security operations
- **Primary use case:** Run tool-using AI agents inside controllable operational and security workflows.
- **Agent relevance:** Highly agentic — task mode supports goal-bounded tool selection, with durable Story controls for routing and recovery.
- **Interaction model:** Mixed workflow-based and conversational.

## Interaction and lifecycle
Builders set instructions, available tools, model, output schema, and routing; people can use a Page or Slack chat. Verified lifecycle: define goal/guardrails → pass workflow data/files → select tools → invoke Story/template/custom/built-in/MCP tool → emit conversation and usage metadata → route output or recover through the workflow.

## Agent UX observations
- **Inspectable execution trace:** event payloads can include conversation steps, model, token use, duration, credit use, and remaining-credit metadata.
- **Budget circuit breaker:** action-level usage thresholds can notify recipients or disable further work.
- **Authority separated from autonomy:** owners govern AI, individual features, web search, and models available to builders.
- **Failure branch with safe retry semantics:** timeouts/retries plus idempotent MCP record writes support controlled recovery. Scheduled-action health and OAuth-expiry notifications surface operational dependencies.

## Long-running work
**Moderate.** The durable Story runtime surrounds agent loops with timeouts, retries, and scheduled-action monitoring. Agent-specific pause/resume was not verified.

## Refresh check — 2026-12-17
Reviewed official what’s-new/release material, AI Agent and administration documentation, and a current official-announcement search. No materially new, distinct public UX pattern was verified; the evidence remains strongest for transparent usage metadata, authority controls, and workflow-level recovery.

## Evidence
- https://www.tines.com/stories/docs/actions/types/ai-agent/
- https://www.tines.com/stories/docs/admin/ai/
- https://www.tines.com/stories/whats-new/scheduled-action-health-updates/
- https://www.tines.com/stories/whats-new/notify-on-oauth-connection-expiration/
- https://www.tines.com/stories/whats-new/create-update-and-delete-records-via-the-tines-mcp/

## Screenshot candidates
Manual-capture metadata target: `AI Agents UX Landscape/Tines/screenshots/index.md`.
1. **AI action event payload** — conversation/tool steps and cost/duration metadata.
2. **Scheduled-action health dashboard** — failed-only filter, next run, and refresh state.
3. **Action-level usage threshold** — budget notification or disable guardrail.

## Verification boundary
A pre-tool-call human-approval interaction and persistent end-user memory were not verified.