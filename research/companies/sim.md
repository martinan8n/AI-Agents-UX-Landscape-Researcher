# Sim — sim.ai

- **Website:** https://sim.ai
- **Category:** Visual AI-agent workflow builder
- **Agent relevance:** Highly agentic — agents are assembled from blocks with tools, execution controls, and deployment paths.
- **Interaction model:** Workflow-based / visual canvas.
- **Long-running work:** Moderate: wait steps, resume/cancel controls, live per-block state, and deployable workflows.

## UX observations

- Per-block live state and traces make the agent's execution legible within the workflow canvas.
- Error ports enable intentional recovery branches rather than collapsing the entire workflow into an opaque failure.
- Wait behavior and resumption/cancellation make asynchronous pauses explicit.
- Current official docs/changelog were checked on 2026-12-07; documented behavior continues to support block-level traceability and error-path recovery. No new duplicate pattern was added.

## Reusable pattern mapping

- **Inspectable execution trace**; **failure branch with safe retry semantics**; **durable async task control plane**; **explicit stateful wait**.

## Evidence

- https://docs.sim.ai
- https://sim.ai/changelog

## Screenshot candidates

Manual capture metadata target: `AI Agents UX Landscape/Sim/screenshots/index.md`.
- **Block-level run trace with error port** — show current state, error route, and recovery continuation.
