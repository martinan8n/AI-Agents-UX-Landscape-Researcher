# CrewAI — CrewAI Flows

- **Website:** https://www.crewai.com
- **Category:** Open-source multi-agent framework
- **Agent relevance:** Highly agentic — role-based agents, delegated crews, tools, event-driven flows, asynchronous execution, and checkpoints.
- **Interaction model:** Code-first and event-driven; application teams provide the end-user controls.
- **Long-running work:** Extensive framework support through asynchronous kickoff, checkpoints, human feedback, and background replies.

## UX observations

- `@human_feedback` can suspend a flow for approval, rejection, revision, or free-form input and route the result.
- Human feedback may arrive asynchronously through custom providers such as Slack or webhooks.
- Official release material continues to improve lifecycle/runner behavior, traces for flow routes/replies, bounded replanning, tool-loop prevention, and failure policies.

## Reusable pattern mapping

- **Durable async task control plane** — asynchronous runs and checkpointed resumption.
- **Side-effect-aware approval gate** — a flow pauses for a named human outcome.
- **Inspectable execution trace** — tracing primitives are documented; the UI is application-defined.
- **Failure branch with safe retry semantics** — recovery and failure policy are explicit framework concerns.

## Evidence

- https://github.com/crewAIInc/crewAI/blob/main/docs/v1.14.7/en/concepts/flows.mdx
- https://github.com/crewAIInc/crewAI/blob/main/docs/v1.15.0/en/concepts/production-architecture.mdx
- https://github.com/crewAIInc/crewAI/releases

## Verification boundary

Documented framework behavior; no standalone end-user operational UI was verified.

## Screenshot candidates

Manual capture metadata target: `AI Agents UX Landscape/CrewAI/screenshots/index.md`.
- **Asynchronous human feedback checkpoint** — show suspension, feedback options, and resumption; lifecycle: approval/resume.
