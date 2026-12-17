# Wave 2 — Bay Area AI job search

Research date: 2026-12-08 (America/Los_Angeles). This is research only. Nothing was submitted, no recruiter was contacted, and the approved resumes were not edited.

Sources checked today: Hossein’s Gmail LinkedIn job-alert messages, public Greenhouse / Ashby / Lever job APIs, and official career pages. LinkedIn was not scraped. A LinkedIn URL appears only when it was in an email that was actually read, or on a public page that was actually opened.

Scoring used the two approved resumes of the time, [FDE v5](../resumes/retired/forward-deployed-ai-resume-v5-approved.md) and [ML v5](../resumes/retired/principal-ml-platform-resume-v5-approved.md), both retired on 2026-12-14. From 2026-12-14, a single [master resume](../resumes/master-resume.md) is used for every application. Rubric: technical and resume alignment 35, seniority and ownership 20, interview-prep value 20, industry relevance 15, location and work arrangement 10. Interview format is an estimate unless the posting documents it.

Geography preference is the San Francisco–San Jose corridor. US-remote roles are labeled remote. Frontier-lab employers named for deferral (OpenAI, Anthropic, Google DeepMind, Meta, NVIDIA, and similar labs such as Waymo, Scale, Together, Perplexity, Odyssey, Pramaana, and Black Forest Labs) were not added as targets.

## 1. Apply next

### 1. Snowflake — Staff Forward Deployed Engineer, Frontier Engineering - Applied AI — 92 — FDE v5

- Location and work arrangement: Menlo Park, full-time. At least 25% of time on site with customers. Weekly office cadence was not stated.
- Posting date: 2026-12-04, 1:21pm Pacific (Ashby `publishedAt` 2026-12-04T21:21:42Z).
- Salary: $236,000–$339,250 base, from the Ashby compensation field on the employer board. The description also points to the Snowflake careers site for US salary and benefits.
- Requisition: Ashby id `33082967-4ade-4094-a267-9bb670c70ec7`. No separate numeric req id on the board payload.
- Score: technical 33, seniority 19, interview prep 19, industry 12, location 9. Alignment is RAG, multi-step agents, evaluation frameworks, guardrails, Python, and a major cloud. Gap is Snowflake Cortex / Snowpark product specifics.
- Resume: FDE v5. Customer pods, architecture ownership, and phased rollout match the forward-deployed shape better than the platform resume.
- Alignment: Intapp agentic CRM with LangChain and LangGraph, secure tool execution, MLflow / Langfuse / LangSmith / Grafana, shadow and canary rollout from about 100 customers toward a much larger base.
- Gaps: no stated year of Snowflake product work; resume title is Senior Machine Learning Engineer, not Staff; office days in Menlo Park were not specified.
- Interview emphasis: estimate. Expect a customer-architecture discussion, an evaluation design, and a Python or systems exercise. The posting does not publish the loop.
- LinkedIn: not found from email or a public page opened for this req.
- Official application: https://jobs.ashbyhq.com/snowflake/33082967-4ade-4094-a267-9bb670c70ec7
- Status: Not started.
- Next action: Read the posting once more, then apply with FDE v5 if the 25% customer travel is acceptable. Do not edit the approved resume wording.

Talking points:

- Led the original Intapp CRM AI application layer and implemented agentic workflows with LangChain and LangGraph, including schema grounding and secure API and tool execution.
- Set quality with MLflow experiment tracking, Langfuse tracing, LangSmith workflow debugging, and Grafana dashboards, and used shadow and canary testing while scaling to about 100 customers.

Likely questions:

- How would you define a shared evaluation bar for several customer pods so faithfulness and safety do not drift after the first demo?
- Walk through a production failure of a tool-using agent: what you traced, what you changed, and how you proved the fix.
- How do you push back on a pre-sales commitment that the data or permissions cannot support?

### 2. FloQast — Staff Applied AI Engineer — 90 — ML v5

- Location and work arrangement: San Jose, hybrid. The posting says FloQast is seeking US-based hybrid engineers and is headquartered in Los Angeles and San Jose. Days per week were not stated.
- Posting date: Lever `createdAt` converts to 2026-11-18 (Pacific still the 18th).
- Salary: not disclosed in the Lever posting payload.
- Requisition: Lever id `76d47550-8c56-429c-a4cc-8e2e000fc22b`.
- Score: technical 34, seniority 18, interview prep 16, industry 15, location 7. Document RAG, chunking, embeddings, reranking, evaluation, context engineering, Python, and AWS are direct resume matches. Accounting close is the industry weight.
- Resume: ML v5. The work is a data-platform applied-AI seat, not a customer forward-deployed seat.
- Alignment: legal-document GenAI narratives, CRM NER, permission-aware retrieval, and reusable evaluation and guardrail patterns.
- Gaps: no accounting-close product experience; no stated ownership of a lakehouse; fine-tuning is not a resume claim.
- Interview emphasis: estimate. Expect document-retrieval design, evaluation gates, and a Python system-design conversation.
- LinkedIn: not found for this req.
- Official application: https://jobs.lever.co/floqast/76d47550-8c56-429c-a4cc-8e2e000fc22b
- Status: Not started.
- Next action: Apply with ML v5 if a San Jose hybrid schedule works. Ask the recruiter for the base range before investing in a long loop; pay was not on the posting.

Talking points:

- Built reviewable, traceable GenAI narrative workflows for legal documentation and an NER system that extracted structured CRM contacts from email signatures.
- Developed reusable patterns for context construction, schema grounding, tool execution, validation, evaluation, guardrails, and production reliability under enterprise permissions.

Likely questions:

- How do you chunk and ground a long financial or legal document so the answer stays faithful to the source?
- What evaluation would you refuse to ship without, and how did you use it at Intapp?
- When would you keep a hosted model instead of adapting one, given cost, latency, and accuracy?

### 3. Robinhood — Staff Machine Learning Engineer, AI Platform & Agentic Apps — 89 — ML v5

- Location and work arrangement: Menlo Park, in person at least 3 days per week. Zone 1 on the posting explicitly includes Menlo Park.
- Posting date: first published 2026-09-19; Greenhouse `updated_at` 2026-10-30. Older than 30 days, and the official page still accepts applications.
- Salary: Zone 1 base $255,000–$300,000. Other zones on the same posting are $225,000–$264,000 and $199,000–$234,000.
- Requisition: JR109259. Greenhouse job 8107212.
- Score: technical 33, seniority 17, interview prep 18, industry 13, location 8. Trajectory-level agent evaluation, tool-call scoring, and Python production LLM systems match. The 10+ year ML-engineer bar is a seniority conversation, not a missing skill list.
- Resume: ML v5.
- Alignment: LangSmith-style agent debugging, MLflow evaluation, guardrails, and production rollout.
- Gaps: the posting wants simulation environments and statistical treatment of small evaluation sets; those methods are not named on the resume. No brokerage domain.
- Interview emphasis: estimate, with the posting itself specifying evaluation methodology (golden sets, LLM-as-judge failure modes, offline-to-online correlation). The loop structure is not published.
- LinkedIn: not found for this req.
- Official application: https://boards.greenhouse.io/robinhood/jobs/8107212
- Status: Not started.
- Next action: Apply with ML v5 only if 3 days in Menlo Park is acceptable. The first-published date is 2026-09-19, so confirm the req is still the one being hired before a long prep investment.

Talking points:

- Used LangSmith for agent workflow debugging and root-cause analysis, Langfuse for LLM tracing, and MLflow for experiment tracking and evaluation.
- Owned phased expansion with shadow testing and canary testing, from about 100 customers toward the broader CRM base.

Likely questions:

- Why is final-answer accuracy the wrong metric for an agent that takes actions, and what would you score instead?
- How do you keep a golden set from being contaminated by later prompt or model changes?
- Describe a canary that caught a quality regression the offline eval missed, or what you would instrument so it could.

### 4. Upstart — Principal Engineer, LLM — 88 — ML v5

- Location and work arrangement: US remote. Posting tag `#LI-REMOTE`. Digital-first; no corridor office is required. Labeled remote.
- Posting date: first published 2026-11-19 (Greenhouse).
- Salary: $238,400–$330,200 base for the United States range on the posting, plus target bonus and equity as described there. A `$15,000` figure on the page is the 401(k) match cap, not base pay.
- Requisition: R-00507. Greenhouse job 8397201.
- Score: technical 32, seniority 18, interview prep 17, industry 14, location 7. Context engineering, evaluation contracts, guardrails, and agent primitives match. Remote is outside the corridor, so location is not a 10.
- Resume: ML v5. This is an internal principal builder for an agent platform, not a customer FDE seat.
- Alignment: permission-aware context, human approval, auditability, and evaluation from the Intapp CRM work and the enterprise-agent reference architecture.
- Gaps: lending-model domain is new; the posting also wants full-stack prototyping including a frontend. Frontend work is not on the resume.
- Interview emphasis: estimate. Expect an agent-platform design and an evaluation-harness discussion. Loop not published.
- LinkedIn: not found for this req.
- Official application: https://careers.upstart.com/jobs?gh_jid=8397201
- Status: Not started.
- Next action: Apply with ML v5 if US-remote principal work is wanted alongside corridor hybrid roles.

Talking points:

- Designed a reference architecture for enterprise agents with permission-aware retrieval, tool execution, human approval, audit trails, and evaluation.
- Accelerated private-equity deal screening from 4–5 days to within three hours, including associate review, with an initial candidate shortlist in about 30 minutes.

Likely questions:

- How do you decide among prompting, retrieval, a deterministic check, and a model change for a high-stakes lending step?
- What does a durable evaluation contract look like when another team will own the production service?
- How did you keep enterprise permissions from leaking into a grounded answer?

### 5. Rubrik — Staff AI Engineer, Enterprise Agentic Systems — 86 — ML v5

- Location and work arrangement: Palo Alto. Weekly office cadence was not in the retrieved requirements.
- Posting date: first published 2026-11-30; updated 2026-12-01.
- Salary: $218,300–$327,500 base on the Greenhouse pay block for this req.
- Requisition: 11854. Greenhouse job 8429777.
- Score: technical 34, seniority 18, interview prep 16, industry 11, location 7. LangGraph, LangSmith, RAG, tool calling, FastAPI, and evaluation are named in the posting. The seat serves internal business teams, so it is less of a customer-FDE rehearsal.
- Resume: ML v5.
- Alignment: production agent workflows, evaluation, and operational debugging already described on the resume.
- Gaps: full-stack UI ownership and multi-team hiring leadership are asked; the resume is backend, ML, and applied AI, not a UI staff role. Supervisor / ReAct pattern names are easy to discuss but not labeled that way on the resume.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://www.rubrik.com/company/careers/departments/job.8429777?gh_jid=8429777
- Status: Not started.
- Next action: Apply with ML v5. Confirm Palo Alto office expectations with the recruiter; they were not stated in the requirements text retrieved today.

Talking points:

- Implemented agentic CRM workflows that combined natural-language intent, context retrieval, and secure tool execution to return grounded responses and structured results.
- Used LangSmith for workflow debugging and root-cause analysis, which is the same class of tool the posting names.

Likely questions:

- How would you evaluate an internal agent on correctness, latency, cost, safety, and task completion, not just a demo transcript?
- Which agent-framework patterns have you actually shipped, and which would you refuse to standardize on?
- How do you turn one team’s agent into a pattern other teams can adopt without copying the prompt?

### 6. Okta — Principal Software Engineer, Applied AI — 85 — ML v5

- Location and work arrangement: San Francisco. The posting describes immersive in-person onboarding. A weekly office cadence was not stated in the retrieved text.
- Posting date: first published 2026-10-15; Greenhouse `updated_at` 2026-12-08, 6:10am Pacific (2026-12-08T09:10:23-05:00).
- Salary: $238,000–$326,000 base for the San Francisco Bay Area, as labeled on the posting.
- Requisition: P26074_3582332. Greenhouse job 8282012.
- Score: technical 32, seniority 17, interview prep 16, industry 12, location 8. Python, tool-using LLM applications, retrieval, evaluation harnesses, and LangGraph are named. Fine-tuning is optional. This is a product-engineering seat for identity “digital workers,” not the older forward-deployed req.
- Resume: ML v5.
- Alignment: secure tool execution, approval-style human control, evaluation, and AWS.
- Gaps: Okta / identity product stack (AgentCore, Step Functions, pgvector) is new. A different Okta forward-deployed req was researched in July 2026 (see section 4); this is not that req, and no submission of either Okta role is in the trackers.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://www.okta.com/company/careers/opportunity/8282012?gh_jid=8282012
- Status: Not started.
- Next action: Apply with ML v5 to P26074_3582332 only. Do not resubmit or assume credit for the July forward-deployed write-up.

### 7. Snorkel AI — Senior/Staff Applied AI Engineer - Enterprise AI Solutions — 84 — FDE v5

- Location and work arrangement: San Francisco hybrid, New York hybrid, or United States remote. Remote is an explicit option and should be labeled remote if that option is chosen. Bay Area tier is the pay note below.
- Posting date: first published 2026-10-05; updated 2026-11-25.
- Salary: Bay Area tier 1 $200,000–$360,000 OTE, plus equity, as written on the posting.
- Requisition: 703. Greenhouse job 6204368004.
- Score: technical 31, seniority 16, interview prep 16, industry 11, location 10. RAG, agentic workflows, fine-tuning, prompt recipes, and evaluation-first delivery match. The 8+ years of customer-facing AI/ML is only partly covered: the resume shows direct private-equity customer work and rollout leadership, not eight years in a customer-facing title.
- Resume: FDE v5.
- Alignment: customer discovery through production, grounded enterprise workflows, and evaluation.
- Gaps: Snorkel describes itself as a frontier AI data lab serving labs and enterprises. This report treats the enterprise-solutions seat as in scope and does not treat Snorkel as one of the deferred labs. Fine-tuning pipelines are asked and are not a resume claim. OTE means pay may include a variable component; the posting says OTE, not base alone.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://job-boards.greenhouse.io/snorkelai/jobs/6204368004
- Status: Not started.
- Next action: Apply with FDE v5 if the customer-facing bar and OTE structure are acceptable. Prefer the San Francisco hybrid option over remote unless remote is the constraint.

### 8. BILL — Staff Applied AI Engineer — 84 — ML v5

- Location and work arrangement: United States, remote-first, with offices in San Jose and Draper. Labeled remote-first. A San Jose desk is available; the posting does not require it in the text retrieved.
- Posting date: first published 2026-11-20; updated 2026-12-03.
- Salary: three bands are disclosed, $208,500–$250,000, $187,700–$225,000, and $177,200–$212,500. The retrieved text does not label which band is San Jose.
- Requisition: 5000. Greenhouse job 6265813004.
- Score: technical 30, seniority 16, interview prep 15, industry 15, location 8. RAG, agent orchestration, evaluation, monitoring, and agent permissioning match financial-workflow automation.
- Resume: ML v5.
- Alignment: enterprise workflow automation, secure tool use, and evaluation.
- Gaps: a years-of-experience minimum was not in the requirement lines retrieved today, so seniority fit is inferred from the Staff title. BILL’s candidate-integrity policy, linked from the posting, prohibits unapproved generative AI during live interviews. That is a process rule, not a published loop.
- Interview emphasis: estimate, with that documented interview constraint.
- LinkedIn: not found for this req.
- Official application: https://www.bill.com/job?6265813004&gh_jid=6265813004
- Status: Not started.
- Next action: Apply with ML v5. Ask which pay band applies to a California remote or San Jose employee before treating the top band as the offer range.

### 9. Gusto — Staff Software Engineer, ML Platform — 83 — ML v5

- Location and work arrangement: San Francisco hybrid, also Denver and New York hybrid. San Francisco office expectations cover the San Francisco and San Jose metros. In-office about 2–3 days per week on designated days.
- Posting date: first published 2026-11-19; updated 2026-12-01.
- Salary: posting prose targets $245k–$310k cash for San Francisco and New York City, and $210k–$260k for Denver. Greenhouse metadata also lists a variable-pay target of 7.5 and a separate entry/mid/max schedule ($226,440 / $266,400 / $306,360). Use the posting sentence for the SF target, not a blended number.
- Requisition: J-018092. Greenhouse job 8257983.
- Score: technical 28, seniority 17, interview prep 15, industry 13, location 10. ML lifecycle, deployment, observability, Python, and AWS match. The posting is platform infrastructure more than customer agents.
- Resume: ML v5.
- Alignment: Kubernetes and Spark pipelines, AWS cost and latency work at AutoGrid, and production ML rollout at Intapp.
- Gaps: feature-store and MLOps-platform product experience is implied by the posting more than named on the resume. Ruby is listed with Python and Java; the resume’s primary language is Python, with Java elsewhere.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://job-boards.greenhouse.io/gusto/jobs/8257983
- Status: Not started.
- Next action: Apply with ML v5 for the San Francisco hybrid location.

### 10. Block — Senior Machine Learning Engineer, Platform — 82 — ML v5

- Location and work arrangement: Bay Area, and the Greenhouse metadata says the position is open to remote. Block describes itself as remote-first. Labeled Bay Area, remote-open.
- Posting date: first published 2026-11-13; updated 2026-12-05.
- Salary: Zone A $228,700–$343,100 and Zone B $217,300–$325,900 are on the posting. The zone for a given city is delegated to Block’s salary-zone document. That PDF was not opened, so this report does not assign the Bay Area to a zone.
- Requisition: R0007292. Greenhouse job 5481625008.
- Score: technical 28, seniority 15, interview prep 17, industry 13, location 9. Shared ML infrastructure, evaluation, MLOps, and both classical ML and LLMs match. The title is Senior, not Staff or Principal. Feature stores and a rules engine are a gap.
- Resume: ML v5.
- Alignment: production ML platforms, AWS, Kubernetes, evaluation, and monitoring.
- Gaps: feature-store ownership, Kotlin/Java/Go as peer languages to Python, and fraud or underwriting models are not resume claims. The posting says US roles are often open about 55 days; this one is still inside that window.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://block.xyz/careers/jobs/5481625008?gh_jid=5481625008
- Status: Not started.
- Next action: Apply with ML v5. Confirm the salary zone for the intended location before comparing it with Staff offers.

## 2. Backup

These are real, still-open roles. Several score close to the top 10. They are here because of pay band, a pre-sales shape, a stale publish date, a listed product gap, or because they were already on the 2026-12-07 shortlist. Sycamore’s rubric score would otherwise sit with the top 10; it stays in backup so the first wave is mostly companies beyond that shortlist.

### Databricks — Applied AI Architect — 83 — FDE v5

- Location: United States. The posting says this position can be remote. Labeled US remote.
- Posting date: first published 2026-11-06; updated 2026-12-04.
- Salary: $180,000–$247,500 on the local pay range.
- Requisition: FEQ427R382. Greenhouse job 8933544002.
- Score: technical 32, seniority 13, interview prep 18, industry 12, location 8. RAG, tool calling, multi-agent orchestration, guardrails, evaluation, and observability are explicit, and LangChain is named. Seniority is held down because the pay band and the 6+ years of solutions architecture or technical pre-sales point at field architecture, not a staff IC builder band.
- Resume: FDE v5.
- Alignment: customer-facing architecture, grounded agents, and evaluation.
- Gaps: pre-sales motion and live coding are required in the posting; coding interviews are likely. Pay is below the other staff bands in this report.
- Interview emphasis: partly documented. The posting requires live coding, debugging, and solution-building. The rest of the loop is not published.
- LinkedIn: not found for this req.
- Official application: https://databricks.com/company/careers/open-positions/job?gh_jid=8933544002
- Status: Not started.
- Next action: Apply with FDE v5 if a remote field-architect loop is useful practice and the pay band is acceptable.

### Databricks — AI Engineer – Forward Deployed Engineering (AI FDE) — 83 — FDE v5

- Location: United States. The posting says open to remote locations. Labeled US remote.
- Posting date: first published 2026-05-13; updated 2026-12-07. The update is recent; the original publish date is not.
- Salary: $182,000–$250,208 on the local pay range.
- Requisition: CSQ327R177. Greenhouse job 8546367002. The posting says all levels and is aimed at experienced engineers shipping production GenAI.
- Score: technical 31, seniority 15, interview prep 17, industry 12, location 8. RAG, multi-agent systems, evaluation, LangChain, and deployment match. Held in backup because of the pay band and the May publish date.
- Resume: FDE v5.
- Gaps: professional-services delivery and possible fine-tuning or Text2SQL depth. DSPy is named and is not on the resume.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://databricks.com/company/careers/open-positions/job?gh_jid=8546367002
- Status: Not started.
- Next action: Prefer the Applied AI Architect req if only one Databricks application is sent. Use this FDE req if the goal is hands-on customer delivery rather than pre-sales architecture.

### Snowflake — Senior Forward Deployed Engineer - AI/ML — 83 — FDE v5

- Location: Menlo Park or New York. At least 25% of time on site with customers.
- Posting date: 2026-12-07, 8:16pm Pacific (Ashby `publishedAt` 2026-12-08T04:16:10Z).
- Salary: $200,000–$287,500 base on the Ashby compensation field.
- Requisition: Ashby id `2cdae7d2-7886-4739-b9fe-3b3565ba65d1`.
- Score: technical 32, seniority 14, interview prep 17, industry 12, location 8. RAG, agents, LangGraph, MLflow, LangSmith, and Kubernetes are an unusually direct match. A listed qualification is 1+ year of practical Snowflake experience, which is not on the resume. The Staff req above is the better level match.
- Resume: FDE v5.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://jobs.ashbyhq.com/snowflake/2cdae7d2-7886-4739-b9fe-3b3565ba65d1
- Status: Not started.
- Next action: Do not apply to both Snowflake FDE reqs in the same week unless a recruiter asks. Start with the Staff req.

### Zscaler — Senior Staff AI Engineer — 81 — ML v5

- Location: Santa Clara, hybrid (`#LI-Hybrid`). Reports to AI engineering in Santa Clara information technology.
- Posting date: first published 2026-11-11; updated 2026-11-30.
- Salary: $180,000–$225,000 base.
- Requisition: 261009_B38431. Greenhouse job 5278553007.
- Score: technical 32, seniority 14, interview prep 15, industry 11, location 9. RAG, agents, function calling, MCP, evaluation, observability, Python, AWS, Docker, and Kubernetes match. Seniority is held down because the base ceiling is $225,000.
- Resume: ML v5. Internal enterprise AI platform, not a customer FDE seat.
- Gaps: 3+ years leading distributed teams and contractors may be only partly covered by the engineering-manager history. The pay ceiling may not be worth a senior-staff loop.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://job-boards.greenhouse.io/zscaler/jobs/5278553007
- Status: Not started.
- Next action: Apply only if the $225,000 ceiling is acceptable. Otherwise skip in favor of Rubrik, Okta, or Gusto.

### Stripe — Staff Engineer, ML Platform — 84 — ML v5

- Location: San Francisco, Seattle, or New York City, on the Greenhouse location field. A third-party snippet also mentioned South San Francisco and US remote; that was not on the Greenhouse location field retrieved today, so this report does not claim remote or South San Francisco.
- Posting date: first published 2026-06-02; updated 2026-12-04.
- Salary: not disclosed. The only dollar amounts in the retrieved HTML were not a pay range.
- Requisition: Greenhouse job 7939868. The requisition field says “See Opening ID” and does not give a public id beyond that job id.
- Score: technical 26, seniority 18, interview prep 18, industry 14, location 8. Strong payments platform and a 10+ year distributed-systems bar. The retrieved requirements emphasize service architecture more than agents, RAG, or evaluation, so technical alignment is lower than the title suggests.
- Resume: ML v5.
- Gaps: ML-platform internals at Stripe scale (training and serving systems) are not spelled out on the resume. June publish date.
- Interview emphasis: estimate. Stripe loops are often coding-heavy; that is an estimate, not a published loop for this req.
- LinkedIn: not found for this req.
- Official application: https://stripe.com/jobs/search?gh_jid=7939868
- Status: Not started.
- Next action: Read the full posting for ML-specific requirements before applying. The API excerpt was platform-heavy and did not show a salary.

### Hebbia — Forward Deployed Engineer — 82 — FDE v5

- Location: New York or San Francisco, on site. The posting says 5 days a week in NYC or SF.
- Posting date: 2026-03-30 (Ashby). Still listed as open on 2026-12-08. Outside the 30-day preference.
- Salary: $180,000–$300,000. The posting says the range may cover several levels.
- Requisition: Ashby id `b35852eb-97ac-491a-b375-91fd13d0b7b3`.
- Score: technical 28, seniority 15, interview prep 17, industry 15, location 7. Asset-manager and banking workflows are a strong industry match. LLM and RAG experience is a plus, not required, and the publish date is 2026-03-30.
- Resume: FDE v5.
- Gaps: 5+ years is below the resume’s seniority; on-site five days is strict; the req may be stale even though Ashby still lists it.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://jobs.ashbyhq.com/hebbia-ai/b35852eb-97ac-491a-b375-91fd13d0b7b3
- Status: Not started.
- Next action: Apply with FDE v5 only if five days on site in San Francisco is acceptable and a fresh recruiter confirmation says the March req is still hiring.

### Glean — Founding Forward Deployed Engineer — 83 — FDE v5

- Location: Mountain View, hybrid 3–4 days in a Bay Area office, plus 25–50% travel. A separate remote-US req exists (Greenhouse 4651991005) and is not the one scored here.
- Posting date: first published 2026-01-21; updated 2026-10-20. Still open. Outside the 30-day preference.
- Salary: $160,000–$270,000 annually, on the posting.
- Requisition: 848. Greenhouse job 4651990005.
- Score: technical 31, seniority 14, interview prep 17, industry 13, location 8. Enterprise agents, evaluation, and deployment match. The stated bar is 4+ years, and the original publish date is January 2026.
- Resume: FDE v5.
- Gaps: travel load and a founding-team scope with a mid-level years line. Comp ceiling is $270,000.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://job-boards.greenhouse.io/gleanwork/jobs/4651990005
- Status: Not started.
- Next action: Apply with FDE v5 if the travel is acceptable. Ask whether req 848 is still an active hire given the January publish date.

### Anyscale — Forward Deployed Engineer - AI/ML Platforms — 75 — ML v5

- Location: San Francisco.
- Posting date: 2026-11-04 (Ashby). About 34 days before this report; the board still lists it.
- Salary: $250,000–$275,000 base plus equity, on the Ashby compensation field.
- Requisition: Ashby id `503a08c2-80b1-4968-8dcf-06380453bcdb`.
- Score: technical 26, seniority 15, interview prep 16, industry 9, location 9. Kubernetes, AWS, and production ML platforms match AutoGrid and Genapsys more than the Intapp agent stack. Ray is a plus, not a resume claim.
- Resume: ML v5.
- Gaps: the posting asks 5+ years in cloud infrastructure, platform, DevOps, or SRE, and customer platform deployments. Applied LLM work is secondary.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://jobs.ashbyhq.com/anyscale/503a08c2-80b1-4968-8dcf-06380453bcdb
- Status: Not started.
- Next action: Apply with ML v5 if a Kubernetes and distributed-systems loop is the practice goal.

### Checkr — Senior Machine Learning Engineer — 76 — ML v5

- Location: San Francisco. The posting says hub employees are expected in the office. Exact days were not in the retrieved lines.
- Posting date: first published 2026-12-07.
- Salary: $207,000–$244,000. A separate `$25` figure is the fertility-benefit line, not base pay.
- Requisition: R4172. Greenhouse job 8457902. The posting describes the level as P3.
- Score: technical 29, seniority 14, interview prep 15, industry 10, location 8. Document processing, LLM APIs, structured outputs, function calling, and evaluation match. P3 and the pay band are senior, not staff.
- Resume: ML v5.
- Gaps: background-check operations and the pay band versus staff offers.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://job-boards.greenhouse.io/checkr/jobs/8457902
- Status: Not started.
- Next action: Use as a fresh document-AI application if a senior loop is wanted this week. Do not treat it as a principal-level target.

### Casca — Forward Deployed Engineer — 84 — FDE v5

Dec 7 shortlist, not applied. Still open.

- Location: San Francisco, on site.
- Posting date: 2026-10-20 (Ashby).
- Salary: $160,000–$265,000 base plus equity.
- Requisition: Ashby id `577560f5-e509-4ffe-9ff0-cbf71b64e954`, the same id as the 2026-12-07 shortlist.
- Score: technical 30, seniority 15, interview prep 16, industry 15, location 8. Banking workflow discovery and hands-on shipping (the posting’s own split is about 70% building and 30% with customers) match the FDE resume. Held out of the top 10 because it was already shortlisted.
- Resume: FDE v5.
- Gaps: on-site San Francisco and a wide pay band whose floor is $160,000.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://jobs.ashbyhq.com/casca/577560f5-e509-4ffe-9ff0-cbf71b64e954
- Status: Not started.
- Next action: Apply with FDE v5 after the new-company top 10, or sooner if the on-site banking seat is preferred to a remote principal seat.

### Sycamore — Forward Deployed Engineer — 87 — FDE v5

Dec 7 shortlist, not applied. Still open. Rubric score would place it with apply-next. It stays in backup so most of this wave is companies beyond that shortlist.

- Location: Bay Area or New York, hybrid.
- Posting date: 2026-10-14 (Ashby).
- Salary: not disclosed on the Ashby compensation field.
- Requisition: Ashby id `c9c640e7-3f20-46a0-9eae-6e235658857a`. The public page https://sycamore.so/careers/forward-deployed-engineer/ was the 2026-12-07 link; today’s verified board URL is the Ashby link.
- Score: technical 32, seniority 16, interview prep 18, industry 13, location 8. Enterprise agents, permissions, approvals, and end-to-end deployment match.
- Resume: FDE v5.
- Interview emphasis: confirmed on the current Ashby posting. Application review, a 30-minute video screen with an engineer, two 60-minute interviews (coding and system design), a work trial scoped to 6–8 hours in one agreed day, then a 60-minute presentation.
- LinkedIn: not found for this req.
- Official application: https://jobs.ashbyhq.com/sycamore/c9c640e7-3f20-46a0-9eae-6e235658857a
- Status: Not started.
- Next action: Apply with FDE v5 when ready for a coding-plus-system-design loop and a one-day work trial. This is the only loop in this report that the current posting documents end to end.

### DiDi — Staff/Principal AI Transformation Engineer — 72 — ML v5

Dec 7 shortlist, not applied. Still open on Greenhouse.

- Location: San Jose.
- Posting date: first published 2026-11-02.
- Salary: $255,000–$351,000 annually, in the Greenhouse content.
- Requisition: Greenhouse job 8348495. No separate requisition id in the payload.
- Score: technical 24, seniority 17, interview prep 14, industry 8, location 9. Today’s fetch confirmed title, location, date, and pay. The returned description was dominated by DiDi Autonomous Driving’s company text, so requirement-level alignment was not re-scored from a full JD. The score is deliberately conservative.
- Resume: ML v5, as the staff/principal engineering variant. The 2026-12-07 note mapped this role to a different architect resume that is not one of the two approved v5 files.
- Gaps: autonomous-driving company context; full requirements were not re-read in enough detail today to claim a line-by-line match.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://job-boards.greenhouse.io/didi/jobs/8348495
- Status: Not started.
- Next action: Re-read the full San Jose JD before applying. Do not apply on the title and pay alone.

### MongoDB — Senior Forward Deployment Engineer — 76 — FDE v5

- Location: the posting says remote anywhere in the US, or a North America office including San Francisco and Palo Alto. Greenhouse metadata working model includes `2-Flexible`. Labeled US remote, with corridor offices.
- Posting date: first published 2026-10-22; updated 2026-12-03.
- Salary: a budgeted-salary object is present in Greenhouse metadata, but a clean public range was not extracted. Not stated here.
- Requisition: Greenhouse job 8304146. Metadata position id 10006753.
- Score: technical 27, seniority 15, interview prep 15, industry 11, location 8. The body title language is a senior forward-deployed AI engineer working on generative AI plus legacy database migration. Migration work is a gap relative to the agent resume.
- Resume: FDE v5.
- Gaps: MongoDB migration and modernization as a primary duty. Senior rather than staff.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://www.mongodb.com/careers/job/?gh_jid=8304146
- Status: Not started.
- Next action: Apply with FDE v5 if a remote or Palo Alto forward-deployed seat that mixes application AI with data migration is acceptable.

## 3. Stretch

Real openings with a material gap: training and inference depth, storage infrastructure, pay, or a post-sales rather than builder seat.

### DoorDash — Principal Engineer AI/ML Platform — 76 — ML v5

- Location: San Francisco, Sunnyvale, or Seattle. Job location metadata names the San Francisco office.
- Posting date: first published 2026-11-25; updated 2026-12-01.
- Salary: $282,100–$414,800 national base range on the posting, plus equity.
- Requisition: 2026.10993. Greenhouse job 8417670.
- Score: technical 24, seniority 16, interview prep 18, industry 8, location 10. The principal platform scope is excellent practice. The posting asks 12+ years of distributed systems and ML infrastructure, large-scale training, high-throughput inference, fine-tuning, and cost-efficient serving. Those training and inference claims are not on the approved resumes.
- Resume: ML v5.
- Interview emphasis: estimate. The posting says Metaview may assist recruiting; that is not the interview loop.
- LinkedIn: not found for this req.
- Official application: https://job-boards.greenhouse.io/doordashusa/jobs/8417670
- Status: Not started.
- Next action: Apply only as a deliberate stretch. Lead with platform and evaluation work, and do not imply large-scale training or fine-tuning experience.

### Pure Storage — Principal Sofware Engineer, Applied AI — 69 — ML v5

- Exact Greenhouse title spelling is “Sofware”.
- Location: Santa Clara, on site (`#LI-ONSITE`). The posting body also says “Everpure (NYSE: P)”, which does not match Pure Storage’s ticker. The job was retrieved from the `purestorage` Greenhouse board.
- Posting date: first published 2026-11-13.
- Salary: $203,000–$275,000.
- Requisition: 19305. Greenhouse job 8357686.
- Score: technical 24, seniority 16, interview prep 13, industry 8, location 8. Kubernetes and customer deployment match. Storage, container isolation, and workload identity are the core of the posting and are not resume claims.
- Resume: ML v5.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://job-boards.greenhouse.io/purestorage/jobs/8357686
- Status: Not started.
- Next action: Skip unless a Santa Clara on-site infrastructure seat is specifically wanted. The company-name text inside the posting should be clarified with the recruiter.

### Iterable — Senior Machine Learning Engineer, Agentic Evals and Self-Improvement (Nova) — 77 — ML v5

- Location: US remote, and also San Francisco and other US cities. Labeled remote, with a San Francisco option.
- Posting date: 2026-11-06 (Ashby).
- Salary: $150,000–$250,000 US base. The posting says location and individual factors set the point inside that range.
- Requisition: Ashby id `ce6e144e-ce82-43ec-b2e8-a2c5f9b57766`.
- Score: technical 30, seniority 13, interview prep 17, industry 9, location 8. Agent evaluation is the overlap. The ceiling and the Senior title, plus marketing-engagement domain, keep it a stretch.
- Resume: ML v5.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://jobs.ashbyhq.com/iterable/ce6e144e-ce82-43ec-b2e8-a2c5f9b57766
- Status: Not started.
- Next action: Apply with ML v5 only if the $250,000 ceiling is acceptable and an evaluation-heavy loop is the goal.

### Salient — AI Deployment Lead — 71 — FDE v5

- Location: San Francisco headquarters, on site. The posting says San Francisco roles are in the office four days a week. Core hours 8am–6pm Pacific.
- Posting date: 2026-07-10 (Ashby). Still listed. Outside the 30-day preference. LinkedIn alerts on 2026-12-07 and 2026-12-08 still named this role.
- Salary: $150,000–$235,000 plus equity.
- Requisition: Ashby id `f13c8d8f-29db-4ee1-a175-bd6c5ea87684`.
- Score: technical 22, seniority 12, interview prep 14, industry 15, location 8. Regulated lending and servicing agents, prompts, and evals are relevant. The posting is explicit that this is post-sales ownership, not the engineer who builds the integrations. The years line is 4+ years in a customer-facing role.
- Resume: FDE v5 is the closer of the two, and it is still a level mismatch.
- Interview emphasis: estimate.
- LinkedIn: https://www.linkedin.com/jobs/view/4463958762 from the LinkedIn job-alert email read on 2026-12-07 (message subject “Salient AI Deployment Lead and 28 other jobs you may be interested in”). Tracking parameters were removed. The live application path is the Ashby URL, not LinkedIn.
- Official application: https://jobs.ashbyhq.com/salient/f13c8d8f-29db-4ee1-a175-bd6c5ea87684
- Status: Not started.
- Next action: Skip unless a fintech deployment-lead seat, rather than an engineering seat, is an intentional choice. The July publish date and the $235,000 ceiling both argue against it as a primary target.

### Chime — Staff AI/ML Engineer — 69 — ML v5

- Location: San Francisco.
- Posting date: first published 2026-10-15; updated 2026-11-30.
- Salary: not extracted as a clean range. Metadata records the pay type as salary and does not show the band in the fields used today.
- Requisition: R-102923. Greenhouse job 8840205002.
- Score: technical 20, seniority 16, interview prep 12, industry 13, location 8. The team builds cash-flow underwriting and credit decisioning, not the agent and RAG stack on the resume. Fintech is the reason to keep it.
- Resume: ML v5.
- Gaps: credit-risk modeling, fairness constraints, and deep-learning underwriting are not resume claims. AutoGrid gradient-boosted models are the nearest classical-ML evidence and are not consumer credit.
- Interview emphasis: estimate.
- LinkedIn: not found for this req.
- Official application: https://boards.greenhouse.io/chime/jobs/8840205002?gh_jid=8840205002
- Status: Not started.
- Next action: Skip unless a deliberate classical-ML fintech loop is wanted. Do not position Intapp agent work as credit-model experience.

## 4. Duplicate or previously applied

Not new applications. Do not resubmit.

| Company | Role | What is true as of 2026-12-08 |
|---|---|---|
| Crucibl AI | Forward Deployed Engineer | Wave 1 submitted and confirmed 2026-12-07. Ashby id `eb7299ea-602e-4b85-806c-f27b19c890d6` still listed, published 2026-11-24. |
| Kastle | Forward Deployed Engineer | Wave 1 submitted and confirmed 2026-12-07. A different req, Staff AI Engineer, is also open at $250,000–$350,000 plus equity (Ashby `e80efb99-7c18-4af1-a591-c082528bf6b9`, published 2025-11-22). Not submitted. Do not send it without a separate decision; the FDE application is only a day old. |
| Brighterway | Forward Deployed Engineer | Wave 1 submitted and confirmed 2026-12-07. Same Ashby id still listed, published 2026-10-22. |
| Invisible Technologies | Staff Software Engineer (Forward Deployed) | Wave 1 submitted and confirmed 2026-12-07. Other forward-deployed reqs were still listed (Software Engineer, Senior Software Engineer, Principal Backend Engineer). Not alternate submissions. |
| Guidewire | Senior Machine Learning Platform Engineer, JR_14836 | Wave 1 recorded as submitted by the candidate on 2026-12-07. Not re-opened today. |
| Distyl | AI Strategist, applied June 2026 per the job-search report | A different req, AI Infrastructure Engineer, is open in San Francisco or New York, hybrid, Ashby published 2026-12-04: https://jobs.ashbyhq.com/Distyl/276721f0-332e-4017-8298-9cd07b1de4d1. Enterprise AI Architect and other AI Engineer reqs are also still listed from June and September 2026. Not submitted by this research. Treat any new Distyl application as a second approach to a company already applied to. |
| Brain Co. | AI Deployment Lead, applied June 2026 | The general Bay Area or remote req is still listed, Ashby published 2026-06-29. A Financial Services variant in the Bay Area was published 2026-10-27. Not a new company. |
| Okta | Senior Forward Deployed Engineer, Okta for AI Agents | Researched from a spec dated 2026-07-15 in `Hossein/jobs/2026-Okta-Senior-Forward-Deployed-Engineer-AI-Agents.md`, requisition P25257_3456702. No submission is recorded in the Wave 1 tracker or the June application list. Today’s recommended Okta role is a different requisition, P26074_3582332. |
| Palo Alto Networks | Principal/Sr. Principal AI Engineer - IT Business Applications | Dec 7 shortlist URL redirected to `https://jobs.paloaltonetworks.com/en` on 2026-12-08. Requisition 99668485792 was not in the returned HTML. Not verified open. Dropped from the active list. |
| Rivian | Staff AI Engineer, Enterprise Applied AI, job 26640 | The careers page still loads and JSON-LD includes `directApply: true`, Palo Alto, full-time, and California base $206,500–$258,100. JSON-LD `datePosted` is 2025-10-07 and `validThrough` is 2026-10-01, which is before today. Not treated as a verified open req. A third-party page showed a different salary and a December 2026 date; those were not on the employer JSON-LD. |
| Zip | AI Forward Deployed Engineer - Applied AI, and the Procurement variant | Both were open on Ashby, San Francisco hybrid, published 2026-11-24. The Applied AI posting requires 4+ years of in-house procurement, lists Python or SQL as a bonus, and states OTE $130,000–$170,000. Not an engineering seat. Dropped. The June 2026 report listed a different Zip role, Internal AI Operations Lead, as not applied. |

## Counts

| Section | Count |
|---|---:|
| Apply next | 10 |
| Backup | 13 |
| Stretch | 5 |
| Verified opportunities in those three sections | 28 |
| Section 4 rows (already applied, researched earlier, or not verified open) | 11 |

Four of the 28 are the still-open Dec 7 shortlist companies Casca, Sycamore, and DiDi, plus MongoDB in place of Rivian. Palo Alto Networks and Rivian were reviewed and are not in the 28.

## Searches run

- Gmail, from `jobalerts-noreply@linkedin.com`, messages actually read or opened for subject: 2026-12-07 4:17pm Pacific (“Hiring now: AI Deployment Lead at Salient”), 2026-12-07 10:17am Pacific (Salient and 28 others), 2026-12-07 12:17pm Pacific (MrBeast, subject only), 2026-12-06 2:17pm and 12:17pm Pacific (Lam Research and Docusign digests), 2026-12-05 10:17am and 12:17pm Pacific (Distyl). Each digest exposed six job cards, not the full “other jobs” count in the subject.
- Public web queries for forward-deployed, staff and principal ML, ML platform, and applied AI roles at Snowflake, Databricks, Glean, Hebbia, EvenUp, Salient, ServiceNow, Adobe, Intuit, DoorDash, Rippling, Stripe, and Anyscale.
- Greenhouse, Ashby, and Lever job-board APIs for a large set of employer tokens, then a second fetch of the posting JSON for every role scored above. Last check for those official payloads: 2026-12-08.

LinkedIn searches to run manually, if a logged-in session is available. These were not executed from this environment:

- `"Forward Deployed" OR "Forward Deployed Engineer" OR "AI Deployment" (Engineer OR Lead)` with location San Francisco Bay Area, past week, then past month.
- `"Staff" OR "Principal" ("Machine Learning Engineer" OR "Applied AI" OR "ML Platform" OR "AI Engineer")` in San Francisco, Palo Alto, Mountain View, Sunnyvale, Santa Clara, and San Jose, past month.
- `"AI Architect" OR "Applied AI Architect" OR "AI Solutions Architect"` in the same cities, past month.
- `"MLOps" OR "LLM Platform" OR "AI Infrastructure Engineer"` in the same cities, past month.
- The same four strings with Workplace Type Remote and location United States, then filter to postings that accept California.

## Data not obtained, and uncertainty

- Most interview loops are estimates. Only Sycamore’s current posting documents the full loop. Databricks’ architect posting documents a live-coding requirement and not the rest of the loop. BILL documents a ban on unapproved generative AI in live interviews.
- Stripe’s salary, FloQast’s salary, MongoDB’s public salary range, Chime’s salary band, and Sycamore’s salary were not on the payloads used. Block’s zone PDF and BILL’s city-to-band map were not opened, so those ranges are quoted without assigning a city.
- Greenhouse `updated_at` is not always a content change. First-published dates are the better freshness signal and are the ones cited.
- LinkedIn alert mail only included six cards per digest. The rest of each “28 other jobs” list was not readable without opening LinkedIn. Strategy and director titles in those cards (Docusign AI Transformation Director, Lam Research AI Solutions lead in Fremont, EY, PwC, Charles Schwab, Applied Materials, Patreon, Microsoft, NVIDIA) were not turned into applications. Fremont is outside the corridor. NVIDIA was deferred.
- ServiceNow, Adobe, and Intuit appeared in web search as possible FDE or applied-AI roles. They were not re-fetched as official HTML in the verification pass, so they are not in the 28. Intuit’s Staff Forward Deployed Engineer, AI-Powered Work (Mountain View, job id 24599 on a public jobs.intuit.com URL) and ServiceNow’s Santa Clara FDE page should be checked by hand before anyone treats those search snippets as open reqs.
- EvenUp’s Ashby token `evenup` returned 404 today. An earlier public snippet showed a hybrid San Francisco Machine Learning Engineer at $130,000–$205,000. That page was not re-verified, so EvenUp is not listed.
- Rippling’s staff ML page and a Match Group staff applied-AI page appeared in search and were not in the final verification set.
- Sierra’s public LinkedIn card said applications were no longer accepted. No official Sierra req was verified open.
- Writer’s AI deployment engineer (West), San Francisco or Seattle, hybrid, $146,000–$204,000, published 2026-11-03, is real and was not slotted. The posting asks for solutions architecture, technical consulting, or technical account management, and the pay is below the staff bands.
- Braze Staff Machine Learning Engineer, ML Platform (San Francisco, hybrid, req R1808, base $184,000–$314,000) and Braze AI Architect (San Francisco, req R1969, about $114,000–$192,000) were verified and not slotted. The architect pay is not a principal band. The platform role is Kubernetes-heavy and less agent-specific than the top 10.
- Quince Staff Engineer, Machine Learning Infrastructure (Palo Alto, $218,000–$285,000, req P05020, first published 2026-07-23) was verified and not slotted because it centers on training, serving, and feature stores for a retailer.
- Gusto Forward Deployed Solutions Engineer (J-018053) is open and was not slotted. The disclosed cash targets are about $118,724–$160,626, which is not the engineering level of the ML platform req.
- No application was submitted. Status “Not started” means not started by this research, not a claim about applications Hossein may make after this file was written.
