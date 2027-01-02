# OpenAI — ChatGPT Tasks and Work

## Product
- **Website:** https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt
- **Category:** Conversational work assistant with scheduled background tasks
- **Primary use case:** Turn prompts into recurring or one-off scheduled tasks, and extend work through connected tools and workspace context.
- **Agent relevance:** Highly agentic — ChatGPT can execute scheduled task instructions asynchronously and notify the user when outcomes are ready.
- **Last researched:** 2027-01-02

## Interaction model and lifecycle
**Conversational and background-asynchronous.** The user gives an instruction and timing; ChatGPT confirms/schedules it, executes later, sends a completion notification, and lets the user manage or edit tasks from settings.

## Agent UX observations
- **Durable scheduled-task object:** Tasks are persistent, visible in a task-management surface, and can be modified or deleted.
- **Outcome notification:** Completion is communicated via push or email notifications when the user is offline.
- **Bounded asynchronous execution:** Official task documentation retains eligibility, task limits, and product restrictions, clarifying the scope of autonomous behavior.
- **Workspace context and control:** Work-oriented use retains a conversational context model; this refresh did not verify a separate public action-history or agent-identity model for work execution.

## Long-running work
**Moderate.** Scheduled and recurring execution is persistent and asynchronous, though the public task interface does not document granular pause/resume or live tool traces.

## Refresh result
Checked official ChatGPT release notes, Tasks help, OpenAI product documentation, and public search on 2027-01-02. No materially new, non-duplicative pattern was verified beyond the existing durable-async task-control record.

## Public evidence checked
- https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt
- https://help.openai.com/en/articles/11664329-chatgpt-release-notes
- https://openai.com/index/introducing-tasks-in-chatgpt/

## Screenshot candidates
1. **Task scheduling confirmation** — prompt, timing, and scheduled state.
2. **Tasks management surface** — edit/delete controls and persisted task list.
3. **Completion notification** — handoff from background work to user attention.

Manual capture candidates only; no screenshot is claimed or stored.