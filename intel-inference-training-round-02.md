# Intel AI Architect — Training Round 2: Inference serving frameworks

Date: 2026-12-11

## Breadth-first review

| Concept | Initial understanding | Recall definition |
|---|---|---|
| vLLM | Basic; recognized inference engine | Open-source high-performance serving engine known for PagedAttention, efficient KV memory management, and continuous batching. |
| SGLang | Basic; recognized inference engine | High-performance serving engine known for RadixAttention, prefix reuse, and its original emphasis on structured language model programs. |
| RadixAttention | New | Organizes reusable KV cache in a radix tree to find the longest matching token prefix across requests. |
| Prefix caching | Partial | Reuses cached KV computations for identical leading token sequences across eligible requests, reducing prefill computation and TTFT. |
| OpenAI-compatible APIs | Strong | Exposes familiar OpenAI-style endpoints and schemas so applications can switch serving backends with limited changes; compatibility is not necessarily complete. |
| Throughput vs latency | Strong | Throughput measures aggregate tokens or requests per second; latency measures elapsed time for a request or generation stage. Larger batches may raise throughput while hurting individual latency, though optimizations can improve both. |

## Key distinctions
- PagedAttention: allocation of KV cache blocks; RadixAttention: organization and reuse of KV entries through shared prefixes. Not mutually exclusive.
- Standard KV cache: avoid recomputation between decode steps. Prefix cache: reuse matching prefixes across requests. RadixAttention: one implementation approach. vLLM uses hash-based prefix caching.
- Both vLLM and SGLang support batching, prefix caching, structured outputs and OpenAI-style serving APIs. Neither is universally faster. Benchmark actual model, hardware, concurrency, prompt/output lengths and latency SLOs; confirm backend compatibility on Intel platforms.
- Prefix caching is exact token-prefix reuse, not semantic caching; it reduces prefill time, not directly the cost of new decode tokens.
- API compatibility is not equivalent to model behavior or complete feature parity.
- Throughput is aggregate; distinguish TTFT, inter-token latency and end-to-end latency. Cost savings from throughput depend on utilization and capacity costs.

## Recall triggers
vLLM → PagedAttention; SGLang → RadixAttention; RadixAttention → radix tree; prefix caching → exact shared prefix; compatible API → portability; throughput vs latency → aggregate capacity vs individual responsiveness.

## Next breadth round
Intel Xeon, AMX, BF16 and INT8, memory bandwidth, NUMA awareness, CPU vs GPU inference.

## References
- https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/
- https://docs.vllm.ai/en/stable/design/prefix_caching/
- https://docs.vllm.ai/en/v0.10.0/
- https://proceedings.nips.cc/paper_files/paper/2024/hash/724be4472168f31ba1c9ac630f15dec8-Abstract-Conference.html
- https://docs.vllm.ai/en/latest/features/structured_outputs/
