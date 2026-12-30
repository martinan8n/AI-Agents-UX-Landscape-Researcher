# Salesforce — Agentforce

## Product
- **Website:** https://www.salesforce.com/agentforce/
- **Category:** Enterprise AI-agent platform and workflow operations
- **Primary use case:** Build, test, deploy, and govern customer and employee agents in Salesforce contexts.
- **Agent relevance:** **Highly agentic.** Agentforce supports specialized agents, controlled plans, knowledge/tool grounding, human escalation, pre-release evaluation, and long-horizon execution.
- **Interaction model:** Workspace-based with staged operational workflows.

## Observed agent UX
- Agent Script adds conditions and variables to natural-language instructions, turning parts of an intended service process into more explicit and inspectable control logic.
- Preview can simulate customer utterances and show the selected sub-agent, response behavior, and retrieved knowledge before live-record testing.
- Service agents can be migrated from a legacy builder into the newer Agentforce Builder rather than requiring a hard cutover.
- Agentforce Operations describes **long-horizon runtime** for agents working toward goals across days or weeks: it retains context across steps, adapts its plan as conditions change, and keeps human oversight available. This strengthens the evidence for durable work that remains governable rather than treating extended runtime as an opaque background job.
- Existing human review, test-center evaluation, reusable skills, and governed deployment evidence remains applicable.

## Lifecycle evidenced
Build/configure → scope instructions/knowledge/actions → simulate and test → deploy → execute staged or long-horizon work → escalate/review → observe and iterate.

## Long-running work
**Moderate.** Scheduled skills and operational task workflows are documented. Current Agentforce material additionally describes agents retaining context and adapting plans across goals that may take days or weeks, with human oversight. A complete universal end-user pause/resume task control plane was not verified.

## Refresh check — 2026-12-30
Checked official Agentforce platform material, official product information, and an official announcement search. Materially new evidence: long-horizon runtime is framed as goal-oriented execution across days or weeks with retained context, adaptive planning, and human oversight. Existing durable-task and oversight patterns were updated rather than duplicated.

## Evidence
- https://www.salesforce.com/agentforce/
- https://help.salesforce.com/s/articleView?id=release-notes.rn_sra_builder.htm&language=en_US&release=264&type=5
- https://help.salesforce.com/s/articleView?id=release-notes.rn_einstein_platform.htm&language=en_US&release=260&type=5
- https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release

## Screenshot candidates
1. **Agent Script preview** — simulated utterance, selected sub-agent, and knowledge result.
2. **Human-review task** — agent-filled fields awaiting correction/submission.
3. **Testing Center evaluation** — test definition and outcome before release.
4. **Long-horizon runtime / operations view** — goal progress, retained context, a changing plan, and human oversight if publicly visible.

## Verification boundary
The reviewed documentation is product documentation and product material rather than independent observation of all production UI states. The public sources do not verify a universal in-flight plan editor or universal user pause/resume control.