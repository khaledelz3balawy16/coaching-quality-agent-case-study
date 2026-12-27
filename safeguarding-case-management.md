# Safeguarding cases on a clock: a paper process that cannot forget

**A case study from production work at Kent Business College, part of the Kent Consultancy group.**
Written by Khaled Ashraf, AI Team Lead.

---

## The setting

A UK college has a legal duty to act on safeguarding concerns about its learners, and to do it inside a deadline. A concern arrives as a report from a coach, a lecturer or another member of staff. Someone has to read it, decide how serious it is, decide what to do, gather the evidence, and keep the case moving until it is closed.

Two things make that harder than it sounds. The deadlines are short, and they are measured in working time. And the same machinery has to carry learner onboarding, which is also a set of steps with evidence and a clock on them.

## The problem

The work was done by hand, in spreadsheets and email, and it depended on memory.

- **The clock.** Each case has a legal deadline, 48 or 72 hours depending on the case, and the clock skips weekends and UK public holidays. Counting that by hand, across a team, across a holiday season, is where cases go late.
- **The record.** Evidence, notes and decisions lived across inboxes and files, so a case could not be read as one thing.
- **The starting point.** A member of staff opening a report starts from a blank page, and two people reading the same report can start in two different places.
- **The stakes.** The data is sensitive, and one missed case is a real risk to a real student.

## What I built

I sat with the safeguarding team and mapped the process before writing anything: who receives a report, what evidence a case needs, what makes a case high risk, and when it escalates and to whom. The system came out of that map.

- **A case, not an email.** Every case has an owner, a status, a category, its evidence, its notes and its clock, in a web dashboard on PostgreSQL.
- **A clock that counts working time.** Deadlines are calculated in working hours, skipping weekends and UK public holidays, so 48 hours means 48 working hours and not two calendar days.
- **Escalation that runs itself.** When a deadline approaches, the system emails the next person in the ladder. One email to the right person, at the right time, instead of a thread to everyone.
- **An AI first read.** The AI step reads the incoming report and returns a risk level and a category, so staff start from a summary instead of a blank page. The decision stays with the person.
- **The same machinery for onboarding.** Learner onboarding runs through the same case model: steps, evidence, status and a clock, because it is the same problem wearing a different name.

```mermaid
flowchart LR
 A[Report received] --> B[Case created: owner, status, evidence, clock]
 B --> C[AI first read: risk level and category]
 C --> D[Staff decision, actions, evidence]
 D --> E{Deadline approaching}
 E -->|48 or 72 working hours| F[Escalation to the next person]
 E -->|case closed| G[Closed with its full record]
```

## The parts that mattered

**The clock is the product.** Everything else supports it. A case system that records cases beautifully and lets one go late has failed at the only thing it was bought for.

**Holidays are data, not code.** The UK holiday calendar changes every year and moves when a bank holiday falls on a weekend. It belongs in a table someone can edit, not in date logic buried in the application.

**The AI is an assistant to the decision, not the decision.** The risk level and category are a starting point that saves reading time and makes two staff start in the same place. A person decides, and the clock runs whether or not the AI agreed.

**One escalation, not a broadcast.** Sending a case to everyone makes nobody responsible. Sending it to one named person, with a next step when that person does not act, is what keeps a deadline.

**Sensitive data means small doors.** Access follows the role and the case, and the evidence and the decision trail stay with the case, because the question after an incident is always who knew what and when.

**Failure has to be loud.** If an escalation cannot send, someone has to know immediately. A case system that silently stops sending reminders is worse than a spreadsheet, because everyone believes it is working.

## What changed

Deadlines stopped depending on memory. Every open case has a status, an owner and a clock, the escalation ladder runs without anyone checking it, and the review no longer ends as a document in an inbox.

I built the first version small on purpose: it recorded the case and sent the reminder. The rules, the reports and the AI step came after the team had used it and told me what was wrong with it.

## What I would do differently

**Write the escalation ladder down with the team, including the fallback.** Who is the next person at 48 hours, who is the next at 72, and who takes over when that person is on leave. The system enforces whatever ladder it is given, so the ladder has to be a decision someone owns.

**Track disagreement with the AI from day one.** Every case where staff changed the risk level is a free evaluation example. A few months of those is the only honest way to answer whether the first read is helping.

**Put the holiday calendar and the deadline rules in front of the team, not only in the database.** The people who own the process should be able to check the arithmetic without asking a developer.

## Stack

Python and FastAPI, PostgreSQL for cases and evidence, n8n for the scheduled checks that drive reminders and escalations, Microsoft 365 mail for the notifications, deployed on a server I set up and maintain.

## Why the pattern travels

Any process with a legal deadline, an evidence file and an escalation ladder has this shape: complaints handling, HR cases, incident reporting, clinical follow-up. The domain knowledge sits in the ladder and the clock, and both are things the business owns and edits, not code.

## What is not in this repository

No case records, no learner or staff data, no safeguarding policy documents, no source code, and no screenshots of live systems. This is a written account of how the system was designed and why, published by the engineer who built it.

---

Other case studies from the same work: [the coaching-quality agent](README.md), [the learning management system](learning-management-system.md), [the Microsoft Graph integration layer](microsoft-graph-integrations.md), [Khalido](khalido.md), [the client progress dashboard](client-progress-dashboard.md) and [the operations workspace](operations-dashboards.md).

**Khaled Ashraf** · [LinkedIn](https://www.linkedin.com/in/khaled-ashraf16) · kkhaledaashraf16@gmail.com
