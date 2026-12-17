# Microsoft — Copilot Studio / Microsoft 365 Copilot

## Product
- **Website:** https://www.microsoft.com/microsoft-copilot
- **Category:** Enterprise agent builder and work-agent suite
- **Primary use case:** Build and use governed agents that reason over enterprise information and take actions.
- **Agent relevance:** Highly agentic — agents can use selected enterprise context, run flows, request human input, and surface task/activity state.
- **Interaction model:** Mixed workspace, conversational, and background-asynchronous.

## Interaction and lifecycle
Makers configure agents, tools, knowledge, channels, and governance; workers assign or initiate work. Verified lifecycle: define agent/task → select enterprise context → act → request review or input → resume → inspect activity and agent health → deliver cited result.

## Agent UX observations
- **Readiness and policy state:** the maker-facing readiness surface identifies blocking, warning, and informational issues across draft/published states, including affected tools, connectors, and channels.
- **Side-effect-aware approval:** agent flows can pause for a person's approval or input.
- **Inspectable execution and authority:** analytics, oversight-controlled transcripts, health/error rates, and policy controls expose operational state and permitted authority.
- **Visible context scope:** project-bounded work and cited sources make selected enterprise context partly inspectable.

## Long-running work
**Moderate.** Background task/activity and handoff are documented. General editable in-flight plans and a complete end-user pause/resume control were not verified.

## Refresh check — 2026-12-17
Reviewed the official Copilot Studio release-notes stream, readiness and human-in-the-loop documentation, and a current official announcement search. No material new public evidence changed the existing UX classification or reusable-pattern mapping.

## Evidence
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-agent-status
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-flow-human-in-loop
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics
- https://learn.microsoft.com/en-us/power-platform/released-versions/copilotstudio/2026.6.3

## Screenshot candidates
Manual-capture metadata target: `AI Agents UX Landscape/Microsoft/screenshots/index.md`.
1. **Agent Overview readiness panel** — blockers, warnings, and remediation.
2. **Agent-flow human approval** — input request before continuation.
3. **Activity or analytics view** — trace and health state.

## Verification boundary
Maker-facing readiness is not evidence of end-user task-progress controls; altering an active task plan was not verified.