# Relevance AI — AI agent platform

**Research status:** Light refresh completed 2026-12-27  
**Website:** https://relevanceai.com  
**Category:** Agent platform / agent operating system

## Agent UX observations
Relevance AI supports configurable agents, tool execution, persistent task management, human approval, and task-health monitoring. A task may await human input; task alarms can trigger an AI diagnostic and a proposed correction for approval.

- **Agent relevance:** Highly agentic.
- **Interaction model:** Mixed workspace-based, task-based, and background-asynchronous.
- **Long-running work:** Moderate. Persistent tasks, input waits, and alarm-driven recovery provide return-to-work context.

## Reusable pattern mapping
| Pattern | Frequency | Evidence in product |
|---|---:|---|
| Durable async task control plane | 28 | Tasks retain state for later inspection and re-entry. |
| Side-effect-aware approval gate | 27 | Tool actions and proposed corrections can wait for approval. |
| Inspectable execution trace | 25 | Existing landscape evidence covers trend and failed-run inspection. |
| Authority separated from agent autonomy | 16 | Agent can diagnose/propose; a human retains consequential authority. |
| Rationale-backed continuous monitoring | 2 | Task alarms initiate diagnosis and proposed remediation. |

## Refresh outcome
Checked official task, human-approval, changelog, and public announcement material on 2026-12-27. The checked material reinforced already-recorded evidence; no semantic Feature or Pattern addition was warranted.

## Evidence
- https://relevanceai.com/docs/human-approval
- https://relevanceai.com/docs/tasks
- https://relevanceai.com/docs/changelog

## Screenshot candidates
- **Slack task input checkpoint** — a form/wizard response returning to an agent task.
- **Task health alarm with proposed fix** — alarm, diagnostic, and approval control.

Manual capture candidates only; no screenshot is claimed or stored. Screenshot metadata location: `AI Agents UX Landscape/Relevance AI/screenshots/`.