# Cognition — Devin

## Product
- **Website:** https://docs.devin.ai/
- **Category:** Autonomous software-engineering agent
- **Primary use case:** Delegate software work that results in inspected artifacts, code changes, and reviewable progress.
- **Agent relevance:** Highly agentic — Devin performs multi-step engineering work with tools, environment interaction, and human checkpoints.
- **Last researched:** 2027-01-02

## Interaction model and lifecycle
**Task-based, workspace-based, and background-asynchronous.** Users assign a software task, provide a specification and repository context, follow execution, answer questions or redirect, review artifacts, and iterate.

## Agent UX observations
- **Work plan and visible activity:** The interface presents task work as an inspectable sequence rather than a single answer.
- **Mid-run intervention:** Users can add direction or respond when context is insufficient; this preserves delegation while keeping a correction path.
- **Artifact review boundary:** The completion unit is engineering output that a person can inspect and accept through normal development review.
- **Recovery through context and iteration:** When blocked or incorrect, subsequent instruction and review can redirect work; a generic claimed auto-recovery mechanism was not newly verified.

## Long-running work
**Extensive.** Background software tasks span exploration, implementation, and validation; the product's task-centric surface provides status and later review rather than requiring synchronous chat attendance.

## Refresh result
Checked official Devin documentation, releases/changelog surfaces, Cognition public material, and public search on 2027-01-02. Existing patterns for inspectable execution, mid-run steering, and artifact-based review remain current. No overlapping Feature or Pattern was created.

## Public evidence checked
- https://docs.devin.ai/
- https://docs.devin.ai/release-notes
- https://www.cognition.ai/blog

## Screenshot candidates
1. **Active Devin task** — plan/activity and current status.
2. **Question or redirect point** — human intervention during execution.
3. **Completed engineering artifact** — review-ready output and next action.

Manual capture candidates only; no screenshot is claimed or stored.