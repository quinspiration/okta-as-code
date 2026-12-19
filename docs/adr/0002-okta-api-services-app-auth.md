# 0002: Authenticate Terraform with an Okta API Services app, not an API token

- **Status:** Accepted
- **Date:** 2026-11-08

## Context
An SSWS API token inherits the full permissions of the admin who created it, never expires while that admin is active, and is a bearer secret. That is the opposite of how a production identity pipeline should authenticate.

## Decision
Use an Okta **API Services** app with an Okta-generated client ID and **private key JWT** client authentication (OAuth 2.0 client credentials). Okta stores only the public key; the private key PEM is the single secret. Access is bounded twice: by the granted `okta.*` OAuth scopes and by the admin role assigned to the app.

The provider reads credentials from the environment: `OKTA_API_CLIENT_ID`, `OKTA_API_PRIVATE_KEY_ID`, `OKTA_API_PRIVATE_KEY`, `OKTA_API_SCOPES`. `OKTA_API_TOKEN` must be unset.

## Alternatives considered
- **SSWS API token:** too broad, long-lived, tied to a person.
- **Client-ID metadata document (CIMD):** not needed; an Okta-generated client ID is simpler.
- **Supplying the key as a JWK:** not needed; Okta holds the public key and the provider takes the PEM.

## Consequences
- Access tokens are short-lived and scoped.
- The PEM is stored in a password manager and in GitHub environment secrets only; it does not stay in the local shell.
