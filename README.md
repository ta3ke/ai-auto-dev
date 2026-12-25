# AI DEV — workspace

The project provides **AI development workflow/pipeline templates for Claude Code and Codex**.
Claude uses its existing commands and agents; Codex uses repository skills and native subagents.

## Codex native entry points

Open one derivative as the Codex working directory and read its
[`docs/ai-dev/codex.md`](auto-python-dev/docs/ai-dev/codex.md):

```text
$new-feature feature_example_001 "Describe the feature"
# Review PLAN.md and record human direction approval.
$auto-dev feature_example_001 --loop
```

For an existing feature, `$auto-dev <id> --native --loop` explicitly selects
`codex-native`. The four roles are planner, architect, implementer and reviewer;
implementation runs directly in a Codex subagent, with separate verification.
Existing Claude and external-MCP defaults remain available. No global Codex
permissions, models or MCP servers are changed by the adapter.

`C:\bck\AI\DEV` is a **workspace** that is itself a thin git repository (branch `main`, no remote, tracking only the shared docs and root config — `CLAUDE.md`, `AGENTS.md`, `README.md`, `HISTORY.md`, `ADOPTING.md`, `ai-dev-methodology.md`, `.gitignore`, `.vscode/settings.json`, `.codex/config.toml`). It holds **seven independent, sibling git
repos** that share one agentic auto-dev pipeline (Claude Code as architect / verifier / loop
controller + an implementation agent + a deterministic, artifact-based verdict), plus an empty
`shrimp_data/` scratch dir and a settings-only root `.claude/`. Almost all real work happens
*inside* one of the seven repos, not at this level.

## Template / derivative designation (owner's intent, 2026-06-16)

> **`auto-dev-template/` is the source of truth; `auto-python-dev/`, `auto-nodejs-dev/`,
> `auto-unity-dev/`, and `auto-polyglot-dev/` are derivatives that vendor from it.**

- **`auto-dev-template/` — the canonical template (the *mold*).** The stack-agnostic skeleton of the
  shared pipeline (5-phase / 6-stage state machine, 4 subagents, `overall_pass` verdict). It is
  **not run directly**; the derivatives **vendor** its frozen set and fill a small, enumerated set
  of slots. It owns the freeze contract (`docs/ai-dev/structure.md` +
  `docs/ai-dev/structure.manifest.json` + `tools/sync-from-template.ps1` + `tools/check-structure.ps1`).
- **`auto-python-starter/`** — adopted starter with an in-memory task-list sample. It has independent Git history and tracks its Python donor in `docs/ai-dev/UPSTREAM.md`; it is not a template-vendored derivative.
- **`auto-python-dev/` — Python 3 + pytest worked-example derivative.** A real app under `app/`
  (`window_counter`) wired via `config/pipeline.config.json`; the template's end-to-end acceptance
  test (its pipeline runs green and its drift-check against the template is fully green). *(Renamed
  from `auto-generic-dev` — the "generic" was a fossil from when this repo predated the template.)*
- **`auto-nodejs-dev/` — Node.js 24+ worked-example derivative.** A small dependency-free canary
  under `app/` wired to Node's built-in `node:test` JUnit reporter; default-stack-shaped, so the
  shared engine and schemas stay byte-identical to the template.
- **`auto-unity-dev/` — the Unity derivative.** Claude Code + Codex + Unity MCP/CLI; the Unity
  project lives under `unity/`.
- **`auto-polyglot-starter/`** — independent Python/Node adopter with JSON-lines sample and required cross-process integration; donor anchor recorded in `docs/ai-dev/UPSTREAM.md`.
- **`auto-polyglot-dev/` — the polyglot multi-project derivative (template *Pattern 2*).** One repo /
  one loop drives several languages via **composite runners** over a custom `config.projects[]`; each
  project's JUnit XML is merged into the one `unit_results.xml` (`tools/merge-junit.py`), so the engine
  + schema stay byte-identical (drift-check fully green). Initial stacks: C# / ASP.NET Core
  (`projects/api`) + Android / Gradle (`projects/android`), both `enabled:false` until their SDKs are
  present; a portable `projects/_selftest` keeps the default run green.

Shared-skeleton changes originate in the **template** and propagate outward by **vendoring**
(`sync-from-template.ps1`), guarded by the **drift-check** (`check-structure.ps1`). Engine/stack-specific
(Tier 2) files are edited in the derivative.

> ℹ️ **Origin vs. designation.** Historically the template was minted from `auto-python-dev` (then
> named `auto-generic-dev`), which had itself been abstracted from the Unity boilerplate. That is the
> origin, **not** the current relationship — today the template is the source and the other four
> derive from it.

## Starter project

[`auto-python-starter/README.md`](auto-python-starter/README.md) is a new adopted project with independent Git history, a runnable Python skeleton and the `sample_task_list_001` task-list feature. Its source anchor and deliberate adaptations are recorded in `docs/ai-dev/UPSTREAM.md`.

Open `auto-python-starter/` as the working directory. Inspect the feature's `state.json` for development progress, and use `$auto-dev sample_task_list_001 --loop` to resume. Verification commands are in its README; the final `overall_pass` is authoritative.

[`auto-polyglot-starter/README.md`](auto-polyglot-starter/README.md) adds a Python JSON-lines worker and Node.js client sample with mandatory cross-process integration. Open that repository to resume `$auto-dev sample_polyglot_sum_001 --loop`; its state and UPSTREAM ledger record progress and provenance.

## The projects

### `auto-dev-template/` — the source-of-truth template
The stack-agnostic pipeline skeleton. Nothing is tied to a language/framework/runtime: it all lives
in **`config/pipeline.config.json`** plus a configurable runner/impl-agent layer. Not run directly;
derivatives vendor its frozen set. Owns the structure freeze (tiers, the 6 variation slots S1–S6,
the sync-policy taxonomy, the drift-check).

### `auto-python-dev/` — Python 3 + pytest worked example
The template instantiated for a concrete stack. The app under development sits under the configured
`project_root` (default `app/`). Implementation agent is any MCP-wired code-gen agent set via `config.impl_agent.cmd`;
suites are `unit` / `integration` (JUnit XML); logs in `.pipeline/logs/`. Runs the full pipeline
green end to end — the living acceptance test for the template + vendoring machinery.

### `auto-nodejs-dev/` — Node.js 24+ worked example
The default-stack template instantiated for Node.js. The app under `app/` is a small canary module;
validation is `node app/tools/validate.mjs`, and unit tests use Node's built-in `node:test` with the
`junit` reporter writing `.pipeline/logs/unit_results.xml`. It keeps the shared engine byte-identical
to the template and acts as the Node.js acceptance test.

### `auto-unity-dev/` — Unity realization
An automated, iterative **Unity game-dev** boilerplate (Claude Code + Codex + Unity MCP/CLI). The
Unity project lives under `unity/`. Runtime code is written by the conducting host (`impl_backend: auto`) or,
with `impl_backend: codex`, by Codex (`config.impl_agent.cmd`), which always generates the assets; suites are EditMode / PlayMode (NUnit XML); logs in `unity/Logs/`.

### `auto-polyglot-dev/` — polyglot multi-project (Pattern 2)
Several languages in **one repo / one loop**. The three runner commands are **composite**:
`tools/aggregate-validate.ps1` + `tools/aggregate-tests.ps1` fan out over `config.projects[]` (each
`{validate, unit, integration}` with an `enabled` gate + `results_glob`) and collapse back into the
three canonical artifacts — one `ai_validation_report.json` (a check per project) and one merged
`unit_results.xml` — so `summarize-loop.py` and every schema stay unmodified. **Adding a language = a
`config.projects[]` block**, never an engine edit. Trade-off: one combined verdict (all enabled
projects' suites run every loop). Initial stacks C# (`projects/api`) + Android (`projects/android`)
ship `enabled:false`; the portable `_selftest` keeps the default run green.

## The shared pipeline (all five)

- **5 phases / 6 internal stages**: `plan → spec → tasks → resource → implement(unity) → verify`.
- **Conductor**: the built-in `/loop`, driven by `/loop /auto-dev <feature_id>`; scaffold with
  `/new-feature`.
- **Claude Code is the architect / verifier / loop controller — not the coder.** It runs as 4
  subagents (`planner`, `architect`, `implementer`, `reviewer`); an implementation agent writes the
  feature code, tests, and generator scripts.
- **The pass verdict is deterministic**: `overall_pass` in the loop-summary JSON produced by
  `tools/summarize-loop.py` — never an exit code.
- **Assets / derived artifacts are generated** (via a checked-in generator), never hand-edited;
  **upstream changes flow `PLAN → SPEC → TASKS`**; policy violations are non-retryable.

## Where to look

- Applying the pipeline to a real project (Korean usage guide): [`ADOPTING.md`](ADOPTING.md); the canonical
  procedure is each derivative's `docs/ai-dev/ADOPTION.md`.
- Workspace orientation, routing & the standing doctrines (current state): [`CLAUDE.md`](CLAUDE.md).
- Dated engineering history (audits, incidents, the reasoning behind each decision):
  [`HISTORY.md`](HISTORY.md) — history only, never the current truth.
- When working **inside a repo**, that repo's own `README.md`, `CLAUDE.md`, `AGENTS.md`, and
  `docs/ai-dev/conventions.md` (its constitution) are authoritative — read them first.
