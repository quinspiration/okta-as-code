# 0008: Pin the Terraform version in CI

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The remote state was first written by Terraform 1.16.3. A newer Terraform may upgrade the state format, after which older versions can't read it.

## Decision
CI installs Terraform `1.16.3` (or `~> 1.16`). Local versions must match. `required_version` in `versions.tf` stays as the lower bound.

## Consequences
Upgrading Terraform is a deliberate PR, not a side effect of a runner image update.
