# 0001: Run CI in the public repo, keep a private lab repo for scratch work

- **Status:** Accepted
- **Date:** 2026-11-08

## Context
The CI design depends on GitHub environments with environment secrets and required reviewers. Required reviewers on environments are free on public repos but need a paid plan on private repos. There is also a separate private repo (`okta-tf-lab`) used for experiments.

## Decision
Build the production-style pipeline in this public repo. Keep `okta-tf-lab` as a scratch space for exploratory work that shouldn't land in the portfolio history.

## Alternatives considered
- **Pipeline in the private lab repo:** loses required reviewers on the apply environment, which is the control that matters most.

## Consequences
- Workflow logs and plan output are public. Treat every log line as public (see [0007](0007-workflow-security-rules.md)).
- Secrets live only in environment-scoped secrets, never in the repo or in logs.
