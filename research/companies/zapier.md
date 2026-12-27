# Zapier — AI automation agents

**Research status:** Light refresh completed 2026-12-27  
**Website:** https://zapier.com/agents  
**Category:** Workflow-based AI automation

## Agent UX observations
Zapier combines natural-language agent/task definition with Zap construction, testing, deployment, and durable run monitoring. Persistent automation moves work beyond a single chat response, while run history and attention states make execution inspectable.

- **Agent relevance:** Moderately agentic. Evidence supports multi-step automation creation and operation; autonomous-repair authority remains configuration-dependent.
- **Interaction model:** Mixed conversational and workflow-based.
- **Long-running work:** Moderate. Persistent Zaps retain activity and recovery context after initial task definition.

## Reusable pattern mapping
| Pattern | Frequency | Evidence in product |
|---|---:|---|
| Durable async task control plane | 28 | Persistent automation and run-state/history surfaces. |
| Side-effect-aware approval gate | 27 | Approval settings and task limits constrain consequential actions. |
| Inspectable execution trace | 25 | Run history supports review of workflow activity. |

## Refresh outcome
Checked the official product/help material and public product-update surface on 2026-12-27. No newly verifiable UX mechanism beyond the existing landscape coverage was found, so no Feature or Pattern record was created.

## Evidence
- https://zapier.com/agents
- https://help.zapier.com/hc/en-us/articles/29134280990989-How-to-use-Zapier-Agents
- https://help.zapier.com/hc/en-us/articles/22452593186957-Use-AI-to-build-your-Zap
- https://zapier.com/blog/whats-new/

## Screenshot candidate
**Agent-to-Zap build and run history** — show goal definition, generated automation, and task/run state. Manual capture only; no screenshot is claimed or stored.

Screenshot metadata location: `AI Agents UX Landscape/Zapier/screenshots/`.