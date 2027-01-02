# UiPath — Maestro Flow

## Product
- **Website:** https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/what-is-flow
- **Category:** Enterprise agent orchestration and durable workflow runtime
- **Primary use case:** Design, deploy, monitor, and recover processes that combine agents, APIs, robots, data, documents, and people.
- **Agent relevance:** Highly agentic — Flow composes agent, automation, and human work in durable controlled processes.
- **Last researched:** 2027-01-02

## Interaction model and lifecycle
**Workflow- and workspace-based.** Builders compose or generate a Flow, validate and publish it, then operators inspect live instances. Evidenced stages: define goal, plan/build, review, publish, execute, communicate state, pause/resume, retry/cancel/migrate, and review result.

## Agent UX observations
- **Generated-artifact review gate:** Autopilot can generate or edit Flow/BPMN/Case artifacts from natural language; people review the generated artifact before running or publishing.
- **Durable runtime controls:** Live instances expose retry, cancel, pause, resume, migrate, and navigation controls.
- **Traceable process state:** Step and variable state, duration, SLA information, alerts, and traces make long-running work inspectable.
- **Human control:** Review tasks can bound agent decisions; operators can intervene in live instances rather than restart the whole process.

## Long-running work
**Extensive.** Public documentation continues to describe durable execution, explicit waiting, live instance recovery, and operator controls.

## Refresh result
Checked the official release notes, Maestro release notes/documentation, and public search on 2027-01-02. No newly verifiable interaction pattern beyond existing landscape records was found; the durable-control and review evidence remains current.

## Public evidence checked
- https://docs.uipath.com/release-notes/automation-cloud/2026.4
- https://docs.uipath.com/maestro/automation-cloud/latest/release-notes/december-2026
- https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/recovery
- https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/human-in-the-loop

## Screenshot candidates
1. **Live-instance operations** — state plus pause, resume, retry, cancel, and migrate controls.
2. **Generated-flow review** — proposed artifact and the review-before-publish boundary.
3. **Bulk recovery results** — per-instance status and retry-only-failed outcomes.

Manual capture candidates only; no screenshot is claimed or stored.