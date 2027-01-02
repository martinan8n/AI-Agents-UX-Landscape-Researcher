# Gumloop — no-code agent and workflow builder

## Product
- **Website:** https://www.gumloop.com/
- **Category:** No-code agent/workflow builder
- **Primary use case:** Configure tool-using AI workflows and agents, then inspect and control their execution.
- **Agent relevance:** Highly agentic — builders compose tool-using AI work and can delegate sub-work.
- **Last researched:** 2027-01-02

## Interaction model and lifecycle
**Workflow-based, with task controls.** Users configure flows and tool authority, run them, inspect node-level logs, then intervene through queued/steering input, approval requests, and budget pauses. Evidenced stages include configuration, execution, progress communication, approval pause, recovery, resume, and result comparison.

## Agent UX observations
- **Run-level inspection:** Run Log shows node state, elapsed time, inputs, outputs, and loop iterations; history supports later review.
- **Scoped authority and cost controls:** Builders can allowlist individual tools and configure budget-related pauses or notifications.
- **Asynchronous attention surface:** Current changelog material describes agent questions and pending approvals surfaced above the composer, plus notifications for paused agent tasks.
- **Recovery controls:** Operators can resume at a selected node and compare runs/checkpoints.

## Long-running work
**Extensive.** Persistent flows, non-blocking subagents, run logs, budget pauses, approval inboxing, and paused-task notifications form a durable task-control surface.

## Refresh result
Checked official changelog, documentation, and public search on 2027-01-02. January material reinforced existing records for durable async task control, approval gates, inspectable traces, scoped tool authority, budget control, and steer-or-queue intervention. No duplicate Feature or Pattern was created.

## Public evidence checked
- https://www.gumloop.com/changelog
- https://docs.gumloop.com
- https://www.gumloop.com/blog/gumloop-product-updates-january-2027

## Screenshot candidates
1. **Node-level Run Log** — active state, elapsed time, inputs/outputs, and iterations.
2. **Tool-permission controls** — enable/disable tools for an agent.
3. **Approval or budget pause** — payload, decision controls, and resumption state.
4. **Agent attention inbox** — question or pending-approval state above the composer.

Manual capture candidates only; no screenshot is claimed or stored.