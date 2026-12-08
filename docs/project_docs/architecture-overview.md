# System architecture overview

`SPEC.md` (Tech Stack, Project Structure and Boundaries) is the source
of truth for layering rules and stack choices/non-goals. This file is a companion for a human to get
oriented at a glance — a diagram of the same layering, plus the
per-library rationale behind each choice. If this ever looks out of
sync with that file, it wins.

```
                    ┌───────────────────────────────────┐
 phases 1-2         │   fit_balance (Python lib)        │
 (library, no UI)   │                                   │
                    │  schemas.py — pydantic models     │
                    │ ┌─────────────────────────────┐   │
                    │ │ ENGINE (scoring core)       │   │
                    │ │ balance_points.py           │   │
                    │ │ effects.yaml                │   │
                    │ │ scoring.py                  │   │
                    │ └─────────────────────────────┘   │
                    └─────────────────┬─────────────────┘
                                      │ imported directly, no network
                    ┌─────────────────┴─────────────────┐
 phase 4            │   api/ — FastAPI service          │
 (API)              │   reuses schemas.py models        │
                    │   as request/response bodies      │
                    └─────────────────┬─────────────────┘
                                      │ JSON over HTTP
                    ┌─────────────────┴─────────────────┐
 phase 5            │   web/ — React + TS (Vite)        │
 (web avatar)       │   form → API → advice/verdicts;   │
                    │   SVG avatar drawn from measures  │
                    └───────────────────────────────────┘
```

Three layers, one direction of dependency: `fit_balance` (the library)
→ `api/` → `web/`. Within `fit_balance`, the engine is only the
scoring core (`balance_points.py`, `effects.yaml`, `scoring.py`) —
`schemas.py` is a thin wrapper around it, not part of it.
The library has zero UI/network dependencies — everything above it is
a consumer, not a dependency, so it's fully usable and testable on its
own.

## Frameworks & libraries

| Concern | Choice | Why |
|---|---|---|
| Package/dep management | `uv` (`pyproject.toml`) | Fast, single tool for venv+deps+lockfile; `pip`/`venv` as fallback if preferred |
| Data validation / schemas | `pydantic` | One set of models (`Measurements`, `GarmentAttributes`, `Verdict`, `Reason`) reused unchanged from the pure functions all the way to the FastAPI request/response bodies in phase 4 |
| Rule data | `PyYAML` | Loads `effects.yaml` (technique → effect tags) |
| Testing | `pytest` | Encodes the 5 CURRENT_STATE.md worked examples as regression tests (phase 1) |
| Lint/format | `ruff` | Single fast tool for both; addresses the "no lint config yet" gap noted in CLAUDE.md |
| Type check | `mypy` | Staged strictness (lenient on undecorated defs, strict on return types); added once the codebase was type-hinted heavily enough to be worth verifying |
| Local commit gate | `pre-commit` | File hygiene + `ruff`/`ruff-format`/`mypy` on every `git commit` — catches issues before they're even pushed |
| Remote gate | GitHub Actions (`.github/workflows/ci.yml`) | Lint/type-check/test (Python) + typecheck/test (web) on every push/PR to `main`, mirroring `check.sh` — adapted from a sibling project's CI setup |
| Branch protection | GitHub branch protection on `main` | Requires all 4 CI checks to pass before merging, enforced for admins too — makes the CI gate mandatory, not advisory; no direct pushes to `main` |
| API (phase 4) | `FastAPI` | Pairs directly with pydantic (already in use) and gets OpenAPI docs for free |
| Frontend (phase 5) | `React` + `TypeScript` + `Vite` | SVG avatar is a natural fit for React's component model; Vite keeps tooling minimal |
| Frontend tests | `vitest` | Unit tests for the pure frontend code (avatar geometry, garment grouping, chart badge text); run by `check.sh` and CI |
| Frontend lint | `oxlint` | `npm run lint` in `web/`, with warnings treated as failures; run by `check.sh` and the `web` CI job |
| Multimodal LLM API (future development, not yet a committed phase) | TBD — a vision-capable LLM, called directly, no orchestration framework | Garment-photo tag extraction, grounded explanation generation, tool-calling assistant |
| Database (future development, not yet a committed phase) | `SQLite` (Postgres later if needed) | Persists closet items — tags + verdict only, no images, no vector store. Single user for now, no accounts; a file-based DB avoids running a server for that |

- The `fit_balance` library has zero web dependencies: `FastAPI` and
  `uvicorn` live in a separate `api` dependency group in `pyproject.toml`.
