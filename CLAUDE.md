# CLAUDE.md

## Purpose

fit-balance is an explainable styling-recommendation system. Every
verdict comes with editable, inspectable reasons tied to the user's
balance points — never a black-box shape label.

## Workflow

Use the installed skills in order: `spec-driven-development` →
`planning-and-task-breakdown` → `incremental-implementation` →
`code-review-and-quality`. Tasks are tracked in `tasks/todo.md`.

## Where things live

- `SPEC.md` — the current system: stack, commands, structure, code
  style, testing, boundaries. Read it before starting work.
- `SPEC-<change>.md` — delta spec for a change in progress.
- `tasks/plan.md`, `tasks/todo.md` — the plan and task checklist for the
  current change.
- `CURRENT_STATE.md` — engine formulas and worked examples; the source
  of truth. Read it before any design decision.
- `specs/roadmap.md` — phase-by-phase build history.
- Frozen history, never edited: `specs/YYYY-MM-DD-*/`, `docs/adr/`,
  `docs/plans/`.
- `docs/project_docs/` — human-readable write-ups and diagrams.

## Verify

- `./check.sh` runs all six checks; it's the gate before calling any
  change done.
- Web typecheck is `npx tsc -b` (from `web/`), not `tsc --noEmit`: the
  root `web/tsconfig.json` only references the real configs, so that
  command checks nothing.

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
