# GitHub — Copilot cloud agent

- **Website:** https://github.com/features/copilot
- **Category:** AI coding agent
- **Primary use case:** Research, implement, and propose code changes through pull requests.
- **Target users:** Software developers and engineering teams.
- **Agent relevance:** Highly agentic — the cloud agent can work through a coding task, use tools, create changes, and return them through normal code-review artifacts.
- **Interaction model:** Mixed: task/issue initiation, autonomous cloud execution, and PR-based review.
- **Long-running / asynchronous work:** Extensive. Agent work proceeds asynchronously, then returns as reviewable changes and session evidence.

## Observed agent UX

- **Session trace linked to code changes:** Agent sessions expose progress, files, tool use, and reasoning; commits can link back to the session log.
- **PR-comment repair handoff:** Reviewers can request follow-up iteration on the existing agent branch with a scoped Copilot comment.
- **Cross-session Copilot Memory:** Repository facts and user preferences can be reused across supported Copilot surfaces, with administrative inspection/deletion controls.

## State, control, and trust

- **State communication:** The session makes progress, tool activity, and changed files inspectable before and during code review.
- **Human control:** A reviewer can request targeted repair in the review artifact and ultimately controls the PR merge decision.
- **Trust and transparency:** A session log tied to commits connects agent activity to the resulting code change.
- **Failure and recovery:** Review comments become a context-scoped recovery/iteration route instead of requiring a new broad task.

## Reusable UX patterns

| Pattern | Frequency | Evidence |
|---|---:|---|
| Durable async task control plane | 28 | https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/overview |
| Inspectable execution trace | 25 | https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/overview |
| Review finding to scoped repair loop | 2 | https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/review-copilot-output |
| Outcome-derived persistent agent memory | 1 | https://docs.github.com/en/copilot/concepts/agents/copilot-memory |

## Evidence and refresh

- **Documented:** https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/overview
- **Documented:** https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/review-copilot-output
- **Documented:** https://docs.github.com/en/copilot/concepts/agents/copilot-memory
- **Checked in this refresh:** GitHub Copilot documentation/changelog material and a public release search on 2026-12-21.
- **Result:** No materially new, publicly verifiable interaction behavior was identified; no feature or pattern record was added.

## Screenshot candidates

- **Agent session linked to commit/PR** — progress, files, tool use, and change links. Source: https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/overview
- **PR review comment requesting agent repair** — review finding and scoped follow-up. Source: https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/review-copilot-output

## Confidence

High for documented session trace, PR repair handoff, and memory controls.
