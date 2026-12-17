# Windmill

## Product
- **Website:** https://www.windmill.dev
- **Category:** Open-source developer workflow platform with AI sessions
- **Primary use case:** Build, run, and operate developer workflows; AI sessions can plan and apply workspace changes through session tools.
- **Agent relevance:** Moderately agentic — AI sessions combine planning and tool-mediated workspace changes.
- **Interaction model:** Workspace-based; mixed code and visual workflows.

## Interaction and lifecycle
Verified lifecycle: define workspace context → review a proposed plan → execute tools or workflows → inspect logs, traces, or artifacts → diagnose/retry durable jobs. Approval forms can suspend a flow for human input.

## Agent UX observations
- **Plan review before execution:** AI Session Plan mode allows review and revision of an implementation plan before execution.
- **Inspectable execution trace:** approval forms, job logs, and tool-call traces make execution inspectable after the fact.
- **Durable asynchronous operations:** detached jobs, job history, retries, and resumable execution support work beyond a single synchronous interaction.
- **Context management:** AI Sessions documentation describes manual and automatic context compaction; this preserves important session facts while reducing context use.

## Long-running work
**Extensive platform support.** Durable jobs have logs, retry, and resumption support. A general end-user pause/resume control for a live AI session was not verified.

## Refresh check — 2026-12-17
Reviewed the official changelog, AI/AI Sessions documentation, and current official documentation search. No materially new, distinct end-user agent-control pattern was verified; the public record continues to support plan review, approval interruption, execution traces, durable jobs, and context compaction.

## Evidence
- https://www.windmill.dev/docs/ai
- https://www.windmill.dev/docs/core_concepts/ai_sessions
- https://www.windmill.dev/docs/flows/flow_approval
- https://www.windmill.dev/docs/core_concepts/jobs
- https://www.windmill.dev/changelog

## Screenshot candidates
Manual-capture metadata target: `AI Agents UX Landscape/Windmill/screenshots/index.md`.
1. **AI Session plan and artifact diff** — reviewable proposed work, tool activity, and changed artifact.
2. **Approval state in a flow** — human input required before continuation.
3. **Detached job history** — durable execution, retry, and diagnostic trace.

## Verification boundary
The reviewed sources do not establish an editable in-flight plan or a general end-user pause/resume control for a live AI session.