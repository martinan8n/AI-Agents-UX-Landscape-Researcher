# Flowise — Agentflow

## Product
- **Website:** https://flowiseai.com
- **Category:** Open-source low-code agent-flow builder
- **Primary use case:** Historically, build stateful single- and multi-agent workflows with tool use.
- **Agent relevance:** Historical product reference — Agentflow modeled multi-step agent workflows with tool and state configuration.
- **Last researched:** 2026-12-18

## Interaction model and lifecycle
A builder defines an Agentflow graph, configures models/tools/inputs, runs it, reads output, and edits/reruns. The prior public materials establish graph-based orchestration and output inspection; they do not establish user-facing durable-task pause/resume.

## UX observations retained for landscape reference
- **Graph-based agent definition:** Orchestration and potential handoffs are visible as editable nodes.
- **Execution inspection:** Run output supports diagnosing a flow rather than treating the agent as a black box.
- **Self-hosted deployment option:** Infrastructure choice remains with the user/team.

## Status update
Flowise announced a planned end-of-life path in March 2026, then archived the public repository on 2026-08-13. This record is retained as a historical UX reference; no ongoing product evolution should be inferred from older documentation.

## Long-running work
**Not verified / historical.** Prior release and documentation checks did not establish a durable autonomous-task control plane.

## Evidence checked (2026-12-18)
- https://github.com/FlowiseAI/Flowise/releases
- https://docs.flowiseai.com/using-flowise/agentflow
- https://github.com/FlowiseAI/Flowise/discussions/5552
- https://github.com/FlowiseAI/Flowise

## Screenshot candidate
**Historical Agentflow canvas with completed run** — nodes, data paths, and output together to illustrate the inspect-and-revise loop.
