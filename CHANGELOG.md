# Changelog

Changes to the shared auto-dev pipeline that its owner notices, newest first: what changed and how to use or undo it. The rules are in
each repo's `docs/ai-dev/process.md`, the reasons in [`HISTORY.md`](HISTORY.md). Entries were shortened on 2026-12-28; the
long versions are in `git show 2f2cf63:CHANGELOG.md`. Every setting below is changed with `/pipeline-settings <name>=<value>`
unless a `config` key is named. An adopter gets a change at its next sync.

## 2026-12-28

- **Models and efforts per subagent.** The shipped settings name them (table: `process.md` "Reviewer independence"); planner and
  implementer follow the conductor. With Claude conducting on `opus`, one model writes and reviews.
  Change: `model.<role>`, `effort.<role>`, `conductor.<host>.model`, `role.codex.<role>.model`,
  `"role.agy.<role>.model=Gemini Carbon (High)"` (Antigravity 1.6.2+). `default` removes a setting (Claude roles: `inherit`).
- **Who conducts and who implements are separate.** `host=auto|claude|codex|agy`, `implementer=self|external` (external = Codex writes,
  only where Claude conducts). The AI is chosen when a feature starts: a session you open runs it itself, the dispatcher picks by
  readiness, usage left (`host-min-left`, 10 %), free seats and `host-order`. One feature: `/new-feature <id> "<goal>" --host claude`. Off:
  `host-order=none`. See what each AI answers: `python tools/pick-host.py`. `--backend` and `impl=` still work.
- **Five features at once** as the shipped baseline: `parallel=5 host.claude.parallel=2 host.codex.parallel=2 host.agy.parallel=1`
  (plus `host.<h>.enabled=true`; apply a preset first). Only documents are written side by side. Antigravity runs with
  `--dangerously-skip-permissions`; enabling it is your consent. Back: `parallel=1` or `off`.

## 2026-12-26 / 27

- **Failures that could read as passes are closed** (three reviews). `/gate-batch run` before a deploy needs committed source (unless
  `full_regression` is `snapshot`). A focused run that proved nothing exits 6 and stays on the reviewer's list. After
  rebuilding something Git ignores, rerun focused tests with `-Again`.
  Your own projects: Node — copy `junit-reporter.mjs` from `auto-nodejs-dev/app/tools/` and name it in the unit commands; Gradle — put
  `--rerun` after the test task in `select_cmd`.
- **`impl=auto` is the default:** the host you run uses its own backend, so any host can continue a feature, one at a time
  (`host-busy`). In Claude Code, Claude now writes the code; `impl=codex` restores the external agent.
- **Polyglot role runs are counted per project**, and the mechanical review names the suites still owed.
- **Test filters with spaces, quotes or `|`** reach the test command whole.

## 2026-12-25

- **Release cadence (recommended):** `test-cadence=release` runs the full test set once, when you call `/gate-batch` before a deploy;
  tasks verify on the quick set and passed filters are not repeated. **Do not deploy a `gate-pending` feature.** Undo:
  `test-cadence=task`. A sensitive feature its paths do not show needs `- Profile: strict` in PLAN.md. Unity needs `config.verify.full_sequence`.

## 2026-12-07 … 11

- **External agent (Windows):** a timed-out turn no longer leaves the agent running, and the driver stops rather than run it unowned.
- **Another feature's AC id** in DESIGN / TASKS no longer covers this feature's AC.
- **Core tag:** `config.runners.<suite>.core.tag` names the category of slow tests (default `Extended`). Before turning on
  `config.verify.budget`, make the JUnit results carry categories and tag the slow tests; an untagged suite is deferred whole.
- **Stale setting values in documents** are flagged: `python tools/pipeline-settings.py doc-drift`.
- **Fast mode loses less time:** with a batch gate an unset quick set means `validation` alone (keep unit per task:
  `task-gate=validation,unit`); `review-paths=<glob,...>` always gets a reviewer; `config.resource.regenerate` proves a
  regenerated file by re-running its command; bug features for pre-existing defects skip the separate document runs.

## 2026-12-04

- **Tests follow the change.** `config.verify.selection` runs the tests a change can break; `full_regression: "snapshot"` runs the
  full set outside the loop; `config.verify.budget` caps a verify at max(15 min, 2 × implementation). All off by default. Preview:
  `python tools/select-tests.py <id>`. With `strict: "project"` a strict path still runs its whole project; use `"scopes"` to narrow it.
- **A red run reruns only its failing tests** where `runners.<suite>.rerun_cmd` is set; the summary shows the slowest tests. Unity has none yet.
- **Test diet:** `python tools/test-inventory.py --write` lists slow and stale tests; deleting one needs your approval.
- **History stays bounded:** backlog in `project/BACKLOG.md` (existing project: `python tools/archive-features.py split-backlog --apply`
  once), finished features archived automatically (`config.archive.auto`), evidence size checked (`config.evidence.mode`, warns), waste listed by
  `python tools/clean-workspace.py`.
- **Fewer stops:** decisions a role marks soft are taken and can be rejected later (`/decisions <id> reject A-n`; off:
  `config.decisions.auto: false`). A machine without a project's `requires` skips it. `/qa-batch page` gives one manual-QA checklist.
- **An integration suite you have belongs in `config.require`**, or write why not in its `_note`.
- **One sync rulebook:** ADOPTION.md; the owner's short prompt starts it.

## 2026-11

- **Resource work per kind** (`config.resource.executors`): migrations and codegen are Claude's, media Codex's. Undo: delete the block.
- **Fewer repeated runs:** one full run per verify, green results reused on an unchanged source; `strict-task-quick=true` lets strict
  features use the quick set between tasks. Force a full tamper gate: `.\tools\preflight.ps1 -NoCache`.
