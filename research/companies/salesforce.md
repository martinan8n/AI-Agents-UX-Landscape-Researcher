# Salesforce — Agentforce

## Product
- **Website:** https://www.salesforce.com/agentforce/
- **Category:** Enterprise AI-agent platform and workflow operations
- **Primary use case:** Build, test, deploy, observe, and govern task-performing agents in Salesforce work contexts.
- **Agent relevance:** Highly agentic — agents use governed actions, can route work to human reviewers, and support reusable or scheduled skills.
- **Interaction model:** Workspace-based with staged operational work.

## Interaction and lifecycle
Admins and builders configure agents, tests, approvals, and reusable skills; workers run, share, and optionally schedule skills. Verified lifecycle: build/configure → test → deploy → execute staged work → request human review when configured → return approved/rejected result → observe and iterate.

## Agent UX observations
- **Human reviewer co-assignment:** Agentforce Operations can assign an agent and a human to the same task; the agent fills requested fields and stops for the person to review, correct, and submit.
- **Side-effect-aware approval:** operational workflows can wait for content approval.
- **Reusable governed skills:** coworker skills can be authored, run, shared, and optionally scheduled.
- **Pre-deployment evaluation:** Testing Center supports evaluation before release.

## Long-running work
**Moderate.** Scheduled skills and operational task workflows are documented. A general end-user control plane with granular activity trace or pause/resume was not verified.

## Refresh check — 2026-12-17
Reviewed official Agentforce release-note/help material, Testing Center and human-review documentation, and a current official-announcement search. No distinct, verifiable change was found that warrants a new feature or pattern record; the established locked-plan and human-review evidence remains applicable.

## Evidence
- https://help.salesforce.com/s/articleView?id=platform.automate_afsc_ai_agent_human_review.htm&language=en_US&type=5
- https://help.salesforce.com/s/articleView?id=ai.agent_testing_center.htm
- https://help.salesforce.com/s/articleView?id=platform.afo_workflow_example.htm&language=en_US&type=5
- https://help.salesforce.com/s/articleView?id=release-notes.rn_agentforce_skills.htm&language=en_US&type=5

## Screenshot candidates
Manual-capture metadata target: `AI Agents UX Landscape/Salesforce/screenshots/index.md`.
1. **Agentforce human-review task** — pending reviewer state and available action.
2. **Testing Center evaluation** — configuration and result.
3. **Coworker skill workflow** — reuse, schedule, and sharing controls.

## Verification boundary
This record relies on Salesforce help documentation; the production UI was not independently observed.