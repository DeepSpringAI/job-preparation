# Intel AI Architect — Training Round 3: Hardware optimization

Date: 2026-12-11

| Concept | Initial understanding | Recall definition |
|---|---|---|
| Xeon | New | Server-grade CPU family; supported generations include AMX acceleration for AI workloads. |
| AMX | Mostly correct | Integrated CPU matrix instruction extension using tile registers and matrix multiply-accumulate hardware, supporting formats such as BF16 and INT8 on compatible processors. |
| BF16 | Strong | 16-bit floating point with 8 exponent bits and 7 fraction bits, preserving approximately FP32 dynamic range with reduced significand precision. |
| INT8 | Partial | Quantize floating-point values into 8-bit integers using scale and optionally zero point; reduces storage and may accelerate supported computation. |
| Memory bandwidth | Mostly correct | Rate of data movement between memory and compute, often a bottleneck in low-batch autoregressive decoding. |
| NUMA | New | Memory access cost depends on processor-memory locality; align thread placement and memory allocation to minimize remote access. |
| CPU vs GPU | Strong | CPUs emphasize flexible, low-latency general-purpose execution; GPUs emphasize massively parallel throughput. Both support parallelism; select based on workload, hardware support, memory, SLOs and cost. |

## Recall cues
Xeon → server CPU; AMX → matrix tiles; BF16/INT8 → reduced precision; bandwidth → data movement; NUMA → locality; CPU/GPU → flexibility versus parallel throughput.

## Connections
- BF16: 1 sign, 8 exponent, 7 fraction bits. FP32: 1/8/23. FP16: 1/5/10.
- INT8 illustrative scale 0.01: 0.523 maps to 52, reconstructed as 0.52.
- Illustrative bandwidth-only estimate: 7B BF16 weights ~14 GB, 100 GB/s / 14 GB ~7.1 tokens/s assuming full weight read per token. Not a measured benchmark; excludes KV traffic and other overheads.
- AMX does not make CPUs universally faster than GPUs. Hardware generation, software kernels and workload determine performance.

## Progress
18 of 36 concepts reviewed, not mastered. Continue breadth-first; no interview simulation yet. Next: Kubernetes, horizontal autoscaling, tensor parallelism, pipeline parallelism, data parallelism, load balancing.
