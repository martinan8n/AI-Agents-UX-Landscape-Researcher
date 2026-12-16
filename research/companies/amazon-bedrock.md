# Amazon Web Services — Amazon Bedrock AgentCore

- **Website:** https://aws.amazon.com/bedrock/agentcore/
- **Category:** Enterprise agent runtime, deployment, governance, and observability platform
- **Agent relevance:** Highly agentic — provides runtime components for deployed agents, including identity, tool execution, memory, evaluation, and observability.
- **Interaction model:** Workspace- and API-based operational control plane.
- **Long-running work:** Extensive — sessions, traces, evaluation, and cloud operations support persistent deployment monitoring.

## Refresh — 2026-12-16

AWS documentation and announcements were checked. AgentCore observability documents trace- and session-level cost visibility, including token/cost telemetry and CloudWatch-compatible monitoring. This adds evidence to the existing **Inspectable execution trace** pattern rather than creating a duplicate cost pattern: operational review can associate agent activity with consumption.

## Agent UX observations

- Trace and session views help operators inspect what an agent did across a multi-step execution.
- Cost/usage telemetry extends that trace from correctness and tool activity into operating-cost review.
- Monitoring thresholds support governance after deployment, but the public evidence reviewed does not establish an in-product human approval gate for each cost event.

## Reusable pattern mapping

- **Inspectable execution trace** — strengthened evidence: traces/sessions include operational cost signals.
- **Budget circuit breaker** — related existing pattern; no new evidence here that AgentCore automatically halts work at a user-set budget.

## Evidence

- https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html
- https://aws.amazon.com/bedrock/agentcore/
- https://aws.amazon.com/about-aws/whats-new/

## Screenshot candidates

Manual-capture metadata folder: `AI Agents UX Landscape/Amazon Web Services/screenshots/`.

- **Trace or session cost view** — capture tool/activity trace with token or cost information, so the link between execution and operating cost is visible.