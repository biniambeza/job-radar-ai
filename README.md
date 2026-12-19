# 🎯 JobRadar AI

**Automated job aggregation, deduplication, AI resume matching, and Telegram alert pipeline.**

JobRadar AI takes raw, unstructured job posts, filters out noise and spam, deduplicates cross-posted listings, scores each role against your personal `resume.md` using the **Google Gemini API** (with an automatic offline heuristic fallback), persists qualified matches in **Neon Serverless PostgreSQL** (or local SQLite), and sends rich **Telegram** push alerts with interactive save/dismiss buttons via **Aiogram 3**.

---

## Project Status

| Phase | Component | Status |
| --- | --- | --- |
| **Phase 1** | Configuration & environment normalization (`config.py`) | Implemented |
| **Phase 2** | SQLAlchemy models, Neon PostgreSQL pooling, resume loader & DB verifier | Implemented |
| **Phase 3** | Real-time Telegram channel listener (`Telethon` MTProto) | Planned |
| **Phase 4** | Gemini structured matcher, heuristic fallback, 3-layer deduplicator & pipeline | Implemented |
| **Phase 5** | Aiogram Telegram alert bot, interactive commands & inline buttons | Implemented |
| **Phase 6** | FastAPI entry point (`main.py`) & scheduled LinkedIn scraper (`JobSpy` + `APScheduler`) | Planned |
| **Phase 7** | React + TypeScript + Tailwind dashboard & tailored cover letter generator | Planned |

> **Note:** There is no `backend/app/main.py` API server, `scrapers/` worker, or `frontend/` directory yet. Today, the backend core runs directly as Python modules and verification scripts under `backend/`.

---

## Features

### Implemented
- **Fast Pre-Filtering:** Rejects short messages (< 40 chars), spam keywords (crypto airdrops, casinos, betting, etc.), and posts with fewer than two job-indicator keywords before touching the database or Gemini API.
- **3-Layer Deduplication:** Prevents duplicate processing across channels using:
  1. SHA-256 **content hashing** on normalized text (lowercased, punctuation stripped, whitespace collapsed).
  2. **URL normalization** (lowercased scheme/host, stripped trailing slashes, fragments, and tracking params like `utm_*`, `ref`, `fbclid`, `gclid`, `igshid`, `mc_cid`, `mc_eid`).
  3. **Composite key** (`company_slug:title_slug`) matching within a configurable sliding lookback window (default: 14 days).
- **Gemini AI Resume Scoring:** Uses `google-genai` with Pydantic JSON schema enforcement (`JobMatchResult`) at `temperature=0.1` to compare each post against `backend/app/data/resume.md`, returning a `0–100` match score, matching/missing skills, summary, location type, and apply contact.
- **Offline Heuristic Fallback:** Automatically falls back to keyword-based matching and regex link/contact extraction if `GEMINI_API_KEY` is missing, still set to a `your_*` placeholder, or if the Gemini API call fails.
- **Neon Serverless PostgreSQL & SQLite Support:** Automatically normalizes legacy `postgres://` URLs, appends `sslmode=require` for `neon.tech` hosts, enables `pool_pre_ping`, configures connection pooling (`pool_size=5`, `max_overflow=10`, `pool_recycle=300`), and falls back to `sqlite:///./jobradar.db` when `DATABASE_URL` is unset.
- **Aiogram 3 Telegram Alert Bot:** Sends HTML-formatted job cards with match-tier badges and inline buttons (`Direct Apply`, `Save Job`, `Dismiss`), plus `/start`, `/status`, and `/recent` commands. Runs in **simulation mode** (logging instead of sending) when bot credentials are unconfigured or placeholders.
- **In-Memory Resume Loader:** Loads and caches `backend/app/data/resume.md` with UTF-8 decoding, `reload_resume()` support, and a safe minimal fallback if missing.

### Planned
- **Real-Time Telegram Listener (`Telethon`):** Monitor public/private job channels via MTProto and feed messages into `process_job_pipeline`.
- **Scheduled LinkedIn Scraper (`python-jobspy` + `APScheduler`):** Periodically pull remote and local roles using `LINKEDIN_*` settings.
- **FastAPI Backend (`backend/app/main.py`):** Expose REST endpoints for the dashboard and coordinate background listener, scheduler, and bot polling lifecycle.
- **Web Dashboard (`frontend/`):** React (Vite) + TypeScript + Tailwind UI for browsing medium-match roles, tracking application stages, and generating tailored cover letters.

---

## Architecture & Ingestion Pipeline

```text
[Planned: Telethon Channel Listener]     [Planned: JobSpy LinkedIn Cron]
                 \                                     /
                  v                                   v
            +-----------------------------------------------+
            |         process_job_pipeline()                |
            |  backend/app/services/pipeline.py             |
            +-----------------------------------------------+
               | 1. fast_pre_filter() (length, spam, >= 2 keywords)
               | 2. check_is_duplicate() (content hash & URL)
               | 3. evaluate_job_post() (Gemini API <-> resume.md,
               |    or heuristic fallback)
               | 4. Drop if is_relevant_sector == False
               | 5. check_is_duplicate() (company:title, 14-day window)
               | 6. Drop if match_score < SAVE_TO_DB_THRESHOLD (50)
               v
            +-----------------------------------------------+
            |  7. PostgreSQL (Neon) / SQLite                |
            |     Save to `jobs` (status="NEW")             |
            |     Record fingerprint in `job_hashes`        |
            +-----------------------+-----------------------+
                                    |
               8. match_score >= INSTANT_ALERT_THRESHOLD (75)?
                      |                            |
                     Yes                           No (50–74)
                      v                            v
            +-------------------+       Saved quietly for later
            | Aiogram Bot Alert |       review (`/recent` or
            | (HTML + Buttons)  |       future React Dashboard)
            +-------------------+
```

### Pipeline Return Statuses

| Status | Meaning | Example `reason` |
| --- | --- | --- |
| `filtered` | Rejected before DB/AI checks | `failed_pre_filter_keywords` |
| `duplicate` | Caught by deduplicator (before or after AI extraction) | `duplicate_content_hash`, `duplicate_url`, `duplicate_composite_key` |
| `discarded` | Non-tech role or score below `SAVE_TO_DB_THRESHOLD` | `irrelevant_sector`, `score_below_threshold (<score> < <threshold>)` |
| `saved` | Persisted to `jobs` and fingerprinted in `job_hashes` | Includes `job_id`, `match_score`, `should_alert`, skills, summary, and links |

---

## Tech Stack

| Layer | Technology | Status |
| --- | --- | --- |
| **Language & Config** | Python 3.11+, `pydantic` v2, `pydantic-settings`, `python-dotenv` | Active |
| **Database & ORM** | SQLAlchemy 2.x, Neon Serverless PostgreSQL (`psycopg2-binary` / `psycopg`), SQLite fallback | Active |
| **AI / LLM** | Google Gemini API via `google-genai` (default: `gemini-2.5-flash`) | Active |
| **Telegram Bot** | `aiogram` 3.x (HTML cards, commands, inline callbacks) | Active |
| **Testing** | `pytest` (plus standalone `if __name__ == "__main__"` runners) | Active |
| **API Server** | `fastapi`, `uvicorn[standard]`, `httpx` | Installed in `requirements.txt`, not yet wired |
| **Ingestion Workers** | `telethon`, `python-jobspy`, `apscheduler` | Installed in `requirements.txt`, not yet implemented |
| **Frontend** | React (Vite), TypeScript, Tailwind CSS | Planned (not yet created) |

---

## Project Structure

```text
job-radar-ai/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── config.py                 # Pydantic settings & URL/list normalization
│   │   ├── database.py               # SQLAlchemy engine, pooling, SessionLocal, init_db
│   │   ├── models.py                 # ORM models: Job (`jobs`) and JobHash (`job_hashes`)
│   │   ├── data/
│   │   │   └── resume.md             # Candidate resume, target roles & deal breakers
│   │   ├── scrapers/
│   │   │   └── __init__.py           # Placeholder for Telethon & JobSpy scrapers
│   │   └── services/
│   │       ├── __init__.py
│   │       ├── ai_matcher.py         # Gemini structured matcher + heuristic fallback
│   │       ├── deduplicator.py       # URL norm, SHA-256 hash & composite-key checks
│   │       ├── notifier.py           # Aiogram bot, HTML card builder & callbacks
│   │       ├── pipeline.py           # Pre-filter & 8-step ingestion orchestrator
│   │       └── resume_loader.py      # Cached reader for resume.md
│   ├── tests/
│   │   ├── test_phase1_2.py          # Config, resume loader & DB CRUD tests
│   │   ├── test_phase4.py            # Dedup helpers, pre-filter & pipeline tests
│   │   └── test_phase5.py            # Bot card formatting, alert & dispatcher tests
│   ├── .env.example                  # Environment variable template
│   ├── .gitignore                    # Ignores .neon and .env.local
│   ├── requirements.txt              # Python dependencies
│   └── test_db_connection.py         # CLI database connectivity & table verifier
├── .agents/skills/neon*/             # Installed Neon agent skills (see skills-lock.json)
├── skills-lock.json                  # Lockfile for agent skills (`neondatabase/agent-skills`)
├── .gitignore
└── README.md
```

---

## Database Schema

Tables are created automatically by `init_db()` (`Base.metadata.create_all`).

### `jobs` (`Job`)
Stores structured, scored job opportunities and application tracking state.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `Integer` | Primary key, autoincrement, indexed |
| `external_id` | `String(255)` | Nullable, indexed (e.g., source message ID) |
| `title` | `String(255)` | Not null |
| `company` | `String(255)` | Nullable |
| `location` | `String(255)` | Nullable |
| `location_type` | `String(50)` | Default `"Remote"` (`Remote`, `Hybrid`, `Onsite`) |
| `source` | `String(100)` | Not null (e.g., `Telegram (@channel)`, `LinkedIn`) |
| `source_url` | `String(1024)` | Nullable |
| `apply_link` | `String(1024)` | Nullable (falls back to `source_url` if extraction is empty) |
| `raw_text` | `Text` | Not null |
| `summary` | `Text` | Nullable |
| `match_score` | `Integer` | Default `0`, indexed (`0–100`) |
| `matching_skills` | `JSON` | List of strings (default `[]`) |
| `missing_skills` | `JSON` | List of strings (default `[]`) |
| `status` | `String(50)` | Default `"NEW"`, indexed (`NEW`, `SAVED`, `APPLIED`, `INTERVIEWING`, `REJECTED`, `ARCHIVED`) |
| `created_at` | `DateTime` | Default UTC now, indexed |
| `updated_at` | `DateTime` | Auto-updated UTC timestamp |

### `job_hashes` (`JobHash`)
Stores deduplication fingerprints for saved jobs.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `Integer` | Primary key, autoincrement, indexed |
| `content_hash` | `String(64)` | Unique, indexed SHA-256 hex digest |
| `composite_key` | `String(255)` | Indexed `company_slug:title_slug` |
| `url_normalized` | `String(1024)` | Nullable, indexed cleaned URL |
| `created_at` | `DateTime` | Default UTC now; composite index `idx_composite_created(composite_key, created_at)` |

---

## AI Matching & Thresholds

`evaluate_job_post()` asks Gemini for JSON strictly validated against `JobMatchResult`:

```json
{
  "is_relevant_sector": true,
  "job_title": "Full-Stack Developer",
  "company": "NexaTech Labs",
  "location": "Worldwide",
  "location_type": "Remote",
  "match_score": 91,
  "matching_skills": ["Python", "FastAPI", "React", "TypeScript", "PostgreSQL"],
  "missing_skills": ["Kubernetes"],
  "summary": "Building modern web applications, REST APIs, and AI integrations in a remote team.",
  "apply_link_or_contact": "careers@nexatech.io"
}
```

### Scoring Rubric & Routing Rules

| Score Range | Rubric Meaning | Action | Alert Badge |
| --- | --- | --- | --- |
| `90–100` | Top-tier match on core skills & seniority | Saved to DB + instant Telegram alert | `🔥 TOP MATCH` |
| `75–89` | Strong match (70%+ requirements met) | Saved to DB + instant Telegram alert | `🎯 HIGH MATCH` |
| `50–74` | Moderate/partial match, adjacent stack | Saved quietly to DB (`status="NEW"`) | `✨ POTENTIAL MATCH` (if viewed via `/recent`) |
| `< 50` | Poor match, non-tech, or deal-breaker hit | Discarded (not persisted) | — |

Thresholds are configurable via `INSTANT_ALERT_THRESHOLD` (default `75`) and `SAVE_TO_DB_THRESHOLD` (default `50`).

---

## Telegram Bot Interface

Defined in `backend/app/services/notifier.py`:

| Command / Button | Behavior |
| --- | --- |
| `/start` | Sends welcome message, active `INSTANT_ALERT_THRESHOLD`, and command list |
| `/status` | Queries DB counts for total parsed, high matches, `SAVED`, and `APPLIED` jobs |
| `/recent` | Returns formatted HTML cards for the top 3 jobs ordered by `match_score` descending |
| `🚀 Direct Apply` | URL button added when `apply_link` starts with `http://`, `https://`, or `t.me/` |
| `💾 Save Job` (`job_save:<id>`) | Sets `Job.status = "SAVED"` and removes the card's inline buttons |
| `❌ Dismiss` (`job_dismiss:<id>`) | Sets `Job.status = "ARCHIVED"` and removes the card's inline buttons |

> **Simulation Mode:** If `TG_BOT_TOKEN` is empty or starts with `123456:`, or `TG_USER_CHAT_ID` is `0`/unset, `send_job_alert()` logs `[SIMULATED ALERT]` and returns `False` without making network requests.

---

## Setup & Configuration

### Prerequisites
- **Python 3.11+**
- **Database:** A [Neon](https://console.neon.tech) pooled PostgreSQL connection string (recommended), any PostgreSQL instance, or local SQLite (default fallback)
- **Gemini API Key:** From [Google AI Studio](https://aistudio.google.com/) (optional for offline testing — falls back to heuristic matcher)
- **Telegram Bot Credentials:** Bot token from [@BotFather](https://t.me/BotFather) and numeric chat ID from [@userinfobot](https://t.me/userinfobot) (optional for offline testing — runs in simulation mode)
- **Telegram MTProto API (`TG_API_ID` / `TG_API_HASH`):** From [my.telegram.org](https://my.telegram.org) (only needed once the planned Phase 3 Telethon listener is added)

### Installation

```bash
git clone https://github.com/biniambeza/job-radar-ai.git
cd job-radar-ai/backend

python -m venv venv
# Windows (PowerShell):
venv\Scripts\Activate.ps1
# Windows (cmd):
venv\Scripts\activate.bat
# macOS / Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### Environment Configuration

Copy `backend/.env.example` to `backend/.env` and fill in your values (`config.py` loads `backend/.env.local` and `backend/.env`):

```powershell
# Windows (PowerShell)
Copy-Item .env.example .env
```

```bash
# macOS / Linux
cp .env.example .env
```

| Variable | Default | Description |
| --- | --- | --- |
| `APP_NAME` | `"JobRadar AI"` | Application name |
| `APP_VERSION` | `"1.0.0"` | Application version |
| `DEBUG` | `false` | Debug flag |
| `DATABASE_URL` | `sqlite:///./jobradar.db` | PostgreSQL/Neon or SQLite URL. `postgres://` is normalized to `postgresql://`; `sslmode=require` is appended automatically for `neon.tech` hosts. |
| `GEMINI_API_KEY` | `""` | Google Gemini API key (empty or `your_*` triggers heuristic fallback) |
| `GEMINI_MODEL` | `"gemini-2.5-flash"` | Gemini model ID used by `ai_matcher.py` |
| `TG_BOT_TOKEN` | `""` | Aiogram bot token (empty or `123456:*` triggers simulation mode) |
| `TG_USER_CHAT_ID` | `0` | Destination Telegram user chat ID for push alerts |
| `INSTANT_ALERT_THRESHOLD` | `75` | Minimum score (`0–100`) to trigger an instant Telegram push alert |
| `SAVE_TO_DB_THRESHOLD` | `50` | Minimum score (`0–100`) to save a job in the database |
| `RESUME_PATH` | `backend/app/data/resume.md` | Path to Markdown resume/profile used in AI prompts |
| `TG_API_ID` | `0` | Reserved for planned Phase 3 Telethon listener |
| `TG_API_HASH` | `""` | Reserved for planned Phase 3 Telethon listener |
| `TG_PHONE_NUMBER` | `""` | Reserved for planned Phase 3 Telethon listener |
| `TG_TARGET_CHANNELS` | `freelance_ethiopia,habeshajobs,remote_dev_jobs` | Comma-separated channels (parsed to `List[str]`); reserved for Phase 3 |
| `LINKEDIN_SCRAPE_INTERVAL_HOURS` | `6` | Reserved for planned Phase 6 LinkedIn scraper |
| `LINKEDIN_SEARCH_TERMS` | `Software Engineer,Full Stack Developer,Backend Developer` | Comma-separated search terms (parsed to `List[str]`); reserved for Phase 6 |
| `LINKEDIN_LOCATION` | `"Remote"` | Reserved for planned Phase 6 LinkedIn scraper |

### Personalize Your Resume

Edit `backend/app/data/resume.md` with your target roles, location preferences, skills, experience, education, and deal breakers. Note that `resume_loader.py` caches the file in memory; call `reload_resume()` or restart the process after edits.

---

## Usage & Verification

Run commands from the `backend/` directory with your virtual environment activated:

### 1. Verify Database Connectivity & Create Tables
```bash
python test_db_connection.py
```
Redacts any password in `DATABASE_URL`, verifies connectivity (`SELECT 1`), creates/checks the `jobs` and `job_hashes` tables, and lists existing tables.

### 2. Run Verification Tests
```bash
python tests/test_phase1_2.py
python tests/test_phase4.py
python tests/test_phase5.py
```
Or run all of them with `pytest`:
```bash
pytest
```

> **Note:** `test_phase1_2.py` and `test_phase4.py` write sample records to whichever database `DATABASE_URL` points to and clean them up afterward. `test_phase4.py` will also call the Gemini API (and trigger a Telegram alert if `should_alert` is true) when real credentials are configured; otherwise it runs with the heuristic fallback and simulation mode.

### 3. Call the Pipeline Directly
Until `backend/app/main.py` and the scrapers are implemented, you can invoke the ingestion pipeline from Python (run from `backend/`):

```python
from app.database import SessionLocal, init_db
from app.services.pipeline import process_job_pipeline

init_db()
db = SessionLocal()
try:
    result = process_job_pipeline(
        db=db,
        raw_text="Hiring Senior Python & React Developer (Remote). FastAPI, PostgreSQL. Apply at https://example.com/jobs/1",
        source="Manual Test",
        source_url="https://example.com/jobs/1?utm_source=test",
        external_id="manual_001",
    )
    print(result)
finally:
    db.close()
```

---

## Implementation Notes & Known Limitations

- **Deduplication scope:** `record_job_hash()` is called only after a job is saved (score >= `SAVE_TO_DB_THRESHOLD` and relevant sector). Low-score or irrelevant posts are not fingerprinted in `job_hashes`, so repeated identical low-score posts will be re-evaluated.
- **Telegram card formatting:** `format_job_card_html()` uses `ParseMode.HTML` without HTML-escaping dynamic fields (`title`, `company`, `summary`, skills). Untrusted job post text containing `<`, `>`, or `&` should be escaped before production deployment.
- **Apply link button:** The `🚀 Direct Apply` inline button is rendered only for `http://`, `https://`, or `t.me/` URLs; extracted email addresses or bare `@handles` appear in the saved `apply_link` field but not as inline URL buttons.
- **Bot `/status` text:** Currently reports `"Neon Serverless PostgreSQL (Online ✅)"` statically regardless of whether `DATABASE_URL` uses SQLite or PostgreSQL.
- **Alert dispatch:** Inside a running asyncio loop, `_dispatch_alert_safely()` schedules `send_job_alert()` via fire-and-forget `loop.create_task(...)`; outside a loop, it blocks with `asyncio.run(...)`.
- **Secrets safety:** `.env`, `backend/.env`, `*.local`, `.neon/`, `*.session`, `*.session-journal`, and `*.db` are gitignored. Never commit credentials, Telegram sessions, or local database files.

---

## Roadmap

- [x] **Phase 1:** Project architecture & Pydantic settings (`backend/app/config.py`)
- [x] **Phase 2:** Database models, Neon PostgreSQL pooling, resume loader & DB verifier
- [ ] **Phase 3:** Telethon real-time channel listener (`backend/app/scrapers/telegram_listener.py`)
- [x] **Phase 4:** Gemini AI structured matcher (with heuristic fallback), 3-layer deduplication & ingestion pipeline
- [x] **Phase 5:** Aiogram Telegram push alert bot with commands & inline action buttons
- [ ] **Phase 6:** FastAPI entry point (`backend/app/main.py`) & scheduled LinkedIn scraper (`JobSpy` + `APScheduler`)
- [ ] **Phase 7:** React + TypeScript + Tailwind web dashboard & one-click AI cover letter generation

---

## License & Responsible Use

This project is intended for personal productivity and educational use. No formal `LICENSE` file is currently included in the repository. When implementing and running scrapers, respect platform terms of service and rate limits.
