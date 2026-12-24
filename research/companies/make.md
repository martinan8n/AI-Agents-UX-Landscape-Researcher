# Make — AI Agents

## Product
- **Website:** https://www.make.com
- **Category:** Visual workflow automation with agent capabilities
- **Primary use case:** Build and operate agents that reason over knowledge and execute multi-step automation scenarios.
- **Agent relevance:** Highly agentic — agents operate through explicitly configured scenarios, tools, sub-agents, connections, routes, and error handling.
- **Last researched:** 2026-12-24

## Interaction model and lifecycle
**Mixed workflow- and workspace-based.** Builders configure an agent in a scenario, test it, inspect runs, then revise or deploy it. The scenario canvas retains explicit triggers, routes, connections, and downstream actions around agent reasoning.

## Agent UX observations
- **Canvas-bounded autonomy:** Scenario structure remains visible and editable rather than delegating the entire process to an opaque chat session.
- **Configured recovery:** A fallback AI connection can be configured for provider failure.
- **Execution visibility:** Make presents a visual source of truth for configuration and agent activity across the business.
- **Governance boundary:** Make documents scoped API endpoints, locked connections, credential controls, and audit logs as controls around agent access.

## Long-running work
**Moderate.** Scheduled scenarios and run history support asynchronous automation. The checked sources do not establish a universal in-flight agent pause/resume checkpoint model.

## Refresh result
No new publicly documented interaction, state, control, recovery, or asynchronous-work behavior was found after the prior research date. Make’s December documentation continues to require users to review agents and scenarios when recommended models change, reinforcing configuration review at a model/cost boundary.

## Public evidence checked (2026-12-24)
- https://help.make.com/make-ai-credit-usage-and-models-update-on-dec-10
- https://www.make.com/blog/a-lookback-at-2026-at-make
- https://www.make.com/blog/waves26-the-glass-box-for-the-agentic-era

## Screenshot candidates
1. **Scenario execution panel** — run state, module outputs, and failure inspection.
2. **Agent configuration with fallback connection** — explicit recovery configuration before deployment.
3. **MCP Toolbox activity log** — attributable tool activity and scoped integration access.

## Verification boundary
The sources support visual orchestration, governance, inspection, and configurable recovery. They do not verify a general live pause/resume control for every AI-agent run.