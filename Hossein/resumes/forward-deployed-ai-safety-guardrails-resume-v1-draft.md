# Hossein Akhlaghpour

> **Ideal-profile draft — AI Safety & Guardrails specialization (December 22, 2026).** Based on the canonical FDE résumé on `main`. The AI safety additions below are proposed target-profile wording, not verified employment claims; substantiate or revise them before using this draft for applications. The canonical application PDF remains unchanged.

**Principal AI Engineer & Forward Deployed Engineer | Applied AI, Enterprise AI Systems & Hands-on Software Engineering**  
San Francisco Bay Area, CA | hossein.akhlaghpour@gmail.com | https://linkedin.com/in/hosseinakhlaghpour

## Objective

Forward Deployed Engineer. Client-facing applied AI and hands-on software engineering with enterprise customers, from discovery through production deployment.

## Summary

Principal AI engineer and hands-on software engineer with 15+ years of production software engineering and 8+ years shipping machine learning systems. Architected and delivered an enterprise AI platform serving 100+ firms and processing approximately 600,000 monthly queries, and reduced deal-screening time from 4–5 days to under three hours. Built agentic AI systems, secure retrieval pipelines, LLM evaluation frameworks and distributed cloud services. **Proposed specialization:** enterprise LLM security and AI safety, including prompt injection mitigation, adversarial red-teaming, runtime guardrails, hallucination evaluation and topical scope enforcement. Worked directly with enterprise customers from discovery through production deployment. Earlier work includes production ML pipelines, real-time dispatch software, embedded and distributed systems, and high-volume data platforms. Comfortable owning both model quality and the software that has to run reliably around it: services, pipelines, scheduling, storage, and operational constraints. Objective: Forward Deployed Engineer. At Intapp I worked directly with clients and performed the Forward Deployed Engineer role; that was not my official Intapp title.

## Core Skills

- **AI architecture:** agentic systems (LangGraph, tool calling), RAG and hybrid search with reranking, multi-tenant isolation, model routing, semantic caching, quantization, AWS Trainium/Neuron
- **AI Safety & Guardrails (advanced target profile):** prompt injection detection and mitigation (direct and indirect), jailbreak testing and LLM red-teaming, content safety classifier integration, hallucination detection and mitigation, topical control and scope enforcement; defense-in-depth, adversarial regression testing, evidence-grounded generation and policy-based refusals
- **Software engineering:** Python, Java, C++, Spring, SQL, TypeScript; FastAPI, REST and gRPC services, event-driven systems; Docker, Kubernetes; testing, CI/CD, code review
- **Data and distributed systems:** AWS, Spark, Kafka, RabbitMQ, HBase, Solr, PostgreSQL, Amazon RDS, DynamoDB, vector databases
- **Machine learning:** PyTorch, TensorFlow, Keras, XGBoost, CatBoost, U-Net, LSTM, contextual bandits, NER, MLflow, Kubeflow
- **Platform and MLOps:** Terraform, Langfuse, LangSmith, Grafana and observability; shadow and canary releases
- **Customer delivery:** forward-deployed client work, discovery and solution design, pilots and proofs of concept, executive and technical presentations, integration with enterprise systems, security reviews

## Experience

### Brazen Lab — AI Research Engineer
Early-stage AI infrastructure startup | June 2026 – Present

- Developed low-precision optimization and model quantization techniques to improve LLM inference efficiency.
- Designed a compatibility layer for migrating CUDA-based workloads to AWS Trainium and presented architecture and benchmarks to AWS technical teams.

### Intapp — Principal Machine Learning Engineer, Enterprise AI Platform
Jan 2021 – Jun 2026

Performed client-facing Forward Deployed Engineer work with enterprise customers. Official title: Principal Machine Learning Engineer, Enterprise AI Platform.

- **Forward Deployed Engineer work:** Worked directly with enterprise clients and performed the Forward Deployed Engineer role, from discovery and workflow mapping through integration, security review, production deployment, and customer escalations. Official Intapp title: Principal Machine Learning Engineer, Enterprise AI Platform.
- **Customer to platform:** Embedded with 3 private-equity design partners to map deal workflows, then turned what I learned into the architecture for a multi-tenant agentic AI platform (Python, FastAPI, LangGraph). It grew to 100+ enterprise firms and about 1,500 monthly active deal professionals running about 600K queries a month, on a design built to scale to 10,000 tenants.
- **Workflow impact:** Cut deal screening from 4–5 days to under 3 hours across 70M+ CRM and document records. This drove about $4M in influenced ARR and a 15% renewal and expansion lift at pilot firms.
- **Secure retrieval architecture:** Designed hybrid retrieval and reranking that enforces legal ethical walls and row-level access controls, with zero data leaking between tenants. Led customer security and InfoSec reviews. Accuracy rose from 72% to 91% on a 1,200-case evaluation suite, with median latency under 2.5 seconds.
- **LLM security and adversarial testing (proposed):** Designed defense-in-depth guardrails for agentic RAG systems to detect and mitigate direct and indirect prompt injection, separate trusted instructions from untrusted retrieved content, and enforce authorized tool execution. Developed jailbreak testing and LLM red-teaming suites for policy bypass, unauthorized disclosure and unsafe tool use, with adversarial regression tests integrated into release evaluation.
- **Content safety and topical control (proposed):** Integrated input and output content safety classifiers with policy-based allow, refuse and escalate decisions; enforced intended enterprise workflow scope through intent classification, domain and tool constraints, and controlled handling of out-of-scope requests.
- **Hallucination detection and mitigation (proposed):** Designed evidence-grounded generation with source citations, claim-level verification against retrieved context, structured output validation and abstention or human review when evidence was insufficient; evaluated groundedness and unsupported claims alongside retrieval quality.
- **Production engineering and LLMOps:** Built automated evaluation that blocks regressions before release, plus CI/CD, shadow and canary rollouts, and observability (MLflow, Langfuse, Grafana). Tool-call failures fell 60%, and caching plus model routing cut model spend 35%.
- **Integrations and legal GenAI:** Built APIs and connectors linking the platform with customers' CRM, email and document systems. Shipped auditable legal narrative-generation workflows with human review, and a transformer NER pipeline over 5M+ emails at 0.93 F1.
- **Technical leadership:** Set architecture standards and ran design reviews across ML, backend and product teams. Mentored engineers and acted as the technical point of contact for strategic customer escalations.

### AutoGrid — Senior Machine Learning Engineer
Redwood City, CA | Nov 2019 – Jan 2021

- Built and improved production machine-learning pipelines that controlled more than 10,000 batteries in a smart-grid environment, including real-time forecasting and dispatch services under sub-2-second SLAs. Dispatch responsiveness improved 30%.
- Developed scalable Kubernetes and Spark pipelines on AWS to run the ML workloads, reducing compute cost by about $250K a year (35%) while holding required response times and avoiding SLA regressions.
- Reworked a real-time event dispatcher with a greedy heuristic algorithm, improving resolution and response time for live grid events.
- Improved the outage-detection pipeline and models with gradient boosting (XGBoost and CatBoost), raising precision and recall by 18%.
- Built a satellite-imagery vegetation-planning workflow for the power grid, using U-Net segmentation to flag the highest-risk spans for human drone dispatch across 25K+ miles of lines, working with utility customer teams.

### Vitachain — Director of Machine Learning
Belmont, CA | Nov 2017 – Nov 2019

- Led machine-learning development for digital-health applications, partnering with product and engineering to turn wearable and health-platform data into prediction and recommendation software.
- Built a contextual-bandit recommender with Vowpal Wabbit that selected user activities from PPG, Google Fit, and Apple Health signals for blood-pressure control.
- Developed a seq2seq LSTM model that predicted blood pressure from smartwatch PPG time series.

### Genapsys — Software Lead
Redwood City, CA | Apr 2013 – Aug 2016

- Joined as the first software developer and led software across embedded firmware-facing systems, backend services, and cloud infrastructure for DNA-sequencing workflows.
- Implemented DNA-sequence denoising and base-calling algorithms with PCA, Markov models, Naive Bayes, and AdaBoost, and integrated those algorithms into the sequencing software path.
- Led the full software stack: embedded software inside the DNA sequencer, Dockerized services exposing REST APIs, and an AWS deployment using Kubernetes, Spark, and HBase, with Kafka and RabbitMQ for service communication.
- Built embedded control software in C++, with Spring and the Java Native Interface, so the sequencer could be operated remotely with high security and data redundancy.

### Velti — Engineering Manager
San Francisco, CA | Nov 2010 – Apr 2013

- Led 10 software developers and released an advertising analytics and conversion-tracking product that became one of Velti’s top three strategic products.
- Built a multi-channel tracking system that handled about 50 billion records a month, integrating HBase, Solr, Amazon RDS, and DynamoDB.

### eBay — Software Engineer
Brisbane, CA | Jun 2009 – Nov 2010

- Led development of the Merchants Feed Report System, which delivered daily reports to more than 6,000 merchants.
- Implemented reporting on the BIRT report engine and Quartz schedules that sent a large volume of report emails without degrading the performance of the underlying system.

### Danisco — Senior Software Engineer
Palo Alto, CA | Jul 2008 – Jun 2009

- Led enterprise-search integration with Google Enterprise Search Appliance through Lucene-based interfaces.
- Migrated more than 50,000 documents from IBM content-management systems to Alfresco CMS.

## Education

**University of Cincinnati** — Master of Science in Physics | October 1998 – June 2003
