# Back-in-Stock Prototype — CI/CD Pipeline Documentation

[![CI/CD Pipeline](https://github.com/lorenaborges256/back-in-stock-prototype-shopify/actions/workflows/ci.yml/badge.svg)](https://github.com/lorenaborges256/back-in-stock-prototype-shopify/actions/workflows/ci.yml)
[![Node](https://img.shields.io/badge/Node.js-22.x-339933?logo=nodedotjs)](https://nodejs.org/)
[![Cloud Run](https://img.shields.io/badge/Cloud%20Run-Deployed-4285F4?logo=googlecloud)](https://console.cloud.google.com/run)
[![MongoDB Atlas](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb)](https://cloud.mongodb.com/)

> **Note:** For the original prototype documentation (ERD, data model, API endpoints and local Docker Compose setup), see **[README_V1.md](/README_V1.md)**.

**Course:** DEV1004 — DevOps Principles and Practices — Assessment 3  
**Student:** Lorena Borges Amaral (ID: 16097) — Coder Academy / AIT  
**Repository:** https://github.com/lorenaborges256/back-in-stock-prototype-shopify  
**Cloud:** Google Cloud Platform (Cloud Run, `australia-southeast1`) | **Database:** MongoDB Atlas  

---

## 1. Project Overview

The **Back-in-Stock Prototype** is a backend API for an e-commerce platform. The original idea was for customers to register their interest in out-of-stock products and automatically receive an email notification when the item is back in stock. Because of limited development time, the email sending part was deferred to future work — this prototype instead delivers the core backend logic (request registration, validation, inventory-event matching and MongoDB persistence) and serves as the real application used to build this CI/CD pipeline.

| What was built | Technology | Evidence |
| --- | --- | --- |
| 10 automated tests | Vitest + Supertest | `tests/` folder + test artifact |
| Containerised app | Docker (Node 22 Alpine) | `Dockerfile`, non-root user |
| CI/CD pipeline | GitHub Actions | 2 jobs: test → deploy |
| Image registry | Google Artifact Registry | Versioned images tagged with git SHA |
| Cloud hosting | Google Cloud Run (serverless) | Live HTTPS service |
| Database | MongoDB Atlas | `back_in_stock_prototype` DB |
| Secure auth | Workload Identity Federation | Keyless OIDC (no JSON keys) |
| Secrets | GitHub Actions Secrets | `MONGODB_URI` stored encrypted |

---

## 2. What is CI/CD and Why I Used It

**Continuous Integration (CI)** is the practice of automatically testing code every time it changes. In my pipeline, every pull request and every push to `main` runs 10 automated tests in under 15 seconds. If a test fails, the build goes red and the problem is found immediately — before the code is merged. This avoids the classic "it works on my machine" problem, because tests always run in a clean, reproducible Ubuntu environment using `npm ci` with the exact dependencies locked in `package-lock.json`.

**Continuous Deployment (CD)** takes it one step further: once all tests pass on the `main` branch, the pipeline automatically builds a Docker image and deploys the new version straight to Google Cloud Run, with no manual steps. This eliminates human errors during deployment (like forgetting an environment variable or using the wrong port), and every release is traceable back to an exact git commit.

My two stages are connected so that **deployment only happens if the test job passes first** (`needs: test` in the workflow):

![CI/CD Pipeline simple high-level flow Diagram](_img/cicd/auto_pipeline.drawio.png)

---

## 3. How the Pipeline Works

The workflow is defined in `.github/workflows/ci.yml` and has two jobs:

1. **`test` job (CI):** checks out the repository, sets up Node.js, installs
   dependencies with `npm ci`, and runs the automated test suite. Test output
   is uploaded as a downloadable artifact with 30-day retention.

2. **`deploy` job (CD):** authenticates to Google Cloud using Workload
   Identity Federation, builds and pushes a Docker image tagged with the
   commit SHA, and deploys it to Google Cloud Run. It then checks the
   `/health` endpoint and uploads a deployment summary.

![Detailed stage-by-stage CI/CD Pipeline Diagram](_img/cicd/pipeline_diagram.drawio.png)

The test job runs for pull requests targeting `main`, pushes to `main`,
manual runs, and the weekly schedule.

Deployment occurs only when the tests pass, the workflow is running on
`main`, and the triggering event is either a push or a manual run.
Pull-request runs and scheduled runs do not deploy.

The manual trigger (`workflow_dispatch`) allows the workflow to be run on
demand. A manual run on `main` tests and deploys; a manual run on another
branch tests only.

The weekly schedule runs on Mondays at 03:00 UTC. It runs the test job
against the default branch and skips deployment. This provides a recurring
check that the existing test suite still passes in the CI environment.

---

## 4. Cloud Architecture

The cloud architecture connects five main environments: the developer workstation, GitHub, Google Cloud Platform, MongoDB Atlas, and the end users. The GitHub repository triggers a GitHub Actions runner that authenticates to Google Cloud via keyless Workload Identity Federation, pushes versioned container images to Google Artifact Registry, and deploys new revisions to Google Cloud Run in the Sydney region (australia-southeast1). Cloud Run executes the containerised API and securely connects over TLS to a managed MongoDB Atlas database using credentials scoped strictly to the back_in_stock_prototype database. All services emit logs into Google Cloud Logging for observability, and end users interact with the application over HTTPS.

![Cloud Architecture Diagram](_img/cicd/cloud_architecture_diagram.drawio.png)

![Google Cloud Run — Versioned Revision History](_img/cicd/cloud_run_revisions.png)

### Development and Deployed Application Scope

The inventory-event endpoint (`POST /api/inventory-events`) is a
development-only fixture used to simulate inventory updates. The
application mounts this route only when `NODE_ENV=development`.

The CI/CD pipeline deploys Cloud Run with `NODE_ENV=production`, so the
inventory-event fixture is not available in the deployed service.
Requests to that route in production return the application's not-found
response.

The deployed prototype exposes the health endpoint and the
notification-request endpoint. It does not receive live Shopify webhooks
or provide a production inventory-event ingestion endpoint.

Inventory matching can be demonstrated in the local development
environment using simulated events. Live Shopify integration and email
delivery remain future work.

## 5. Tools and Services Used (and Why)

| Tool | What it does in this project | Why I chose it over alternatives |
| --- | --- | --- |
| **GitHub Actions** | Runs the test and deploy workflow | Free (2,000 min/month), built directly into GitHub where my code already lives, no server to maintain — better for a student project than Jenkins (self-hosted) or GitLab CI (would need moving the repo). |
| **Docker** | Packages the app into a reproducible container image | Guarantees the same behaviour locally, in CI, and in the cloud. Better than deploying raw code to a VM because the entire environment is version-controlled. |
| **Google Artifact Registry** | Stores and versions Docker images | Native to GCP, lets me keep an immutable image per commit for revision history and easy rollbacks. |
| **Google Cloud Run** | Hosts the containerised API | Serverless, scales to zero so cost is $0 when idle, keeps a versioned revision of every deployment with one-click rollbacks. I chose it over AWS EC2 because EC2 is always-on (paid) and requires server maintenance, and over Heroku which no longer has a free tier. |
| **MongoDB Atlas** | Hosted database | Managed backups, free shared cluster, already in use for class. I created a separate `back_in_stock_prototype` database and a dedicated user (`backinstock_user`) with permissions limited to this database only. |
| **Vitest + Supertest** | Runs the 10 automated tests | My app uses ES modules (`import/export`, `"type": "module"`). Jest has known issues with ESM, while Vitest supports it natively out of the box and runs tests in under a second. |
| **Workload Identity Federation** | Authenticates GitHub Actions to GCP | Keyless OIDC — short-lived tokens instead of permanent JSON keys. Google actually blocks key creation by default for security, so this was both the recommended and more secure choice. |

---

## 6. Security

- **No secrets in git:** `MONGODB_URI` is stored as an encrypted GitHub repository secret and injected at deploy time.

![GitHub Actions Secrets and Variables](_img/cicd/GitHubActions_Secrets.png)

- **Least privilege:** the deploy service account only has the three roles it needs (`run.admin`, `artifactregistry.writer`, `serviceAccountUser`).
- **Database isolation:** the database user can only read/write to `back_in_stock_prototype`, not the other databases on the same cluster.

![GMongoDB Atlas Database User](_img/cicd/db_backinstock_user.png)

- **Non-root container:** the Docker image runs as the unprivileged `node` user.
- **Minimal workflow permissions:** the workflow only requests `contents: read` and `id-token: write`.
---

## 7. How to Run and Verify

```bash
# Clone and run tests locally
git clone https://github.com/lorenaborges256/back-in-stock-prototype-shopify.git
cd back-in-stock-prototype-shopify
npm install
npm test

# Check the live deployment
curl https://back-in-stock-api-571099921877.australia-southeast1.run.app/health
```
### Automated Test Coverage and Limitations

The automated suite contains 10 tests across three files:

- `health.test.js` checks the health response and handling of unknown routes.
- `notifications.test.js` checks valid notification requests, duplicate
  request handling, and validation of email and consent.
- `inventoryEvents.test.js` checks inventory-event service behaviour for
  positive stock, duplicate events, and zero stock.

The health and notification tests exercise the Express application using
Supertest. The inventory-event tests call the service directly; they do
not exercise the development-only inventory HTTP endpoint.

Database-related tests mock Mongoose model operations. They do not
connect to a real MongoDB database. Passing results therefore demonstrate
the tested HTTP responses and service behaviour under controlled mocked
conditions, but do not verify real database writes, indexes, persistence,
or complete end-to-end restock processing.

The deployment health check confirms that the deployed API responds with
HTTP 200 at `/health`. Because this endpoint returns a static application
status, it is not a database-readiness check and does not prove that
notification records were persisted or that restock processing completed.

![Evidence /health endpoint with HTTP 200](_img/cicd/health_http200.png)

To inspect deployment evidence, open a successful push or manual workflow
run on `main` and confirm that both the test and deploy jobs succeeded.
The run provides downloadable `test-results` and `deployment-summary`
artifacts.

Scheduled runs provide testing evidence only: the test job runs and the
deploy job is intentionally skipped. A successful scheduled run should
not be presented as evidence of a new deployment.

![CI/CD Pipeline Success evidence - GitHub Actions run page with both jobs green + 2 artifacts](_img/cicd/pipeline_success_artifacts.png)


---

## 8. Problems I Solved During Implementation

1. **Service account keys blocked:** Google's security policy (`iam.disableServiceAccountKeyCreation`) blocks creating JSON keys. Instead of disabling the policy, I switched to Workload Identity Federation (keyless OIDC), which is Google's recommended approach.
2. **Cloud Run reserved PORT variable:** Passing `PORT=3001` inside `--set-env-vars` failed because Cloud Run reserves `PORT` as a system variable. I removed it from `--set-env-vars` and used the `--port 3001` flag instead.
3. **MongoDB permission denied:** The first deployment succeeded but the container crashed at startup because the Atlas user only had permissions for a different database name. I updated the user privileges in Atlas to `readWrite` on `back_in_stock_prototype` and re-ran the job — it passed immediately.
4. **Action deprecation warnings:** `google-github-actions/auth` and `setup-gcloud` showed Node 20 deprecation warnings on the GitHub runner. I upgraded both from `@v2` to `@v3`, leaving the pipeline 100% green with zero warnings.

---

## 9. References

- GitHub Actions documentation: https://docs.github.com/actions
- Google Cloud Run documentation: https://cloud.google.com/run/docs
- Workload Identity Federation: https://cloud.google.com/iam/docs/workload-identity-federation
- MongoDB Atlas documentation: https://www.mongodb.com/docs/atlas/
- Vitest documentation: https://vitest.dev/
