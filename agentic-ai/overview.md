# Agentic AI Systems

*Based on [Google Cloud agentic AI design patterns](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system).*

## Agent Design
- Is the pattern choice (single-agent, sequential, parallel, hierarchical, swarm) justified for the task's complexity and latency requirements?
- Are termination conditions for loops explicit and provably reachable — no infinite loops?
- Is the coordinator/orchestrator routing logic deterministic and testable in isolation?
- Are agent responsibilities clearly scoped — no agent doing two unrelated things?

## Tool Use
- Do tools follow least-privilege — each tool exposes only what the agent needs?
- Are tool outputs validated and sanitized before being passed back to the model?
- Are side-effecting tools (writes, sends, deletions) clearly separated from read-only tools?
- Are tool call errors handled explicitly — not silently passed as model context?

## Prompt & Instruction Quality
- Are system prompts unambiguous — no instructions that conflict or leave critical behavior undefined?
- Are prompts resistant to injection — user-supplied content cannot override system instructions?
- Is prompt leakage between agents prevented (agent A's system prompt is not visible to agent B)?
- Are instructions tested against adversarial and edge-case inputs?

## Human-in-the-Loop
- Are high-stakes or irreversible actions (sends, deletes, purchases) gated on explicit human approval?
- Are approval checkpoints placed at the right granularity — not so frequent they break flow, not so rare they miss critical decisions?
- Is the human presented with enough context to make an informed approval decision?

## Cost & Latency
- Is token consumption reviewed — are prompts verbose where concise would suffice?
- Is parallel fan-out used where multiple independent sub-tasks could run concurrently?
- Are redundant LLM calls eliminated (e.g., re-summarizing the same context multiple times)?
- Is the model tier appropriate — heavyweight models only where reasoning depth is needed?

## State & Memory
- Is agent state scoped to the session/task — no bleed between unrelated invocations?
- Is memory persistence intentional: what is stored, for how long, and who can access it?
- Is shared state between concurrent agents safe under parallel execution?
- Are memory entries validated before being injected into future prompts (stale or poisoned memory)?

## Reliability
- Are model and tool call failures retried with backoff, or surfaced to the caller?
- Are partial failures in fan-out handled — does one failing sub-agent block or degrade the whole task?
- Are deterministic paths (routing, filtering) separated from non-deterministic LLM calls to make failures diagnosable?
- Is there a fallback when the model returns malformed or out-of-contract output?
