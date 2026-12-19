# 0004: Remote state in a regional, versioned GCS bucket

- **Status:** Accepted
- **Date:** 2026-11-08

## Context
CI runners are ephemeral, so local state would be lost after every run. State can also contain sensitive values and must be locked so two runs can't write at once.

## Decision
Use the `gcs` backend with a dedicated bucket:
- Regional (`us-west1`), which falls under the Always Free storage tier
- Uniform bucket-level access, public access prevention enforced
- Object versioning, 7-day soft delete, and a lifecycle rule that deletes old noncurrent versions
- A dedicated service account holding `roles/storage.objectAdmin` **on the bucket only**, with no project-level roles

```hcl
backend "gcs" {
  bucket = "<state-bucket>"
  prefix = "okta"
}
```

## Alternatives considered
- **Multi-region bucket:** more durability than a lab needs; versioning and soft delete cover the realistic failure (a bad write or accidental delete).
- **Terraform Cloud / HCP:** adds another vendor and hides the IAM work this project is meant to show.

## Consequences
- The GCS backend locks state natively, with no extra lock table.
- The bucket and service account are bootstrap resources made by hand (see [runbook](../runbooks/gcp-bootstrap.md)), because Terraform can't create the bucket that holds its own state.
