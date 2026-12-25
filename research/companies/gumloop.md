# Gumloop — no-code agent and workflow builder

- **Website:** https://www.gumloop.com/
- **Category:** No-code agent/workflow builder
- **Agent relevance:** Highly agentic — builders compose tool-using AI work and can delegate sub-work.
- **Last researched:** 2026-12-25

## Interaction and lifecycle
Users configure a flow and tool authority, execute it, inspect node/run logs, then intervene through queued or steering input and approval/limit pauses before resuming or comparing results. Gumloop documents persistent flows, non-blocking subagents, run-level recovery, budgets, and trigger alerts.

## UX observations
- **Node/run logs expose current and prior execution.**
- **Tool permissions and budget thresholds make authority explicit.**
- **Configured human input can be queued, used to steer a run, or left for agent handling.**
- **Refresh finding:** current changelog material documents an inbox above the composer for agent questions and pending approvals, plus notifications for paused agent tasks. This strengthens evidence for existing durable async task control, approval-gate, and steer-or-queue intervention patterns; it is not a new canonical pattern.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Scoped tool authority | Configure / Use tools | https://docs.gumloop.com | High |
| Side-effect-aware approval gate | Request approval / Pause / Resume | https://docs.gumloop.com | High |
| Budget-triggered pause | Execute / Pause / Resume | https://docs.gumloop.com | High |
| Inspectable execution trace | Execute / Communicate progress / Recover | https://docs.gumloop.com | High |
| Durable async task control plane | Execute / Pause / Resume / Review | https://docs.gumloop.com | High |
| Steer-or-queue intervention | Communicate progress / Redirect | https://docs.gumloop.com | High |

## Long-running work
**Extensive.** Persistent flows, non-blocking subagents, logs, run-level recovery, budget pauses, agent-question/approval inboxing, and paused-task notifications together create a durable control plane for unattended work.

## Sources checked
- https://www.gumloop.com/changelog
- https://docs.gumloop.com
- https://www.gumloop.com/blog
- Public announcement search on 2026-12-25.

## Screenshot candidates
Manual capture candidates: node-level Run Log; tool-permission controls; approval/budget pause; agent-question and pending-approval inbox; paused-trigger alert. No screenshot is claimed or stored.
