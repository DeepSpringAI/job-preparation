# FDE Interview Recall — Business Value

Companion to the [conceptual mind map](fde-interview-mind-map.md).

Scenario: a private equity firm requests an AI research agent, with four weeks to show meaningful progress. All numbers below are hypothetical teaching examples, not claimed results.

```mermaid
mindmap
  root((Business Value))
    Objectives
    Discovery
    Pain Points
    Feasibility
    MVP Scope
    Measurement
```

## 1. Objectives — What outcome does the customer want?

Distinguish the proposed solution (build an agent) from the underlying business objective (reduce research time, improve accuracy or increase throughput). Agree with the sponsor and users on measurable success criteria and acceptable quality, security and human-judgment constraints before delivery.

## 2. Discovery — People, process, historical cases

Work with subject matter experts, observe existing work, and examine representative historical cases. Identify inputs, outputs, intermediate steps, business rules, decision criteria, exceptions, downstream analytical needs, and data access requirements. Historical examples inform workflow design and evaluation; they do not necessarily require model training.

## 3. Pain points — Identify the highest-impact problems

Quantify time spent, errors, missing information, delays, operational friction and the consequences of poor outcomes. If 60% of analyst time goes to information gathering, 30% to analysis and 10% to recommendations, information gathering is a promising candidate; evaluate feasibility, risk and downstream needs before committing. Distinguish user-stated preferences from observed behavior.

## 4. Feasibility — What can we automate reliably?

Assess authorized data availability, implementation effort, existing integrations, model and conventional software capabilities, output quality, security and risk. Use a focused proof of concept if uncertainty matters. Use deterministic software for exact calculations and mandatory rules; use AI for semantic extraction/synthesis with evidence and evaluations. Retain human oversight for consequential expert decisions. If data approval is delayed, use only authorized alternatives or representative synthetic data; this demonstrates feasibility, not production accuracy.

## 5. MVP scope — Highest value within realistic constraints

Prioritize a high-value, feasible, end-to-end slice in the four-week time box. Agree on deliverables, measurable milestones, explicit exclusions and follow-on phases. Example: extract authorized company information, generate cited research briefs, and allow analyst review. Defer autonomous recommendations and unrelated integrations. Align stakeholder expectations; use decision support as a path to longer-term automation, not a promise that every task will become autonomous.

## 6. Measurement — Prove actual business improvement

Measure a baseline before the pilot. Compare representative cases of comparable difficulty using the manual and AI-assisted workflows. Include analyst prompting, reading, review and correction time, quality (accuracy, completeness, citations, missing evidence), latency, cost, security and user adoption. Example: manual analyst effort is 6 hours per case; AI-assisted preparation takes 2 hours and review/correction takes 1 hour; net analyst time is 3 hours, a 50% reduction. At 20 comparable cases per month that is 60 analyst-hours of capacity released, assuming adoption and comparable quality. This is not necessarily a cash saving or realized financial return. Account for inference, infrastructure, support, integration and operating costs when building an ROI estimate. Track adoption and repeat usage to verify benefits in practice.

## Mental anchors

- Understand: Objectives and discovery.
- Decide: Pain points and feasibility.
- Deliver: MVP scope and measurement.

## Interview principle

Understand the workflow and business outcome before selecting technology. Choose a feasible high-impact slice, preserve appropriate human control, and demonstrate real improvement using an agreed baseline, evaluation rubrics, and actual user outcomes.

For low adoption, interview active users and non-users, inspect privacy-conscious usage telemetry, observe friction, improve iteratively and track adoption, repeat usage and net productivity. Technical success does not automatically lead to business success.
