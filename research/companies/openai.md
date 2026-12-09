# OpenAI — ChatGPT Tasks and Work

- **Website:** https://chatgpt.com
- **Category:** Workspace and scheduled agentic assistant
- **Agent relevance:** Highly agentic — Tasks supports scheduled execution; Work brings tasks/files into a workspace context.
- **Research date:** 2026-12-09

## Interaction and lifecycle
A user defines a task and schedule or starts work in a workspace; the system retains task state, executes later, and presents a result/check-in. Users can review task status and modify or stop the task through the product surface. The exact tool-action trace available for every task was not verified.

## UX observations
- **Scheduled task as a durable object:** separates goal definition from eventual execution and completion.
- **Device/environment boundary:** public release notes state that local Work syncs tasks/files across supported devices while a task continues in its originating environment unless deliberately moved to cloud/Codex. This makes an operational boundary explicit rather than silently implying universal continuity.
- **Parallel work visibility:** release material documents progress and completed-task drill-down for multi-agent work.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Durable async task control plane | Define / Schedule / Execute / Resume | https://help.openai.com/en/articles/6825453-chatgpt-release-notes | High |
| Parallel worker progress rollup | Execute / Communicate progress / Review | https://help.openai.com/en/articles/6825453-chatgpt-release-notes | High |
| Environment boundary made explicit | Execute / Encounter unavailability / Recover | https://help.openai.com/en/articles/20093185-chatgpt-release-notes | High |

## Evidence checked
- https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- https://help.openai.com/en/articles/20093185-chatgpt-release-notes

## Screenshot candidate
**Scheduled task detail with schedule, current state, and latest result** — makes delayed execution and return-to-task behavior inspectable.

## Refresh note
No additional distinct UX pattern was added in this refresh.