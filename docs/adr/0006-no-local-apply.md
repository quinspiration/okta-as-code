# 0006: No local apply; the pipeline is the only writer

- **Status:** Accepted
- **Date:** 2026-11-08

## Context
A local `terraform plan` against the new org showed 14 to add. Applying locally would create state and objects outside the reviewed path.

## Decision
The first and every later apply runs from the pipeline, with state in GCS from the start. Local use is limited to `fmt`, `validate`, and (temporarily) `plan`.

## Consequences
- The PR history is the full change log for the tenant.
- Local Okta credentials exist only for one-time testing, then are removed.
