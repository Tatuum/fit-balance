# Implementation Plan: Deploy v1 (Phase 14)

Source spec: SPEC-deploy-v1.md

## Overview

Package the API as a Docker image, run it on AWS Lambda behind a Function
URL, host the built web app on S3 and CloudFront, and publish merges to
`main` automatically. Slices run riskiest-first and each ends with
something that works on its own.

Already done (no task): the health endpoint and `pydantic-settings` CORS,
merged in #25.

Exact commands live in the earlier plan,
`specs/2026-10-22-deploy-v1/plan.md` ("old plan" in `tasks/todo.md`);
each task points to its section instead of copying it. Where a task and
the old plan disagree, the task wins. The old folder is deleted in
task 12.

## Architecture Decisions

- Lambda with the Web Adapter behind a Function URL, image in ECR — the
  API runs unchanged, scales to zero, no load balancer.
- Web on a private S3 bucket behind CloudFront (origin access control).
- Manual deploy first, automation after, so every step is understood
  before it is scripted.
- GitHub OIDC for CI deploys — no long-lived AWS keys anywhere.
- Cost guard: a budget alert plus a reserved-concurrency cap.

## Dependency order

```
1 CORS fixes ──► 2 Dockerfile ──► 3 Local container check ──┐
                                                            ├─► 5 ECR push ─► 6 Lambda ─► 7 Function URL
4 AWS account + budget (start early, has lead time) ────────┘                                  │
                                                                                               ▼
                                              9 CORS to CloudFront origin ◄── 8 S3 + CloudFront
                                                            │
                                                            ▼
                                       10 OIDC role ─► 11 Deploy workflow ─► 12 Docs
```

## Task List

Tasks and checkpoints are tracked in [`tasks/todo.md`](todo.md).

- Phase 1: Container — tasks 1–3
- Phase 2: API live — tasks 4–7
- Phase 3: Web live — tasks 8–9
- Phase 4: Automation and docs — tasks 10–12

## Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| AWS signup or verification takes time | High | Task 4 has no dependencies; start it first. |
| Apple Silicon builds the wrong CPU type | Med | Always `--platform linux/amd64 --provenance=false` (task 2). |
| New account's concurrency limit blocks the cap | Med | Fallback in task 6: rely on the budget alert and record what AWS said. |
| A trailing slash or `*` in the allowed origin breaks CORS silently | High | Task 1 validates and normalizes before any deploy. |
| OIDC trust condition is wrong, so deploys are denied | Med | Task 10 tests the role from a throwaway workflow run before wiring it in. |
| Stale CloudFront cache serves old files | Low | Task 11 invalidates after each web upload. |
| Cost surprise | Med | Budget alert (task 4) and the concurrency cap (task 6). |

## Open Questions

- The old plan lists `uv:latest` in the Dockerfile. Task 2 pins a version;
  confirm that is wanted.
