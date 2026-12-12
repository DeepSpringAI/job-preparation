# Intel AI Architect — Round 6: Inference performance metrics

Date: 2026-12-12

| Concept | Initial understanding | Recall definition |
|---|---|---|
| TTFT | Strong | Elapsed time from request submission to first output token; includes queueing and prefill, depending on measurement boundary. |
| TPOT | Needs correction | Average time between output tokens after the first: (last-token time - first-token time)/(output tokens - 1), for more than one token. Not end-to-end latency. |
| Tokens/s | Strong | Distinguish per-request generation rate from aggregate server throughput; specify input/output tokens and measurement window. |
| P95/P99 | Strong | Latency thresholds at or below which approximately 95%/99% of observations fall; not averages. |
| Resource utilization | Mostly correct | Measure compute activity, memory capacity occupancy and bandwidth utilization separately to identify bottlenecks. |
| Cost per million tokens | Mostly correct | API pricing often distinguishes input/output/cached tokens; self-hosted cost is attributable serving cost divided by processed tokens times one million, with denominator defined. |

## Example
TTFT 400 ms, five output tokens, last token at 600 ms: TPOT 50 ms, decode rate 20 tokens/s. Illustrative self-hosting: $3/hour and 1000 aggregate output tokens/s sustained yields $0.83 per million output tokens before other costs.

## Breadth pass complete
36 of 36 planned topics reviewed, not verified mastery. No interview simulation yet.

## Proposed depth priorities based on initial explanations
1. Prefill/decode, KV cache, PagedAttention, continuous batching and prefix reuse/RadixAttention.
2. Xeon, AMX, INT8, memory bandwidth and NUMA; validate target hardware/backend before specific claims.
3. Benchmark methodology: TTFT, TPOT, throughput, tail latency and cost under realistic concurrency.
4. Refresh tensor/pipeline/data parallelism and durable execution/idempotency.
5. Lower priority: Kubernetes, agent orchestration, MCP, tool execution, HITL and API compatibility, where initial explanations were stronger.

Use short recall definitions and no-cost benchmark planning before any paid lab spend. All examples are illustrative, not measured results.
