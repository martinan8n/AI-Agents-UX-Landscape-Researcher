# Town

- **Website:** https://www.town.com
- **Category:** Personal AI assistant
- **Agent relevance:** Highly agentic — a persistent assistant can perform multi-step tasks against connected personal services.
- **Interaction model:** Conversational, task-based, and background-asynchronous.
- **Long-running work:** Extensive: durable task state, routine-step caching, artifact editing, and resume-oriented controls.

## UX observations

- Town maintains context over tasks and supports asynchronous work that can be revisited.
- Tasks can preserve progress between steps; artifact editing lets a user inspect and alter an intermediate result.
- Tool-level approval and read-only override concepts provide bounded delegated authority, complemented by action history.
- Official updates and documentation were checked on 2026-12-15; no materially new, separately verifiable interaction pattern was found beyond the existing durable-task and per-tool-control behavior.

## Reusable pattern mapping

- **Durable async task control plane**; **context-preserving task continuity**; **artifact-first review and edit**; **scoped tool authority**; **action history for delegated work**.

## Evidence

- https://www.town.com
- https://www.town.com/updates

## Screenshot candidates

Manual capture metadata target: `AI Agents UX Landscape/Town/screenshots/index.md`.
- **Paused task with editable artifact and tool permissions** — show work state, review surface, and authority setting.