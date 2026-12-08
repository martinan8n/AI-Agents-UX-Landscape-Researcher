# Stack AI

## Product
- **Website:** https://www.stack-ai.com
- **Category:** Enterprise AI workflow and agent platform
- **Primary use case:** Build AI workflows and agent teams connected to enterprise knowledge and systems.
- **Agent relevance:** Moderately agentic — workflows can include agent/tool execution and orchestrated specialist agents.

## Interaction model and lifecycle
**Workflow-based.** Builders configure workflow context and tools; a workflow can stop at a Slack approval request before continuing. Multi-Agent Teams assigns orchestrated tasks to specialist agents with scoped instructions, knowledge, and tools.

**Verified lifecycle:** Configure → provide connected knowledge/context → execute agents/tools → wait for approval when configured → continue or stop → inspect debug/error context.

## Agent UX observations
- **Side-effect-aware approval gate:** Slack can capture an explicit approval before workflow continuation.
- **Node-level error explanation:** debugging documents errors at the originating workflow node.
- **Role-scoped delegation:** a coordinating agent delegates work to scoped specialists; parallel task execution is documented.

## Long-running work
**Limited to moderate.** Parallel delegation is documented, but end-user progress state, intervention behavior, checkpointing, and recovery of an in-flight multi-agent task were not verified.

## Evidence
- https://www.stack-ai.com/integrations/slack-human-in-the-loop
- https://docs.stack-ai.com/knowledge-base/advanced/debugging-workflows
- https://web.dev.stack-ai.com/blog/introducing-multi-agent-teams-turn-one-ai-agent-into-a-team-of-specialists

## Screenshot candidates
1. **Slack approval plus waiting workflow** — clearly link the decision request to paused execution.
2. **Debugger failed node** — show error context attached to the originating node.
3. **Multi-Agent Team setup** — coordinator and specialist scope configuration.

## Verification boundary
Persistent memory, editable task plans, and an explicit long-running task control surface were not verified.
