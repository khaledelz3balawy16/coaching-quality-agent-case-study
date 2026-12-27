# The integration layer: making Microsoft 365 part of the system, not a place people copy from

**A case study from production work at Kent Business College, part of the Kent Consultancy group.**
Written by Khaled Ashraf, AI Team Lead.

---

## The setting

Kent Business College, and the group around it, runs on Microsoft 365. Teams holds the live sessions, the coaching meetings and the progress reviews. Calendars hold the schedule. SharePoint and OneDrive hold the recordings and the files. Outlook carries the mail. That is where the work actually happens, and the records the business needs are a by-product of it.

So the choice is not whether the systems talk to Microsoft 365. It is whether a person carries the data across by hand, or an integration does.

## The problem

Copying by hand fails quietly. Someone exports a transcript, someone else downloads a recording, a third person retypes a meeting into a dashboard, and by the end of the month two systems disagree about whether a session happened. The failures are not dramatic, they are cumulative.

Four things make this harder than it looks:

- **Some things announce themselves and some do not.** A meeting ending is an event. A transcript becoming available is not, and neither is a file appearing in a folder.
- **Subscriptions expire.** A webhook that stops arriving does not throw an error into anyone's screen. The integration is simply dead, and nobody notices until someone asks why last week is missing.
- **The API changes under you.** A surface that works today can be preview-only, and a version bump can break a working call in a way that looks like a bug in your own code.
- **An integration with too much access is a bigger problem than the one it solves.** A connection that can read every mailbox and every file is a single credential away from being the worst day of the year.

## What I built

One integration approach that the group's systems share, most of them in Kent Business College, instead of a script per project.

- **Scheduled pulls for what does not notify.** Meetings, attendance, transcripts and files are read on a schedule, with the last successful position stored so a run picks up where the previous one stopped.
- **Webhook subscriptions for what does.** Where Microsoft can tell us that something changed, we register a subscription against an HTTPS endpoint and let Microsoft call us, rather than polling and hoping.
- **The recording pipeline.** A Teams recording is picked up, processed and delivered into the learning platform. The processing crops the session to the lecturer and the content, and removes the students' cameras, names and email addresses, so a recorded session can be reused without carrying personal data it does not need.
- **Sessions on the learner's record.** Attendance and meeting records flow into the learning platform, so a progress review appears where the learner and the coach already look instead of in a calendar nobody opens.
- **Mail out.** Escalations and notifications leave through Microsoft 365 from the same integration layer, so a message looks like it came from the college and not from a script.
- **The coaching agent's ingest.** Meetings, attendance and transcripts arrive through the same layer, which is why that agent can tie a session to a learner and a coach without a spreadsheet in the middle.

```mermaid
flowchart LR
 A[Microsoft 365: Teams, calendar, files, mail] -->|Graph API| B[Integration layer]
 B -->|scheduled pull| C[Meetings, attendance, transcripts, files]
 B -->|webhook subscription| D[Change events]
 C --> E[Processing: recordings cropped, personal data removed]
 D --> F[Learning platform records and dashboards]
 E --> F
 F -->|mail and notifications| A
```

## The parts that mattered

**It is a webhook, not a socket.** We register a subscription with Microsoft and give it an HTTPS address of ours. Microsoft sends a POST when something changes. There is no open connection held. That means three obligations: echo the validation token when the subscription is created, renew before it expires, and handle the lifecycle notification that says the subscription is gone. Skip the third and the integration dies silently.

**The API version is a dependency.** One integration started failing on meeting and call events that had worked, and the fix was to call the supported version of the surface rather than the preview one. The lesson is to keep the version in one place, pin it, and treat an upgrade as a change with a test, not a detail.

**Some things the platform will not do for you.** Teams sets recording quality when it records. The API can fetch the recording and process it, and it cannot make a poor source better. Knowing where the platform's limits are before promising a project is most of the value of having done it once.

**Every pull is also the repair path.** A scheduled read covers the data that has no event, and it is also how you catch what the webhook missed. Design the two together and a missed notification costs you an hour, not a week of records.

**Design for the same event arriving twice.** Webhooks repeat, retries happen, and a job that was interrupted runs again. An integration that creates a record per event will eventually create two, and someone has to clean it up by hand.

**One place for credentials, and as little access as the job needs.** A single integration identity, its permissions reviewed against what each flow actually reads, and no copy of the credential in a second script.

## What changed

Sessions, recordings, attendance and mail move without a person exporting a file. The coaching-quality agent and the learning platform read from the same integration instead of each keeping its own script, which means one place to fix and one place to look when something is missing. Recorded sessions can be reused because the processing removes the personal data that reuse would otherwise carry.

## What I would do differently

**Build it as a service, not as a set of scripts.** One process with its own health page: which subscriptions are alive and when they expire, when each pull last ran, what it skipped. Most of the pain in an integration is not the code, it is not knowing whether it is running.

**Write the failure test before the happy path.** Disable the subscription, run the pull twice, deliver the same event twice, and see what the system does. That test tells you more about the integration than the successful run does.

**Log the subscription lifecycle from day one.** Created, renewed, expiring, gone. Those four lines would have answered most of the questions we had to reconstruct from memory.

## Stack

Microsoft Graph for Teams, calendar, files and mail, Python, n8n for the scheduled workflows and webhook handling, PostgreSQL for the records, AWS for the recording processing, and Bunny for video storage and delivery.

## Why the pattern travels

Every organisation on Microsoft 365 has the same gap between where the work happens and where the records live. The parts that carry over are the subscription discipline, the reconciliation pull, and the health page that tells you the integration is alive.

## What is not in this repository

No tenant details, no credentials, no learner or staff records, no transcripts, no recordings, no source code, and no screenshots of live systems. This is a written account of how the integration layer was designed and why, published by the engineer who built it.

---

Other case studies from the same work: [the coaching-quality agent](README.md), [the learning management system](learning-management-system.md), [the safeguarding case system](safeguarding-case-management.md), [Khalido](khalido.md), [the client progress dashboard](client-progress-dashboard.md) and [the operations workspace](operations-dashboards.md).

**Khaled Ashraf** · [LinkedIn](https://www.linkedin.com/in/khaled-ashraf16) · kkhaledaashraf16@gmail.com
