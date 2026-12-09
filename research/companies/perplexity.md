# Perplexity — Computer and Scheduled Tasks

- **Website:** https://www.perplexity.ai
- **Category:** Research assistant with asynchronous task capabilities
- **Agent relevance:** Highly agentic — product positioning includes multi-step research/computer work and tasks that can complete later.
- **Research date:** 2026-12-09

## Interaction and lifecycle
A user states a research or action goal, provides follow-up direction when needed, waits while the service gathers information or performs computer work, then returns to a synthesized result. Sources are central to reviewing research claims; the exact state model and user intervention guarantees vary by product surface and were not fully verified in the checked public material.

## UX observations
- **Source-backed final output:** lets a person evaluate research through citations rather than accepting a bare conclusion.
- **Asynchronous completion model:** supports work that outlasts a foreground chat turn.
- **Follow-up refinement:** keeps the user in the loop after an initial result without requiring a full restart.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Citation-backed research result | Produce result / Review | https://www.perplexity.ai/help-center | High |
| Durable async task control plane | Define / Execute later / Return to result | https://www.perplexity.ai/help-center | Medium |

## Evidence checked
- https://www.perplexity.ai/changelog
- https://www.perplexity.ai/help-center

## Screenshot candidate
**Completed task with sources and follow-up controls** — makes the handoff from background work to verification visible.

## Refresh note
No separately verifiable change in task controls was found after the previous research date.