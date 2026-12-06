# Who carries the cognitive work? Designing for neurodivergent autonomy with LGIR+S

**Double FW Ltd · Discussion paper · 6 December 2026 · Version 0.1**

## Abstract

A person can fill in an accessible form and still lose access to a service because a call comes without notice, a deadline is unclear or nobody can confirm what happened to their application. Cognitive accessibility depends on the design of the whole experience, including the people, policies, places and systems involved. This paper applies LGIR+S to ask who carries the work of remembering, interpreting, checking, chasing and recovering. It proposes six hypotheses for public services, employment, customer services, independent living, travel and support chosen by the person. It also proposes ways to compare changes to the environment, direct support and agentic assistance. The intended outcomes include autonomy, opportunity and satisfaction alongside successful task completion. The examples are fictional and the hypotheses are open to testing.

## The accessible form and the inaccessible service

Imagine applying for support at work. You save the application, submit it and receive a reference number. A week later you miss an unexpected call. The caller leaves no useful message. When you call back, you find that the person who answers cannot see why the first person called. What are you meant to remember at this point? What can you act on?

The form might have worked perfectly. The work that follows still has to be done by somebody. In this example a service has effectively asked the applicant to remember an open loop, work out which organisation owns it, reconstruct the previous contact and keep trying until it closes.

That example is fictional. The pattern has a basis in research. The DWP study *Journeys to Access to Work* used qualitative interviews with 90 applicants and 26 employers. Some applicants with cognitive or neurodevelopmental conditions described technical language, open-ended questions and administrative effort as barriers. Participants also reported unexpected calls, difficulty rearranging assessments and uncertainty about next steps. This evidence identifies where to investigate changing the process. It gives no estimate of what an AI intervention would achieve. [Journeys to Access to Work](https://www.gov.uk/government/publications/journeys-to-access-to-work/journeys-to-access-to-work)

Neurodivergent people may experience demands for working memory, task initiation, attention switching, interpretation or sensory regulation in very different ways. Some will want more structure. Others will want control over how much structure they use. Energy, familiarity, noise, time pressure, language and the presence of other access needs can change what works for the same person. Cognitive design starts by asking what the situation demands and whether that demand serves a purpose. Diagnosis is neither necessary for using a preference nor sufficient to predict which preference someone will choose.

## From cognitive accessibility to cognitive work

The [Cognitive Design Principles](Cognitive%20Design%20Principles.md) emphasise recognition, predictable patterns, clear communication, feedback and choice. The [coverage map](Cognitive_UX_Coverage_and_Delivery_Map.md) extends those principles into reliable reminders, recovery after interruption, distinguishing current from superseded information, comprehension, returning after a change and managing competing alerts. The next step is to take those concerns out of the individual interface and follow them across the person's journey.

One way to do this is to map who does the cognitive work. Who needs to find out what the rules are? Who remembers what has been promised? Who tracks whether it happened? Who notices an error and gets it fixed? Map the answers from the perspective of the person, front-line staff and any chosen supporters. Include the work before the first contact and after the product reports completion. A case closed by an organisation can still leave a person with a problem to resolve.

Research on cognitive offloading describes how people use external aids to change the demands of a task. A paper diary, a sign or a shared plan can serve that purpose. Research on administrative burden distinguishes the effort of learning what to do, meeting requirements and dealing with the psychological costs of an interaction with the state. Together these give us reasons to look for changes to the service itself before assuming that someone needs better tools to manage it. For web experiences, W3C's supplemental cognitive accessibility guidance offers useful patterns to take into that work. The transfer to physical and organisational settings needs evaluation in context. [Cognitive Offloading](https://doi.org/10.1016/j.tics.2016.07.002) · [Administrative Burden](https://doi.org/10.1093/jopart/muu009) · [W3C cognitive accessibility guidance](https://www.w3.org/TR/coga-usable/)

## What LGIR+S adds

An agent can use context to choose a next step, explain something, prepare a proposal or act within an agreed scope. This can give someone a way to delegate work that they would otherwise have to do themselves. It can also introduce a new job. Someone still has to check whether the agent has the right case, understood the request and actually did what it said. [LGIR+S](https://github.com/Double-FW/LGIR-S-Agentic-Experience-Principles/blob/main/SPECIFICATION.md) is a draft framework for examining that experience.

| Principle | A question for the whole journey |
| --- | --- |
| **Legible** | Can I tell what is current, who owes the next action, and whether a message came from an official record, a person or an agent? Can I find that out after a break? |
| **Governable** | Can I choose what to hand over, decide before something consequential happens, and stop or use another route without losing progress? |
| **Interpretable** | Can I see what a suggestion is based on, correct how my situation has been described and challenge a decision through an effective route? |
| **Robust** | Can I continue if my needs change, the agent is unavailable, a worker changes or an old instruction resurfaces? Who reconciles the record when accounts differ? |
| **Satisfactory** | Do I have a comparable chance to do what matters to me, with a level of effort, privacy and support I can live with? Can I choose help and still feel that the decision is mine? |

Use the principles at changes of channel, responsibility and authority. A reminder, a draft and a submitted request are different events. A person should be able to see the difference in their chosen format. A support request should not silently become permission to notify a manager, a relative or a support worker. Approving an action needs an understandable account of what will happen and time to decide. Where an agent has permission to act, the service should enforce the scope and show what actually happened, including what can still be stopped or put right.

## Six hypotheses for design

### 1. A case people can return to

**Hypothesis.** A resumable case across letters, phone, appointments and online access will reduce avoidable recall and repeated disclosure. Test a clear next action, named responsibility, an explicit deadline and a way to find the record through each channel. Allow an agent to translate the official wording or prepare questions, with a visible link to the original and a correction route.

**Design question.** Can a person return after two weeks, through another channel, and tell what was received and what still needs doing? A useful failure test is a draft the agent prepared but never sent, followed by an official change to the deadline. The person should be able to distinguish both. [Task continuity](Interruption_Recovery_and_Task_Continuity.md) · [Source and current context](Interference_Source_Memory_and_Current_Context.md)

### 2. A workplace where decisions stay open long enough

**Hypothesis.** Changing the way a team makes decisions may create more opportunity than giving each employee a meeting summariser. Share a decision in progress, mark when it closes and give people several ways to contribute. A private assistant could help prepare a question or catch up with an agreed record. The employee chooses what to share. Access should remain usable if the employee declines transcription or recording.

**Design question.** Did someone get to influence the decision while it was open? Would they consider leading a future session? Test whether the design works for people who prefer reflecting before responding and those who rely on a predictable verbal exchange. Keep support settings and assistant use away from performance scoring. [User control and choice](Cognitive%20Design%20Principles.md) · [Research and data plan](Cognitive_Accessibility_User_Research_and_Data_Plan.md)

### 3. A customer choice that survives a pause

**Hypothesis.** Holding terms, alternatives and consequences available at the point of choice will support better decisions than asking someone to remember earlier screens or conversations. Prototype a persistent comparison that works in print, online and when talking to staff. If an agent explains or recommends, let the person set priorities and inspect the terms behind the suggestion.

**Design question.** Can someone pick up a comparison later, notice that a term has changed and decide again? Test a persuasive but inaccurate recommendation as well as a correct one. Success includes being able to disagree, change course or walk away. [Familiarity, comprehension and confidence](Familiarity_Comprehension_and_Confidence.md)

### 4. Reminders that respect a person's day

**Hypothesis.** A reminder linked to an available action, with a schedule and escalation rules chosen by the person, will be more useful than a system that treats silence as a reason to keep prompting. Compare a paper or physical cue, a conventional reminder and a contextual agent. Ask what should happen when the person is tired, busy, wants to change the plan or simply wants quiet.

**Design question.** Can a person ignore, defer or change the help without being monitored or having someone else contacted? A 2026 case study of one woman with a learning disability using a smart speaker showed how persistent reminders and long attempts to repair misunderstandings could burden the user. The case gives designers something specific to test about interruption and endings. [Prospective memory](Prospective_Memory_and_Reliable_Memory_Aids.md) · [Warning and notification management](Warnings_Habituation_and_Notification_Management.md) · [“You're Not Listening”](https://doi.org/10.1145/3816046.3816307)

### 5. A journey with a way back when plans change

**Hypothesis.** Consistent wayfinding, a stable point to reorient from and verified information about changes will improve confidence in unfamiliar places. A venue could offer a named meeting point, a quieter place to wait or a clear way to tell when it is your turn. An agent could help rehearse a journey or explain a change from a trusted source, provided it states what it cannot confirm.

**Design question.** When the entrance changes, can a person find a workable alternative without relying on a live connection or sharing precise location? Compare advance planning with recovery in a realistic setting. Ask what the venue could change so the agent is unnecessary at the hardest moment. [Learning, redesign and returning users](Learning_Redesign_and_Returning_Users.md) · [Task continuity](Interruption_Recovery_and_Task_Continuity.md)

### 6. Support preferences a person controls

**Hypothesis.** A brief, editable instruction such as “give changes to me in writing” can reduce the effort of arranging support. Let people use it once, save it or share only the relevant part. A chosen supporter or an agent could help explain options or prepare a request within a specific scope. Keep the person's authority distinct from the supporter's access and the organisation's responsibilities.

**Design question.** Can the person revise or withdraw the instruction, choose a different supporter and continue using the service? Does support still work if they decline to disclose a diagnosis or to let an assistant remember the instruction? [Data Ethics and Disability](https://github.com/Double-FW/Data_Ethics_and_Disability) · [Nothing About Us Without Us](https://github.com/Double-FW/Data_Ethics_and_Disability/blob/main/Nothing_About_Us_Without_Us.md)

## A worked comparison for the first pilot

Take the fictional missed call at the beginning of the paper. Start by making the callback bookable and sending an accessible confirmation through the person's chosen channel. Give the person and adviser access to a case record that distinguishes “we received your evidence”, “we need a reply” and “we have made a decision”. State who is responsible for the next move. Use the same vocabulary in the letter, online and on the phone. This is the comparison route for an agent-assisted prototype.

In the agent version, the person asks “What do I need to do before my call?” The agent explains the current record and can prepare a short list of questions using only the case information it is allowed to see. During the session, introduce a corrected appointment time and an old letter. The agent should identify the conflict, and the person should be able to open the official update, correct the draft questions or continue directly with an adviser. If the person authorises sending the questions, show what will go, who will receive it and whether it was sent. Switching to the adviser should carry only the information the person chooses under the service's data rules.

Measure whether the person can recover the right appointment, identify the next action, understand what has been shared and complete the handoff without repeating their account. Compare the extra verification work and the time it takes to recover from an error. Include a test where the intervention should be rejected even if satisfaction rises, such as an agent that gives reassuring answers while people miss the revised deadline. If the bookable callback and case record achieve the same outcome with less effort, that is a useful design result.

## A way to find out

Use a service walkthrough with neurodivergent people, staff and others affected. Include people who never got through the front door, abandoned the task or already rely on support. Let participants help decide what counts as a meaningful outcome. Offer choices about pace, timing, format, breaks and whether to revisit a task later. Use synthetic cases for sensitive decisions and failure tests. Do not manufacture fatigue or infer behaviour, diagnosis or decision-making capacity from a result.

For one barrier, prototype a change to the process, a strong direct route and a version with optional agent assistance. Compare them under comparable conditions, including an interruption and a handoff. Follow the task far enough to see whether the person can act on the result. In the public service example, trace who followed up, whether they used the current deadline and whether they knew how to challenge an incorrect record. Count any work passed to staff, relatives or the person themselves. A faster interaction may simply have deferred the burden.

The repository's [research plan](Cognitive_Accessibility_User_Research_and_Data_Plan.md) proposes five Satisfaction measures. Keep navigation, task completion, time expectations, use of information and support for preferences separate. Report who could answer each question, who did not and who could not reach the point of being asked. Pair responses with comprehension, recovery, rework, chosen assistance and outcome accuracy. Establish thresholds with affected people and service owners before testing. A serious loss of control or unresolved exclusion needs action even when an average score improves.

Measure **opportunity** by asking what people can now choose that they previously avoided or could not attempt. Consider following up after repeated use to see whether someone can undertake a journey, keep using a service, take on a role at work or pursue a challenge without unacceptable effort or disclosure. Quality of life needs a broader and longer view than the score after a single session. Use the [evidence template](Cognitive_UX_Design_and_Evidence_Template.md) to keep observed results and their limits separate from the team's interpretation.

## The question for design teams

Start with a real journey and ask who carries the work. Give disabled people a say in which demands should disappear and which choices they want to keep. The value of an agent may be in helping someone do something they could not do before, in giving them a different way to take part or in staying quiet when help is unwanted. If we can redesign the organisation, the space and the agent together, what should people no longer have to do simply to get a fair chance to participate?
