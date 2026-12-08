# Microsoft — Copilot Studio / Microsoft 365 Copilot

## Product
- **Website:** https://www.microsoft.com/microsoft-copilot
- **Category:** Enterprise agent builder and work-agent suite
- **Primary use case:** Build and use governed agents that reason over enterprise information and take actions.
- **Agent relevance:** Highly agentic — agents can use selected enterprise context, run flows, request human input, and provide task/activity surfaces.

## Interaction model and lifecycle
**Mixed workspace, conversational, and background-asynchronous.** Makers configure agents, tools, knowledge, channels, and governance; workers assign work tasks. Verified lifecycle: define task/agent → select enterprise context → act → request review/input → resume → inspect activity and agent health → deliver cited result.

## Agent UX observations
- **Agent readiness and policy status:** makers see blocking, warning, and informational issues across draft/published state, including remediation for policy, tool, connector, and channel constraints.
- **Side-effect-aware approval gate:** agent flows can pause for a person’s approval or input.
- **Durable async task control plane:** work tasks provide a return point with task activity.
- **Inspectable execution trace / authority separation:** analytics, oversight-controlled transcripts, health/error rates, and enterprise policy settings communicate operational state and permitted authority.
- **Visible context scope:** Projects bound work around a topic; cited sources make some selected context inspectable.

## Long-running work
**Moderate.** Background task/activity and handoff are documented. General editable in-flight plans and full end-user pause/resume were not verified.

## Evidence
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-agent-status
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-flow-human-in-loop
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics
- https://learn.microsoft.com/en-us/power-platform/released-versions/copilotstudio/2026.6.3

## Screenshot candidates
1. **Agent Overview readiness panel** — explicit blockers, warnings, and remediation.
2. **Agent flow human approval** — input request before continuation.
3. **Activity/analytics view** — task or agent trace and health state.

## Verification boundary
Maker-facing readiness is not evidence of end-user task-progress controls. The individual user’s ability to alter an active plan was not verified.
