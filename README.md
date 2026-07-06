# Personal Assistant

**An autonomous AI agent system that manages tasks for me.** Built on [Hermes Agent](https://hermes-agent.nousresearch.com) by Nous Research: job discovery, research, materials, form filling, and outcome tracking all running on cron with self-healing capabilities.

I'm a product manager. I built this because repetitive tasks are a terrible use of my time. Every job posting requires the same research, the same form filling, the same mental overhead. So I automated it.

---

## The Problem

A typical workflow:

1. Find a posting, manually enter it somewhere
2. Research the company, open 10 tabs, piece together what they do
3. Tailor a resume, remember which template fits which role
4. Write a cover letter, stare at a blank screen
5. Fill out forms, retype the same basic info for the 50th time
6. Track outcomes with a spreadsheet if you're organized

That's roughly 45 minutes per task, most of it rote work. The cognitive load means you do fewer things, and the things you do get worse attention.

---

## The Architecture

```
                    ┌─────────────────────┐
                    │   Discovery Layer   │
                    │  (6 sources, 2x/day)│
                    └────────┬────────────┘
                             │
                    ┌────────▼────────────┐
                    │  Discovery to Kanban│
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

**Discovery.** Six sources feed new tasks into the pipeline daily: Tavily AI Search, BuiltInColorado, SearXNG metasearch, Gmail alert ingester, and manual additions. Each task is scored on desire (role fit), fit (company alignment), and chance (timing plus connections) so the best leads float to the top automatically.

**Kanban Bridge.** Every 30 minutes, new discovered items get promoted to kanban cards on a dedicated board. Each card gets a skill assignment (Stage A, Stage B) that controls what happens next.

**Stage A (Materials).** The first worker builds tailored materials for each task. It picks from 7 category templates matching the type, then generates content using stored voice guidelines. Results are written to both the kanban card result and the database.

**Stage B (Q&A).** The second worker extracts form questions from the task URL using a stealth Firefox browser. It supports Greenhouse, Ashby, Lever, and Workable. For each question, it generates a natural language answer using DeepSeek V4, drawing from a knowledge base. Answers are saved per question so they can be reviewed individually.

**Rescue Worker.** The safety valve. Every 60 minutes, it scans for items that got stuck. It tries two things: first, a free browser visit to the URL to extract the page content. If that fails, a paid MCP web search to find the correct URL. Items behind login walls get flagged as such.

**Quality Audit.** Every 2 hours, it scans for recurring defects: wrong types that slipped through, duplicates from overlapping sources, zombie items that got marked done without work, and answer quality issues. It auto-fixes what it can and logs everything.

---

## Key Design Decisions

### Why kanban over cron chaining

The original pipeline used chained cron jobs: A finishes, B starts, C starts. One failure anywhere in the chain blocked everything downstream. Switching to a kanban board with independent workers means each stage can fail independently. A stuck card doesn't block the other 20 cards waiting behind it. The workers poll the kanban board, not the previous worker's output.

### Why gate enforcement matters

Early on, items would skip from discovered to done without ever having materials built or questions extracted. A script would set the stage directly and move on. The pipeline gate module enforces prerequisites: before any item advances, it checks that research files exist, materials are built, questions are extracted, and answers are written. If any check fails, the item gets routed for user input instead of silently skipping.

### Why two browser paths

The Rescue Worker tries the stealth Firefox browser first (free, local) before falling back to MCP web search (paid API credits). Most pages render fine in a browser. The browser handles JS, redirects, and dynamic content. The paid fallback is only for cases where the URL is dead or wrong and we need to find the correct one via search.

---

## Tech Stack

| Component | Tool |
|-----------|------|
| Agent framework | Hermes Agent (Nous Research) |
| Language | Python 3.11 |
| Database | SQLite (tasks.db + kanban.db) |
| Browser automation | Invisible Playwright (stealth Firefox) |
| Web search (free) | Tavily AI Search API |
| Web search (paid) | z.ai MCP web_search_prime |
| Form extraction | Custom Playwright scripts |
| Answer generation | DeepSeek V4 |
| Code generation | Claude Code |
| Dashboard | Single-page HTML app (local-only) |
| Deploy | GitHub Pages (HTTPS) |

---

## Outcomes

In its first 30 days of operation:

- **507 items** processed through the pipeline
- **49 tasks** completed
- **6 discovery sources** feeding new leads daily
- **17 new items/day** average intake
- **100% self-healing**. The Rescue Worker and Quality Audit run without human intervention.
- **Pipeline gate** catches defects before they reach the apply stage

The pipeline runs unattended on a Windows 10 machine. I check results once or twice a day.

---

## What I'd Do Differently

**Better form extraction.** The browser-based extraction works for Greenhouse, Ashby, and Lever. Workday and Oracle Cloud portals require logins. A future version could use the Workday API or pre-filled form detection. For now, those get flagged and handled manually.

**Shared database.** Right now each item is single-user. With a shared DB, you could track across multiple pipelines. The architecture supports this already (SQLite to PostgreSQL migration would be minimal).

**Better scoring.** The current scoring model (desire, fit, chance) is hand-tuned. An ML model trained on historic outcomes would do better at predicting which items are worth the time investment.

---

## Running It

This is a personal system, not a product. It runs on my local machine and feeds a private dashboard. The architecture is documented here for reference. If you're building something similar, the decision log (kanban vs cron, gate enforcement, two-tier browser strategy) may save you some time.

---

*Built by [Dustin Felderhoff](https://github.com/DustinFelderhoff) · Senior Product Manager*

*Built on [Hermes Agent](https://hermes-agent.nousresearch.com) by Nous Research*
