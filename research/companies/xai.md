# xAI — Grok Bot / Grok

## Product
- **Website:** https://docs.x.ai/grok-bot/get-started
- **Category:** Conversational agent workspace
- **Primary use case:** Delegate browser, connector, and cloud-computer tasks to role-specific Bots with enterprise controls.
- **Agent relevance:** Highly agentic — Bots use tools/computers, request approvals, hand off sensitive steps, can be scheduled as routines, and may delegate cloud work.

## Interaction model and lifecycle
**Mixed conversational, workspace-based, and background-asynchronous.** The user gives an outcome and approval boundary in chat; a Bot uses configured tools/cloud computer and makes activity, questions, and approval requests visible. A result can become a reusable skill or scheduled/event-triggered routine.

**Verified lifecycle:** Define task → act with tools/computer → show activity/approval/question → user redirects, stops, or takes over credentials → resume → return result → reuse/schedule → inspect history/pause/test/edit/delete.

## Agent UX observations
- **Graduated supervision and takeover:** sensitive sign-in, passkey, 2FA, payment, or CAPTCHA work hands computer control to the user, then resumes only after confirmation.
- **Durable async task control plane:** sidebar distinguishes working, needs attention, and unread activity; routines expose enable/pause, test, edit/delete, history, and success/failure.
- **Attributed approval cards:** approvals identify the requesting Bot and requested instruction.
- **Authority separated from agent autonomy:** team/enterprise controls govern sharing, managers, connectors, network, reviews, and cloud-agent spawning.
- **Shared configuration with private interaction contexts:** Team Bots can be shared while private chats remain individual; runtime computer and connector account can vary by interaction context.

## Long-running work
**Extensive.** Routines, completion/input notifications, interruption controls, persistent cloud computers, and multi-computer delegation provide a durable asynchronous model; the exact scheduling/execution limits were not verified.

## Evidence
- https://docs.x.ai/grok-bot/settings-and-notifications
- https://docs.x.ai/grok-bot/approvals-security-and-privacy
- https://docs.x.ai/grok-bot/skills-routines-and-automations
- https://docs.x.ai/grok-bot/team-bots
- https://docs.x.ai/grok-bot/teams-and-enterprises

## Screenshot candidates
1. **Needs-attention approval card** — Bot identity, quoted instruction, approve/reject.
2. **Credential takeover state** — user completes sign-in, then signals completion to resume.
3. **Routine health/history** — pause, test, success/failure runs, and next activity.
4. **Team Bot connector-account choice** — explicit delegated identity/credential mode.

## Verification boundary
A named Bot is not necessarily a credential/security boundary because execution environments can be shared; this is a documented constraint, not a claim of a unified agent identity.
