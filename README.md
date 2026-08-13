# 🤖 AI Job Hunting Agent

An autonomous AI agent built on [Base44](https://base44.com) that scans Swiss job boards daily, scores job relevance against a professional profile, and auto-generates tailored application documents (resume, cover letter, project description).

## 🎯 What It Does

This agent automates the entire job-hunting pipeline:

1. **Scan** — Daily automated scans of jobs.ch, jobup.ch, LinkedIn Jobs, and datacareer.ch using Apify actors for robust web scraping
2. **Match** — Scores each job (0–100) against a professional profile using keyword alignment, skills overlap, location, and seniority matching
3. **Generate** — Auto-creates tailored resumes, cover letters, and project descriptions for jobs scoring 75+ using LLM-powered content generation
4. **Track** — Maintains a full application pipeline in a database (new → saved → applied → interview → offer)
5. **Notify** — Sends daily digests and hot-lead alerts via WhatsApp escalation

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    DAILY JOB SCAN                         │
│                   (7:00 AM CET)                           │
└──────────────┬──────────────────────────────────────────┘
               │
               ▼
┌──────────────────────┐    ┌──────────────────────┐
│   APIFY ACTORS       │    │   WEB SEARCH FALLBACK │
│  (LinkedIn scraper)  │    │  (jobs.ch, jobup.ch)  │
└──────────┬───────────┘    └──────────┬───────────┘
           │                           │
           └───────────┬───────────────┘
                       ▼
              ┌────────────────┐
              │  DEDUPLICATION  │
              │  & NORMALIZATION│
              └───────┬────────┘
                      ▼
              ┌────────────────┐
              │   MATCH ENGINE  │
              │  (0-100 scoring)│
              └───────┬────────┘
                      ▼
              ┌────────────────┐              ┌─────────────────┐
              │  SCORE >= 75?  │──── YES ────▶│  DOCUMENT GEN   │
              │  SCORE >= 50?  │──── YES ────▶│  (DB INCLUSION)  │
              └───────┬────────┘              └────────┬────────┘
                      │ NO (score < 50)                │
                      ▼                                ▼
                 ┌─────────┐              ┌───────────────────┐
                 │ DROPPED │              │ • Tailored Resume │
                 └─────────┘              │ • Cover Letter    │
                                          │ • Project Desc    │
                                          └────────┬──────────┘
                                                   ▼
                                          ┌───────────────────┐
                                          │  PIPELINE TRACKING │
                                          │  (Base44 Database) │
                                          └────────┬──────────┘
                                                   ▼
                                          ┌───────────────────┐
                                          │  NOTIFICATIONS    │
                                          │  (Daily Digest +  │
                                          │   Hot Lead Alerts)│
                                          └───────────────────┘
```

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **AI Agent Platform** | Base44 (Superagent) |
| **Web Scraping** | Apify (LinkedIn Jobs Scraper actors) |
| **Data Storage** | Base44 Entities (MongoDB-backed) |
| **Content Generation** | LLM-powered (Claude/GPT) |
| **Scheduling** | Base44 Workflows (CRON-based) |
| **Notifications** | WhatsApp escalation channel |
| **Profile Matching** | Custom scoring algorithm (keyword + skills + location + seniority) |

## 📊 Pipeline Stages

```
NEW → SAVED → APPLIED → INTERVIEW → OFFER
                   ↓
              REJECTED (tracked)
```

### Scoring Thresholds
- **Score ≥ 75** → Triggers automated document generation (resume + cover letter + project description)
- **Score ≥ 50** → Job stored in database for tracking
- **Score < 50** → Dropped (not relevant)

## 📈 Results (as of Aug 2026)

- **79+ jobs** scanned and tracked across 4 Swiss job boards
- **5 application packages** generated (resume + cover letter + project description)
- **5 jobs** formally applied to
- **Daily scans** running automatically since July 2026
- **6 job categories** covered: Digital Analytics, Digital Marketing, AI Strategy, Performance Marketing, SEO, Growth Marketing

## 🔧 Key Features

### Automated Job Scanning
- Daily scans at 7:00 AM CET (weekdays)
- Sources: LinkedIn, jobs.ch, jobup.ch, datacareer.ch
- Apify integration for scalable LinkedIn scraping
- Automatic deduplication against existing database records

### Intelligent Matching
- Multi-factor scoring: title relevance (30%), skills overlap (30%), location (15%), seniority (15%), permit friendliness (10%)
- Permit awareness (Swiss B permit compatibility check)
- Language requirement matching

### Document Generation
- LLM-powered resume tailoring with keyword alignment from job descriptions
- Cover letters in English or German (based on job posting language)
- Project descriptions highlighting relevant experience
- All documents stored in database for interview consistency

### Pipeline Management
- Full CRUD entity tracking (JobListing, CoverLetterDraft, PipelineSnapshot, SalaryBenchmark, LinkedInProfile)
- Weekly pipeline summary every Monday at 8:00 AM CET
- Follow-up reminders for applications with no response after 10+ business days

## 🚀 Getting Started

This agent runs on the [Base44](https://base44.com) platform. To replicate:

1. Create a Base44 Superagent
2. Set up the entity schemas (see `schemas/` directory)
3. Configure Apify actors for LinkedIn job scraping
4. Set up daily scan workflow (CRON 7:00 AM CET)
5. Configure WhatsApp escalation for hot-lead notifications

See the [`docs/`](docs/) directory for detailed setup instructions.

## 📁 Repository Structure

```
ai-job-hunting-agent/
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── MATCHING_ALGORITHM.md
│   └── SETUP_GUIDE.md
├── schemas/
│   ├── JobListing.json
│   ├── CoverLetterDraft.json
│   ├── PipelineSnapshot.json
│   ├── SalaryBenchmark.json
│   └── LinkedInProfile.json
└── examples/
    ├── daily-digest-example.md
    └── sample-tailored-resume.md
```

## ⚠️ Disclaimer

This project is for personal job-hunting use. LinkedIn scraping is done via Apify's managed actors with proxy rotation. The agent does not auto-submit applications — all applications require explicit human confirmation before submission.

## 📝 License

MIT License — feel free to use this as inspiration for your own AI-powered job search.

---

Built with ❤️ on [Base44](https://base44.com)
