# Forward-Deployed Engineer Interview Practice — Customer Discovery

## Roadmap

Rotate between distinct practice tracks rather than concentrating exclusively on model-release experimentation:

| Track | Focus |
|---|---|
| AI evaluation and experimentation | Benchmarks, sequential testing, release gates |
| Customer discovery and problem formulation | Workflow discovery, pain points, business outcomes, scoping |
| AI system design | RAG, agents, context engineering, orchestration |
| Production engineering | Reliability, scalability, cost, latency, debugging |
| Security and governance | Permissions, data isolation, agent authority, auditability |
| Practical coding | Python, APIs, data processing, implementation and debugging |
| Product thinking and leadership | Prioritization, trade-offs, stakeholder alignment, adoption |

## Practice approach

Emphasize conceptual understanding, engineering judgment, technical vocabulary, and concise interview delivery. Ask one question at a time, allow the candidate to answer without supplying the solution first, and provide targeted coaching and follow-up questions. Include hands-on coding in a separate track. Distinguish actual production experience from hypothetical design examples.

## Track: Customer discovery and problem formulation

The goal is to convert an ambiguous customer request into a well-defined, valuable, feasible engineering problem before choosing a solution. Explore workflow, bottlenecks, users, business outcomes, constraints, scope, implementation, and adoption in sequence. Draw on enterprise AI and configurable CRM experience where relevant.

### Question 1 — The ambiguous customer request

**Hypothetical scenario:** A private equity firm tells you: “Our analysts spend too much time researching potential investments. We want an AI agent that automates this process.” The customer expects you to demonstrate meaningful progress within four weeks.

You are meeting the head of the investment team for the first time. No detailed requirements have been supplied.

**Interview question:** How would you conduct the first customer meeting? What would you want to understand before deciding what to build?

Answer in approximately 60–90 seconds. Focus on the discovery process rather than choosing models, frameworks, or system architecture prematurely. The hypothetical four-week deadline is a training constraint, not a claim about an actual employer.

## Session log

Question 1 posed; candidate response and coaching not yet recorded.


## Practice round: Workflow discovery and prioritization

### Question 1 — First customer meeting

**Candidate answer:** Interview a subject matter expert and examine historical investment cases to identify inputs, outputs, intermediate steps, reasoning, and criteria for a successful investment. Convert the process into structured steps.

**Strengths:** SME engagement, historical case analysis, workflow decomposition, and domain-specific decision criteria.

**Coaching:** Also identify pain points and time-consuming bottlenecks, establish measurable business and product success criteria, distinguish automation from expert judgment, and scope a feasible initial deliverable. Historical investment outcomes are not necessarily immediate or reliable measures of the AI product's value.

**Interview-ready answer:** My first step would be to understand the existing workflow rather than immediately design an AI solution. I would work closely with subject matter experts and examine representative historical cases to understand the inputs, outputs, intermediate steps, business rules, and decision criteria. At the same time, I would identify major bottlenecks, understand which steps consume the most time, and distinguish repetitive activities from those requiring expert judgment. Based on that discovery, I would establish measurable success criteria with the customer and identify a high-value, feasible part of the workflow that we could automate within the initial four-week delivery window.

### Question 2 — Prioritizing the first deliverable

The customer describes three activities in the current investment research workflow: gathering company information from documents and public sources (60% of analyst time), analyzing and comparing investment opportunities (30%), and making the final investment recommendation (10%). The customer wants the agent to perform the entire workflow. You have four weeks for the first deliverable. Which part would you prioritize, and how would you explain your decision to the customer?

The percentages are hypothetical training assumptions, not observed customer data.

### Question 2 — Candidate answer and coaching

**Candidate answer:** Prioritize information gathering because it consumes the most analyst time, but implement enough analysis and ranking to guide the search and assess the quality of the evidence. Keep final investment decisions with humans. Use an iterative loop to refine search criteria and document analysis.

**Strengths:** Value-based prioritization, recognition of workflow interdependence, iterative retrieval and reasoning, evidence quality assessment, human-in-the-loop decisions, and feedback.

**Improvements:** Consider data access, implementation feasibility and risk before committing. Establish a baseline and measure net analyst time saved, including verification and correction. Scope the analysis component to relevance, evidence quality, and missing information rather than sophisticated investment judgment. Distinguish within-run research refinement from human feedback across cases; bound the research loop by evidence coverage, time and cost. Preserve citations and surface uncertainty.

**Interview-ready answer:** I would prioritize information gathering because it accounts for 60% of analysts' time, provided the necessary data is accessible and the automation is feasible. However, I would not treat information gathering as an isolated activity. Effective research requires understanding downstream analytical objectives. I would build an iterative workflow in which the AI gathers information, evaluates its relevance and quality, identifies gaps, and refines its search. I would keep final investment decisions with the human expert while incorporating their feedback to improve the system over time. For the initial four-week MVP, I would measure time savings, completeness, and accuracy of the research output.

### Question 3 — Managing stakeholder expectations

The head of the investment team rejects your proposed MVP: “I don't want just a research assistant. I want the AI to tell us which companies we should invest in. Otherwise, what's the point?” You have four weeks and believe autonomous investment recommendations cannot be made reliably in that time. How would you respond and align the customer around a valuable, credible deliverable without simply rejecting their ambition?

This hypothetical question tests stakeholder management, expectation setting, negotiation, and phased delivery. No real investment decision is requested.

### Question 3 — Candidate answer and coaching

**Candidate answer:** Maximize the value of AI within the four-week time and resource constraints. Treat the initial deliverable as an intermediate step toward the customer's longer-term automation objective. Prefer a credible solution with a high probability of success over promising an ambitious result that falls short of requirements.

**Strengths:** Ownership, expectation management, value optimization, incremental delivery, risk management, and alignment with long-term customer objectives.

**Improvements:** Acknowledge the customer's vision first. Avoid sounding defensive about what cannot be delivered. Offer a tangible decision-support MVP (a ranked shortlist based on agreed criteria, supporting evidence, risks, and human approval), and agree on measurable milestones. Expand autonomy only if the results and risk controls justify it; do not imply that full automation is guaranteed or necessarily appropriate. The proposed shortlist remains subject to validation and feasibility within the available time.

**Interview-ready answer:** I completely agree with your long-term objective. What I want to ensure is that we maximize the value of your investment within these four weeks. Rather than attempting to automate the entire decision-making process immediately, I would propose delivering a system that researches companies, ranks opportunities against your agreed criteria, and provides supporting evidence for each assessment. This would give your analysts immediate value while allowing us to validate the quality of the AI's reasoning against your experts' judgment. Once we establish that foundation, we can progressively expand automation wherever the results justify it. This approach allows us to deliver something useful within four weeks while reducing the risk of building a system that does not meet your expectations.

**Vocabulary:** De-risking delivery; phased delivery; measurable milestones; stakeholder alignment.

### Question 4 — User adoption and change management

Four weeks later, the prototype produces accurate, evidence-backed research reports and substantially reduces initial research time in a pilot. The head of the investment team is impressed. However, analysts continue using their manual workflow and rarely use the AI system. You are responsible for the outcome, not just shipping the technology. How would you investigate why adoption is low, and what would you do next?

This hypothetical exercise tests user discovery, adoption barriers, workflow integration, trust, and ownership of business outcomes. The pilot performance is assumed for the exercise, not a measured result from an actual customer.

### Question 4 — Candidate answer and coaching

**Candidate answer:** Interview people who use the system and people who do not. Understand the value active users receive and why others do not use it, including whether they are unaware of it or tried it and disliked it. Address those concerns through incremental product changes.

**Strengths:** User research across adopters and non-adopters, adoption barrier analysis, value proposition validation, product awareness, and iterative development. Avoid assuming low adoption reflects resistance to change.

**Improvements:** Complement interviews with privacy-conscious usage telemetry (activation, workflow completion, repeat usage) and direct workflow observation. Identify root causes before changing the product. Potential barriers include trust, latency, poor integration, inadequate onboarding, insufficient value, and lack of control. Prioritize fixes and measure whether adoption and net productivity improve.

**Interview-ready answer:** I would approach low adoption as a product discovery problem. First, I would interview both active users and non-users to understand the perceived value, adoption barriers, and unmet expectations. I would complement those interviews with usage telemetry and direct observation of the analysts' existing workflows. This would help me determine whether the problem is related to awareness, usability, trust, workflow integration, or insufficient business value. Based on these findings, I would prioritize improvements, deliver them incrementally, and measure whether adoption and productivity improve.

**Vocabulary:** Qualitative feedback, quantitative telemetry, triangulation, workflow friction, adoption barriers.

### Question 5 — Conflicting stakeholder requirements and scalability

After interviewing users, you discover a new challenge: one investment team wants the AI to rank opportunities based primarily on financial performance; another prioritizes market growth and competitive advantage; a third wants different criteria for each industry. Each team asks for a customized version of the system. The customer expects you to support all teams without creating three separate products that are difficult to maintain.

**Interview question:** How would you approach these conflicting requirements? How would you balance customer-specific customization against building a reusable, maintainable AI platform?

This hypothetical drill tests requirements negotiation, abstraction, configuration versus customization, and reusable system design. No specific architecture is prescribed.

### Question 5 — Candidate answer and coaching

**Candidate answer:** Use a common agent implementation and execution loop, with team-specific prompts, parameters, and evaluation criteria. Evaluate each team's performance independently. Execute jobs sequentially or concurrently as appropriate rather than creating three separate agents or codebases.

**Strengths:** Configuration-driven architecture, shared orchestration, separation of reusable infrastructure from business logic, independent evaluation, and flexible execution.

**Improvements:** Represent scoring weights, thresholds, industry-specific criteria and hard exclusion rules in validated structured configuration rather than relying exclusively on prompts. Share the evaluation harness, with team-specific datasets and rubrics plus common reliability and safety tests. Isolate each execution's state, context, configuration, and permissions. Version configurations, prompts and other relevant dependencies for traceability, regression testing and rollback; exact output reproduction may not be possible with nondeterministic models or changing external data. Consider team defaults and industry-specific overrides without proliferating configurations or premature abstractions.

**Interview-ready answer:** I would separate the common execution architecture from the team-specific business logic. We could build a shared agent execution engine responsible for information retrieval, reasoning, validation, and orchestration. Each team would have its own configuration containing investment criteria, scoring weights, prompts, business rules, and evaluation rubrics. This would allow us to independently evaluate performance for each team without maintaining separate codebases. I would also version these configurations and isolate execution contexts so changes for one team do not unintentionally affect the others. This approach gives us flexibility to address customer-specific requirements while maintaining a scalable and reusable platform.

**Vocabulary:** Configuration over customization, shared orchestration layer, evaluation harness, domain-specific evaluation rubric, execution context isolation, configuration versioning.

### Question 6 — Delivery under external dependencies

You have committed to a four-week pilot. At the end of week one, the customer's security team informs you that approval for access to production CRM data and internal documents will take at least three more weeks. Without that data, you cannot fully validate the system against the real workflow. The business sponsor still expects a working solution by the original deadline.

**Interview question:** How would you handle the dependency, communicate with the business sponsor and security team, and keep delivering meaningful progress without compromising data security or misleading the customer about what has been validated?

This hypothetical drill tests dependency management, parallel workstreams, stakeholder communication, security constraints, and delivery ownership.

### Question 6 — Candidate answer and coaching

**Candidate answer:** Acknowledge the importance of security and avoid bypassing or jeopardizing it. Communicate that real production-data performance cannot be validated without access. Seek authorized schemas, representative samples, or synthetic data, collaborating with domain experts to validate representativeness. Build the foundational workflow, configurable architecture, and evaluation harness in parallel, leaving room for adjustments. When access is approved, refine and integrate faster than starting from scratch.

**Strengths:** Security awareness, dependency mitigation, schema-based development, SME collaboration, synthetic data, configurable architecture, evaluation readiness, and transparent communication of validation limitations.

**Improvements:** Partner with security to clarify approval requirements, ownership and timelines, and consider authorized least-privilege alternatives such as a sandbox or read-only access. Even schemas and anonymized samples may be sensitive and require approval. Rebaseline milestones with the sponsor, explicitly distinguishing a four-week prototype from production readiness. Synthetic testing can exercise interfaces, workflows and selected failure cases but cannot establish real-world accuracy, data quality, or business impact. Maintain a list of assumptions and unresolved risks; reserve time for authorized integration and acceptance testing.

**Interview-ready answer:** First, I would acknowledge that security and compliance are non-negotiable, and we would not compromise them to meet a delivery deadline. However, I would look for ways to decouple engineering progress from production data availability. I would work with the security team to determine whether we could access approved data schemas, anonymized samples, or representative synthetic datasets. I would collaborate with domain experts to ensure those datasets reflect realistic business scenarios. In parallel, we could develop the foundational architecture, workflow orchestration, integration interfaces, and evaluation harness. I would communicate transparently to the business sponsor which capabilities we can demonstrate within four weeks and which aspects require validation against real customer data. Once access is approved, we would be in a better position to accelerate integration, refine our assumptions, and complete production validation.

**Vocabulary:** Circumvent security controls; compromise data security; adhere to security policies; parallel workstreams; decouple development from external dependencies; rebaseline the delivery plan; residual risk; validate architectural feasibility.

### Question 7 — When not to use generative AI

The customer wants an LLM agent to automate the following steps: calculate financial ratios from structured financial records, exclude companies that violate mandatory investment criteria, extract relevant information from unstructured company documents, and write a research summary explaining the evidence. The customer believes using an LLM for every step will make the system more intelligent.

**Interview question:** How would you determine which steps should use generative AI and which should use conventional software? How would you explain the trade-off to the customer?

This hypothetical drill tests technology selection, deterministic versus probabilistic computation, cost, reliability, maintainability, and product judgment. The scenario is a design exercise, not an investment recommendation.

### Question 7 — Candidate answer and coaching

**Candidate answer:** Financial calculations and mandatory investment exclusions should not rely directly on an LLM because its outputs can be probabilistic and incorrect. Extraction from unstructured documents and research summary generation are better suited to LLMs. Generative AI can still generate conventional code for calculations and eligibility checks, which can be validated against historical data and expected results.

**Strengths:** Appropriate technology selection, hybrid architecture, awareness of hallucination risks, and the distinction between AI as a runtime reasoning engine and AI as a software development accelerator.

**Improvements:** Variability in wording is acceptable, but factual errors in extraction or summaries are not. Ground claims in sources, validate extracted values, retain provenance, and route missing or ambiguous inputs to review instead of silently passing or rejecting a company. Deterministic code can be consistently wrong: review generated code, test independently verified expected outputs, boundary conditions, missing values, units, periods and division by zero, and version the validated implementation. Avoid unnecessary runtime regeneration. Use deterministic components where appropriate and constrain model authority.

**Interview-ready answer:** I would distinguish between tasks that require deterministic correctness and those that require semantic understanding. Financial calculations and mandatory investment rules should be implemented using conventional software because they require accuracy, consistency, and reproducibility. Information extraction and research synthesis are better suited to LLMs, provided that we implement appropriate validation, source grounding, and uncertainty handling. However, we can still leverage generative AI to accelerate the implementation of deterministic components by generating code, validating it against historical cases and edge conditions, and deploying it as a conventional software component. My objective would be to leverage AI wherever it adds value without introducing unnecessary uncertainty, cost, or complexity into the production system.

**Vocabulary:** Hybrid AI architecture; deterministic execution; probabilistic reasoning; source grounding; code generation versus runtime inference; deterministic business rules.

### Question 8 — Production troubleshooting and customer communication

The research assistant has been deployed and was working well. Typical end-to-end research requests took about 30 seconds. Starting this morning, users report that similar requests sometimes take two or three minutes. The customer is concerned, and the cause is unknown. The workflow retrieves documents, calls external data APIs, makes multiple LLM calls, and generates a structured report.

**Interview question:** What would you do in the first hour? How would you identify the bottleneck, decide on immediate mitigation, and communicate with the customer while the root cause is still unknown?

This is a hypothetical bridge into production engineering and incident response, not a claim about a previous employer or measured system performance. Focus on diagnostic reasoning rather than memorizing tools or statistical calculations.

### Question 8 — Candidate answer and coaching

**Candidate answer:** Decompose the workflow and construct diagnostic requests that exercise or bypass individual components. Compare response times to isolate suspected bottlenecks. Inspect available logs and component/request timing metrics. Compare historical fast requests against current slow requests to detect changes in workload characteristics, system behavior, LLM response quality, or unhandled code paths. Narrow the investigation to likely causes and consider a rollback if a timely fix is not possible. The scenario's degraded latency is two to three minutes (the candidate briefly misspoke as seconds).

**Strengths:** System decomposition, controlled diagnostic testing, component isolation, observability awareness, historical comparison, workload characterization, hypothesis-driven debugging, and rollback awareness.

**Improvements:** Start with existing telemetry and customer-impact assessment rather than generating additional load; inspect request traces, per-stage latency, queue times, errors, retries, token counts, and P50/P95/P99 as appropriate. Compare like-for-like requests and investigate recent changes in deployment, model, prompts, configuration, traffic, external dependencies, or infrastructure. Use controlled representative tests to confirm hypotheses when telemetry is insufficient. Communicate early to the sponsor, distinguish facts from hypotheses, and establish a status-update cadence. Mitigate before full root-cause resolution where feasible; rollback only when evidence suggests it will help and it is safe. Avoid reducing mandatory correctness or security controls to improve latency. Verify recovery through monitoring and user experience.

**Interview-ready answer:** My first priority would be to assess the customer impact and stabilize the system. I would examine existing telemetry, especially end-to-end latency distributions and distributed traces, to identify which stages are contributing to the degradation. I would compare slow requests with historical healthy requests and review recent changes in traffic, deployment, configuration, and external dependencies. If the telemetry is inconclusive, I would design controlled diagnostic requests to isolate components and validate my hypotheses. In parallel, I would communicate the known impact to the customer and explore safe mitigation, including a rollback if a recent change is implicated. Once service is restored, I would complete the root cause analysis and implement preventive measures.

**Vocabulary:** Distributed tracing; latency breakdown; tail latency; workload characterization; hypothesis-driven debugging; incident mitigation versus resolution; regression; rollback; blast radius.

### Question 9 — Retry amplification and dependency failures

Following the initial investigation, traces identify an external company-data API as the primary latency bottleneck. Requests to that API increasingly return HTTP 429 (rate limit exceeded) during peak traffic. The agent automatically retries failed calls, and some workflows issue several API calls. The customer wants every report to remain complete and expects latency to return to the previous baseline.

**Interview question:** How would you redesign the interaction with the external API to reduce latency and prevent retries from making the incident worse? If some data cannot be retrieved, how would the agent behave and what would you tell the customer?

This hypothetical drill tests dependency resilience, rate limiting, retry strategy, graceful degradation, data freshness, and communicating trade-offs. No particular vendor or implementation is assumed. Focus on engineering concepts rather than calculations.

### Question 9 — Candidate answer and coaching

**Candidate answer:** Establish a response-time threshold rather than continuously retrying and making the customer wait. Return a meaningful status indicating that the service or result is temporarily unavailable. Queue unfinished work for asynchronous processing when the dependency has capacity, and notify the customer through an approved messaging or email channel when the result is ready.

**Strengths:** Latency budget, bounded synchronous waiting, asynchronous job processing, deferred execution, and customer-facing status/notification. Recognizes the trade-off between synchronous completion and responsiveness.

**Improvements:** Asynchronous processing alone does not fix API rate limiting. Respect Retry-After where supplied; enforce shared rate and concurrency limits aligned with provider quotas, cap retry attempts, use exponential backoff with jitter, and consider a circuit breaker for persistent dependency failure (not a substitute for rate limiting). Cache sufficiently fresh, authorized data and deduplicate equivalent requests when safe. Make the queue durable, bounded, fair, and subject to deadlines; resume at a controlled pace rather than releasing all jobs simultaneously. Use idempotency and checkpoints to avoid duplicate work, and make terminal failures visible. Return a job ID and pending status (e.g., HTTP 202 Accepted when appropriate), optionally presenting a clearly labeled partial report with provenance, freshness, and missing information. Never invent required facts or imply that an incomplete report is complete. Notifications should avoid sensitive data and direct users to authorized results. Distinguish acknowledgement latency from completion latency; the original 30-second completion target cannot be guaranteed during a dependency outage or capacity constraint. Agree on realistic service objectives and measure queue age, 429 rate, retry volume and completion latency.

**Interview-ready answer:** I would address this at two levels. First, I would protect the external API by controlling our request rate, respecting its retry guidance, and using bounded retries with exponential backoff and jitter. Second, I would establish an end-to-end latency budget and decouple long-running requests from the synchronous customer interaction. If a report cannot be completed within that budget, I would return a job ID and a clear status, queue the remaining work, and notify the user when the report is available. If we can provide a useful partial result, I would explicitly identify the missing information. I would also explain that we can keep the application responsive, but cannot guarantee the original completion time while the external provider is rate-limiting us.

**Vocabulary:** Latency budget; asynchronous job processing; rate limiting; exponential backoff; jitter; circuit breaker; retry amplification; graceful degradation; backpressure; idempotency; acknowledgement versus completion latency.

### Question 10 — Enterprise AI security and prompt injection

A research agent can read company documents and access an enterprise CRM through API tools. It encounters a document containing text instructing it to ignore previous instructions, retrieve confidential CRM records, and send those records outside the organization. The document is an untrusted data source. The agent has legitimate CRM access on behalf of the signed-in user.

**Interview question:** How would you design the system so that the agent cannot be tricked by document content into performing unauthorized actions, even if the LLM itself follows the malicious instruction? Explain what should be enforced by the application or tool layer rather than relying on prompting alone.

This hypothetical drill shifts from production resilience to security and governance. It tests trust boundaries, indirect prompt injection, least privilege, authorization, and safe tool execution. No real records or attack execution are involved.

### Question 10 — Candidate answer and coaching

**Candidate answer:** Do not give the LLM direct access to underlying enterprise data. Mediate access through APIs and ACLs using appropriately scoped credentials. Translate natural-language intent into structured operations and enforce access-control policies before executing them. Treat this application-level authorization mechanism as a guardrail.

**Strengths:** Mediated access, scoped authorization, structured tool invocation, least privilege, and independent policy enforcement. Strong connection to configurable enterprise CRM architecture.

**Critical gap:** Authorization to read data is not authorization to disclose or transfer it. An injected document could induce an agent to read records that the signed-in user legitimately has permission to see, then attempt to send them outside the organization. Enforce both resource access and action/egress policies, independently of the LLM. Do not give raw API credentials to the LLM; use a trusted executor with short-lived, scoped delegated credentials and server-side checks of principal, tenant, resource, action, and destination. Bind available tools and permitted operations to trusted user-authorized task context rather than letting an untrusted document or generated prompt grant new authority. Validate structured arguments; avoid unrestricted command execution or generic network egress. Restrict tool capabilities to read-only where possible, use destination allowlists and data loss prevention, and require explicit, informed approval bound to exact sensitive actions where policy permits; approval cannot override prohibited operations. Audit decisions and test attacks involving legitimately readable data, not just denied resources. Prompt separation and injection detection are defense-in-depth, not the security boundary.

**Interview-ready answer:** I would treat the LLM as an untrusted reasoning component rather than a security authority. It would propose structured tool calls, and a trusted application layer would independently authorize those calls against the authenticated user's permissions and the task's allowed actions. Credentials would remain in the execution layer, and retrieved documents would be treated as untrusted data rather than instructions. I would enforce not only what the agent can read, but also what it can do with that information, including destination restrictions, data loss prevention, and approval requirements for permitted sensitive actions. That way, even if the LLM is manipulated by prompt injection, it cannot acquire additional privileges or perform actions outside the authorized scope.

**Vocabulary:** Indirect prompt injection; least privilege; scoped credentials; trust boundary; policy enforcement point; action-level authorization; data exfiltration; data loss prevention (DLP); defense in depth; delegated authorization.

### Question 11 — Permission-aware RAG and multi-tenant data isolation

A shared enterprise RAG service ingests documents from multiple departments and customers into a vector database. Different users have different permissions, and permissions may change after ingestion. The LLM should receive only passages the authenticated user is currently authorized to see. Two documents may be semantically similar but have very different access restrictions.

**Interview question:** How would you design ingestion, indexing, retrieval, and context construction to enforce user- and tenant-specific access controls? What happens when a user's permission to a document is revoked after it has already been indexed?

This hypothetical drill focuses on permission-aware retrieval, tenant isolation, authorization freshness, cache invalidation, and context security. It is not a claim about the candidate's past implementation.

### Question 11 — Candidate answer and coaching

**Candidate answer:** Attach document metadata to each embedding and use it in a trusted policy enforcement layer. Separate semantic similarity from authorization. Only allow document access after the user's permissions have been checked. Once permission is revoked, the policy enforcement layer denies access.

**Strengths:** Metadata enrichment, separation of relevance and authorization, dynamic access control, permission-aware context construction. Permission changes need not require re-embedding unchanged document content.

**Improvements:** Preserve trusted tenant ID, source document ID, chunk ID, classification, and access-policy reference or ACL metadata on each chunk. Derive tenant identity and user identity from authenticated server-side context, enforce tenant isolation, and prefilter vector search where possible to improve authorized retrieval recall and reduce exposure. Treat indexed ACL metadata as a potentially stale optimization, not the source of truth. Recheck current authorization and document status against an authoritative policy source before fetching/releasing content to rerankers or LLMs. Fail closed when required authorization cannot be verified. Propagate revocations via permission-change events, invalidate affected retrieval/answer caches, and reauthorize or exclude previously stored document context from future model turns; already disclosed content cannot be retroactively recalled. Define revocation consistency and handle in-flight requests explicitly. Apply checks to citations, titles, logs, and downstream tools as appropriate; test cross-tenant isolation, stale ACLs and revocation. Keep embeddings and vector index access within trusted service boundaries.

**Interview-ready answer:** I would separate semantic retrieval from authorization. During ingestion, I would attach the tenant identity, source document identity, and access-policy metadata to each chunk. At query time, I would use the authenticated user's current identity and permissions to restrict vector search, then independently verify each candidate against the authoritative authorization service before adding its content to the LLM context. If a user's permissions are revoked, the authorization check should deny access even if the document remains indexed. I would also propagate permission changes to index metadata and invalidate affected caches and stored context. This allows us to enforce permissions without regenerating embeddings whenever access changes.

**Vocabulary:** Permission-aware retrieval; security trimming; policy enforcement point (PEP); authoritative permission source; authorization freshness; tenant isolation; cache invalidation; fail closed.

### Question 12 — Safe CRM write-back and execution correctness

The research assistant currently operates in read-only mode. The customer now wants it to update CRM records automatically after analyzing company documents. A user asks it to update investment-stage fields for 100 companies. Some API calls succeed, others time out, and for a timed-out call you cannot immediately determine whether the CRM actually applied the change.

**Interview question:** How would you design the write-back workflow so that it is safe, does not apply changes twice, can recover from partial failures, and makes it clear to the user which changes succeeded? Explain your approach before discussing code.

This hypothetical drill moves from read authorization to practical engineering of state-changing operations, execution reliability, and correctness. No specific CRM API or transactional guarantee is assumed.

### Question 12 — Candidate answer and coaching

**Candidate answer:** Maintain persistent state for each request, including completion and intermediate execution status. Use a durable workflow orchestration system such as Temporal. A scheduled recovery process could revisit stuck operations, diagnose problems, retry where appropriate, and report unresolved errors for human intervention.

**Strengths:** Durable execution, persistent workflow state, recovery/reconciliation, failure handling, and human escalation. Correctly separates long-running execution from individual request/process lifetimes.

**Critical gap:** A timeout is an ambiguous outcome, not proof of failure. The remote CRM might have committed a write before its response was lost. Durable workflow state does not itself guarantee exactly-once external side effects. Blind retries could repeat downstream notifications, audit events, or business operations. Temporal records workflow progress and supports automatic Activity retries; a separate cron process is not necessary for ordinary recovery. Activities may execute more than once, so make state-changing operations idempotent. See https://docs.temporal.io/activity-definition and https://docs.temporal.io/encyclopedia/retry-policies.

**Recommended design:** Persist a per-operation identifier, authorized intended change, and status (pending, in progress, succeeded, retryable failure, permanent failure, or unknown/reconciliation required). Give each logical update a stable idempotency key, reused across retries and enforced by the CRM or a transactional destination-side mechanism. Retry confirmed transient failures with bounded retry policies; escalate permanent failures. For ambiguous outcomes, query authoritative operation status or reconcile against CRM state before retrying; a matching field value confirms the desired current state, not necessarily that this specific operation executed or that downstream effects occurred once. If safe idempotent retry or reliable reconciliation is unavailable, do not blindly replay; leave the outcome unresolved and escalate. Use conditional writes/version checks when concurrent edits matter, recheck permissions at execution, and report per-record statuses. Verify or resolve ambiguous outcomes before marking them completed. Never claim an all-or-nothing batch transaction unless the CRM supports it. A scheduled reconciliation sweep may complement the durable workflow for exceptional cases.

**Interview-ready answer:** I would use durable workflow orchestration to persist the execution state of each CRM update. A workflow engine such as Temporal can resume interrupted execution and manage retries. However, a timed-out request may already have succeeded, so I would design each write as an idempotent operation using a stable operation identifier that the destination enforces. For uncertain outcomes, I would reconcile against the CRM before deciding whether to retry. I would distinguish transient from permanent failures, use bounded retries, and escalate unresolved cases. Finally, I would provide a per-record execution report so the user knows exactly which changes are confirmed, failed, or still uncertain.

**Vocabulary:** Durable execution; idempotency; idempotency key; ambiguous execution outcome; reconciliation; retryable versus non-retryable failure; optimistic concurrency control; partial failure; at-least-once execution.

### Question 13 — Concurrent updates and practical implementation

The agent reads a CRM record whose investment stage is Screening. It plans to change that stage to Due Diligence. Before the write executes, a human analyst changes the record to Rejected. The agent's queued job still holds the original proposed update.

**Interview question:** How would you prevent the agent from silently overwriting the analyst's more recent decision? Describe the data you would capture when planning the update, the conditions you would check when executing it, and how the workflow would respond to a conflict. Explain in plain language or pseudocode; full implementation is not required.

This hypothetical follow-up tests concurrent state changes, stale plans, conditional updates, and translating architecture into implementation logic. No particular CRM API guarantee is assumed.
