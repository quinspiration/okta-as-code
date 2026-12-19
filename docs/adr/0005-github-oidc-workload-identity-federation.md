# 0005: GitHub Actions reaches GCP through Workload Identity Federation

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
CI needs to read and write the state bucket. A service account JSON key stored as a GitHub secret is a long-lived credential that can leak and must be rotated by hand.

## Decision
Use Workload Identity Federation. GitHub issues a short-lived OIDC token per job; Google STS exchanges it for a federated token, which impersonates the state service account.

- Pool `github`, OIDC provider with issuer `https://token.actions.githubusercontent.com`
- Attribute mapping: `google.subject=assertion.sub`, `attribute.repository=assertion.repository`, `attribute.ref=assertion.ref`
- Attribute condition: `assertion.repository=='quinspiration/okta-as-code'`
- The service account's only IAM binding: `roles/iam.workloadIdentityUser` for `principalSet://.../attribute.repository/quinspiration/okta-as-code`
- Workflows use `google-github-actions/auth` with `permissions: id-token: write`

## Consequences
- There is no GCP secret stored anywhere.
- Hardening to do: match on `assertion.repository_id` (and owner ID) instead of the repo name, because a deleted repo name can be re-registered by someone else.
