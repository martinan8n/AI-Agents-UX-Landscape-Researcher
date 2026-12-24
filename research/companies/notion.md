# Notion — AI Custom Agents

## Product
- **Website:** https://www.notion.com/help/custom-agents
- **Category:** Workspace automation agent
- **Primary use case:** Run scheduled and event-triggered work with explicitly scoped Notion and connected-app access.
- **Agent relevance:** Highly agentic — published agents run autonomously from workspace or Slack triggers and may delegate to authorized agents.
- **Last researched:** 2026-12-24

## Interaction model and lifecycle
**Workspace-based and background-asynchronous.** Builders configure authority, context, tools, triggers, model, and sharing; users start work in Chat or through a trigger; they inspect Activity and failures, then edit/rerun or restore configuration.

## Agent UX observations
- **Visible configuration before publish:** AI-assisted setup produces draft instructions, triggers, and access that the builder reviews and iterates before publishing.
- **Authority separated from autonomy:** Access to Notion resources, external apps, web, Slack channels, sharing roles, and models constrains where an agent can act.
- **Inspectable execution:** Activity shows triggers, step-level thought/action records, and errors for failed runs.
- **Cost boundary:** A workspace can set a spending cap for an individual Custom Agent; when credits are unavailable, agent runs pause until capacity is restored or reset.
- **Recoverable configuration:** Version history supports review and restoration of prior agent configurations.

## Long-running work
**Moderate.** Schedules and workspace events create retained background work with Activity history. A general end-user pause/resume control for a live run was not verified.

## Refresh result
The current help documentation confirms per-agent spending caps and an explicit pause condition when credits are unavailable. This strengthens the recorded budget-bound autonomy model; it does not establish a new general live-run control.

## Public evidence checked (2026-12-24)
- https://www.notion.com/help/custom-agents
- https://www.notion.com/help/how-ai-credits-work-for-custom-agents
- https://www.notion.com/help/best-practices-for-creating-and-optimizing-a-custom-agent
- https://www.notion.com/en-gb/releases/2026-12-16

## Screenshot candidates
1. **Agent draft before Publish** — instructions, triggers, access, and model to review.
2. **Activity failure inspection** — trigger, actions/thoughts, and error.
3. **Credit/spending cap control** — agent-level limit and resulting paused state.

## Verification boundary
The sources do not establish a universal end-user pause/resume control for a live Custom Agent run.