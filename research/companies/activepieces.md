# Activepieces

- **Website:** https://www.activepieces.com
- **Product:** Activepieces AI Agent Builder
- **Category:** Open-source workflow automation and AI-agent builder
- **Agent relevance:** Highly agentic — reusable agents can be configured with instructions, knowledge, and tool access, then used in flows.
- **Interaction model:** Mixed workspace/workflow builder.
- **Long-running work:** Moderate — persistent flow runs and execution history provide operational continuity.

## Refresh — 2026-12-16

Official product and release surfaces were checked. The agent builder documents an explicit edit-then-publish boundary: configuration changes remain drafts until the user publishes them. This is evidence of a reusable configuration-control mechanism, not a new landscape pattern; it maps to existing versioned/draft publishing and side-effect-control records.

## Agent UX observations

- Users configure an agent’s instructions, knowledge, and tools before it is used by a flow.
- Draft/publish separation gives a user an explicit control point before configuration changes affect the runnable agent.
- Flow history and approval-oriented controls remain the strongest evidence for inspectability and intervention during execution.

## Reusable pattern mapping

- **Confirmed draft revision publishing** (existing landscape feature)
- **Side-effect-aware approval gate** (existing landscape pattern)
- **Inspectable execution trace** (existing landscape pattern)

## Evidence

- https://www.activepieces.com/product/ai-agent-builder
- https://www.activepieces.com/docs
- https://github.com/activepieces/activepieces/releases

## Screenshot candidates

Manual-capture metadata folder: `AI Agents UX Landscape/Activepieces/screenshots/`.

- **Draft agent configuration before publish** — capture the draft/edit state and the publishing control; it demonstrates the boundary between experimentation and a live reusable agent.