# Docs

Design decisions and runbooks for okta-as-code. The Terraform code in `terraform/` is the source of truth for what the tenant looks like; these docs record **why** it looks that way and **how** the surrounding infrastructure was built.

## Architecture decision records (ADRs)

One short file per decision. When a decision changes, write a new ADR that supersedes the old one instead of editing history.

| # | Decision | Status |
|---|----------|--------|
| [0001](adr/0001-public-repo-for-ci.md) | Run CI in the public repo, keep a private lab repo for scratch work | Accepted |
| [0002](adr/0002-okta-api-services-app-auth.md) | Authenticate Terraform with an Okta API Services app (private key JWT), not an API token | Accepted |
| [0003](adr/0003-plan-apply-split.md) | Separate read-only plan and write apply identities | Accepted |
| [0004](adr/0004-gcs-remote-state.md) | Remote state in a regional, versioned GCS bucket | Accepted |
| [0005](adr/0005-github-oidc-workload-identity-federation.md) | GitHub Actions reaches GCP through Workload Identity Federation, no JSON keys | Accepted |
| [0006](adr/0006-no-local-apply.md) | No local apply; the pipeline is the only writer | Accepted |
| [0007](adr/0007-workflow-security-rules.md) | GitHub Actions workflow security rules | Accepted |
| [0008](adr/0008-pin-terraform-version.md) | Pin the Terraform version in CI | Accepted |

New ADR: copy [adr/template.md](adr/template.md).

## Runbooks

- [GCP bootstrap for remote state and CI](runbooks/gcp-bootstrap.md)
- [Create the read-only terraform-plan Okta app](runbooks/okta-plan-app.md)
