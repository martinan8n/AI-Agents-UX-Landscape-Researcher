# Activepieces

- **Website:** https://www.activepieces.com
- **Category:** Open-source workflow automation with AI features
- **Agent relevance:** Moderately agentic — AI-powered steps execute inside permissioned, auditable flows.
- **Interaction model:** Visual workflow-based.
- **Long-running work:** Moderate to extensive: durable run history, checkpoint replay, and operational persistence.

## UX observations

- Approval mechanisms can gate risky actions, while write actions create audit evidence.
- Run history and model I/O retention make completed agent work inspectable within configured limits.
- Least-privilege draft actions and durable checkpoint replay support recovery without granting broad authority.
- Current official documentation and releases were checked on 2026-12-07; no materially new distinct UX pattern was verified beyond approvals, audit history, constrained authority, and replay.

## Reusable pattern mapping

- **Side-effect-aware approval gate**; **action history for delegated work**; **scoped tool authority**; **failure branch with safe replay semantics**.

## Evidence

- https://www.activepieces.com/docs
- https://github.com/activepieces/activepieces/releases

## Screenshot candidates

Manual capture metadata target: `AI Agents UX Landscape/Activepieces/screenshots/index.md`.
- **Approval-gated flow run with audit history** — show pending action, resulting event record, and replay context.
