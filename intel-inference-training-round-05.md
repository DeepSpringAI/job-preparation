# Intel AI Architect — Training Round 5: Agentic AI architecture

Date: 2026-12-12

| Concept | Initial understanding | Recall definition |
|---|---|---|
| MCP | Strong | Open protocol for AI applications to discover and interact with tools, resources and prompts through clients and servers; host mediates model access. |
| Agent orchestration | Strong | Coordinates control flow, model calls, tools, agents, iterations and termination. |
| Durable execution | Mostly correct | Persists execution progress to recover from failures and long waits; retries and external side effects require appropriate idempotency. Not an unconditional completion guarantee. |
| State management | Mostly correct | Tracks and updates workflow data, context, intermediate results and execution status; state may be transient or persistent. |
| Tool execution | Strong | Host validates and authorizes model-requested tool calls, executes them and returns results to the workflow. |
| Human-in-the-loop | Strong | Allows human review, approval, correction or steering at designated workflow points, with pause/resume where needed. |

## Mental distinctions
- Orchestration: what happens next?
- State management: what do we know and where are we?
- Durable execution: how do we recover and continue?
- MCP: standardized capability interface; tool execution: actual invocation.
- Human-in-the-loop: human judgment and approval.

## Progress
30 of 36 concepts reviewed, not verified mastery. Continue breadth-first, no interview simulation. Next: TTFT, TPOT, tokens/s, P95/P99 latency, resource utilization, cost per million tokens.
