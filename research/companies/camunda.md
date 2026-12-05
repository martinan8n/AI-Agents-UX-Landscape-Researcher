# Camunda — AI Agent connector and AI Agent Task

- **Website:** https://camunda.com/
- **Category:** Governed agentic process orchestration
- **Last researched:** 2026-12-05

## Refresh finding

Camunda 8.10 release information documents real-time AI-agent visibility and productized AI Agent Task migration. This is material for the landscape because it strengthens an existing traceability/control pattern inside a business-process context.

## Agent UX observations

- Agent activity is surfaced in real time through operational monitoring rather than hidden behind a generic loading state.
- AI Agent Tasks package agent work into controlled BPMN process structures, retaining explicit process boundaries and operational visibility.
- This represents moderate asynchronous support: process work can persist and be monitored, but a consumer-style agent task inbox was not verified.

## Reusable pattern

| Pattern | Frequency | Evidence |
|---|---:|---|
| Inspectable execution trace | 24 | https://docs.camunda.io/docs/next/reference/announcements/release-notes/810/ |

## Sources checked

- https://docs.camunda.io/docs/next/reference/announcements/release-notes/810/
- https://docs.camunda.io/docs/components/modeler/bpmn/ai-agent-task/
- Public announcement search on 2026-12-05.

## Screenshot metadata

See `AI Agents UX Landscape/Camunda/screenshots/index.md`.