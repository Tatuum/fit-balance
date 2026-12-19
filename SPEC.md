# Spec: fit-balance — V1

Describes the system as shipped. Changes get their own delta spec
(`SPEC-<change>.md`) and are folded in here once they ship.
`CURRENT_STATE.md` holds the engine's formulas, worked examples and
links to the decision records in `docs/adr/`; this spec doesn't repeat
them.

## Objective

fit-balance is an explainable styling-recommendation system. Every
verdict comes with editable, inspectable reasons tied to the user's own
balance points — never a black-box shape label.

- **Who it's for:** anyone deciding whether a specific garment works for
  their own body — a real styling tool meant for everyday use. Single
  user for now, no accounts; multi-user later.
- **The one rule that doesn't bend:** continuous, signed balance points
  (`bust_hip_balance`, `waist_definition`, etc.) drive scoring — never a
  shape category (pear/hourglass/apple/rectangle). A shape label may be
  shown to the user as a display string, but it must never enter the
  scoring logic itself. Every feature has to respect that.
- **Vision:** every "does this suit me" verdict traces back to a
  specific, explainable reason, and that reasoning stays inspectable and
  correctable by the user, not hidden inside a trained model's opinion.

## Tech Stack

**Engine / API**

- Python ≥ 3.11, managed with `uv`.
- `pydantic` 2 — schemas (`Measurements`, `GarmentAttributes`,
  `Verdict`, `Reason`) shared unchanged from the pure functions through
  to the API request/response bodies.
- `PyYAML` 6 — loads `effects.yaml` (technique → effect-tag data).
- `FastAPI`, `uvicorn` and `pydantic-settings` (`api` dependency group).
- `pytest`, `httpx`, `ruff`, `mypy`, `pre-commit` (`dev` group). `mypy`
  is staged: lenient on undecorated defs, strict on return types.
- `anthropic` (`spike` group) — only for the offline
  `scripts/spike_photo_tagging.py`; not part of the app.

**Web**

- React 19 + TypeScript 6 + Vite 8; Vitest 4; `oxlint`.
- Parametric SVG avatar drawn to scale from the entered measurements
  (decision 0004) — no photorealism, no image assets.

**Gates**

- `pre-commit` locally on every commit (hygiene, `ruff`/`ruff-format`,
  `mypy`).
- GitHub Actions (`.github/workflows/ci.yml`) on push/PR to `main`,
  mirroring `check.sh`.
- Branch protection on `main`: all 4 CI checks required, enforced for
  admins, no direct pushes.

## Commands

```
Run API (dev):    uv run uvicorn api.main:app --reload        # :8000
Run web (dev):    cd web && npm run dev                       # expects API on :8000
Python tests:     uv run pytest
Python lint:      uv run ruff check .
Python types:     uv run mypy src api
Web types:        cd web && npx tsc -b
Web lint:         cd web && npm run lint                      # oxlint, warnings fail
Web tests:        cd web && npx vitest run
Full gate:        ./check.sh                                  # all six above
```

Web typecheck is `npx tsc -b`, not `tsc --noEmit -p .`: the root
`web/tsconfig.json` only references the real configs, so that command
checks nothing.

## Project Structure

```
src/fit_balance/  → the library: engine (balance_points.py, effects.yaml,
                    scoring.py) + schemas.py, and feature layers built on
                    the engine without changing it (garments.py +
                    garments.yaml, garment_balance.py, technique_advice.py)
api/              → FastAPI service + Settings (api/settings.py)
web/              → React + TS frontend
tests/            → pytest, mirrors src/
scripts/          → offline spikes, not part of the app
```

**Layering:** three layers, one direction of dependency.

- `fit_balance` has zero UI/network dependencies and is fully usable
  and testable on its own. It's imported directly by the layer above —
  no network boundary.
- Within it, the engine (`balance_points.py`, `effects.yaml`,
  `scoring.py`) is the scoring core; an **engine change** means an edit
  to those three files. `schemas.py` is a thin wrapper around it.
- `api/` reuses the `schemas.py` models unchanged inside its
  request/response bodies, and talks to `web/` over JSON/HTTP. Results
  of the feature layers are converted into API-only response models
  (see Architecture Rules, known exceptions).
- `web/`: measurements form → API → advice and verdicts, plus the SVG
  avatar.
- API and web are consumers of the library, not dependencies of it.

**Docs and planning files**

```
SPEC.md               → this spec: the current system
SPEC-<change>.md      → delta spec for a change in progress
tasks/plan.md, todo.md → the plan and task checklist for the current change
CURRENT_STATE.md      → engine formulas and worked examples (source of truth;
                        read it before any design decision)
specs/roadmap.md      → phase-by-phase build history
specs/2026-10-22-deploy-v1/ → earlier Phase 14 spec; its plan.md is the
                        command reference for tasks/todo.md; deleted
                        when Phase 14 ships
docs/adr/             → append-only: one decision record per engine change
docs/project_docs/    → human-readable write-ups and diagrams
```

## Architecture Rules

Pattern: a service layer. Every new function belongs to one layer and
follows its rule. A plan names, for each new function, its layer, what
it calls, and the data shape it takes and returns.

- **Endpoint** (`api/`): parse the request, call exactly one use case,
  return its result. No domain logic, no engine calls.
- **Use case** (feature layers in `src/fit_balance/`): takes request
  models such as `Measurements`, does all the orchestration, and calls
  only other use cases and the engine's public functions.
- **Engine public interface:** `compute_womens_balance_points`,
  `quantize` and `score`, plus anything a later ADR adds. Everything
  else in an engine file is private, including `AXIS_RULES`,
  `EFFECTS_TABLE`, `axis_level` and `axis_value`.
- **Data shapes:** each shape is defined once in Python. Conversion to
  API response models lives in one place. `web/src/lib/types.ts`
  mirrors the response models and changes in the same commit.
- **When a rule forces a workaround,** stop and propose a change
  instead. For engine data that isn't public, that means a new public
  engine function with an ADR, never importing internals.
- **After each slice,** update the "Who calls whom" diagram
  (`docs/learning/codebase-guide/system-map.html`) and flag any arrow
  that breaks these rules.

**Known exceptions.** This code predates the rules; new code must not
copy it:

- Every POST endpoint computes balance points itself, and `/score`
  calls `score()` directly.
- `technique_advice.py` imports `AXIS_RULES`, `EFFECTS_TABLE`,
  `axis_level` and `axis_value`.
- `api/main.py` holds the response conversions, and three shapes
  (garment summary, dimension advice, technique example) are defined
  three times: use-case dataclass, API model, TypeScript type.

## Code Style

- Every environment variable is a field on `Settings`
  (`api/settings.py`); no `os.environ` or `os.getenv` elsewhere. Secrets
  come from the host's environment, never from the repo.

  ```python
  class Settings(BaseSettings):
      allowed_origins: Annotated[list[str], NoDecode] = ["http://localhost:5173"]
  ```

- Prefer the stack's standard, best-practice approach over the smallest
  diff, including for configuration, validation, typing and tests. This
  overrides guidance that favors fewer dependencies or abstractions; that
  guidance still applies to scope (no unrequested features).
- Fail loudly: specific exceptions, no bare `except`, no silent
  fallbacks.
- When choosing between approaches, say which and why.
- User-facing text (UI, README) never uses shape labels
  (pear/hourglass/apple/rectangle); describe the balance point in plain
  language. The README reads as a real app for real users.

## Testing Strategy

- `pytest` for the library and API; tests mirror `src/` in `tests/`.
  API tests use FastAPI's test client (`httpx`).
- The 5 worked examples from `CURRENT_STATE.md` are pinned as automated
  tests in `tests/test_balance_points.py` and `tests/test_scoring.py`.
  Rule changes have silently regressed prior-correct examples before
  (the "apple + bodycon" case), so they are never eyeballed.
- Settings behavior is tested by building `Settings()` explicitly after
  clearing the environment.
- `vitest` for the web app.
- `./check.sh` is the gate before calling anything done.

## Boundaries

- **Always:** run `./check.sh` before a commit; give an engine change a
  new ADR in `docs/adr/` (immutable once accepted; a reversal gets a new
  ADR that supersedes it) and update `CURRENT_STATE.md` to match; keep
  each change to one small slice; when a change alters something a spec
  states, update that spec in the same commit (the delta spec during a
  change, `SPEC.md` at close-out); show each new or changed doc and wait
  for approval before commit, push or PR; explain a new tool or term in
  one line before using it.
- **Ask first:** editing the engine files (`balance_points.py`,
  `effects.yaml`, `scoring.py`); adding a dependency; changing CI or
  branch protection; anything that costs money or creates a cloud
  resource; adding an LLM orchestration framework or agent SDK (the
  first agent loop is built with raw API calls); adding embeddings or
  a vector store; changing the LLM model or provider.
- **Never:** let a shape label enter the scoring logic; let LLM output,
  embeddings or similarity scores decide a verdict; pass LLM-suggested
  tags to the engine before the user reviews them; detect body shape
  from photos; commit secrets; push directly to `main`.

## Success Criteria

Every change keeps all of these true:

1. `./check.sh` is green.
2. All 5 worked examples pass in `tests/test_balance_points.py` and
   `tests/test_scoring.py`.
3. The API returns the same verdict as calling `score()` directly for
   the same inputs (guaranteed by reusing the `schemas.py` models
   unchanged).
4. Every shipped LLM feature still meets its eval threshold.

## AI Features

Planned, in the build order below, after Phase 14 (deploy) and the
layering cleanup. Each feature gets its own delta spec, which names its
evals.

**Guardrails.** The engine decides every verdict; an LLM helps around
it.

- An LLM may: suggest tags for the user to review, phrase reasons the
  engine already gave, choose from items whose tags were reviewed, and
  call use cases as tools. It never produces a verdict and never
  changes the engine files.
- Embeddings and similarity may find or rank items and text, never
  score them.
- An agent's tools are use cases, never engine internals (see
  Architecture Rules).
- Vision is used on garment photos only, never to judge a body.
- When an LLM call fails or times out, the user gets the engine's
  result without the AI part, never invented text.

**Engineering rules for every LLM feature:**

- **Evals:** a golden set and a pass threshold, run before shipping and
  after every prompt or model change, with results recorded. Evals call
  a paid API, so they run on demand, not in CI.
- **Prompts** live in versioned files, not inline strings.
- **Model ID and API keys** are `Settings` fields.
- **Tracing:** every call records prompt version, model, tokens,
  latency and cost. The tool is chosen in the first feature's delta
  spec.
- **Cost guard:** a rate limit and a daily token budget before any paid
  call is reachable from the public app.

**Build order:**

1. **Private photo-upload closet.** An LLM suggests technique tags from a
   photo; tags outside `effects.yaml`'s vocabulary are flagged as
   uncertain; the user reviews them; the engine scores them unchanged.
   Saves tags + verdict only (no images); similar items found by tag
   overlap. Single user; the app's first database (SQLite).
2. **Grounded explanations + faithfulness check.** Turn the engine's
   structured reasons into prose, saying only what the reasons (and the
   corpus, once built) support; a groundedness check flags drift.
3. **Text corpus for retrieval.** A small committed seed corpus plus
   user-uploaded articles or transcripts; personal use only; grounds the
   explanations. Keyword, embedding or hybrid search is decided in its
   delta spec.
4. **Tool-calling assistant.** A chat interface where the LLM calls the
   use cases (scoring, closet, retrieval) as tools. The first loop is
   raw API calls; a framework or agent SDK may follow, compared against
   it.
5. **Outfit suggestions.** An LLM composes outfits from reviewed items
   for an occasion; the engine scores each one; only outfits that pass
   are shown, with the engine's reasons. Compared against plain
   enumeration of all combinations.

Eval sets when planned: a fixed set of test photos with expected tags
(including one ambiguous case that must trip the uncertain flag); a
golden set of reasons → explanations where the groundedness check must
reject an injected unfaithful rewrite; for the assistant and outfits, a
check that no item or tag outside the reviewed set appears.

**Personal-fit spike follow-ups** (roadmap Phase 13). Spike 1 asked an
LLM to tag 8 garment photos (`scripts/spike_photo_tagging.py`; raw log
`data/personal_fit_spike.json`, gitignored): 1 agree, 7 partial, 0
disagree — useful as a first pass, not reliable unattended. Open
decisions:

- **Vocabulary:** add `crew_neck` (came up twice). An engine change, so
  it gets its own ADR. Other gaps seen: ruffled hem, pleating, flowy
  fabric, thick straps.
- **`a_line` prompt:** the model over-applies `a_line` (suggested on 4
  garments, right on 1); a tighter definition in the prompt is cheap to
  try.
- **Spike 2:** feed the person's one-sentence rationale into the prompt
  to fix rise and length misses (flat-lay photos hide them).

Caveat: the same person picked the tags and judged the verdicts, so a
clean run only shows the rules aren't obviously wrong.

## Out of Scope (Deferred)

- LLM-classified garment catalog replacing `garments.yaml` (roadmap
  Phase 12).
- Multi-garment outfit parsing ("recreate this inspo look, adjusted for
  my proportions").

## Open Questions

None.
