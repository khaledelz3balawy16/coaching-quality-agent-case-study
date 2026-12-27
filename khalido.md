# Khalido: the time-tracking platform we built instead of renting one

**A case study from production work at Kent Business College, part of the Kent Consultancy group.**
Written by Khaled Ashraf, AI Team Lead.

---

## The setting

A college with staff in the UK and in Egypt, some in an office and some remote, needs three things recorded about work: when people worked, what they are owed for it, and when they want to be away. Those three questions feed payroll, they feed managers, and they feed the person who wants to know their own balance.

The team was paying for a time-tracking subscription, priced per person per month.

## The problem

Per-seat software has a shape that does not match the business.

- **The cost scales with headcount, not with value.** Every new joiner is a new licence, and every licence is the same price whether that person tracks one shift a week or forty hours. For a college that grows in cohorts, that is a bill that grows with hiring and never goes down.
- **The rules are the vendor's, not ours.** Our break rules, our overtime, our approval chain and our leave policy are specific. A rented tool gives you its model and a settings page, and the parts it does not model end up in a spreadsheet beside it.
- **The data lives outside our systems.** Leave approvals, overtime and hours end up exported, and then two systems disagree about a person's record.
- **Trust is the real risk.** Time tracking that staff do not trust gets fought, gamed, or quietly ignored, and then the numbers are worthless.

## What I built

Khalido, a time-tracking platform with a desktop client and a web dashboard, used in production as the replacement.

- **Shift and break tracking.** A person clocks in and out, breaks are deducted by the configured rule rather than by memory, and the shift they are on is part of the record.
- **Overtime.** Extra time is recorded and reported separately from the normal shift, so it can be paid at the agreed rate instead of being reconstructed at month end.
- **Leave.** A request goes to the approver, the first decision closes it, and the person who asked can see the status without sending a message to ask.
- **Tasks.** A board next to the time record, because "what did the hours go on" is the next question after "how many hours".
- **The desktop client.** It runs on the staff machine, packaged as a desktop application, because the record has to be captured where the work happens rather than from a browser tab someone remembers to open.
- **Accounts and access.** Staff accounts are created and managed in the system, with a password flow that gets a new person in without a manual setup call.

```mermaid
flowchart LR
 A[Desktop client on the staff machine] --> B[Shift, break and overtime record]
 C[Web dashboard] --> D[Leave request and approval]
 C --> E[Task board]
 B --> F[(PostgreSQL)]
 D --> F
 E --> F
 F --> G[Reports for payroll and management]
 F --> H[The person's own record]
```

## The parts that mattered

**Build the employee's view, not only the manager's.** A person should be able to see exactly what the system holds about their own time and leave. That is what makes the numbers believable, and it is the difference between a tool staff accept and one they work around.

**The rules belong to the business.** Break rules, overtime treatment and the approval chain are configuration, because they are policy and policy changes. Hard-coding them means a developer is needed every time HR changes a decision.

**One decision closes a request.** A leave request that two approvers can act on creates a race and an argument. The first decision wins, and the record shows who decided and when.

**The desktop client is the hard part.** It has to survive sleep, a restart, a dropped connection and a machine that is turned off mid-shift. The record it produces has to reconcile when it comes back, and the person has to be able to correct a shift that was recorded wrongly. A web form does not have these problems and also does not solve this one.

**Buying versus building is an arithmetic question with a policy term in it.** A per-seat subscription is the right answer for many companies and it was not the right answer here: the fixed cost of building is paid once, the tool follows our own rules, and the record stays in our database where payroll and leave can read it.

## What changed

The per-seat subscription went away. Hours, overtime and leave now live in one system that the team owns, approvals happen where the hours are recorded, and payroll reads the same record instead of a monthly export.

## What I would do differently

**Write the clock rules with HR as a specification before writing code.** What counts as a break, what happens when someone forgets to clock out, who fixes a wrong shift and how. Each of those is a policy decision and each one becomes a branch in the code.

**Treat offline behaviour as a test case, not an edge case.** Sleep, restart, reconnect and clock change are the normal life of a desktop client. I would test those before the happy path.

**Show the person their own record from the first release.** Adoption of a time tool is a trust problem before it is a software problem, and the fastest way to lose it is a number the employee cannot check.

## Stack

An Electron desktop client, Python and FastAPI on the server, PostgreSQL for the records, and a web dashboard on the same backend, deployed and maintained on our own infrastructure.

## Why the pattern travels

Every service business with shift staff and a per-seat tool has this decision to make: rent a model that almost fits, or own one that fits and pay for it once. The same design questions come back in any workforce system: who approves, what counts, and who can see the record.

## What is not in this repository

No employee records, no timesheets, no payroll data, no source code, and no screenshots of the running application. This is a written account of how the system was designed and why, published by the engineer who built it.

---

Other case studies from the same work: [the coaching-quality agent](README.md), [the learning management system](learning-management-system.md), [the safeguarding case system](safeguarding-case-management.md), [the Microsoft Graph integration layer](microsoft-graph-integrations.md), [the client progress dashboard](client-progress-dashboard.md) and [the operations workspace](operations-dashboards.md).

**Khaled Ashraf** · [LinkedIn](https://www.linkedin.com/in/khaled-ashraf16) · kkhaledaashraf16@gmail.com
