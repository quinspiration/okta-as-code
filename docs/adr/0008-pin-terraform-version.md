# 0008: Pin the Terraform version in CI

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The remote state was first written by Terraform 1.16.3. A newer Terraform may upgrade the state format, after which older versions can't read it.

## Decision
CI installs Terraform `1.16.3`, and local versions should match. `required_version` in `versions.tf` is `~> 1.16.3`, which allows 1.16 patch releases but blocks 1.17 and later.

## Consequences
Upgrading Terraform is a deliberate PR, not a side effect of a runner image update.
