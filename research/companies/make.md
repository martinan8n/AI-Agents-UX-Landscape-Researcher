# Make — AI Agents

- **Website:** https://www.make.com
- **Category:** Visual workflow automation with agent capabilities
- **Agent relevance:** Moderately agentic — AI agents run inside explicit scenarios whose integrations and control flow remain visible.
- **Research date:** 2026-12-09

## Interaction and lifecycle
Users construct a scenario, configure an AI-agent step and its connections, run/test it, inspect scenario execution, then revise or deploy. The workflow canvas bounds autonomy through explicit triggers, routes, and integrations.

## UX observations
- **Scenario canvas as a control surface:** users can understand and edit the surrounding automation rather than delegating an entire opaque process.
- **Fallback model/provider connection:** October product updates document a fallback AI connection after primary-connection failure, making recovery a configured design decision.
- **Execution history:** scenario runs give users an inspectable operational record.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Automatic provider failover | Execute / Recover | https://www.make.com/en/blog/make-product-updates-october-2026 | High |
| Inspectable visual workflow | Plan / Execute / Review | https://www.make.com/en/help/scenarios | High |

## Evidence checked
- https://www.make.com/en/blog/make-product-updates-october-2026
- https://www.make.com/en/help/scenarios

## Screenshot candidate
**Scenario execution inspector after an agent-provider failure/fallback** — shows whether recovery and completed steps are legible.

## Refresh note
No newer public evidence after the prior record was strong enough to create a distinct pattern; existing provider-failover evidence remains the relevant recovery observation.