# CLAUDE.md — Document Insight Service

## Project Overview

Document Insight is a full-stack document intelligence application that lets users upload PDFs/images, extract text, perform semantic search, ask questions (RAG-based Q&A), and extract named entities. It features a FastAPI backend with ML models and a Vue 3 frontend.

## Repository Structure

```
document-insight/
├── backend/                  # FastAPI backend (Python 3.12+)
│   ├── app/
│   │   ├── main.py           # FastAPI app entry point, CORS, router registration
│   │   ├── core/             # Settings (Pydantic BaseSettings) and logging
│   │   ├── db/               # SQLAlchemy models, session management, repos/
│   │   ├── routers/          # API route handlers (auth, documents, upload, qa, etc.)
│   │   ├── schemas/          # Pydantic request/response models
│   │   └── services/         # Business logic and ML service wrappers
│   ├── tests/                # Pytest test suite
│   ├── main.py               # Uvicorn entry point
│   ├── pyproject.toml        # Dependencies and project config
│   └── Dockerfile            # Multi-stage (base/prod/dev)
├── frontend/                 # Vue 3 + Vite frontend
│   ├── src/
│   │   ├── main.js           # Vue app bootstrap
│   │   ├── App.vue           # Monolithic SFC — all UI in one component
│   │   ├── lib/api.js        # Centralized API client
│   │   └── assets/styles.css # Optional global styles
│   ├── package.json          # NPM dependencies
│   ├── vite.config.js        # Vite dev/build config
│   └── Dockerfile            # Multi-stage (dev → Nginx prod)
├── samples/                  # Sample PDFs auto-imported per user
├── docker-compose.yml        # Production: backend + frontend + Redis
├── docker-compose.dev.yml    # Development with hot-reload
└── .github/workflows/ci.yml  # CI pipeline
```

## Tech Stack

### Backend
- **Framework:** FastAPI 0.128+ with Uvicorn
- **Language:** Python 3.12+
- **Package manager:** uv
- **Database:** SQLAlchemy 2.0 with aiosqlite (SQLite default, PostgreSQL-ready)
- **Auth:** JWT (python-jose) + bcrypt password hashing
- **ML/NLP:** sentence-transformers, transformers, torch, spaCy, easyocr, faiss-cpu
- **Caching:** Redis (optional, graceful fallback)
- **PDF processing:** PyMuPDF (fitz) with EasyOCR fallback

### Frontend
- **Framework:** Vue 3 (Composition API with `<script setup>`)
- **Build tool:** Vite 5.4
- **Styling:** Scoped CSS, dark theme, Google Fonts (Space Grotesk, IBM Plex Sans)
- **Dependencies:** Vue only — no router, no state library, no UI framework
- **Production server:** Nginx 1.27

## Quick Start

### Manual Setup

```bash
# Backend
cd backend
uv sync
uv run uvicorn app.main:app --reload --port 8000

# Frontend (separate terminal)
cd frontend
npm install
npm run dev
```

### Docker

```bash
# Production
docker compose up --build

# Development (hot-reload)
docker compose -f docker-compose.dev.yml up --build
```

## Common Commands

### Backend

```bash
cd backend

# Install dependencies
uv sync

# Install with dev dependencies
uv sync --dev

# Run the dev server
uv run uvicorn app.main:app --reload --port 8000

# Run tests
uv run pytest

# Run tests with coverage
uv run pytest --cov=app

# Run a specific test file
uv run pytest tests/test_auth.py -v
```

### Frontend

```bash
cd frontend

# Install dependencies
npm install

# Dev server (port 5173)
npm run dev

# Production build
npm run build

# Preview production build
npm run preview
```

## Architecture

### RAG Pipeline (core feature)

1. **Upload** → save file to `./storage/`, detect language
2. **Extract** → PyMuPDF text extraction, OCR fallback for scanned pages
3. **Chunk** → 500-char chunks with 50-char overlap, stored in DB
4. **Embed** → sentence-transformers (`all-MiniLM-L6-v2`), cached in Redis
5. **Index** → FAISS index per document (`./storage/faiss/doc_{id}.index`)
6. **Search** → query embedding → FAISS similarity → top-k chunks
7. **Answer** → extractive QA model on retrieved context → answer + sources + entities

### Key Services

| Service | Purpose |
|---------|---------|
| `ExtractionService` | PDF/image → text, chunking, language detection |
| `EmbeddingService` | Text → vector embeddings with Redis cache |
| `FAISSService` | Vector similarity search index |
| `RetrievalService` | Orchestrates embedding + FAISS search |
| `QAService` | Extractive QA (xlm-roberta or distilbert) |
| `NERService` | spaCy NER (English + Croatian) |
| `OCRService` | EasyOCR fallback for scanned documents |
| `AuthService` | JWT generation/validation, password hashing |
| `DocumentService` | File storage, sample import, CRUD |
| `JobStore` | In-memory async job tracking |

### API Endpoints

| Route | Purpose |
|-------|---------|
| `POST /auth/register` | User registration |
| `POST /auth/login` | Login → JWT token |
| `GET /auth/me` | Current user profile |
| `POST /upload` | Upload PDF/image files |
| `GET /documents` | List user's documents |
| `POST /documents/{id}/extract` | Sync text extraction |
| `POST /documents/{id}/extract/async` | Async extraction |
| `POST /documents/{id}/search` | Semantic search |
| `GET /documents/{id}/entities` | NER extraction |
| `POST /ask` | Sync RAG Q&A |
| `POST /ask/async` | Async RAG Q&A |
| `GET /jobs/{job_id}` | Async job status |
| `GET /health` | Health check |

### Database Schema

- **users** — id, email, hashed_password, is_active
- **documents** — id, user_id, filename, content_type, file_path, size_bytes, language
- **document_pages** — id, document_id, page_number, text
- **document_chunks** — id, document_id, page_number, chunk_index, start_offset, end_offset

### Async Job Pattern

Long-running operations (extraction, QA) use background tasks:
- Client calls `/extract/async` or `/ask/async` → gets `{ job_id }`
- Client polls `GET /jobs/{job_id}` every 2 seconds
- Job states: `queued` → `running` → `completed` | `failed`

## Key Environment Variables

| Variable | Default | Notes |
|----------|---------|-------|
| `DATABASE_URL` | `sqlite:///./app.db` | Can use PostgreSQL |
| `SECRET_KEY` | `dev-secret` | **Change in production** |
| `REDIS_URL` | `redis://localhost:6379/0` | Optional; graceful fallback |
| `STORAGE_DIR` | `./storage` | File upload storage |
| `FAISS_INDEX_DIR` | `./storage/faiss` | FAISS index files |
| `QA_MODEL_PRESET` | `best` | `best` (xlm-roberta) or `distilbert` |
| `EMBEDDING_MODEL_NAME` | `sentence-transformers/all-MiniLM-L6-v2` | Embedding model |
| `OCR_LANGUAGES` | `["en", "hr"]` | EasyOCR language list |
| `NER_MODEL_MAP` | `{"en": "en_core_web_sm", "hr": "hr_core_news_sm"}` | Language → spaCy model |
| `VITE_API_BASE_URL` | `http://127.0.0.1:8000` | Frontend → backend URL |

## Testing

### Backend Tests

Tests are in `backend/tests/` using pytest. Key patterns:
- **Fixtures** create in-memory SQLite databases and TestClient instances
- **Heavy ML services** (QA, NER, embeddings) are mocked with fakes
- Tests cover auth, upload, extraction, retrieval, QA, NER, CORS, async jobs, caching, DB init

Run: `cd backend && uv run pytest`

### Frontend Tests

No test framework is configured for the frontend.

## Code Conventions

### Backend
- **Repository pattern** for database queries (`db/repos/`)
- **Service layer** for all business logic — routers call services, never ORM directly
- **Pydantic schemas** for all request/response validation (`schemas/`)
- **Environment-based config** via Pydantic `BaseSettings` with `@lru_cache`
- **Async database** sessions with SQLAlchemy + aiosqlite
- **Type hints** used throughout

### Frontend
- **Composition API** with `<script setup>` (no Options API)
- **Monolithic SFC** — all UI is in `App.vue`
- **Centralized API module** (`src/lib/api.js`) handles all HTTP requests
- **Bearer token auth** via localStorage
- **Dark theme** with CSS custom properties

## CI/CD

GitHub Actions (`.github/workflows/ci.yml`) runs on push and PR:
- **Backend job**: Python 3.12, `uv sync --frozen --dev`, `pytest`
- **Frontend job**: Node 18, `npm install`, `npm run build`

## CORS

Backend allows frontend origins:
- `http://localhost:5173`
- `http://127.0.0.1:5173`

## Important Notes

- The `SECRET_KEY` default is `dev-secret` — always override in production
- Redis is optional; the app degrades gracefully without it
- ML models are large (~500MB–1GB for QA); first startup downloads them
- spaCy models (`en_core_web_sm`, `hr_core_news_sm`) are pre-downloaded in Docker
- Sample PDFs in `samples/` are auto-imported per user on register/login
- FAISS indexes are stored on disk per document and rebuilt on demand
- The job store is in-memory — jobs are lost on restart
