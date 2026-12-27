# Sim — agent workflow builder

**Research status:** Light refresh completed 2026-12-27  
**Website:** https://sim.ai  
**Category:** Agent workflow builder

## Agent UX observations
Sim presents configurable agent workflows with deployment and configuration controls. Existing landscape evidence supports configuration review, approval boundaries, execution traces, and recovery; a distinct pause/resume or asynchronous checkpoint interaction was not newly verified.

- **Agent relevance:** Highly agentic.
- **Interaction model:** Workflow-based and workspace-based.
- **Long-running work:** Limited to Moderate; detailed durable task control was not newly verified.

## Reusable pattern mapping
| Pattern | Frequency | Evidence in product |
|---|---:|---|
| Side-effect-aware approval gate | 27 | Existing configuration/deployment review boundary. |
| Inspectable execution trace | 25 | Existing execution/activity visibility. |

## Refresh outcome
Checked the official product, documentation, and public changelog surface on 2026-12-27. No material new UX mechanism was verified; no Feature or Pattern record was created.

## Evidence
- https://sim.ai
- https://docs.sim.ai
- https://sim.ai/changelog

## Screenshot candidate
**Workflow deployment review** — configuration review immediately before an agent workflow is made live. Manual capture only.

Screenshot metadata location: `AI Agents UX Landscape/Sim/screenshots/`.