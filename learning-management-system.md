# A learning management system the college runs its student journey on

**A case study from production work at Kent Business College, part of the Kent Consultancy group.**
Written by Khaled Ashraf, AI Team Lead.

---

## The setting

Kent Business College runs Project Controls courses for learners in the UK and the Gulf. Teaching happens live over Microsoft Teams, with coaches, lecturers and an operations team around it. Learners are enrolled, grouped, taught, assessed and recorded, and every one of those steps produces something a person later needs to find.

## The problem

A student journey has one shape and many owners. Enrolment knows who the learner is, the curriculum knows what they should study, the group decides who teaches them, Teams holds the session, and the recording ends up somewhere else again. Each piece can be correct on its own while the whole thing is wrong, and the person who has to answer "where is this learner now" is left joining files by hand.

Three things break first without a system of record:

- **Access.** Staff and learners need different views of the same records, and a permission that is decided per page instead of per role drifts until someone can see something they should not.
- **The live part.** A session that happened is not the same as a session that is recorded, and a recording that exists is not the same as one a learner on a weak connection can actually watch.
- **The paper trail.** Materials, assessments and progress have to live next to the learner they belong to, or the college cannot answer a question about a learner two months later without a search through drives and inboxes.

## What I built

A web platform that holds the student journey end to end, and the parts around it that make it usable.

- **Enrolment and groups.** A learner is enrolled on a course, placed in a group, and the curriculum follows from there rather than being attached by hand.
- **Curriculum, materials and assessments.** Course content, PDFs and supporting documents sit in the learner's journey, in the order the course runs.
- **Roles, not pages.** Learners, coaches and administrators each see the slice of the system their role allows, and the check happens against the role rather than the screen.
- **Live sessions through Microsoft Teams.** A session is attached to the right cohort, so attendance and the meeting itself are part of the learner's record instead of a link someone pastes into a chat.
- **Recordings and video.** Sessions are stored and served through a video platform at more than one quality level, because a learner on a phone and a learner on a desktop should not need the same file.
- **A communication centre and staff dashboards.** The place staff go to see what is happening, and the place learners go when they need something.
- **Backups.** A system holding learner records without a restore path is a liability, so backups are part of the build and not a later project.

The shape is in the diagram below.

```mermaid
flowchart LR
 A[Learner record: enrolment, group, curriculum] --> B[Materials and assessments]
 A --> C[Live sessions over Microsoft Teams]
 C --> D[Recording processed and stored]
 D --> E[Video delivery at several quality levels]
 B --> F[Role-based views for learner, coach, admin]
 E --> F
 F --> G[Staff dashboards, reports, follow-up]
```

## The parts that mattered

**Permissions are the product.** In a system used by learners and staff, the role model decides what the product is. Getting it into the data model early, as a relationship between a user and what they are allowed to reach, is what makes later features cheap. Deciding it per screen is what makes them expensive.

**The journey is a sequence, not a menu.** A learner should be able to move forward through a course and see what comes next. A pile of links to the same documents is technically the same content and a worse product.

**Video is the expensive part, so keep it separate.** Recording, processing and delivery are three different jobs with three different failure modes. Processing happens once and can be retried; delivery happens every time a learner presses play and has to be cheap.

**Integrations fail in parts.** When a meeting does not appear on a learner's record, nothing crashes. The dashboard simply shows less than the truth, and everyone downstream trusts it. Any sync needs a way to notice what it missed, and a state that says "not synced yet" rather than an empty space that looks like "nothing happened".

**Scheduled full re-reads are a trap.** A job that re-reads the same learner and assessment data on a schedule looks harmless and is not: the work grows with the data, the load lands on the database at a fixed time, and the bill arrives later. Syncing what changed since the last run is the difference between a job that runs for years and one that becomes an incident.

## What changed

The college now has one place where a learner's enrolment, course, group, sessions, materials and progress live, and the staff and learners both work in it. The coaching-quality agent reads from the same records, which is why a session can be tied to a learner and a coach without a spreadsheet in the middle.

## What I would do differently

**Write the role matrix down before the first screen.** A table of who can see and do what, agreed with the people who run the college, would have saved rework later. It is also the document a new developer needs on day one.

**Treat tests as part of the feature.** For a platform where a permission bug is a data-exposure incident, the tests that matter are the boring ones: every role against every page, and the API against the integrations it depends on. I would build that suite alongside the first release instead of after the system was in use.

**Give every integration a visible health state.** Not a log line. A page that says which syncs ran, when, and what they skipped.

## Stack

Python and FastAPI, PostgreSQL for the records, Microsoft Teams through the Graph API for live sessions, Bunny for video storage and delivery at several quality levels, deployed on AWS and managed from the command line. I build the backend and the deployment, and I use AI-assisted tools for parts of the interface, then review and fix what they produce.

## Why the pattern travels

Any organisation that teaches, trains or certifies people has the same three problems: who is enrolled, who is allowed to see what, and where the recording went. The platform is specific to this college. The shape is not.

## What is not in this repository

No learner or staff records, no client data, no source code, and no screenshots of live systems. This is a written account of how the platform was designed and why, published by the engineer who built it.

---

Other case studies from the same work: [the coaching-quality agent](README.md), [the safeguarding case system](safeguarding-case-management.md), [the Microsoft Graph integration layer](microsoft-graph-integrations.md), [Khalido](khalido.md), [the client progress dashboard](client-progress-dashboard.md) and [the operations workspace](operations-dashboards.md).

**Khaled Ashraf** · [LinkedIn](https://www.linkedin.com/in/khaled-ashraf16) · kkhaledaashraf16@gmail.com
