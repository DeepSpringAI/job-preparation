# Intel AI Architect — Training Round 4: Distributed AI infrastructure

Date: 2026-12-12

| Concept | Initial understanding | Recall definition |
|---|---|---|
| Kubernetes | Strong | Orchestrates pods across machines, automating deployment, networking, scaling and lifecycle management. |
| Horizontal autoscaling | Mostly correct | Changes replica count based on demand; vertical scaling changes resources per instance. HPA scales pods, VPA adjusts resource requests, Cluster Autoscaler scales nodes. |
| Tensor parallelism | Mostly correct | Partitions weights and computations within layers across devices; requires communication to combine or exchange partial results. |
| Pipeline parallelism | Needs clarification | Partitions consecutive groups of model layers across devices; passes activations between stages and can overlap requests or microbatches. |
| Data parallelism | Not covered initially | Replicates the model and distributes inputs across replicas. Training synchronizes gradients; inference replicas independently serve requests. |
| Load balancing | Strong | Routes requests across service instances for utilization and availability; LLM routing can consider queue length, capacity and KV cache locality. Sticky sessions are optional when state is externalized. |

## Mental model
- Tensor: split within a layer.
- Pipeline: split between layers.
- Data: replicate model, split requests.
- Parallelism strategies can be combined; a tensor-parallel group can itself be replicated for data parallel inference.
- Tensor parallelism generally needs frequent collective communication; pipeline parallelism communicates activations between stages.
- Cache-aware routing balances prefix reuse against queueing and load; no universal routing policy.

## Progress
24 of 36 concepts reviewed, not mastered. Assessments reflect initial explanations rather than tested retention. Continue breadth-first without mock interview questions.

## Next round
Agentic AI architecture: MCP, agent orchestration, durable execution, state management, tool execution, human-in-the-loop.
