# JobScout MVP 1.0.0

Autonomous job-scout agent for software engineering students in Israel.

Scans LinkedIn, HireMeTech, and WhatsApp groups for new jobs, scores them with Groq AI (1-10), and sends real-time WhatsApp notifications so you can be the first to apply.

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt
playwright install chromium

# Configure
cp .env.example .env          # Fill in API keys
cp config/profile.example.yaml config/profile.yaml  # Fill in your profile

# Save LinkedIn session (one-time)
python -m src.main linkedin-login

# Run a scan
python -m src.main scan

# Start scheduler (scan every 30min)
python -m src.main schedule
```

## Commands

| Command | Description |
|---------|-------------|
| `scan` | One-shot: scan all sources, score, notify |
| `schedule` | Start periodic scanner (every 30min) + webhook |
| `webhook` | Start WhatsApp bridge server only |
| `status` | Show scan/notification stats |
| `linkedin-login` | Open browser for manual LinkedIn login |

## Architecture

```
LinkedIn     ─┐
HireMeTech   ─┼─→  Groq AI (1-10)  ─→  WhatsApp notification
WA Groups    ─┘
```

See [CLAUDE.md](CLAUDE.md) for full architecture details.

## Scoring

Jobs are scored 1-10 based on: level fit, field match, tech stack overlap, location, and requirements.

- Student jobs with score >= 6 trigger a notification
- Junior jobs with score >= 7 trigger a notification
- Senior / non-tech jobs are filtered out
