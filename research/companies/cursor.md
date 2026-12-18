# Cursor — Agent and Cloud Agents

## Product
- **Website:** https://cursor.com
- **Category:** Agentic coding environment
- **Primary use case:** Plan, implement, test, and deliver software changes locally or in remote cloud environments.
- **Agent relevance:** Highly agentic — agents plan and modify code, use development tools, and perform cloud work that returns for review.
- **Last researched:** 2026-12-18

## Interaction model and lifecycle
Users delegate a coding goal from the editor or Cloud Agent surface, supply repository context and constraints, observe progress, review resulting changes, and then apply, iterate, or reject them. Cloud execution separates lengthy work from foreground editor use.

## Agent UX observations
- **Cloud-agent progress and result review:** Background coding work remains a persistent, inspectable task rather than an opaque wait.
- **Reviewable change artifact:** Diff/PR-style review preserves a human decision point between generated work and incorporation.
- **Authority separated from agent autonomy:** Recent release material documents shared steering and team service-account support, distinguishing collaboration/agent authority from the single user who prompts it.
- **Live correction surface:** December editor updates document live task steering, enabling users to redirect an active coding task without discarding the task context.

## Long-running work
**Moderate.** Cloud Agents retain task progress and return work for review; the sources checked do not establish a universal pause/resume guarantee.

## Evidence checked (2026-12-18)
- https://cursor.com/changelog
- https://docs.cursor.com/cloud-agents
- https://cursor.com/changelog/agent-steering
- https://cursor.com/changelog/agent-team-service-accounts

## Screenshot candidates
1. **Cloud Agent task** — task state, workstream status, and a reviewable change set.
2. **Live steering** — active task context plus a user instruction that redirects execution.
3. **Diff/PR review** — generated change artifact before incorporation.
