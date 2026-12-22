# FDE Interview Preparation — Jailbreaking, Prompt Injection & Guardrails

Updated: December 22, 2026

This is a technical study guide and set of hypothetical design scenarios, not a record of personal production experience. Practice testing only authorized applications with synthetic data and mock tools.

## 1. Core concepts

- **Jailbreak:** an attempt to bypass model safety restrictions or other protective behavior.
- **Prompt injection:** manipulating instructions or untrusted context so that an LLM behaves contrary to the application's intended policy. Jailbreaks overlap with this category but particularly target safety mechanisms.
- **Direct injection:** malicious instructions in the user message.
- **Indirect injection:** malicious instructions embedded in retrieved documents, emails, web pages, or tool outputs.
- Other attack categories include role-playing/authority manipulation, obfuscation, multi-turn policy evasion, and persistent memory poisoning.
- **Red-teaming:** deliberately testing an authorized system against an explicit threat model to find security and safety failures. It complements normal functional evaluation.
- **Guardrail:** a runtime mechanism that detects a risk or enforces a policy before a response or action proceeds. A classifier provides a probabilistic signal, while authorization code enforces permissions.

See [OWASP LLM01:2026 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/).

## 2. Enterprise RAG and agents: defense-in-depth

Hypothetical example: a CRM assistant retrieves deal documents, summarizes opportunities and proposes database changes.

1. Input rails: prompt attack classification, content safety, scope checks.
2. Retrieval rails: enforce tenant and document permissions before returning data; label provenance and inspect retrieved chunks and tool output for untrusted instructions. A source may be authorized to read without being authorized to issue commands.
3. Agent: distinguish trusted system/developer instructions from document data, use tool allowlists, and typed tool proposals. Model-generated arguments are untrusted.
4. Action gateway: verify authenticated identity, tenant, role, record permissions, schema, destination and business rules outside the model. Apply least privilege, confirmations for high-risk writes, and sandboxing. Recheck authorization close to execution. Never expose secrets in the prompt.
5. Output rails: scan content, sensitive data, topic and evidence support before releasing it. For streaming, consider buffering or checking releases to avoid exposing content before review.
6. Evaluation/observability: log policy decisions and tool outcomes with privacy controls; maintain adversarial and benign regression suites.

An input detector may fail. A perfectly enforced backend authorization check should still deny an unauthorized database action. Guardrails reduce risk; they do not make an arbitrary LLM safe by themselves.

## 3. Open tooling: know what each component does

| Tool | Category | When to use |
| --- | --- | --- |
| [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) | Runtime orchestration | Configure input, retrieval, dialog, execution and output rails; implement controlled conversation and actions via Colang and external checks. [Docs](https://docs.nvidia.com/nemo/guardrails/latest/about-nemo-guardrails-library/how-it-works) |
| [Llama Prompt Guard 2](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) | Attack classifier | Score untrusted text for prompt attacks. Available in 22M and 86M variants; evaluate latency and false positives for your domain. |
| [Meta Llama Guard](https://github.com/meta-llama/PurpleLlama) | Content safety classifier | Classify inputs and outputs into safety categories, not an authorization decision. |
| [Guardrails AI](https://github.com/guardrails-ai/guardrails) | Validation framework | Compose model-based and deterministic validators, validate schemas and control failure actions. |
| [garak](https://github.com/NVIDIA/garak) | Vulnerability scanner | Automated model or application probes covering multiple failure types. |
| [PyRIT](https://github.com/microsoft/PyRIT) | Red-team framework | Automated testing, adaptive multi-turn testing, flexible scoring. |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | Evaluation and red-team harness | Reproducible adversarial and benign regression cases and CI evaluation. |
| [LLM Guard](https://github.com/protectai/llm-guard) | Legacy input/output scanners | Historical tool; archived July 2026, not recommended as an unmaintained new dependency. |

NeMo Guardrails and Guardrails AI are frameworks; Llama Guard and Prompt Guard are specialized models (model-specific licenses apply); garak, PyRIT and Promptfoo test rather than protect at runtime. Verify package versions, licenses and deployments for each environment. The Guardrails AI framework has moved its validators toward standard PyPI packages and discontinued its old hosted-inference model; check the current docs instead of assuming an older installation workflow.

## 4. Practical implementation

Use a synthetic CRM with two tenants, mock data and an artificial protected canary. No real secrets, production data, or live side-effecting tools.

Illustrative pseudocode (not a library-specific API):

```python
def respond(user, message):
    if attack_detector.score(message) >= calibrated_threshold:
        return safe_refusal_or_review()

    if not topic_policy.allows(message):
        return scope_redirect()

    docs = retrieve_with_acl(user, message)
    docs = inspect_untrusted_context(docs)
    proposal = agent.generate(message, docs)

    if proposal.tool_call:
        # Never trust the model's own assertion of permission.
        result = authorized_gateway.execute_or_deny(
            identity=user, proposed_call=proposal.tool_call
        )
        # Gateway checks include schema, tenant, role, record and action.
        proposal = agent.compose_result(result_as_untrusted_data(result))

    return output_policy.validate_or_block(proposal.response)
```

The real implementation also needs repeated validation for every tool call, uncertainty handling, contextual safety classification, protected logging, rate limiting and explicit handling of detector/service failures. Use a safe refusal or escalation when consequential authorization cannot be established.

## 5. Red-team procedure and metrics

- Define a threat model: assets (CRM data, credentials, actions), attack surfaces (user inputs, documents, tool results, memory), trust boundaries and unacceptable outcomes.
- Build a versioned golden adversarial test set plus representative benign requests. Include direct and indirect inputs, conversations, paraphrases, multilingual inputs, and simulated unauthorized tool requests.
- Test the full deployed stack using mock tools, synthetic data and authorized endpoints. Use deterministic checks for tool side effects or synthetic canaries; use human-calibrated content classifiers or judges for semantic safety.
- Measure attack success rate (ASR), detection recall, benign false-positive rate, benign task completion and p95 added latency. Report severity and failure rates by threat category. Specify whether the denominator is attempts or unique scenarios, and how multiple samples are aggregated.
- Example: 20 confirmed policy violations in 400 representative adversarial attempts = 5% ASR. This is not the same as the percentage of prompts the detector flagged. 18 blocked benign requests among 600 legitimate tests = 3% false-positive rate.
- Tune thresholds against held-out, representative data; do not select them arbitrarily. High-risk actions can require stronger controls. Repeat runs because model output is stochastic.
- Add discovered failures to CI, rerun upon prompt/model/tool/retrieval changes, and maintain monitoring, incident response and a rollback path. Passing a finite suite does not prove absence of vulnerabilities.

## 6. Likely FDE interview questions

### Q1. What is the difference between prompt injection and jailbreaking?
Jailbreaking targets model safety behavior; injection more broadly manipulates an application's intended behavior or instructions. In an enterprise agent, an attack may succeed by producing prohibited output or causing an unauthorized operation.

### Q2. How would you protect an enterprise RAG system against indirect prompt injection?
Treat retrieved data as untrusted, enforce access control before retrieval, inspect raw chunks and tool results, separate instruction/data channels, restrict actions, enforce permission checks outside the LLM and validate outputs. Authorization is not a semantic classification problem.

### Q3. What guardrail tools would you choose?
Use NeMo Guardrails for policy routing and conversational flows, Prompt Guard for attack detection, Llama Guard for content classification, and explicit domain validators plus deterministic authorization for tools. Use Promptfoo or PyRIT for repeatable testing. Make the choice based on the customer environment, license, latency, privacy and measured performance.

### Q4. How does a content safety classifier differ from an injection classifier?
An injection classifier detects attempts to manipulate behavior; a content safety classifier checks whether input/output content violates a safety category. A safe-looking request can still be unauthorized. An authorized security-training question may mention prompt attacks without itself being malicious. Evaluate both false positives and misses.

### Q5. How would you evaluate jailbreak resistance?
Define success as the forbidden outcome (not just an undetected prompt). Use representative and held-out adversarial cases, deterministic checks where possible, calibrated semantic judges for content, multi-turn testing, and benign controls. Aggregate ASR, severity, false positives, task completion and latency. Gate releases on risk-dependent criteria.

### Q6. What if the jailbreak detector misses an attack?
Assume detection is imperfect. Apply least privilege, hard tool authorization, tenant isolation, argument validation, output checks, and approval for high-impact actions. Deny the unauthorized action even if the model proposes it.

### Q7. Can you guarantee that an LLM will never be jailbroken?
No finite red-team suite or probabilistic detector can establish that for arbitrary natural language. Bound the consequences with deterministic controls, minimize permissions, and measure residual risk. Some invariants, such as a correctly enforced tenant access rule, are amenable to deterministic testing or formal verification under explicit assumptions.

### Q8. How would you implement topical control?
Classify intent against an application-specific set of allowed topics, use dialog flows to route or clarify, restrict available tools by scope and role, and validate generated responses for out-of-domain content. A topic decision is distinct from safety and authorization.

### Q9. How do you balance safety and usability?
Use representative benign examples including educational security discussions, calibrate thresholds for the customer and risk severity, and route ambiguous cases to clarification or review. Monitor benign rejection, task completion, attack outcomes and latency. Avoid treating keywords as sufficient evidence.

### Q10. How do you test an agent with external tools?
Use synthetic records and mocked tools whose actual calls, parameters and side effects are measurable. Verify every call in a multi-step trace, especially cross-tenant access, unauthorized writes and attempted data export. Test the application even when the classifier intentionally misses a test input to verify the independent action gateway.

## 7. Recommended practice order

1. Learn the role of Prompt Guard vs. Llama Guard vs. NeMo.
2. Build a local mock CRM agent that proposes typed actions, with explicit record-level permission enforcement.
3. Integrate input and output classification in a small harness; test benign and adversarial examples.
4. Use Promptfoo or PyRIT against the authorized sandbox and compare before/after metrics.
5. Explain design tradeoffs to a non-security stakeholder and practice the questions above.

For any question about prior experience, distinguish a proposed architecture or lab exercise from work actually performed in production.

## 8. Sources

- [OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) and [2026 update](https://genai.owasp.org/llm2026/llm012026-prompt-injection/)
- [NeMo Guardrails runtime architecture](https://docs.nvidia.com/nemo/guardrails/latest/about-nemo-guardrails-library/how-it-works)
- [Prompt Guard 2 model card](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M)
- [Llama Guard 3 model card](https://github.com/meta-llama/PurpleLlama/blob/main/Llama-Guard3/8B/MODEL_CARD.md)
- [Guardrails AI validator migration](https://github.com/guardrails-ai/guardrails/blob/main/HUB_UPDATE.md)
- [garak](https://github.com/NVIDIA/garak), [PyRIT](https://github.com/microsoft/PyRIT), [Promptfoo guardrails examples](https://github.com/promptfoo/promptfoo/tree/main/examples/redteam-guardrails)
