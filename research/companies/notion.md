# Notion — AI Custom Agents

## Product
- **Website:** https://www.notion.com/help/custom-agents
- **Category:** Workspace automation agent
- **Primary use case:** Run scheduled- and event-triggered work with explicitly scoped Notion and connector access.
- **Agent relevance:** Highly agentic — published agents act from workspace or Slack triggers and may delegate work to authorized agents.
- **Last researched:** 2026-12-18

## Interaction model and lifecycle
**Workspace-based and background-asynchronous.** Builders configure authority, context, tools, triggers, and sharing. Users start work from Chat or trigger it by schedule/event; they inspect Activity and errors, then edit/rerun or restore configuration. Verified lifecycle: configure authority/context → publish → trigger → inspect action/activity/error log → edit/rerun or restore.

## Agent UX observations
- **Authority separated from agent autonomy:** Per-agent resource access, external-app access, web toggle, Slack-channel scope, and sharing roles constrain what execution can reach.
- **Inspectable execution trace:** Activity records triggers, actions, and errors. Failed runs provide step-by-step thoughts/actions and error inspection.
- **Scoped delegation:** Builders authorize recipient agents and define handoff/return instructions.
- **Cost-visible operations:** Activity/Insights communicate per-run credit use and model/quality/credit trade-offs.
- **Model-governed autonomy:** December release material adds workspace-level model-selection controls, strengthening the administrative layer that bounds agent behavior.

## Long-running work
**Moderate.** Schedules and events create retained background work with activity history. General in-flight pause/resume was not verified.

## Evidence checked (2026-12-18)
- https://www.notion.com/help/custom-agents
- https://www.notion.com/help/custom-agents-sharing-and-permissions
- https://www.notion.com/help/buy-and-track-notion-credits-for-custom-agents
- https://www.notion.com/releases/2026-12-16

## Screenshot candidates
1. **Activity failure inspection** — trigger, actions, thoughts, and error trace.
2. **Tools and access configuration** — scoped Notion resources, apps, web, channels, and delegation recipients.
3. **Model-selection governance** — workspace-level model controls for agent operations.

## Verification boundary
The reviewed sources do not establish a general end-user pause/resume control for a live run.
