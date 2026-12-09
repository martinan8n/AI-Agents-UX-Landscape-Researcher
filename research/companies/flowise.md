# Flowise — Agentflow

- **Website:** https://flowiseai.com
- **Category:** Open-source low-code agent-flow builder
- **Agent relevance:** Highly agentic — Agentflow models multi-step agent workflows with tool and state configuration.
- **Research date:** 2026-12-09

## Interaction and lifecycle
A builder defines an Agentflow graph, configures models/tools and inputs, runs it, reads execution output, and edits/reruns. The checked release material describes builder and runtime improvements; it does not verify user-facing pause/resume controls for a durable autonomous task.

## UX observations
- **Graph-based agent definition:** makes orchestration and potential handoffs visible as editable nodes.
- **Execution inspection:** supports diagnosing a flow from its run output rather than treating the agent as a black box.
- **Self-hosted deployment option:** exposes infrastructure choice but leaves operational setup with the user/team.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Inspectable visual workflow | Define / Plan / Review | https://docs.flowiseai.com/using-flowise/agentflow | High |
| Run, inspect, revise | Execute / Review / Recover | https://docs.flowiseai.com/using-flowise/agentflow | Medium |

## Evidence checked
- https://github.com/FlowiseAI/Flowise/releases
- https://docs.flowiseai.com/using-flowise/agentflow

## Screenshot candidate
**Agentflow canvas with a completed run** — nodes, data paths, and output should be visible together to show the review loop.

## Refresh note
No distinct cross-landscape pattern was added; public changes checked did not establish a new long-running-task control interaction.