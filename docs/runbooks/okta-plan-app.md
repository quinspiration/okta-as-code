# Runbook: create the read-only terraform-plan Okta app

- **Status:** Done (2026-11-21)

Implements [ADR 0003](../adr/0003-plan-apply-split.md).

1. Admin console → Applications → Create App Integration → **API Services**. Name it `terraform-plan`.
2. Client authentication: **Public key / Private key**. Have Okta generate the key and save the private key PEM straight to the password manager.
3. **Okta API Scopes:** grant only read scopes for the resources Terraform manages (for example `okta.groups.read`, `okta.users.read`).
4. **Admin roles:** assign **Read-Only Administrator**.
5. Verify the credentials before putting them in GitHub, using a throwaway config in `/tmp` with `data "okta_groups" "all" {}`:
   - with the granted read scopes, `plan` lists the org's groups
   - with an ungranted scope (e.g. `okta.groups.manage`), `plan` fails with `Empty access token`

   Then delete the throwaway config and unset the variables.
6. Put the PEM in GitHub environment `okta-plan` as a secret; put the client ID and scopes in environment `vars`.

Notes:
- With empty state and no data sources, `terraform plan` never contacts Okta, so it passes even with bad credentials. The `okta_group` lookup in `terraform/okta/data.tf` forces a real login on every plan.
