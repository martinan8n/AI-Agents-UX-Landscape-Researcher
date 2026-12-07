# n8n — AI Agent and Agent Builder

- **Website:** https://n8n.io
- **Category:** Workflow automation with AI-agent nodes
- **Agent relevance:** Moderately agentic — builders compose tool-using agents within explicit workflows.
- **Interaction model:** Visual workflow-based / command-assisted.
- **Long-running work:** Moderate at platform level through queued executions and persisted execution data; user-facing agent recovery controls were not verified in this refresh.

## UX observations

- The AI Agent node expresses an agent inside an explicit workflow, connecting model, tools, memory, and downstream actions.
- Execution views provide run-level status and debugging evidence for workflow behavior.
- Official docs and release notes checked on 2026-12-07 include queue-mode reliability work around graceful shutdown/resume. This is operational resilience, not verified as an end-user agent pause/resume control.

## Reusable pattern mapping

- **Explicit tool/workflow composition**; **inspectable execution trace**; **durable execution resilience** (implementation-level evidence only).

## Evidence

- https://docs.n8n.io/advanced-ai/intro-tutorial/
- https://docs.n8n.io/advanced-ai/ai-agent-node/
- https://docs.n8n.io/hosting/scaling/queue-mode/
- https://docs.n8n.io/release-notes/

## Verification boundary

No new distinct end-user agent UX pattern was verified in this refresh.

## Screenshot candidates

Manual capture metadata target: `AI Agents UX Landscape/n8n/screenshots/index.md`.
- **AI Agent workflow execution** — show agent inputs, connected tools, and execution evidence.
