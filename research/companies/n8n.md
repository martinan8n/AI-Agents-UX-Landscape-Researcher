# n8n — AI Agent and Agent Builder

**Research status:** Light refresh completed 2026-12-27  
**Website:** https://n8n.io  
**Category:** Workflow automation / agent builder

## Agent UX observations
n8n’s agent experience is grounded in explicitly composed workflows: builders choose models, tools, memory, and triggers, then inspect execution data through workflow runs. The evidence reviewed did not establish a separate long-running-agent task-control surface or resumable agent checkpoints.

- **Agent relevance:** Highly agentic.
- **Interaction model:** Workflow-based and workspace-based.
- **Long-running work:** Limited to Moderate; execution history is the durable activity surface.

## Reusable pattern mapping
| Pattern | Frequency | Evidence in product |
|---|---:|---|
| Inspectable execution trace | 25 | Workflow execution data supports run-output review. |
| Authority separated from agent autonomy | 16 | Builder explicitly composes model/tool/memory scope. |

## Refresh outcome
Checked the official AI-agent documentation, release/changelog surface, and public announcements on 2026-12-27. No material new, independently documented UX behaviour warranted a Feature or Pattern record.

## Evidence
- https://docs.n8n.io/advanced-ai/intro-tutorial/
- https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.agent/
- https://n8n.io/changelog/

## Screenshot candidate
**AI Agent node with tools, memory, and execution data** — configured scope paired with observable run output. Manual capture only.

Screenshot metadata location: `AI Agents UX Landscape/n8n/screenshots/`.