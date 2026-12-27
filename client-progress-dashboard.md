# A client dashboard: showing an employer what their people actually learned

**A case study from production work at Kent Business College, part of the Kent Consultancy group.**
Written by Khaled Ashraf, AI Team Lead.

---

## The setting

A Gulf engineering employer sends its staff to Kent Business College for Project Controls courses. The company pays for the training, so it needs something back that is more useful than an attendance sheet: who is on which course, how far each person has got, what they have achieved, whether they have a certificate, and whether any of it is showing up in how they work.

That is a different question from the one the learner asks, and a different question again from the one the college asks internally.

## The problem

Without a client view, the answer is a report assembled by hand at the end of the month. It is out of date when it is sent, it costs someone a day, and it cannot answer the follow-up question.

- **The employer cannot self-serve.** Every question goes through an account manager, which makes the client dependent and the team slow.
- **Progress data means nothing in its raw form.** The college's records answer "is this learner on track for this qualification". The employer is asking "is this person better at their job".
- **A client view is a disclosure.** Anything shown to one employer has to be scoped to that employer's own people, and the internal machinery behind the numbers has to stay internal.

## What I built

A dashboard for the client, scoped to their own learners, fed from the same records the college already keeps.

- **The cohort, not the course catalogue.** The employer sees their employees, grouped by course and by intake, with the person's place in it.
- **Progress and achievement.** Where each person is in the course, what they have completed, and what they have achieved.
- **Certificates.** The document the employer actually wants, attached to the person who earned it.
- **Application at work.** A view of whether the learning is being applied in the job, because that is the question the training was bought to answer.
- **Access scoped by employer.** A client user sees their own people and nothing else, and the scope comes from the relationship between the account and the cohort rather than from a role name.

```mermaid
flowchart LR
 A[College records: enrolment, progress, assessments] --> B[Client dashboard, scoped to one employer]
 A --> C[Certificates]
 C --> B
 B --> D[Employer sees their own employees only]
 B --> E[Progress, achievement, application at work]
```

## The parts that mattered

**Scope is the product.** A client dashboard that shows one employer another employer's people is not a bug, it is the end of the relationship. The employer's access is a property of the account and the cohort, checked on the data, not a page that happens to be built for clients.

**The employer's questions are not the learner's questions.** The same records answer both, and they need different views. Building the employer's view by exposing the learner's view with more columns produces something nobody reads.

**A certificate is the unit of proof.** In corporate training the certificate is what the buyer can show their own management. A dashboard that tracks progress and cannot produce the certificate is a report, not a system.

**The workflow has to follow the programme, not the assignment.** One real failure makes this concrete. A commercial cohort hit an assignment that opened the compliance workflow for a different funding route behind it, so the page asked for evidence and declarations that do not apply to a client-funded learner, and the submit button stayed locked until two other bookings existed. Nothing crashed. The learners simply could not submit. The variant belongs to the enrolment and the programme type, and a page should never inherit a compliance step from a different funding route.

**A workaround with a written confirmation is a decision, not a fix.** The temporary route was to accept the work through an extra submissions path with the client's agreement in writing. That is a reasonable thing to do and it has to be recorded as a decision with an owner and an end date, because otherwise the workaround becomes the process.

**Read, do not copy.** The dashboard reads the records the college already keeps. A second copy of progress would be wrong within a week.

## What changed

The employer can answer their own questions about their own people, and the monthly report stops being the product. The college's account team spends its time on the exceptions instead of on assembling a document, and a problem in a cohort surfaces in the client's view at the same time it surfaces internally, not a month later.

## What I would do differently

**Ask the client for their three questions before designing a single screen.** In this case they were predictable, and confirming them in the client's own words would have removed the guesswork from the first version.

**Make the programme type a first-class field on the enrolment.** Funding route, apprenticeship or commercial, awarding body requirements: each one changes what the learner must do. When that lives only in the workflow, a page can inherit the wrong one.

**Publish a short data dictionary to the client.** What "completed" means, what "in progress" means, and when the numbers refresh. Half of the trust in a dashboard is knowing what it is counting.

## Stack

Python and FastAPI, PostgreSQL for the records, the learning platform as the source of truth, and the dashboard served from the same infrastructure the rest of the internal systems run on.

## Why the pattern travels

Every training provider with corporate clients has this problem: the buyer and the learner are different people with different questions about the same records. The same shape appears in any B2B service where one company pays for another company's people.

## What is not in this repository

No client names, no contract details, no employee names or records, no learner data, no certificates, no source code, and no screenshots of the live dashboard. This is a written account of how the dashboard was designed and why, published by the engineer who built it.

---

Other case studies from the same work: [the coaching-quality agent](README.md), [the learning management system](learning-management-system.md), [the safeguarding case system](safeguarding-case-management.md), [the Microsoft Graph integration layer](microsoft-graph-integrations.md), [Khalido](khalido.md) and [the operations workspace](operations-dashboards.md).

**Khaled Ashraf** · [LinkedIn](https://www.linkedin.com/in/khaled-ashraf16) · kkhaledaashraf16@gmail.com
