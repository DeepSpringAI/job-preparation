# Coforge — AI Architect: BerriBot interview preparation

Date: December 11, 2026  
Location: Santa Clara, CA (on-site)  
Source: recruiter-provided Coforge job description.

These are predicted practice questions, not verified BerriBot questions. Prioritize enterprise production architecture and delivery over Intel-specific hardware optimization.

## Preparation allocation (suggested, not official scoring)

- Enterprise RAG and LLM architecture: 25%
- Agentic AI: 20%
- Production deployment and scalability: 15%
- Evaluation and observability: 15%
- Security and governance: 10%
- Customer engagement and leadership: 10%
- Python and hands-on engineering: 5%

## Question bank

| # | Question | Keywords |
|---|---|---|
| 1 | Describe a production-grade GenAI system you architected and delivered. | Ownership, architecture, business impact |
| 2 | Design an enterprise AI platform supporting multiple business units. | Multi-tenancy, isolation, model gateway |
| 3 | How do you take GenAI from POC to production? | Evaluation gates, CI/CD, security, SLOs |
| 4 | How do you choose RAG, fine-tuning or prompt engineering? | Freshness, cost, adaptation |
| 5 | Design a model-agnostic AI platform. | Abstraction, routing, fallback |
| 6 | Design enterprise RAG over millions of documents. | Ingestion, chunking, embeddings, indexing |
| 7 | Improve retrieval accuracy when irrelevant documents are returned. | Hybrid search, reranking, query rewriting |
| 8 | Prevent hallucinations in RAG. | Grounding, claim checks, citations, abstention |
| 9 | Enforce document-level access control. | ACL, RBAC, metadata filters, tenant isolation |
| 10 | Select a vector database and chunking strategy. | HNSW, semantic chunking, recall |
| 11 | Architect production-grade agentic AI. | Orchestration, tools, state, guardrails |
| 12 | When should you use single versus multiple agents? | Complexity, coordination, latency |
| 13 | Recover a workflow that fails halfway through. | Checkpointing, durable execution, idempotency |
| 14 | Prevent unauthorized agent actions. | Least privilege, policy enforcement, human approval |
| 15 | Integrate enterprise applications through MCP. | Tool discovery, schemas, authentication, authorization |
| 16 | Deploy GenAI on Azure, AWS or GCP. | Managed services, networking, IAM, containers |
| 17 | Scale to thousands of concurrent users. | Autoscaling, asynchronous processing, caching |
| 18 | Reduce LLM latency and operational cost. | Token budget, routing, streaming, caching |
| 19 | Introduce a new LLM in production. | Shadow testing, canary, rollback |
| 20 | Design for availability and fault tolerance. | Circuit breaker, fallback, retries, blast radius |
| 21 | Evaluate RAG quality. | Retrieval eval, generation eval, golden dataset |
| 22 | Detect quality regression after prompt or model changes. | Baseline, regression tests, evaluation gates |
| 23 | Implement agent observability. | Distributed tracing, spans, OpenTelemetry |
| 24 | Diagnose an incorrect response. | Retrieval failure, context quality, generation failure |
| 25 | What production metrics matter? | TTFT, P95 latency, groundedness, cost, success rate |
| 26 | Protect against prompt injection. | Trust boundaries, validation, tool authorization |
| 27 | Prevent sensitive enterprise data leakage. | PII, DLP, encryption, data residency |
| 28 | Implement AI governance. | Audit trails, registry, policy enforcement |
| 29 | Engage a customer with unclear GenAI requirements. | Discovery, prioritization, feasibility, ROI |
| 30 | Translate a business problem into AI and lead implementation. | Stakeholder alignment, architecture, delivery, KPIs |

## Adaptive mock interview: priority question sequences

### Production experience
- Describe a real production AI system you helped build.
- Which components did you personally own?
- What failed in production, and how did you diagnose it?
- What measured outcome did you achieve? If no metric is known, say so.

### Enterprise RAG system design
- Design a knowledge assistant with private documents and multiple tenants.
- How do you enforce access before retrieval?
- How do you distinguish retrieval failure from generation failure?
- How do you evaluate changes before rollout?

### Agentic AI
- Design an agent that reads enterprise data and executes actions.
- Why use an agent rather than a deterministic workflow?
- What happens if an external action succeeds but the workflow crashes?
- How do you prevent prompt injection from triggering unauthorized actions?

### Customer and cloud architecture
- A customer requests a GenAI assistant. How do you scope the problem?
- Which cloud services and deployment patterns would you select, and why?
- How do you define measurable acceptance criteria?
- How do you balance latency, quality, cost and security?

### Hands-on engineering
- Design a Python API for asynchronous LLM requests with timeouts, bounded concurrency and rate limiting.
- Implement retry behavior without duplicating external writes.
- Describe how to test retrieval, tools and model outputs separately.

## Rehearsal order

1. Production system experience (Q1, Q3, Q30)
2. Enterprise RAG (Q6–9, Q21)
3. Agentic AI reliability and security (Q11, Q13–15, Q26)
4. Cloud deployment and observability (Q16–25)
5. Customer-facing architecture (Q29)

Answer with problem, constraints, architecture, trade-offs, production safeguards and measured outcome. Distinguish actual work from proposed design. Do not invent metrics or ownership.

