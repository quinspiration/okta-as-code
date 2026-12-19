# Runbook: GCP bootstrap for remote state and CI

These resources are created by hand once, because Terraform can't create the bucket that holds its own state. Verify each step with a read-only command before moving on.

Placeholders: `<PROJECT_ID>`, `<PROJECT_NUMBER>`, `<BUCKET>`, `<SA>` (= `terraform-state@<PROJECT_ID>.iam.gserviceaccount.com`), `<OWNER>/<REPO>`.

## 1. Enable APIs
```bash
gcloud services enable iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com storage.googleapis.com --project=<PROJECT_ID>
```
Verify: `gcloud services list --enabled --project=<PROJECT_ID>`

## 2. State bucket
Create a regional bucket (`us-west1`) with uniform access, public access prevention, versioning, a 7-day soft delete, and a lifecycle rule that deletes noncurrent versions (keeps 10 newer or 30 days).

Verify: `gcloud storage buckets describe gs://<BUCKET>`

## 3. Service account with bucket-only access
```bash
gcloud iam service-accounts create terraform-state --project=<PROJECT_ID>
gcloud storage buckets add-iam-policy-binding gs://<BUCKET> --member=serviceAccount:<SA> --role=roles/storage.objectAdmin
```
Do not grant project-level roles.

Verify: `gcloud storage buckets get-iam-policy gs://<BUCKET>`

## 4. Workload Identity pool and GitHub OIDC provider
```bash
gcloud iam workload-identity-pools create github --location=global --display-name="GitHub Actions" --project=<PROJECT_ID>
gcloud iam workload-identity-pools providers create-oidc <REPO> --location=global --workload-identity-pool=github --issuer-uri=https://token.actions.githubusercontent.com --attribute-mapping=google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.ref=assertion.ref --attribute-condition="assertion.repository=='<OWNER>/<REPO>'" --project=<PROJECT_ID>
```
Verify: `gcloud iam workload-identity-pools providers describe <REPO> --location=global --workload-identity-pool=github --project=<PROJECT_ID>`

## 5. Let the repo impersonate the service account
```bash
gcloud iam service-accounts add-iam-policy-binding <SA> --role=roles/iam.workloadIdentityUser --member="principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github/attribute.repository/<OWNER>/<REPO>"
```
Verify: `gcloud iam service-accounts get-iam-policy <SA>`

## 6. Add the backend and init
Put the `backend "gcs"` block **inside** `terraform {}` in `versions.tf`, then run `terraform fmt` and `terraform init`.

Gotcha: a `backend` block outside `terraform {}` fails to parse.

Verify: `gcloud storage cat gs://<BUCKET>/okta/default.tfstate` shows `"serial": 1` and `"resources": []`.

## Values the workflows need
- Workload identity provider: `projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github/providers/<REPO>`
- Service account: `<SA>`
