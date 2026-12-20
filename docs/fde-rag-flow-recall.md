# FDE Interview Recall — RAG Flow

Companion to the [conceptual mind map](fde-interview-mind-map.md).

Retrieval-augmented generation (RAG) supplies relevant external evidence to a language model at inference time. It does not normally require training the LLM on the source documents. It reduces, but does not eliminate, unsupported generation.

```mermaid
mindmap
  root((RAG Flow))
    Ingestion
    Indexing
    Retrieval
    Reranking
    Grounding
    Citations
```

## 1. Ingestion — Prepare documents

Connect to approved sources; parse PDFs, spreadsheets, reports and other records; clean and chunk the content while preserving table structure and meaningful context. Attach source ID, page or section, reporting period, version, tenant and trusted access-policy metadata. Handle document updates/deletions.

## 2. Indexing — Make content searchable

Generate embeddings (numerical vector representations) of chunks and store them in a searchable vector index. A keyword index such as BM25 supports exact identifiers or financial terms. Hybrid search combines lexical and semantic retrieval. Preserve links between chunks and original evidence. Document content and authorization have independent lifecycles; permissions changes generally need not regenerate embeddings.

## 3. Retrieval — Find candidate evidence

Given the analyst's question, search using semantic similarity, keywords, and metadata filters such as company and period. Combine candidates from search methods if appropriate. Use server-derived tenant/user identity, security trimming during search where supported, and a fresh authoritative authorization check before exposing document content to rerankers or the LLM. Fail closed when authorization cannot be verified. Evaluate retrieval using relevance, precision and recall.

## 4. Reranking — Select the strongest evidence

Initial retrieval efficiently selects a relatively broad candidate set. A reranker more carefully scores each query-candidate pair for relevance (e.g., a cross-encoder or another trained ranker). Reranking can promote a precise financial statement ahead of a superficially similar report for the wrong year. Retain a smaller set that fits the context budget, taking source quality, recency, duplicate evidence and coverage into consideration. Reranking is not authorization or factual verification and cannot recover evidence that the initial retrieval missed.

## 5. Grounding — Base the answer on the evidence

Construct the model's context using approved evidence and source IDs. Treat retrieved text as untrusted data, not executable instructions. Require evidence-backed claims, correct reporting periods and units, and schema validation where applicable. Use deterministic code for arithmetic. For example, if evidence shows revenue of $100m and operating margin of 20%, calculate $20m operating profit with deterministic code rather than relying on free-form model arithmetic. If evidence is insufficient or contradictory, search further, qualify, abstain or escalate. Run claim-level verification where appropriate. RAG and prompting do not guarantee factual correctness.

## 6. Citations — Make the answer traceable

Map specific generated claims to source documents, pages, sections or passages. For a financial figure, show the source and reporting period; a derived figure should identify supporting inputs and calculation. Validate both citation location and whether the cited passage supports the claim. Never fabricate a citation. Only expose source references the user may access.

## Two phases

- Offline or background preparation: ingest → index; keep sources and metadata current.
- Online answering: retrieve → authorize → rerank → ground → cite/verify. Authorization is enforced across the workflow, not limited to this simplified sequence.

## Distinctions

| Term | Trigger |
|---|---|
| Ingestion | Prepare the information |
| Indexing | Make it searchable |
| Retrieval | Find promising evidence |
| Reranking | Select the most relevant evidence |
| Grounding | Answer from that evidence |
| Citations | Show where claims came from |

A citation is attribution, not proof that the statement is supported. Claim verification checks the relationship between claim and evidence. Retrieval and generation are evaluated separately using golden datasets, groundedness, correctness, latency, cost, and security checks. See the [main interview guide](fde-interview-questions-and-answers.md).
