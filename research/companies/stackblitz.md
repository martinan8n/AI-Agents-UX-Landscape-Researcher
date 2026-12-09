# StackBlitz — Bolt.new and Bolt Cloud

- **Website:** https://bolt.new
- **Category:** AI app builder
- **Agent relevance:** Moderately agentic — conversational generation and iteration operate against an app project with a live preview.
- **Research date:** 2026-12-09

## Interaction and lifecycle
A user describes an app, reviews the generated implementation in a live preview, gives corrections, and may publish/deploy. The agent experience is centered on rapid plan/generate/preview/iterate loops, not a verified long-running autonomous task system.

## UX observations
- **Live preview as a review surface:** grounds generated code/UI in a visible working artifact.
- **Conversational iteration anchored to a project:** users steer by requesting changes against persistent app context.
- **Publish after review:** retains a visible boundary between build output and deployment.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Artifact-first generated-result review | Execute / Review / Iterate | https://support.bolt.new | High |
| Project-anchored conversational iteration | Define / Execute / Redirect | https://support.bolt.new | Medium |

## Evidence checked
- https://bolt.new/blog
- https://support.bolt.new

## Screenshot candidate
**Bolt builder with prompt, live preview, and follow-up edit** — shows how the artifact acts as the agent’s shared review surface.

## Refresh note
No material, publicly verifiable change to long-running task controls was identified in the checked sources.