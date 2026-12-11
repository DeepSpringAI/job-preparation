# FDE Interview — Conceptual Mind Map and Recall Guide

First-pass voice practice, December 9–10, 2026. ★ = missed, incomplete, or difficult to recall in practice; unmarked terms are still worth reviewing. Ratings in the practice conversation were informal coaching judgments, not standardized assessments.

## Master mind map

```mermaid
mindmap
  root((Forward-Deployed AI Engineer))
    Customer and business value
      Objectives and success criteria
      Discovery
        SMEs and workflow decomposition
        ★ Historical cases
      Pain points and feasibility
        ★ Business impact versus effort and risk
      Scope and MVP
      Measurement
        Baseline and quality rubrics
        ★ Net time saved including review
      Adoption
        Usage analytics
        ★ Change management and champions
        ★ ROI and retention
    RAG and evaluation
      Ingestion
        Parsing chunking embeddings
        ★ Metadata and provenance
      Retrieval
        Hybrid search
        ★ Reranking and precision recall
      Generation
        ★ Grounding and source citations
        ★ Claim verification and abstention
      Evaluation
        Golden datasets and edge cases
        Component and end-to-end evals
        ★ Regression testing
    Orchestration and reliability
      Temporal and persistent state
      ★ Durable execution and checkpointing
      ★ Idempotency and reconciliation
      ★ Bounded retries and backoff
      Human approval and graceful degradation
      Observability
        ★ Logs metrics distributed traces
        ★ Correlation IDs and SLO alerts
        ★ Tail latency and execution tracing
      Root cause analysis and rollback
    Enterprise security
      Tenant isolation and access control
      ★ Authenticated identity propagation
      ★ PDP and PEP
      ★ Least privilege and fail closed
      ★ Defense in depth
      ★ Egress and tool authorization
      Prompt injection and adversarial evals
    Infrastructure and deployment
      ★ Private networking and IAM
      ★ Infrastructure as code and CI CD
      ★ Disaster recovery and patching
      ★ Load testing and bottlenecks
      ★ Stateless services and autoscaling
      Caching and compute
      ★ Queues batching backpressure
      ★ Model routing and cost per request
      Shadow and canary deployment
      ★ Rollback thresholds and blast radius
    Productization
      Shared orchestration
      Configuration and prompt management
      Tenant-specific evals
      ★ Plugin architecture
      ★ Versioned interfaces and extension points
```

## Highest-priority review: infrastructure and scaling

These two scenarios were the hardest in the first pass. Do not start with memorizing specific vendor tools; understand the architecture first.

```mermaid
mindmap
  root((Infrastructure and scale))
    Private deployment
      Infrastructure
        Compute containers and capacity
        Managed model via private endpoint or self-hosted
      Security
        Network isolation IAM encryption
        Data residency and egress
      Delivery
        IaC CI CD versioned configuration
      Operations
        Monitoring patching disaster recovery
        Shared responsibility
    Scale from 50 to 5000
      Measure
        Load test throughput p95 p99
        Bottleneck and cost per request
      Scale
        Stateless services horizontal scaling
        Autoscaling and load balancing
      Reduce work
        Permission-aware caching
        Batching and token budgets
      Protect
        Queues rate limits backpressure
        Bounded retries and graceful degradation
      Optimize
        Model routing and budgets
        SLO and quality tradeoffs
```

## Recall cues by voice-practice scenario

The voice practice diverged from the original repository's ordering after question 2. This table uses the actual voice-practice questions, not the original question numbers.

| Voice scenario | Mental anchors | Priority gaps |
|---|---|---|
| 1. Customer discovery | Understand → Decide → Deliver | Historical examples; business rules; net productivity |
| 2. MVP prioritization | Value → Feasibility → Risk → Scope | Explicit effort/risk comparison; iterative evidence gathering; net time saved |
| 3. RAG architecture | Ingest → Index → Retrieve → Generate → Secure | Metadata, reranking, evidence context, citations |
| 4. Evaluation framework | Retrieval → Generation → Business outcome | Precision/recall, groundedness, citation accuracy, regression tests, cost |
| 5. Hallucination mitigation | Trace → Ground → Verify → Abstain → Re-test | Trace source vs retrieval vs generation; verify claims; deterministic calculations; abstain |
| 6. Workflow orchestration | Persist → Retry safely → Resume → Escalate | Durable waiting, idempotency, bounded exponential backoff, checkpointing |
| 7. Security | Identity → Authorize → Isolate → Audit | Identity propagation, PDP/PEP, least privilege, fail closed, destination policies, cache/context isolation |
| 8. Observability | Observe → Diagnose → Mitigate → Alert | Logs, metrics, traces, correlation IDs, p95/p99, SLO-based alerting |
| 9. Private cloud | Infrastructure → Security → Deployment → Operations | Private endpoints, IAM, IaC, CI/CD, disaster recovery, shared responsibility |
| 10. Scale and cost | Measure → Scale → Cache → Queue → Optimize | Load test, horizontal scaling, autoscaling, backpressure, model routing |
| 11. Release management | Regression → Shadow → Canary → Rollout | Automated rollback thresholds, limited blast radius, safe shadow traffic |
| 12. Adoption | Listen → Observe → Improve → Measure | Workflow integration, champions, onboarding, repeat usage and net ROI |
| 13. Productization | Shared core → Config → Extend → Isolate → Evaluate | Plugin interfaces, configuration versioning, extension points |

## Core technical distinctions

- **PDP / PEP:** Policy Decision Point decides whether an operation is allowed; Policy Enforcement Point applies that decision outside the LLM.
- **Grounding / attribution / verification:** Provide evidence, cite it, and check that claims actually follow from it. Abstain if evidence is insufficient.
- **Durability / idempotency:** Preserve execution progress; prevent duplicate business effects when retrying. A timeout does not prove a write failed.
- **Logs / metrics / traces:** Events, aggregate measurements, and linked request paths. Correlation identifiers connect them. SLOs define measurable reliability targets.
- **Shadow / canary:** Shadow traffic tests without returning candidate outputs to users (and must prevent side effects); canary exposes a limited real cohort. Roll back if predefined thresholds fail.
- **Horizontal scaling / backpressure:** Add instances where bottlenecks allow; limit or slow work when downstream capacity is exhausted.
- **Configuration / customization:** Prefer versioned declarative settings and stable extension points over customer-specific forks.
- **Private cloud:** Control and responsibility depend on the deployment model; a private network does not require self-hosted inference.

## Original repository coverage — additional practice

The canonical [13-question study guide](fde-interview-questions-and-answers.md) is distinct from this first-pass voice set. Several topics overlap, but the following original scenarios deserve their own dedicated review before claiming that all canonical questions are complete.

```mermaid
mindmap
  root((Canonical guide remaining drill))
    Stakeholder alignment
      Decision support
      Phased delivery measurable milestones
    External dependencies
      Security approval non-negotiable
      Authorized samples and synthetic data
      Parallel workstreams and rebaseline
    Hybrid AI
      Deterministic calculations and rules
      Probabilistic extraction and synthesis
    API rate limits
      Shared limits and Retry-After
      Jitter circuit breaker and durable queue
    Indirect prompt injection
      Untrusted documents
      Task scope and destination controls
    Permission-aware RAG
      Authorization freshness
      Cache invalidation and reauthorize history
    Partial failures
      Stable idempotency keys
      Reconcile unknown write outcomes
    Concurrent updates
      Optimistic concurrency control
      ETag or atomic compare-and-set
      Reject stale plans
```

## Practice method

1. Spend a few minutes reconstructing the six master branches without reading.
2. Drill starred concepts first; focus on private deployment and scaling.
3. For each term, explain what problem it solves and give one example. Do not memorize model-answer prose.
4. Answer a scenario aloud in 60–90 seconds. Compare missing concepts against the relevant branch.
5. Repeat missed terms in a later session; move to professional wording only after the concepts can be recalled independently.
