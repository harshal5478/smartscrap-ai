# Branching strategy

SmartScrap AI Release 1 uses a **trunk-based Gitflow hybrid**: two long-lived
branches, short-lived feature branches per module, and release/hotfix
branches only when needed. This keeps `main` always deployable while giving
each functional module (per SRS §5) its own isolated line of work.

## Long-lived branches

| Branch | Purpose | Protection |
| --- | --- | --- |
| `main` | Production. Every commit is deployable and tagged. | Protected. No direct pushes. Requires passing CI + 1 approving review + up-to-date branch. |
| `develop` | Integration branch. Staging deploys automatically on every merge. | Protected. No direct pushes. Requires passing CI + 1 approving review. |

## Short-lived branches

| Prefix | Branched from | Merges into | Example |
| --- | --- | --- | --- |
| `feature/<module>` | `develop` | `develop` | `feature/quotations` |
| `bugfix/<ticket>` | `develop` | `develop` | `bugfix/qou-04-expired-listing` |
| `release/<version>` | `develop` | `main` + back-merge to `develop` | `release/1.0.0` |
| `hotfix/<ticket>` | `main` | `main` + back-merge to `develop` | `hotfix/auction-double-close` |

Delete feature/bugfix branches immediately after merge (GitHub setting:
"Automatically delete head branches" is enabled on this repo).

## Module → feature branch mapping (Release 1)

The SRS build-order note (§11.1) says the quotation flow should be built end
to end first because it establishes the sale/stock/commission logic reused
by tender and auction; tender next; auction last. Branches are listed in
that recommended build order:

| Branch | SRS module(s) |
| --- | --- |
| `feature/auth` | §5.1 Authentication and accounts (FR-AUTH-*) |
| `feature/admin` | §5.2 Super Admin (FR-ADM-*) |
| `feature/scrap-inventory` | §5.3 Scrap inventory (FR-SCR-*) |
| `feature/listings` | §5.4 Listings and marketplace (FR-LST-*) |
| `feature/quotations` | §5.5 Quotations (FR-QUO-*) — build first, per §11.1 |
| `feature/sales` | §5.6 Sales and stock deduction (FR-SAL-*) |
| `feature/tenders` | §5.8 Tenders (FR-TND-*) — build second |
| `feature/auctions` | §5.7 Auctions (FR-AUC-*) — build last (concurrency, real-time, scheduled jobs) |
| `feature/dealer` | §5.9 Scrap Dealer (FR-DLR-*) |
| `feature/reports` | §5.10 Reports (FR-REP-*) |
| `feature/notifications` | §5.11 Notifications |

Cross-cutting concerns (e.g. Prisma schema changes, the Socket.IO gateway,
the BullMQ job runner) should branch as `feature/<concern>` and be merged
to `develop` before the feature branches that depend on them, since several
modules share these primitives.

## Commit → branch → PR flow

1. Branch from `develop` (or `main` for a hotfix).
2. Commit using [Conventional Commits](https://www.conventionalcommits.org/)
   (see `CONTRIBUTING.md`).
3. Open a PR against `develop` (or `main` for a hotfix) using the PR
   template. Link the SRS requirement ID(s) the change implements.
4. CI must pass (lint, type-check, unit tests, build) before merge is
   allowed — see `docs/ci-cd.md`.
5. Squash-merge once approved; the branch is auto-deleted.

## Releases

Cutting a release branch from `develop` freezes scope for that version;
only fixes go on the release branch. Merging `release/x.y.z` into `main`
triggers the production CD workflow and tags the commit `vx.y.z`. The
release branch is then back-merged into `develop`.
