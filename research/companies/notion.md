# Notion — AI Custom Agents

## Product
- **Website:** https://www.notion.com/help/custom-agents
- **Category:** Workspace automation agent
- **Primary use case:** Run scheduled- and event-triggered work with explicitly scoped Notion and connector access.
- **Agent relevance:** Highly agentic — published agents act from workspace/Slack triggers and can delegate work to authorized agents.

## Interaction model and lifecycle
**Workspace-based and background-asynchronous.** Builders configure agent access, tools, triggers, and sharing. Users can use Chat, inspect Activity, or alter Settings. Verified lifecycle: configure authority/context → publish → trigger by schedule/event → inspect action/activity/error log → edit/rerun or restore configuration.

## Agent UX observations
- **Authority separated from agent autonomy:** per-agent resource access, external app access, web toggle, Slack channel scope, and sharing roles constrain execution.
- **Inspectable execution trace:** activity records triggers, actions, and errors; failed runs provide step-by-step thoughts/actions and error inspection.
- **Scoped delegation:** builders authorize recipient agents and define handoff/return instructions.
- **Cost-visible operations:** Activity/Insights reports per-run credit use and model/quality/credit tradeoffs.

## Long-running work
**Moderate.** Schedules and events create background work with retained activity history. General in-flight pause/resume was not verified.

## Evidence
- https://www.notion.com/help/custom-agents
- https://www.notion.com/help/custom-agents-sharing-and-permissions
- https://www.notion.com/help/buy-and-track-notion-credits-for-custom-agents
- https://www.notion.com/releases/2026-10-13

## Screenshot candidates
1. **Activity failure inspection** — trigger, actions, and error trace.
2. **Tools and access configuration** — scoped resources/apps/web and delegation recipients.
3. **Agent edit attribution in version history** — inspectable and recoverable actions.

## Verification boundary
The reviewed official sources do not establish a general end-user pause/resume control for a live run.
