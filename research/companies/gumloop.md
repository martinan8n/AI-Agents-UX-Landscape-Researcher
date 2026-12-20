# Gumloop — no-code agent and workflow builder

**Research status:** Refreshed 2026-12-20  
**Website:** https://www.gumloop.com/  
**Category:** No-code agent/workflow builder

## Agent relevance
**Highly agentic.** Gumloop lets builders compose tool-using AI work and delegate sub-work. Its product surface includes execution logs, permissions, approval controls, limits, and recovery-oriented run handling.

## Interaction and lifecycle
- **Model:** Workflow-based, with agentic nodes and non-blocking subagents.
- **Observed lifecycle:** configure flow and tool authority → execute → inspect node/run log → intervene through queue/steer or an approval/limit pause → resume or compare run results.
- **Human control:** tool permissions are scoped; budgets can pause work; configured human input can be queued or used to steer an ongoing run.

## Materially refreshed evidence
December 2026 updates describe configurable human-input behavior for agentic runs: users may queue input, steer a run, or let the agent decide how to handle it. The same release cycle added alerts for stopped triggers. These updates reinforce existing landscape records: **Scoped tool authority**, **Side-effect-aware approval gate**, **Budget-triggered pause**, **Inspectable execution trace**, **Durable async task control plane**, and **Steer-or-queue intervention**. No duplicate feature or pattern was created.

## State, trust, and recovery
- Node-level logs make current and prior execution inspectable.
- Stopped-trigger alerts surface unattended-work failure outside the builder, providing a route back to diagnose and recover.
- Configurable message handling makes interruption policy explicit rather than leaving agent response timing implicit.

## Long-running work
**Extensive.** Persistent flows, non-blocking subagents, logs, run-level recovery, budget pauses, and trigger alerts constitute a durable control plane for unattended work.

## Evidence
- Documented — https://www.gumloop.com/changelog (December 2026: agent message policy and stopped-trigger alerts)
- Documented — https://docs.gumloop.com/
- Documented — https://www.gumloop.com/blog

## Screenshot candidates
Manual capture candidates remain the node-level Run Log, tool-permission controls, an approval/budget pause, agent input policy controls, and a stopped-trigger alert. No screenshot is claimed or stored in this record.
