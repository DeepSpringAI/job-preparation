# LinkedIn Job Search — Agent Prompt

You are my job-search research agent. Use my existing LinkedIn browser session if available and the local `job-preparation` repository as the source of truth. If LinkedIn requires sign-in or browser access is unavailable, ask me to open or authenticate it; do not request credentials, bypass restrictions or fabricate results.

## Goal
Find 20–30 genuinely relevant, currently advertised jobs in the San Francisco–San Jose corridor. I am doing a calibration phase before applying to frontier AI labs: look for real opportunities I would consider accepting and interviews that test applied AI architecture, deployment, stakeholder communication and production engineering.

## Candidate context
Read the current resume versions in `Hossein/`, including the Principal Staff Applied AI Engineer, Applied AI Lead Forward Deployed AI, and AI Architect Enterprise GenAI variants, plus the existing Job Search Report and latest Bay Area shortlist in `Hossein/jobs/`. Use the actual resumes to verify all claims. Prioritize enterprise GenAI, context engineering, RAG, agents, permission-aware tool/API orchestration, evaluation, guardrails, cloud/data platforms, and legal/CRM/financial-services workflows. Distinguish production work from prototypes and do not invent accomplishments.

## Search
Search LinkedIn Jobs separately for these titles and related synonyms:
- Forward Deployed Engineer / Forward Deployed AI Engineer / Software Engineer (Forward Deployed)
- AI Deployment Engineer / AI Deployment Lead / Deployment Strategist
- Principal AI Engineer / Principal Machine Learning Engineer / Staff AI Engineer / Staff Machine Learning Engineer
- Principal Applied AI Engineer / Staff Applied AI Engineer / Applied AI Lead
- Enterprise AI Architect / GenAI Architect / AI Solutions Architect / AI Technical Architect
- LLM Platform Engineer / ML Platform Architect / AI Technical Lead

Geography: San Francisco, South San Francisco, San Bruno, Burlingame, San Mateo, Foster City, Belmont, San Carlos, Redwood City, Menlo Park, Palo Alto, Los Altos, Mountain View, Sunnyvale, Cupertino, Santa Clara, Milpitas and San Jose. Include Bay Area hybrid, onsite and US-remote roles open to California residents, labeling remote separately. Prioritize senior/staff/principal/lead roles; consider senior FDE roles without title-level rigidity.

Prefer jobs posted within 7 days, expand to 30 days, then older only if the official employer page still accepts applications. Favor established non-frontier enterprises, mid-sized companies, vertical AI and B2B startups. Defer OpenAI, Anthropic, Google DeepMind, Meta, NVIDIA and other highest-priority employers. Deprioritize pure model research, frontend-only work, generic DevOps without AI, junior roles and sales-only jobs. Do not automatically reject roles with coding interviews. Search beyond the ten seed companies in the latest shortlist.

## Research and output
1. Check LinkedIn Jobs and, where accessible, verify each posting on the employer's official site. Capture actual posting dates and requisition IDs if present, not crawl dates.
2. Review my LinkedIn Jobs recommendations, saved jobs, application history and recruiter messages if accessible. Identify relevant inbound messages or warm connections without contacting anyone. Exclude already-applied roles from the new shortlist; mark them separately.
3. Deduplicate by company, role, requisition ID and location. Distinguish verified active, unverified and closed postings. Never fabricate links, pay, hiring status or interview process.
4. Score each role out of 100: resume/skills match 35, seniority/scope 20, interview calibration value 20, domain relevance 15, commute/work model 10. Explain the top matches and key gaps. Interview difficulty and likely format are estimates unless documented.
5. Create a Markdown table: rank, company, exact title, city/work model, date posted, salary if disclosed, match score, resume variant, likely coding intensity, evidence of match and key gap, direct employer URL, LinkedIn URL, status, and recommended next action.
6. Separate into Apply Now (top 10), Second Wave (next 10), and Stretch/Defer. For each top five role, recommend two resume talking points and three likely interview questions. Report searches used, unavailable data and uncertainty.
7. Save the report as `Hossein/jobs/YYYY-MM-DD-linkedin-ai-job-search.md` and avoid overwriting existing files or changing the resumes. Use the actual current date. Show the summary in chat and note the file path.

## Boundaries
Research and draft only. Do not submit applications, send messages, alter my profile, change settings, or disclose my resume externally without my explicit approval. Use permitted LinkedIn access only and respect rate limits and platform rules. If you cannot browse authenticated LinkedIn, state the limitation and use publicly accessible employer listings; never pretend to have checked my account.
