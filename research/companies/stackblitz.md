# StackBlitz — Bolt.new and Bolt Cloud

- **Website:** https://bolt.new
- **Category:** AI application builder
- **Agent relevance:** Moderately agentic — conversational generation and iteration act on a persistent app project with a live preview.
- **Last researched:** 2026-12-25

## Interaction and lifecycle
A user describes a desired app, reviews the generated implementation in a live preview, asks for corrections, and may publish or deploy. The observable loop is goal → generate → inspect preview → redirect → publish; public evidence does not establish a durable background task queue or resumable autonomous-task lifecycle.

## UX observations
- **Live preview as a review surface:** generated code and UI are grounded in a working artifact instead of a text-only response.
- **Project-anchored conversational iteration:** follow-up requests operate against retained app context.
- **Publish after review:** deployment remains a visible boundary after generation and validation.
- **Refresh finding:** public help material continues to frame prompt-follow-up, preview, and project controls as the primary interaction; no materially new long-running task-control, pause/resume, or execution-trace UI was verified.

## Reusable patterns
| Pattern | Lifecycle | Evidence | Confidence |
|---|---|---|---|
| Artifact-first generated-result review | Execute / Review / Iterate | https://support.bolt.new | High |
| Project-anchored conversational iteration | Define / Execute / Redirect | https://support.bolt.new | Medium |

## Sources checked
- https://bolt.new/blog
- https://support.bolt.new
- https://bolt.new/blog/bolt-quick-start-guide-build-apps-with-ai
- Public announcement search on 2026-12-25.

## Screenshot candidate
**Bolt builder with prompt, live preview, and follow-up edit** — shows the generated artifact as a shared review surface. Manual capture candidate only.
