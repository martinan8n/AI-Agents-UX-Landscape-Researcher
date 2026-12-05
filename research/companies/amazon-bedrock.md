# Amazon Web Services — Amazon Bedrock AgentCore

- **Website:** https://aws.amazon.com/bedrock/agentcore/
- **Category:** Enterprise agent build, deployment, and governance platform
- **Agent relevance:** Highly agentic
- **Last researched:** 2026-12-05

## Product and interaction model

Amazon Bedrock AgentCore provides managed runtime, identity, gateway, memory, observability, evaluation, and registry services for production agents. Its interaction model is developer-platform and background-asynchronous: builders configure runtime and controls rather than operate a single consumer-facing task monitor.

## Evidence-backed UX observations

- A hosted **Consent Portal** lets end users review and approve delegated access before the agent proceeds.
- Lifecycle hooks can allow or deny an invocation or tool call synchronously; non-blocking hooks notify external systems.
- Registry, observability, evaluation, and recommendations expose an operational control plane around deployed agents.
- Runtime sessions, persistent interactive shells, and streamed responses support ongoing work. A durable end-user task dashboard was not verified.

## Reusable UX patterns

| Pattern | Frequency | Lifecycle | Evidence |
|---|---:|---|---|
| Side-effect-aware approval gate | 27 | Request approval / use tools | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html |
| Inspectable execution trace | 24 | Execute / review | https://aws.amazon.com/bedrock/agentcore/ |
| Authority separated from agent autonomy | 16 | Delegate access / execute | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html |

## Feature: Hosted consent portal

**Problem:** an agent needs delegated access to a user-owned connected service.

**Solution:** a hosted authorization step presents requested access for user approval before the agent acts.

**Confidence:** High (documented).

## State, control, and recovery

The platform documents runtime and tool controls, lifecycle events, observability, and evaluation. It does not verify a consumer-oriented plan preview, pause/resume interaction, or task-level recovery UI.

## Screenshot metadata

See `AI Agents UX Landscape/Amazon Web Services/screenshots/index.md`.

## Sources checked

- https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html
- https://aws.amazon.com/bedrock/agentcore/