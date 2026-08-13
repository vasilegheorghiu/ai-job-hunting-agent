# Architecture

## System Overview

The AI Job Hunting Agent is built entirely on the Base44 platform as a "Superagent" — a standalone AI agent with its own workspace, tools, and sandbox.

## Components

### 1. Job Scanning Engine
- **Primary**: Apify actors (`kayhermes/linkedin-jobs-scraper`)
- **Fallback**: Web search (jobs.ch, jobup.ch, datacareer.ch)
- **Schedule**: Daily at 7:00 AM CET, weekdays
- **Queries**: "digital marketing", "digital analytics", "AI artificial intelligence" — Zurich, Switzerland

### 2. Matching Algorithm
Multi-factor scoring (0-100):
- Title relevance: 30%
- Skills overlap: 30%
- Location match: 15%
- Seniority alignment: 15%
- Permit friendliness: 10%

### 3. Document Generation Pipeline
Triggered when match score ≥ 75:
- Fetches full job description
- Extracts keywords and requirements
- Generates tailored resume (HTML → PDF)
- Generates cover letter (language-matched)
- Generates project description
- Stores all in database

### 4. Pipeline Tracking
Base44 Entities (MongoDB-backed):
- `JobListing` — All tracked jobs with status, scores, dates
- `CoverLetterDraft` — Generated cover letters
- `PipelineSnapshot` — Weekly pipeline summaries
- `SalaryBenchmark` — Swiss salary reference data
- `LinkedInProfile` — User profile for matching

### 5. Notification System
- Daily digest (7:00 AM CET)
- Hot-lead alerts (match ≥ 85, deadline ≤ 48h)
- Deadline reminders (saved jobs closing soon)
- Follow-up nudges (no response after 10+ business days)
- Weekly summary (Monday 8:00 AM CET)

## Data Flow

```
Apify Scraper → Normalization → Deduplication → Scoring →
  ├─ Score ≥ 75 → Document Generation → Database → Notifications
  ├─ Score ≥ 50 → Database → Daily Digest
  └─ Score < 50 → Dropped
```

## Workflows

### Daily Job Scan (scheduled)
```
Trigger: CRON 0 7 * * 1-5 (7:00 AM CET, weekdays)
Steps:
  1. Run scan-job-boards skill
  2. Sync LinkedIn profile (if connector available)
  3. Search all job boards
  4. Deduplicate against existing records
  5. Score new jobs
  6. Store score ≥ 50 in database
  7. Generate documents for score ≥ 75
  8. Send daily digest
```

### Weekly Pipeline Summary (scheduled)
```
Trigger: CRON 0 8 * * 1 (Monday 8:00 AM CET)
Steps:
  1. Aggregate pipeline data
  2. Create PipelineSnapshot record
  3. Send weekly summary with:
     - Full pipeline breakdown
     - Top opportunities in 'saved' status
     - Application follow-ups needed
     - Market trends observed
```
