# OpenAI — ChatGPT Tasks and Work

- **Website:** https://chatgpt.com
- **Category:** Workspace and scheduled agentic assistant
- **Agent relevance:** Highly agentic — Tasks supports scheduled execution and Work brings tasks and files into workspace context.
- **Last researched:** 2026-12-25

## Interaction and lifecycle
A user defines a task and either schedules it or begins workspace work. The system retains task state, executes later, and returns a result or check-in. Users can inspect, modify, or stop tasks through the product surface. A complete tool-by-tool action trace for every task is not publicly verified.

## UX observations
- **Scheduled task as a durable object:** task definition is separated from later execution and completion.
- **Parallel-worker progress roll-up:** public release material documents progress and completed-task drill-down for multi-agent work.
- **Environment boundary made explicit:** Work syncs tasks/files across supported devices while task execution can remain bound to its originating environment unless deliberately moved to cloud/Codex.
- **Refresh finding:** checked release notes add evidence to these existing patterns; no distinct new cross-product UX pattern was added.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Durable async task control plane | Define / Schedule / Execute / Resume | https://help.openai.com/en/articles/6825453-chatgpt-release-notes | High |
| Parallel worker progress roll-up | Execute / Communicate progress / Review | https://help.openai.com/en/articles/6825453-chatgpt-release-notes | High |
| Environment boundary made explicit | Execute / Encounter unavailability / Recover | https://help.openai.com/en/articles/20093185-chatgpt-release-notes | High |

## Sources checked
- https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- https://help.openai.com/en/articles/20093185-chatgpt-release-notes
- Public announcement search on 2026-12-25.

## Screenshot candidate
**Scheduled-task detail with schedule, current state, and latest result** — makes delayed execution and return-to-task behaviour inspectable. Manual capture candidate only.
