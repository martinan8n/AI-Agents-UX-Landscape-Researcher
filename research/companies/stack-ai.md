# Stack AI

## Product
- **Website:** https://www.stack-ai.com
- **Category:** Enterprise AI workflow and agent platform
- **Primary use case:** Build AI workflows and agent teams connected to enterprise knowledge and systems.
- **Agent relevance:** Moderately agentic — workflows can include agent/tool execution and orchestrated specialist agents.
- **Interaction model:** Workflow-based.

## Interaction and lifecycle
Builders configure workflow context and tools; a flow may stop at a Slack approval request before continuation. Multi-Agent Teams assign orchestrated tasks to specialist agents with scoped instructions, knowledge, and tools. Verified lifecycle: configure → provide connected context → execute agents/tools → wait for approval when configured → continue or stop → inspect debug/error context.

## Agent UX observations
- **Side-effect-aware approval:** Slack can collect explicit approval before a workflow proceeds.
- **Node-level error explanation:** debugging documentation attaches errors to the originating workflow node.
- **Role-scoped delegation:** a coordinator can delegate work to scoped specialists; parallel task execution is documented.
- **Confirmed draft revision publishing:** the shared draft engine exposes conflicts/save failures, and publishing uses the specific revision the user confirmed.

## Long-running work
**Limited to moderate.** Parallel delegation is documented, but persistent end-user task progress, mid-run intervention, checkpoints, and recovery for an in-flight multi-agent task were not verified.

## Refresh check — 2026-12-17
Reviewed current official changelog, debugger documentation, and official announcement search. No material new agent-experience evidence was verified beyond the existing approval, debugging, delegation, and confirmed-draft record.

## Evidence
- https://www.stack-ai.com/integrations/slack-human-in-the-loop
- https://docs.stack-ai.com/knowledge-base/advanced/debugging-workflows
- https://web.dev.stack-ai.com/blog/introducing-multi-agent-teams-turn-one-ai-agent-into-a-team-of-specialists
- https://web.dev.stack-ai.com/changelog/mid-october-product-update

## Screenshot candidates
Manual-capture metadata target: `AI Agents UX Landscape/Stack AI/screenshots/index.md`.
1. **Slack approval plus waiting workflow** — decision request tied to paused execution.
2. **Debugger failed node** — error context at the originating node.
3. **Multi-Agent Team setup** — coordinator and specialist scope configuration.

## Verification boundary
Persistent memory, editable task plans, and an explicit long-running-task control surface were not verified.