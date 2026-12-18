# Manus

## Product
- **Website:** https://manus.im
- **Category:** General-purpose autonomous agent
- **Primary use case:** Run multi-step research and task work, including scheduled execution.
- **Agent relevance:** Highly agentic — tasks run asynchronously, may wait for user input or confirmation, retry after failure, and can recur through schedules.
- **Last researched:** 2026-12-18

## Interaction model and lifecycle
**Mixed conversational, workspace-based, and background-asynchronous.** A user configures a task and context. Verified lifecycle: configure → run → wait for clarification/confirmation when required → return result or error → inspect run history → retry or investigate. Schedule controls expose recurring work.

## Agent UX observations
- **Durable async task control plane:** Schedules expose next run, previous runs, status, success rate, average duration, and pause/delete controls.
- **Failure branch with safe retry semantics:** Failed scheduled jobs retry up to three times with exponential backoff while response/error logs remain available.
- **In-artifact intervention:** Generated artifacts can be edited and returned to the agent loop; generated applications support rollback.
- **Parallel-research capacity, not yet a verified control pattern:** December release notes describe wider research with more concurrent subagents on higher plans. The reviewed materials did not establish user-facing subagent assignment, aggregation, or interruption controls.

## Long-running work
**Moderate.** Recurring schedules, pause/delete, completion/input webhooks, run history, retry, and recovery are documented. A general in-flight pause/resume control was not verified.

## Evidence checked (2026-12-18)
- https://open.manus.im/docs/v2/task-lifecycle
- https://manus.im/docs/website-builder/schedules
- https://manus.im/blog/manus-schedules
- https://manus.im/blog/manus-1.6-release

## Screenshot candidates
1. **Schedule control plane** — status, next run, history, success rate, and pause/delete.
2. **Waiting-for-input state** — a task visibly awaiting clarification or confirmation.
3. **Generated-app rollback** — recovery of an agent-authored artifact.
