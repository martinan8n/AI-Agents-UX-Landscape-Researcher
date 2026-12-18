# UiPath — Maestro Flow

## Product
- **Website:** https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/what-is-flow
- **Category:** Enterprise agent orchestration and durable workflow runtime
- **Primary use case:** Design, deploy, monitor, and recover processes combining AI agents, APIs, robots, data, documents, and people.
- **Agent relevance:** Highly agentic — Flow composes agent, automation, and human steps in durable, controlled processes.
- **Last researched:** 2026-12-18

## Interaction model and lifecycle
**Workflow- and workspace-based.** Builders compose or generate a Flow, validate it, publish it, then inspect live instances. Verified lifecycle: define process → compose agents, tools, and human steps → review/validate → publish/run → inspect step and variable state → wait/pause/retry/resume/migrate/cancel → review outcome.

## Agent UX observations
- **Agent-authored artifact review gate:** Autopilot can generate or edit Flow, BPMN, and Case artifacts; the generated artifact remains reviewable before publication.
- **Durable async task control plane:** Live instances expose monitoring and operational controls including retry, cancel, pause, resume, migrate, and go-to.
- **Inspectable execution trace:** Instance-level steps, variables, duration, SLA information, alerts, and traces make durable work legible.
- **Decision and review controls:** December material describes built-in agent-decision patterns and human review tasks; this strengthens the existing evidence for explicit control around agentic process steps.

## Long-running work
**Extensive.** Flow supports durable execution, waits, live-instance recovery, and operational controls rather than treating a long process as an opaque chat turn.

## Evidence checked (2026-12-18)
- https://docs.uipath.com/maestro/automation-cloud/latest/release-notes/december-2026
- https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/ai-agent-decisions
- https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/human-in-the-loop
- https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/recovery

## Screenshot candidates
1. **Live-instance operations** — instance state plus pause, resume, retry, cancel, migrate, and go-to controls.
2. **Agent decision with human review** — an agent-generated decision bounded by an explicit review task.

## Verification boundary
The sources document durable control, recovery, and review patterns. Persistent end-user memory and default retry semantics for every connector were not verified.
