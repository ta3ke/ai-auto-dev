# HISTORY — workspace engineering log

What was decided, why, and in which commit, oldest first. **This file is history, not current truth**: the current
state is `CLAUDE.md` (workspace) and each repo's `CLAUDE.md` / `docs/ai-dev/*`.

Entries are summaries: 1–3 lines each, newest last. On 2026-12-28 the owner had the detailed narratives (measurements, test counts,
rejected variants) condensed; their full text is `git show 2f2cf63:HISTORY.md`. Commit hashes refer to `auto-dev-template`
unless another repo is named; "×4" = vendored to the four derivatives.

## 2026-06 / 07 — freeze and first hardening

- **06-17 / 18 — structure freeze.** Python and polyglot derivatives fully green, Unity green modulo five permanent exception
  categories. Declined for good: one runner file for all engines, one `summarize-loop.py` CLI, config-driven schema slots. The
  combined summary is written only by the full `summarize-loop.py` call, so `clean-logs` must run first.
- **06-18 — conductor audit.** A multi-task `doc_type` feature could not reach `done`, invisibly, because `auto-dev.md` is
  check-only. Answer: a behavioural guard (verdict self-test + conductor conformance trace), not reclassification.
- **06-29 — impl-agent moved from the CLI to MCP**; Unity took the generic driver.
- **07-02 — tamper gate.** `verify` runs `preflight.ps1` before any verdict is read; `parse_validation` became shape-strict (a string
  `"false"` had read as a pass). ADOPTION.md written.
- **07-07 — Unity test results come only from the `TestResultsSaver` hook.** A JSON-capture fallback from an adopter was taken and
  removed the same day (owner: hook-only); restorable from `5afe62a` / unity `d1371a9` if a real Editor run disproves the hook.
- **07-08 — review.** Polyglot's composite runners named as verdict producers and pinned by a merger test; Unity's in-Editor
  writers anchored to the project root. `auto-nodejs-dev` added.

## 2026-10-15 / 16 — mechanized stages, three hosts

- **Explicit-path checkpoints** replaced the bulk add (owner), so a person's own changes never ride along.
- **Permission rules** migrated to `Read` / `Edit` / `PowerShell(...)`; `Write` / `Glob` path rules were never consulted.
- **Feature archive** (`/archive-features`): finished features were noise (EGtoR: 207 features, 105 MB).
- **Codex host realigned** after its first adopter had to fork it: one canonical routing on every host, variation only in
  `config.codex`; roles are spawned with `agent_type` + `fork_turns="none"`, otherwise the role is not applied.
- **Stage tools** `check-gate` / `check-scope` / `state-step` and `config.gate_tokens` (`201251d`, `f4d6bd9`, `fb88d00`,
  `ccbb6ac`): the conductor had been executing its own tables as prose. Corrected on EGtoR's real data (`487a4d5`, `786b2c6`) and for
  Korean paths and LF output (`0a25cba`, from MyLifeDigitalTwin).
- **First live runs** on the Claude host (`window_counter_bounds_001`) and the Codex host (`window_counter_rate_001`). A template edit during
  a live loop paused it at the tamper gate — hence the rule against it. Codex needs `danger-full-access` for its commits.
- **Antigravity host** (`c26dc11`, `95935ea`): static role definitions first; a misspelled tool name hangs a subagent.
- **Parallel portfolio** proposed after a feasibility run on three hosts. Owner: `tree-lock` is the mode, `worktree` lanes deferred
  (disk). Phase 1 in `5f977f8` + `1e2bf6f`; the lane design's full text is at `1e2bf6f`.
- **`ai-dev-methodology.md`** reconciled with the template and given a parity anchor.

## 2026-10-17 — transport, role records, fast mode

- **Portfolio E2E on three hosts** (python tag `e2e/portfolio-phase1`); follow-ups `f0fb8cc`.
- **The driver speaks `codex app-server`** (`324cae4`): codex-cli 0.162 dropped `mcp-server`. Pipeline reference: `e2e/impl-codex`.
- **Host refresh** (`fe7f750`): command arguments are 0-based in Claude Code; `bypassPermissions` works only as a flag since 2.1.257.
- **Role dispatch record** (`3511a0f`, `7c8df14`): EGtoR's "conductor does not wait" was not reproduced in its logs, but was possible on every host.
- **Fast mode**, from measuring EGtoR: roles' own work was 9 % of lead time, the rest waiting. Phase 0, the loop never asks (`4896645`,
  `d5caa79`, `a5b02ab`); Phase 1, the `fast` profile (`057464a`, `315c0c6`, `faba067`, `fba670e`); Phase 2, batch gate and
  `/pipeline-settings` (`a5507ef`, `7bb67ab`); Tier 2, compressed docs and risk-based review (`bb9d543`). One E2E branch each.
  Phase 3 (measuring at EGtoR) only if the owner asks. Lesson: a self-test never reads a live project file.
- **SaltParty discontinued** (owner).
- **Settings knobs** for backend, agent and Unity (`844c7cb`, `793d4d6`).

## 2026-10-18 / 19 — models, EGtoR's requests, starters

- **Model and effort settings** per host and role (`ac23147`, `8575bba`, `47bb1ef`, `f456f90`), kept in `config.models` because agy
  merges per key over codex.
- **EGtoR's requests ⑨–㉞ answered.** ⑱–㉘ (`92b41d9`, `63653f1`, `71457d5`): owner close, translated scaffolds. ㉙–㉛ (`f2500a4`): the
  approval section's own body decides. ㉝ a convention, not a heuristic (`317d845`, `ffc4bbd`), since each new document-reading rule had
  caused the next regression; ㉜ result lists through a file (polyglot `6167625`, `2f6eff6`). ⑮ a gate reads only its own step's summary
  (`ea9964f`). ⑨ ⑩ ⑯ reconcile never rewinds twice to one stage (`e2711ff`). ⑫ owner reopen (`66cabdd`). ⑭ ⑰ ㉕ owner approvals
  and `known_env_failures`, the verdict's one owner exception (`11fa348`). ㉞ (`f79bb8f`): test a reader rule on a translated scaffold too.
- **Verdict hardening** (`e383d76`, `361148c`, `0a31b54`): verification bound to run, feature and source.
- **Starters added:** `auto-python-starter` (`5b11c66`) and `auto-polyglot-starter` (`b75bc67`), whose first run exposed that the
  JUnit merger dropped Node's direct test cases (polyglot `b89d1f9`).

## 2026-11 — less repeated verification

- **11-03** (`cd43514`): one full run per verify, green summaries reused on an unchanged source, self-tests parallel and cached
  (108 s → 54 s, 5 s reused), `strict_task_quick`. Rejected: mechanical review for strict tasks.
- **11-04** (`1f9534e`): resource work routed per kind; the owner wanted media on Codex and migrations on Claude.

## 2026-12-04 — verification cost, history hygiene, flow

- **Verification cost** (owner D1–D8; EGtoR's full verify took 3.5 hours, 83 verifies 1–8 hours): timing and failed-only reruns
  (`dc1a10a`); change-scoped selection and snapshot regression (`ec8dd41`); verify budget, `focused-test.ps1`, test inventory (`583360e`). A
  suite never measured is never narrowed, since summed test seconds overstate a parallel suite about six times.
- **History hygiene** (H1–H6, `c00d335`): tool-owned backlog, automatic archive, evidence budget (`warn`, as EGtoR's medians exceed it).
- **Flow efficiency** (F1–F5, `bc2dd0c`): split instructions, `GATE: soft` decisions answered automatically only when the role marked
  them, host capabilities, rework trace, QA page. E2E `e2e/flow-efficiency`; follow-up `abc1ad7`.
- **Integration belongs in `require` when a project has it** (documentation only; EGtoR's regressions had been masked).
- **One sync rulebook:** the rules live in ADOPTION.md, the owner's short prompt starts them; donor meta is never copied.
- **Push on the owner's request** is an ask rule (`e3de420`); the instruction budget became a loose 80 KB ceiling, never a reason to drop a rule.

## 2026-12-07 … 12 — adopters' measured sessions

- **Fast-mode friction** from lottery (`a1eb93a`, `420227b`, `757ebc9`): gate ACs, `review_paths`, quick set = `validation` when a batch gate
  runs the rest, generators proven by re-running them (the implementer's report is not evidence).
- **Core tier measured from tags; document drift check** (`d131c47`). Lottery registered as an adopter.
- **Driver orphan race** (`f62a314`), then EGtoR's fail-closed driver merged with ours (`62e64fc`, `cf0da3b`; owner: "통합" means
  merging both strengths). AC ownership ⑯a (`8c0b489`), narrowed to adjacency (`1053eac`). ㉟ ㊲ (`e78e19a`). ㊱ held by the owner.

## 2026-12-25 … 28 — release cadence, reviews, hosts

- **12-25 — release cadence** (`edb741c`; owner: tests only when needed). 330 of EGtoR's 916 role runs repeated a passed filter.
  Recommended, never switched on silently.
- **12-26** — lottery's engine findings, extended (`ba7003a`); default backend `auto`, from EGtoR (`aea0dec`); `focused-test.ps1`
  quoting and a full starter re-sync (`41f72a4`).
- **12-26 / 27 — three reviews of the week** (`32bccc1`, `009f020`, `67800a2`): failures that could read as passes closed (Node
  process-level failures, narrowed runs credited, overlapping runs). Several second- and third-round findings were holes of the previous
  round's fixes. Open: 19 minor findings never listed; the driver self-test can fail with `Permission denied` beside other preflights and passes alone.
- **12-28 — hosts** (`a6b8512`, polyglot `b111fb6`). Conductor and implementer became separate settings and the host is chosen when a
  feature starts. *Withdrawn the same day, never adopted:* the `impl_auto` backend picker (`c15d045`, `9e1b277`, `fdb4823`), which pinned at
  registration and could give a Claude Code session a feature it could not run; and its status-line usage recorder, since
  `claude -p "/usage"` answers without a model call. `impl_backend` stays the stored form: about 540 adopter `state.json` hold it.
- **12-28 — parallel baseline** 2 / 2 / 1 in the shipped configs, not in the tools' defaults (a sync would have enabled Antigravity).
- **12-28 — models per subagent** (`afb31c6`)**:** first with the implementer on the conductor's model, then (owner, same day) with its own, so
  that writer and reviewer differ on every host; the planner follows the conductor. Antigravity takes model names for subagents since
  1.6.2; "tiers only" was a 1.4.0 fact — recheck version-bound facts on the installed CLI. One subagent ran on a model name.
- **12-28 — live run on three hosts** (python tag `e2e/models-hosts`). One feature each on Claude (chosen by the dispatcher),
  Codex and Antigravity: all `done`, batch gate PASS, unit 34/34, 23 minutes; every role ran on its configured model. Found: the
  architect tags key tests `core`, but the Python derivative registers no such pytest marker, so each run warned; registered in it and both starters (`4e9fac7`).
- **12-28 — python branch `feasibility-parallel` deleted** (owner; local only, tip `3df8b9b`): the first three-host run (2026-10-16),
  covered by `e2e/portfolio-phase1`. The other eight each show something no other does and stay,
  as pushed `e2e/*` tags instead of local branches (a finished run never changes).
- **12-28 — history condensed** (owner): this file, `CHANGELOG.md`, the devlogs, and the dated runs in `CLAUDE.md`.
