# CI/CD pipeline

Two GitHub Actions workflows drive the pipeline: `ci.yml` (build/test/lint,
runs on every PR and push) and `cd.yml` (build images, push to the
registry, deploy).

## CI (`.github/workflows/ci.yml`)

Triggers: `pull_request` into `develop` or `main`; `push` to `develop` or
`main`.

Two parallel jobs, since backend and frontend are independent packages:

- **backend** — install → `prisma generate` → lint → unit tests → build.
  Spins up an ephemeral PostgreSQL and Redis service container so tests
  that touch the DB, BullMQ queues, or the Socket.IO/Redis adapter run
  against real services rather than mocks, matching NFR-R-01/02/04/05.
- **frontend** — install → lint → type-check → unit tests → build.

Both jobs must pass before a PR can merge (enforced by branch protection,
not by the workflow itself — configure this once in GitHub repo settings →
Branches → add rule for `main` and `develop` → "Require status checks to
pass" → select `backend` and `frontend`).

## CD (`.github/workflows/cd.yml`)

Triggers: `push` to `develop` (deploys to **staging**) and `push` to `main`
(deploys to **production**, gated by a GitHub Environment requiring manual
approval, since `main` is the production branch).

Steps: build the backend and frontend Docker images → push to the
container registry (GHCR by default) tagged with the commit SHA and, on
`main`, also with the release version → trigger the deployment step for
the target environment.

The deploy step is left as a templated placeholder (`# TODO: deploy step`)
because it depends on the managed cloud platform chosen (e.g. AWS ECS,
Render, Fly.io, DigitalOcean App Platform) which SRS §3.1 does not fix.
Fill in the provider-specific action once that decision is made.

## Required repository secrets

| Secret | Used by |
| --- | --- |
| `DATABASE_URL` (staging/production) | CD deploy step |
| `JWT_SECRET`, `JWT_REFRESH_SECRET` | CD deploy step |
| `CLOUDINARY_URL` | CD deploy step |
| `REDIS_URL` | CD deploy step |
| `GHCR_TOKEN` (or provider registry token) | CD image push |

Configure these under Settings → Secrets and variables → Actions, scoped
per-environment (`staging`, `production`) where possible.

## Environments

Create two GitHub Environments: `staging` (no required reviewers, auto
deploy from `develop`) and `production` (at least one required reviewer,
deploys only from `main`).
