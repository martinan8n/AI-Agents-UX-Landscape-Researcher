# LangChain — LangGraph

- **Website:** https://langchain-ai.github.io/langgraph/
- **Category:** Agent orchestration framework
- **Agent relevance:** Highly agentic — code-defined graphs execute multi-step tool-using work with persisted state and human interruption.
- **Interaction model:** Code-first / workflow-based; host applications supply the end-user UX.
- **Long-running work:** Extensive at framework level: interrupt/resume and checkpoint persistence.

## UX observations

- **State, recovery, and control:** `interrupt()` persists graph state until external input arrives; `Command(resume=...)` continues the same thread. Checkpoints retain state and pending writes.
- **2026-12-07 refresh:** Current official LangGraph documentation and release material were checked. The research found continuing framework-level support for checkpointed interruption, tool-call review, state persistence, and streaming; no newly verified end-user control surface was found because the host application designs it.

## Reusable pattern mapping

- **Durable async task control plane** — persisted execution can wait and resume rather than restart.
- **Side-effect-aware approval gate** — host applications can intercept, approve, edit, or reject tool calls.
- **Inspectable execution trace** — streaming and persisted execution state are implementation primitives, not a verified product UI.

## Evidence

- https://langchain-ai.github.io/langgraph/concepts/breakpoints/
- https://langchain-ai.github.io/langgraph/how-tos/human_in_the_loop/review-tool-calls/
- https://langchain-ai.github.io/langgraph/reference/checkpoints/
- https://github.com/langchain-ai/langgraph/releases

## Verification boundary

Documented framework behavior; user-facing progress, intervention, and recovery UX remains host-product dependent.

## Screenshot candidates

Manual capture metadata target: `AI Agents UX Landscape/LangChain/screenshots/index.md`.
- **Human-in-the-loop tool-call review** — show interrupt, tool arguments, and resume decision; lifecycle: approval/recovery.
