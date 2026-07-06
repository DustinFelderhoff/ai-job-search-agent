# AI Job Search Agent

**An autonomous AI agent system that manages the full job search pipeline.** Built on [Hermes Agent](https://hermes-agent.nousresearch.com) by Nous Research: discovery, research, materials, and application tracking — all running on cron with self-healing capabilities.

I'm a product manager. I built this because the traditional job search process is manual, repetitive, and doesn't get better with repetition. Every job posting requires the same research, the same form-filling, the same mental overhead. So I automated it.

---

## The Problem

A typical job application workflow:

1. Find a posting → manually enter it somewhere
2. Research the company → open 10 tabs, piece together what they do
3. Tailor a resume → remember which template fits which role
4. Write a cover letter → stare at a blank screen
5. Fill out ATS forms → re-type the same basic info for the 50th time
6. Track outcomes → spreadsheet, if you're organized

That's roughly 45 minutes per application, most of it rote work. The cognitive load means you apply to fewer jobs, and the ones you do apply to get worse attention.

---

## The Architecture

```
                    ┌─────────────────────┐
                    │   Discovery Layer   │
                    │  (6 sources, 2x/day)│
                    └────────┬────────────┘
                             │
                    ┌────────▼────────────┐
                    │  Discovery → Kanban │
                    │  Bridge (every 30m) │
                    └────────┬────────────┘
                             │
                    ┌────────▼────────────┐
                    │  Stage A: Materials │
                    │  (every 60m)        │
                    │  Resumes + Cover    │
                    │  Letters            │
                    └────────┬────────────┘
                             │
                    ┌────────▼────────────┐
                    │  Stage B: Q&A       │
                    │  (every 120m)       │
                    │  Extract + Answer   │
                    │  ATS Questions      │
                    └────────┬────────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
             ┌──────▼──────┐  ┌──────▼──────┐
             │  Rescue     │  │  Quality    │
             │  Worker     │  │  Audit      │
             │  (every 60m)│  │ (every 120m)│
             │  Unblocks   │  │ Auto-fixes  │
             │  stuck jobs │  │ duplicates  │
             └─────────────┘  └─────────────┘
```

### What each layer does

**Discovery.** Six sources feed new jobs into the pipeline daily: Tavily AI Search, BuiltInColorado, SearXNG metasearch, Gmail alert ingester, and manual additions. Each job is scored on desire (role fit), fit (company alignment), and chance (timing + connections) so the best leads float to the top automatically.

**Kanban Bridge.** Every 30 minutes, new discovered jobs get promoted to kanban cards on a dedicated board. Each card gets a skill assignment (Stage A → Stage B) that controls what happens next.

**Stage A (Materials).** The first worker builds tailored resumes and cover letters for each job. It picks from 7 category templates (general, AI/ML, growth, platform, consumer, billing, healthcare) matching the role type, then generates a cover letter using stored voice guidelines. Results are written to both the kanban card result and the job database.

**Stage B (Q&A).** The second worker extracts application questions from the job's ATS URL using a stealth Firefox browser (invisible_playwright). It supports Greenhouse, Ashby, Lever, and Workable. For each question, it generates a natural-language answer using DeepSeek V4, drawing from the resume database. Answers are saved per-question so they can be reviewed individually.

**Rescue Worker.** The safety valve. Every 60 minutes, it scans for jobs that got stuck — missing JD files, failed URL navigations, cards with no job_id. It tries two things: first, a free browser visit to the job URL to extract the page content; if that fails, a paid MCP web search to find the correct URL. Jobs behind login walls (Workday, ADP) get flagged as such.

**Quality Audit.** Every 2 hours, it scans for recurring defects: non-PM roles that slipped through (designer titles, marketing roles), duplicate postings from overlapping discovery sources, zombie jobs that got marked "ready" without materials, and answer quality issues (wrong location answers, salary answers below the stated floor). It auto-fixes what it can and logs everything.

---

## Key Design Decisions

### Why kanban over cron chaining

The original pipeline used chained cron jobs: A finishes → B starts → C starts. One failure anywhere in the chain blocked everything downstream. Switching to a kanban board with independent workers means each stage can fail independently. A stuck card doesn't block the other 20 cards waiting behind it. The workers poll the kanban board, not the previous worker's output.

### Why not just use an existing job search tool

Existing tools (Huntr, Teal, Simplify) are built for manual use — they track what you do, they don't do it for you. I wanted something that would keep running when I wasn't looking. The difference is between a CRM and a pipeline. This is a pipeline.

### Why gate enforcement matters

Early on, jobs would skip from "discovered" to "ready to apply" without ever having materials built or questions extracted. A script would set `stage='ready_to_apply'` directly and move on. The `pipeline_gate.py` module enforces prerequisites: before any job advances, it checks that research files exist, materials are built, questions are extracted, and answers are written. If any check fails, the job gets routed to `needs_user_input` instead of silently skipping.

### Why two browser paths

The Rescue Worker tries invisible_playwright first (free, local Firefox) before falling back to MCP web search (paid API credits). Most job pages render fine in a browser — the browser handles JS, redirects, and dynamic content. The paid fallback is only for cases where the URL is dead or wrong and we need to find the correct one via search.

---

## Tech Stack

| Component | Tool |
|-----------|------|
| Agent framework | Hermes Agent (Nous Research) |
| Language | Python 3.11 |
| Database | SQLite (jobs.db + kanban.db) |
| Browser automation | Invisible Playwright (stealth Firefox) |
| Web search (free) | Tavily AI Search API |
| Web search (paid) | z.ai MCP web_search_prime |
| ATS extraction | Custom Playwright scripts |
| Answer generation | DeepSeek V4 |
| Code generation | Claude Code |
| Dashboard | Single-page HTML app (local-only) |
| Deploy | GitHub Pages (HTTPS) |

---

## Outcomes

In its first 30 days of operation:

- **507 jobs** processed through the pipeline
- **49 applications** submitted
- **6 discovery sources** feeding new leads daily
- **~17 new jobs/day** average intake
- **100% self-healing** — the Rescue Worker and Quality Audit run without human intervention
- **Pipeline gate** catches defects before they reach the apply stage

The pipeline runs unattended on a Windows 10 machine. I check results once or twice a day.

---

## What I'd Do Differently

**Better ATS extraction.** The browser-based extraction works for Greenhouse, Ashby, and Lever. Workday and Oracle Cloud portals require logins. A future version could use the Workday API or pre-filled form detection. For now, those jobs get flagged and handled manually.

**Shared job database.** Right now each job is single-user. With a shared DB, you could track applications across multiple pipelines — different role types, different geographies, different search strategies. The architecture supports this already (SQLite → PostgreSQL migration would be minimal).

**Better scoring.** The current scoring model (desire, fit, chance) is hand-tuned. An ML model trained on historic application outcomes would do better at predicting which jobs are worth the time investment.

---

## Running It

This is a personal system, not a product. It runs on my local machine and feeds a private apply-page dashboard. The architecture is documented here for reference — if you're building something similar, the decision log (kanban vs cron, gate enforcement, two-tier browser strategy) may save you some time.

---

*Built by [Dustin Felderhoff](https://github.com/DustinFelderhoff) · Senior Product Manager*

*Built on [Hermes Agent](https://hermes-agent.nousresearch.com) by Nous Research*
