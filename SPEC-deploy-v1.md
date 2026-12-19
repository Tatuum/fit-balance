# Spec Delta: Deploy v1 (Phase 14)

Status: approved

## Objective

Put fit-balance on the public internet: the API and the web app, each at an
HTTPS address, with the live link and a screenshot in the README.

- **User:** anyone with the link. No login, no stored user data.
- **Why:** the engine, API and web app are shipped but only run on the
  owner's machine.
- **Owner goal:** learn deployment skills. The process matters as much as
  the result, so each step is manual first and explained before it is
  automated.
- **Success looks like:** a stranger opens the live address, enters
  measurements, and gets the same verdict the local app gives.

Implements roadmap Phase 14. The earlier per-feature spec for this phase,
`specs/2026-10-22-deploy-v1/`, stays until Phase 14 ships: its `plan.md`
holds the exact commands that `tasks/todo.md` points to. If a command
there turns out wrong, the fix goes in the task in `tasks/todo.md`, which
wins over the old plan.

## Current Behavior

See [`SPEC.md`](SPEC.md). The API and web app run only locally
(`uv run uvicorn …` on `:8000`, `npm run dev` on `:5173`). Already in
place for this change: `GET /health` on the API and the configurable CORS
list (`Settings.allowed_origins`, env var `ALLOWED_ORIGINS`), merged in
#25.

## New Behavior

**Hosting: option A, AWS serverless** (chosen by the owner; B and C kept
for the record).

| Option | API | Web | Setup effort | Cost at idle | Teaches |
|---|---|---|---|---|---|
| A. AWS serverless | Docker image on Lambda (Function URL) | S3 + CloudFront | High | About 0 | Containers, registries, IAM, CDN, OIDC |
| B. PaaS + static host | Render / Fly / Railway | Netlify / Cloudflare Pages / Vercel | Low | Free tier | Containers, env config, CI deploy |
| C. One container | One image serves API and web | (same image) | Lowest | Low | Containers only; API and web deploy together |

Option A gives two addresses, HTTPS, no secrets at runtime, and costs about
nothing when idle.

- **API:** a Docker image (Python 3.11, same as CI) with the Lambda Web
  Adapter, stored in ECR, running on Lambda behind a public HTTPS Function
  URL.
- **Web:** built with `VITE_API_BASE` (`web/src/lib/api.ts`) set to the
  live API address, served as static files from a private S3 bucket
  behind CloudFront.
- **CORS:** `ALLOWED_ORIGINS` names the CloudFront address only.
- **Cost guard:** an AWS budget alert and a reserved-concurrency cap on
  the function.
- **Automation:** after the manual deploy, a GitHub Actions workflow
  deploys merges to `main` using GitHub OIDC (no stored AWS keys).

New files: `Dockerfile` and `.dockerignore` at the repo root,
`.github/workflows/deploy.yml`.

New command:

```
Web build:  cd web && VITE_API_BASE=<live API address> npm run build
```

AWS deploy commands (container build for linux/amd64, push to the
registry, Lambda update, S3 upload, CloudFront cache invalidation) are in
the tasks, one at a time.

## Success Criteria

1. The API is reachable over HTTPS; `GET /health` returns a small success
   response and does no work.
2. All existing API routes behave the same as locally.
3. The web app loads at its own HTTPS address, and a verdict for the default
   inputs equals the local verdict.
4. The API accepts browser requests from the web app's address and from no
   other site; the browser console shows no CORS errors on the live app.
5. Bad `ALLOWED_ORIGINS` values (empty, `*`, no scheme) fail loudly at
   startup; a trailing slash is normalized. Covered by tests.
6. No secrets in the repo, the image or the web build.
7. A cost guard exists: an AWS budget alert, and a cap on concurrent Lambda
   executions (if a new account's limits refuse the cap, the budget alert is
   the fallback and the refusal is recorded).
8. First deploy is done by hand and written up step by step, so it can be
   repeated.
9. Automation: a merged PR reaches the live addresses with no manual step,
   updating whichever part changed.
10. The README has the live link, a screenshot, and one line on slow first
    requests (Lambda cold start).
11. `./check.sh` is green; roadmap marks Phase 14 shipped.

Must not change: the engine, any API response, and the local dev setup.

## Boundaries

Inherits `SPEC.md`'s boundaries. Additions:

- **Always:** explain a new cloud or Docker term in one line before using
  it.
- **Ask first:** creating or changing any cloud resource.
- **Never:** use `*` as an allowed origin; store long-lived cloud keys in
  the repo or in GitHub secrets; commit AWS account IDs; add features to
  the app in this change.

## Out of Scope (Deferred)

- Photo upload, accounts, a database, LLM calls, new endpoints beyond
  `/health` — they come after this change (`SPEC.md`, AI Features).
- Infrastructure-as-code (Terraform and similar) — more setup than the goal
  needs; future work.
- Kubernetes, load balancers, multi-region — not needed at this scale.
- Custom domain and monitoring dashboards — the platform's default address
  and logs are enough for V1.
- Moving the photo-tagging script into the deployment — it stays an offline
  script.
- Staging environment — single environment for V1.

## Open Questions

1. Which AWS region, and is a new AWS account needed? Signup can have lead
   time, so account setup should start early (task 4).
2. Is a cold start of several seconds acceptable, or should the API stay
   warm? (Lambda cold-starts after quiet periods; staying warm costs money.)
