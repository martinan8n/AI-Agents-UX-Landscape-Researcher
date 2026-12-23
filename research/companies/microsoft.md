# Microsoft — Copilot Studio / Microsoft 365 Copilot

## Product
- **Website:** https://www.microsoft.com/microsoft-copilot
- **Category:** Enterprise agent builder and work-agent suite
- **Primary use case:** Build and operate permission-aware work agents over enterprise information and business systems.
- **Agent relevance:** **Highly agentic.** Agents can use organizational context, delegate focused tasks, invoke connected tools and autonomous triggers, and request human input.
- **Interaction model:** Mixed workspace, conversational, workflow-based, and background-asynchronous.

## Observed agent UX
- Builders can configure an agent’s tools, knowledge, connected agents, model, and sharing/credential controls; users delegate work from conversational and workflow surfaces.
- Copilot Studio documents focused task-agent delegation, persistent agent memory, event/schedule triggers, and agents with their own Entra identity. These separate agent identity and organizational authority from an initiating user.
- Policy and readiness surfaces continue to expose blocking, warning, and informational deployment issues; agent flows can suspend for human approval or input.

## Lifecycle evidenced
Define/configure → select governed context/tools → delegate or trigger → execute → request approval/input where configured → inspect status/analytics → iterate or publish.

## Long-running work
**Moderate.** Event-triggered agents and flows can continue outside one conversation; the public evidence does not establish a universal end-user pause/resume surface for every active run.

## Refresh check — 2026-12-23
Checked the official What’s New and December guidance updates plus current official search results. Materially new evidence: task-agent delegation, shared/organization-controlled memory, autonomous triggers, and a distinct Entra-backed agent identity. Existing patterns remain canonical; no duplicate pattern was created.

## Evidence
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new
- https://learn.microsoft.com/microsoft-copilot-studio/guidance/whats-new
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-agent-status
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-flow-human-in-loop

## Screenshot candidates
1. **Agent readiness panel** — blocking/warning/informational issues with remediation.
2. **Autonomous trigger configuration** — event or schedule, authorization, and agent identity.
3. **Approval in agent flow** — waiting state and reviewer action.

## Verification boundary
The reviewed sources document builder and governance behavior. They do not verify a universal in-flight plan editor or universal user pause/resume control.