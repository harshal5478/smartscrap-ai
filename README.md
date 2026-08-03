# SmartScrap AI — Release 1 (MVP)

Industrial scrap management & recycling marketplace platform.
See `docs/SRS-reference.md` for a summary of the governing SRS (v4.0) and
`docs/branching-strategy.md` / `CONTRIBUTING.md` for how the team works in
this repository.

## Repo layout

```
backend/        NestJS API (PostgreSQL + Prisma, JWT/Argon2, Socket.IO, BullMQ)
frontend/       React + Vite + Tailwind SPA
ai-service/     Placeholder for the Release 3 Python AI service (out of scope, boundary only)
docs/           Architecture, branching, and workflow documentation
.github/        CI/CD workflows, PR/issue templates, CODEOWNERS
```

## Tech stack (per SRS v4.0, §3.1)

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, TypeScript |
| Backend | NestJS (Node.js) |
| Database | PostgreSQL |
| ORM | Prisma |
| Auth | JWT access/refresh tokens, Argon2 password hashing |
| File storage | Cloudinary (Release 1) |
| Real-time | Socket.IO + Redis adapter |
| Scheduled jobs | BullMQ + Redis |
| Deployment | Docker containers on a managed cloud platform |

## Getting started

```bash
git clone <your-remote-url> smartscrap-ai
cd smartscrap-ai
git checkout develop
```

See `backend/README.md` and `frontend/README.md` (to be added by each squad)
for service-specific setup, and `docs/ci-cd.md` for how the pipelines work.
