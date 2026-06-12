# YouTube AI Analysis Platform

A multi-service platform for analyzing YouTube playlists and videos with AI — summaries, learning roadmaps, sentiment scoring, and RAG-based Q&A over video content.

Built with **Django** (web UI + auth) and **FastAPI** microservices (YouTube analysis, sentiment, RAG). Deployable as separate containers (`docker-compose`), a single all-in-one image (Hugging Face Spaces), or split services on Render.

---

## Features

| Area | What it does |
|------|----------------|
| **Playlists** | Import a YouTube playlist URL; videos are fetched via `yt-dlp` (with YouTube Data API fallback). |
| **Video analysis** | Async jobs: transcript extraction, structured summary, key points, pros/cons, target audience, learning roadmap. |
| **Sentiment** | LLM-powered sentiment JSON (score, emotions, audience reaction, engagement prediction) with keyword fallback. |
| **RAG chat** | After analysis, ask questions about a video; answers are grounded in embedded transcript chunks. |
| **Auth** | Email/password registration with OTP verification (OTP shown in UI for demo — no email provider wired). |
| **Dashboard** | User dashboard, playlist browser, per-video detail page with tabs and “Ask AI”. |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Django (Gunicorn) — Port 8000 / 7860                       │
│  Auth · Playlists · Video UI · Orchestrates backend calls   │
└──────────┬──────────────────┬──────────────────┬────────────┘
           │                  │                  │
           ▼                  ▼                  ▼
   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐
   │ YouTube App   │  │  Sentiment    │  │  RAG Worker   │
   │ :8005         │  │  :8010        │  │  :8011        │
   │ yt-dlp, LLM   │  │  LLM JSON     │  │  Embeddings   │
   └───────────────┘  └───────────────┘  └───────────────┘
```


## Tech stack

| Layer | Stack |
|-------|--------|
| Frontend | Django templates, custom dark UI |
| Backend | Django 4.2, FastAPI, Gunicorn, Uvicorn |
| AI | Groq, Gemini, LangChain, SentenceTransformers |
| YouTube | yt-dlp, youtube-transcript-api, YouTube Data API v3 |
| DB | SQLite (default) or PostgreSQL via `DATABASE_URL` |
| Deploy | Docker, Docker Compose, Supervisord, Render, Hugging Face Spaces |

---


### Services (not separate “agents” — coordinated microservices)

| Service | Role | Key tech |
|---------|------|----------|
| **django** | Web app, SQLite/Postgres, calls other services over HTTP with `X-API-Key`. | Django 4.2, Gunicorn, WhiteNoise |
| **youtube-app** | Playlist fetch, async video analysis jobs, transcript via `youtube-transcript-api` / `yt-dlp`. | FastAPI, LangChain, Groq/Gemini/Ollama |
| **sentiment** | Sentiment + emotion analysis on transcript text. | FastAPI, `key_manager` (multi-key rotation) |
| **rag-worker** | Chunk → embed → store → retrieve → rerank → LLM answer. | SentenceTransformers, ChromaDB or Pinecone |

All inter-service traffic is authenticated with **`INTERNAL_API_KEY`** (`X-API-Key` header).

### How a video analysis flows

1. User adds a playlist → Django → `POST /playlist` on **youtube-app**.
2. User opens a video and clicks **Analyze** → Django → `POST /analyze` → returns `job_id`.
3. Frontend polls `GET /job/{job_id}` until `status: done`.
4. Django parses summary/roadmap into the `Video` model, then:
   - Calls **sentiment** `/analyze` on the transcript.
   - Chunks text and calls **rag-worker** `/ingest` for that user/video.
5. User can **Ask AI** → Django → **rag-worker** `/query` → grounded answer + source chunks.

### LLM providers

Priority order (with automatic fallback):

1. **Groq** — `llama-3.3-70b-versatile` (youtube-app via LangChain; sentiment/RAG via `key_manager`)
2. **Google Gemini** — `gemini-1.5-flash`
3. **Local Ollama** — youtube-app only (`LOCAL_LLM_URL`, default `http://localhost:11434`, model `phi3:mini`)

`key_manager.py` supports **multiple API keys** (`GROQ_KEY_1`, `GROQ_KEY_2`, … or `GROQ_API_KEY`) and rotates on HTTP 429 rate limits.

### Vector store (RAG)

- **Pinecone** if `PINECONE_API_KEY` is set (`PINECONE_INDEX`, default `youtube-rag`).
- Otherwise **ChromaDB** on disk (`chromadb/` volume in Docker Compose).

Embeddings: `all-MiniLM-L6-v2`. Reranking: `cross-encoder/ms-marco-MiniLM-L-2-v2`.

---

## Quick start

### Prerequisites

- Python 3.11+
- `ffmpeg` (for `yt-dlp` subtitles)
- API keys: at least one of `GROQ_API_KEY` or `GEMINI_API_KEY` (recommended for full AI features)

### 1. Environment

Create `.env` in the repo root:

```env
# Required
DJANGO_SECRET_KEY=your-long-random-secret
INTERNAL_API_KEY=mypassword123

# LLM (at least one)
GROQ_API_KEY=gsk_...
GEMINI_API_KEY=AIza...

# Optional
YOUTUBE_API_KEY=AIza...          # Playlist fallback when yt-dlp is blocked
PINECONE_API_KEY=...
PINECONE_INDEX=youtube-rag
DATABASE_URL=postgres://...      # Omit for SQLite
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

# Service URLs (local defaults; docker-compose sets these automatically)
YOUTUBE_SERVICE_URL=http://localhost:8005
SENTIMENT_SERVICE_URL=http://localhost:8010
RAG_WORKER_URL=http://localhost:8011
```

### 2. Docker Compose (recommended)

```bash
docker compose up --build
```

| URL | Service |
|-----|---------|
| http://localhost:8000 | Django UI |
| http://localhost:8005/health | YouTube service |
| http://localhost:8010/health | Sentiment |
| http://localhost:8011/health | RAG worker |

Run migrations inside the Django container if needed:

```bash
docker compose exec django python manage.py migrate
docker compose exec django python manage.py createsuperuser
```

### 3. Local development (no Docker)

Install deps per service, then start all processes:

```bash
# Terminal 1 — YouTube
cd youtube_app && pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8005

# Terminal 2 — Sentiment
cd fastapi_services && pip install -r requirements.txt
uvicorn sentiment.main:app --host 0.0.0.0 --port 8010

# Terminal 3 — RAG
cd fastapi_services
uvicorn rag_worker.main:app --host 0.0.0.0 --port 8011

# Terminal 4 — Django
cd django_app && pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 8000
```

Or use the helper script (adjust `CONDA_ENV` in the file if needed):

```bash
chmod +x run_project.sh && ./run_project.sh
```

Open **http://localhost:8000** → register → verify OTP → add a playlist → analyze videos.

### 4. Hugging Face Spaces (single container)

Uses root `Dockerfile` + `supervisord.conf` to run all four services on **port 7860**.

1. Create a Docker Space.
2. Set secrets: `DJANGO_SECRET_KEY`, `GROQ_API_KEY` and/or `GEMINI_API_KEY`, `INTERNAL_API_KEY`, `YOUTUBE_API_KEY` (recommended on hosted envs).
3. Deploy; access the Space URL.

> On some hosts, `yt-dlp` playlist scraping may return 0 videos. Set **`YOUTUBE_API_KEY`** for the YouTube Data API v3 fallback.

### 5. Render

`render.yaml` defines four web services + optional Postgres (`DATABASE_URL`). Set the same env vars and point `YOUTUBE_SERVICE_URL`, `SENTIMENT_SERVICE_URL`, and `RAG_WORKER_URL` to each service’s public URL.

---

## API reference (internal services)

All endpoints require header: `X-API-Key: <INTERNAL_API_KEY>`.

### YouTube App (`:8005`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health + `yt-dlp` version |
| POST | `/analyze` | Start analysis job `{ "url": "..." }` → `{ job_id }` |
| GET | `/job/{job_id}` | Poll job status/result |
| POST | `/playlist` | `{ "url", "max_videos" }` → video list |

### Sentiment (`:8010`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health + key pool status |
| POST | `/analyze` | `{ "text", "video_id", "video_title" }` |
| POST | `/batch` | Up to 10 items |
| GET | `/keys` | Groq/Gemini key availability |

### RAG Worker (`:8011`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health + vector store type |
| POST | `/ingest` | Store chunks for a video |
| POST | `/query` | Semantic search + optional LLM answer |
| DELETE | `/video/{video_id}` | Remove vectors for a video |

---

## Project structure

```
├── django_app/          # Web UI, users, playlists, orchestration
├── youtube_app/         # Video/playlist analysis (yt-dlp + LLM)
├── fastapi_services/
│   ├── sentiment/       # Sentiment microservice
│   ├── rag_worker/      # RAG ingest & query
│   └── key_manager.py   # Multi-key LLM rotation
├── docker-compose.yml   # Multi-container local/prod
├── Dockerfile           # All-in-one image (HF Spaces)
├── supervisord.conf     # Process manager for single-container deploy
├── start.sh             # Migrate + collectstatic + supervisord
└── render.yaml          # Render blueprint
```

---

## Data model (Django)

- **User** — email login, OTP verification fields.
- **Playlist** — URL, title, per-user.
- **Video** — metadata, analysis fields (summary, key_points, pros, cons, roadmap, transcript), sentiment fields, `status` (`pending` → `analyzing` → `done`).

---

## Important notes

- **Transcripts**: Analysis quality depends on captions. Without a transcript, only metadata/description is used.
- **Re-analysis**: Videos can be analyzed again from the video detail page.
- **Security**: Change `INTERNAL_API_KEY` and `DJANGO_SECRET_KEY` in production. OTP is displayed in the UI for demo — wire a real email/SMS provider for production.
- **Rate limits**: Use multiple `GROQ_KEY_N` / `GEMINI_KEY_N` env vars for higher throughput.
- **ChromaDB**: Persisted via Docker volume `chromadb_data` in Compose; data is per deployment.

---

