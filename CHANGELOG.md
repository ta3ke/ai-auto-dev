# Changelog

User-facing changes to the shared auto-dev pipeline (`auto-dev-template` and its vendored derivatives), newest
first. Each entry says what changed, what it means for a pipeline owner, and how to use or undo it. The
engineering narrative behind an entry is in [`HISTORY.md`](HISTORY.md); the current rules are in each repo's
`docs/ai-dev/process.md`.

## 2026-12-28 — Default models and efforts per subagent

### What changed

- The shipped settings name a model and effort for each AI and subagent (the table is in `process.md` "Reviewer independence").
  Until now most followed your own CLI settings. **Planner and implementer always follow the conductor.**

### What it means for you

- With Claude conducting on `opus`, the same model writes and reviews. Codex and Antigravity review with
  another model than they write with.
- An adoption or re-sync shows the table beside your values and asks; it overwrites nothing you chose.

### How to use or undo it

- `/pipeline-settings model.<role>=…`, `effort.<role>=…`, `conductor.<host>.model=…`, `role.codex.<role>.model=…`,
  `"role.agy.<role>.model=Gemini Carbon (High)"` (Antigravity 1.6.2 or newer). The value `default` removes a setting (`model.<role>=inherit` for Claude).

## 2026-12-28 — Parallel baseline: five conductors

### What changed

- The shipped configs run up to **five features at once: Claude 2, Codex 2, Antigravity 1**. Until now they carried no parallel
  setting (one feature at a time).
- An adoption or re-sync recommends the same and asks you; your project's current value is shown beside it.

### What it means for you

- Antigravity is started with `--dangerously-skip-permissions`; enabling it is your consent to that.
- Only planning, spec and task documents are written side by side. Implementation and verification still go one feature at a time.
- Turn off a host whose CLI is not installed or logged in, and lower the total when memory is short.

### How to use or undo it

- `/pipeline-settings parallel=5 host.claude.parallel=2 host.codex.parallel=2 host.agy.parallel=1 host.claude.enabled=true
  host.codex.enabled=true host.agy.enabled=true`, then `tools/portfolio.ps1 run`. Back to one: `parallel=1`, or `parallel=off`.
- A preset sets `parallel` too: apply it first.

## 2026-12-28 — Who conducts, who implements, and when it is decided

### What changed

- **Two settings instead of one:** `host` says which AI conducts a feature (`auto`, `claude`, `codex`, `agy`), `implementer` who
  writes its code (`self` = the conducting AI, `external` = Codex, only where Claude conducts).
- **The AI is chosen when the feature starts, not when it is registered.** A session you open runs the feature itself. The
  dispatcher shares unpinned features out over the free seats; until now it gave all of them to Claude.
- The dispatcher passes over an AI with less than 10 % of its usage left, keeps a feature with the AI that worked on it last, then
  takes the one with the most free seats, then your `host_order`.
- The backend picker of earlier the same day (`impl_auto`) is gone: it could pin a feature registered in Claude Code to Codex,
  which that session then could not run.

### What it means for you

- A project without `host_order` behaves as before. An adoption or re-sync asks you for the order.
- No `state.json` changes. `--backend` and `impl=` still work.
- When Codex or Antigravity conducts, one model writes and reviews unless you give the reviewer another one.

### How to use or undo it

- `/pipeline-settings host=auto implementer=self host-order=claude,codex,agy`; one feature: `/new-feature <id> "<goal>" --host claude`.
- Usage floor: `host-min-left=<0-100>`. Off: `host-order=none`. What each AI answers now: `python tools/pick-host.py`.

## 2026-12-27 — Fixes from a third review

### What changed

- Interrupting `tools/orchestrate.ps1` with Ctrl+C no longer blocks the feature until that shell is closed.
- `/gate-batch run` while another feature is being worked on says `WAIT` again, instead of asking to commit its files.
- The fix of a red regression that passed with uncommitted source is listed `gate-pending`, not `ready`.
- A damaged line in the focused-run log no longer stops every role test.

### What it means for you

- After rebuilding or reinstalling something Git ignores (a compiled extension, a generated client, packages), focused tests
  are rerun with `-Again`; the pipeline cannot see such a change by itself.

## 2026-12-27 — Fixes from a second review of the week's changes

### What changed

- **`/gate-batch run` before a deploy needs committed source** (release cadence, unless `full_regression` is `snapshot`, which
  tests the commit). It names the uncommitted files; commit or remove them and run it again.
- **A focused test run that proved nothing is no longer quiet.** No matching test, no result file, or an overlap with another
  run of the same project ends with exit code 6 and stays on the reviewer's list until a test passes.
- **A failed-only rerun that could not rerun a failing test** asks for a whole run instead of leaving the answer open.
- **A strict feature whose test selection left suites out** waits as `gate-pending` instead of being marked `ready`.
- Under `impl_backend: auto`, a resumed feature is reserved for its host again, and a long step no longer loses the reservation.
- A moved file (`git mv`) is committed whole; `/pipeline-settings` no longer lets a preset overwrite an answer you gave.

### What it means for you

- Gradle projects: put `--rerun` after the test task in `select_cmd` (Gradle 7.6+); preflight warns when it is missing.
- Node projects of your own: copy `junit-reporter.mjs` again. A test file without any `test()` call no longer counts as a
  passed test, so a suite made only of such files is red.

## 2026-12-26 — Fixes from a review of the week's changes

### What changed

- **Failures that could read as passes are closed.** Rerunning only the failed tests no longer clears a Node test file that
  crashed; Node projects use a reporter that also shows a test failing beside green subtests; a partial test run can no
  longer mark waiting features as fully tested.
- **One host per feature under `impl_backend: auto`.** While one tool's session works on a feature, another waits
  (`host-busy`) instead of working on it too. If that session is really gone, say so and the takeover command is run.
- **`/gate-batch run` refuses a run that could only fail** (an unfinished fix, a missing tool on this machine) and says why.
- The mechanical review no longer touches other features' uncommitted documents.
- Test filters and result paths with spaces, quotes or `$` reach the test command unchanged.

### What it means for you

- Nothing to configure. A Node project of your own needs `junit-reporter.mjs` copied from `auto-nodejs-dev/app/tools/` and
  named in its three unit commands; without it a parent test's own failure stays invisible.

## 2026-12-26 — Role test runs accept filters that name several tests

### What changed

- `tools/focused-test.ps1` lost the double quotes of the configured `select_cmd`, so a filter with a space or `|`
  (`test_a or test_b`) ran no test and was recorded as failed. The filter now arrives whole.

### What it means for you

- Nothing to configure. A project that switched to single quotes to avoid this keeps working.

## 2026-12-26 — The default backend follows the host you run (`impl_backend: auto`)

### What changed

- A new project setting, `impl_backend: auto`, uses the backend of whichever host conducts the feature: Claude Code →
  `claude`, Codex → `codex-native`, Antigravity → `agy-native`. The template's example, the four derivatives and the two
  starters now ship it (they had `codex` or `codex-native`).

### What it means for you

- The same feature can be continued from any host; none refuses it. A feature with its own backend keeps it.
- In Claude Code the code is now written by Claude's own implementer instead of the external Codex agent. It is then
  reviewed on the same host, so give the reviewer a different model if you want stronger independence. Images, video and
  audio still go to Codex where `resource.executors` says so.
- A project without the setting still behaves as `codex`. Live adopters are unchanged until their next sync.

### How to use or undo it

- `/pipeline-settings impl=auto`, or `impl=codex` for the previous behaviour. Pin one feature with
  `/new-feature … --backend <value>`.

## 2026-12-26 — Role-run limits work per project; the mechanical review no longer overstates its proof

### What changed

- **Polyglot role test runs are counted.** `focused-test.ps1 -Project` now reads the JUnit files the run wrote under the
  project's `results_glob`, so the 200-test limit works there. A run that executed no test (`no_tests`) or wrote no result
  (`no_results`) is no longer recorded as a pass and reused. When two runs of the same project and suite overlap, or the
  results are not JUnit, the count stays unknown and only the time limit applies.
- **The mechanical review says what was proven.** The scaffold's `overall_pass=true` criterion counts as proven only when
  the full test set ran whole; otherwise the review names the suites still owed to the batch gate (or to the feature's last
  verify). A criterion written after the scaffold's note is treated as a real one. Generator reproduction handles renames,
  staged files, failed undos and later commits.
- **The time budget's core tier is measured per project**, so one project's test tags no longer make another look measured.
- `/pipeline-settings` and the gate read an invalid `batch_size` the same way, and the document check no longer takes
  another setting's number for it.

### What it means for you

- Nothing to turn on. A broad per-project filter that used to pass unnoticed may now be refused the second time: narrow it.
- With a time budget on a polyglot repository, the first verify after the update defers instead of narrowing until each
  project has run once.

## 2026-12-25 — Tests run only when needed: the release cadence (recommended)

### What changed

- **New setting `config.verify.cadence`** — `release` (recommended) or `task` (the default, today's behaviour). With
  `release`:
  - the full test set runs **once, just before a deploy**, when you call `/gate-batch` — not every few features, not
    when idle, not at the end of a sensitive feature;
  - each task's verify is the quick gate (validation by default), sensitive features included;
  - an agent does not run again a test filter that already passed on the same source, and a filter that ran more than
    200 tests or 5 minutes is refused the next time (narrow it);
  - mutation probes run only on sensitive (strict / escalated) features.
- `/pipeline-settings` recommends it first; the `solo-fast` and `team-fast` presets include it.

### What it means for you

- Turn it on: `/pipeline-settings test-cadence=release`. Undo: `test-cadence=task`.
- A finished feature reads `gate-pending` until your `/gate-batch` passes — **do not deploy it before that**.
- An integration defect shows up before the deploy instead of right after its feature, and several features may be
  its cause; run `/gate-batch` earlier when a group grows large.
- Reviews of sensitive tasks are unchanged. A sensitive feature whose file paths do not show it (rewards,
  permissions) needs `- Profile: strict` or an `- Escalate: <reason>` line in its PLAN.md.
- On Unity it needs `config.verify.full_sequence`. The derivatives have the tools with the setting off; adopters get
  them at their next sync.

## 2026-12-11 — The external-agent driver stops instead of running unowned; another feature's AC no longer counts

From EGtoR's sync ledger (its donor requests ㊳ and ⑯a), decided by the owner.

### What changed

- **`tools/mcp_impl_driver.py` (Windows) fails closed.** If the driver cannot put the agent's shell into its kill job,
  it now kills that shell and returns 1 instead of running the agent anyway; it resumes the shell only after checking
  that the thread it resumes is that shell's own; a cleanup that fails turns the result into a failure. The PID-based
  `taskkill` fallback is gone — it could not prove which processes were ours.
- **check-gate's AC coverage reads only this feature's ACs.** In DESIGN's trace and TASKS' mapping, an AC id written
  after another feature's id in the same cell (`cm_other AC-3`, `cm_other (AC-3)`) is that feature's criterion and no
  longer satisfies this feature's AC-3.

### What it means for you

- A setup failure in the driver now shows up as a failed implementation turn rather than a turn that might leave the
  agent running. Nothing to configure.
- The driver's self-test grew from ~19 s to ~46 s and preflight runs it alone, so a preflight that does not reuse its
  cache (a feature's DoD, every batch gate) takes about half a minute longer.
- A DESIGN / TASKS that covered an AC only through another feature's citation now fails the tasks gate; write the row
  for this feature's own AC. (None of EGtoR's 587 features changed.)
- The derivatives have both (template `62e64fc` + `cf0da3b`, `8c0b489`); adopters get them at their next sync.

## 2026-12-11 — A config may name its core tag; the archive auto round is stated consistently

From EGtoR's sync ledger (its donor requests ㊲ and ㉟).

### What changed

- **`runners.<suite>.core.tag` is now valid config.** The budget docs, `select-tests.py` and `test-inventory.py`
  already read it (the category the core filter removes, default `Extended`), but the config schema rejected it, so a
  project whose slow tests carry another category could not say so.
- **The archive auto round is no longer contradicted.** `/archive-features` said "never run phase 2 from `/loop`" and
  `process.md` said archiving is "human-triggered", next to the auto round the same command defines; both now name the
  auto round (`config.archive.auto`) as the exception. No behaviour changed.

### What it means for you

- Nothing to configure. Add `"tag": "<category>"` beside `filter` in a suite's `core` block only if your slow tests are
  tagged with something other than `Extended`. The derivatives have it (template `e78e19a`); adopters get it at their
  next sync.

## 2026-12-07 — A timed-out external-agent turn no longer leaves the agent running

### What changed

- **`tools/mcp_impl_driver.py` (Windows):** the agent's shell now starts suspended and is resumed only after it is in
  the driver's kill job. Before, a child the shell created in that gap escaped the job, so when a turn hit
  `impl_agent.timeout` the agent could keep running — and keep editing the working tree — after the driver returned.
  It showed most under load (5 of 8 timed-out runs on Python 3.14 beside a parallel preflight).

### What it means for you

- Nothing to configure. The derivatives have it (template `f62a314`); an adopter gets it at its next sync with the
  rest of the copy-verbatim set.

## 2026-12-07 — The verify budget no longer trusts an untagged core tier; stale setting values in docs are flagged

From an adopter's sync (EGtoR): its integration suite's core filter (`Category!=Extended`) removed nothing because no
test carried the tag, yet the budget's estimate assumed every slow test was gone (about two thirds of the suite's
time). And several documents still stated setting values the sync had changed.

### What changed

- **The core tier counts only tagged tests.** The test history now records each test's categories from the JUnit
  results (`<property name="Category" value="Extended"/>`). The budget predicts the core tier's saving from those tags
  alone; a suite whose results carry no categories, or whose slow tests are untagged, is not narrowed — over the
  budget it is deferred to the regression whole.
- **Tagging candidates are listed.** `python tools/test-inventory.py --write` gives every slow test its tier
  (tagged / core / untagged / tags unseen); the untagged ones are what to tag.
- **Stale values in documents are flagged.** `python tools/pipeline-settings.py doc-drift` lists every line of the
  current-state documents (CLAUDE.md, process.md, conductor/*.md, …) that states a current value of `batch_size`,
  `max_parallel`, `slow_test_seconds`, … that the config no longer has. preflight shows these as WARNs, and
  `/pipeline-settings` shows them right after a change.

### What it means for you

- **Before turning on `config.verify.budget`:** make the runner's JUnit results carry the categories (a TRX / NUnit
  converter must copy `TestCategory` into `<property name="Category">`), tag the slow tests, and let each suite run
  once. preflight WARNs while a core filter cannot be shown removing anything.
- **Tagging shortens the in-loop verify only.** The batch gate and the snapshot regression still run every test, so
  their time falls only through the test diet (deleting / merging tests, owner-approved) or faster tests.
- Prefer naming a setting in prose without its value; the value lives in the config.

## 2026-12-07 — Fast mode loses less time to its own checks

An adopter measured one `fast` session (about 4.4 hours of work over five features): 20–30 % went to pipeline
friction — every mechanical review of a non-last task fell back to the reviewer on the same two false alarms, every
verify ran the full gate, and no suite had a focused-run or failed-only rerun command.

### What changed

- **The gate AC no longer blocks the mechanical review.** An acceptance criterion whose whole SPEC line is the
  scaffold's `` `<logs>/ai_loop_summary.json` `overall_pass=true` `` is proven by the green summary — the implementer no longer has to claim it
  and no test has to carry its id.
- **A re-run generator can be proven by re-running it.** When a task regenerates a generated file of an
  `implement`-routed kind without editing the generator, set `config.resource.regenerate` (`{"<kind>": "<command>"}`,
  e.g. `{"api-types": "pnpm -C web gen:api"}`): the mechanical review runs it on a clean working tree and passes
  only on a zero diff (whatever it changed is undone and the reviewer is called; uncommitted leftovers send the task
  to the reviewer without a run). Without it the reviewer is called as before. The
  implementer's report is never accepted as the proof.
- **Shared code can always get a reviewer.** `/pipeline-settings review-paths=<glob,...>` (`config.fast_options.review_paths`,
  default none): a non-last task that changes one of those paths gets the reviewer instead of the mechanical review.
- **Batching works out of the box.** Under `fast` with a batch gate (`batch_size` > 0, the default 3), an unset
  `config.verify.task_require` now means `validation` alone (when `require` has more); the unit suite runs in the
  batch gate. Without a batch gate (`batch_size` 0) the former default stays, so unit still runs on every task. Before, the default equalled
  `validation,unit`, so nothing was batched. To keep running unit tests on every task, set
  `/pipeline-settings task-gate=validation,unit`.
- **Pre-existing-defect bug features skip the separate doc runs.** A pre-existing-defect bug feature (spawned with
  `--full-gate "pre-existing defect"`) gets the one-architect doc stages; its verification stays strict.
- **preflight warns** about a suite without `select_cmd` (roles cannot run focused tests) or `rerun_cmd` (no
  failed-only rerun), and about `{results}` in a `projects[]` select / rerun command (`aggregate-tests.ps1` never
  substitutes it there — write to the project's `results_glob`). The
  polyglot sample now ships complete `select_cmd` / `rerun_cmd` / `rerun_filter` wiring.
- **Documented:** adopter-declared "small changes outside the pipeline" (off by default, bounds in `process.md`), and
  a machine check (power plan, other load) before a long unattended run.

## 2026-12-04 — The instruction budget is a loose ceiling, not a target

EGtoR's conductor instructions came to ~75 KB per fast verify step (core 41.6 + stage-verify 21.7 + profiles 11.6),
over the 60 KB the template itself only just met (60.0 KB) — and that 60 KB also counted CLAUDE.md / AGENTS.md, where
an adopter's product rules live.

### What changed

- **Only pipeline instructions are measured** (core `auto-dev.md` + the largest stage file + `profiles.md`), under a
  loose **80 KB** ceiling (core ≤ 35 KB), tested in the template only (now 39.9 KB).
- **Adopters have no size target.** Keep adaptations in the stage / profile files rather than the core; never drop or
  compress a rule to save bytes (`conventions.md` §10 item 8).

## 2026-12-04 — One sync rulebook: ADOPTION.md holds the rules, the owner's prompt starts them (v3)

The adoption guide's own prompt (v2.1) and the owner's prompt disagreed (delta-only vs whole-source review, append-only
vs state-shaped ledger, automatic vs approved conflict handling), and neither listed the source's own meta-content.

### What changed

- **The rules live in `docs/ai-dev/ADOPTION.md`** (every repo, fitted to its stack): §1 "Donor meta — never
  copied" and Part C's "Sync procedure" — pin an anchor, re-compare the whole source, re-ask only decisions whose
  source area or premise changed, propose per-class answers to true conflicts (engine: source + your adaptations;
  identity/config/project docs: yours) and apply them only once approved, run the cleanup checks, preflight + truth
  table + a build-only smoke verify, commit `sync(<source>): … [anchor …]`.
- **The prompt is six lines**: `프롬프트/ai-dev파이프라인채택 - 기존 프로젝트에 적용.txt` (the master; each ADOPTION.md
  Appendix copies it, only `source:` differs) tells the session to read the **source's** ADOPTION.md at the anchor
  and follow it, plus the owner's standing requirements (plan first, memory untouched, `.claude` required, open
  choices wait). The rules travel with the source version you sync to.
- **Donor meta is never copied**: the source's devlog entries, history/changelog/proposals, its commit history,
  `.template-sync.json` and the template governance files, its features / archive / reports / ledger rows, its config
  values, its samples, and the README/CLAUDE/AGENTS sections that describe the source repo itself; `.pipeline/**` is
  machine-local. `BACKLOG.md` is made by `split-backlog`, never copied.
- **The UPSTREAM ledger is state-shaped**: every section is rewritten to the current truth (a new "Remaining
  differences" table); only the Sync log grows.
- **`.template-sync.json` is always deleted** from an adopted product (Part A no longer keeps it).

## 2026-12-04 — An integration suite you have is a required suite (documentation)

From EGtoR: while its integration suite sat outside `config.require`, no gate ran it and HTTP-surface regressions
piled up unseen (its 2026-07-01 audit); it has required integration since.

### What changed

- **The rule, written down** in `process.md` "Required-suites policy", the config schema, `ADOPTION.md` and the
  template's PROJECT / ARCHITECTURE seeds: when you wire `runners.integration.cmd` (polyglot: an enabled project with
  an `integration` block), add `integration` to `config.require`. Leave it out only when the project has none, or
  write why in the config `_note` next to `require`.
- **Cost is not a reason to leave it out** — under `fast` it runs in the batch gate, and change-scoped selection
  narrows a feature's own run.
- **Nothing changes by itself**: the default stays `["validation","unit"]`, and no tool checks the rule (owner
  choice). Unity already requires all three suites.

## 2026-12-04 — Flow efficiency: lighter instructions, fewer pauses, environment-aware verifies, QA in one sitting

From EGtoR's month: 53 environment waits (2,084 h — e.g. no Android SDK in the cloud session), 523 decision-ledger
round-trips (most answered at once), 148 pending manual QA checks, and ~290 KB of instructions read on every step.

### What changed

- **Instructions read per step: ≤ 60 KB** (template; was ~167 KB). `auto-dev.md` keeps the loop; each stage's detail
  is in `docs/ai-dev/conductor/stage-<stage>.md`, read only for that stage.
- **Routine decisions do not stop the loop.** A role marks a question `GATE: soft` or `hard`; soft `decision` /
  `review` questions (and retry / hand-off actions) take the recommended option at once and are recorded as an
  assumption you can reject later (`/decisions <id> reject A-n`). Direction, dependencies, secrets, deploy, data
  deletion and anything not marked soft still wait for you. Off: `"decisions": {"auto": false}`.
- **Projects declare what they need** (`"requires": ["android-sdk"]`). A machine without it skips that project
  (recorded as not run) and the full regression runs on a machine that has it — no more red verifies and waits.
- **Rework is traced**: `python tools/rework-report.py` shows why tasks went back.
- **Manual QA in one sitting**: `/qa-batch page` gives you a private checklist page (works on a phone);
  `/qa-batch import` records your answers.
- **Commit rule wording**: every commit names its paths one by one; the old bulk-add explanations are gone.

## 2026-12-04 — History hygiene: what a live project accumulates stays bounded

Measured on the two live projects: EGtoR had 537 features (none archived), 110 MB of reports (53 MB of committed
screenshots), a 513 KB PROJECT.md read on every step (89 % backlog), and 3.2 GB under `.pipeline/`. The development
principle now reads "speed first, verification simplified, disk and memory are budgets".

### What changed

- **The backlog moved to `project/BACKLOG.md`** (tool-owned, one short row per live feature). Run
  `python tools/archive-features.py split-backlog --apply` once in an existing project.
- **Finished features are archived automatically** (keep the newest 30; 20 per round, when the loop is idle). Their
  devlog lines and shipped release rows move to `archive/` with them. Turn off with `"archive": {"auto": false}`.
- **Evidence has a size budget** (`config.evidence`): reports, contracts and DESIGN are checked; screenshots belong
  under `.pipeline/evidence/` (not committed) unless a manual-QA criterion needs them. It **warns** by default;
  `"evidence": {"mode": "enforce"}` makes it block.
- **State history notes are capped** (protocol tags kept), and `python tools/clean-workspace.py` lists `.pipeline/`
  folders that can go (`--apply` removes them).

## 2026-12-04 — Verification cost round 3: the verify can no longer outgrow the implementation

Measured on EGtoR over a month: implementation took a median 10.5 minutes, yet 83 verifies took 1–8 hours (234 hours —
as much as all implementation), every verify rebuilt all three stacks (~9 min), and 62 test runs happened outside the
verify. The owner's rule: a 10-minute implementation must not be followed by a 2-hour verification.

### What changed

- **An enforced verify budget** (`config.verify.budget`, default 15 min / 2× the implementation step). The pipeline
  keeps a per-test timing history (including how parallel each suite really runs) and predicts each verify. Over
  the budget it first runs only the **core** tests (slow tests are "extended" unless tagged Core), then moves the
  costliest suites to the snapshot regression. Nothing over the budget runs inside the loop. A suite with no
  measurement yet is never cut.
- **Builds follow the change** (polyglot): a project no changed file belongs to is not rebuilt.
- **Role test runs go through `tools/focused-test.ps1`**: the change's tests by default, a time cap, every run
  logged; the reviewer audits it, and a run outside it is sent back.
- **Test diet**: `tools/test-inventory.py --write` lists slow tests, slow tests that never failed (deletion
  candidates) and stale ones in `TEST-INVENTORY.md`. Deleting a test still needs the owner's approval
  (`/decisions <id> approve <glob> --trigger T2`).

### How to use

```jsonc
"runners": { "integration": { "select_cmd": "...", "core": { "filter": "Category!=Extended", "join": "&" } } },
"verify": { "budget": { "minutes": 15, "implement_factor": 2 }, "focused_cap_minutes": 15 }
```

Turn the budget on after one full regression has recorded the history (`python tools/test-history.py show`); check a
few features with `python tools/select-tests.py <id>` first. Remove `budget` to go back.

## 2026-12-04 — Verification cost round 2: test only what the change touches; regress off the loop

Round 1 stopped whole reruns; round 2 removes the long run from the loop itself.

### What changed

- **Change-scoped test selection** (`config.verify.selection`). A verify runs the tests the feature's change can
  break: paths map to test filters through `scopes`; a path no scope maps runs its owning project's suite; a
  `strict_paths` path runs its owning project's suite (or, with `strict: "scopes"`, is narrowed like any path);
  documentation changes select nothing. Suites with nothing selected are left out of the verify — recorded as not
  run, never as passed — and the feature's full regression is still owed to the batch gate.
- **The full regression leaves the loop** (`config.verify.full_regression: "snapshot"`). The batch gate runs on a
  separate worktree of the committed code (`.pipeline/regression/worktree`) without the tree lock, so features keep
  implementing and verifying while it runs; only writing its result takes the lock for a moment. `"off"` never runs
  it automatically (`/gate-batch` does); `"inline"` is the old behaviour and the default.
- **Strict features** no longer run the periodic in-loop full set when the regression is out of the loop.
- **Budget and fail-fast:** `time_budget_minutes` reports the last measured test time against a budget;
  polyglot's `fail_fast` stops after the first project with a failure.

### How to use

```jsonc
"runners": { "integration": { "cmd": "...", "select_cmd": "dotnet test ... --filter \"{filter}\" ..." } },
"verify": {
  "full_regression": "snapshot",
  "selection": { "enabled": true, "strict": "project",
    "scopes": [ { "paths": ["backend/src/Quiz/**"], "suites": { "integration": "FullyQualifiedName~Quiz" } } ] }
}
```

`python tools/select-tests.py <feature_id>` shows what a feature's verify would run. Everything is off by default;
set `enabled: false` / `full_regression: "inline"` to go back.

### Watch out

With `strict: "project"` (the decided default) a feature touching a strict path still runs that project's whole
suite — in EGtoR that is the entire backend integration suite. Either split the suite into several `projects[]`
entries, or set `strict: "scopes"`.

## 2026-12-04 — Verification cost: a principle, test timing, and failed-only reruns

A full verification in EGtoR took about 3.5 hours (integration: 10,290 tests, 3 h 03 min), held the tree lock the
whole time, and a red run was simply run again — test time, not implementation, set the schedule, and fast mode
stopped mattering. Round 1 of the countermeasures is in force in the template and all four derivatives.

### What changed

- **The principle (binding):** "test time must never multiply development time" — every repo's
  `conventions.md` §10. Planner, architect and implementer keep tests at the cheapest level that proves the AC;
  reviewer check #9 (#8 on Unity) makes an unjustified slow or over-leveled new test a REWORK.
- **Timing beside the verdict:** `ai_loop_summary.json` now has `timing` — seconds per suite, the 20 slowest
  tests, and how many exceed `config.verify.slow_test_seconds` (default 30). It never changes `overall_pass`.
- **A red run reruns only its failing tests:** `tools/run-tests.ps1 -Suite <suite> -Rerun` runs
  `config.runners.<suite>.rerun_cmd` with the failing tests as `{filter}`; a failure that passes there is
  listed as `flaky`, one that fails again (or is missing / skipped) stays red. The batch gate and the F5 (a)
  retry use it; without a `rerun_cmd` they retry the whole run as before.

### How to use

```jsonc
// pytest
"unit": { "cmd": "...", "results_xml": ".pipeline/logs/unit_results.xml",
          "rerun_cmd": "python -m pytest app/tests -q --junitxml={results} -k \"{filter}\"",
          "rerun_filter": { "item": "{name_base}", "join": " or " } }
// polyglot: the suite reruns per project; each project names its own filter (dotnet shown)
"integration": { "rerun_cmd": "pwsh -NoProfile -File tools/aggregate-tests.ps1 -Suite integration -Rerun -Out {results}" }
"projects[].integration": { "rerun_cmd": "dotnet test ... --filter \"{filter}\" ...",
                            "rerun_filter": { "item": "FullyQualifiedName~{classname}.{name_base}", "join": "|" } }
```

The derivatives ship these wired (python, nodejs, polyglot's api example). Remove `rerun_cmd` to go back.

### Not yet (round 2, decided)

Change-scoped test selection inside the loop, the full regression on a snapshot worktree outside the tree lock,
a verify time budget with fail-fast, and project-wide selection for strict features
(`auto-dev-template/docs/ai-dev/proposals/verification-cost.md`). The Unity runners have no failed-only rerun yet.

## 2026-11-04 — Resource work routed per kind (who generates what)

The `resource` stage always went to the external agent (Codex), so a DB migration (`dotnet ef migrations add`) was
generated by Codex even though Claude can do it, while the stage was meant for image / video work. The backend is
now chosen **per kind of resource**, from the `Kind` column of the feature's DESIGN Resource spec.

Commits: template `1f9534e`; vendored to `auto-python-dev` `8309917`, `auto-nodejs-dev` `d4c8b57`,
`auto-polyglot-dev` `ebbb27c`, `auto-unity-dev` `f7eb5ea`.

### Added

- **`config.resource.executors`** (optional, `{kind: executor}`; `*` = every unlisted kind; absent = `impl-agent`,
  i.e. the old behaviour). Executors: `impl-agent` (the external agent), `claude` (the `implementer` subagent
  writes and runs the generator, never the external agent), `implement` (the implement task's generator).
- **`check-scope` T4** accepts a path declared for an `implement`-routed kind in an implement checkpoint when a
  generator is in the same change set; any other generated path in an implement checkpoint is still a candidate hit.

### What it means for an owner

- The four derivatives ship `{"*": "claude", "media": "impl-agent", "image": "impl-agent", "video": "impl-agent",
  "audio": "impl-agent"}`: migrations, codegen and fixtures are Claude's, media is Codex's. Use the same kind names
  in DESIGN (the architect writes them). Unity also pins `scene`, `prefab`, `so`, `asset` to Codex.
- To undo: delete the `resource` block from `config/pipeline.config.json`.
- Adopters pick this up at their next sync and add the block themselves.

## 2026-11-03 — Fewer repeated verification runs

The review / verify / test steps reran the same suites every time, including tests that had already passed,
and that ate development time. This release removes the duplicate runs. **The verdict basis is unchanged:**
`overall_pass` from regenerated artifacts, an independent reviewer, the `security.md` policy checks and the
Task Contract's acceptance criteria.

Commits: template `cd43514`; vendored to `auto-python-dev` `c292cf3`, `auto-nodejs-dev` `0ea14e5`,
`auto-unity-dev` `b6c9777`, `auto-polyglot-dev` `6393a68`.

### Added

- **`verify.strict_task_quick`** (config, default `false`; knob `strict-task-quick=true|false`). When on, a
  strict or escalated feature runs the quick gate (`config.verify.task_require`) on a non-last task and the
  full `config.require` at its last task (the DoD) and on every `batch_size`-th task (a periodic full
  regression; `batch_size` 0 = the DoD only). It has no effect when the quick gate equals the full gate.
  `check-gate` reports it as `verify_plan.strict_task_quick`.
- **Summary reuse on an unchanged source.** A green verify summary older than the feature's last state change
  still counts as fresh when its verification context binds it to the same feature and the unchanged
  Git-visible source (for example a resume after a pause, a decision recorded, or a re-dispatched reviewer).
  At the verify stage `check-gate` reports `verify_plan.reusable_summary`; when it is `true` the conductor
  skips clean / runners / summarize. The tamper gate still runs, and a red summary is never reused.
- **`verify.tree_restored`** (a `check-gate verify` check). Every path in the task's `_impl.md` `changed` list
  and the review's new `probes` front-matter list must match HEAD. A failure pauses the feature for the owner
  (`review` ledger entry, no iteration spent); nothing is restored automatically.
- **`tools/run-selftests.py`** (new, copy-verbatim, with `tools/test-run-selftests.py`). It runs preflight's
  tool self-tests in parallel (`test-mcp-impl-driver.py` alone, afterwards) and reuses a recorded pass while
  every path they read (`tools/`, the local schemas and scaffolds, `config/`, the role files) is clean against
  HEAD with the same tree ids and the same Python. Failures are never cached. The cache lives at
  `<logs_dir>/preflight_selftests.json`; it is gitignored and `clean-logs` leaves it alone.
- **`tools/preflight.ps1 -NoCache`**: reruns every tool self-test. The conductor passes it at a feature's DoD,
  and `tools/batch-gate.py` always does, so every final verdict follows a full tamper gate.

### Changed

- **One full run per verify.** The conductor runs the verify sequence (tamper gate → clean → runners →
  summarize) once per verify step, and no other role reruns it (`process.md` "One full run per verify").
- **Implementers run focused checks only**, on every backend: the tests of the scope they changed (a test
  file, class or filter) plus lint / typecheck on the changed files, never `run-validation` / `run-tests` /
  `summarize-loop`. This covers `.claude/agents/implementer.md`, `.codex/agents/implementer.toml`, the
  external agent's `prompts/impl_agent_task.md` and `.agents/skills/impl-task/SKILL.md`, and `AGENTS.md`.
  Unity uses the Editor's test filter (`prompts/codex_implementer_prompt.md`,
  `.agents/skills/codex-unity-task-implementer/SKILL.md`). The resource stage's validation run stays, because
  it is a gate input.
- **The reviewer reuses the conductor's summary** and regenerates it only when it is missing or stale. Mutation
  probes are a sample (at most 5, riskiest logic first) with targeted reruns; each probed file is restored to
  its checkpoint blob and listed in the review's `probes`. This covers `.claude/agents/reviewer.md`,
  `.codex/agents/reviewer.toml` and `.agents/agents/reviewer/agent.md`. The quick-set reuse rule (F4) now
  applies to every verify, not only `fast` features.
- **`preset strict`** now also sets `strict-task-quick=false`.
- **`pipeline-settings` warnings**: "batch has no effect under mode strict" is shown only while
  `strict_task_quick` is off. With it on, a warning flags `batch 0` (no periodic full regression) and a quick
  gate equal to the full gate (no effect).
- **Docs:** `process.md` (tamper gate, one full run per verify, the reuse rule, the Batch gate opt-in),
  `.claude/commands/auto-dev.md` and `.agents/skills/auto-dev/SKILL.md` (verify step, the probe-residue
  ledger row), and `pipeline-config.schema.json` (`verify.strict_task_quick`). `structure.manifest.json` and
  `structure.md` register the new tool.

### Measured

| | before | after |
|---|---|---|
| `preflight.ps1` per verify (`auto-python-dev`) | 108 s | 54 s full (`-NoCache`), 5 s reused |
| suites rerun by the implementer / reviewer per task | full runs | focused / none (reviewer: only on missing evidence) |

Drift-check: `OK=96 FAIL=0` (python, nodejs, polyglot) and `OK=69 FAIL=0 EXC=16 WARN=11` (Unity). Preflight
READY in all four derivatives (and with `-ImplBackendOverride agy-native`). Full gates `overall_pass=true` in
python / nodejs / polyglot. The Unity engine run was not exercised on this machine (`UNITY_PATH` is unset).

### How to use

```powershell
python tools/pipeline-settings.py set strict-task-quick=true    # opt in (strict features: quick gate per task)
python tools/pipeline-settings.py set strict-task-quick=false   # back to the full gate every time
.\tools\preflight.ps1 -NoCache                                  # force a full tamper gate
```

The tool refuses `set` while the pipeline runs. The preflight cache needs no setup; it starts reusing passes
once the covered files are committed.

### Not done (follow-ups)

- A `focus_tests` field in the Task Contract, so implementer and reviewer use the same targets (needs a
  contract schema change).
- Running polyglot projects' suites in parallel (`aggregate-tests.ps1`), pending a memory measurement.
- Guidance on stack build caches (for example Gradle `org.gradle.caching`) in `ADOPTION.md`.
- Rejected because they would change the verdict basis: mechanical review for strict non-last tasks, and
  test-impact selection for the verdict.
