# 0003: Separate read-only plan and write apply identities

- **Status:** Accepted (plan app not yet created)
- **Date:** 2026-11-08

## Context
`terraform plan` runs on every pull request, including code that hasn't been reviewed. If the plan job holds write credentials, a malicious or careless PR can change the tenant before anyone approves it.

## Decision
Two Okta API Services apps, each bound to its own GitHub environment:

| | `terraform-plan` | `terraform-apply` |
|---|---|---|
| Scopes | read scopes only | `okta.groups.manage`, `okta.users.manage` |
| Admin role | Read-Only Administrator | Organization Administrator |
| GitHub environment | `okta-plan` | `okta-apply`, `main` only, required reviewer |
| Runs on | `pull_request` | push to `main` |

## Consequences
- PRs can only read the tenant.
- Two keys to rotate instead of one.
- Moving `client_id` and `scopes` into variables keeps the provider config identical for both identities.
