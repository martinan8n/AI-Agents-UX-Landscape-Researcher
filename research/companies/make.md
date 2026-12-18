# Make — AI Agents

## Product
- **Website:** https://www.make.com
- **Category:** Visual workflow automation with agent capabilities
- **Primary use case:** Build and operate agents that reason over knowledge and execute multi-step automation scenarios.
- **Agent relevance:** Highly agentic — AI Agents run within explicit scenarios whose triggers, routes, integrations, and error handling remain visible.
- **Last researched:** 2026-12-18

## Interaction model and lifecycle
Users construct a scenario, configure agent steps, tools, knowledge, subagents, and connections, test it, inspect execution, then revise or deploy. The scenario canvas bounds autonomy through explicit triggers, routes, and integrations.

## Agent UX observations
- **Scenario canvas as a control surface:** Surrounding automation stays inspectable and editable instead of delegating an entire opaque process.
- **Configurable recovery:** A documented fallback AI connection makes provider failure a deliberate builder decision.
- **Execution history:** Scenario runs provide an inspectable operational record.
- **Layered agent composition:** December updates describe a Maia build-and-debug assistant plus configurable subagents, tools, and skills. This strengthens existing evidence for scoped delegation within a builder-controlled automation artifact.
- **Assisted recovery explanation:** December updates describe AI-generated explanations of failed scenario runs; this is explanatory help, not proof that recovery is automatically applied.

## Long-running work
**Moderate.** Scheduled scenarios and execution history support asynchronous automation. The checked sources do not establish a general live agent pause/resume or durable task checkpoint model.

## Evidence checked (2026-12-18)
- https://www.make.com/en/blog/make-product-updates-december-2026
- https://www.make.com/en/blog/make-product-updates-november-2026
- https://www.make.com/en/help/scenarios
- https://www.make.com/en/help/ai-agents

## Screenshot candidates
1. **Agent scenario with subagent configuration** — canvas, scoped tools/skills, and connections.
2. **Failed-run explanation** — scenario execution details plus AI explanation of the failure.
3. **Fallback AI connection** — explicit recovery configuration before deployment.
