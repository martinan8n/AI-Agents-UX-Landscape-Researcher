# xAI — Grok Bot / Grok

## Product
- **Website:** https://docs.x.ai/grok-bot/get-started
- **Category:** Conversational agent workspace
- **Primary use case:** Delegate browser, connector, and cloud-computer work to role-specific Bots with enterprise controls.
- **Agent relevance:** Highly agentic — Bots use tools and computers, request approval, hand off sensitive steps, and can be scheduled.
- **Last researched:** 2026-12-18

## Interaction model and lifecycle
**Mixed conversational, workspace-based, and background-asynchronous.** A user defines an outcome and approval boundary in chat. A Bot works through configured tools or cloud computers, makes activity/questions/approval requests visible, and can become a reusable or scheduled routine.

## Agent UX observations
- **Graduated supervision and takeover:** Sign-in, passkey, 2FA, payment, or CAPTCHA work hands computer control to the user and resumes only after confirmation.
- **Durable async task control plane:** The sidebar distinguishes working, needs-attention, and unread activity; routines expose enable/pause/test/edit/delete, history, and outcome states.
- **Attributed approval cards:** Approval requests identify the Bot and requested instruction.
- **Authority separated from autonomy:** Team and enterprise controls govern sharing, managers, connectors, network, reviews, and cloud-agent spawning.

## Long-running work
**Extensive.** Routines, completion/input notifications, interruption controls, persistent cloud computers, and delegated cloud work provide a durable async model; exact scheduling limits were not verified.

## Evidence checked (2026-12-18)
- https://docs.x.ai/grok-bot/settings-and-notifications
- https://docs.x.ai/grok-bot/approvals-security-and-privacy
- https://docs.x.ai/grok-bot/skills-routines-and-automations
- https://docs.x.ai/grok-bot/team-bots
- https://docs.x.ai/grok-bot/teams-and-enterprises

## Refresh result
No materially new, publicly verifiable agent-UX behavior was located after the prior 2026-12-08 record. The documented state, control, and governance model remains current.

## Screenshot candidates
1. **Needs-attention approval card** — Bot identity, quoted request, approve/reject.
2. **Credential takeover state** — user completes sign-in, then signals the Bot to resume.
3. **Routine health and history** — enable/pause/test, prior runs, outcome, and next activity.
