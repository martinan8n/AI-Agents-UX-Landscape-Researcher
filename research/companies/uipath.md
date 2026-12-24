# UiPath — Maestro Flow

## Product
- **Website:** https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/what-is-flow
- **Category:** Enterprise agent orchestration and durable workflow runtime
- **Primary use case:** Design, deploy, monitor, and recover processes combining AI agents, APIs, robots, data, documents, and people.
- **Agent relevance:** Highly agentic — Flow composes agent, automation, and human steps in durable controlled processes.
- **Last researched:** 2026-12-24

## Interaction model and lifecycle
**Workflow- and workspace-based.** Builders compose or generate a Flow, validate and publish it, then inspect live instances. Runtime users can view step and variable state and operate waits, retries, recovery, or cancellation.

## Agent UX observations
- **Generated-artifact review gate:** Autopilot can generate or edit Flow, BPMN, and Case artifacts; people review them before publication.
- **Durable runtime controls:** Live instances expose retry, cancel, pause, resume, migrate, and go-to controls.
- **Traceable state:** Instance steps, variables, duration, SLA information, alerts, and traces make long-running work inspectable.
- **Decision review:** Agent decisions can be bounded by explicit human review tasks.
- **Reusable recovery pattern:** Bulk operations show per-instance outcomes, while retry-only-failed-work and automatic debug runs make recovery visible before broad reruns.

## Long-running work
**Extensive.** Flow supports durable execution, waits, live-instance recovery, and operational controls rather than treating lengthy work as one opaque chat turn.

## Refresh result
No separately dated product announcement after 2026-12-18 was found. Current release notes and product documentation continue to document review, runtime recovery, and operational state controls; the record has been refreshed with the current evidence.

## Public evidence checked (2026-12-24)
- https://docs.uipath.com/release-notes/automation-cloud/2026.4
- https://docs.uipath.com/maestro/automation-cloud/latest/release-notes/december-2026
- https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/recovery
- https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/human-in-the-loop

## Screenshot candidates
1. **Live-instance operations** — state plus pause, resume, retry, cancel, and migrate.
2. **Agent decision with human review** — decision boundary and review task.
3. **Bulk recovery results** — per-instance status and retry-only-failed operation.

## Verification boundary
The sources document durable control, recovery, and review patterns. They do not prove persistent end-user memory or universal retry semantics across every integration.