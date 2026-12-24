# Replit — Agent

## Product
- **Website:** https://replit.com
- **Category:** Agentic application builder
- **Primary use case:** Turn a software goal into an implemented, runnable application artifact.
- **Agent relevance:** Highly agentic — Agent can take a software goal through implementation and a runnable app artifact, with review and follow-up work retained in the project.
- **Last researched:** 2026-12-24

## Interaction model and lifecycle
A user describes a software goal; Agent creates or revises an implementation; the user reviews a runnable preview and project state; then they iterate, deploy, or scope a repair. Cloud Agents extend this loop into asynchronous pull-request work.

## Agent UX observations
- **Runnable output as verification:** A live application lets users assess agent work as a working artifact, not only as text or a diff.
- **Project-anchored iteration:** Follow-up requests operate on retained application context.
- **Review finding to repair loop:** Cloud Agents can work in the background, open a pull request, receive human or automatic review feedback, and return to Agent to address specific findings.
- **Post-deployment supervision:** Work is visible through a pull-request artifact and merge/review workflow rather than being implicitly published when generation ends.

## Long-running work
**Moderate.** Cloud Agents provide asynchronous coding work and a durable PR review artifact. The checked sources do not verify a universal in-flight pause/resume or checkpoint contract.

## Refresh result
No separately dated announcement after 2026-12-19 was found. Current documentation reinforces a PR-mediated background-agent review and repair loop, which is now mapped to the cross-product review-to-repair pattern.

## Public evidence checked (2026-12-24)
- https://replit.com/blog/introducing-replit-cloud-agents
- https://docs.replit.com/replitai/agent
- https://docs.replit.com/updates/2026/12/agent-review-workflow

## Screenshot candidates
1. **Cloud Agent PR** — generated code, review comments, and background-work artifact.
2. **Agent build with live preview** — runnable output as the principal review surface.
3. **Review finding returned to Agent** — scoped repair after review feedback.

## Verification boundary
The sources support a PR-based review and repair loop, but not a universal pause/resume checkpoint interface.