# Tasks: Deploy v1 (Phase 14)

Plan: [`tasks/plan.md`](plan.md). Spec: [`SPEC-deploy-v1.md`](../SPEC-deploy-v1.md).
"Old plan" means `specs/2026-10-22-deploy-v1/plan.md`, which holds the
exact commands. Placeholders like `$ACCOUNT_ID` stand in for real AWS
values; none go into the repo.

A task is done when all its acceptance-criteria and verification boxes
are ticked; a checkpoint is passed when its boxes are ticked.

## Phase 1: Container

### Task 1: Harden `ALLOWED_ORIGINS` parsing

**Description:** The health/CORS slice (#25) added configurable CORS
origins. A code review (`specs/2026-10-22-deploy-v1/code-review-findings.md`,
items 1 to 4) found that bad values fail silently. Fix them before anything
is deployed.

**Acceptance criteria:**
- [ ] An empty, whitespace-only or comma-only `ALLOWED_ORIGINS` raises a clear error at startup.
- [ ] A trailing slash is stripped, so `https://x.cloudfront.net/` matches the browser's `Origin`.
- [ ] `*` and entries without a scheme are rejected.
- [ ] Tests build the default app from explicit `Settings()` after `monkeypatch.delenv`, so the ambient environment can't flip them.
- [ ] Tests cover empty, whitespace-only, single-value, trailing-slash, `*` and unset-means-local-defaults.

**Verification:**
- [ ] `uv run pytest tests/test_api.py`
- [ ] `./check.sh`

**Dependencies:** None
**Files likely touched:** `api/settings.py`, `tests/test_api.py`
**Estimated scope:** S

### Task 2: Dockerfile, `.dockerignore`, linux/amd64 build

**Description:** Package the API as an image that runs the same Python
version as CI, with the Lambda Web Adapter included. Contents are in old
plan, slice 1 steps 2 to 4.

**Acceptance criteria:**
- [ ] `Dockerfile` and `.dockerignore` exist at the repo root.
- [ ] The base image and the `uv` image are pinned to specific versions, not `latest`.
- [ ] `docker build --platform linux/amd64 --provenance=false -t fit-balance-api .` succeeds from a clean checkout.
- [ ] The image excludes `.git`, `.env`, `data`, `web`, tests and caches.

**Verification:**
- [ ] The build command above exits 0.
- [ ] `./check.sh`

**Dependencies:** Task 1 (soft: so the image ships the hardened settings)
**Files likely touched:** `Dockerfile`, `.dockerignore`
**Estimated scope:** S

### Task 3: Verify the container locally

**Description:** Prove the image behaves like the local API before touching
AWS. Steps are in old plan, slice 1 step 5. Needs Docker running.

**Acceptance criteria:**
- [ ] `/health` and `/garments` answer from the container.
- [ ] A request from `http://localhost:5173` gets an `access-control-allow-origin` header; one from another origin does not.
- [ ] With `npm run dev` pointed at the container, measurements, advice, a verdict and the avatar all work.

**Verification:**
- [ ] The `curl` commands in the old plan give the expected output.
- [ ] Manual walk-through of the web app against the container.

**Dependencies:** Task 2
**Files likely touched:** none (verification only)
**Estimated scope:** S

### Checkpoint: container
- [ ] `./check.sh` green; container behaves like the local API; CORS allows the dev origin and refuses another.
- [ ] Review with human before proceeding.

## Phase 2: API live

### Task 4: AWS account, CLI and budget alert

**Description:** Set up the AWS account and tooling. Starts early because
signup can take time; it does not depend on the container tasks. Steps and
JSON are in old plan, slice 2 step 1.

**Acceptance criteria:**
- [ ] Root user has MFA; a daily-use admin user exists; one region is chosen and noted.
- [ ] `aws sts get-caller-identity` works from the terminal.
- [ ] A monthly budget of 5 USD exists with alerts at 20 and 100 percent.
- [ ] The budget JSON files, which hold an email address, are outside the repo.

**Verification:**
- [ ] `aws budgets describe-budgets --account-id $ACCOUNT_ID` lists the budget.

**Dependencies:** None (can start in parallel with tasks 1 to 3)
**Files likely touched:** none in the repo
**Estimated scope:** M

### Task 5: ECR repository and image push

**Description:** Create the image registry and push the first version from
the local machine. Old plan, slice 2 step 2.

**Acceptance criteria:**
- [ ] ECR repository `fit-balance-api` exists in the chosen region.
- [ ] The image is pushed with a version tag (`v1`), not `latest`.

**Verification:**
- [ ] `aws ecr list-images --repository-name fit-balance-api` shows `v1`.

**Dependencies:** Tasks 3, 4
**Files likely touched:** none in the repo
**Estimated scope:** S

### Task 6: Lambda function with a concurrency cap

**Description:** Create the execution role and the function from the image,
with a small reserved concurrency as the cost guard. Old plan, slice 2
step 3.

**Acceptance criteria:**
- [ ] The function runs from the `v1` image with 512 MB memory and a 30 s timeout.
- [ ] `ALLOWED_ORIGINS` is set (a local origin for now).
- [ ] Reserved concurrency is set (4 in the old plan). If AWS refuses, what it said is recorded under this task.

**Verification:**
- [ ] `aws lambda get-function-configuration` and `get-function-concurrency` show the settings.

**Dependencies:** Task 5
**Files likely touched:** none in the repo
**Estimated scope:** M

### Task 7: Function URL, live checks, cold-start time

**Description:** Expose the function publicly with no AWS auth (the app has
no login) and check it works. Old plan, slice 2 steps 4 to 6.

**Acceptance criteria:**
- [ ] The Function URL exists with auth `NONE` and its own CORS option left off.
- [ ] Both required permissions are added; without them the URL returns 403.
- [ ] `/health` and one scoring endpoint answer at the live address.
- [ ] The first-request (cold start) time and the region are recorded for the README.

**Verification:**
- [ ] `time curl -s ${URL}health` and `curl -s ${URL}garments | head -c 200`.
- [ ] A 500 or 502 is debugged from `aws logs tail /aws/lambda/fit-balance-api`.

**Dependencies:** Task 6
**Files likely touched:** none in the repo
**Estimated scope:** S

### Checkpoint: API live
- [ ] Live `/health` and a scoring call answer; budget alert exists; concurrency cap visible in the function configuration.
- [ ] Review with human before proceeding.

## Phase 3: Web live

### Task 8: S3 bucket and CloudFront serving the web build

**Description:** Host the built web app on a private S3 bucket behind
CloudFront (origin access control, HTTPS only, default domain). Old plan,
slice 3 steps 1 and 2.

**Acceptance criteria:**
- [ ] The bucket is private and CloudFront is the only reader.
- [ ] The web app is built with `VITE_API_BASE` set to the live API address (this is public; no secrets) and uploaded.
- [ ] The CloudFront address loads the page.

**Verification:**
- [ ] The CloudFront address returns the page; the bucket URL does not.

**Dependencies:** Task 7
**Files likely touched:** none in the repo
**Estimated scope:** M

### Task 9: Allow the CloudFront origin and verify end to end

**Description:** Point the API's allowed origins at the CloudFront address
and run the full walk-through. Old plan, slice 3 steps 3 and 4.
`update-function-configuration --environment` replaces all variables, so
list every one.

**Acceptance criteria:**
- [ ] `ALLOWED_ORIGINS` is the CloudFront address with no trailing slash.
- [ ] A verdict for the default inputs matches the local one.
- [ ] The browser console shows no CORS errors; a page on another address is blocked.

**Verification:**
- [ ] Manual walk-through with the console open (`specs/2026-10-22-deploy-v1/validation.md`, manual checks 2 and 3).

**Dependencies:** Task 8
**Files likely touched:** none in the repo
**Estimated scope:** S

### Checkpoint: web live
- [ ] The live web address works against the live API with no CORS errors, and a verdict for default inputs matches the local one.
- [ ] Review with human before proceeding.

## Phase 4: Automation and docs

### Task 10: GitHub OIDC role for deploys

**Description:** Let GitHub Actions deploy without stored AWS keys: an
identity provider for GitHub and a role limited to this repository and
`main`, with only the permissions needed. Old plan, slice 4 step 1.

**Acceptance criteria:**
- [ ] The role can push to ECR, update the function, write to the bucket and invalidate the CloudFront cache, and nothing else.
- [ ] The trust condition names this repository and branch.
- [ ] A throwaway workflow run assumes the role successfully.
- [ ] No AWS access keys are in the repository or in GitHub secrets.

**Verification:**
- [ ] The throwaway run's "who am I" step shows the role.
- [ ] The repository's secrets list has no AWS keys.

**Dependencies:** Task 9
**Files likely touched:** a temporary workflow file, removed after the test
**Estimated scope:** M

### Task 11: Deploy workflow (API and web jobs)

**Description:** A GitHub Actions workflow that runs only after the existing
CI passes on `main`, with an API job and a web job. Old plan, slice 4 steps
2 to 4. The existing CI workflow and branch protection stay as they are.

**Acceptance criteria:**
- [ ] API job: build, push to ECR tagged with the commit, update the function, call `/health`, fail if it does not answer.
- [ ] Web job: build with the live API address, sync to the bucket, invalidate the cache, fail if the live page does not load.
- [ ] Merging a trivial change updates both parts with no manual step.

**Verification:**
- [ ] Merge a trivial docs change; see the new image tag on the function and an updated web file.

**Dependencies:** Task 10
**Files likely touched:** `.github/workflows/deploy.yml`
**Estimated scope:** M

### Task 12: Docs and close-out

**Description:** Record the deployed state and fold the delta spec into
`SPEC.md`. (Old plan slice 5 is superseded by this task: its
`architecture.md`, `doc-audit` and `changelog` steps no longer apply.)

**Acceptance criteria:**
- [ ] README has the live link, a screenshot and one line on cold starts, written as for real users.
- [ ] `SPEC-deploy-v1.md` is folded into `SPEC.md` (deployment in Tech Stack, Commands and Project Structure), which becomes V2; the delta's status line becomes `Status: implemented`.
- [ ] `docs/project_docs/architecture-overview.md` shows the deployed shape.
- [ ] Roadmap marks Phase 14 shipped.
- [ ] Any command still needed from `specs/2026-10-22-deploy-v1/plan.md` is in `docs/project_docs/phase14-deploy-guide.md`; then the old folder is deleted and `SPEC.md`'s Project Structure line for it removed.

**Verification:**
- [ ] `./check.sh` is green; the live link in the README loads.

**Dependencies:** Task 11
**Files likely touched:** `README.md`, `SPEC.md`, `SPEC-deploy-v1.md`, `docs/project_docs/architecture-overview.md`, `docs/project_docs/phase14-deploy-guide.md`, `specs/roadmap.md`, `specs/2026-10-22-deploy-v1/` (deleted)
**Estimated scope:** M

### Checkpoint: complete
- [ ] A merge to `main` updates the live app with no manual step; roadmap shows Phase 14 shipped.
- [ ] All acceptance criteria in `SPEC-deploy-v1.md` met.
