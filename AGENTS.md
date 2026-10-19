# Repository Guidelines

## Project Structure & Module Organization

This root repository holds shared documentation and workspace configuration. Seven ignored directories are independent Git repositories; keep their changes in their own histories.

- `auto-dev-template/`: canonical pipeline skeleton and synchronization tools; no runnable application.
- `auto-python-starter/`: independent adopted starter and task-list sample; provenance in `docs/ai-dev/UPSTREAM.md`.
- `auto-python-dev/` and `auto-nodejs-dev/`: example applications under `app/`, with stack-specific tests and validators.
- `auto-unity-dev/`: Unity project, tests, and assets under `unity/`.
- `auto-polyglot-starter/`: independent Python/Node adopter with required cross-process integration.
- `auto-polyglot-dev/`: projects under `projects/`, including `api`, `android`, and `_selftest`.
- `README.md`, `CLAUDE.md`, and `ai-dev-methodology.md`: workspace orientation and shared workflow (`CLAUDE.md` is state-shaped — current truth, no dated narrative). `HISTORY.md`: the dated engineering log, history only. `shrimp_data/` is scratch space.

## Build, Test, and Development Commands

There is no root build, application server, or test suite. Pipeline tooling uses PowerShell 7 and Python 3; derivatives add their runtime requirements.

From `auto-dev-template/`:

```powershell
# Check derivative drift; preview synchronization without writing.
.\tools\check-structure.ps1 -Derivative ..\auto-python-dev
.\tools\sync-from-template.ps1 -Derivative ..\auto-python-dev -DryRun
```

From `auto-python-dev/` or `auto-nodejs-dev/`, run in order:

```powershell
.\tools\preflight.ps1          # Check prerequisites and pipeline integrity.
.\tools\clean-logs.ps1         # Remove stale verification artifacts.
.\tools\run-validation.ps1    # Run application validation.
.\tools\run-tests.ps1 -Suite unit
python tools/summarize-loop.py --logs .pipeline/logs
```

Consult the derivative README for additional suites, Unity commands, and polyglot configuration.

## Coding Style & Naming Conventions

Use descriptive Markdown headings, short paragraphs, and fenced command examples. Preserve each document's language and existing formatting. Match the two-space indentation in `.vscode/settings.json`; no root formatter or linter is configured. Follow each derivative's conventions for source and test names. Generate derived assets through checked-in generators.

## Testing Guidelines

For documentation changes, verify paths, command working directories, and `git diff --check`. Python uses pytest, Node.js uses `node:test`, and Unity uses EditMode/PlayMode tests. Follow derivative-specific coverage requirements; no root coverage threshold exists. Pipeline success requires the final summary's `overall_pass`; an exit code alone is insufficient.

## Commit & Pull Request Guidelines

History uses concise prefixes such as `docs:` and `chore:`. Describe the concrete change. Stage explicit paths and exclude unrelated work. When submitting a PR, identify affected repositories, explain behavior changes, link relevant issues, and report verification results or unavailable checks.

## Repository Boundaries

Before changing a subproject, read its `CLAUDE.md`, `AGENTS.md`, and `docs/ai-dev/conventions.md`. Change shared pipeline files in the template first, then synchronize and check derivatives. Keep engine-specific changes in their derivative.
