# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

It is the **canonical current state** of the workspace, not a changelog. Dated engineering history
(audits, hardening passes, incidents, the reasoning behind each decision) lives in
[`HISTORY.md`](HISTORY.md) — moved out of this file on 2026-10-16 — and in each repo's
`docs/ai-dev/devlog.md`. **Do not append dated narrative here; update the state this file describes.**

## What this directory is

`C:\bck\AI\DEV` is a **thin workspace-root git repository** (branch `main`, no remote). It tracks only
the root docs and config (`CLAUDE.md`, `AGENTS.md`, `README.md`, `HISTORY.md`, `ai-dev-methodology.md`,
`.gitignore`, `.vscode/settings.json`, `.codex/config.toml`) and holds **five independent, sibling git
repos** as nested, gitignored repositories, plus an empty `shrimp_data/` (shrimp-task-manager MCP
scratch) and a root `.claude/` (local permission settings only). Almost all real work happens *inside*
one of the five repos, not at this level.

- **`auto-dev-template/`** — **the canonical template source** (the superset / *mold*). The
  stack-agnostic skeleton of the shared pipeline (5-phase / 6-stage state machine, 4 subagents,
  `overall_pass` verdict). It is **not run directly**; the other four repos **derive** from it by
  *vendoring* its frozen set. It also owns the freeze contract:
  `docs/ai-dev/structure.md` + `docs/ai-dev/structure.manifest.json` +
  `tools/sync-from-template.ps1` + `tools/check-structure.ps1`.
- **`auto-python-dev/`** — a **worked-example derivative**: Python 3 + pytest. A real app under
  `app/` (`window_counter`), with `config/pipeline.config.json` wiring `validate=python
  app/tools/validate.py` and `unit=pytest`. It is the template's **end-to-end acceptance test** —
  its pipeline runs green, its drift-check is fully green, and both conductor hosts have been
  E2E-verified on it (see "Verification baseline").
- **`auto-nodejs-dev/`** — a **worked-example derivative**: Node.js 24+ with the built-in
  `node:test` JUnit reporter. A small canary app under `app/` wires
  `validate=node app/tools/validate.mjs` and `unit=node --test ... --test-reporter=junit`; the
  shared engine stays byte-identical to the template.
- **`auto-unity-dev/`** — the **Unity derivative**: Claude Code + Codex + Unity MCP/CLI. Unity
  project under `unity/`.
- **`auto-polyglot-dev/`** — the **polyglot multi-project derivative** (template *Pattern 2*): one
  repo / one loop drives several languages via **composite runners** over a custom `config.projects[]`
  (each project's JUnit XML merged into the one `unit_results.xml` by `tools/merge-junit.py`). The
  engine + schema stay byte-identical (drift-check fully green; no manifest exception). Initial stacks:
  C# / ASP.NET Core (`projects/api`) + Android / Gradle (`projects/android`), both `enabled:false`
  until their SDKs are present; a portable `projects/_selftest` keeps the default run green.

> **Template / derivative designation (owner's intent):** `auto-dev-template` is the source of truth
> for the shared pipeline; `auto-python-dev`, `auto-nodejs-dev`, `auto-unity-dev`, and
> `auto-polyglot-dev` are derivatives. Changes to the *shared skeleton* originate in the template and
> propagate outward by **vendoring** (`sync-from-template.ps1`), guarded by the **drift-check**
> (`check-structure.ps1`). (Origin, not designation: the template was minted from `auto-python-dev`,
> then named `auto-generic-dev`, which had itself been abstracted from the Unity boilerplate.)

## The structure freeze (the *mold*)

The template declares a **tiered manifest** (`auto-dev-template/docs/ai-dev/structure.manifest.json`)
classifying every shared path by **sync policy**:

- **copy-verbatim** — byte-identical in every derivative (schemas, `_TEMPLATE/*` scaffolds,
  `tasks/template.yaml`, config-driven generic runners, the stage tools and their self-tests).
  Overwritten on sync; any diff = drift FAIL.
- **check-only** — prose/code that varies at declared slots; never auto-copied, header-structure
  compared (an invisible logic delta in a check-only file is caught behaviorally — self-tests and the
  conductor conformance trace — not structurally).
- **seed-only** — copied once, then derivative-owned (`PROJECT.md`, config, `.gitignore`, devlog).
- **template-only** / **tier2** — lives only in the template / engine-specific (not compared).

All variation is confined to **6 slots S1–S6**: execution layer · impl agent · test suites · logs
dir · `implement`↔`unity` stage name · S6 backend toggles (`impl_backend`/`unity_backend`). Genuine
engine/language divergences are **acknowledged exceptions** (F9, F10, SCHEMA-SLOTS, …) — documented,
not drift. Full spec + rationale: `auto-dev-template/docs/ai-dev/structure.md`.

**Vendor / check a derivative** (from the template repo):
```powershell
.\tools\sync-from-template.ps1 -Derivative ..\auto-unity-dev -DryRun   # preview the frozen-set push
.\tools\check-structure.ps1   -Derivative ..\auto-unity-dev            # exit 1 on any drift FAIL
```

**Current drift baseline (2026-10-17):** `auto-python-dev` / `auto-nodejs-dev` / `auto-polyglot-dev`
= **fully green** (`OK=92 FAIL=0`). `auto-unity-dev` = **green modulo exceptions**
(`OK=65 FAIL=0 EXC=16 WARN=11`): 5 permanent exception categories — F9, SCHEMA-SLOTS,
ENGINE-SERIALIZATION, TEMPLATE-SCAFFOLD-ENGINE, F10 — with the rationale in `structure.md` §3.1;
the WARNs are prose header drift (review-only, not blocking).

## Standing doctrines (owner decisions — binding, current)

Each rule is specified in full where noted; this list exists so a session cannot miss one. The
provenance of each (date, incident, alternatives rejected) is in `HISTORY.md`.

**Template and sync**
- **Template-first, then vendor.** Shared-skeleton (Tier 0/1) edits originate in `auto-dev-template`
  and reach the derivatives via `sync-from-template.ps1` (copy-verbatim) or a mirrored edit
  (check-only); the drift-check is the gate. Tier 2 engine files are edited in the derivative.
- **Never make a template-first edit while a derivative's `/auto-dev` loop is live.** The `verify`
  stage runs the drift-check against the template's *live* tree, so an un-vendored template change
  pauses the loop (`status=blocked`, `human_gate=true`). Vendor before its next verify, or wait.
- **Adoption sources are always the derivatives**; the template is never applied to a product. A
  stack with no derivative gets one minted first, or `auto-python-dev` is adopted with rewired
  runners. Procedure: each repo's `docs/ai-dev/ADOPTION.md` (Parts A/B/C + the canonical enrich-sync
  prompt v2.1 — pinned anchor, 3-way merge against the adopter's `UPSTREAM.md` ledger).
- **A re-sync runs inside the adopter's own repo** — a session opened there (its CWD, `CLAUDE.md`,
  permissions, ledger) runs the prompt; the source is read-only input pinned by the anchor. This
  workspace never applies a sync cross-directory; it only *prepares the guidance* (source derivative +
  anchor commit, that adopter's known traps, the prompt with `source:` filled in).
- **Reverse adoption is normal.** A fix proven in an adopter is upstreamed template-first (the
  structured role returns, the recoverable-pause rules and the canonical stage routing came from
  EGtoR). An adopter's local variant is a both-changed decision at its next 3-way merge.

**Verdict and verification**
- **The verdict is `overall_pass`** from the final full `summarize-loop.py` call — never an exit
  code, never a single runner's per-stage summary. (The one sanctioned narrowing: a `fast` feature's
  verify covers `check-gate`'s `verify_plan.this_verify` via `--require`, and the full set then runs in
  the batch gate — `process.md` "Batch gate".) `clean-logs` runs FIRST (the no-stale-pass guarantee
  rests on it); a missing artifact / `ran=false` is not a pass. Parsers are **shape-strict** (a string
  `"false"` success, a non-object report, a non-boolean check → unreadable, never a pass, never a crash).
- **A results file authored by any agent is verdict forging — no exceptions.** Verdict producers are
  named in each repo's reviewer #6/#7 and `security.md`: the stack validate script, the
  `config.runners`/`require` wiring, polyglot's `aggregate-*.ps1`/`merge-junit.py` layer, Unity's
  in-Editor `ProjectValidator` + `TestResultsSaver` (both anchored to the project root, CWD-independent).
- **Unity `unity_backend=mcp` test results come only from the checked-in `TestResultsSaver` hook**
  (NUnit XML on every run, MCP-triggered included). The JSON-capture fallback was removed by owner
  decision ("hook-only"); a hook failure reads honestly as `ran=false`.
- **`verify` runs `tools/preflight.ps1` as a tamper gate** before any verdict is read: verdict-engine
  truth table, MCP-driver self-test, frozen-set drift-check, encoding guard, and the dispatch /
  check-gate / check-scope / state-step / portfolio / decisions / batch-gate / quick-review self-tests — all hard
  (polyglot adds its merge-junit test).
- **Reviewer independence is structural only when the reviewer's model differs from the
  implementer's** (template pins reviewer `opus`, implementer `inherit` — an `inherit` role runs on the
  conductor's model, which `/pipeline-settings` resolves before it compares; `codex-native` and `agy-native` share
  one model unless `role.codex|agy.<role>.*` sets the two apart, so heightened scrutiny is the default guard there). `config.gates.spec_review` (off by default)
  adds a fresh reviewer's second opinion before the spec gate. Spec: `process.md` "Reviewer independence".

**Fast mode — Tier 0 + the `fast` profile (in force; proposal `fast-mode.md` §6/§9)**
- **The loop never asks:** every human stop is one entry in the feature's decision ledger, answered with `/decisions`; the loop moves on, `done` is unconfirmed, deploys stay the owner's (`RELEASES.md`), and `max_parallel` is also the WIP cap. Spec: `process.md` "Decision ledger (the loop never asks)".
- **Profiles:** `strict` (default) is the process as written; `fast` (`config.profile` or a feature's PLAN.md `- Profile:` line) makes the request the direction approval (planner `DEVIATION` is the only plan pause), records non-hard-gate role decisions in `ASSUMPTIONS.md` (rejected with `/decisions <id> reject A-n` → a rework feature) and defers `[manual]` ACs to `/qa-batch`. Spec: `process.md` "Profiles".
- **The full gate runs in batches under `fast`:** every verify (the DoD included) covers the quick set `config.verify.task_require`; `tools/batch-gate.py` runs the full `config.require` once for several features (due at `batch_size`, default 3, or when idle; a red batch spawns one fix feature, a second stops), so `done` there means quick-gate green with the feature waiting in `GATE-PENDING.md` (RELEASES `gate-pending` → `ready`). Contracts touching `config.strict_paths` (default auth / payment / migrations / security), repeated failures and rejected assumptions escalate a feature to strict (`check-gate` `profile_effective`). Settings: `/pipeline-settings`. Spec: `process.md` "Batch gate" / "Escalation to strict and the red-gate ladder".
- **Tier 2 under `fast` only** (`config.fast_options`, default on): the plan step goes to the architect, which writes every doc-stage artifact in one run, and the conductor chains the plan → spec → tasks gates in one step (the one exception to "one stage step per invocation"); a non-last task is reviewed mechanically by `tools/quick-review.py` unless a trigger fires, and the last task always gets the reviewer over every task (`check-gate` `verify.review_kind`). Strict and escalated features keep the canonical routing and a reviewer per task. Spec: `process.md` "Compressed doc stages" / "Risk-triggered review".

**Stage procedure (mechanized halves)**
- Every stage gate has a **structural half** in `tools/check-gate.py <id> <stage>`; the reviewer's §3
  checks have a **mechanical half** in `tools/check-scope.py --task <id> --commits …`; transitions,
  reconcile and the checkpoint commit list go through `tools/state-step.py`, validated against the
  LOCAL state schema. All copy-verbatim, stdlib-only, read-only except the `--apply`/`transition`
  verbs; their self-tests run hard in preflight. The conductor runs them for roles without a shell.
  Their contracts (section nesting, the approval-line rule, hit classes and certainties, the
  pass/fail/rework/demote encodings, which texts `--note`/`--last-failure`/`--next-action` replace)
  are specified in the tools' own docstrings (`python tools/<tool>.py --help`), `process.md`
  "Mechanized halves" / "Failure classification and demotion" and `auto-dev.md` steps 4–6; this file
  does not restate them. Two rules are doctrine: a `deterministic` hit is §3 evidence and every
  `candidate` is the reviewer's call; the only texts the tools read back are the protocol tokens
  (`config.gate_tokens`) and the history tags `[demote→<stage>]` / `[reconcile→<stage>]` — every
  other text they write is a replaceable default.
- **One role in flight per feature; the conductor waits and never does a role's work.** The conductor
  brackets every hand-off with `state-step.py dispatch start --role <role>` / `dispatch end` (template
  `3511a0f`; the record `.pipeline/portfolio/dispatch/<id>.json` is kept in every mode). While it
  stands, `stop-check` returns `kind=role-in-flight` — a wait like `tree-busy` (`orchestrate.ps1`
  exit 5, the dispatcher's `wait`, never a stall) — so a fallback wakeup, a second session or a
  re-launch cannot dispatch the step again; a record whose conductor pid is gone, or (no pid) older
  than `impl_agent.timeout` + 1 h, is stale. No role artifact is ever produced by the conductor, at
  any stage: re-dispatch once, then escalate. Claude runs roles in the foreground (a background
  role's notification is the wake signal); Codex waits for the role's `FINAL_ANSWER`. Spec:
  `process.md` "Role dispatch".
- **Every role returns a fixed `RESULT:` block**; the review report and the implementation report
  (`_impl.md`) **open with YAML front matter** the tooling reads — the implementation gate requires the
  `_impl.md` block (`task`/`backend`/`changed`/…); the reviewer treats it as the implementer's claim.
- The PLAN scaffold ships `decision: undecided`; the plan gate passes when `approved` is the first
  token after `decision:` (bold and a trailing sign-off are fine; the scaffold's choice list is not).
  `done` always carries `status=passed`; terminal blocks carry `status=blocked`; **recoverable pauses**
  (`status=blocked`, stage kept, usually `human_gate=true`) are re-evaluated by the next step —
  `.claude/loop.md` and `orchestrate.ps1` never treat them as terminal before a step has run.
- `max_iterations` precedence is `state.json`: `state-step transition` copies the Task Contract's
  value whenever a task enters the implementation stage (the resource pass, or a verify PASS routing
  to the next task; `--max-iterations` overrides), and `iteration` counts that task's attempts across
  its implement↔verify cycle (kept on the implement → verify pass, reset when the task changes).
  Policy violations (`security.md` §3) are non-retryable. The implementer may run focused tests for
  its report; the verdict stays the reviewer's.
- A translated scaffold (e.g. a Korean `_TEMPLATE`) must set **`config.gate_tokens`** before
  `check-gate` / `state-step reconcile --apply` run, or every structural gate fails.
- **Canonical routing on all hosts:** `plan`/`spec` → planner, `tasks` → architect, implementation →
  implementer, verify → reviewer. Variation lives only in the optional `config.codex` / `config.agy`
  slots (`stage_roles` may vary `spec` only; `handoff.{resource,implement}`), never in vendored files.

**Commits and permissions**
- **Checkpoint and general-work commits are explicit-path only:** `git add -- <path>` per path and
  `git commit --only -- <paths>`; never `git add -A`/`-u`/`.` or `commit -a`. Leftovers stay unstaged
  and are recorded in `history`/`next_action`; **the reviewer's "diff" is the checkpoint commit(s) +
  recorded leftovers**, never the raw working tree. Unity keeps its `.meta` carve-out.
- **Models and effort are owner settings, never edits to vendored role files** (`/pipeline-settings`): Claude roles
  in the `.claude/agents/*.md` front matter (`model.<role>`, `effort.<role>`); the conductors in
  `config.models.<claude|codex|agy>.conductor` — headless launches only (`orchestrate.ps1` passes `--model` /
  `--effort`; the dispatcher's `{model_args}` slot gives codex `-m` / `-c model_reasoning_effort`, agy `--model` /
  `--effort`), a hand-started session runs on what its owner opened; Codex roles as `spawn_agent` `model` /
  `reasoning_effort` and agy roles as `invoke_subagent` tiers from `config.models.<host>.roles` (codex-dispatch);
  the external impl-agent in `impl_agent.model` / `effort` (app-server protocol only). `config.models` stays out
  of `config.codex` / `config.agy` (agy merges per key over codex; model ids do not cross hosts).
- **`git push` / deploy are never automated.** Every repo denies both `Bash(...)` and
  `PowerShell(...)` push forms; the prefix deny cannot catch `git -C … push` (moot — no remotes).
- `.claude/settings.json` uses current permission semantics: file rules are `Read(path)` /
  `Edit(path)` only (`Write`/`Glob` rules are dead and were removed); runner/git allows are
  `PowerShell(...)` rules in both slash forms; the deny list is deliberately **lean** (secrets,
  push, `.github/workflows/**`, Unity engine-integrity files) — dependency manifests are gated by the
  pipeline (`config.forbidden_files` + reviewer), not by settings. **Headless conductors run with
  `--permission-mode bypassPermissions`**, passed by `tools/orchestrate.ps1` on every step (owner
  decision 2026-10-17): since Claude Code 2.1.257 a settings-file `defaultMode: bypassPermissions`
  (the gitignored `.claude/settings.local.json`) no longer takes effect, and project `allow` rules
  apply only in a trusted workspace; the `deny` rules apply in every mode.

**Codex and Antigravity (`agy`) hosts**
- **Codex (`impl_backend=codex-native`, `owner=codex`):** A Codex conductor session (`$new-feature` /
  `$auto-dev`) spawns every role with `spawn_agent(agent_type=<role>, fork_turns="none")` and a
  self-contained message; `unknown agent_type` means the project is not trusted in the user's Codex
  config — stop, do not improvise. The conductor needs `danger-full-access` (workspace-write keeps
  `.git` read-only); headless entry: `codex exec -s danger-full-access -C <derivative> '$auto-dev <id>
  --loop'`. Spec: `codex.md`.
- **Antigravity (`impl_backend=agy-native`, `owner=agy`):** An Antigravity conductor session running
  the shared `.agents/skills/{new-feature,auto-dev}/SKILL.md` reads `tools/codex-dispatch.py` output
  and invokes the **static** role definitions `.agents/agents/<role>/agent.md` (copy-verbatim thin
  stubs over the local `.claude/agents/<role>.md` body; per-role `tools` allowlists from the documented
  names, `subagent: true`, `model: inherit`) with `invoke_subagent` `{TypeName, Role, Prompt,
  Workspace="inherit"}` — `Model` only when `config.models.agy.roles.<role>.model` names a tier (its enum is
  `inherit|flash_lite|flash|pro`, not model ids — verified on 1.4.0, which rejects anything else). `define_subagent` (required `description`,
  `enable_subagent_tools=false`) is the fallback only when the host does not discover them (a
  dynamically defined subagent is reported rejected in the same session). `config.agy` merges per key
  over `config.codex`. Mutual host guards in `state-step.py stop-check --host claude|codex|agy` prevent
  cross-host execution (`codex-native` requires `--host codex`, `agy-native` requires `--host agy`,
  Claude skips both in portfolio mode); between the native hosts the guard is `migratable`, and
  `--native` takes a feature over only after the guard — stop-check first, switch, re-check. Spec:
  `agy.md` (its "Unverified at the first live run" list is the honest boundary; the 2026-10-16 run
  confirmed the static-definition route — see "Verification baseline" / "Accepted gaps").

**Portfolio parallelism (Phase 1, `tree-lock`)**
- **Several features may be in flight on one repository only through the tree lock** — opt-in per
  repo with `config.portfolio` (absent = one feature at a time, every lock verb a no-op). Doc stages
  (`plan`/`spec`/`tasks`) run concurrently; tree stages (`resource`/implementation/`verify`) one
  feature at a time under `.pipeline/portfolio/tree.lock`, which the **feature** holds across its
  implement↔verify cycle (`state-step.py lock acquire` before a tree step; released mechanically by
  `commit-list --apply` after the checkpoint once the state left the tree stages or paused).
  `tree-busy` is a wait (no state write; `orchestrate.ps1` exit 5), never a pause. The `worktree`
  lane mode is deferred (refused by the tools). Spec: `process.md` "Portfolio parallelism" (which
  also summarizes the deferred lane design; the full proposal text is in template history at `1e2bf6f`).
- **The dispatcher is `tools/portfolio.ps1` over `tools/portfolio.py`** (`run`/`status`/`stop`/
  `quiesce`; `plan`/`resume`/`reset`/`lock-sweep`). It stops only registry PIDs whose recorded start
  time matches, never by port or name; `quiesce` is the precondition for `/archive-features` and any
  template-first edit while conductors run. Antigravity ships `enabled: false` in the host defaults
  (its per-run `--dangerously-skip-permissions`; user settings untouched) until the owner flips it.

**Housekeeping doctrines**
- **Finished features are archived** with `/archive-features` (phase 1: one fresh architect folds
  still-binding knowledge into the state-shaped `ARCHITECTURE.md` / `DECISIONS.md`; phase 2 applies,
  all-or-nothing). Archived ids stay reserved and count as finished for `depends`; an adopter takes
  the INDEX-aware `auto-dev.md`/`new-feature.md` edits in the same sync as the script.
- **Documents are state-shaped.** `CLAUDE.md`, `ARCHITECTURE.md`, `DECISIONS.md` describe the current
  truth and are rewritten in place, never appended per event; dated narrative goes to `HISTORY.md`
  (workspace) or `devlog.md` (repo).
- **Korean chat replies, English repository documents** (`.claude/loop.md` is intentionally Korean and
  marked so). `*.ps1` files are UTF-8 with BOM + CRLF (enforced by the encoding guard).

## Verification baseline (as of 2026-10-17)

- Drift as above; pipelines `overall_pass=true` in python (unit 21/21), nodejs and polyglot
  (`_selftest`); `preflight.ps1` (including `-ImplBackendOverride agy-native`) READY in all four
  derivatives (the template reports NOT READY only for its intentionally missing config). Template
  self-tests green: check-gate 21, check-scope 15, state-step 44, portfolio 19, dispatch 26, archive
  35, decisions 11, batch-gate 8, quick-review 4, verdict truth table 10 (16 on the NUnit engine); pipeline-settings 15
  (run by `/pipeline-settings`, deliberately not by preflight — each preflight test costs every verify). The stage tools' field measurements on EGtoR's real data
  are history (`HISTORY.md`, 2026-10-16 entries).
- **All three conductor hosts are E2E-verified on `auto-python-dev`:** `window_counter_bounds_001` (Claude
  host — headless `tools/orchestrate.ps1` → `claude -p "/auto-dev <id>"`, `impl_backend=claude`, 7
  steps) and `window_counter_rate_001` (Codex host — `codex exec … '$auto-dev <id> --loop'`, typed role
  spawns, independent reviewer PASS) on `main`; and, on branch **`feasibility-parallel`** (kept, 24
  checkpoints), the three-host **parallel-portfolio feasibility run**: `feas_clear_001` (Claude,
  `impl_backend=claude`), `feas_span_001` (Codex, `codex-native`) and `feas_is_empty_001` (Antigravity
  `agy -p … --loop`, `agy-native` — the first live run; the static `.agents/agents/<role>` definitions
  were discovered and invoked, no `define_subagent` fallback) ran their doc stages concurrently in one
  tree and their tree stages serially, all `done` with `overall_pass=true`, integrated tree unit 37/37.
  These features **stay as the E2E references** (archive candidates only once ten newer features
  exist). The design that run supports (the parallel-portfolio proposal, folded into `process.md`
  after the E2E below) was **decided 2026-10-16**: `tree-lock` is the default mode (doc stages concurrent, tree stages
  serial, zero extra disk), the `worktree` lane mode is deferred, the Phase 1 E2E reference is three
  hosts concurrently. **Phase 1 is implemented and vendored ×4** (template `5f977f8` + `1e2bf6f`: the
  lock verbs, `tree-busy`, other-feature / holder-scope path exclusion, `index.lock` retry, the
  dispatcher). **Its three-host E2E reference ran on 2026-10-17** on `auto-python-dev` branch
  **`e2e-portfolio-phase1`** (kept; config `portfolio` = `tree-lock`, `max_parallel: 3`, agy enabled
  there only): one `tools/portfolio.ps1 run` launched `pf_times_001` (Claude, `impl_backend=claude`),
  `pf_idle_001` (Codex, `codex-native`) and `pf_clear_001` (Antigravity, `agy-native`) in the same
  second; doc stages ran concurrently, the tree lock passed codex → agy → claude, each later feature
  waited (`tree-busy`: agy reported the holder and exited 0 with no state write, the Claude
  orchestrator exited 5; neither counted as a stall) and was re-dispatched on release; 18 checkpoints,
  each touching only its own feature's paths — including `pf_times_001`'s doc checkpoint `fee69e5`
  committed while the holder's `app/src/window_counter.py` edit sat uncommitted in the tree (the
  overlap the feasibility run never showed) — `devlog.md`/`PROJECT.md` written only at `done` under
  the lock, no leftover noise, no `index.lock` failure. All three `done`, `overall_pass=true`; the
  integrated tree green (unit 48/48, preflight READY, drift `OK=75 FAIL=0`), 32 min end to end. The
  `pf_*` features are the Phase 1 references alongside the `feas_*` ones. Its follow-ups landed as
  template `f0fb8cc` (vendored ×4): a lock holder that itself waits on a human (`plan.lock_stuck`) ends
  `run` with exit 2 instead of polling, one conductor log pair per launch, no CLIXML on stderr.
- **Fast mode Phase 0 E2E reference (2026-10-17)** on `auto-python-dev` branch **`e2e-fast-phase0`**
  (kept; config `portfolio` = `tree-lock`, `max_parallel: 1`, `impl_backend=claude`): both features
  registered by `/new-feature` (each wrote its `plan` ledger entry) and approved through `/decisions`;
  one `portfolio.ps1 run` activated `fz_reset_001` alone (`fz_is_empty_001` waited `activation-cap`),
  whose planner escalated an owner-reserved choice at `spec` → ledger entry D2 in its own checkpoint, the
  step ended without a question, the pause freed the slot and the dispatcher took `fz_is_empty_001` to
  `done` (release row in the done checkpoint) and ended (exit 2, "decisions pending"); `/decisions
  fz_reset_001 1` committed only the ledger + index and marked the resume; the next `run` re-dispatched
  it, the planner recorded the answer in SPEC (OD-1 ← D2), `done` (exit 0). Integrated tree
  `overall_pass=true`, unit 37/37, preflight READY, drift `OK=79 FAIL=0`; 21 commits. The owner's
  answers were simulated by the operator session. (It predates `a5b02ab` — a running plan step now holds
  its cap slot — which changes nothing at `max_parallel: 1`.)
- **Fast mode Phase 1 E2E reference (2026-10-17)** on `auto-python-dev` branch **`e2e-fast-phase1`**
  (kept; `config.portfolio` `max_parallel: 1`, `impl_backend=claude`, `config.profile` unset):
  `/new-feature fq_describe_001 … --profile fast` (approved by request, `profile_source=PLAN.md`, no
  ledger entry); the plan step dispatched the planner → `DEVIATION: none` + assumption A-1 in its
  checkpoint; SPEC tagged `AC-8 [manual]`; the review deferred it and checked A-1 against the goal;
  `done` with the `QA-PENDING.md` row in the done checkpoint; `/qa-batch fq_describe_001 AC-8 pass`
  committed only its three paths; `/decisions fq_describe_001 reject A-1` registered
  `fq_describe_001_rework_a1` (fast, `depends=[]`), which the dispatcher took to `done` with the owner's
  wording. Integrated tree `overall_pass=true`, unit 27/27, preflight READY, drift `OK=82 FAIL=0`; 19
  commits. It surfaced two defects, fixed template-first (`315c0c6` escaped-pipe cell split in `reject`
  — the damaged row repaired in `258685b`; `faba067` the QA self-test read the live `QA-PENDING.md`).
  The rework feature's own `AC-9 [manual]` and assumptions A-1/A-2 are left pending for the owner.
  Review then found the DEVIATION-pause path (never reached by this E2E) broken — the by-request
  approval line was read as the owner's answer — fixed in `fba670e` (unit-tested only).
  Owner answers simulated by the operator session.
- **Fast mode Phase 2 E2E reference (2026-10-17)** on `auto-python-dev` branch **`e2e-fast-phase2`**
  (kept; 44 commits): the settings were applied through `/pipeline-settings` itself (preset
  `solo-fast`, then `task-gate=validation batch=2 impl=claude` — the repository's `require` is
  `validation,unit`, so without a smaller quick set nothing would batch; that is the derivatives'
  default state). `fb_is_empty_001` and `fb_clear_001` reached `done` on `--require validation` with
  `gate-pending` RELEASES rows; the dispatcher launched the batch gate at 2 (tree lock `_batch_gate`,
  `fb_redact_001`'s doc stages running alongside) → PASS `f58be91`, rows `ready`. `fb_redact_001`
  (`app/src/security/redact.py`) escalated to strict and took its own full gate. An operator-injected
  `rate()` defect (`ac01f9d`, labelled) let `fb_span_001` pass its quick gate (its reviewer also spotted
  the defect and proved it pre-existing, but demoted the feature for a real spec defect first); the
  idle batch went red twice → FAIL `53f123e` → `batch_fix_20261017_1` (fast + `- Escalate:` → strict,
  full gate unit 52/52) fixed it and credited the batch (`64118e6`). Re-checked: `overall_pass=true` on
  the full gate, unit 52/52, preflight READY, drift `OK=90 FAIL=0`. The previous session ended mid-run;
  the dispatcher re-launched the dead lock holder first as designed. Unit-tested only: `stuck`, F5
  (a)/(b)/(c) live, the Codex/agy skills, the interactive `/loop` batch run, Unity's mirror.
- **Fast mode Tier 2 E2E reference (2026-10-17)** on `auto-python-dev` branch **`e2e-fast-tier2`** (kept;
  settings through `/pipeline-settings`: preset `solo-fast`, `impl=claude`): `ft_pair_001` (fast, two
  tasks, no shared resource) — one architect run wrote SPEC / DESIGN / TASKS / both contracts / the
  RESOURCES clean-skip record, and the conductor chained plan → spec → tasks in one step (`d1abf90`,
  ~10 min); the resource step ran no role (`032e85b`); t01 passed on `tools/quick-review.py`'s mechanical
  review (`187124f`, ~2 min, no reviewer — the conductor log says so); t02, the last task, got the
  reviewer over both checkpoints (`28a935d`, "the first model review of t01's checkpoint"). Plan → done in
  ~29 min / 6 steps; re-checked `overall_pass=true`, unit 28/28, preflight READY, drift `OK=92 FAIL=0`.
  Unit-tested only: a compressed chain that stops at a failing gate, quick-review's triggers live, the
  Codex/agy routing fields live.
- **The external impl-agent transport (`impl_backend=codex`, `run-impl-agent.ps1` →
  `mcp_impl_driver.py`) speaks `codex app-server`** (template `324cae4`, vendored ×4): codex-cli
  0.162+ ships no `codex mcp-server`, so after the decided spike the driver gained the app-server
  thread/turn protocol (`--protocol auto` picks it when `impl_agent.cmd` names `app-server`; MCP
  stays for other agents / older CLIs). Verified by self-test, one live `run-impl-agent.ps1` turn on
  a scratch clone of `auto-python-dev` (0.162.1: exit 0, only the contract's files + `_impl.md`) and
  one live driver turn after the CLI update (0.163.0 — the thread/turn/initialize shapes the driver
  uses are unchanged). All four derivatives' configs now say `impl_agent.cmd = "codex app-server"`
  (2026-10-17); the adopters' still say `codex mcp-server`. **Pipeline-level reference:**
  `ic_extend_001` on `auto-python-dev` branch `e2e-impl-codex` (kept) — config default
  `impl_backend=codex`, headless `orchestrate.ps1` (with the bypass flag), plan → done in 6 steps /
  19 min; the implement step's Codex turn ran through `run-impl-agent.ps1` → `codex app-server`
  (99.7 s, zero server requests), the checkpoint held only the contract's files + `_impl.md`, an
  independent reviewer PASS, `overall_pass=true` (unit 27/27, re-checked), no denied tool call. **Installed host CLIs (2026-10-17):** codex-cli 0.163.0 (npm, updated), Claude Code
  2.1.299 and `agy` 1.4.0 — their updates (2.1.301 / `agy update`) were deferred by the owner because
  other sessions were running on the same binaries.

## Accepted gaps (documented, not open work)

- **Unity engine realization is not E2E-verified here** (no Unity Editor on this machine): the
  `UNITY_PATH` smoke test is optional and env-gated; the `TestResultsSaver` hook ships code-reviewed
  but **unexercised** and is the only mcp test-results route (restorable fallback in history if a real
  run disproves it). The verdict engine itself is exercisable without Unity.
- **Not yet exercised live:** `/archive-features` phase 1 on real content and `config.gates.spec_review`
  (self-test-pinned). The `_impl.md` front-matter requirement and the `agy-native` loop were exercised
  live on 2026-10-16 (the feasibility run above). Antigravity host facts confirmed by that run: static
  `.agents/agents/*` discovery and invocation; headless `agy -p` on 1.4.0 (still the latest on
  2026-10-17) — no `--cwd` (workspace = cwd), `--mode auto` not available on Windows yet, refused
  tool calls soft-denied with exit 0 (the dispatcher passes `--dangerously-skip-permissions` and
  `--output-format json`; user settings untouched). Documented since (`agy.md` "Verified and open host
  facts"): `AGENTS.md` as an always-on rule, the hooks schema (no hook shipped), `/goal` (never with
  `--loop`); open: `define_subagent`→`invoke_subagent` in one session (not needed). The Claude host's
  "PowerShell held for approval" (feasibility run) is explained and fixed: headless steps ran in
  manual mode because a settings-file `bypassPermissions` stopped taking effect in Claude Code
  2.1.257 — `orchestrate.ps1` now passes the flag (template `fe7f750`). The "Ignoring 35
  permissions.allow entries … not trusted" line is expected in an untrusted workspace and harmless
  under bypass.
- **Permanent manifest exceptions** F9 / SCHEMA-SLOTS (Unity ships engine-specific runner files;
  schemas embed slot values) — owner-declined, not drift.
- **Residual risks accepted:** `Invoke-Expression` on CC-owned config commands; the out-of-band
  stale-pass rests on the clean-first convention; no hooks/WebFetch deny under `bypassPermissions`;
  `test-mcp-impl-driver.py`'s orphan-kill check can flake under parallel load (passes alone).

## Live adopters (outside this workspace)

Two live adopters, EGtoR and MyLifeDigitalTwin, both deriving from `auto-polyglot-dev`. (SaltParty —
`C:\bck\UnityWorks\SaltParty` ← `auto-unity-dev` — is **discontinued**, owner 2026-10-17: no sync guidance
is prepared for it and it is not tracked here; `auto-unity-dev` itself stays a maintained derivative.)
Both are synced by a session opened **in the adopter** (doctrine above); the per-sync detail lives
in each adopter's `docs/ai-dev/UPSTREAM.md`. Common to both: the next sync also carries the
`codex app-server` driver (template `324cae4` — `mcp_impl_driver.py` / its test byte-identical, the
contract bump and wording by enrich); each adopter's own config still names `codex mcp-server`, which
codex-cli 0.162+ lacks, so switching its `impl_agent.cmd` is that adopter's decision at the sync.
It also carries the host alignment of template `fe7f750` — above all the command-argument fix
(`$1` → `$0` in `.claude/commands/*`: on current Claude Code `$1` is the *second* argument, so an
adopter's `/new-feature <id> "<goal>"` takes the goal as the id) and `orchestrate.ps1`'s
`--permission-mode bypassPermissions`. And it carries the role dispatch record of template `3511a0f`
(the answer to the owner's "the conductor does not wait for its subagent" report, which EGtoR's logs
never reproduced): `state-step.py` / `portfolio.py` / their tests, `codex.md`, `agy.md` and the
shared skill byte-identical; `auto-dev.md`, `loop.md`, `process.md` "Role dispatch", `reviewer.md`
and `orchestrate.ps1` by enrich. **For EGtoR the most urgent piece is older:** its `codex.md`
(anchor `dd8a893`) says only "Then `wait_agent`" — on current Codex the v2 `wait_agent` returns no
content and can wake early, which a Codex conductor can read as a finished role (the plausible
mechanism behind the report); the `FINAL_ANSWER` re-wait of `fe7f750` closes it. EGtoR's register
also makes its conductor run the full gate and its reviewer re-run suites (2–3 runs a task, a full
gate ~2 h): the reviewer's reuse-or-regenerate rule of `3511a0f` is the both-changed decision there.
The tools are inert without a record, so taking them before the prose changes nothing. And it carries
**fast mode Phase 0** (template `4896645` + `d5caa79` + `a5b02ab`): `decisions.py` / `state-step.py` /
`portfolio.py` + their tests, `codex.md`, `agy.md`, `.agents/skills/{auto-dev,decisions}`
byte-identical; the seeds `DECISIONS-PENDING.md` / `RELEASES.md`; `auto-dev.md` "The loop never asks",
`loop.md`, `process.md` "Decision ledger", `new-feature.md`, `decisions.md`, the planner / architect /
implementer `OPTIONS:`/`RECOMMENDED:` fields and `preflight.ps1` (runs `test-decisions.py`) by enrich —
plus the backlog-order fix (`d5caa79`: the dispatcher ranked only backticked ids). And **fast mode
Phase 1** (template `057464a` + `315c0c6` + `faba067` + `fba670e`): `check-gate.py` / `decisions.py` /
`archive-features.py` / `state-step.py` + tests, the shared `new-feature` / `auto-dev` / `qa-batch`
skills, `_TEMPLATE/ASSUMPTIONS.md` and the config schema's `profile` byte-identical (a Unity-derived
adopter adds `profile` to its F9 schema variant and the PLAN `- Profile:` / SPEC `[manual]` lines to
its own scaffolds by hand); the seed `QA-PENDING.md`; `auto-dev.md` "Profiles", `process.md`
"Profiles", the roles' "Profile `fast`" sections and `OPTIONS`/`DEVIATION`/`ASSUMPTIONS` fields,
`new-feature.md` `--profile`, `decisions.md` reject, `qa-batch.md`, `archive-features.md` by enrich.
A translated scaffold keeps `/decisions`' plan answer valid only with `config.gate_tokens` set, and
needs `gate_tokens.profile_prefix` / `manual_tag` / `escalate_prefix` if it translates those markers.
And **fast mode Phase 2** (template `a5507ef` + `7bb67ab`): `batch-gate.py` / `pipeline-settings.py` /
`check-gate.py` / `state-step.py` / `portfolio.py` / `decisions.py` / `archive-features.py` + tests,
`portfolio.ps1`, the `gate-batch` / `pipeline-settings` / `auto-dev` skills and the config schema's
`verify.*` / `strict_paths` byte-identical (Unity: by hand into its F9 schema; it batches only with a
configured `verify.full_sequence`); the seed `GATE-PENDING.md`; `auto-dev.md` "Profiles" F4–F6,
`process.md` "Batch gate" + the DoD exception, the reviewer's fast rules and `pre-existing` class,
`loop.md`, `gate-batch.md`, `pipeline-settings.md`, `preflight.ps1` (runs `test-batch-gate.py`) and the
"omit `--require`" exceptions in the reviewer / final-verify / AGENTS by enrich. Batching only bites
where `task_require` is smaller than `require` — **EGtoR's case**: its `integration` suite (~3,700
tests on PostgreSQL, the long pole) would leave every task verify and run once per batch. And **fast mode
Tier 2** (template `bb9d543`): `quick-review.py` + test, `check-gate.py` / `check-scope.py` /
`codex-dispatch.py` / `pipeline-settings.py` + tests, `codex.md`, `agy.md`, the auto-dev skill and the
schema's `fast_options` byte-identical (Unity: by hand into its F9 schema); `auto-dev.md` Tier 2 + the
one-step exception, the architect's compressed run, the implementer's AC-tagged tests, the reviewer's
triggered / DoD-wide review, `process.md` "Compressed doc stages" / "Risk-triggered review", `loop.md`
and `preflight.ps1` (runs `test-quick-review.py`) by enrich. **The sync prompts re-issued on 2026-10-18 pin
polyglot `f4fdcdf`** (replacing the 2026-10-17 pair at `c6f7ebc`), so the sync they run also carries the
backend / agent / Unity settings (template `844c7cb` + `793d4d6`, polyglot `7343c35` + `8944716`): `pipeline-settings.py` + test, the shared `new-feature`
skill, `codex.md`, `agy.md` byte-identical; `new-feature.md` `--backend <impl_backend>` and
`pipeline-settings.md` by enrich — and the model / effort settings (template `ac23147` + `8575bba` + `47bb1ef` +
`f456f90`, polyglot `c689621` + `6ead356` + `8d9ed70` + `9fde997`): `pipeline-settings.py`, `portfolio.py`,
`codex-dispatch.py`, `mcp_impl_driver.py`, `run-impl-agent.ps1` + their tests, the config schema (`models`,
`impl_agent.model` / `effort`), `codex.md`, `agy.md` and the shared `auto-dev` skill byte-identical;
`orchestrate.ps1` (EGtoR's is a Korean adaptation — transplant by meaning) and `pipeline-settings.md` by enrich. What the next sync of each must carry:

- **EGtoR** — `C:\bck\works\EGtoR\sources` ← `auto-polyglot-dev`, synced at polyglot `dd8a893` (its
  third sync of 2026-10-16: the three stage tools + self-tests adopted byte-identical,
  `config.gate_tokens` set for its Korean scaffold, `_impl.md`/`_review.md` front matter, the Codex
  adapter declared through `config.codex.handoff`, the archive tooling — all in; its register pins
  planner=plan·spec, the reviewer-runs-the-verify-sequence model, build scripts gated by the reviewer,
  and "the REWORK budget follows the tool"). Its next sync carries polyglot HEAD: the 2026-10-16
  stage-tool fixes (next-task budget, kept `iteration`, replaceable overflow/guard texts, the
  conductor-path contract skip, T4 deletions, `_pipeline-config.ps1` as a producer — its donor requests
  ⑦-3/⑧/⑪/⑬), the first-token approval wording in the PLAN scaffold / `auto-dev.md` /
  `new-feature.md`, and the Antigravity (`agy-native`) host adapter (`docs/ai-dev/agy.md`, the static
  `.agents/agents/<role>/agent.md` definitions, shared `.agents/skills/*`, `codex-dispatch.py` /
  `state-step.py` / `preflight.ps1` / schema updates, `codex.md`'s host guard — its Codex conductor
  must then pass `stop-check --host codex`, or its own `codex-native` features stop on the guard), and
  the non-ASCII-path / LF fix of the stage tools (`0a25cba` — `core.quotePath=false` in the three
  `git()` helpers, LF writes; `summarize-loop.py` is check-only, so its one-line `newline` change
  travels by semantic enrich — the fix matters to its Korean-named documents), and portfolio Phase 1
  (`tree-lock`: `state-step.py` lock verbs + `tools/portfolio.*` byte-identical, the `auto-dev.md` /
  `loop.md` / skill lock points and `process.md` "Portfolio parallelism" by enrich — **trap:** its
  conductor rewrites the `PROJECT.md` backlog Stage column on every transition, where the template
  writes that file only at `done` under the lock; with concurrent doc stages that becomes an unlocked
  shared-file write, so its register must either confine the column update to `done` or keep portfolio
  mode off). **Owner decision 2026-10-17 (fast mode #6): this sync adopts `config.portfolio`
  (`tree-lock`, `max_parallel` 1–2 — the activation cap)** once that Stage-column rewrite is confined
  to `done`; with it the never-ask rule makes its loop advance to the next feature on every pause.
  Still open on its side: 24 `state.json` normalizations by hand (22 off-enum `status`, 2 `done`/`pending`).
  Its remaining donor requests ⑨ ⑩ ⑫ ⑭–⑲ (`UPSTREAM.md`, third-sync entry) are this workspace's
  backlog, not sync items. Its remaining gate FAILs on historical docs are scaffold drift (old SPECs
  without FR ids / kind line / non-goals), not tool defects.
- **MyLifeDigitalTwin** — `C:\bck\works\MyLifeDigitalTwin` ← `auto-polyglot-dev`, synced at polyglot
  `dd8a893` (its third sync of 2026-10-16; ledger `docs/ai-dev/UPSTREAM.md`). Its register:
  `impl_backend: "claude"`, `projects[]` = workspace · api (off) · shared · android, no `_selftest` /
  sample projects, English template headings (the default gate tokens pass; `gates.spec_review` off),
  Korean feature docs and `project/*`, the drift-check skipped as WARN (no template repo there). It is
  the **donor** of the non-ASCII-path / LF fix (`email_login` t05 — three Korean-named documents; its
  patch applied verbatim as `0a25cba`, with regression tests added upstream). Its next sync carries
  polyglot HEAD: that fix, the 2026-10-16 stage-tool fixes and first-token wording, and the Antigravity
  adapter + `codex.md` host guard, and portfolio Phase 1 (the same list as EGtoR's). Its 2026-10-15 rule "what a human must decide is asked with options" survives Phase 0 — the ledger still carries options and a recommendation, `/decisions` asks them — but no longer in the middle of a loop; under the `fast` profile its *pipeline roles* default on the record instead (fast-mode #2, in force since Phase 1) while interactive sessions keep the rule — adopting `fast` there is its own decision at the sync. Until then its reviewer confirms
  Korean-path changes by hand.

## Routing rule (read this first)

When you work on files inside a subproject, **that subproject's `CLAUDE.md`, `AGENTS.md`, and
`docs/ai-dev/conventions.md` are authoritative — read them before doing anything.** They own the gates,
file-scope rules, verdict mechanics, security policy, and rework templates in full. This root file
only maps the workspace, the shared model and the standing doctrines; it does not restate those rules.

Shared-skeleton edits follow "Template-first, then vendor" above. Real-project adoption and re-sync
follow each repo's `docs/ai-dev/ADOPTION.md` and the sync doctrines above.

Note: all five repos mandate **Korean chat responses** (technical tokens stay verbatim) but keep
**repository documents in English**. These are per-subproject rules in each `CLAUDE.md` — honor them.

## The shared pipeline (all repos)

Every repo runs the identical agentic loop; only the execution layer differs.

- **5 phases / 6 internal stages**: `plan → spec → tasks → resource → implement(unity) → verify`.
- **Conductor**: the built-in `/loop`, driven by `/loop /auto-dev <feature_id>` (headless:
  `tools/orchestrate.ps1`); scaffold a feature with `/new-feature`. Stage-transition logic lives in
  `.claude/commands/auto-dev.md`. Codex (`$new-feature` / `$auto-dev`) and Antigravity (`agy` —
  `new-feature` / `auto-dev` skills) are additional native conductor hosts.
- **Claude Code is the architect / verifier / loop controller — not the coder.** It runs as 4
  subagents (`planner`, `architect`, `implementer`, `reviewer`); an implementation agent (Codex
  `app-server` / any MCP coding agent, driven via `tools/run-impl-agent.ps1` → `mcp_impl_driver.py`) writes the
  feature code, tests, and generator scripts.
- **The pass verdict is deterministic**: it is `overall_pass` in the loop-summary JSON produced by
  `tools/summarize-loop.py` — **never an exit code**. A missing/`ran=false` artifact is not a pass.
- **Asset/derived artifacts are *generated*, never hand-edited**: produce them by running a
  checked-in generator (Unity Editor Script / generic generator), with the generator + a report
  note as the evidence the reviewer requires.
- **Upstream changes flow in order** `PLAN → SPEC → DESIGN → TASKS`; direction changes go through a
  human gate. Policy violations (forbidden-file edits, verdict forging, scope escape) are
  **non-retryable**.
- **Local auto-commit per stage is ON** (owner consent) in every repo, explicit-path only;
  `git push`/deploy stays manual.

Full rules for any of the above are in the relevant repo's `docs/ai-dev/conventions.md` (constitution)
and `docs/ai-dev/process.md` (canonical 5-phase/6-stage spec).

## How the derivatives differ (the slot fills)

The template ships the **default** column; each derivative fills the slots:

| | template default | `auto-python-dev` | `auto-nodejs-dev` | `auto-unity-dev` | `auto-polyglot-dev` |
|---|---|---|---|---|---|
| Execution layer (S1) | configured `runners` | Python (validate.py) | Node.js (`validate.mjs`, `node:test`) | Unity engine (batchmode / MCP) | composite — `aggregate-*.ps1` fan out over `projects[]` |
| Impl agent (S2) | `run-impl-agent.ps1` → `mcp_impl_driver.py` (`config.impl_agent.cmd`; `codex app-server` or an MCP server) | (same) | (same) | Codex via the same generic `run-impl-agent.ps1` (`config.impl_agent.cmd`) | (same) |
| Test suites (S3) | `unit` / `integration` (JUnit) | `unit` = pytest (JUnit) | `unit` = node:test (JUnit) | EditMode / PlayMode (NUnit) | aggregate (per-project JUnit merged) |
| Logs dir (S4) | `.pipeline/logs/` | `.pipeline/logs/` | `.pipeline/logs/` | `unity/Logs/` | `.pipeline/logs/` |
| `implement` stage (S5) | `implement` | `implement` | `implement` | `unity` | `implement` |
| Backend toggles (S6) | — | — | — | `impl_backend`, `unity_backend` | — |

`auto-unity-dev` adds `impl_backend` (`codex` default, or `claude` = the `implementer` subagent
writes runtime code directly); asset generation is always Codex and verification is always the
`reviewer`, regardless of backend.

`auto-polyglot-dev` fills S1 with **composite runners**: the three runner commands call
`tools/aggregate-validate.ps1` + `tools/aggregate-tests.ps1`, which fan out over `config.projects[]`
(each `{validate, unit, integration}` with an `enabled` gate + `results_glob`) and collapse back into
the three canonical artifacts — one `ai_validation_report.json` (a check per project) and one merged
`unit_results.xml` — so `summarize-loop.py` and every schema stay unchanged. **Adding a language = a
`config.projects[]` block**, never an engine edit. Trade-off: one combined verdict (all enabled
projects' suites run every loop). See `auto-polyglot-dev/docs/ai-dev/project/PROJECT.md`.

## Common commands

Run these **from the subproject root** (this workspace root has no `tools/`). Host tooling is
PowerShell 7 + Python 3. The runners write per-suite/per-stage intermediate artifacts; the
**final `summarize-loop.py` call is the authoritative combined verdict** — run `clean` first, the
runners next, and `summarize` last.

**`auto-dev-template/`** (no app to run — the freeze tooling):
```powershell
.\tools\check-structure.ps1   -Derivative ..\auto-python-dev   # parity gate (exit 1 on drift)
.\tools\sync-from-template.ps1 -Derivative ..\auto-python-dev -DryRun
```

**`auto-python-dev/`** (Python 3; `pytest` via `pip install --user pytest`):
```powershell
.\tools\preflight.ps1                                  # until it prints READY
.\tools\clean-logs.ps1                                 # FIRST: reset stale artifacts
.\tools\run-validation.ps1                             # python app/tools/validate.py
.\tools\run-tests.ps1 -Suite unit                      # pytest --junitxml
python tools/summarize-loop.py --logs .pipeline/logs   # AUTHORITATIVE; read overall_pass here
```

**`auto-nodejs-dev/`** (Node.js 24+; built-in `node:test`):
```powershell
.\tools\preflight.ps1                                  # until it prints READY
.\tools\clean-logs.ps1                                 # FIRST: reset stale artifacts
.\tools\run-validation.ps1                             # node app/tools/validate.mjs
.\tools\run-tests.ps1 -Suite unit                      # node --test -> JUnit XML
python tools/summarize-loop.py --logs .pipeline/logs   # AUTHORITATIVE; read overall_pass here
```

**`auto-unity-dev/`** (`$env:UNITY_PATH` → the Unity executable):
```powershell
.\tools\preflight.ps1
.\tools\clean-unity-logs.ps1 -ProjectPath unity                          # FIRST
.\tools\run-unity-validation.ps1 -ProjectPath unity
.\tools\run-unity-tests.ps1 -ProjectPath unity -TestPlatform EditMode
.\tools\run-unity-tests.ps1 -ProjectPath unity -TestPlatform PlayMode
python tools/summarize-loop.py --project unity                           # AUTHORITATIVE
```

**`auto-polyglot-dev/`** (Pattern 2 polyglot; default run needs no SDK — only `_selftest` is enabled):
```powershell
.\tools\preflight.ps1                                  # until it prints READY
.\tools\clean-logs.ps1                                 # FIRST: reset stale artifacts
.\tools\run-validation.ps1                             # aggregate-validate over config.projects[]
.\tools\run-tests.ps1 -Suite unit                      # aggregate-tests -> merge-junit -> unit_results.xml
python tools/summarize-loop.py --logs .pipeline/logs   # AUTHORITATIVE; read overall_pass here
```
> Enable a real stack (C# / Android) by installing its SDK and setting `enabled:true` on its
> `config.projects[]` entry — see `auto-polyglot-dev/projects/*/README.md`.

`PYTHON_PATH` may point the runner scripts at a Python executable; the standalone
`summarize-loop.py` call needs `python` on PATH (or invoke it via `$env:PYTHON_PATH`). The pure
Python verdict engine can be exercised directly without any agents (see each repo's README).

**Headless loops** (either host) are long-running: start them detached (`Start-Process pwsh …`) and wait
on their log with a monitor rather than a blocking foreground call. `codex` on PATH is an npm `.cmd`
shim — launch it through `pwsh -Command`, not `Start-Process codex`.
