# Salesforce — Agentforce

## Product
- **Website:** https://www.salesforce.com/agentforce/
- **Category:** Enterprise AI-agent platform and workflow operations
- **Primary use case:** Build, test, deploy, observe, and govern task-performing agents in Salesforce work contexts.
- **Agent relevance:** Highly agentic — agents use governed actions, can route work to human reviewers, and support reusable/scheduled skills.

## Interaction model and lifecycle
**Workspace-based with staged operational work.** Admins/builders configure agents, testing, approvals, and reusable skills. Workers can run, share, and optionally schedule skills.

**Verified lifecycle:** Build/configure → test → deploy → execute staged work → request human review when configured → return approved/rejected result → observe and iterate.

## Agent UX observations
- **Human reviewer co-assignment:** a human can be assigned to review an AI-agent task.
- **Side-effect-aware approval gate:** operational workflows can wait for content approval.
- **Reusable governed agent skills:** Coworker skills can be authored, run, shared, and optionally scheduled.
- **Pre-deployment evaluation:** Testing Center supports evaluation before release.

## Long-running work
**Moderate.** Scheduled skills and operational task workflow are documented. An end-user control plane with general pause/resume and granular activity trace was not verified in this pass.

## Evidence
- https://help.salesforce.com/s/articleView?id=platform.automate_afsc_ai_agent_human_review.htm&language=en_US&type=5
- https://help.salesforce.com/s/articleView?id=ai.agent_testing_center.htm
- https://help.salesforce.com/s/articleView?id=platform.afo_workflow_example.htm&language=en_US&type=5
- https://help.salesforce.com/s/articleView?id=release-notes.rn_agentforce_skills.htm&language=en_US&type=5

## Screenshot candidates
1. **Agentforce human-review task** — pending reviewer state and action.
2. **Testing Center evaluation** — agent test configuration and result.
3. **Coworker Skill workflow** — reusable skill scheduling/share control.

## Verification boundary
This record relies on Salesforce help documentation; the production UI was not independently observed.
