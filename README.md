# ConstructionSight-AI

**Enterprise AI-Powered Construction Site Safety & PPE Monitoring System**

ConstructionSight-AI is a fullstack platform that brings real-time computer vision safety monitoring to construction sites. It detects PPE violations, tracks workforce identity across cameras, generates automated incident reports, and manages the full project and team lifecycle — all from a single, role-based web interface.

---

## Key Features

- **Real-time PPE Detection** — YOLOv11-based helmet and vest violation detection with sub-second latency
- **Multi-Camera RTSP/ONVIF Management** — Register, verify, and health-check cameras with a background scheduler
- **Workforce Identity Tracking** — Re-ID + FAISS embeddings track individuals across frames and cameras
- **Activity, Equipment & Risk Monitoring** — Per-project dashboards with configurable alert thresholds
- **Automated Incident Engine** — Violations saved with image/video evidence to Cloudinary
- **PDF & Excel Reporting** — Per-project analytics reports generated asynchronously via Celery
- **Project Lifecycle Management** — DRAFT → SETUP_IN_PROGRESS → ACTIVE → ARCHIVED with strict status-gated mutations
- **Role-Based Access Control** — Admin and PM roles with invitation-based team onboarding
- **Smart Query AI Assistant** — Natural-language queries over project data (LangGraph + BM25 + FAISS)
- **BIM Workspace** — Building Information Modeling 3D visualization
- **SSE Real-Time Dashboards** — Server-Sent Events push live alerts to all connected clients
- **Enterprise Auth** — JWT access tokens + Argon2 hashing + httponly refresh cookies with token family revocation

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                Browser (React 18 + Vite)             │
│  PPE Dashboard │ Workforce │ Risk │ Reports │ BIM    │
└──────────────────────┬──────────────────────────────┘
                       │  REST API + SSE
┌──────────────────────▼──────────────────────────────┐
│              FastAPI Backend  (port 8000)             │
│  Auth │ Projects │ Cameras │ PPE │ Analytics          │
└──────┬───────────────────────────┬───────────────────┘
       │  SQLAlchemy ORM           │  Celery Tasks
       ▼                           ▼
  PostgreSQL                  Redis + ML Workers
                              (YOLOv11 Inference,
                               Report Generation)
```

---

## Monorepo Structure

```
ConstructionSight-AI/
├── backend/            FastAPI application (API, models, ML pipeline)
├── frontend/           React + Vite application (dashboards, wizards, BIM)
├── tests/              Full test suite — unit, integration, security, E2E, load
├── mobile/             Mobile application
├── data/               Sample data and static resources
├── logic/              RBAC definitions and business logic specifications
├── Makefile            Test runner with 20+ named targets
├── StartingCommands.md GPU/CUDA setup and startup reference
└── start.bat           Windows one-click startup script
```

---

## Quick Start

### Prerequisites

| Requirement | Version |
|-------------|---------|
| Python | 3.12+ |
| Node.js | 18+ |
| PostgreSQL | 14+ |
| Redis | 6+ |

### Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS/Linux

pip install --upgrade pip setuptools wheel
pip install -r requirements.txt

# Create the initial admin account
python -m app.scripts.seed_admin

# Start API server
python -m uvicorn app.main:app --reload
# → http://localhost:8000
# → http://localhost:8000/docs  (Swagger UI)
```

### Frontend

```bash
cd frontend
npm install
npm run dev
# → http://localhost:5173
```

### Celery Worker (ML inference + report generation)

```bash
cd backend
celery -A app.celery_app worker --loglevel=info -Q ppe,clipper,default
```

---

## Environment Variables

### `backend/.env`

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_HOST` | PostgreSQL host | `localhost` |
| `DB_PORT` | PostgreSQL port | `5432` |
| `DB_USER` | Database user | `postgres` |
| `DB_PASSWORD` | Database password | — |
| `DB_NAME` | Database name | `constructionsight` |
| `JWT_SECRET` | Secret key for JWT signing | — (required) |
| `JWT_ALGORITHM` | JWT algorithm | `HS256` |
| `ACCESS_TOKEN_EXP_MINUTES` | Access token lifetime | `30` |
| `REFRESH_TOKEN_EXP_MINUTES` | Refresh token lifetime | `10080` (7 days) |
| `JWT_ISSUER` | JWT `iss` claim | `constructionsight-ai` |
| `JWT_AUDIENCE` | JWT `aud` claim | `constructionsight-client` |
| `ALLOWED_ORIGINS` | CORS allowed origins | `http://localhost:5173` |
| `FRONTEND_URL` | Frontend base URL | `http://localhost:5173` |
| `GMAIL_USER` | Gmail address for outgoing email | — |
| `GMAIL_APP_PASSWORD` | Gmail app password | — |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name | — |
| `CLOUDINARY_API_KEY` | Cloudinary API key | — |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | — |
| `RATE_LIMIT_LOGIN` | Login rate limit | `5/minute` |
| `RATE_LIMIT_SIGNUP` | Signup rate limit | `3/minute` |
| `LOGIN_FAIL_THRESHOLD` | Failed logins before soft lockout | `10` |
| `LOCKOUT_THRESHOLD` | Failed logins before hard lockout | `5` |
| `COOKIE_SECURE` | Secure flag on refresh cookie | `false` (dev) |

### `frontend/.env`

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_BASE` | Backend API URL | `http://localhost:8000` |
| `VITE_STREAM_BASE` | Streaming server URL | `http://localhost:8001` |
| `VITE_DEFAULT_SKIN_THEME` | Default UI theme | `dark` |
| `VITE_DEFAULT_CAMERA_USERNAME` | Camera credential default | `admin` |
| `VITE_DEFAULT_CAMERA_PASSWORD` | Camera credential default | — |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend API | FastAPI 0.115, Uvicorn |
| ORM | SQLAlchemy 2.0, raw SQL migrations (no Alembic) |
| Database | PostgreSQL 14+ |
| Task Queue | Celery 5.4 + Redis 5.0 |
| ML / CV | YOLOv11 (Ultralytics), PyTorch 2.4, OpenCV 4.10, FAISS, torchreid |
| AI Assistant | LangGraph, BM25, FAISS vector search |
| Auth | python-jose (JWT), Argon2 (passlib), httponly cookies |
| Frontend | React 18.3, Vite 5.4, React Router DOM 6 |
| UI | Bootstrap 5.3, Material UI 7 |
| Charts | ApexCharts 3.52, Recharts 3, @mui/x-charts, D3 7 |
| 3D / BIM | Babylon.js 9, Three.js, React Three Fiber |
| Calendar | FullCalendar 6 |
| Testing (BE) | pytest, Allure, Locust, Schemathesis |
| Testing (FE) | Vitest 2, Playwright 1.48, React Testing Library, MSW 2 |
| Monitoring | Loguru, Sentry, Prometheus |
| Cloud Storage | Cloudinary |

---

## Documentation

| Document | Location |
|----------|----------|
| Backend setup, API reference, models | [backend/README.md](backend/README.md) |
| Frontend setup, patterns, components | [frontend/README.md](frontend/README.md) |
| Test plan and test case catalogue | [tests/TEST_PLAN.md](tests/TEST_PLAN.md) |
| API explorer (live) | http://localhost:8000/docs |

---

## License

© 2026 ConstructionSight-AI. All Rights Reserved.
