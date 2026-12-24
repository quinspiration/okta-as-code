# 0007: GitHub Actions workflow security rules

- **Status:** Accepted
- **Date:** 2026-11-08

## Decision
- Plan on `pull_request`; apply on push to `main`.
- **Never use `pull_request_target`.** It runs with the base repo's secrets and a write token, so checking out PR code under it lets a fork run arbitrary code with secrets.
- Default `permissions: contents: read`; add `id-token: write` only on jobs that authenticate to GCP.
- Pin third-party actions to full commit SHAs, not tags.
- Require approval for workflows from fork PRs.
- Protect `main`; every change goes through a PR.
- Treat all logs as public. Never echo secrets or full plan output that could contain sensitive values.
