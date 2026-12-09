# Dify — Workflow Studio

- **Website:** https://dify.ai
- **Category:** Open-source/self-hosted agent and workflow builder
- **Agent relevance:** Highly agentic — users compose LLM applications and multi-step workflows with model/tool nodes rather than delegating an unbounded background worker.
- **Research date:** 2026-12-09

## Interaction and lifecycle
Users build a workflow on a visual canvas, provide prompts, inputs, model choices and tool configuration, then test and publish it. Observable lifecycle is: define → configure context/tools → execute → inspect outputs/logs → edit and rerun → publish. Long-running autonomous task control is not verified in the checked public release material.

## UX observations
- **Visual workflow composition:** keeps multi-step agent logic inspectable and editable before deployment.
- **Test-and-iterate loop:** supports review of an execution result before a workflow is relied upon in production.
- **Self-hosting and model configuration:** puts environment and model choice under the builder’s control, increasing configuration responsibility.

## State, control, and recovery
Canvas structure communicates intended execution; run output/log views provide post-execution evidence. Users retain control through editing, testing and rerunning. Public material checked did not verify pause/resume or durable background-task checkpoints.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Inspectable visual workflow | Define / Plan / Review | https://docs.dify.ai/en/guides/workflow | High |
| Test before publish | Execute / Review / Confirm | https://docs.dify.ai/en/guides/workflow | High |

## Evidence checked
- https://github.com/langgenius/dify/releases
- https://docs.dify.ai/en/guides/workflow

## Screenshot candidates
1. **Workflow canvas and test output** — show nodes, configured inputs, and a completed run; illustrates pre-publication inspection. Source: https://docs.dify.ai/en/guides/workflow

## Refresh note
No materially new, publicly verifiable agent-UX change was identified after the previous record date in the checked release and documentation sources.