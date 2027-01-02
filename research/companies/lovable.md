# Lovable — AI application builder

## Product
- **Website:** https://lovable.dev/
- **Category:** Agent-first application building
- **Primary use case:** Turn product intent into a working application, then inspect, edit, test, and publish it.
- **Agent relevance:** Highly agentic — it undertakes multi-step implementation work and returns a running artifact for review.
- **Last researched:** 2027-01-02

## Interaction model and lifecycle
**Conversational, workspace-based application building.** A user states an outcome, the agent implements it, a running preview provides review context, and the user requests changes, tests, publishes, or continues.

## Agent UX observations
- **Artifact-grounded review:** A live preview gives users a concrete product state to inspect rather than only a generated-code response.
- **Preview across targets:** Current official updates document native mobile builds and cloud-device preview/QR sharing, extending the review surface to target devices.
- **Security findings as reviewable work:** Lovable Cloud's automated scan creates actionable findings and preserves a scan history; users can review and address issues in the product workspace.
- **Verification boundary:** Current public evidence does not establish a separate pausable background-task queue or a mid-run approval mechanism.

## Long-running work
**Limited to moderate.** Work can span multiple interactions and yields persistent previews and scan history, but this refresh did not verify a distinct resumable background-execution control plane.

## Refresh result
Checked official changelog, documentation, blog, and public search on 2027-01-02. The evidence strengthens existing reviewable-artifact and durable-async-control-plane observations without creating a new canonical pattern.

## Public evidence checked
- https://lovable.dev/changelog
- https://docs.lovable.dev/
- https://lovable.dev/blog

## Screenshot candidates
1. **Prompt-to-preview workspace** — user intent, agent work, and running artifact.
2. **Cloud device preview** — target-device review boundary.
3. **Security scan finding** — actionable issue, history, and remediation context.

Manual capture candidates only; no screenshot is claimed or stored.