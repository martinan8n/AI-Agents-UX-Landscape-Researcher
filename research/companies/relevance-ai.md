# Relevance AI — Relevance AI Agents

- **Website:** https://relevanceai.com
- **Category:** Agent platform / agent operating system
- **Primary use case:** Build and operate multi-step AI agents for internal and customer workflows.
- **Target users:** Operations, go-to-market, and enterprise automation teams.
- **Agent relevance:** Highly agentic — the product supports configurable agents, tools, task execution, human approval, and task monitoring.
- **Last researched:** 2026-12-13

## Interaction model

**Mixed: workspace-based, task-based, and background-asynchronous.** Users configure agents and tools, run tasks, inspect task state, and intervene when an external action or remediation needs a decision.

## Observed lifecycle

Define goal → configure tools → run → inspect task state → collect human input or approval when needed → review result or recovery proposal.

## Material agent-UX observations

| Feature | Observation | Lifecycle | Confidence | Evidence |
|---|---|---|---|---|
| Tool-action human approval | Tool execution can wait for human approval before an external action proceeds. | Request approval / Execute | High | https://relevanceai.com/docs/human-approval |
| Persistent task management | Task state supports returning to work that outlives a single interaction. | Execute / Communicate progress | Medium | https://relevanceai.com/docs/tasks |
| Persisted human-input checkpoint | Slack Tasks can collect responses through a form or wizard and send the submitted answers back to the agent task. | Pause / Request input / Resume | High | https://relevanceai.com/docs/changelog |
| Task health and controlled recovery | Task alarms can prompt an AI agent to diagnose an issue and propose a correction for human approval. | Monitor / Recover / Request approval | High | https://relevanceai.com/docs/changelog |

## Reusable UX patterns

| Pattern | Frequency | Observation in Relevance AI | Lifecycle | Confidence |
|---|---:|---|---|---|
| Durable async task control plane | 28 | Tasks retain state for later inspection and re-entry. | Execute / Communicate progress | Medium |
| Side-effect-aware approval gate | 27 | Tool actions and corrective actions can be held for human approval. | Request approval / Execute | High |
| Inspectable execution trace | 25 | Earlier documented evaluations include trend views and failed-run drill-down. | Monitor / Review | Medium |
| Authority separated from agent autonomy | 16 | The agent can diagnose and suggest work while a human retains authority over consequential action. | Request approval / Recover | High |
| Rationale-backed continuous monitoring | 2 | Task alarms initiate diagnosis and a proposed remediation, complementing the existing monitoring evidence. | Monitor / Recover / Request approval | High |

## State, control, and trust

- **State communication:** Persistent task management gives a durable entry point; task alarms add a health signal. Detailed real-time tool activity was not verified in the reviewed material.
- **Human control:** Humans can approve tool actions and the documented corrective action proposed from an alarm.
- **Trust and transparency:** The verified evidence establishes an approval boundary and task-level monitoring. The exact diagnostic explanation UI and scope of action history remain unverified.
- **Context and memory:** The current official evidence confirms task-carried input returned from a Slack form or wizard; broader persistent memory behavior was not verified.
- **Failure and recovery:** Task alarms may launch diagnosis and propose a fix requiring approval. Automatic execution, retry policy, and rollback behavior were not verified.
- **Long-running/asynchronous work:** **Moderate.** Persistent tasks, human-input waits, and alarm-driven recovery imply work that can pause and resume across interactions.

## Evidence

- https://relevanceai.com/docs/human-approval — documented tool-level human approval.
- https://relevanceai.com/docs/tasks — documented task management.
- https://relevanceai.com/docs/changelog — documented Slack Tasks typed input and task health alarm updates, as reviewed on 2026-12-13.

## Screenshot candidates

1. **Slack task input checkpoint** — a form or wizard prompt and its response returning to the agent; pattern: Persisted human-input checkpoint; lifecycle: Pause / Request input / Resume; source: https://relevanceai.com/docs/changelog.
2. **Task health alarm with proposed fix** — alarm, diagnosis, and approval affordance; pattern: Rationale-backed continuous monitoring; lifecycle: Monitor / Recover / Request approval; source: https://relevanceai.com/docs/changelog.
3. **Tool approval prompt** — an agent task blocked on an external tool action; pattern: Side-effect-aware approval gate; lifecycle: Request approval; source: https://relevanceai.com/docs/human-approval.
4. **Task list or task detail** — durable task state and return-to-task controls; pattern: Durable async task control plane; lifecycle: Execute / Communicate progress; source: https://relevanceai.com/docs/tasks.

## Verification boundary

Planning UI, granular tool activity visibility, automatic remediation, retry semantics, and rollback behavior were not verified in the reviewed public material.
