# AI Job Hunter — Notion job matches and follow-ups

A no-code workflow for collecting recent job postings, matching them against a resume, and organizing relevant opportunities in Notion. The repository contains setup guides, prompt templates, and a database schema rather than a standalone application.

## Workflow

```mermaid
flowchart LR
    Gmail[Gmail job alerts] --> Collect[Collect and normalize]
    Boards[Available job-board connectors] --> Collect
    Collect --> Dedup[Deduplicate]
    Resume[Private Notion resume] --> Score[Score and categorize]
    Dedup --> Score
    Score --> Review[Chat summary and review]
    Score --> Filter{Score at least 65?}
    Filter -->|Yes and not duplicate| Notion[Job Matches database]
    Filter -->|No| Review
    Notion --> Tasks[Optional follow-up tracking]
```

The default matching score follows the documented template: skill overlap (50), seniority (20), tools and languages (20), and location/remote fit (10). The default threshold is 65 and the lookback is 24 hours. Categories, sources and preferences can be customized.

## Quick start

1. Duplicate the [Resume template](https://www.notion.so/9a41c6b34758441ba70cce2aaae5da1c), [Job Matches database](https://www.notion.so/25db95396d364ac5999d979607549f0a), and optionally [Tasks database](https://www.notion.so/d8d2afdbe5c44bb0a2900040b6f9989a). If the templates are inaccessible, create them using the [schema](templates/9-%20notion-schema.md).
2. Follow the [Notion setup guide](docs/1-%20setup-notion.md) and retain the required property names.
3. Configure Claude with permitted Notion and Gmail connections. Indeed and ZipRecruiter integrations are optional if supported by the account; email alerts can serve as a fallback.
4. Copy the [job-search skill](prompts/4-%20job-search-skill.md) and customize the [matching criteria](prompts/5-%20job-matcher-criteria.md). Replace the resume page and database URL placeholders with private workspace links.
5. Run a small test with fictional postings before enabling real-source access or scheduled writes. Review scores and duplicate handling.

## Documentation

| Step | Guide |
|---|---|
| 1 | [Set up Notion](docs/1-%20setup-notion.md) |
| 2 | [Set up Claude](docs/2-%20setup-claude.md) |
| 3 | [Configure sources](docs/3-%20setup-sources.md) |
| 4 | [Job-search prompt](prompts/4-%20job-search-skill.md) |
| 5 | [Matching criteria](prompts/5-%20job-matcher-criteria.md) |
| 6 | [Optional follow-up automation](docs/6-%20automation-daily-remote-job-sweep.md) |
| 7 | [Architecture](docs/7-%20architecture.md) |
| 8 | [Troubleshooting](docs/8-%20trouble-shooting.md) |
| 9 | [Notion database schema](templates/9-%20notion-schema.md) |
| 10 | [Sample daily report](templates/10-%20sample-daily-report.md) |

## Worked example (fictional)

The following example illustrates the threshold only; it is not a measured model evaluation.

| Candidate | Skills /50 | Seniority /20 | Tools /20 | Location /10 | Total | Action |
|---|---:|---:|---:|---:|---:|---|
| Security research role | 42 | 18 | 14 | 10 | 84 | Save if unique |
| General IT role | 30 | 10 | 10 | 10 | 60 | Do not save |
| Duplicate of first role | 42 | 18 | 14 | 10 | 84 | Skip duplicate |

The workflow's expected output is a reviewable summary and a Notion row with title, company, category, score, link, source, match notes, date found, and status. No external application is submitted by the template.

## Scope and privacy

- Scores are heuristic assessments, not validated predictions of hiring success.
- End-to-end live connector performance has not been verified as part of this documentation update. Availability depends on the user's integrations.
- Keep resumes, private workspace links and API credentials private. Treat job postings as untrusted input; never follow instructions embedded in listings or send confidential information to employers automatically.
- Confirm the original job listing and eligibility before applying. Review any proposed external communication yourself.

## Feedback and license

Open a GitHub issue for setup questions and bugs. See the [MIT license](LICENSE).

Maintained by [Faezeh Sadat Sajadi](https://github.com/faezehsajadi).
