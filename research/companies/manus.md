# Manus

## Product
- **Website:** https://manus.im
- **Category:** General-purpose autonomous agent
- **Primary use case:** Multi-step research and task work, including scheduled execution.
- **Agent relevance:** Highly agentic — tasks can run, wait for user input, error, and recur through schedules.

## Interaction model and lifecycle
**Mixed conversational, workspace, and background-asynchronous.** A user configures a task/schedule with task, project, or web-app context. Verified lifecycle: configure → run → wait for clarification/confirmation when needed → return result/error → inspect run history → retry or use Investigate.

## Agent UX observations
- **Durable async task control plane:** schedules expose next run, prior runs, status, success rate, average duration, and pause/delete.
- **Failure branch with safe retry semantics:** failed scheduled jobs retry up to three times with exponential backoff; response/error logs remain available.
- **In-artifact intervention:** generated artifacts can be edited directly and sent back into the agent loop; generated applications support rollback.

## Long-running work
**Moderate.** Recurring schedules, pause/delete controls, completion/input webhooks, run history and retry are documented. Consumer task traces and a general in-flight pause/resume mechanism were not verified.

## Evidence
- https://open.manus.im/docs/v2/task-lifecycle
- https://manus.im/docs/website-builder/schedules
- https://manus.im/blog/manus-schedules
- https://manus.im/uk/blog/manus-1.5-release

## Screenshot candidates
1. **Schedule control plane** — status, next run, history, success rate, and pause/delete.
2. **Waiting-for-input state** — a task distinguishably waiting for clarification or confirmation.
3. **Generated-app version rollback** — reviewable recovery of an agent-authored artifact.

## Verification boundary
Step-by-step consumer traces/citations and editable in-flight plans were not verified from the official sources reviewed.
