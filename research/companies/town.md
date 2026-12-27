# Town — personal AI assistant

**Research status:** Light refresh completed 2026-12-27  
**Website:** https://www.town.com  
**Category:** Personal AI assistant

## Agent UX observations
Town is presented as a persistent assistant that performs multi-step tasks against connected personal services. Existing landscape evidence supports task continuity, routine-step caching, editable artifacts, tool-level approval, read-only override, and action history.

- **Agent relevance:** Highly agentic.
- **Interaction model:** Conversational, task-based, and background-asynchronous.
- **Long-running work:** Extensive. Durable task state and routine continuity support revisiting work.

## Reusable pattern mapping
| Pattern | Frequency | Evidence in product |
|---|---:|---|
| Durable async task control plane | 28 | Context-preserving task continuity. |
| Artifact-first review and edit | — | Users can inspect and alter an intermediate artifact. |
| Authority separated from agent autonomy | 16 | Tool-level approval and read-only override bound delegated authority. |

## Refresh outcome
Checked the official product/updates material and public announcement search on 2026-12-27. No materially new, separately verifiable interaction pattern was found; no Feature or Pattern record was created.

## Evidence
- https://www.town.com
- https://www.town.com/updates

## Screenshot candidate
**Paused task with editable artifact and tool permissions** — work state, review surface, and authority setting. Manual capture only.

Screenshot metadata location: `AI Agents UX Landscape/Town/screenshots/`.