# Windmill — AI Sessions / AI Agents

## Product
- **Website:** https://www.windmill.dev
- **Category:** Open-source, self-hostable developer workflow platform
- **Primary use case:** Build scripts, flows, apps, and agent-assisted workspace changes under review and deployment controls.
- **Agent relevance:** **Highly agentic.** AI Sessions can inspect workspace context, use tools and MCP servers, edit/test/deploy artifacts, and run parallel sessions.
- **Interaction model:** Workspace-based and task-based.

## Observed agent UX
- A session is bound to a workspace or optional fork, with live preview, artifact drafts, a unified diff, and deployment review.
- Modes make autonomy explicit: **Use** is read/run only; **Plan** blocks writes and hands over a plan for approval; **Use & build** can edit, test, and deploy. Tool autonomy is separately set to ask permission or automatic approval.
- Context is visible and editable in assistant settings: tools, skills, MCP servers, instructions, and linked files/folders. Inaccessible files show why.
- Sessions are listed with draft/unread cues, can run in parallel, and retain a reviewable artifact/deployment history.

## Lifecycle evidenced
Select workspace/fork and context → choose autonomy mode → investigate/plan → approve → draft/edit/test → inspect preview/diff → deploy or continue.

## Long-running work
**Extensive.** Sessions persist, parallel sessions can be revisited, and the platform supports background jobs and workflow runs. A general user-facing pause/resume button for every live session was not verified.

## Refresh check — 2026-12-23
Checked the official changelog, AI Sessions documentation, and current official documentation search. The newer material materially clarifies plan approval, context visibility, workspace/fork isolation, and policy-controlled tool autonomy.

## Evidence
- https://www.windmill.dev/changelog
- https://www.windmill.dev/docs/core_concepts/ai_sessions
- https://www.windmill.dev/docs/core_concepts/ai_generation
- https://www.windmill.dev/docs/core_concepts/mcp

## Screenshot candidates
1. **Plan approval card** — plan preview with Approve and implement / Keep planning.
2. **Assistant settings** — tools, skills, MCP connections, instructions, and linked context.
3. **AI Session diff and deploy** — draft changes alongside live preview.

## Verification boundary
The documentation does not establish an editable in-flight plan after approval or a universal pause/resume control for a running session.