# Midi Health · Staff Software Engineer, AI Engineer

30-minute recruiter screen · [Application research](../Hossein/jobs/2026-12-25-cursor-applications.md)

## If you have five minutes

Keep three cues in front of you — **three design partners → 100+ firms**, **what would stop a release**, and **why women’s health now**. Aim to give the recruiter a clear reason to recommend you to the hiring manager. Leave at least five minutes for questions.

### Call checklist

- **Before the call**, check which résumé went with the application. The submitted version is unverified. Use the [current résumé](../Hossein/resumes/README.md) for practice.
- **Open with Intapp.** Explain how the screening platform grew from three design partners to more than 100 firms. Have one example of a failed safety test that would stop a release.
- **Connect Vitachain to Midi.** Describe what working with wearable data taught you about interpreting health measurements and why that matters to you in women’s health.
- **At minute 25**, leave room for the recruiter’s follow-ups and your [questions about the team](#questions-for-the-recruiter).

### Practice this opener aloud

> I’m a hands-on AI engineer with over 15 years in software. At Intapp I worked with three private equity firms to understand why screening a deal took days. I designed a Python platform that helped bring that down to under three hours and grew to serve over 100 firms. The part I’m proudest of is how we made it safe for teams to use sensitive documents. We checked what each person could access, showed the evidence behind answers and built tests that could block a release. Earlier, at Vitachain, I worked with wearable data for blood pressure applications. Midi brings those interests together for me. I’d like to help clinicians spend less time reconstructing a patient’s history while keeping them in control of decisions.

Pause there. If the recruiter asks about your current work, explain Brazen Lab in one sentence — improving how efficiently large models run and designing a way to move workloads to AWS Trainium. Then give your real reason for exploring a change.

Practice examples draw on the [current résumé](../Hossein/resumes/README.md). Check current employment, dates, personal motivation and numbers before using them.

## Why Midi specifically?

Midi started with perimenopause and menopause and is expanding across women’s health. Its [patient journey](https://www.joinmidi.com/how-midi-works) runs from a virtual visit through a personalized care plan to follow-ups and adjustments. A patient might describe poor sleep, mood changes and weight concerns over several visits. Connecting that history while preserving what the patient actually said is a concrete engineering problem.

- **Scale.** In its [February 2026 announcement](https://www.joinmidi.com/press-release/series-d-announcement), Midi reported a $100M Series D, a valuation over $1B and more than 25,000 patients weekly. It described AI work in chart analysis, scheduling, triage, documentation and research. Those figures are company-reported snapshots.
- **Clinical judgment.** In [September 2026](https://www.joinmidi.com/post/ai-generalist-specialist-future-of-medicine), CEO Joanna Strober described AI gathering history, checking evidence and flagging risks while clinicians sign off. Midi’s [consent language](https://www.joinmidi.com/legals/consent-audio-recording-and-ai-assisted-clinical-note-taking) gives a real example. A third-party tool drafts notes from a recorded visit. A clinician reviews, corrects and approves them.

**A 30-second answer to “Why us?”**

> I read Joanna Strober’s piece about getting specialist knowledge to the clinician a patient already trusts. What stuck with me was the question of what a clinician can safely rely on during a short visit. I’ve built systems where users needed to check the source of an answer quickly. I’d love to work with Midi’s clinicians to learn which missing facts matter most and turn that into tests every team can use.

## What makes this a Staff role?

The [exact posting](https://job-boards.greenhouse.io/midihealth/jobs/4738013005) asks for someone who writes production Python, sets AI architecture across teams, mentors engineers and works with clinical, product and executive leaders. It spans patient experience, clinical work and operations. Show how your decisions changed what **other engineers** could safely ship.

| If the recruiter asks… | Lead with this evidence | Be ready for the follow-up |
|---|---|---|
| What did you personally build? | At Intapp, translate the three design partners’ workflow into retrieval, permissions and tool calls in Python, FastAPI and LangGraph. About 600,000 queries per month. | Name one component you coded yourself, one decision you owned and what colleagues built. |
| How did you know it worked? | Hybrid search and reranking. Accuracy increased from 72% to 91% on 1,200 cases. Median latency was under 2.5 seconds. | Define a correct answer, who labeled it, what stayed fixed and one remaining error. Keep this separate from clinical accuracy. |
| How do you lead across teams? | Design reviews across ML, backend and product. Automated checks could block regressions. | Pick one disagreement, the evidence that resolved it and an engineer who subsequently owned the work. |
| Can you balance quality and cost? | Model routing and caching cut model spend 35%. Brazen Lab adds inference optimization experience. | Explain when you would bypass a cache because permissions or source facts changed. |
| How close have you been to healthcare? | At Vitachain, led work on wearable signals, blood pressure prediction and activity recommendations. | State what was validated and by whom. Distinguish your experience from deploying a clinician-facing LLM. |

### Rehearse two stories in 90 seconds each

**1 · From a customer problem to a shared platform.** Spend 15 seconds on the four-to-five-day screening workflow. In 45 seconds describe one actual bottleneck you saw, why you chose shared infrastructure and how you kept each firm’s documents separate. Spend 20 seconds on the under-three-hour result and how the team measured it. Close with one thing you changed after customer feedback. If asked about scale, distinguish firms served from theoretical capacity.

**2 · A release you could defend.** Pick a real example where retrieval missed evidence, an answer lacked support or a tool failed. Describe the observable failure, how you reproduced it, who helped define acceptable behavior and which test you added. Explain how shadow traffic or a small rollout reduced risk. Use the 60% decline in tool failures only if you can connect it to this example. If you lack a specific incident, describe the release process and label it as such.

## Likely recruiter questions

**“Why move from Brazen Lab so soon?”** Give the actual context first. If accurate, continue with “Working on inference has sharpened my understanding of cost and latency. I want my next role to combine that depth with ownership of a product workflow and the opportunity to mentor engineers.” Be ready to explain what you want to stay and build over several years.

**“Are you still hands-on?”** Describe the most recent Python change you shipped, the test you wrote and how you monitored it. Midi explicitly expects AI coding tools. Name a tool you actually use and an example of a suggestion you rejected. Explain how you keep sensitive data out of unapproved tools.

**“What would you do first?”** “I’d sit with clinicians and operations staff, find a repeated task and measure how long it takes today. I’d pick a narrow first use case with a clear reviewer and agree on what errors would stop a pilot. Then I’d build the smallest version and turn its tests into something the next team can reuse.”

**“What are your expectations?”** Midi lists **$210,000–$265,000 base plus equity and benefits**. If the range works for you, try “I saw the posted base range. Given my principal-level experience and the scope here, I’d be interested in the upper part of it. How do you determine level and equity?” Decide your own target privately first.

**Logistics.** Prepare truthful, short answers about Tuesday and Thursday attendance in San Francisco or Palo Alto, your preferred office, earliest start date and US work authorization. The posting rules out current or future sponsorship.

## If the recruiter asks for a technical example

**Practice prompt — How would you help a clinician prepare for a follow-up visit?** This is a proposed exercise. Midi hasn’t disclosed its internal architecture or asked for a design.

> I’d start with a draft of what changed since the last visit. Each statement would link to a dated source so the clinician could check it quickly. If an old note says a patient takes a medication and a newer message says she stopped, I’d show the conflict for review. I’d measure both the time saved and whether the summary missed anything clinically important. A faster summary that hides a medication change would fail our pilot.

If invited deeper, walk through these decisions in order.

1. **Access.** Check clinician authorization and patient identity before retrieval. Fetch only necessary records. Keep raw patient data out of general logs. Review vendor, retention and privacy controls with the responsible teams.
2. **Evidence.** Retrieve dated notes and structured changes. Separate chart facts from versioned clinical guidance. Treat retrieved text as data. Give the model read-only access and require a source for every claim. Flag gaps explicitly.
3. **Evaluation.** Ask clinicians to label critical facts and unacceptable errors in approved test cases. Include negation, contradictory dates and incomplete records. Measure critical omissions, unsupported claims, citation accuracy and review time separately. Break results down by patient group and chart complexity.
4. **Rollout.** Compare against manual review in shadow mode, then pilot with a small clinician group. Require approval before anything enters the chart. Stop for a wrong-patient disclosure or a critical safety failure. Preserve an audit trail, roll back and add the failure to regression tests.

## Questions for the recruiter

Choose two based on what the recruiter has already covered.

1. “What prompted Midi to open this Staff role now, and what would the hiring manager want this person to accomplish in six months?”
2. “Where’s the first need today — a specific clinical workflow, patient experience, or shared tools for the engineering teams?”
3. “How do clinical leaders work with engineering to decide when a feature is ready for patients?”
4. “What should I be ready to demonstrate in the hiring manager call and the live technical sessions?”

**Close with** “The combination of hands-on engineering and setting safety standards across teams is what interests me. Is there anything about my background that would be helpful to clarify before we wrap up?”

The posting lists a 45-minute hiring manager screen next, then three live technical sessions totaling 150 minutes and four onsite sessions with lunch totaling 150 minutes. Confirm the current format with the recruiter.

## One 45-minute rehearsal

| Time | Exercise |
|---|---|
| 0–5 min | Read the CEO’s key takeaways and the job description. Close both and explain why Midi in your own words. |
| 5–15 min | Record the opener twice. Keep the second take under a minute. Replace jargon with what changed for users. |
| 15–25 min | Tell both stories. Challenge each with “What did I personally do?” and “How was that measured?” |
| 25–35 min | Answer the follow-up visit prompt. Then explain it again in 30 seconds to someone outside engineering. |
| 35–40 min | Rehearse why you’re looking, compensation, office days, authorization and start date. |
| 40–45 min | Pick two questions, open the confirmation and test your audio and video. |

**Final check.** Can a recruiter repeat your strongest result, explain why you’re interested in this particular clinic and name one way you helped other engineers ship better work? If any answer is unclear, simplify that part of your pitch.
