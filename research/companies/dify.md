# Dify — Workflow Studio

## Product
- **Website:** https://dify.ai
- **Category:** Open-source/self-hosted agent and workflow builder
- **Primary use case:** Build and deploy agentic AI applications, workflows, and backend automations.
- **Agent relevance:** Highly agentic — builders compose model and tool nodes into multi-step applications rather than delegating to an unbounded background worker.
- **Last researched:** 2026-12-18

## Interaction model and lifecycle
**Workflow-based.** Users build a workflow on a visual canvas, configure prompts, inputs, models, context, and tools, test it, inspect outputs/logs, revise, then publish. Verified lifecycle: define → configure context/tools → execute → inspect → edit/rerun → publish.

## Agent UX observations
- **Inspectable visual workflow:** Multi-step logic is explicit and editable before deployment.
- **Test before publish:** The test-and-iterate loop provides a review point before a workflow is relied upon in production.
- **Collaborative agent-building surface:** December material describes real-time workflow collaboration and the ability to work with external agents on the shared canvas. This is evidence of collaboration around an inspectable orchestration artifact, not evidence of a general autonomous background-task control plane.
- **Self-hosting and model configuration:** Environment and model choice remain builder-controlled, increasing configuration responsibility.

## Long-running work
**Limited.** Canvas-based test/rerun and run logs are documented. Durable autonomous-task pause/resume or checkpoint recovery was not verified.

## Evidence checked (2026-12-18)
- https://github.com/langgenius/dify/releases
- https://docs.dify.ai/en/guides/workflow
- https://dify.ai/blog/dify-weekly-product-updates-dec-17-2026

## Screenshot candidates
1. **Collaborative workflow canvas** — nodes, configured inputs, collaborators/external-agent interaction, and a completed test run.
2. **Test output and iteration** — workflow output/logs beside editable node configuration.

## Verification boundary
The sources do not establish user-facing controls for pausing, resuming, or recovering a durable autonomous task.
