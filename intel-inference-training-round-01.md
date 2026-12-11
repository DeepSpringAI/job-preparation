# Intel AI Architect — Training Round 1: Inference fundamentals

Date: 2026-12-11

## Training approach
Breadth first, depth second. Candidate describes known concepts; correct misconceptions and retain one or two sentences per concept. No mock interview questions in this phase.

| Concept | Initial understanding | Recall definition |
|---|---|---|
| Prefill/decode | Needs clarification; confused with encoding and detokenization | Prefill processes prompt tokens, constructs the KV cache and produces first-token logits. Decode repeatedly predicts subsequent tokens autoregressively. |
| KV caching | Mostly correct; conflated within-request caching and cross-request reuse | Store prior per-layer key/value tensors to avoid recomputing them in each decode step. Prefix caching reuses KV for matching prefixes across requests. |
| Continuous batching | Partial; confused with sliding window | Dynamically schedule requests into inference iterations as others finish, improving utilization and throughput. |
| PagedAttention | New concept | Manage KV cache in blocks mapped to noncontiguous physical storage, reducing memory waste and enabling greater concurrency. |
| Quantization | Strong fundamentals | Represent weights and sometimes activations or KV cache at lower precision to reduce memory and bandwidth requirements; speed and quality depend on kernels, hardware, model and workload. Optimizer-state quantization concerns training rather than inference. |
| Speculative decoding | Mostly correct; conflated with branching | A cheap drafting mechanism proposes multiple tokens and the target model verifies them together. Accepted tokens advance generation; rejected proposals are corrected with target-model-consistent sampling. Branching is optional, not required. |

## Recall cues
- Prefill/decode: prompt parallelism; autoregressive generation.
- KV caching: compute vs memory; K/V tensors; prefix reuse.
- Continuous batching: dynamic scheduling across requests.
- PagedAttention: virtual memory analogy; block tables; fragmentation.
- Quantization: low precision; bandwidth; quality trade-off.
- Speculative decoding: draft; verify; accept/reject.

## Suggested depth priorities after breadth pass
Prefill vs decode bottlenecks, KV cache size and PagedAttention, continuous batching and serving metrics, hardware-specific quantization.

## Next breadth round
vLLM, SGLang, RadixAttention, prefix caching, OpenAI-compatible API, throughput vs latency.

## References
- https://huggingface.co/docs/transformers/main/continuous_batching_architecture
- https://huggingface.co/docs/transformers/main/continuous_batching
- https://huggingface.co/docs/transformers/main/llm_optims
