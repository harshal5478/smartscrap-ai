## Summary

<!-- What does this PR do, in a sentence or two? -->

## Requirement(s) implemented

<!-- e.g. FR-QUO-04, FR-QUO-08, BR-04 -->

## Type of change

- [ ] Feature
- [ ] Bug fix
- [ ] Refactor (no behaviour change)
- [ ] Docs / chore
- [ ] CI/CD

## How this was tested

<!-- Unit tests added? Integration tests against real Postgres/Redis in CI?
     Manual steps taken, if any? -->

## Checklist

- [ ] Server-side authorisation checked against organisation capabilities
      (not role name), per SRS §2.1 / NFR-S-03
- [ ] State-changing DB operations wrapped in a transaction where required
      (NFR-R-01)
- [ ] Concurrency-sensitive paths (bid/quotation acceptance, auction/tender
      close) tested for idempotency / correct locking
- [ ] No direct push — this PR targets `develop` (or `main` for a hotfix)
- [ ] CI is green
- [ ] Docs updated if this changes setup, env vars, or the data model
