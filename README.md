# Turning coaching transcripts into evidence-backed quality decisions

**A case study from production work at Kent Business College, part of the Kent Consultancy group.**
Written by Khaled Ashraf, AI Team Lead.

---

## The setting

Kent Business College, a UK education provider, runs coaching sessions with learners over Microsoft Teams. The sessions are recorded and transcribed. What a learner is doing well, where they are stuck, what was promised and what was missed all live in those transcripts.

## The problem

A coaching transcript is long, and quality review depends on someone reading it. Coverage is whatever a reviewer has time for, and consistency depends on who is reading: two reviewers can read the same session and write two different accounts. And what a session reveals only matters if it reaches someone who can act on it.

## What I built

A pipeline that takes the transcripts a session produces and turns them into one structured quality record per session, which a reviewer can check and a dashboard can aggregate. Five stages:

1. **Ingest.** Meetings, attendance and transcripts come in from Microsoft Teams through the Graph API on a schedule, so nothing depends on a person remembering to export a file.
2. **Assemble.** A session's inputs are gathered into one ordered record before any analysis, because a model that sees part of a conversation scores part of a conversation.
3. **Evaluate.** The model scores the session against a written rubric: the coaching-quality criteria the business already used, expressed as criteria with pass conditions rather than as a vague instruction to "assess quality".
4. **Structure.** The output is not prose. Each criterion gets a score, alongside the session summary, learner concerns, action points and risks, in a shape the database accepts and a reviewer can read.
5. **Store and surface.** The record lands in PostgreSQL, where the dashboards and escalation workflows read it.

The shape of the pipeline is in [ARCHITECTURE.md](ARCHITECTURE.md).

## The parts that mattered

**The rubric came first.** Writing the criteria down, with pass conditions, was most of the work. Once they were explicit the prompt was short and the output was comparable between sessions. Before that, every run invented its own standard.

**Structured output is the difference between a demo and a system.** Free text is unusable downstream: nothing can be counted, sorted or escalated. A fixed shape makes a missing field a failed run rather than a quietly worse record.

**Assembly is not a detail.** Where a session's inputs arrive in pieces, the joining is where a naive implementation breaks, and it breaks silently.

**Grounded in the record, not in the model's memory.** An evaluation has to be traceable back to the transcript. Otherwise a reviewer cannot check it and the score is an opinion with better formatting.

**Failure has to be loud.** A run that cannot produce a usable record must not land in the database looking like a good one. A quality system that quietly keeps bad records is worse than no system.

## The system of record underneath

The agent only works because the records have somewhere to live. The learning management system I built for the college holds the student journey the coaching sits inside: enrolment, curriculum and materials, role-based access for staff and learners, Microsoft Teams integration for live sessions, and recorded sessions stored and served at multiple quality levels. The agent reads from the same records the LMS owns, which is why a session can be tied to a learner and a coach without a spreadsheet in the middle.

## What changed

Every coaching session now produces a structured quality record with a score against each criterion, instead of a reviewer's memory of a conversation. Concerns, missing evidence and action points land in the dashboards and escalation queues, so the review feeds the follow-up instead of ending as a document.


## What I would do differently

Build the evaluation set first. A small set of sessions scored by experienced reviewers, before the agent exists, turns "the scores look reasonable" into a number I can improve against. I would also version the rubric from day one: criteria change, and scores produced under two different rubrics should never be compared.

## Stack

Python, Microsoft Graph API, n8n for the scheduled workflows, PostgreSQL for the records and the dashboards, on a VPS I set up and maintain.

## Why the pattern travels

The shape here is not specific to education: a recurring, long, unstructured record; a rubric that already exists in someone's head; a decision that has to be consistent; and a queue that someone has to act on. Call-centre QA, compliance review, clinical note triage and support-ticket triage have the same shape.

---

## What is not in this repository

No client data, no transcripts, no learner or staff records, no source code, and no screenshots of live systems. This is a written account of how the system was designed and why, published by the engineer who built it.

Other case studies from the same work: [the learning management system](learning-management-system.md), [the safeguarding case system](safeguarding-case-management.md), [the Microsoft Graph integration layer](microsoft-graph-integrations.md), [Khalido](khalido.md), [the client progress dashboard](client-progress-dashboard.md) and [the operations workspace](operations-dashboards.md).

**Khaled Ashraf** — [LinkedIn](https://www.linkedin.com/in/khaled-ashraf16) · kkhaledaashraf16@gmail.com
