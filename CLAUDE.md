# CLAUDE.md — JobScout MVP 1.0.0

## What is this project?

JobScout is an autonomous job-hunting **scout** for software engineering students in Israel.
It scans multiple job sources, scores each job with Groq AI (1-10), and sends
real-time WhatsApp notifications for high-scoring matches — so the user can be
**the first to apply manually**.

**This is MVP 1.0.0 — scan + score + notify only. No auto-apply.**

## Pipeline

```
 SCAN                 SCORE                NOTIFY
 ─────                ─────                ──────
 LinkedIn     ─┐                         WhatsApp card
 HireMeTech   ─┼─→  Groq AI  ─→  ─→     with job details,
 WA Groups    ─┘     (1-10)              score breakdown,
                                          and apply link
```

## Scoring Criteria (1-10)

The Groq scorer evaluates each job on:

| Criterion | Weight | Details |
|-----------|--------|---------|
| **Level fit** | High | Student/Intern = best, Junior = good, Senior = reject |
| **Field match** | High | Backend, Full-Stack, Systems, DevOps = top; Frontend, QA = okay; Non-tech = reject |
| **Tech stack overlap** | Medium | C++, Python, Node.js, React, Docker, Linux = strong match |
| **Location** | Medium | Israel preferred; remote OK; abroad = lower score |
| **Requirements** | Medium | 0-1 years / no degree requirement = higher; 3+ years = lower |

**Thresholds:**
- Student-level jobs: notify if score >= 6
- Junior-level jobs: notify if score >= 7
- Senior-level or non-tech: never notify

## Architecture

```
job-scout/
├── CLAUDE.md                 # This file — project blueprint
├── README.md                 # Setup & usage instructions
├── .env.example              # Environment variables template
├── .gitignore                # Standard Python + data ignores
├── requirements.txt          # Python dependencies
│
├── config/
│   ├── profile.example.yaml  # Candidate profile template
│   └── profile.yaml          # Actual profile (gitignored)
│
├── src/
│   ├── __init__.py
│   ├── main.py               # CLI entry: scan, status, schedule, webhook
│   ├── config.py             # Load profile.yaml + .env settings
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── models.py         # SQLAlchemy: Job model (hash, title, company, score, status, timestamps)
│   │   └── database.py       # SQLite engine, session factory, dedup check
│   │
│   ├── scanners/
│   │   ├── __init__.py
│   │   ├── base.py           # BaseScannerclass — abstract scan() -> list[dict]
│   │   ├── linkedin.py       # LinkedIn Playwright scraper (session-based, no password)
│   │   ├── hiremetech.py     # HireMeTech public API scraper
│   │   └── whatsapp.py       # Flask bridge receiving URLs from WA group listener
│   │
│   ├── scoring/
│   │   ├── __init__.py
│   │   └── scorer.py         # Groq AI scoring: score_job(), should_notify(), build_profile_summary()
│   │
│   ├── notifications/
│   │   ├── __init__.py
│   │   └── whatsapp.py       # Twilio WhatsApp: send_notification(), format_job_card()
│   │
│   └── scheduler/
│       ├── __init__.py
│       └── scheduler.py      # APScheduler: periodic scan every 30min, expiry check
│
└── tests/
    ├── __init__.py
    ├── test_scorer.py         # Unit tests for scoring logic
    └── test_database.py       # Unit tests for dedup + DB operations
```

## Module Responsibilities

### `src/main.py` — CLI Entry Point
```
python main.py scan          # Run all scanners → score → notify (one-shot)
python main.py schedule      # Start scheduler (scan every 30min + webhook)
python main.py webhook       # Start WhatsApp bridge server only
python main.py status        # Show stats: total scanned, notified, by source
python main.py linkedin-login # Open browser for manual LinkedIn login
```

### `src/db/models.py` — Job Model
Single table `jobs`:
- `job_hash` (PK) — MD5(company + title + apply_url) for dedup
- `title`, `company`, `location`, `apply_url`, `description`
- `source` — "LinkedIn" | "HireMeTech" | "WhatsApp"
- `score` (1-10), `level` (student/junior/senior), `role_type`
- `role_summary`, `requirements_summary` — Hebrew text from Groq
- `tech_stack_match` — JSON list of matched technologies
- `status` — "new" | "notified" | "expired"
- `created_at`, `notified_at`

### `src/db/database.py` — Database Layer
- `init_db()` — create tables, run migrations
- `get_session()` — context manager for SQLAlchemy sessions
- `is_duplicate(job_hash)` — check if job already exists
- `save_job(job_dict)` — insert new job
- `get_stats()` — return counts by status and source

### `src/scanners/base.py` — Base Scanner
```python
class BaseScanner(ABC):
    @abstractmethod
    async def scan(self) -> list[dict]:
        """Return list of {title, company, location, apply_url, description, source}"""
```

### `src/scanners/linkedin.py` — LinkedIn Scanner
- Uses Playwright with saved session cookies (no credentials stored)
- Searches: "software intern", "backend intern", "fullstack intern", "devops intern"
- Filters: Israel, last 24h, internship level
- Returns job dicts with full descriptions scraped from individual pages

### `src/scanners/hiremetech.py` — HireMeTech Scanner
- Calls hiremetech.com/api/jobs/search public REST API
- Queries: internship + student levels, Israeli jobs
- Paginated — fetches up to 200 results per query

### `src/scanners/whatsapp.py` — WhatsApp Bridge
- Flask server on port 5002
- Receives POST with URLs from whatsapp_group.js Node listener
- Scrapes each URL with Playwright to extract job details
- Feeds into the score → notify pipeline

### `src/scoring/scorer.py` — Groq AI Scorer
- `score_job(job, profile)` — send to Groq llama-3.3-70b-versatile, get JSON response
- `should_notify(score_result)` — apply thresholds (student >= 6, junior >= 7)
- `build_profile_summary(profile)` — format candidate profile for prompt context
- Two prompt variants: standard (HireMeTech) and student-group (LinkedIn/WhatsApp)

### `src/notifications/whatsapp.py` — WhatsApp Notifier
- `send_notification(job)` — send formatted WhatsApp card via Twilio
- `format_job_card(job)` — build Hebrew-friendly notification with score, summary, link
- Rate limiting: max 1 message per 10 seconds to avoid Twilio throttling

### `src/scheduler/scheduler.py` — Periodic Scheduler
- Scan all sources every 30 minutes
- Expiry check: mark jobs older than 7 days as "expired"
- Runs webhook server in parallel thread

## Data Flow

```python
# Core pipeline (runs on scan command or scheduler tick)
async def run_pipeline():
    profile = load_profile()
    all_jobs = []

    # 1. Scan all sources
    for scanner in [LinkedInScanner(), HireMeTechScanner()]:
        jobs = await scanner.scan()
        all_jobs.extend(jobs)

    # 2. Dedup + Score + Notify
    for job in all_jobs:
        if is_duplicate(job["job_hash"]):
            continue
        result = await score_job(job, profile)
        job.update(result)
        save_job(job)
        if should_notify(result):
            send_notification(job)
            mark_as_notified(job["job_hash"])
```

## Environment Variables

```env
# Groq AI (scoring)
GROQ_API_KEY=gsk_...

# Twilio (WhatsApp notifications)
TWILIO_ACCOUNT_SID=AC...
TWILIO_AUTH_TOKEN=...
TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
MY_WHATSAPP_NUMBER=whatsapp:+972...
```

## Tech Stack

- **Python 3.11+**
- **Playwright** — LinkedIn scraping (async)
- **SQLAlchemy** — SQLite ORM
- **Groq API** (via OpenAI SDK) — llama-3.3-70b-versatile for scoring
- **Twilio** — WhatsApp messaging
- **APScheduler** — periodic task scheduling
- **Flask** — WhatsApp bridge webhook
- **Click** — CLI framework
- **Loguru** — structured logging
- **PyYAML** — profile config loading
- **python-dotenv** — .env loading

## Conventions

- All dates in DB are ISO format UTC
- Job hash = `MD5(company + title + apply_url)`
- Sources: `"LinkedIn"`, `"HireMeTech"`, `"WhatsApp"`
- Logs go to `logs/` directory (gitignored)
- LinkedIn session stored in `data/linkedin_session.json` (gitignored)
- Database at `data/jobscout.db` (gitignored)
- All WhatsApp messages include Hebrew text for the user

## Agent Build Plan

Each agent works on independent files. All commits are made as:
```
Author: eladdmti100 <eladdamti100@gmail.com>
```

### Agent 1: Database & Config
**Branch:** `feat/database`
**Files:** `src/config.py`, `src/db/__init__.py`, `src/db/models.py`, `src/db/database.py`, `config/profile.example.yaml`
**Task:** Build the data layer — Job model, SQLite session management, dedup check, stats query, profile loader.

### Agent 2: Scanners
**Branch:** `feat/scanners`
**Files:** `src/scanners/__init__.py`, `src/scanners/base.py`, `src/scanners/linkedin.py`, `src/scanners/hiremetech.py`, `src/scanners/whatsapp.py`
**Task:** Port and simplify the three scanners from the original JobTracker. Remove all apply logic. Each scanner returns `list[dict]` with standard keys.

### Agent 3: Scoring
**Branch:** `feat/scoring`
**Files:** `src/scoring/__init__.py`, `src/scoring/scorer.py`, `tests/test_scorer.py`
**Task:** Port the Groq scoring logic. Two prompt variants (standard + student-group). Include `should_notify()` with thresholds. Unit test with mock Groq responses.

### Agent 4: Notifications
**Branch:** `feat/notifications`
**Files:** `src/notifications/__init__.py`, `src/notifications/whatsapp.py`
**Task:** Port Twilio WhatsApp notifier. Format job cards in Hebrew. Add rate limiting.

### Agent 5: CLI & Scheduler (depends on Agents 1-4)
**Branch:** `feat/cli`
**Files:** `src/__init__.py`, `src/main.py`, `src/scheduler/scheduler.py`, `src/scheduler/__init__.py`
**Task:** Build Click CLI with scan/schedule/webhook/status/linkedin-login commands. Wire up the full pipeline. Build APScheduler loop.

### Final: Integration
**Branch:** `main`
**Task:** Merge all feature branches, add README.md, requirements.txt, .gitignore, .env.example. Tag as `v1.0.0`.
