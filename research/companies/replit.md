# Replit — Agent

- **Website:** https://replit.com
- **Category:** Agentic application builder
- **Agent relevance:** Highly agentic — Agent can take a software goal through implementation and a runnable app artifact.
- **Research date:** 2026-12-09

## Interaction and lifecycle
A user describes a software goal, agent work produces an implementation, the user checks the running preview and source/project state, then iterates or deploys. Background execution is relevant to longer builds, but the checked public sources did not verify an explicit universal pause/resume checkpoint contract.

## UX observations
- **Runnable output as verification:** the user can assess agent work in a live app instead of reviewing text alone.
- **Project-centered iteration:** follow-up requests operate against retained application context.
- **Deployment boundary:** publishing follows a reviewable build artifact rather than being inseparable from generation.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Artifact-first generated-result review | Execute / Review / Iterate | https://docs.replit.com/replitai/agent | High |
| Project-anchored conversational iteration | Define / Execute / Redirect | https://docs.replit.com/replitai/agent | Medium |

## Evidence checked
- https://replit.com/blog
- https://docs.replit.com/replitai/agent

## Screenshot candidate
**Replit Agent build with live preview and follow-up instruction** — show the produced artifact as the principal review surface.

## Refresh note
No materially new asynchronous-control behavior was verified in the checked public release/docs sources.