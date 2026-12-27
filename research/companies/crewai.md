# CrewAI — CrewAI Flows

**Research status:** Light refresh completed 2026-12-27  
**Website:** https://www.crewai.com  
**Category:** Open-source multi-agent framework

## Agent UX observations
CrewAI provides code-first, role-based agents, delegated crews, tools, event-driven flows, asynchronous execution, and checkpoints. `human_feedback` can suspend a flow for approval, rejection, revision, or free-form input; feedback can arrive asynchronously through custom providers such as Slack or webhooks.

- **Agent relevance:** Highly agentic.
- **Interaction model:** Code-first, workflow-based, and event-driven.
- **Long-running work:** Extensive framework support through asynchronous kickoff, checkpoints, human feedback, and background replies.

## Reusable pattern mapping
| Pattern | Frequency | Evidence in product |
|---|---:|---|
| Durable async task control plane | 28 | Asynchronous runs and checkpointed resumption. |
| Side-effect-aware approval gate | 27 | Flow suspends for a named human outcome. |
| Inspectable execution trace | 25 | Tracing primitives for flow routes and replies. |

## Refresh outcome
Checked official documentation, GitHub releases, and public release material on 2026-12-27. No new UX mechanism requiring a Feature or Pattern record was verified.

## Evidence
- https://github.com/crewAIInc/crewAI/blob/main/docs/v1.14.7/en/concepts/flows.mdx
- https://github.com/crewAIInc/crewAI/blob/main/docs/v1.15.0/en/concepts/production-architecture.mdx
- https://github.com/crewAIInc/crewAI/releases

## Screenshot candidate
**Asynchronous human-feedback checkpoint** — suspension, feedback options, and resumption. Manual capture only.

Screenshot metadata location: `AI Agents UX Landscape/CrewAI/screenshots/`.