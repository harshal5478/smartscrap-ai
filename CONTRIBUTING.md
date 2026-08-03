# Contributing to SmartScrap AI

## Branching

See `docs/branching-strategy.md`. In short: branch from `develop` as
`feature/<module>` or `bugfix/<ticket>`, PR back into `develop`.

## Commit messages — Conventional Commits

```
<type>(<scope>): <short summary>

[optional body]

[optional footer, e.g. Refs: FR-QUO-07]
```

Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`, `ci`.
Scope should match the module, e.g. `quotations`, `auctions`, `auth`.

Example:

```
feat(quotations): reject quotation when listing already has one accepted

Implements FR-QUO-04. Adds a status guard in QuotationService before
insert; covered by a new integration test with a concurrent-insert case.

Refs: FR-QUO-04
```

## Pull requests

- One module/requirement group per PR where possible — keeps review scope
  matched to the SRS section it implements.
- Use the PR template (auto-applied). Link the FR-/NFR-/BR- IDs the PR
  implements or affects.
- CI (lint, type-check, tests, build) must be green.
- At least one approving review required before merge.
- Squash-merge; write the squashed commit message in Conventional Commits
  form summarising the whole PR.
- Delete the branch after merge (automatic).

## Definition of done

A PR is done when:

1. It satisfies the acceptance criteria of every FR it references.
2. Server-side authorisation is enforced per NFR-S-03 (never client-only).
3. State-changing operations that touch inventory/sales run inside a DB
   transaction per NFR-R-01, and concurrency-sensitive paths (bid
   acceptance, quotation acceptance, auction/tender closing) are covered
   by a test that exercises the row-level lock, per NFR-R-02/04/05.
4. Tests pass locally and in CI, including the new/changed behaviour.
5. Any new Prisma schema field needed for a later release (e.g. the
   Quotation `quantity` field noted in SRS §4.4) is added now, per the
   SRS's stated intent to avoid future migrations.

## Code review checklist

- Does the change match the requirement ID(s) it claims to implement?
- Is authorisation checked against organisation **capabilities**
  (`canBuy`/`canSell`), not role name (SRS §2.1)?
- Are scrap record / listing / quotation mutations blocked once a sale
  referencing them is Completed (BR-06)?
- For anything touching auctions or tenders: is the operation idempotent
  and safe to run twice (FR-AUC-12, FR-TND-05)?

## Local setup

1. `docker compose up -d` (starts Postgres + Redis for local dev — see
   `docker-compose.yml`).
2. `cd backend && npm install && npx prisma migrate dev`.
3. `cd frontend && npm install`.
4. Run each service's dev server per its own README.
