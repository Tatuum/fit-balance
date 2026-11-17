# CLAUDE.md

## Purpose

fit-balance is an explainable styling-recommendation system. Every
verdict comes with editable, inspectable reasons tied to the user's
balance points — never a black-box shape label.

## Primary stack

- Python (`uv`, `pydantic`, `pytest`, `ruff`, `FastAPI`) for the
  engine/API.
- `pydantic-settings` for all environment configuration.
- React + TypeScript + Vite for the web frontend.
- See `specs/architecture.md` for the full architecture.

## Run & test

**Run**
- API: `uv run uvicorn api.main:app --reload` — starts on `:8000`.
- Web: `npm run dev` (from `web/`) — dev server, expects the API on
  `:8000`.

**Test / verify**
- `uv run pytest` — Python test suite.
- `uv run ruff check .` — Python lint.
- `uv run mypy src api` — Python type check.
- `npx tsc -b` (from `web/`) — frontend typecheck. Not `tsc --noEmit
  -p .`: the root `web/tsconfig.json` only references the real configs,
  so that command checks nothing.
- `npm run lint` (from `web/`) — frontend lint (`oxlint`, warnings fail).
- `npx vitest run` (from `web/`) — frontend tests.
- `./check.sh` — runs all six; the one gate before calling any change
  done.

**Automated gates**
- `.pre-commit-config.yaml` — local, runs on every `git commit`: file
  hygiene, `ruff`/`ruff-format`, `mypy`. Installed via `uv run
  pre-commit install` (one-time per clone).
- `.github/workflows/ci.yml` — remote, runs on push/PR to `main`:
  lint/type-check/test (Python) + typecheck/test (web), mirroring
  `check.sh`.
- GitHub branch protection on `main` — all 4 CI checks required to
  pass, enforced for admins too, no direct pushes allowed. Makes the
  CI gate mandatory rather than advisory. Configured in the GitHub web
  UI (Settings → Branches), not a file in this repo.

## Structure

```
fit-balance/
├── src/fit_balance/  — the engine (balance_points.py, effects.yaml,
│                       scoring.py) + schemas.py, garments.py
├── api/              — FastAPI, a thin layer over the engine
├── web/              — React + TS frontend
├── tests/            — pytest, mirrors src/
├── specs/            — active per-feature specs (requirements/plan/validation)
├── docs/             — see Folder map below
├── .github/workflows/ci.yml, .pre-commit-config.yaml — automated gates
├── CURRENT_STATE.md, README.md, CLAUDE.md
└── check.sh          — the one gate: pytest, ruff, mypy, tsc, vitest
```

**Folder map**

Entries marked **(core)** are the staleness-check set: docs to check
against the code after a change.

`README.md` **(core)** — front door: stack, example, getting started.

`CURRENT_STATE.md` **(core)** — source of truth. Read it before any design decision. Architecture and formulas live there, not here.

`specs/` — architecture/mission/stack/roadmap docs, plus active
per-feature specs.
- `architecture.md` **(core)** — stack decisions (Tech stack section), layering
  (High-level architecture section), and future direction.
- `mission.md` **(core)** — the *why* behind Purpose above.
- `roadmap.md` **(core)** — phase list and build status.
- `YYYY-MM-DD-<slug>/{requirements,plan,validation}.md` — one dated
  folder per feature. Never deleted — same historical-record treatment
  as `docs/adr/`.

`docs/adr/` — holds the *why*.
- One immutable file per past engine change.
- Each is referenced from the relevant `CURRENT_STATE.md` section.

`docs/plans/` — frozen history of the old plan-doc workflow, from
before `specs/` existed. No new entries; existing files stay as
historical record, same as `docs/adr/`.

`docs/project_docs/` — human-readable, per-stage write-ups.
- The clean tier meant to be reread, not the dense engine detail.
- `architecture-overview.md` **(core)** — diagram of the layering +
  frameworks table.
- `main-logic-overview.md` **(core — always check on any engine
  change)** — diagram of the engine's actual functions/classes by
  name; a rename/move/add stales it immediately.
- Other files here (stage write-ups) — not core; check if
  stage-worthy.

`docs/agents/` — behavioral conventions an agent actually follows in
this repo (how to explore domain docs before working in an area).

`docs/learning/` — personal study notes (Claude Code mechanics, Python
concepts).
- Gitignored: local only, never pushed.

## Main logic

**Engine**
- Scoring core: `balance_points.py`, `effects.yaml`, `scoring.py`.
- Turns a body's balance points and a garment's attributes into a
  verdict.
- API and web are thin layers on top of it.
- **An engine change** is any edit to those three files.

## Configuration

- Every environment variable is a field on `Settings`
  (`api/settings.py`); no `os.environ` or `os.getenv` elsewhere.
- Secrets come from the host's environment, never from the repo.

## Build order

The engine, API, and web app are shipped. See `specs/roadmap.md`
for phase-by-phase build status.

## Standing rules (from CURRENT_STATE.md)

- **Balance points, not shape categories, drive scoring.** Continuous
  signed numbers (e.g. `bust_hip_balance`, `waist_definition`) are the
  internal model. A shape label (pear/hourglass/apple/rectangle) may be
  shown to the user as a display string. It must never be used in the
  scoring logic itself.
- **Worked examples must be automated tests, not eyeballed.** Rule
  changes have silently regressed prior-correct worked examples before
  (the "apple + bodycon" case in CURRENT_STATE.md). Every engine change must
  keep `tests/test_balance_points.py` and `tests/test_scoring.py`
  green. That suite encodes all 5 worked examples.
