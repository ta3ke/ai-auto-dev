# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

It is the **canonical current state** of the workspace, not a changelog. Dated engineering history
(audits, hardening passes, incidents, the reasoning behind each decision) lives in
[`HISTORY.md`](HISTORY.md) — moved out of this file on 2026-10-16 — and in each repo's
`docs/ai-dev/devlog.md`; owner-facing release notes for pipeline changes are in [`CHANGELOG.md`](CHANGELOG.md).
**Do not append dated narrative here; update the state this file describes.**

## What this directory is

`C:\bck\AI\DEV` is a **thin workspace-root git repository** (branch `main`, remote `origin` = GitHub
`ta3ke/ai-auto-dev`). It tracks only
the root docs and config (`CLAUDE.md`, `AGENTS.md`, `README.md`, `HISTORY.md`, `CHANGELOG.md`, `ADOPTING.md`, `ai-dev-methodology.md`,
`.gitignore`, `.vscode/settings.json`, `.codex/config.toml`) and holds **seven independent, sibling git
repos** as nested, gitignored repositories, plus an empty `shrimp_data/` (shrimp-task-manager MCP
scratch) and a root `.claude/` (local permission settings only). Almost all real work happens *inside*
one of the seven repos, not at this level.

- **`auto-dev-template/`** — **the canonical template source** (the superset / *mold*). The
  stack-agnostic skeleton of the shared pipeline (5-phase / 6-stage state machine, 4 subagents,
  `overall_pass` verdict). It is **not run directly**; the other four repos **derive** from it by
  *vendoring* its frozen set. It also owns the freeze contract:
  `docs/ai-dev/structure.md` + `docs/ai-dev/structure.manifest.json` +
  `tools/sync-from-template.ps1` + `tools/check-structure.ps1`.
- **`auto-python-starter/`** — adopted starter with an in-memory task-list sample. It has independent Git history and tracks its Python donor in `docs/ai-dev/UPSTREAM.md`; it is not a template-vendored derivative.
- **`auto-python-dev/`** — a **worked-example derivative**: Python 3 + pytest. A real app under
  `app/` (`window_counter`), with `config/pipeline.config.json` wiring `validate=python
  app/tools/validate.py` and `unit=pytest`. It is the template's **end-to-end acceptance test** —
  its pipeline runs green, its drift-check is fully green, and both conductor hosts have been
  E2E-verified on it (see "Verification baseline").
- **`auto-nodejs-dev/`** — a **worked-example derivative**: Node.js 24+ with the built-in
  `node:test` JUnit reporter. A small canary app under `app/` wires
  `validate=node app/tools/validate.mjs` and `unit=node --test ...` with a checked-in JUnit reporter; the
  shared engine stays byte-identical to the template.
- **`auto-unity-dev/`** — the **Unity derivative**: Claude Code + Codex + Unity MCP/CLI. Unity
  project under `unity/`.
- **`auto-polyglot-starter/`** — independent Python/Node adopter with JSON-lines sample and required cross-process integration; donor anchor recorded in `docs/ai-dev/UPSTREAM.md`.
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

**Current drift baseline (2026-12-28):** `auto-python-dev` / `auto-nodejs-dev` / `auto-polyglot-dev`
= **fully green** (`OK=119 FAIL=0`). `auto-unity-dev` = **green modulo exceptions**
(`OK=92 FAIL=0 EXC=16 WARN=11`): 5 permanent exception categories — F9, SCHEMA-SLOTS,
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
  runners. Procedure: each repo's `docs/ai-dev/ADOPTION.md` — the rulebook: §1 classes and "Donor meta — never copied",
  Parts A/B, Part C's "Sync procedure" (pinned anchor, whole-source re-compare, 3-way per class with owner approval,
  cleanup checks, build-only smoke verify, a state-shaped `UPSTREAM.md` ledger whose Sync log alone grows), DoD. The
  owner's prompt `프롬프트/ai-dev파이프라인채택 - 기존 프로젝트에 적용.txt` (the master; each Appendix copies it, only
  `source:` differs) is short: read the source's ADOPTION.md at the anchor and follow it, plus the owner's standing
  requirements).
- **A re-sync runs inside the adopter's own repo** — a session opened there (its CWD, `CLAUDE.md`,
  permissions, ledger) runs the prompt; the source is read-only input pinned by the anchor. This
  workspace never applies a sync cross-directory; it only *prepares the guidance* (source derivative +
  anchor commit, that adopter's known traps, the prompt with `source:` filled in).
- **Reverse adoption is normal.** A fix proven in an adopter is upstreamed template-first (the
  structured role returns, the recoverable-pause rules and the canonical stage routing came from
  EGtoR). An adopter's local variant is a both-changed decision at its next 3-way merge.

**Verdict and verification**
- **The verdict is `overall_pass`** from the final full `summarize-loop.py` call — never an exit
  code, never a single runner's per-stage summary. (The one sanctioned narrowing: under `fast` or the
  release cadence a verify covers `check-gate`'s `verify_plan.this_verify` via `--require`, and the full set then runs in
  the batch gate — `process.md` "Batch gate".) `clean-logs` runs FIRST (the no-stale-pass guarantee
  rests on it); a missing artifact / `ran=false` is not a pass. Parsers are **shape-strict** (a string
  `"false"` success, a non-object report, a non-boolean check → unreadable, never a pass, never a crash).
  The logs dir is shared, so `check-gate` reads a summary only from the step that judges it — `resource` the
  validate stage summary, `verify` the combined one, neither older than the feature's last state change or its
  tree-lock tenure (`resource.validation_fresh` / `verify.summary_fresh`) — **or, for verify, a green summary whose
  verification context still binds it to this feature and the unchanged source** (owner decision 2026-11-03: the
  same suites on the same source are not rerun; `verify_plan.reusable_summary`, the tamper gate still runs, a red
  summary is never reused). Code-feature verify and batch credit
  also require the cleaner's matching run/feature/source context (`verification-context.py`); credit only covers
  pending features integrated before that verification began.
- **One full run per verify — no role reruns the suites** (owner decision 2026-11-03; `process.md` "One full run
  per verify"): the conductor runs the verify sequence once; the implementer (every backend, the external agent's
  prompt and skill included) runs only the tests of the scope it changed plus lint / typecheck; the reviewer reads
  that summary, regenerates only when it is missing or stale, and probes at most 5 mutations with targeted reruns,
  each restored to its checkpoint blob and listed in the review's `probes` — `check-gate` `verify.tree_restored`
  pauses the feature for the owner while a changed or probed path differs from HEAD. The verdict rule is unchanged.
  **The one owner exception beside the verdict:** failures the owner declared environment-caused in
  `config.verify.known_env_failures` (name glob + a required message regex + reason + the owner's answered ledger
  entry + expiry) make a red summary `env_accepted` — `overall_pass` stays false, validation is never coverable,
  every required suite must still have passing tests — and then `check-gate verify` / the batch gate pass with the
  release row `env-accepted`, never `ready` (`process.md` "Accepted environment failures").
- **An integration suite the project has is a required suite** (owner 2026-12-04, documentation only — no tool
  check): a wired `runners.integration.cmd` (polyglot: an enabled `projects[]` entry with an `integration` block)
  belongs in `config.require`; it stays out only when the project has none or the owner records why in the config
  `_note`. Run time is not a reason — the quick gate, selection and the batch gate keep it off the per-task path.
  The default `require` stays `validation,unit` (most derivatives have no integration suite). Spec: `process.md`
  "Required-suites policy"; the lesson is EGtoR's 2026-07-01 audit (a suite outside `require` masked regressions).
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
  (polyglot adds its merge-junit test). The tool self-tests run in parallel through `tools/run-selftests.py`, which
  reuses a recorded pass while every path they read is clean against HEAD with the same tree ids and Python (owner
  decision 2026-11-03); `-NoCache` — passed by the conductor when `verify_plan.full_tamper_gate` says so
  (the DoD; under the release cadence only a full run) and always by `batch-gate.py` — reruns them, so every full-gate verdict
  follows a full tamper gate (measured on `auto-polyglot-dev`: about 80 s full — the impl-agent driver's
  ~46 s self-test runs alone after the parallel set — and 5 s reused).
- **Reviewer independence is structural only when the reviewer's model differs from the
  implementer's** (shipped defaults, owner 2026-12-28, table in `process.md`: the planner and the implementer follow the conductor on every
  host; architect and reviewer Claude `opus`/high, Codex `gpt-6.3-astra`/high, Antigravity Gemini Carbon/high — so a Claude conductor on `opus`, the shipped
  headless one, shares the reviewer's model and heightened scrutiny is the guard there; `/pipeline-settings` resolves
  `inherit` through the conductor before it compares). `config.gates.spec_review` (off by default)
  adds a fresh reviewer's second opinion before the spec gate. Spec: `process.md` "Reviewer independence".

**Speed and resources (owner, 2026-12-04 — binding; every repo's `conventions.md` §10)**
- **Development speed first, verification simplified, disk and memory are budgets.** §10 items 1–6 bound verification
  (below); 7 bounds disk (live set only, evidence by reference, shared caches, `.pipeline/` cleaned); 8 bounds memory
  (read what the step needs; parallelism and daemons bounded; never stop what this run did not start).
- **History hygiene is in force** (template `c00d335`, ×4; owner H1–H6): the backlog is the tool-owned
  `project/BACKLOG.md` (`archive-features.py split-backlog`; every tool via `state-step.py backlog_rel`; goal ≤ 200
  chars); archive rounds are automatic (`config.archive`: keep 30, min_batch 10; `archive-features.py due` →
  `/archive-features auto` when idle — devlog lines and shipped RELEASES rows move along); evidence has a budget
  checked by check-gate (`config.evidence`, **`warn` by default**, `enforce` opt-in: review 12 KB, impl 8 KB, contract
  10 KB, DESIGN 40 KB, binaries only for a `[manual]` AC); history notes are capped (tags kept);
  `tools/clean-workspace.py` reports `.pipeline/` waste (`--apply` is the owner's). Spec: `process.md` "History hygiene".
- **Flow efficiency is in force** (template `bc2dd0c`, ×4; owner F1–F5): the conductor reads a 20 KB core
  `auto-dev.md` plus only the current stage's `docs/ai-dev/conductor/stage-*.md` (pipeline instructions only — core + stage + profiles — under a loose 80 KB ceiling tested template-side; adopters
  get no size target and never drop or compress a rule to save bytes);
  `decisions.py add` auto-answers an entry **only when the role marked it `GATE: soft`** (`decision` / `review`, or an
  `action` whose recommendation is a retry / hand-off; never `plan`, never a hard gate — absent = hard) with a
  rejectable ASSUMPTIONS row; `tools/capabilities.py` + `requires` defer a project this machine cannot run (recorded
  `none`, regression owed, the batch gate due only on a capable host); every verify outcome lands in the feature's
  `verdicts.jsonl` (`tools/rework-report.py`); `/qa-batch page|import` runs manual QA from a private checklist page.
- **Tests run only when they are needed — the release cadence** (owner 2026-12-25; template `edb741c`, ×4;
  `config.verify.cadence: release`, knob `test-cadence`, in the `*-fast` presets). **Recommended for every project** by
  `/pipeline-settings` and ADOPTION; the key's default is still `task` (nothing changes until an owner turns it on).
  Under it every code feature, strict / escalated ones included, verifies on the quick set up to its `done` and waits
  `gate-pending`; the full `require` runs **once, on the owner's `/gate-batch` just before a deploy** (never due by
  itself), except the fix of a red regression, which runs it at its own DoD. Role runs go through
  `tools/focused-runs.py`: a filter that passed on the same source is reused, one over 200 tests / 5 minutes is refused
  the next time; mutation probes only on strict / escalated features. Reviewer coverage is unchanged (a
  `strict_paths` task always, every feature's last task, quick-review's triggers). Spec: `process.md` "Release cadence".
- **Test time must never multiply development time.** Unit / integration / regression testing is kept
  proportionate and simplified; a run that would stretch the schedule is cut down or moved off the loop, never
  waited on — but simplification never fakes a verdict (what did not run is recorded as not run). Codified in
  every repo's `conventions.md` §10 and `process.md` "Verification cost"; planner / architect / implementer apply it
  and reviewer check #9 (#8 on Unity) makes an unjustified slow or over-leveled new test a REWORK. **Round 1 is in
  force** (template `dc1a10a`, vendored ×4): `summarize-loop.py` reports `timing` (per-suite seconds, the 20
  slowest, `config.verify.slow_test_seconds` default 30) and a red run reruns **only its failing tests**
  (`run-tests.ps1 -Suite <s> -Rerun` through `config.runners.<s>.rerun_cmd`; the engine merges
  `<s>_rerun_results.xml` — a failure that passes there is `flaky`; the batch gate and F5 (a) fall back to a whole
  retry only without a rerun command; polyglot routes per project through `projects[].<s>.rerun_cmd`; the Unity
  runners have none yet). **Round 2 is in force** (template `ec8dd41`, vendored ×4; owner D1–D4): change-scoped
  test selection — `tools/select-tests.py` maps the feature's changed paths (`[<id>]` commits + the uncommitted tree)
  through `config.verify.selection.scopes` to per-suite / per-project filters, an unmapped path selects its owning
  `projects[]` entry whole (D2), a `strict_paths` path its owning project whole (D3, `selection.strict: project`;
  `scopes` narrows strict paths too); check-gate drops unselected suites from `this_verify` and `verify.selection`
  binds the summary to the selection digest; narrowed features owe their full regression (GATE-PENDING).
  `config.verify.full_regression`: `inline` (default) | `snapshot` (D1 — the batch gate on
  `.pipeline/regression/worktree` without the tree lock, bookkeeping `apply` under a short lock) | `off`; outside
  `inline` the strict periodic full run is dropped. `time_budget_minutes` → `verify_plan.budget`; polyglot
  `fail_fast`. **Round 3 is in force** (template `583360e`; owner D5–D8 — "a 10-minute implementation must not be
  followed by a 2-hour verify"): `config.verify.budget` caps a verify at `max(15 min, 2 × the task's implement step)`,
  predicted from `tools/test-history.py` (per-test EMA seconds + each suite's measured parallel factor; a suite never
  measured is never narrowed); over it the selection takes the core tier (`runners.<s>.core.filter`; slow tests are
  extended unless the architect tagged them Core) and then defers the costliest suites to the regression, frozen in
  `test-selection.json`. Polyglot validation builds only touched projects. Roles run tests only through
  `tools/focused-test.ps1` (selection filter, time cap, own-PID stop, `runs.jsonl`, `-Audit`; a run outside it is a
  REWORK). `tools/test-inventory.py` proposes extended / diet / stale tests (`TEST-INVENTORY.md`); deleting a test
  stays an owner-approved T2. Selection, `full_regression` and `budget` are **off by default** in every derivative
  (the owner opts in); the Unity runners follow none of them.

**Fast mode — Tier 0 + the `fast` profile (in force; proposal `fast-mode.md` §6/§9)**
- **The loop never asks:** every human stop is one entry in the feature's decision ledger, answered with `/decisions`; the loop moves on, `done` is unconfirmed, deploys stay the owner's (`RELEASES.md`), and `max_parallel` is also the WIP cap. Spec: `process.md` "Decision ledger (the loop never asks)".
- **Profiles:** `strict` (default) is the process as written; `fast` (`config.profile` or a feature's PLAN.md `- Profile:` line) makes the request the direction approval (planner `DEVIATION` is the only plan pause), records non-hard-gate role decisions in `ASSUMPTIONS.md` (rejected with `/decisions <id> reject A-n` → a rework feature) and defers `[manual]` ACs to `/qa-batch`. Spec: `process.md` "Profiles".
- **The full gate runs in batches under `fast`:** every verify (the DoD included) covers the quick set `config.verify.task_require` (unset: `validation` alone when a batch gate runs the rest and `require` has more — owner 2026-12-07; without a batch gate, and for strict's `strict_task_quick`, `require` without integration / playmode); `tools/batch-gate.py` runs the full `config.require` once for several features (due at `batch_size`, default 3, or when idle; a red batch spawns one fix feature, a second stops), so `done` there means quick-gate green with the feature waiting in `GATE-PENDING.md` (RELEASES `gate-pending` → `ready`). Contracts touching `config.strict_paths` (default auth / payment / migrations / security), repeated failures and rejected assumptions escalate a feature to strict (`check-gate` `profile_effective`). Owner opt-in `config.verify.strict_task_quick` (knob `strict-task-quick`, default off, 2026-11-03): a strict / escalated feature then runs the quick set on a non-last task and the full set at its DoD and on every `batch_size`-th task (`preset strict` turns it off). Settings: `/pipeline-settings`. Spec: `process.md` "Batch gate" / "Escalation to strict and the red-gate ladder".
- **Tier 2 under `fast` only** (`config.fast_options`, default on): the plan step goes to the architect, which writes every doc-stage artifact in one run, and the conductor chains the plan → spec → tasks gates in one step (the one exception to "one stage step per invocation"); a non-last task is reviewed mechanically by `tools/quick-review.py` unless a trigger fires, and the last task always gets the reviewer over every task (`check-gate` `verify.review_kind`). Strict and escalated features keep the canonical routing and a reviewer per task — except that a pre-existing-defect bug feature (`spawn --full-gate "pre-existing defect"`) escalated for that reason alone keeps the compressed doc stages, its verification strict (owner 2026-12-07). quick-review's triggers since 2026-12-07 (template `a1eb93a` + `420227b` / `757ebc9`, ×4): a gate AC (a SPEC line whose whole criterion is the scaffold's `overall_pass=true`) is proven by the green summary, not by a claim or a test name; `config.fast_options.review_paths` (owner-named shared code, default none; knob `review-paths`) sends a task to the reviewer; a generated path of an `implement`-routed kind whose unchanged generator was re-run is a check-scope T4 candidate (`regenerate_kind`) that quick-review clears **only** by running the owner's `config.resource.regenerate.<kind>` command on a clean working tree for a zero diff, undoing whatever that run changed — never on the implementer's report. preflight WARNs on a suite without `select_cmd` (focused-test refuses it) or `rerun_cmd`, and on `{results}` in a `projects[]` select / rerun command (aggregate-tests never substitutes it). `process.md` also carries the adopter-declared "Small changes outside the pipeline" bounds (off by default) and a machine check before long unattended runs. Spec: `process.md` "Compressed doc stages" / "Risk-triggered review".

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
  `candidate` is the reviewer's call — an owner's approval recorded with `/decisions <id> approve <glob> --trigger
  T2|T8` before a task's checkpoints makes a matching hit `approved` (still listed; never for T1/T5/T6/T7), and a
  path the contract names literally under an annotated human-gate pattern is committed (`gated_committed`) for
  the reviewer to judge; the only texts the tools read back are the protocol tokens
  (`config.gate_tokens`) and the history tags `[demote→<stage>]` / `[reconcile→<stage>]` /
  `[reconcile-hold→<stage>]` / `[depends→<id>]` / `[pre-existing→<id>]` / `[closed→<reason>]` / `[reopen→<stage>]` — every other text
  they write is a replaceable default (a translated conductor's dependency pause is recognized by its tag, never its
  words). reconcile and check-gate share their artifact readers (state-step.py), and reconcile never rewinds twice to
  the same stage — the second time, or before an undecidable DESIGN header, it holds the feature for a human.
- **Resource work is routed per kind (`config.resource.executors`, template `1f9534e`, vendored ×4).** Each row of
  DESIGN's Resource spec has a `Kind`; the config maps `{kind: executor}` (`*` = unlisted kinds, absent = `impl-agent`):
  `impl-agent` (the external agent), `claude` (the `implementer` subagent writes and runs the generator, never the
  external agent, even with one wired and under `impl_backend=codex`) or `implement` (the implement task's generator;
  `check-scope` T4 accepts the declared path when a generator is in the change set). The four derivatives ship
  `{"*":"claude", media/image/video/audio:"impl-agent"}` — migrations and codegen are Claude's, media is Codex's; Unity
  additionally pins `scene`/`prefab`/`so`/`asset` to Codex (its invariant "asset generation is always Codex" stands,
  and its constitution text is unchanged). Under `codex-native` / `agy-native` the host's implementer does all of it.
  Spec: `process.md` "Resource kinds and executors".
- **Otherwise the resource stage is the external agent's whenever one is wired** (always under `impl_backend=codex`);
  under `impl_backend=claude` with no agent wired (`impl_agent.cmd` empty, non-Unity) the `implementer`
  subagent writes and runs the generator scripts itself, with the same evidence (the generator in the change
  set + the `_impl.md` note, checked by the reviewer). Unity's asset generation is always the external agent's.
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
  token after `decision:` (bold and a trailing sign-off are fine; the scaffold's choice list is not) on the
  decision line of the Direction-approval section's own body (gate token `section_approval`; a `###`
  sub-section's bullets never count; the last line there decides — so a re-approval after a hold is appended
  there, never in a sub-section; without that section, the document's first decision line).
  `done` carries `status=passed` — or `status=closed` (+ `closed_reason`) when the owner closed the feature
  with `/decisions <id> close dropped|cancelled|superseded` (owner-only; a closed prerequisite never releases
  a dependent: `dependency-closed` is a human stop); terminal blocks carry `status=blocked` and end only by the
  owner's close or `/decisions <id> reopen <stage>` (never a hand edit of `state.json`; the history and its
  demotions stay); **recoverable pauses** (`status=blocked`, stage kept, usually `human_gate=true`) are
  re-evaluated by the next step — `.claude/loop.md` and `orchestrate.ps1` never treat them as terminal before a
  step has run — and once resumed leave no human gate behind (a fail inside the budget or a demotion to any stage
  but `plan` is the loop's next step).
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
  `git commit --only -- <paths>` — every path named, nothing else ever staged (owner 2026-12-04: no wrong file can ride along). Leftovers stay unstaged
  and are recorded in `history`/`next_action`; **the reviewer's "diff" is the checkpoint commit(s) +
  recorded leftovers**, never the raw working tree. Unity keeps its `.meta` carve-out.
- **Models and effort are owner settings, never edits to vendored role files** (`/pipeline-settings`): Claude roles
  in the `.claude/agents/*.md` front matter (`model.<role>`, `effort.<role>`); the conductors in
  `config.models.<claude|codex|agy>.conductor` — headless launches only (`orchestrate.ps1` passes `--model` /
  `--effort`; the dispatcher's `{model_args}` slot gives codex `-m` / `-c model_reasoning_effort`, agy `--model` /
  `--effort`), a hand-started session runs on what its owner opened; Codex roles as `spawn_agent` `model` /
  `reasoning_effort` and agy roles as `invoke_subagent` model display names (agy 1.6.2+) or tiers from `config.models.<host>.roles` (codex-dispatch);
  the external impl-agent in `impl_agent.model` / `effort` (app-server protocol only). `config.models` stays out
  of `config.codex` / `config.agy` (agy merges per key over codex; model ids do not cross hosts).
- **`git push` / deploy are never automated; a push on the owner's request is done by the session** (owner
  2026-12-04). The workspace root and all seven repos track `origin` on GitHub (`ta3ke/<repo>`, branch `main`). When
  the owner asks for a push in the conversation, the session pushes (a plain push from inside the repo — never a
  force-push, never through `git -C`, which the rule does not match); `git push` is an **ask** rule in both
  `Bash(...)` and `PowerShell(...)` forms in every repo's `.claude/settings.json`, so each push is confirmed even under
  `bypassPermissions` — except in a session opened at this workspace root, whose local settings **allow** it (owner
  2026-12-07): the owner's request in the conversation is the confirmation there. Loops, roles and tools never push;
  deploy stays the owner's.
- `.claude/settings.json` uses current permission semantics: file rules are `Read(path)` /
  `Edit(path)` only (`Write`/`Glob` rules are dead and were removed); runner/git allows are
  `PowerShell(...)` rules in both slash forms; the deny list is deliberately **lean** (secrets,
  `.github/workflows/**`, Unity engine-integrity files; `git push` is an ask rule) — dependency manifests are gated by the
  pipeline (`config.forbidden_files` + reviewer), not by settings. **Headless conductors run with
  `--permission-mode bypassPermissions`**, passed by `tools/orchestrate.ps1` on every step (owner
  decision 2026-10-17): since Claude Code 2.1.257 a settings-file `defaultMode: bypassPermissions`
  (the gitignored `.claude/settings.local.json`) no longer takes effect, and project `allow` rules
  apply only in a trusted workspace; the `deny` rules apply in every mode.

**Codex and Antigravity (`agy`) hosts**
- **The shipped default backend is `config.impl_backend: auto`** (owner 2026-12-26; template, derivatives, starters): the
  conducting host's own backend — Claude Code → `claude`, Codex → `codex-native`, Antigravity → `agy-native`. Config only,
  never written to state; an explicit `state.impl_backend` wins; a missing key still means `codex`. The tools know the host
  only from `--host` (default `claude`), so a native conductor passes it on every `state-step.py` / `codex-dispatch.py`
  call; the dispatcher takes the first enabled host. Spec: `process.md` "Implementation backend".
- **Who conducts and who implements are separate settings** (owner 2026-12-28): `host=auto|claude|codex|agy`,
  `implementer=self|external` (`config.implementer`; `external` = the external agent, only where Claude Code conducts; flags
  `/new-feature --host` / `--implementer`). `impl_backend` is only their stored form, kept because adopters hold hundreds of
  `state.json` with it: `claude` = Claude + self, `codex` = Claude + external, `codex-native` / `agy-native` = that host + self.
- **The host is chosen when a feature starts, never at registration.** A session a person opens runs an unpinned feature
  itself; the dispatcher asks `tools/pick-host.py` at the launch (`config.portfolio.host_order`, shipped `claude, codex, agy`; no
  key = always the first enabled host): ready, not under `min_remaining_percent` (default 10) of its usage unless all are,
  a free seat, then the last host, most free seats, the order. The three CLIs are asked (`claude -p "/usage"`, `codex
  app-server`, `agy usage --json`; no model call, about 5 s) and reused for 5 minutes. Knobs `host-order`, `host-min-left`;
  an adoption or re-sync asks the owner for the order.
- **The parallel baseline is five conductors — Claude 2, Codex 2, Antigravity 1, all enabled** (owner 2026-12-28; the shipped
  configs' `config.portfolio`): ADOPTION.md and `/pipeline-settings` recommend it, the owner decides per project, a missing
  host is left out. The tools' own defaults stay (no block = one feature at a time; no `hosts` = Antigravity off), so a sync
  never enables Antigravity — launched with `--dangerously-skip-permissions` — by itself.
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
  Workspace="inherit"}` — `Model` only when `config.models.agy.roles.<role>.model` names one (a model's display name
  with its effort, `Gemini Carbon (High)`, since agy 1.6.2 under a Gemini conductor on a personal Google account, or a tier
  `inherit|flash_lite|flash|pro`; never a model id — checked on 1.6.4). `define_subagent` (required `description`,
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
  template-first edit while conductors run. Antigravity is `enabled: false` in the tools' host defaults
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
  self-tests green (2026-12-28): check-gate 36, check-scope 19, state-step 61, portfolio 32, dispatch 27,
  verification-context 6, run-selftests 4, archive 37, decisions 21, batch-gate 21, focused-runs 23, select-tests 13, quick-review 13, pick-host 13, verdict truth
  table 25 cases + 6 guards (23 on the NUnit engine; failed-only rerun and timing included); pipeline-settings 21 (run by `/pipeline-settings`, deliberately not by
  preflight — each preflight test costs every verify). The stage tools' field measurements on EGtoR's real data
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
  (2026-10-17), and both live adopters' too. **Pipeline-level reference:**
  `ic_extend_001` on `auto-python-dev` branch `e2e-impl-codex` (kept) — config default
  `impl_backend=codex`, headless `orchestrate.ps1` (with the bypass flag), plan → done in 6 steps /
  19 min; the implement step's Codex turn ran through `run-impl-agent.ps1` → `codex app-server`
  (99.7 s, zero server requests), the checkpoint held only the contract's files + `_impl.md`, an
  independent reviewer PASS, `overall_pass=true` (unit 27/27, re-checked), no denied tool call. **Installed host CLIs (2026-12-11):** codex-cli 0.175.0, Claude Code 2.1.337, `agy`
  1.5.29.

- **The 2026-12-04 rounds are E2E-verified (2026-12-04)** on `auto-python-dev` branch **`e2e-flow-efficiency`** (kept):
  config `fast` + `impl_backend=claude`, change-scoped selection, `full_regression: snapshot`, budget 15 min, decision
  auto-policy on; `e2e_flow_001` (`WindowCounter.is_empty`) spawned by `decisions.py spawn` into `BACKLOG.md`, one
  headless `orchestrate.ps1` from the split instructions: compressed doc stages (`9236323`), resource clean-skip,
  implement (`0c1b6dd`), verify → `done` (`08643cb`, reviewer PASS, `verdicts.jsonl`, GATE-PENDING, RELEASES
  `gate-pending`), then `batch-gate.py run` → the snapshot worktree ran the full set (60 s) → PASS `9c4ca0a`, RELEASES
  `ready`, test history merged. 14 min spawn → done. The verify's tamper gate first paused the feature
  (`43cbccd`) because the operator committed template `914979f` mid-run — the drift-check caught it, the ledger entry
  stayed `hard` (not auto-answered); vendored (`b1958fa`), answered `rerun`, resumed. Follow-up from it (template `abc1ad7`, ×4):
  a `fast` verify now also runs the suites the selection narrowed to a filter (`verify_plan.selected_in_fast`,
  `selection.in_fast`); the reviewer ran as a background `Agent` in the headless step and the conductor waited for its
  notification — the documented fallback, not a defect.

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
  stale-pass rests on the clean-first convention; no hooks/WebFetch deny under `bypassPermissions`.

## Live adopters (outside this workspace)

Three live adopters, all deriving from `auto-polyglot-dev`: EGtoR, MyLifeDigitalTwin and lottery. (SaltParty —
`C:\bck\UnityWorks\SaltParty` ← `auto-unity-dev` — is **discontinued**, owner 2026-10-17: no sync guidance
is prepared for it and it is not tracked here; `auto-unity-dev` itself stays a maintained derivative.)
Each is synced by a session opened **in the adopter** (doctrine above); the per-sync detail — anchor, register of
deliberate adaptations, skip decisions, sync log — lives in each adopter's `docs/ai-dev/UPSTREAM.md`, which is the
truth this list summarizes (read it before preparing anything). **Syncs run with the owner's own prompt
`프롬프트/ai-dev파이프라인채택 - 기존 프로젝트에 적용.txt`** (the whole source is re-compared every time; prior decisions are
inputs, never auto-applied — one whose source area changed or whose premise no longer holds is re-asked individually,
the rest are confirmed as one "keep" batch; choices wait for the owner) — owner 2026-12-04: no separate
workspace-written sync guides.

**Pending for every adopter at its next sync: host and implementer as separate settings, the host chosen at the start** (polyglot b111fb6,
template a6b8512): the owner decides on `host_order`; without the key nothing changes, and no `state.json` is touched. The
`impl_auto` of the source's earlier 2026-12-28 commits is gone and must not be taken.

**Pending for every adopter at its next sync: the models per subagent** (polyglot b111fb6, template a6b8512) — the table in `process.md`
"Reviewer independence" shown beside the adopter's own values and asked once per host; values it chose are kept. The Antigravity
model names need agy 1.6.2+.

**Pending for every adopter at its next sync: the parallel baseline** (polyglot b111fb6, template a6b8512) — `config.portfolio` 5 = Claude 2,
Codex 2, Antigravity 1: shown beside the adopter's current value (EGtoR 3, MyLifeDigitalTwin 4, lottery 1; none sets `hosts`) and asked once.

**Pending for MyLifeDigitalTwin at its next sync: the 2026-12-26 engine fixes** (polyglot `128cafa`, template `ba7003a`) — gate-AC
proof, per-project core tier, one `batch_size` reading, doc-drift, and `focused-test.ps1 -Project` runs counted from
`results_glob`. Its first budgeted verify after the
sync defers instead of narrowing until each project's results were attributed once.

**Pending for MyLifeDigitalTwin at its next sync: the review fixes of 2026-12-26 / 27** (polyglot `ea24d84`, template `67800a2`): narrowed
runs credit nothing, a red regression's fix runs the full set whole, role runs that proved nothing exit 6 and stay in the
audit, a rerun that missed a failing test asks for a whole run, the release regression and its credit need committed source,
quick-review's undo confined to its own paths, one conducting host per `auto` feature (`host-busy`), `git mv` committed whole.
An adopter with a `node --test` project also takes `junit-reporter.mjs` (nodejs `a82acff`); one with Gradle adds `--rerun` after the
test task in its `select_cmd`.

**Pending for MyLifeDigitalTwin at its next sync: the `focused-test.ps1` quoting fix** (polyglot `c5e2fbd`, template `41f72a4`): a
double-quoted `"{filter}"` in `select_cmd` with a space or `|` ran no test and was recorded as a fail.

**Pending for MyLifeDigitalTwin at its next sync: `impl_backend: auto`** (polyglot `4079430`, template `aea0dec`). It runs `claude`; the switch is
the owner's choice.

**Pending for MyLifeDigitalTwin at its next sync: the release cadence** (template `edb741c`) — recommended there, the owner
decides (`config.verify.cadence`); without the key nothing changes.

**Pending for MyLifeDigitalTwin at its next sync: the 2026-12-07 fast-mode friction fixes** (polyglot `caa55d9` +
`5311fb9`, template `a1eb93a` + `420227b` / `757ebc9` — gate AC, `review_paths`, `config.resource.regenerate`, the `validation` quick-set default under a
batch gate, compressed doc stages for pre-existing bug features, the `select_cmd` / `rerun_cmd` WARNs). An adopter on
`fast` with a batch gate and no `task_require` stops running unit on every task after it — decide `task_require` at
that sync (MyLifeDigitalTwin sets `[validation]` explicitly, so it is unaffected).

**Pending for MyLifeDigitalTwin at its next sync: the core-tier / doc-drift fix** (polyglot `6a5cc59`, template `d131c47`):
the budget's core tier counts only tests whose JUnit results carry the core tag as a category property (an untagged or
unmeasured suite is deferred whole, never "narrowed"); `test-inventory.py` lists tagging candidates and
`--core-check`s the budget; `pipeline-settings.py doc-drift` and preflight flag prose stating a setting value the config
no longer has. Before an adopter turns `verify.budget` on, its runner results must carry categories.

**Pending for MyLifeDigitalTwin at its next sync: the impl-agent driver orphan fix** (polyglot `1fd15e8`,
template `f62a314`, copy-verbatim `tools/mcp_impl_driver.py`): on Windows the shell is spawned suspended and resumed
only after its Job Object assignment, so a timed-out agent turn can no longer leave the agent running outside the job.

**Pending for MyLifeDigitalTwin at its next sync: EGtoR's 2026-12-11 donor requests, answered upstream** (polyglot
`28d4ba0` + `b48a786` + `f941323` + `d9d62f5` + `7bd5312`; template `e78e19a` + `8c0b489` + `62e64fc` + `cf0da3b` +
`1053eac`):
- the config schema accepts `runners.<s>.core.tag` (the docs and `select-tests.py` / `test-inventory.py` already read
  it); `archive-features.md` / `process.md` name the auto round as the exception to "human-triggered / never from
  `/loop`" (㊲ / ㉟);
- check-gate's trace / mapping coverage ignores an AC id cited right after another known feature's id (`cm_x AC-3`,
  `` `cm_x` (AC-3) ``, and the ACs listed on from it) — only adjacency counts (⑯a);
- the driver fails closed when its kill job cannot be set up (㊳): EGtoR's behaviour (injectable `_win_api`,
  owner-checked `ResumeThread`, no `taskkill` fallback, a failed cleanup returns 1) with the donor's design rationale
  and EGtoR's self-test cases at a lower cost. Its self-test is the longest one in preflight and runs alone. Measurements and the live
  `codex app-server` check: `HISTORY.md` 2026-12-11.

- **EGtoR** — `C:\bck\works\EGtoR\sources`, at polyglot `ea24d84` (2026-12-27, its 18th sync, `c32400852`; its
  ledger is state-shaped). Register highlights: `fast`; `strict_paths` = the defaults + its PascalCase domain paths;
  portfolio `tree-lock`, `max_parallel` 3, `priority` `cm_app_*` / `cm_admin_*`; translated gate tokens (Korean
  scaffold); TRX support in the verdict / merge layer; `impl_backend=auto` (owner 2026-12-12, the upstream files since sync 18; its `impl_agent.cmd="codex app-server"`
  applies when Claude Code conducts — under a native host the native implementer does all resource work; no `config.models.codex.roles`, so its native implementer and
  reviewer share one model — heightened scrutiny only; owner 2026-12-11: split them with
  `config.models.codex.roles` at its next sync, the models chosen there); `mcp_impl_driver.py` is the source's file;
  its `focused-runs.py` also counts TRX results (a candidate for upstream);
  `resource.executors` `{"*":"claude", media/image/video/audio:"impl-agent"}`; `verify` — `cadence: release` with `focused_cap_minutes` 15 and
  `focused_max_tests` 1000, `task_require=[validation]`, `batch_size` 5 and `strict_task_quick` (neither applies under the release cadence), `full_regression: snapshot`, no `known_env_failures` left, `selection` / `budget`
  unset until the snapshot regression's measurements match its predictions; backend `select_cmd` / `rerun_cmd` /
  `rerun_filter` and frontend / android `select_cmd` wired. Owner decisions on record (2026-12-04): `selection.strict:
  "scopes"` when selection is turned on (its strict paths all sit in the one backend project). Its own work (not upstream):
  `tools/generators/gen-selection-scopes.py` maps backend modules only (frontend / android scopes are its next step);
  zero `Extended` tags while 47 slow integration tests hold ~228 of 359 summed minutes. VSTest TRX carries no xUnit
  traits, so since sync 16 its backend suites declare `tags` (a `dotnet test --list-tests --filter Category=<tag>` query
  per tag) and `merge-junit.py --tags-from` writes `<property name="Category">`; tagging the slow tests is its next step.
  Its donor requests ⑯ ㉟ ㊲ ㊳ are closed (sync 18); ㊱ (`decisions.py` `HARD_GATE` has no Korean
  §3 vocabulary — the role's `GATE: soft` mark stays the guard) is **held** by owner decision 2026-12-11.
  Owner decision 2026-12-07: a two-tier regression (batch gate on the core tier, the `Extended` tier on its own
  cadence, a `core-ready` release state) is **deferred until measured** — decided only after EGtoR's results carry
  categories, its slow tests are tagged and the history shows the real core / extended split.
- **MyLifeDigitalTwin** — `C:\bck\works\MyLifeDigitalTwin`, at polyglot `ebbb27c` (2026-11-04, `0aa2b16`). **Also
  pending:** verification cost rounds 1–3 (polyglot `6bf78d1`), history hygiene and flow efficiency (polyglot
  `7ef6362`). Register: `impl_backend: "claude"`, `projects[]` = workspace · api (off) · shared · android, English
  template headings (default gate tokens), Korean feature docs and `project/*`; `fast`, portfolio `tree-lock` ×3 with
  `priority: [email_login]`, `task_require=[validation]`, `batch` 5; models — headless Claude conductor `opus`/high,
  architect and reviewer `effort: high`, impl-agent `gpt-6-astra`/medium. Note: implementer `inherit` + conductor
  `opus` = the reviewer's model, so its reviewer independence is heightened scrutiny only (the owner's call there).
  doc-drift (2026-12-07): its CLAUDE.md:148 states `max_parallel` 3 while its config says 4.
- **lottery** — `C:\bck\AI\playground\lottery`, at polyglot `ea24d84` (2026-12-27, `392eaeb`; registered here
  2026-12-07, owner). A FastAPI + React PWA + Rust (PyO3) product: `projects[]` = server (uv / pytest) · web (pnpm / Vitest) · engine
  (cargo test as a validate check, no JUnit). Register highlights: feature branches with owner-approved `main` merges;
  `fast`, `cadence: release`, `batch_size` 3, no `task_require` (validation per task); `impl_backend=auto` (owner 2026-12-27);
  `resource.executors` routes `api-types` to `implement` with `config.resource.regenerate.api-types` set; five
  `review_paths`; `select_cmd` / `rerun_cmd` wired for server and web. Its `docs/ai-dev/project/PIPELINE-IMPROVEMENTS.md` (2026-12-07) is the
  measured session the 2026-12-07 round came from; its local items (shared test fixture, power-plan note,
  small-change criteria in its CLAUDE.md) are its own.

## Routing rule (read this first)

When you work on files inside a subproject, **that subproject's `CLAUDE.md`, `AGENTS.md`, and
`docs/ai-dev/conventions.md` are authoritative — read them before doing anything.** They own the gates,
file-scope rules, verdict mechanics, security policy, and rework templates in full. This root file
only maps the workspace, the shared model and the standing doctrines; it does not restate those rules.

Shared-skeleton edits follow "Template-first, then vendor" above. Real-project adoption and re-sync
follow each repo's `docs/ai-dev/ADOPTION.md` and the sync doctrines above; [`ADOPTING.md`](ADOPTING.md) is the
owner's Korean summary of that procedure (intentionally Korean, like `.claude/loop.md`) — keep it in step with ADOPTION.md.

Note: all seven repos mandate **Korean chat responses** (technical tokens stay verbatim) but keep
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
  a push only on the owner's request (ask-confirmed); deploy stays manual.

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

`auto-unity-dev` adds `impl_backend` (`auto` shipped; `codex` = the external agent, `claude` = the `implementer`
subagent writes runtime code directly); asset generation is always Codex and verification is always the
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
