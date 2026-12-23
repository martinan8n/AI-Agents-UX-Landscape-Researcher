# Dify — Workflow Studio / New Agent

## Product
- **Website:** https://dify.ai
- **Category:** Open-source/self-hosted agent and workflow builder
- **Primary use case:** Build, deploy, reuse, and monitor agentic AI applications, workflows, and backend automations.
- **Agent relevance:** **Highly agentic.** Builders compose model/tool nodes, reusable agents and external agents into multi-step applications.
- **Interaction model:** Workflow-based and workspace-based.

## Observed agent UX
- The newer Agent experience creates a central agent page with configuration, publication state, status, creator, update time, and access points showing where an agent is reused.
- An agent can be published as a web app, exposed through an API, or reused across workflows; the access-point view helps a maintainer evaluate downstream impact before changing shared configuration.
- December collaboration material documents real-time canvas editing, comments, external-agent connection, trace/log export, and human-approval/oversight affordances.
- Workflow runs retain node-level inspection through Last Run and Variable Inspect.

## Lifecycle evidenced
Define shared agent or workflow → configure tools/context → test and inspect runs → assess reuse impact → publish → monitor/iterate.

## Long-running work
**Limited to moderate.** Run inspection and reusable shared capabilities are documented; durable user-facing autonomous task pause/resume was not verified.

## Refresh check — 2026-12-23
Checked the official Dify blog/release material and current official search. Materially new evidence is the centralized agent registry and access-point impact view, plus real-time collaboration and external-agent interoperability. Existing scoped-delegation and execution-trace patterns remain canonical.

## Evidence
- https://dify.ai/blog
- https://dify.ai/blog/introducing-new-dify-agent
- https://dify.ai/blog/dify-weekly-product-updates-dec-17-2026
- https://docs.dify.ai/en/guides/workflow

## Screenshot candidates
1. **Agent Console** — shared agent status, owner, update time, and publication state.
2. **Access Points** — web/API/workflow reuse and impact before a shared change.
3. **Collaborative workflow canvas** — comments, collaborators, nodes, and a test run.

## Verification boundary
The public sources do not establish a general long-running task pause/resume control plane.