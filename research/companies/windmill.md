# Windmill

- **Website:** https://www.windmill.dev
- **Category:** Open-source developer workflow platform with AI sessions
- **Agent relevance:** Moderately agentic — AI sessions can plan and apply workspace changes using session tools.
- **Interaction model:** Workspace-based, mixed code and visual workflows.
- **Long-running work:** Extensive platform support: detached jobs, logs, retries, and resumable execution.

## UX observations

- AI Session Plan mode lets users inspect and revise an implementation plan before execution.
- Approval forms can halt a flow for human input; job logs and tool-call traces reveal execution.
- Detached jobs and job run history give persistent execution and post-hoc diagnosis.
- Current docs/changelog were checked on 2026-12-07; documented controls remain plan review, approvals, tool traces, artifacts/diffs, and durable jobs. No distinct new end-user agent-control pattern was verified.

## Reusable pattern mapping

- **Plan review before execution**; **side-effect-aware approval gate**; **inspectable execution trace**; **durable async task control plane**.

## Evidence

- https://www.windmill.dev/docs/ai
- https://www.windmill.dev/docs/flows/flow_approval
- https://www.windmill.dev/docs/core_concepts/jobs
- https://www.windmill.dev/changelog

## Screenshot candidates

Manual capture metadata target: `AI Agents UX Landscape/Windmill/screenshots/index.md`.
- **AI session plan with artifact diff** — show proposed plan, tool activity, and reviewable changed artifact.
