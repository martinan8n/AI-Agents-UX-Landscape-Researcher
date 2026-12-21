# ElevenLabs — ElevenAgents / Conversational AI

- **Website:** https://elevenlabs.io/conversational-ai
- **Category:** Voice conversational agent
- **Primary use case:** Deploy voice agents that converse with callers and invoke tools or knowledge-backed workflows.
- **Target users:** Customer support, sales, and operations teams building voice experiences.
- **Agent relevance:** Highly agentic — builders configure instructions, knowledge, and tools/APIs for agents that handle live conversations.
- **Interaction model:** Conversational at runtime; workspace-based for configuration, testing, and operational review.
- **Long-running / asynchronous work:** Limited to moderate. Conversation transcripts provide a persistent review artifact; no new asynchronous task-control behavior was verified in this refresh.

## Observed agent UX

- **Voice-agent tool configuration:** Builders configure system prompts, knowledge, and tool/API access for spoken interactions.
- **Call transcript review:** Conversation transcripts persist the customer/agent exchange for post-call review.
- **Test-backed configuration-change review:** Architect can use configuration, conversations, and test results to prepare a proposed change for review before shipment.

## State, control, and trust

- **State communication:** Runtime dialogue is visible as a transcript after the call; this differs from a generic chatbot answer because the transcript is a reviewable operational record.
- **Human control:** Configuration changes can be reviewed before publishing.
- **Trust and transparency:** Builders can relate configuration and test evidence to a proposed change.
- **Failure and recovery:** This refresh did not verify a new in-call failure or recovery interaction.

## Reusable UX patterns

| Pattern | Frequency | Evidence |
|---|---:|---|
| Evidence-grounded improvement-to-ship loop | 1 | https://elevenlabs.io/docs/eleven-agents/operate/architect |
| Inspectable execution trace | 25 | https://elevenlabs.io/docs/conversational-ai/overview |

## Evidence and refresh

- **Documented:** https://elevenlabs.io/docs/conversational-ai/overview
- **Documented:** https://elevenlabs.io/docs/eleven-agents/operate/architect
- **Checked in this refresh:** ElevenLabs Agents documentation and public product-update search on 2026-12-21.
- **Result:** No material new agent-UX evidence was identified; no feature or pattern record was added.

## Screenshot candidates

- **Conversation transcript review** — caller/agent turns plus follow-up review controls. Source: https://elevenlabs.io/docs/conversational-ai/overview
- **Architect review before publishing** — evidence, proposed configuration change, tests, and publish decision. Source: https://elevenlabs.io/docs/eleven-agents/operate/architect

## Confidence

High for the documented configuration, transcript, and Architect review behaviors.
