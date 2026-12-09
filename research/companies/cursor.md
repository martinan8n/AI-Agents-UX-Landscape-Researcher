# Cursor — Agent and Cloud Agents

- **Website:** https://cursor.com
- **Category:** Agentic coding environment
- **Agent relevance:** Highly agentic — an agent can plan, modify code, use development tools, and run cloud work that returns for review.
- **Research date:** 2026-12-09

## Interaction and lifecycle
Users delegate a coding goal from the editor or cloud-agent surface, supply repository context and constraints, observe progress, review produced changes, then apply, iterate, or reject them. Cloud execution separates task duration from active foreground use.

## UX observations
- **Cloud-agent progress and result review:** makes background coding work a persistent, inspectable task rather than an opaque wait.
- **Diff/PR-style change review:** preserves a human decision point between generated work and incorporation.
- **Shared steering and team identity:** current public release notes describe collaborative control and team service-account support; this is evidence that agent authority and the individual prompting it can be separated.

## State, control, and recovery
Progress and completed work are inspectable; review happens through code changes rather than prose only. Users can redirect the work through follow-up instructions and choose whether to accept changes. The checked material does not verify a general-purpose checkpoint/resume guarantee.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Parallel worker progress rollup | Execute / Communicate progress / Review | https://cursor.com/changelog | High |
| Reviewable change artifact | Review / Confirm | https://docs.cursor.com/cloud-agents | High |
| Authority separated from agent autonomy | Define authority / Execute / Review | https://cursor.com/changelog | Medium |

## Evidence checked
- https://cursor.com/changelog
- https://docs.cursor.com/cloud-agents

## Screenshot candidate
**Cloud Agent task with progress and a reviewable change set** — show task state, workstream status, and the handoff to diff/PR review.

## Refresh note
Current release material added evidence for collaborative steering and team-scoped service identity. It strengthens an existing landscape pattern; no duplicate pattern record was created.