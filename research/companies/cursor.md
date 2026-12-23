# Cursor — Agent / Cloud Agents

## Product
- **Website:** https://cursor.com
- **Category:** Agentic coding environment
- **Primary use case:** Plan, implement, test, and return software changes from local or cloud execution.
- **Agent relevance:** **Highly agentic.** Cloud Agents execute multi-step coding work, use development tools, report progress, and return reviewable changes.
- **Interaction model:** Mixed editor, task-based, background-asynchronous, and collaborative.

## Observed agent UX
- Cloud Agents now support multiplayer collaboration across shared channels and work systems: teammates can add context or steer a running agent in-thread.
- The agent acknowledges work immediately and posts live status updates while it runs.
- Shared-surface Cloud Agents run under team-owned service accounts while using each participant’s authorization, attribution, and billing; personal credentials/resources are not exposed by default.
- Existing reviewable diff/PR-style handoff remains the control point between generated work and incorporation.

## Lifecycle evidenced
Delegate goal with repository context → run remotely → communicate live status → accept teammate context/steering → deliver reviewable change → merge, iterate, or reject.

## Long-running work
**Moderate.** Cloud work persists as a reviewable task and can be steered through shared surfaces. Universal pause/resume behavior was not verified.

## Refresh check — 2026-12-23
Checked the official changelog, Cloud Agents documentation, and current official search. Materially new evidence is team-owned execution identity plus permission-aware multiplayer steering and live progress. This reinforces existing authority-separation, durable-task, and inspectable-trace patterns without creating duplicates.

## Evidence
- https://cursor.com/changelog
- https://docs.cursor.com/en/background-agent/web-and-mobile
- https://cursor.com/changelog/agent-steering
- https://cursor.com/changelog/agent-team-service-accounts

## Screenshot candidates
1. **Shared-channel Cloud Agent** — live status and a teammate steering message.
2. **Team-owned service-account indicator** — agent identity/authorization boundary.
3. **Reviewable change set** — diff or PR handoff before merge.

## Verification boundary
The reviewed sources do not establish a universal pause/resume guarantee for all Cloud Agent runs.