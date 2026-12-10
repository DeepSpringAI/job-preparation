# Forward-Deployed AI Engineer — Interview Vocabulary

**Companion to the [13 interview questions and answers](fde-interview-questions-and-answers.md)**

Use this as a recall sheet, not a script. For each term, practice stating what it means, when you would use it, and why it matters. ★ = memorize first. The vocabulary is drawn from our practice scenarios, with adjacent production concepts added where useful.

## 1. Production troubleshooting and observability (Q8)

| Keyword | Meaning / when to use it |
|---|---|
| ★ Blast radius | Scope of affected customers, tenants, requests, or services during an incident. |
| ★ Distributed tracing | Follow a request across services using correlated traces and spans. |
| ★ Tail latency | Latency of the slowest portion of requests; often expressed using P95 or P99. |
| P50 / P95 / P99 | Latency percentiles: 50%, 95%, or 99% of observed requests complete at or below the respective value. |
| Observability | Ability to understand internal system behavior using signals such as logs, metrics, and traces. |
| Bottleneck isolation | Identify which component or dependency limits end-to-end performance. |
| Critical path | Chain of dependent operations determining end-to-end execution time. |
| Performance regression | Deterioration relative to previously established performance. |
| Hypothesis-driven debugging | Form a plausible explanation, test it, and narrow the investigation using evidence. |
| Workload characterization | Compare request complexity, traffic, input sizes, and usage patterns. |
| ★ Root cause analysis (RCA) | Identify the underlying reasons for a failure and how to prevent recurrence. |
| Incident mitigation | Reduce immediate customer impact before the underlying cause is fully resolved. |
| SLI / SLO / SLA | Indicator: measured reliability metric; objective: target; agreement: service commitment, often contractual. |

**Interview phrase:** “I would assess the blast radius, inspect distributed traces and tail latency, correlate the regression with recent changes, and prioritize mitigation while investigating the root cause.”

## 2. Safe deployment and release management (adjacent to Q8)

| Keyword | Meaning / when to use it |
|---|---|
| ★ Canary deployment | Expose a new version to a small subset of live traffic and monitor release gates before expanding. |
| Progressive rollout | Increase exposure in stages as health and quality checks pass. |
| Blue-green deployment | Maintain two environments and switch traffic between them; switching back may require data compatibility. |
| Shadow deployment | Run a candidate against live or copied requests without serving its output or permitting unintended side effects. |
| Feature flag | Runtime control that enables or disables functionality independently of deploying code. |
| ★ Rollback | Restore a known-good version or configuration when safe and likely to mitigate the incident. |
| Roll forward | Deploy a corrective change when reverting is unsafe or impractical. |
| Regression testing | Verify that changes have not broken previously working behavior. |
| Release gate | Predefined criteria that must pass before releasing or expanding traffic. |

**Interview phrase:** “I would limit the blast radius through a canary deployment, monitor predefined release gates, and retain a safe rollback path.”

## 3. API resilience and asynchronous processing (Q9)

| Keyword | Meaning / when to use it |
|---|---|
| ★ Rate limiting | Control request volume according to dependency quotas or capacity. |
| ★ Backpressure | Slow, defer, or reject incoming work when processing capacity is insufficient. |
| ★ Exponential backoff | Increase the delay between retries, subject to a cap and deadline. |
| Jitter | Randomize retry timing to prevent synchronized retries. |
| Retry amplification | Retries increase load, potentially worsening the original failure. |
| Retry-After | HTTP header indicating when to retry; honor it when provided for rate limiting. |
| ★ Circuit breaker | Suspend calls to an unhealthy dependency, then allow limited recovery probes. |
| Latency budget | Time allocated to a request or its individual stages. |
| Timeout | Limit on waiting for an operation; expiration does not prove the operation failed. |
| ★ Graceful degradation | Preserve useful functionality when a component is unavailable; disclose incomplete or stale results. |
| Fallback | Alternative approved execution path when the primary path is unavailable. |
| Bulkhead isolation | Separate resource pools so failure in one workload does not exhaust resources for others. |
| Asynchronous job processing | Accept a request, persist the work, and return a job ID while processing continues independently. |
| Queue depth / queue age | Number of pending jobs / how long jobs have waited; useful for detecting overload. |
| Dead-letter queue (DLQ) | Quarantine work that exhausts retries or cannot be processed for investigation. |

**Interview phrase:** “I would apply shared rate limits and backpressure, use bounded retries with exponential backoff and jitter, and move long-running jobs to an asynchronous queue with clear user-facing status.”

## 4. Durable execution and distributed-system correctness (Q12–13)

| Keyword | Meaning / when to use it |
|---|---|
| ★ Durable execution | Preserve workflow progress across worker crashes and process restarts. |
| Workflow orchestration | Coordinate steps, dependencies, retries, timers, and state; Temporal is one example. |
| Checkpointing | Persist intermediate progress so execution can resume without starting over. |
| ★ Idempotency | Repeat the same logical operation without additional unintended business effects. |
| Idempotency key | Stable identifier for a logical operation; deduplication must be enforced at the destination or equivalent transactional boundary. |
| ★ Ambiguous execution outcome | A request times out or loses its response, so the actual remote outcome is unknown. |
| ★ Reconciliation | Compare recorded execution state with authoritative remote state or operation status and resolve discrepancies. |
| Transient vs. permanent failure | Temporary failure may justify bounded retry; permanent failure requires a change or intervention. |
| At-least-once execution | An operation may be attempted more than once; duplicates must be handled safely. |
| Exactly-once business effects | A logical operation has one intended effect; requires end-to-end guarantees, not merely durable orchestration. |
| Partial failure | Some operations succeed and others fail or remain uncertain. |
| ★ Optimistic concurrency control (OCC) | Detect conflicting updates using a version or expected-state check at write time. |
| Conditional write / compare-and-set (CAS) | Atomically apply a write only if the expected version or value still matches. |
| ETag / If-Match | HTTP version validator and request precondition that can prevent overwriting a changed resource when supported. |
| Race condition | Concurrent operations produce an unintended result depending on their timing. |
| Stale state | A previously read value or plan no longer reflects current authoritative state. |
| Compensating transaction | A separate business operation that semantically reverses an earlier effect where feasible; not necessarily a true rollback. |

**Interview phrase:** “I would use durable execution with per-operation state and destination-enforced idempotency. I would reconcile ambiguous outcomes before unsafe retries and use optimistic concurrency control to prevent stale plans from overwriting newer decisions.”

## 5. AI security, authorization and permission-aware RAG (Q10–11)

| Keyword | Meaning / when to use it |
|---|---|
| ★ Trust boundary | Boundary across which data, identity, or authority must be independently verified. |
| ★ Principle of least privilege | Grant only the access and actions required for the authorized task. |
| Scoped credentials | Tokens restricted by permissions, resource, audience, or duration; keep them in the trusted execution layer. |
| Delegated authorization | A service acts on behalf of a user within authorized scope. |
| ★ Policy enforcement point (PEP) | Trusted component that permits or denies an operation according to policy. |
| Policy decision point (PDP) | Component that evaluates a policy and returns the authorization decision. |
| ACL / RBAC / ABAC | Resource access lists / role-based access control / attribute-based access control. |
| Action-level authorization | Check the specific operation, resource, parameters, purpose, and destination, not only read access. |
| Indirect prompt injection | Untrusted content attempts to instruct the LLM to violate its intended task or authority. |
| Data exfiltration | Unauthorized transfer or disclosure of information. |
| Data loss prevention (DLP) | Controls that detect or prevent prohibited disclosure or transfer of sensitive data. |
| Defense in depth | Multiple complementary security controls rather than relying on a single mechanism. |
| ★ Tenant isolation | Prevent one customer or tenant from accessing another tenant's data or execution context. |
| ★ Security trimming | Restrict retrieval results to resources the authenticated user is authorized to access. |
| Authorization freshness | Ensure decisions reflect current permissions rather than stale indexed or cached ACLs. |
| Authoritative permission source | Trusted source of current access rights and policy decisions. |
| Cache invalidation | Remove or reauthorize cached data and derived answers affected by permission or content changes. |
| Fail closed | Deny access or execution when required authorization cannot be verified. |
| Audit trail | Record relevant identity, actions, policy decisions, and outcomes for investigation and accountability. |

**Interview phrase:** “The LLM can propose an action, but cannot authorize it. I would enforce least privilege at a trusted policy enforcement point, isolate tenants, perform security trimming, and recheck authorization before constructing model context or executing tools.”

## 6. AI architecture and evaluation (Q2, Q5, Q7)

| Keyword | Meaning / when to use it |
|---|---|
| ★ Configuration over customization | Reuse one execution architecture with validated, versioned customer-specific configuration. |
| Separation of concerns | Separate responsibilities such as orchestration, business rules, retrieval, authorization, and generation. |
| Execution context isolation | Give each run its own state, configuration, identity, and permitted context. |
| Hybrid AI architecture | Combine semantic AI components with conventional deterministic computation and validation. |
| Deterministic execution | Fixed inputs and conditions produce predictable behavior; correctness still requires testing. |
| Probabilistic reasoning | Model inference handles semantic ambiguity but can produce incorrect or variable results. |
| Structured tool invocation | Translate model intent into typed, validated tool arguments rather than arbitrary commands. |
| Schema validation | Verify output shape, types, required fields, and constraints; not proof of factual accuracy. |
| Source grounding / provenance | Tie generated claims to supporting evidence and retain source identity, timestamps, and lineage. |
| Iterative retrieval and reasoning | Identify information gaps and refine research within a bounded workflow. |
| ★ Evaluation harness | Reusable infrastructure for running test cases, scoring results, and comparing versions. |
| Golden dataset / evaluation rubric | Curated test cases and expected behavior / explicit criteria for judging output quality. |
| Human-in-the-loop (HITL) | Involve a person at defined review, approval, or exception-handling points. |
| Configuration versioning | Track the prompts, policies, rules, and settings used in each release or execution. |

**Interview phrase:** “I would use configuration-driven orchestration, deterministic enforcement of hard business rules, source-grounded LLM generation, and a shared evaluation harness with use-case-specific rubrics.”

## 7. Customer discovery and delivery ownership (Q1–6)

| Keyword | Meaning / when to use it |
|---|---|
| Subject matter expert (SME) | Domain expert who helps uncover decision rules and validate representative cases. |
| Workflow decomposition | Break a business process into inputs, steps, dependencies, decisions, and outputs. |
| Value-based prioritization | Select work based on business impact, feasibility, risk, and effort. |
| Baseline / success criteria | Measure the current process and agree on what improvement will count as success. |
| Minimum viable product (MVP) | Smallest useful deliverable that tests the core value proposition. |
| De-risking delivery | Reduce uncertainty through phased delivery, validation, and measurable milestones. |
| Stakeholder alignment | Establish shared expectations, priorities, responsibilities, and trade-offs. |
| Adoption barriers / workflow friction | Obstacles that prevent users from integrating the solution into daily work. |
| Triangulation | Combine interviews, workflow observation, and telemetry to validate findings. |
| Dependency management | Identify blockers, owners, timelines, and alternative paths. |
| Parallel workstreams | Advance independent activities while blocked dependencies are resolved. |
| Synthetic data | Artificially generated examples used to test workflows without requiring real records; not a substitute for production validation. |
| Rebaseline the delivery plan | Renegotiate milestones when assumptions or constraints change. |
| Residual risk | Risk remaining after controls or mitigations have been applied. |

**Interview phrase:** “I would align with the customer on measurable success criteria, prioritize a high-value MVP, and de-risk delivery through parallel workstreams while communicating residual risks.”

## 8. Terms that interviewers often expect you to distinguish

| Do not confuse | Key distinction |
|---|---|
| Rate limiter vs. circuit breaker | Limit normal request volume vs. suspend calls to an unhealthy dependency. |
| Backoff vs. backpressure | Delay retries vs. regulate incoming work when capacity is constrained. |
| Canary vs. shadow deployment | Serve candidate results to limited live traffic vs. evaluate candidate results without serving them. |
| Rollback vs. mitigation | Rollback is one possible mitigation; mitigation does not necessarily require reverting a release. |
| Timeout vs. confirmed failure | A timeout can leave the outcome unknown; it does not establish that the remote operation failed. |
| Idempotency vs. concurrency control | Prevent duplicate effects of one logical operation vs. prevent conflicting operations from overwriting newer state. |
| Durable execution vs. exactly-once effects | Recover workflow progress vs. guarantee one logical business effect across systems. |
| Authentication vs. authorization | Establish identity vs. determine permitted actions. |
| Read access vs. disclosure permission | Being allowed to retrieve a record does not mean being allowed to send it elsewhere. |
| Schema validation vs. source grounding | Valid structure vs. factual support from evidence. |
| Synthetic test vs. production validation | Demonstrate behavior on artificial examples vs. establish behavior under representative real-world conditions. |

## 9. Memorization routine

Start with the ★ terms (23). Practice three steps: say a one-sentence definition, name the failure mode or business problem, and use the term in a complete interview answer. Cover one competency each day, then revisit terms you cannot explain without looking. Do not simply stack jargon: use two to four relevant terms per answer and explain the engineering decision behind them.

**Scope:** The original exercises are hypothetical design scenarios, not claims of personal production experience. Deployment strategies and a few adjacent technical concepts are supplemental. Statistical experimentation and early stopping remain in the separate preparation track.
