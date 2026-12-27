# Pipeline architecture

Five stages, in order. Each one exists because the stage before it cannot be trusted on its own.

```mermaid
flowchart LR
    A[Microsoft Teams<br/>meetings, attendance, transcripts] -->|Graph API, scheduled| B[Ingest]
    B --> C[Assemble<br/>one ordered record per session]
    C --> D[Evaluate<br/>score against the written rubric]
    D --> E[Structure<br/>score per criterion, summary,<br/>concerns, actions, risks]
    E --> F[(PostgreSQL)]
    F --> G[Dashboards]
    F --> H[Escalation queues]
    D -. failure .-> I[Surfaced explicitly,<br/>not stored as a good record]
```

## Why each stage exists

| Stage | What breaks without it |
| --- | --- |
| Ingest on a schedule | Coverage depends on someone remembering to export a file. |
| Assemble before analysis | The model scores part of a conversation as if it were the whole. |
| Rubric with pass conditions | Every run invents its own standard, and scores are not comparable. |
| Structured output | Nothing downstream can count, sort or escalate free text. |
| Failures surface explicitly | Bad records are stored silently and the dashboard still looks fine. |

## Data boundary

The pipeline touches learner and staff records inside the organisation. Nothing from those records appears in this repository: no transcripts, no identifiers, no extracted text, no screenshots.
