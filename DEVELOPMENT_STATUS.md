# Development Status — Swasthi AI LMS

Last Updated: 2026-12-01

## Recent Rebrand & Redesign
- Rebranded application globally to **Swasthi AI LMS**.
- Replaced legacy blue/indigo/purple styling with a centralized **White + Orange + Amber** palette (`#FFFFFF`, `#FFFDF9`, `#F97316`, `#F59E0B`, `#FFF1E6`, `#FEF3C7`, `#171717`, `#64748B`, `#E5E7EB`, `#16A34A`, `#DC2626`).
- Updated all reusable UI primitives (`Button`, `Badge`, `Card`, `Input`, `StatCard`, `Toast`, `Modal`, `DashboardShell`), orange-accented page heading banners, charts, and student/teacher/admin dashboards.

## Architecture Decisions
- **Monorepo**: `frontend/` (Next.js 15 App Router, TypeScript strict, Tailwind CSS, Radix UI/shadcn-style design system, Recharts, Framer Motion, React Hook Form + Zod) + `backend/` (Python 3.12, FastAPI, Pydantic v2, Motor/MongoDB, Redis, Boto3/S3).
- **Local & Production Parity**:
  - Production / Docker Compose (`docker-compose.yml`) uses MongoDB 7, Redis 7, and MinIO (S3-compatible).
  - Local development without Docker supports `DATABASE_MODE=memory` (`mongomock-motor` + `fakeredis` + HMAC-signed local storage adapter) behind identical repository/service interfaces.
- **AI Abstraction**: `AIProvider` interface with `OpenAIProvider` (when `OPENAI_API_KEY` is configured) and `MockAIProvider` (grounded in actual course/lesson text, schema-validated JSON output).
- **Auth & Security**: JWT access + refresh tokens in `HttpOnly`, `SameSite=Lax` cookies (plus `Secure` in production), double-submit CSRF token validation on cookie-authenticated mutations, `bcrypt` password hashing, RBAC enforced at FastAPI dependency layer.

## Phase Checklist
- [x] Phase 1: Workspace inspection, architecture design, and monorepo plan
- [x] Phase 2: Monorepo, backend/frontend scaffold, database layer, Docker Compose
- [x] Phase 3: Authentication, JWT + refresh cookies, CSRF, password reset, RBAC
- [x] Phase 4: Teacher & Student dashboard shells and reusable UI design system
- [x] Phase 5: Courses, modules, lessons, enrollments, assignments, submissions
- [x] Phase 6: Quizzes, timed attempts, auto-grading, Recharts analytics
- [x] Phase 7: AI Quiz Generator, AI Learning Assistant, AI Assignment Feedback
- [x] Phase 8: Secure file uploads (S3/MinIO + signed URLs) & WebSockets
- [x] Phase 9: Admin dashboard (users, courses, health, recent activity)
- [x] Phase 10: Seed data, backend/frontend/E2E tests, production build verification, README

## Verification Summary
- Backend Pytest suite: `backend/app/tests/` (6/6 integration tests passing covering auth, RBAC, courses, enrollments, assignments, grading, quizzes, AI services, signed file uploads, analytics, and demo seeding).
- Frontend TypeScript strict check (`tsc --noEmit`): 0 errors.
- Frontend ESLint (`next lint`): 0 warnings/errors.
- Frontend Vitest suite (`tests/unit/`): 5/5 tests passing.
- Frontend Production Build (`next build`): 21 routes compiled cleanly.
- Playwright E2E spec (`frontend/tests/e2e/lms-lifecycle.spec.ts`) authored covering full registration -> course creation -> enrollment -> assignment submission -> grading -> quiz lifecycle.

## Known Environment Notes
- Local host has Python 3.12.10, Node v22.20.0, npm 11.6.2, Git 2.54.0.
- Docker / MongoDB / Redis binaries are not installed globally on this host; `docker-compose.yml` is provided for containerized deployment and `DATABASE_MODE=memory` enables full local execution & test verification.
