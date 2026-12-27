# One workspace for operations: dashboards that follow the role, not the org chart

**A case study from production work at Kent Business College, part of the Kent Consultancy group.**
Written by Khaled Ashraf, AI Team Lead.

---

## The setting

The college runs on a set of systems I built and maintain: the learning platform that holds the student journey, the time-tracking platform that holds staff hours and leave, the safeguarding case system, the coaching-quality agent, and the client dashboard an employer reads. Behind them sit the functions that use them: tutoring and coaching, HR, quality, and employer engagement.

Each of those functions needs numbers. Each of them needs a different slice of the same records, and each role inside them needs a different slice again.

## The problem

Internal reporting goes wrong in a predictable order.

- **Every request becomes a screen.** Someone asks for a number, a dashboard appears, and after a year there are dozens of them, each with its own idea of what "active learner" means.
- **Two numbers, two answers.** When the same metric is computed in two places, they disagree, and after that nobody trusts either one. The argument is never about the work, it is about whose figure is right.
- **Access is decided per screen.** Access that is checked page by page drifts, until someone sees a record they should not have seen and the fix is a meeting rather than a rule.
- **A dashboard with no owner decays.** The person who asked for it changes role, the query keeps running, and the screen quietly becomes wrong.

## What I built

One internal workspace with a role model, and dashboards inside it that read from the systems of record rather than keeping their own copies.

- **A role model that spans the systems.** A person's role decides what they can reach, and the same role applies whether they are looking at a learner, a case, a timesheet or a client. Access is a property of the person and the relationship, checked on the data.
- **Dashboards per function, not per request.** Tutoring and coaching, HR, quality, and employer engagement each get the view their work needs, built from shared pieces so a definition is written once.
- **Queues where the work is.** A screen that asks for a decision ends in a decision: a safeguarding case approaching its deadline, a leave request waiting, a coaching review that flagged a concern, an LMS issue a staff member raised, an employer follow-up due.
- **Numbers where the answer is a number.** Coverage, progress, quality scores and open items, aggregated from the same records the operational screens use.
- **The evidence trail quality work needs.** The systems behind quality and audit work are the operational systems themselves, so the evidence for a review is the record, not a document assembled for the review.

```mermaid
flowchart LR
 A[Systems of record: learning platform, time tracking, cases, coaching quality] -->|read only| B[Workspace with a role model]
 B --> C[Coaching and tutoring views]
 B --> D[HR: hours, leave, staffing]
 B --> E[Quality: reviews, concerns, evidence]
 B --> F[Employer engagement: clients and cohorts]
```

## The parts that mattered

**One definition per metric, written down and owned.** "Active learner", "completed", "on track", "open case": each of those is a decision, and it belongs in one place that the dashboards read. Two screens that disagree cost more trust than one screen that is missing.

**A dashboard is either a queue or a number.** If someone has to act, the screen should end in the action, with the record in front of them. If the answer is a figure, it should be a figure and nothing else. Mixing the two produces a page nobody uses for either purpose.

**Access follows the role and the relationship.** A coach sees their learners. An employer sees their own employees. HR sees staff records. Quality sees cases and reviews. None of those is a page-level decision, and all of them are easier to defend when they are written as rules over the data.

**Read from the system of record, and make the dashboard cheap to delete.** A dashboard that copies data becomes a second truth and cannot be removed. A dashboard that reads becomes a view, and a view can be replaced in an afternoon.

**Empty and unsynced states are part of the design.** A zero and a "not synced yet" look identical on a screen and mean opposite things. Someone making a decision from a dashboard needs to know which one they are looking at.

**Every dashboard has an owner and a question.** The question is what it answers. The owner is who decides when it changes and when it goes. A dashboard without either is a screenshot with a database behind it.

## What changed

Staff start their day in one place instead of four, the numbers used in quality and audit work come from the same records the operational teams work in, and a new request is usually a view on existing data rather than a new system.

## What I would do differently

**Write the metric dictionary before the first dashboard.** Every definition, its owner, and the query behind it. It is the cheapest document in the project and the one that prevents the most arguments.

**Retire on a schedule.** A quarterly look at which dashboards were opened and which were not, with a decision to keep or delete. The cost of a dashboard is not the build, it is the years of quiet maintenance.

**Put the query in front of the owner.** A person who owns a number should be able to read how it is calculated without asking a developer. That single habit removes most of the "your number is wrong" conversations.

## Stack

Python and FastAPI, PostgreSQL for the records, the same Microsoft 365 integration layer the rest of the group's systems use, and everything deployed and maintained on our own infrastructure.

## Why the pattern travels

Any multi-site service business ends up here: several systems of record, several functions that need numbers from them, and roles that overlap. The parts that carry over are the shared role model, the single definition per metric, and the discipline of reading instead of copying.

## What is not in this repository

No staff or learner records, no case data, no client data, no internal reports, no source code, and no screenshots of the workspace. This is a written account of how the workspace and its dashboards were designed and why, published by the engineer who built them.

---

Other case studies from the same work: [the coaching-quality agent](README.md), [the learning management system](learning-management-system.md), [the safeguarding case system](safeguarding-case-management.md), [the Microsoft Graph integration layer](microsoft-graph-integrations.md), [Khalido](khalido.md) and [the client progress dashboard](client-progress-dashboard.md).

**Khaled Ashraf** · [LinkedIn](https://www.linkedin.com/in/khaled-ashraf16) · kkhaledaashraf16@gmail.com
