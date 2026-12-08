# Tines — AI Agent

## Product
- **Website:** https://www.tines.com/product/ai
- **Category:** Workflow automation and security operations
- **Primary use case:** Run tool-using AI agents inside controllable operational/security workflows.
- **Agent relevance:** Highly agentic — task mode supports goal-bounded tool selection, and a surrounding durable Story controls routing and recovery.

## Interaction model and lifecycle
**Mixed workflow-based and conversational.** Builders set instructions, available tools, model, output schema, and routing; users can use a Page or Slack chat.

**Verified lifecycle:** Define goal/guardrails → pass workflow data/files → agent selects tools → invoke Story/template/custom/built-in/MCP tool → emit conversation and usage metadata → route output or recovery through workflow.

## Agent UX observations
- **Inspectable execution trace:** event payloads include conversation steps, model, token use, duration, credit use, and remaining-credit metadata.
- **Budget circuit breaker:** action-level usage thresholds can notify recipients or disable further work.
- **Authority separated from agent autonomy:** owners can govern AI, specific features, web search, and models available to builders.
- **Failure branch with safe retry semantics:** timeouts/retries and idempotency for MCP record writes support controlled recovery; scheduled-action health and OAuth-expiry notifications expose operational dependencies.

## Long-running work
**Moderate.** The durable Story runtime surrounds agent loops with timeouts, retries, and scheduled-action monitoring. AI-agent-specific pause/resume was not verified.

## Evidence
- https://www.tines.com/stories/docs/actions/types/ai-agent/
- https://www.tines.com/stories/docs/admin/ai/
- https://www.tines.com/stories/whats-new/scheduled-action-health-updates/
- https://www.tines.com/stories/whats-new/notify-on-oauth-connection-expiration/

## Screenshot candidates
1. **AI action event payload** — tool/conversation steps and cost/duration metadata.
2. **Scheduled-action health dashboard** — failed-only filter, next run, and refresh state.
3. **Action-level usage threshold** — budget notification/disable guardrail.

## Verification boundary
A pre-tool-call human approval interaction and persistent end-user memory were not verified.
