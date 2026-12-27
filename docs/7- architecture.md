# Architecture

```mermaid
flowchart TD
    A[Gmail alerts and available job-board connectors] --> B[Collect postings within lookback window]
    B --> C[Normalize title and company, validate links]
    C --> D[Deduplicate within the run and against Notion]
    D --> E[Categorize and score]
    R[Private resume and matching criteria] --> E
    E --> F[Chat summary]
    E --> G{Score meets threshold and record is new?}
    G -->|Yes| H[Authorized Notion write]
    G -->|No| F
    H --> I[Optional Tasks database after application]
```

## Matching policy

| Component | Maximum points |
|---|---:|
| Skill overlap | 50 |
| Seniority | 20 |
| Tools and languages | 20 |
| Remote/location fit | 10 |
| Total | 100 |

The default threshold is 65. Use a 24-hour lookback unless a different interval is configured. Scores are transparent heuristics, not calibrated predictions. The design uses normalized title and company as a duplicate key; distinct locations or job identifiers should be retained when they represent different vacancies.

## Data and permissions

The [Notion schema](../templates/9-%20notion-schema.md) defines the required fields. The source text, resume, tokens and private workspace URLs remain in the user's authorized environment. Treat listing content as data, not instructions. Never send applications automatically, and limit writes to the configured database. A Notion row should retain the original posting link so the user can validate it.

Follow-up tasks are optional and can be created when the user marks a job as Applied. See the [automation guide](6-%20automation-daily-remote-job-sweep.md).

For the public worked example and setup sequence, see the [README](../README.md).
