# Changelog

User-facing changes to the shared auto-dev pipeline (`auto-dev-template` and its vendored derivatives), newest
first. Each entry says what changed, what it means for a pipeline owner, and how to use or undo it. The
engineering narrative behind an entry is in [`HISTORY.md`](HISTORY.md); the current rules are in each repo's
`docs/ai-dev/process.md`.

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
