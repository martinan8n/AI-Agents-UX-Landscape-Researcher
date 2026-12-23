# Salesforce — Agentforce

## Product
- **Website:** https://www.salesforce.com/agentforce/
- **Category:** Enterprise agent platform and workflow operations
- **Primary use case:** Build, test, deploy, and govern customer and employee agents in Salesforce contexts.
- **Agent relevance:** **Highly agentic.** Agentforce supports specialized agents, controlled plans, knowledge/tool grounding, human escalation, and pre-release evaluation.
- **Interaction model:** Workspace-based with staged operational workflows.

## Observed agent UX
- Agent Script adds conditions and variables to natural-language instructions, turning parts of the intended service process into more explicit and inspectable control logic.
- Preview can simulate customer utterances and show selected sub-agent, response behavior, and retrieved knowledge before live-record testing.
- Service agents can be migrated from a legacy builder into the newer Agentforce Builder rather than requiring a hard cutover.
- Existing human review, test-center evaluation, reusable skills, and governed deployment evidence remains applicable.

## Lifecycle evidenced
Build/configure → scope instructions/knowledge/actions → simulate and test → deploy → execute staged work → escalate/review → observe and iterate.

## Long-running work
**Moderate.** Scheduled skills and operational task workflows are documented; a complete universal end-user task control plane was not verified.

## Refresh check — 2026-12-23
Checked official release notes, Agentforce platform updates, and official announcement search. Materially new evidence is the Agent Script/Preview workflow: controlled conditional instructions, visible sub-agent selection and knowledge grounding prior to production use.

## Evidence
- https://help.salesforce.com/s/articleView?id=release-notes.rn_sra_builder.htm&language=en_US&release=264&type=5
- https://help.salesforce.com/s/articleView?id=release-notes.rn_einstein_platform.htm&language=en_US&release=260&type=5
- https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release

## Screenshot candidates
1. **Agent Script preview** — simulated utterance, selected sub-agent, and knowledge result.
2. **Human-review task** — agent-filled fields awaiting correction/submission.
3. **Testing Center evaluation** — test definition and outcome before release.

## Verification boundary
The reviewed documentation is product documentation rather than independent observation of all production UI states.