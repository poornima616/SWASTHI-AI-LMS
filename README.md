# Swasthi AI LMS — AI-Powered Learning Management System

Swasthi AI LMS is a full-stack, role-based educational platform built with **Next.js 15 (App Router, TypeScript strict)**, **FastAPI (Python 3.12+, Pydantic v2)**, **MongoDB**, **Redis**, **S3/MinIO**, **WebSockets**, and a pluggable **AI Provider Abstraction** (OpenAI + grounded local fallback).

---

## Key Features

### Teacher Portal
- **Dashboard & Analytics**: Overview KPIs and Recharts visualizations for course completion, quiz averages, and assignment completion rates.
- **Course & Curriculum Builder**: Create, edit, publish/unpublish, and delete courses; organize modules and lessons with secure attachment uploads and course thumbnails.
- **Assignment & Grading Studio**: Create assignments with deadlines and rubrics, review student submissions, and draft **AI-suggested preliminary feedback** while retaining final teacher grading authority.
- **AI Quiz Generator & Manual Builder**: Generate schema-validated multiple-choice questions by topic, course/lesson context, and difficulty (`easy`, `medium`, `hard`), edit questions before publishing, and review attempt results.
- **Student Management & Announcements**: Search/filter enrolled students, inspect individual progress, and broadcast real-time course announcements.

### Student Portal
- **Dashboard & Progress Analytics**: Track enrolled courses, overall completion percentage, upcoming assignments, pending quizzes, and Recharts score history.
- **Course Catalog & Learning Player**: Browse and enroll in published courses, resume from the last completed lesson, mark lessons complete, and download signed lesson attachments.
- **Assignments & Interactive Timed Quizzes**: Submit text and file uploads, receive teacher grades/feedback, take timed quizzes with automatic scoring, and review per-question explanations.
- **Grounded AI Learning Assistant**: Ask questions, summarize lessons, request walkthrough examples, and generate practice questions grounded strictly in enrolled course material.

### Admin Portal
- **User & Role Management**: Search, filter, create, activate, and deactivate teacher, student, and admin accounts.
- **Course Moderation**: Publish, unpublish, or delete courses across the platform.
- **Platform Health & Activity**: Monitor MongoDB, Redis, and API health alongside role distribution charts and recent platform activity.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 15 (App Router), React 19, TypeScript (strict), Tailwind CSS, Radix UI primitives, Lucide React, Recharts, React Hook Form, Zod, Framer Motion |
| **Backend** | Python 3.12+, FastAPI, Pydantic v2, PyJWT, bcrypt, WebSockets, AsyncIO |
| **Data & Cache** | MongoDB (Motor async driver), Redis (caching & sliding-window rate limits) |
| **Storage** | AWS S3 / MinIO (`boto3` presigned URLs) + HMAC-signed local storage adapter |
| **AI Layer** | OpenAI API (`gpt-4o-mini`) behind `AIProvider` interface + deterministic grounded `MockAIProvider` |
| **Testing & Tooling** | Pytest + pytest-asyncio + httpx, Vitest + React Testing Library, Playwright, ESLint, Prettier, Docker Compose |

---

## Architecture Overview

```mermaid
flowchart LR
    Browser["Next.js 15 Frontend<br/>(App Router + Radix + Recharts)"]
    API["FastAPI Backend<br/>(REST + RBAC + CSRF + Rate Limit)"]
    WS["WebSocket Hub<br/>(/api/v1/ws)"]
    Mongo[("MongoDB<br/>12 Collections + Indexes")]
    Redis[("Redis<br/>Cache & Rate Limits")]
    S3[("S3 / MinIO<br/>Private Signed Objects")]
    AI["AI Provider Abstraction<br/>(OpenAI / Grounded Mock)"]

    Browser -->|HTTPS + HttpOnly Cookies + CSRF| API
    Browser <-->|Authenticated WS| WS
    API --> Mongo
    API --> Redis
    API --> S3
    API --> AI
    API --> WS
```

---

## Project Structure

```text
lms-platform/
├── backend/
│   ├── app/
│   │   ├── api/v1/          # Modular FastAPI routers & WebSocket endpoint
│   │   ├── core/            # Settings, database/Redis manager, JWT/CSRF security, exceptions
│   │   ├── middleware/      # CSRF double-submit guard & Redis rate limiting
│   │   ├── repositories/    # MongoDB base repository & user repository
│   │   ├── schemas/         # Pydantic v2 request/response contracts
│   │   ├── services/        # Auth, Courses, Assignments, Quizzes, AI, Storage, Analytics, Seed
│   │   ├── utils/           # ObjectId serialization & UTC helpers
│   │   ├── websocket/       # Authenticated WebSocket connection manager
│   │   ├── tests/           # Pytest integration suite
│   │   └── main.py          # FastAPI entrypoint & lifespan
│   ├── Dockerfile
│   ├── pytest.ini
│   └── requirements.txt
├── frontend/
│   ├── app/                 # Next.js App Router pages (Auth, Teacher, Student, Admin, Profile)
│   ├── components/ui/       # Reusable SaaS design system & DashboardShell
│   ├── hooks/               # AuthContext & WebSocket notifications hook
│   ├── lib/                 # Centralized fetch API client (refresh + CSRF) & utilities
│   ├── services/            # Typed API wrappers matching backend contracts
│   ├── types/               # Strict TypeScript interfaces
│   └── tests/               # Vitest unit tests & Playwright E2E suite
├── docker-compose.yml
├── .env.example
├── DEVELOPMENT_STATUS.md
└── README.md
```

---

## Environment Configuration

Copy `.env.example` to `.env` and adjust values as needed:

```bash
cp .env.example .env
```

Key environment variables:
- `DATABASE_MODE`: `mongodb` (production/Docker with MongoDB & Redis) or `memory` (zero-dependency local dev using `mongomock-motor` + `fakeredis`).
- `STORAGE_PROVIDER`: `s3` (MinIO or AWS S3 with private ACL + presigned URLs) or `local` (HMAC-SHA256 signed URLs served via `/api/v1/files/signed/{token}`).
- `AI_PROVIDER`: `openai` (set `OPENAI_API_KEY`) or `mock` (grounded deterministic fallback).
- `SECRET_KEY` / `CSRF_SECRET_KEY`: Use strong 64+ character random strings in production.
- `SEED_DEMO_DATA`: `true` in development to seed demo accounts and courses automatically on startup; set `false` in production.

---

## Running with Docker Compose (Full Stack + MongoDB + Redis + MinIO)

```bash
docker compose up --build
```

Services exposed:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **OpenAPI Docs**: http://localhost:8000/api/v1/docs
- **MinIO Console**: http://localhost:9001

---

## Local Development Setup (Without Docker)

### 1. Backend (FastAPI)

```bash
cd backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 2. Frontend (Next.js)

```bash
cd frontend
npm install --legacy-peer-deps
npm run dev
```

Open http://localhost:3000 in your browser.

---

## Development-Only Demo Credentials

> **Security Note**: Demo accounts are seeded only when `SEED_DEMO_DATA=true` and `ENVIRONMENT!=production`. Never enable demo seeding in production.

All development accounts use password: `Password123!`

| Role | Email | Dashboard |
| :--- | :--- | :--- |
| **Admin** | `admin@swasthi-lms.dev` | `/admin` |
| **Teacher 1** | `marcus.teacher@swasthi-lms.dev` | `/teacher` |
| **Teacher 2** | `aria.teacher@swasthi-lms.dev` | `/teacher` |
| **Student 1** | `liam.student@swasthi-lms.dev` | `/student` |
| **Student 2** | `sofia.student@swasthi-lms.dev` | `/student` |
| **Student 3** | `noah.student@swasthi-lms.dev` | `/student` |
| **Student 4** | `maya.student@swasthi-lms.dev` | `/student` |
| **Student 5** | `ethan.student@swasthi-lms.dev` | `/student` |

---

## API Documentation

When the backend is running, interactive OpenAPI (Swagger) and ReDoc documentation are available at:
- Swagger UI: http://localhost:8000/api/v1/docs
- ReDoc: http://localhost:8000/api/v1/redoc

---

## Testing

### Backend Tests (Pytest)
```bash
cd backend
pytest -c pytest.ini -v
```

### Frontend Unit & Component Tests (Vitest)
```bash
cd frontend
npm run typecheck
npm run lint
npm test
```

### End-to-End Tests (Playwright)
Ensure both backend (`:8000`) and frontend (`:3000`) are running, then run:
```bash
cd frontend
npx playwright install chromium
npm run test:e2e
```

---

## Screenshots

- **Landing & Role Sign-In**: Clean SaaS entry with instant dev demo quick-login and Zod-validated forms.
- **Teacher Studio**: KPI cards, Recharts course completion vs quiz charts, curriculum builder, and AI quiz editor.
- **Student Learning Player**: Module tree, lesson completion tracking, grounded AI Study Tutor, and timed quiz runner.
- **Admin Control Center**: Real-time MongoDB/Redis health badges, user activation controls, and role distribution charts.

---

## Production Deployment Notes

1. Set `ENVIRONMENT=production`, `DEBUG=false`, `COOKIE_SECURE=true`, and `SEED_DEMO_DATA=false`.
2. Configure managed MongoDB Atlas (`MONGODB_URI`), managed Redis (`REDIS_URL`), and AWS S3 (`STORAGE_PROVIDER=s3`).
3. Provide a valid `OPENAI_API_KEY` with `AI_PROVIDER=openai`.
4. Serve both services behind HTTPS (e.g., Vercel / Fly.io / AWS ECS / Kubernetes) with `CORS_ORIGINS` locked to the frontend origin.
