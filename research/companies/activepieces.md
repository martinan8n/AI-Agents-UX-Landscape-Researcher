# Activepieces

- **Website:** https://www.activepieces.com
- **Product:** Activepieces AI Agent Builder
- **Category:** Open-source workflow automation and AI-agent builder
- **Agent relevance:** Highly agentic — reusable agents are configured with instructions, knowledge, and tools, then invoked in flows.
- **Interaction model:** Mixed workspace/workflow builder.
- **Long-running work:** Moderate — persistent flow runs and execution history support operational continuity.

## Refresh — 2026-12-22

Official product and documentation surfaces were rechecked. The product page documents an agent-builder configuration surface with **maximum steps**, **locked inputs**, knowledge sources, tools, and approval controls. A paused run can be retained for up to 30 days before resumption. These observations strengthen existing landscape coverage rather than establishing a new pattern.

## Agent UX observations

- **Goal and constraints:** Agent configuration exposes a maximum-step limit and input fields that can be locked, bounding execution and protecting selected parameters from runtime change.
- **Human control:** Approval controls retain an explicit intervention point for consequential work; configuration changes remain subject to the existing draft-to-publish boundary.
- **State and recovery:** Paused work has an explicit retention window, making interruption and later resumption a durable task-state concern rather than a transient chat state.
- **Trust and transparency:** Flow history and approvals remain the primary evidence for inspecting how configured agent work progressed.

## Reusable pattern mapping

- **Durable async task control plane** — persisted/paused execution and later re-entry; existing landscape pattern.
- **Side-effect-aware approval gate** — approval controls before delegated external action; existing landscape pattern.
- **Authority separated from agent autonomy** — locked inputs and tool/configuration boundaries constrain what an otherwise capable agent may alter; existing landscape pattern.
- **Inspectable execution trace** — flow history supports review and diagnosis; existing landscape pattern.

## Evidence

- https://www.activepieces.com/product/ai-agent-builder
- https://www.activepieces.com/docs
- https://github.com/activepieces/activepieces/releases

## Screenshot candidates

Manual-capture metadata folder: `AI Agents UX Landscape/Activepieces/screenshots/`.

- **Bounded agent configuration** — capture the agent configuration surface showing maximum steps, locked inputs, and approvals; demonstrates up-front constraints and authority boundaries.
- **Paused-run state** — capture a paused execution with its resume/retention information, if available; demonstrates durable async supervision.
