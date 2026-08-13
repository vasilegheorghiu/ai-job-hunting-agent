# Setup Guide

## Prerequisites

1. A [Base44](https://base44.com) account
2. An [Apify](https://apify.com) account (free tier works)
3. A LinkedIn account (for job scraping)

## Step 1: Create the Superagent

1. Go to Base44 and create a new Superagent
2. Configure the agent's identity and soul (see `README.md`)

## Step 2: Set Up Entity Schemas

Create the following entities in the Base44 backend:

- `JobListing` — See `schemas/JobListing.json`
- `CoverLetterDraft` — See `schemas/CoverLetterDraft.json`
- `PipelineSnapshot` — See `schemas/PipelineSnapshot.json`
- `SalaryBenchmark` — See `schemas/SalaryBenchmark.json`
- `LinkedInProfile` — See `schemas/LinkedInProfile.json`

## Step 3: Configure Apify

1. Create an Apify account
2. Use the `kayhermes/linkedin-jobs-scraper` actor (free)
3. Set search queries: "digital marketing", "digital analytics", "AI"
4. Set location: Zurich, Switzerland
5. Deploy a backend function to call the Apify API and normalize results

## Step 4: Set Up Workflows

### Daily Scan
- Schedule: `0 7 * * 1-5` (7:00 AM CET, weekdays)
- Steps: Run scan skill → sync profile → search → score → store → generate docs → digest

### Weekly Summary
- Schedule: `0 8 * * 1` (Monday 8:00 AM CET)
- Steps: Aggregate → snapshot → notify

## Step 5: Connect Notifications (Optional)

1. Connect WhatsApp via Base44 channel connections
2. Configure escalation rules (see project rules)
3. Test with a sample hot-lead alert

## Step 6: Load Salary Benchmarks

Seed the `SalaryBenchmark` entity with Swiss market data:
- Digital Analytics: 80-150k CHF
- Digital Marketing: 75-140k CHF
- AI/ML: 90-180k CHF
