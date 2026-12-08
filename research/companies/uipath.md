# UiPath — Maestro Flow

## Product
- **Website:** https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/what-is-flow
- **Category:** Enterprise agent orchestration and durable workflow runtime
- **Primary use case:** Compose, run, and recover processes combining agents, APIs, robots, documents, data, and people.
- **Agent relevance:** Highly agentic — the Flow canvas includes agent nodes and durable production execution.

## Interaction model and lifecycle
**Workflow-based / workspace-based.** A builder composes a process on a canvas or uses a coding agent to plan and build it, reviews the generated artifact, then publishes and monitors live instances.

**Verified lifecycle:** Define process → compose agents/tools/human steps → review/validate → publish/run → inspect step and variable state → pause/wait → retry, resume, migrate, cancel, or go to a selected point → review outcomes.

## Agent UX observations
- **Agent-authored artifact review gate:** Autopilot can plan, build, and edit Flow, BPMN, and Case projects from natural language; users review the generated flow, diagram, or case plan before running or publishing.
- **Durable async task control plane:** Live instances support monitoring plus retry, cancel, pause, resume, migrate, and go-to controls.
- **Inspectable execution trace:** Instance-level step/variable state, duration, SLA information, alerts, and traces communicate meaningful execution state.
- **Failure recovery:** Node error paths make connector failures explicit rather than representing non-2xx vendor responses as successful work.

## Long-running and asynchronous work
**Extensive.** Maestro Flow and Case use durable execution and support wait states and live-instance recovery. Current official material distinguishes short-running Maestro Automate from durable Flow; the same canvas can be used while runtime/instance-management tradeoffs remain explicit.

## Evidence
- https://docs.uipath.com/maestro/automation-cloud/latest/release-notes/september-2026
- https://docs.uipath.com/release-notes/other/latest/release-notes/on-premises-platform-2-2610-0
- https://docs.uipath.com/release-notes/other/latest/release-notes/cloud-platform-early-november-2026

## Screenshot candidates
1. **Autopilot project review** — generated Flow/BPMN/Case plan before run or publish; pattern: Agent-authored artifact review gate.
2. **Live-instance controls** — state plus pause, resume, retry, cancel, migrate, and go-to; pattern: Durable async task control plane.
3. **Flow canvas error path** — connector failure routed into an explicit error branch; pattern: Inspectable execution trace.

## Verification boundary
The sources are official documentation and release notes. Persistent end-user memory and the precise default retry semantics of every node were not verified.
