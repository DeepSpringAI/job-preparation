# LinkedIn profile positioning and Cursor job discovery — Wave 2

## LinkedIn profile recommendations
- Brazen Lab title: Independent AI Infrastructure Researcher (collaborative research; June 2026–present). Use the accurate employment type, or leave it blank if available. Do not imply a formal executive position or full-time employment.
- Description: Conducting collaborative research into accessible, cost-efficient AI computing infrastructure, with a focus on leveraging commodity GPUs and off-the-shelf computing systems to reduce the cost and hardware barriers associated with AI workloads. Exploring architectural approaches to making AI computing resources more accessible and economically viable.
- Headline: Forward-Deployed AI Engineer | Principal Applied AI & ML Engineer | Enterprise GenAI & Agentic AI | Secure AI Deployment, Evaluation & Observability
- Headline rationale (2026-12-08): emphasize capability-level positioning rather than individual frameworks. Keep Python, LangChain and LangGraph in Skills and Experience; describe agent workflow debugging and root cause analysis there. Secure AI deployment reflects enterprise permission-aware execution and guardrails without implying a broad cybersecurity specialization. Proposed headline, not confirmation of a LinkedIn profile change.
- Open to Work: Recruiters only (recommended, not guaranteed private). Go to profile > Open to > Finding a new job, or Jobs > Preferences > Open to work. Suggested titles: Forward Deployed Engineer, Principal Machine Learning Engineer, Staff AI Engineer, Principal AI Engineer, AI Architect. Suggested locations: SF Bay Area, San Francisco, Palo Alto, Mountain View, San Jose. Full-time; hybrid/on-site/remote if acceptable; immediately only if available. Set preferences personally.
- Create daily alerts for FDE, principal/staff AI, principal ML, enterprise AI architecture and AI deployment.
- Official guidance: https://www.linkedin.com/help/linkedin/answer/a507508 and https://www.linkedin.com/help/linkedin/answer/a511279.
- LinkedIn prohibits unauthorized automated activity and scraping: https://www.linkedin.com/help/linkedin/answer/a1341543. Use native LinkedIn search and alerts manually, permitted integrations only, or user-provided postings; automate research and analysis on public employer career sites as permitted.

## Cursor prompt

Act as my senior AI job-search research agent. Work in my local checkout of https://github.com/DeepSpringAI/job-preparation. Inspect git status and safely synchronize without overwriting unrelated work.

### Sources
Read:
- `Hossein/resumes/master-resume.md` (the single master resume, used for every application from 2026-12-14; the former Resume A `forward-deployed-ai-resume-v5-approved.md` and Resume B `principal-ml-platform-resume-v5-approved.md` are retired in `Hossein/resumes/retired/`)
- `Hossein/jobs/2026-12-07-wave-1-application-tracker.md`
- `Hossein/jobs/2026-12-07-bay-area-ai-job-search.md`
- Existing job search reports and any newer application trackers in Hossein/.

Use approved resumes as source of truth. Do not edit them.

### Goal and scope
Identify 20–30 genuinely relevant new openings for Wave 2. Focus on hands-on senior/staff/principal/lead AI engineering, forward deployment, enterprise GenAI, customer-facing software delivery, AI platform engineering and ML infrastructure, in the San Francisco–San Jose corridor. Prioritize opportunities at non-frontier enterprises and B2B/vertical AI companies that I would genuinely consider joining. Defer OpenAI, Anthropic, Google DeepMind, Meta and other highest-priority interview targets during calibration.

Search title families:
- Forward Deployed Engineer, Forward Deployed AI Engineer, Staff Software Engineer (Forward Deployed), AI Deployment Engineer, AI Deployment Lead, Applied AI Lead, Customer AI Engineer.
- Principal AI Engineer, Staff AI Engineer, Principal/Staff Applied AI Engineer, Principal/Staff Machine Learning Engineer.
- AI Architect, Enterprise GenAI Architect, AI Technical Architect, AI Solutions Architect with hands-on delivery.
- ML Platform Engineer, LLM Platform Engineer, AI Infrastructure Engineer, MLOps Engineer at senior/staff/principal level.

Geography: San Francisco through San Jose, including South San Francisco, San Mateo, Redwood City, Menlo Park, Palo Alto, Mountain View, Sunnyvale, Cupertino, Santa Clara and San Jose. Prefer Bay Area hybrid/on-site roles; include suitable remote roles separately. Prefer last 7 days, then 30 days, older only if official posting is active. Do not eliminate relevant roles solely for coding requirements.

### LinkedIn discovery and account safety
Use only expressly authorized LinkedIn integrations and permitted methods. Do not use unauthorized browser automation, scripts, scraping, session cookies, credential collection, fake accounts or bypass of limits. If there is no authorized integration, give me concise natural-language searches to run in LinkedIn Jobs and ask me to share selected links or job-alert emails. Analyze those inputs plus permitted public web research and direct employer careers pages. Where available and authorized, review LinkedIn job-alert emails in my inbox. Do not automatically access private messages, saved jobs or application history through unauthorized tools; use data I provide or authorized integrations. Continue employer-site discovery without waiting for LinkedIn access. Do not change my profile or preferences, send messages or apply.

### Verification and duplicate control
Read the latest tracker before researching. As of the recorded Wave 1 update, Crucibl, Kastle, Brighterway and Invisible Staff FDE are confirmed submitted; Guidewire is reported manually submitted. Do not reapply to those roles. Exclude duplicate job IDs and already-applied listings; flag a distinct opening at an already-targeted employer separately. Do not substitute or submit anything. Review Casca, DiDi Labs, Rivian, Palo Alto Networks and Sycamore from the earlier shortlist, but search substantially beyond them.

Verify official posting URL, exact title, location/work model, active status, listed date, salary if published, requisition ID and any application/AI-use rules. Mark absent facts unknown. Distinguish verified active, unverified and closed. Never invent dates, roles, compensation or interview processes.

### Ranking
Score 0–100: technical match 35, seniority/ownership 20, interview-calibration value 20, domain fit 15, location/work model 10. Emphasize Python, LangChain, LangGraph, MLflow, Langfuse, LangSmith, Grafana, RAG, secure tool/API execution, evaluation, shadow/canary deployments, distributed systems, AWS/Kubernetes/Spark/Kafka, private-equity/CRM/legal workflows and genuine customer engagement. Do not infer unverified skills. Resume A for FDE/applied/customer-facing roles; Resume B for principal ML/platform/infrastructure roles; explain each choice. Do not equate smaller company with easier interviews.

### Deliverables
Create a date-stamped Markdown report `Hossein/jobs/YYYY-MM-DD-wave-2-linkedin-job-search.md`; avoid overwriting old reports. Include top 10 Apply Next, next 10–20 Backup/Stretch, and a separate excluded/duplicate section. Columns: rank, company, exact title, city/work model, date posted, compensation, score, recommended resume, strongest fit, gaps, likely interview focus (estimate), official posting URL, LinkedIn URL if legitimately obtained, verification status and next action. For top five provide two resume talking points and three probable screening/technical questions. List missing access, methods, and uncertainties. Create or update a separate Wave 2 tracker with status Research/Not started only for shortlisted positions; do not change Wave 1 submissions. Commit and push intended non-sensitive Markdown changes after reviewing diff; no private correspondence, contact details, raw LinkedIn data or private application artifacts in this public repo. Report any git/access blocker honestly.

Research only. Do not submit applications, modify my resumes/profile, message recruiters or contact references. I will select the next application batch after reviewing the report.
