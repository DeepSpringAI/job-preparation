# Intel AI Architect — Compact Revision Guide

2026-12-12 · 36 planned topics reviewed, not verified mastery. ★ = suggested additional study priority based on initial verbal explanations.

## 1. LLM inference fundamentals

| Concept | Definition | Recall keywords |
|---|---|---|
| ★ Prefill and decode | Prefill processes prompt tokens, builds the KV cache and produces first-token logits. Decode generates subsequent tokens autoregressively. | Prompt, parallel, sequential |
| KV caching | Stores prior per-layer key/value tensors to avoid recomputation during generation. | Reuse, tensors, memory |
| ★ Continuous batching | Dynamically adds and removes requests from inference batches as requests arrive and complete. | Scheduling, concurrency, throughput |
| ★ PagedAttention | Manages KV cache in noncontiguous blocks, similar to OS paging. | Blocks, paging, fragmentation |
| Quantization | Reduces numerical precision of weights, activations or KV cache to decrease memory and bandwidth requirements. | Precision, compression, accuracy |
| ★ Speculative decoding | A faster drafting mechanism proposes multiple tokens that the target model verifies together. | Draft, verify, accept |

## 2. Inference serving frameworks

| Concept | Definition | Recall keywords |
|---|---|---|
| ★ vLLM | High-performance LLM serving engine known for PagedAttention and continuous batching. | PagedAttention, serving, throughput |
| ★ SGLang | High-performance LLM serving engine known for RadixAttention, prefix reuse and structured generation. | RadixAttention, serving, structure |
| ★ RadixAttention | Uses a radix tree to organize and reuse KV cache entries across matching token prefixes. | Tree, prefix, reuse |
| ★ Prefix caching | Reuses cached KV tensors across eligible requests with identical token prefixes, reducing prefill computation. | Shared prefix, KV, TTFT |
| OpenAI-compatible APIs | Provide familiar interfaces across model-serving backends, improving portability; feature parity is not guaranteed. | Standardization, abstraction, portability |
| Throughput vs. latency | Throughput measures aggregate processing capacity; latency measures individual response time. | Capacity, responsiveness, batching |

## 3. Intel hardware optimization

| Concept | Definition | Recall keywords |
|---|---|---|
| ★ Intel Xeon | Server-grade CPU family for enterprise workloads, with AI acceleration on supported processors. | Server CPU, enterprise, AMX |
| ★ AMX | Advanced Matrix Extensions accelerate matrix operations using specialized CPU tile registers and computation hardware. | Matrix, tiles, acceleration |
| BF16 and INT8 | BF16 preserves approximately FP32 dynamic range with reduced precision; INT8 quantization uses scaled 8-bit integers. | Precision, exponent, scaling |
| ★ Memory bandwidth | Rate of data transfer between memory and processors; often a bottleneck in low-batch decoding. | GB/s, data movement, bottleneck |
| ★ NUMA awareness | Places computation and memory allocations close together to minimize remote memory access. | Locality, affinity, memory |
| CPU vs. GPU inference | CPUs emphasize flexible execution; GPUs emphasize massively parallel throughput. Selection depends on workload and cost. | Flexibility, parallelism, TCO |

## 4. Distributed AI infrastructure

| Concept | Definition | Recall keywords |
|---|---|---|
| Kubernetes | Orchestrates containerized applications across machines, managing deployment, scaling, networking and lifecycle. | Cluster, node, pod |
| Horizontal autoscaling | Dynamically adjusts application replica count according to demand. | Replicas, scale out, HPA |
| Tensor parallelism | Partitions computations and weights within model layers across devices. | Within layers, partition, communication |
| ★ Pipeline parallelism | Distributes consecutive layer groups across devices, passing activations between stages. | Between layers, stages, activations |
| ★ Data parallelism | Replicates models across workers and distributes inputs or inference requests among them. | Replication, requests, throughput |
| Load balancing | Distributes requests across instances, potentially considering load, availability and KV cache locality. | Routing, distribution, cache awareness |

## 5. Agentic AI architecture

| Concept | Definition | Recall keywords |
|---|---|---|
| MCP | Model Context Protocol standardizes how AI applications discover and interact with external tools, resources and prompts. | Protocol, discovery, interoperability |
| Agent orchestration | Coordinates control flow, LLM calls, tools, iterations and termination. | Control flow, coordination, decisions |
| Durable execution | Persists workflow progress to recover from failures, interruptions and long waits; external side effects still require idempotency. | Persistence, recovery, idempotency |
| State management | Maintains workflow context, intermediate results and execution status. | Context, status, checkpoints |
| Tool execution | Agent runtime validates, authorizes and executes structured tool calls requested by the model. | Arguments, validation, execution |
| Human-in-the-loop | Introduces human review, approval, modification or rejection into workflows. | Approval, oversight, intervention |

## 6. Inference performance metrics

| Concept | Definition | Recall keywords |
|---|---|---|
| TTFT | Time to First Token: elapsed time from request submission to first output token. | Initial wait, prefill, responsiveness |
| ★ TPOT | Time Per Output Token: average interval between output tokens after the first. | Decode, inter-token, streaming |
| Tokens per second | Individual generation speed or aggregate token throughput across requests. | Generation, throughput, concurrency |
| P95 / P99 latency | Thresholds at or below which approximately 95% or 99% of observations fall. | Percentile, tail latency, SLO |
| Resource utilization | Measure compute activity, memory occupancy and bandwidth separately to identify bottlenecks. | Compute, memory, efficiency |
| ★ Cost per million tokens | Inference cost normalized to one million tokens, using API prices or self-hosted cost and achieved throughput. | Cost, throughput, utilization |

## Critical distinctions

- Prefill = process prompt; decode = generate subsequent tokens.
- KV cache = reuse within request; prefix cache = reuse across matching requests; PagedAttention = allocation; RadixAttention = tree-based reuse.
- Tensor = within layers; pipeline = between layers; data = replicate model.
- Orchestration = next action; state = current context; durability = recovery.
- TTFT = initial wait; TPOT = average subsequent token interval; E2E = total time.
- TPOT = (last token time - first token time)/(output tokens - 1), for >1 output token.
- Cost per million output tokens = hourly serving cost × 1,000,000 / (3600 × sustained output tokens/s).

## Review method

Cover the definition, recall from keywords, and explain in one or two sentences. Prioritize starred topics, then connect them through a serving architecture and no-cost benchmark plan. Specific Intel hardware/backend requirements remain unverified. No benchmark results are claimed.
