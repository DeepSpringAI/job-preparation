# FDE Interview Recall — Scalability and Productization

Companion to [the conceptual mind map](fde-interview-mind-map.md).

Scalability is supporting more workload within latency, reliability and cost objectives. Productization is supporting more customers without duplicating the codebase. Scenario: an investment research platform grows from 50 to 5,000 analysts.

```mermaid
mindmap
  root((Scale and Productize))
    Load Testing
    Autoscaling
    Caching
    Backpressure
    Config Driven
    Plugin Interfaces
```

## 1. Load testing — Find bottlenecks before scaling

Generate representative traffic at increasing load, including peak concurrency, long-running work and external dependency limits. Measure throughput, P95/P99 latency, errors, queue depth, CPU/GPU/memory and cost per completed request. Use distributed traces to isolate bottlenecks. More registered users do not necessarily mean proportionally more concurrent requests. Base sizing on measured workload and service objectives, not user count alone. An external API quota cannot be solved merely by adding application workers.

## 2. Autoscaling — Match capacity to demand

Vertical scaling adds resources to an instance; horizontal scaling adds instances. Autoscaling adjusts capacity using meaningful workload signals such as utilization, concurrency, queue depth or latency. A load balancer distributes traffic among available stateless services. Persist session and workflow state in appropriate shared storage. Allow headroom, startup time and capacity limits. Scale the actual bottleneck and protect external dependency quotas.

## 3. Caching — Compute once, reuse when safe

Reuse valid embeddings, permitted retrieval results, sufficiently fresh API results or eligible answers rather than repeating expensive operations. A cache hit avoids repeated work; a cache miss performs and may store the result. Define freshness, expiration and invalidation. Cache keys and checks must preserve tenant, user authorization and relevant data/model/configuration versions. Check permissions at reuse time; a prior successful request is not proof of current authorization.

## 4. Backpressure — Prevent incoming work from overwhelming capacity

If requests arrive at 600 per minute but an external dependency supports only 400, backlog grows by 200 requests per minute absent other changes. A queue only buffers temporary excess, not sustained overload. Apply shared rate limits, concurrency controls, bounded queues and admission control. Defer work asynchronously where suitable, respect Retry-After, use bounded exponential backoff with jitter, return truthful job status or reject excess load. Provide useful partial results only when safe. Flow control protects existing work and avoids cascading failure; autoscaling increases capacity only where capacity can actually be increased.

## 5. Configuration-driven architecture — Vary behavior without forking code

Use a common orchestration and execution engine with versioned customer-specific settings: prompts, scoring weights, criteria, allowed sources, workflow options, output templates and evaluation rubrics. Use validated, structured configuration; enforce security and mandatory rules outside prompts. Keep execution context, permissions, data and evals isolated. Settings should not act as unrestricted executable code.

Example: Firm A weights financial performance at 70%, Firm B weights growth at 70%, and both use the same ranking engine. Business rules and numeric scoring execute deterministically.

## 6. Plugin interfaces — Extend capability through a stable contract

Use a stable interface for integrations that require new implementation logic, such as Salesforce, Dynamics or a proprietary CRM connector. The core workflow calls the interface without requiring knowledge of provider-specific APIs. Version interface contracts, test connectors independently, define capabilities and error behavior, enforce authorization and audit, and isolate untrusted extensions as appropriate.

Configuration selects or adjusts existing behavior; a plugin introduces an implementation behind a known interface. Prefer configuration first and plugins where genuinely necessary, avoiding customer-specific codebase forks.

## Cost optimization

Measure cost per successful, quality-acceptable report, not simply token or infrastructure cost. Reduce unnecessary work through caching, batching suitable workloads, token/context budgets and routing to an appropriately capable model. Evaluate quality and latency before and after cost changes. Use budgets, quotas, and monitoring to manage spend.

## Memory triggers

| Term | Meaning |
|---|---|
| Load testing | Measure before scaling |
| Autoscaling | Add or remove capacity automatically |
| Caching | Reuse valid results |
| Backpressure | Control incoming work when capacity is constrained |
| Configuration-driven | Customize without changing common implementation |
| Plugin interfaces | Add new capabilities through a stable contract |

Interview recall: **Measure → Scale → Reuse → Protect → Configure → Extend.**
