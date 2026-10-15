# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

`C:\bck\AI\DEV` is a **thin workspace-root git repository** (branch `main`, no remote) — it tracks
only the shared workspace docs (`CLAUDE.md`, `README.md`, `ai-dev-methodology.md`, plus `.gitignore`
and `.vscode/settings.json`) and holds **five independent, sibling git repos** as nested
repositories, plus an empty `shrimp_data/` (shrimp-task-manager MCP scratch) and a root `.claude/`
(local permission settings only). Almost all real work happens *inside* one of the five repos, not at
this level.

- **`auto-dev-template/`** — **the canonical template source** (the superset / *mold*). The
  stack-agnostic skeleton of the shared pipeline (5-phase / 6-stage state machine, 4 subagents,
  `overall_pass` verdict). It is **not run directly**; the other four repos **derive** from it by
  *vendoring* its frozen set. It also owns the freeze contract:
  `docs/ai-dev/structure.md` + `docs/ai-dev/structure.manifest.json` +
  `tools/sync-from-template.ps1` + `tools/check-structure.ps1`.
- **`auto-python-dev/`** — a **worked-example derivative**: Python 3 + pytest. A real app under
  `app/` (`window_counter`), with `config/pipeline.config.json` wiring `validate=python
  app/tools/validate.py` and `unit=pytest`. It is the template's **end-to-end acceptance test** — its
  pipeline runs green and its drift-check against the template is fully green.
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

> **Template / derivative designation (owner's intent, 2026-06-16):** `auto-dev-template` is the
> source of truth for the shared pipeline; `auto-python-dev`, `auto-nodejs-dev`, `auto-unity-dev`,
> and `auto-polyglot-dev` are derivatives.
> Changes to the *shared skeleton* originate in the template and propagate outward by **vendoring**
> (`sync-from-template.ps1`), guarded by the **drift-check** (`check-structure.ps1`). (History: the
> template was minted from `auto-python-dev` (then named `auto-generic-dev`), which had itself been abstracted from the Unity
> boilerplate — that is the origin, not the current designation.)

## The structure freeze (the *mold*)

The template declares a **tiered manifest** (`auto-dev-template/docs/ai-dev/structure.manifest.json`)
classifying every shared path by **sync policy**:

- **copy-verbatim** — byte-identical in every derivative (schemas, `_TEMPLATE/*` scaffolds,
  `tasks/template.yaml`, config-driven generic runners). Overwritten on sync; any diff = drift FAIL.
- **check-only** — prose/code that varies at declared slots; never auto-copied, structure-compared.
- **seed-only** — copied once, then derivative-owned (`PROJECT.md`, config, `.gitignore`).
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

**Freeze status (2026-06-18):** `auto-python-dev` = **fully green** (copy-verbatim identical).
`auto-nodejs-dev` = **fully green** (copy-verbatim identical; Node.js 24+ canary with `node:test`
JUnit output; added 2026-07-08).
`auto-unity-dev` = **green-modulo-exceptions** (drift-check FAIL=0; EXC=16 — 5 permanent
exception categories spanning 16 paths: F9, SCHEMA-SLOTS, ENGINE-SERIALIZATION,
TEMPLATE-SCAFFOLD-ENGINE, F10; irreducible floor = 9. **2026-06-29 — S2 unified onto MCP:** Unity
retired `tools/run-codex.ps1` and adopted the generic `tools/run-impl-agent.ps1` + `mcp_impl_driver.py`
+ `test-mcp-impl-driver.py` copy-verbatim (Codex driven via `codex mcp-server`), so `run-impl-agent.ps1`
left F9 — EXC 17→16, the impl-agent CLI→MCP migration's final phase).
`auto-polyglot-dev` = **fully green** (drift-check OK=47/FAIL=0; Pattern 2 keeps the engine
byte-identical — variation is config + additive derivative-owned `tools/aggregate-*.ps1` + `merge-junit.py`).
(`OK=48` reflects additions since 2026-06-18 — the W3-policy-B verdict self-test
`tools/test-summarize-loop.py`, the encoding guard `tools/check-ps1-encoding.ps1`, the MCP driver
`tools/mcp_impl_driver.py`/`test-mcp-impl-driver.py` (each run or checked by every `preflight.ps1`),
and the check-only adoption guide `docs/ai-dev/ADOPTION.md` (2026-07-02).)
**2026-06-18 — workflow-logic audit + W3 behavioral guard.** A first audit
of the *workflow orchestration logic* (the surface the freeze-contract audits explicitly excluded) found &
fixed two latent `/auto-dev` conductor state-machine bugs: **W1** — a multi-task `doc_type` feature
mis-routed at the verify Pass/Fail blocks back to `implement` (couldn't reach `done`); the template was
*less* correct than the Unity derivative, **invisibly**, because `auto-dev.md` is `check-only`. **W2** — the
checkpoint commit's `git add -A` vs. "never stage a policy-violation diff" contradiction (now an explicit
`git reset -q` unstage). The **W3** residual (check-only core logic diverges invisibly) was re-reviewed and
resolved with a **behavioral** guard instead of reclassification — **B** (`tools/test-summarize-loop.py`
verdict self-test, above) + **D** (conductor conformance-trace process, `structure.md §4`) — on the spine
that *structural freezing assumes the template is correct and cannot catch a defect in the source*. **No
open owner-decision items remain.**
**2026-07-02 — full-boilerplate audit + verify tamper gate / verdict-reader hardening.** A four-track
audit (methodology conformance · verdict-engine safety · derivative conformance · live execution) found
no FAIL-critical defect; every gap it did find was fixed template-first and vendored/mirrored same-day:
(1) the `verify` stage now runs `tools/preflight.ps1` as a **tamper gate** (verdict-engine truth-table +
MCP-driver self-tests + frozen-set drift-check + encoding guard) *before* any verdict is read — the
deterministic same-cycle complement to the reviewer's T2 diff check (previously, a tampered
runner/summarizer had no deterministic gate on the verify path). (2) `summarize-loop.py
parse_validation` is now **shape-strict**: a truthy-string `success` (`bool("false")` is True — a
verified false-PASS) or a non-object top level reads as `ran=false` "unreadable" (never a pass, never a
crash), and a non-boolean check `passed` counts as failed; pinned by 3 new `test-summarize-loop.py`
truth-table cases (10 cases + 3 guards, green on both the JUnit and NUnit engines). (3) reviewer #6 /
security T2 now also name the **upstream verdict producers** (the stack validate script,
`config`'s runner/`require` wiring); reviewer #7 / T5 drop the dead "appears in the diff" tell (logs
dirs are gitignored, so forgeries never diff — regeneration is the actual defense). (4) template
`process.md` gained the missing **Commit policy** section (closing the methodology-§3.5 sync gap);
`ai-dev-methodology.md` §3 reframed as KO-summary ↔ EN-full-spec (**rule-level** parity), upstream
chain fixed to PLAN→SPEC→DESIGN→TASKS, policy-violation list aligned to the 8 §3 triggers. (5) unity's
check-only `auto-dev.md` received the template's resource **clean-skip** branch and the **Blocked
encoding** rule — the two W3-class invisible deltas the audit found. (6) Housekeeping:
`.claude/settings.local.json` repo-level gitignored in template/python/polyglot (was user-global-only —
a `git add -A` portability hazard), unity's stale pre-F9 root `Logs/ai_loop_summary.json` deleted,
template README bootstrap now says to delete the 4 template-only governance files, and
`impl_agent_resource.md`'s stale `SPEC.md` pointer → `DESIGN.md`. Re-verified after: drift
python/polyglot **OK=47/FAIL=0**, unity **FAIL=0/EXC=16/WARN=11** (all unchanged); python + polyglot
pipelines **`overall_pass=true`**; unity preflight READY(mcp). Accepted residuals (unchanged,
documented): out-of-band stale-pass rests on the clean-first convention; `Invoke-Expression` on
CC-owned config cmds; the `git -C` push-deny prefix bypass (moot — no remotes); no hooks/WebFetch deny
under `bypassPermissions`.
**2026-07-02 — ADOPTION guide + canonical enrich-sync prompt (v2.1).** Real-project adoption now has
an owned procedure: `docs/ai-dev/ADOPTION.md` in all four repos (manifest `check-only`; headers kept
identical across repos, bodies fill the stack slots — drift counts OK 47→48, unity OK 20→21) — Part A
(new project), Part B (existing-repo graft: inventory → prompt-driven plan/approve → runner adapters →
baseline-green decision tree → control-surface merge), Part C (re-sync), and the **canonical
enrich-sync prompt v2.1** as the appendix. v2.1 formalizes the field-tested 7-rule enrich prompt that
maintains the live downstream adopters and upgrades it: pinned source anchor (TOCTOU), ledger-driven
incremental scan, **3-way merge semantics** (base=last-synced anchor — upstream-fix vs
local-adaptation mechanically distinguishable; source-side deletions handled), path map,
rewrite-file semantic transplant, explicit transplant exclusions (source's real content, example
apps, `settings.local.json`, governance four), post-sync machine gate, and the adopter-side
`docs/ai-dev/UPSTREAM.md` ledger + `sync(<source>): … [anchor <hash>]` commit format. Doc boundaries:
template README owns derivative-creation, `structure.md` §4 owns the freeze-trio porting note,
ADOPTION.md owns adoption — cross-linked. Context: two live adopters exist outside this workspace
(`C:\bck\UnityWorks\SaltParty` ← auto-unity-dev; `C:\bck\works\EGtoR\sources` ← auto-polyglot-dev),
both maintained by this prompt; both last synced 2026-07-02 *before* the same-day hardening, so their
next re-sync must pick it up (a natural first run for v2.1).
**2026-07-07 — mcp-backend test-result JSON fallback (first reverse adoption: adopter → upstream).**
The `unity_backend=mcp` test path had an unrealized doctrine: MCP for Unity's `run_tests`/`get_test_job`
return results only in the tool response and write **no NUnit XML**, so `process.md`'s "results converge
to the artifact path" had no mechanism for the two test XMLs — the live adopter (SaltParty) hit it as
"mcp는 XML을 못 남긴다". Its field-proven fix was upstreamed into `auto-unity-dev`, hardened: the verify
stage transcribes each platform's **final** `get_test_job` response **verbatim** to
`unity/Logs/EditMode_mcp.json`/`PlayMode_mcp.json`; unity's `summarize-loop.py` resolves each platform by
**existence** — `*_results.xml` first (engine-written XML always wins), else the capture via shape-strict
`parse_mcp_json()` (nested `result.summary`/`data.result.summary` shapes; bool/string/contradictory
counts read as unreadable `ran=false` — never a pass, never a crash), both missing = `ran=false`.
Hardening the adopter lacks: `clean-unity-logs.ps1` deletes both captures (the adopter's documented
stale-green landmine) and `run-unity-tests.ps1` deletes its platform's capture (cross-backend stale
guard). The transcription is a **narrowly sanctioned exception** to verdict forging (`security.md` §4 /
reviewer #7: conductor/`reviewer` only, verbatim, XML precedence — an implementer-written or altered
capture is forging). Pinned by 6 new nunit-gated cases in the copy-verbatim `test-summarize-loop.py`
(template-first, vendored to all three; NUnit engine 10→16 cases, JUnit engines stay 10). Verified:
self-tests green ×4, unity drift FAIL=0/EXC=16/WARN=11 (unchanged), python/polyglot FAIL=0, unity
preflight READY(mcp), encoding guard OK. The mcp backend's live Editor round-trip remains **not
E2E-verified** (unchanged accepted gap) — the fallback *parsing* is deterministically pinned.
Same day, the **canonical route shipped on top** (owner: "정석이 제일 나은것 같네"):
`unity/Assets/Editor/AIValidation/TestResultsSaver.cs` — an `[InitializeOnLoad]` TestRunnerApi hook
(re-registered across domain reloads; platform derived from the finished result tree, not RunStarted
state) that serializes `RunFinished` → `ITestResultAdaptor.ToXml()` → `Logs/<Platform>_results.xml`
on every run, MCP-triggered included, and clears its platform's stale XML+capture at `RunStarted`;
`AIAutomation.Editor.asmdef` gains `UnityEngine.TestRunner`/`UnityEditor.TestRunner` refs +
`nunit.framework.dll` (overrideReferences). Under `mcp` the engine-written XML is thus the **primary**
artifact and the JSON capture the **backstop** (existence-based precedence needed no engine change),
restoring the documented trust ordering; reviewer #6 / security §4 now name `TestResultsSaver` among
the upstream verdict producers. The rejected variant is recorded for the record: injecting the same callback per-session via an MCP
`execute_code`-style tool was declined — no such tool in pinned MCP for Unity v9.6.6, dynamically
registered callbacks die on domain reload (PlayMode entry; post-implement recompiles), and an
unversioned XML producer would silently invert the XML>JSON trust premise.
**Same-day final form (owner decision): the JSON-capture fallback was REMOVED — hook-only.** With the
canonical saver in place the owner dropped the transcription path entirely: template `5afe62a`
reverted (self-test back to the 10-case table on both engines, re-vendored ×3), unity's
`summarize-loop.py`/`clean-unity-logs.ps1`/`run-unity-tests.ps1` restored to their pre-fallback blobs
(engine docstring now names the saver as the mcp XML source), and every doc/`security.md` §4
transcription carve-out deleted — the verdict-forging rule regains its no-exceptions shape ("written
only by the runners and the checked-in in-Editor producers; a results file authored by any agent is
forging"). **Accepted risk, explicit:** the hook ships code-reviewed but **unexercised** (no Editor
here), and it is now the ONLY mcp test-results route — until the first real mcp run confirms the XML
materializes (both platforms), an mcp verify cycle has no verified test path; a hook failure surfaces
honestly as `ran=false`, and the fallback can be restored from history (unity `d1371a9`, template
`5afe62a`) if that run disproves the hook. SaltParty keeps its local mcp-json variant — its next
enrich-sync should propose the hook as the upstream replacement (both-changed at the 3-way merge; the
owner decides there whether SaltParty follows hook-only or keeps its capture scheme locally).
**2026-07-08 — fresh full review + 3 hardening fixes (all gates re-verified green).** A from-scratch
review of the engine (freeze contract · verdict engine · runners · conductors · live gate runs) found
no FAIL-critical defect and re-confirmed every green claim by execution; the three gaps it found were
fixed same-day: (1) **polyglot's test-side upstream verdict producers named + deterministically
pinned** — the composite layer (`aggregate-validate.ps1`/`aggregate-tests.ps1`/`merge-junit.py` + the
`config.projects[]` runner scripts) sits in impl-agent-reachable `tools/**`, outside the frozen set,
and was named nowhere: polyglot's reviewer #6/#7 + security §3 T2 now name it (template T2 wording
generalized to "any verdict producer a `config.runners.<stage>.cmd` invokes", mirrored to python;
unity already named its in-Editor producers), and the new polyglot-owned `tools/test-merge-junit.py`
(6-case merge contract — failure survival, testsuites-hoisting, missing/malformed-input skip,
empty-merge = ran=true/total=0 honest FAIL — cross-checked against the local
`parse_junit`/`build_summary`) is wired into preflight via a guarded template-side hook (preflight
stays byte-identical template=python=polyglot; a repo without the file skips silently). (2) **polyglot
`Expand-Globs` now implements real `**`-recursion** — PowerShell `-Path` wildcards never cross a path
separator, so the (disabled) api/android `results_glob`s would have under-matched on SDK-activation
day and drawn a synthetic FAIL (loud, but wrong); globs are now translated to anchored regexes
recursing from the fixed prefix (9-case translation check + live pipeline green). (3) **unity's
in-Editor producers de-CWD-ed** — `TestResultsSaver.cs` + `ProjectValidator.cs` anchor their `Logs/`
writes and existence checks to the project root via `Application.dataPath` (batchmode inherits the
caller's CWD; the old failure mode was fail-safe `ran=false`, now it cannot occur); asset-database
calls stay project-relative by contract, and `mcp/README.md`'s load-bearing first-run note now names
the exact expected artifact path (`unity/Logs/<Platform>_results.xml`). Re-verified after: drift ×3
FAIL=0 (unity EXC=16/WARN=11 unchanged), python+polyglot pipelines `overall_pass=true`, polyglot
preflight READY incl. the new merger self-test, unity preflight READY(mcp), encoding guard OK.
Deferred as recommendations (not fixed, by scope): `.claude/loop.md`'s Korean body vs the
English-docs rule (mark the exception or split the language mandate out) and an explicit note that
`aggregate-validate.ps1`'s per-project checks intentionally trust leaf exit codes (build-type
validates have no artifact contract).
**2026-10-15 — checkpoint commits go explicit-path only (owner decision).** The `git add -A` + `git
reset -q` unstage procedure (the W2 fix above) is retired in all five repos: `/auto-dev` now
snapshots the pre-existing working-tree changes (path + `git hash-object`) before the step, builds an
explicit commit list (changed paths − snapshot, ∩ the stage's expected outputs — conductor-owned
feature/task/report files + the Task Contract's `allowed_files` at `resource`/`implement`(`unity`) —
never a `forbidden_files` path; gate-input exception for a human-approved `PLAN.md`), stages each path
with `git add -- <path>`, and commits with `git commit --only -- <paths>` so a human's pre-staged or
in-progress change never rides along. Out-of-scope / overlap leftovers stay unstaged and are noted in
`history` + `next_action` (scope-escape evidence for the `reviewer`). The `reviewer`'s "diff" is
now the task's `resource`/`implement` checkpoint commit(s) + those recorded leftovers — never the raw
working tree, so a human's unrelated dirty file can't be misread as an impl-agent scope escape (a
non-retryable `BLOCKED`). Unity keeps its `.meta` carve-out (`X.meta` rides along when `X` is listed
or folder `X/` contains a listed path — folder metas included). The general-work auto-commit in each `CLAUDE.md`
follows the same rule. Edited template-first and mirrored (all check-only — `auto-dev.md`,
`process.md`, `conventions.md` §8, `security.md` §4, `CLAUDE.md`); drift ×4 FAIL=0 (unity
EXC=16/WARN=11 unchanged). The live adopters (SaltParty, EGtoR) pick this up at their next
enrich-sync.
**2026-10-15 — `.claude/settings.json` migrated to current permission-rule semantics.** Claude Code
(≥v2.1.210) checks file permissions against `Read(path)`/`Edit(path)` rules only; `Write(...)` and
`Glob(...)` path rules were accepted but never consulted (a startup `is not matched by file permission
checks` warning each — 12–22 per repo). They are deleted in all five repos with **no protection loss**:
every deleted `Write(x)` deny had `Read(x)` + `Edit(x)` twins (an `Edit` rule covers all file-editing
tools; a `Read` deny also blocks Edit/Write), every `Write(x)` allow an `Edit(x)` twin, and `Glob(./**)`
is covered by `Read(./**)`. Second, the runner allows named the wrong shell: `Bash(./tools/*.ps1:*)` /
`Bash(.\\tools\\*.ps1:*)` can't execute or match in Git Bash (the `.ps1` files have no shebang),
while the main session invokes `.\tools\*.ps1` through the PowerShell tool — they are now `PowerShell(...)` rules (both slash forms;
a forward-slash rule does **not** match a backslash invocation), plus `PowerShell(git
status|diff|log|add|commit:*)` and `PowerShell(python tools/summarize-loop.py:*)`. `:*` suffixes kept
(documented equivalent of a trailing ` *`, not deprecated); unity's redundant bare-name denies kept.
`process.md`'s allowlist precondition now notes the shell requirement and that project `allow` rules
apply only after workspace trust (headless `claude -p` in an untrusted folder ignores them), and
`docs/ai-dev/README.md`'s stale "dependency manifests denied" is corrected. Verified: 0 dead-rule
warnings ×5, PowerShell runner/git allows match in `default` mode, a Write of `.env` stays denied,
drift ×4 FAIL=0 (unity EXC=16/WARN=11 unchanged). Adopters pick this up at their next enrich-sync.
Residual (not fixed, by scope): the `implementer`/`reviewer` subagents' frontmatter `tools:` lists
carry `Bash` but not `PowerShell`, so inside those subagents the runners go through Bash (`pwsh -File
…`), which no allow rule matches — moot under `bypassPermissions`; the follow-up is adding
`PowerShell` to those `tools:` lists (check-only agent files, template-first).
**2026-10-15 — feature archive (`/archive-features`, noise control).** Finished features' folders,
Task Contracts and reports are history; left in the tree they are noise (EGtoR: 207 features, 3,482
files / 105MB under `docs/ai-dev/`, PROJECT.md 508 lines, every `state.json` re-scanned per tick).
New, template-first and vendored ×4: `tools/archive-features.py` (copy-verbatim; `check` = state.json
stage/status vs the LOCAL schema enums + INDEX consistency · `plan` = eligible = `done`+`passed`,
outside the 10 newest, clean, oldest first, `--limit 20` per round split into ≤`--budget-kb 200`
promotion passes · `apply` = all-or-nothing, `git rm` via `--pathspec-from-file`, INDEX tombstone with
anchor commit, backlog-row drop, `git commit --only`) + `tools/test-archive-features.py` (30 cases,
mutation-checked); `/archive-features` (check-only) = phase 1 one fresh `architect` per pass folds
still-binding knowledge into `project/ARCHITECTURE.md` + new seed `project/DECISIONS.md` (current state,
never appended per feature) → `PENDING.json` → stop for human review; phase 2 `apply` (the human's
invocation is the approval). `depends` treats an INDEX id as finished, `/new-feature` keeps archived
ids reserved, planner/architect read the current-state docs, ADOPTION.md never transplants
`archive/**`/DECISIONS content. Dry run on a scratch clone of EGtoR (original untouched): 164 archived
in two applies (1,638 paths, 5s), `docs/ai-dev` files 3,482→1,012, `grep reward` 1,585→303 files,
`SSV` hits 2,614→419, state.json 207→43, PROJECT.md 508→344 lines; 34 stay (22 off-enum `status`
— nothing validated state.json —, 2 `done/pending`, 10 kept-recent). Drift ×4 FAIL=0 (python/nodejs/
polyglot OK=52, unity OK=25/EXC=16/WARN=11). **Not yet exercised:** phase 1 on real content (the dry run
used placeholder summaries), so "ARCHITECTURE.md stays state-shaped" is a rule, not a measurement.
**Adopter ordering rule:** 23 of EGtoR's remaining live features `depends` on ids an apply would
archive — an adopter must take the INDEX-aware `auto-dev.md`/`new-feature.md` edits in the same
enrich-sync as the script and never run `apply` before them (else those features block forever).
**2026-10-15 — Codex host adapter realigned with the Claude procedure (EGtoR adoption feedback).**
The first native Codex orchestration commit (`$new-feature`/`$auto-dev` skills, four `.codex/agents`
roles, `tools/codex-dispatch.py`, `impl_backend=codex-native`) had to be forked by the first real
adopter (EGtoR): the copy-verbatim dispatch/TOMLs/`codex.md` hard-coded a stage→role table and
handoff paths that contradicted its local `auto-dev.md`. Fixed template-first and vendored ×4:
(1) **canonical routing = EGtoR's** (owner decision): `plan`/`spec` → **planner**, `tasks` →
architect, on BOTH hosts (Claude `auto-dev.md`/`planner.md`/`architect.md`/process/conventions/
skills/docs updated in all five repos). (2) Routing variation moves to the optional
`config.codex` slot (`stage_roles` for the design stages only — implementation→implementer and
verify→reviewer stay fixed; `handoff.{resource,implement}`), schema-declared in both config
schemas; role TOMLs became stage-agnostic and defer to the local `.claude/agents/<role>.md`
bodies, so adopters vary config, never vendored files. (3) **Spawn prescription**: Codex 0.162.1
defaults `fork_turns` to a full-history fork, which cannot take an `agent_type` — the first smoke
test never applied a role (`agent_role=None`) and its reviewer inherited the conductor's context;
skills/`codex.md`/`AGENTS.md` now require `spawn_agent(agent_type=<role>, fork_turns="none")` with
a self-contained message, and stop on `unknown agent_type`. (4) `codex-native` gets the reviewer's
heightened-scrutiny rule and `preflight.ps1 -ImplBackendOverride codex-native` on the verify path;
the reviewer handoff names task id + checkpoint SHAs + leftovers + `doc_type` + backend (EGtoR
practice); the Claude host guard skips native features in portfolio mode instead of stalling.
Verified: dispatch self-test 21/21 (mutation-checked) ×5, drift python/nodejs/polyglot
OK=61/FAIL=0, unity FAIL=0/EXC=16/WARN=11 (unchanged), native preflight READY ×4; live
`agent_type="reviewer"`+`fork_turns="none"` spawn applies the role in a **trusted** project.
**Precondition:** an untrusted project does not load `.codex/agents/` (`unknown agent_type`) —
the derivatives must be trusted in the user's Codex config (registered for all four the same day;
the reviewer-role probe in `auto-python-dev` then passed, confirming trust was the cause). **Not yet E2E:** a full
`$new-feature` → `$auto-dev --loop` run in a derivative. Adopters (EGtoR, SaltParty) pick this up
at their next enrich-sync; EGtoR's forks collapse back to vendored copies + `config.codex.handoff`.
**2026-10-15 — post-review hardening (EGtoR re-sync traps + reverse adoption).** A review of the
Codex realignment against the live adopter found the five repos consistent (spec→planner everywhere,
dispatch self-test 21/21, drift ×4 FAIL=0) but EGtoR had synced at the **pre-align** anchor
(polyglot `ac8f917`, committed 15 min after the align) and committed its forks into its
`UPSTREAM.md` register as "do not revert" — its next re-sync (anchor polyglot `490c4bb`+) must
supersede those entries with `config.codex.handoff`. Fixed template-first and vendored/mirrored ×4:
(1) the copy-verbatim `test-codex-dispatch.py` tolerates an adopter task schema whose actor fields
have no enum (EGtoR's — the vendored test would have FAILed its codex-native preflight);
(2) `config.codex.stage_roles` can only vary `spec` (planner|architect) — `tasks→planner` dropped
from dispatch + both config schemas; (3) reverse-adopted from EGtoR's conductor: the verify
tamper-gate FAIL and a subagent's escalation are recoverable pauses that also set
`human_gate=true` (`status="blocked"`, stage kept, no `iteration++`), the `human_gate`
re-evaluation rule covers every stage, and reconcile rewinds `verify` without an `implement:`
checkpoint to `implement` (`auto-dev.md` + `process.md`; unity wording mirrored); (4)
`codex.md`/`$auto-dev` SKILL: the local `auto-dev.md` decides who runs the verify sequence
(conductor by default; EGtoR's reviewer-run procedure is accommodated without a fork — the
conductor then tells the reviewer it has not run). Verified: self-test 21/21 ×5, drift
python/nodejs/polyglot OK=61/FAIL=0, unity FAIL=0/EXC=16/WARN=11 (unchanged), preflight READY ×3
(`-ImplBackendOverride codex-native`) + unity READY(mcp), python/nodejs/polyglot pipelines
`overall_pass=true`. **Still EGtoR-side (next enrich-sync):** the role-less spawn prescription in
its `codex.md`, a reviewer.toml without the native preflight override, the danger-full-access
warning (its `.codex/config.toml` runs exactly that combination), and the register supersede.
**2026-10-15 — stage-procedure hardening (owner: "착수 go"; 4 template commits, vendored/mirrored ×4).**
A review of the agent stage pipeline after the Codex realignment found four defects and the larger
lever — the conductor executing its own tables as prose — and shipped them in phases, each gated
(drift ×4 FAIL=0, preflight READY, pipelines `overall_pass=true` ×3, ps1 encoding guard). **Phase 1
(template `201251d`) — defects + structured returns:** the PLAN scaffold shipped `decision: approved /
hold / rejected` (the placeholder contained the approval token) → scaffold ships `decision: undecided`
and the plan gate matches `decision: approved` verbatim (unity's hardening adopted template-wide);
`done` was written without `status=passed` so finished features never met the archive eligibility
(the archive dry run's `done/pending` leftovers were this) → `done` always carries `status=passed`,
terminal blocks `status=blocked`; `.claude/loop.md` skipped every `status=blocked` feature forever (the
depends-wait regression EGtoR fixed in `c76da729`) → recoverable pauses are re-evaluated; `max_iterations`
precedence (state.json only, copied from the Task Contract on the task's first implementation attempt);
implementer may run focused tests; `orchestrate.ps1` exits 2 on a recoverable pause; all four roles
return fixed `RESULT:` blocks (planner `DOC_TYPE`/`ESCALATION`, architect `TASKS`/`COVERAGE`,
implementer `BACKEND`/`CHANGED`/`GENERATED`/`VERDICT`, reviewer `CLASSIFY`/`VIOLATIONS` — reverse-adopted
from EGtoR) and the review report opens with a YAML front matter. **Phase 2 (`f4d6bd9`) — mechanized
halves:** `tools/check-gate.py <id> <stage>` (structural half of every stage gate: tokens, sections,
AC ids covered by the DESIGN trace / TASKS mapping / contracts' `covers_acceptance`, contract shape,
resource clean-skip or validation success, verify summary + review front matter) and
`tools/check-scope.py --task <id> --commits <sha…>` (mechanical half of the reviewer's §3 checks over
the checkpoint commits + leftovers: T1/T5/T6/T8 + deletion/producer/config forms of T2 deterministic,
T4/T7/skip markers as candidates; the ONE documented glob matcher). **Phase 3 (`fb88d00`) —
`tools/state-step.py`:** `snapshot` · `stop-check` · `reconcile` (rewinds to the earliest *unfilled*
artifact — existence was never a usable test, the scaffold copies every file on day one; the stale
"stage=tasks but no TASKS.md → spec" rule is gone; verify-without-implement-checkpoint decided by commit
ancestry) · `transition` (the gate-outcome encoding incl. owner, done=passed, budget overflow, the
demotion-loop guard — validated against the LOCAL state schema before writing; unity's owner mapping
now names `claude-code`, its enum has no `claude`) · `commit-list --apply` (explicit-path checkpoint
with the plan gate-input exception and the Unity `.meta` carve-out, HEAD verified). **Phase 3b
(`ccbb6ac`) — `config.gate_tokens`:** the tools matched English scaffold words; a translated adopter
(EGtoR's Korean `_TEMPLATE`) would have failed every structural gate and `reconcile` would have rewound
every live feature to `tasks` → optional schema-declared token map (section keywords, decision line,
kind line, clean-skip marker; `AC-n`/`FR-n` stay). All tools are copy-verbatim, stdlib-only, read-only
except `transition`/`reconcile --apply`/`commit-list --apply`, and their self-tests (14 + 8 + 14, local
schema + local scaffold pinned) run **hard** in `preflight.ps1`; drift now python/nodejs/polyglot
OK=67, unity OK=40/EXC=16/WARN=11. **Adopter notes (EGtoR, next enrich-sync — anchor polyglot
`f88c7d1`):** set `config.gate_tokens` for its Korean scaffold **before** running `check-gate`/
`state-step reconcile --apply`; the structured returns are its own (no-op); `check-scope` reads its
`change_forbidden` + annotated human-gate patterns as-is. **Known flake:** `test-mcp-impl-driver.py`'s
orphan-kill check raced once under parallel pipeline load (nodejs preflight); passes alone.
**2026-10-16 — first live E2E of the hardened pipeline (auto-python-dev, `window_counter_bounds_001`).**
Headless `tools/orchestrate.ps1` → `claude -p "/auto-dev <id>"`, `impl_backend=claude`, no shared
resources: plan→spec→tasks→resource(clean skip)→implement→verify→done in 7 conductor steps (~20 min);
every role returned its `RESULT:` block, `check-gate` ran at every gate, `check-scope` was clean on the
implement checkpoint, `state-step transition` persisted every transition (schema-validated), each
checkpoint carried only the step's own paths and HEAD was verified; the review front matter, backlog
row and devlog line landed. **Three defects found and fixed template-first (vendored ×4):**
(1) `orchestrate.ps1` judged `human_gate`/recoverable pauses as terminal *before* the first step — the
scaffold starts at `human_gate=true`, so a headless run could never start or resume (template `2bd2831`);
(2) `state-step transition --outcome pass` dropped `--next-action` and kept the old `last_failure`
(`14e0dae`); (3) `state-step reconcile` rewound verify→implement whenever *any* verify checkpoint
postdated the implement one — a tamper-gate *pause* checkpoint tripped it; now only a verify checkpoint
that left the verify stage (task consumed) counts (`4be7e6b`). **The tamper gate fired for real:** fix (2)
was committed to the template while the derivative loop was live, the derivative's next verify saw it as
frozen-set drift and paused (`status="blocked"` + `human_gate=true`, runners/reviewer not run, only
`state.json` committed); after the human vendored it the re-run re-evaluated the gate and finished.
**Rule:** never make template-first edits while a derivative loop is live — vendor before its next
verify (the drift-check compares against the template's live tree). Also observed: the implementer
subagent ran a focused pytest for its report (informational, as now allowed), the architect has no shell
so the conductor runs `check-gate` for it, and headless `claude -p` works nested inside a Claude session
(the "workspace not trusted → allow entries ignored" warning is cosmetic under `bypassPermissions`).
**2026-10-16 — first live E2E of the CODEX host (auto-python-dev, `window_counter_rate_001`).** Headless
`codex exec -s danger-full-access -C <derivative> '$auto-dev <id> --loop'` (non-interactive `exec` loads the
project skills, the `.codex/agents/` roles and the subagent tools; no app-server client needed):
`$new-feature` registered the feature with a typed planner spawn, the owner approved PLAN, and one `--loop`
session ran spec→done with `agent_type` + `fork_turns="none"` spawns at every stage, the dispatch /
check-gate / check-scope / state-step / native-preflight toolchain in the trace, per-stage explicit-path
checkpoints, an independent reviewer PASS (unit 21/21, `overall_pass=true`) and devlog/backlog updates —
~9 min. **Three findings, fixed template-first and vendored ×4:** (1) Codex's `workspace-write` sandbox
keeps `.git` read-only (`index.lock: Permission denied`) — a conductor session needs `danger-full-access`
for its checkpoint commits (an implementer subagent never commits); `codex.md` now documents the headless
entry point and this trade-off (`f88043c`). (2) `state-step owner_for()` assigned `claude-code` to the
design/verify stages regardless of host, so the Codex conductor could not satisfy `owner=codex` without
hand-writing `state.json` and correctly paused at `plan` — codex-native features are owned by `codex` on
every stage (`f88043c`). (3) The Codex conductor rewrote `RESOURCES.md` with a bare "No shared resources."
line; `check-gate` passed on DESIGN's `none` row but `reconcile` only knew the checked-box form and bounced
implement→resource once — both tools now share one clean-skip definition (`da07e51`). Both hosts are now
E2E-verified on the same derivative; the Codex MCP impl-agent transport (`impl_backend=codex`) was already
verified earlier and was not part of this run.
**2026-10-16 — post-E2E follow-ups (items 3/4/5 of the remaining-work list).** (3) `_impl.md` opens with a
YAML front matter the tooling reads (`task`/`feature`/`backend`/`changed`/`generated`/`tests_*`/
`acceptance_done|open` — AGENTS.md format ×5, impl handoff prompts, the Codex implementer role; `check-gate`
at the implementation stage requires it and reports `backend`/`changed`; the reviewer treats it as the
implementer's claim). `process.md` "Reviewer independence" states the real condition (structural only when
the reviewer's model differs from the implementer's; template pins reviewer `opus`, implementer `inherit`;
codex-native inherits one model → heightened scrutiny is the only guard) and the optional
`config.gates.spec_review` second opinion (fresh reviewer with the spec-gate brief before the spec gate; off
by default). planner/architect/implementer now read only the `process.md`/`AGENTS.md` sections their stage
needs. (4) `orchestrate.ps1` forces UTF-8 (redirected logs keep Korean narration); the MCP driver self-test
waits 30 s for the tree-kill (the parallel-load flake); implementer/reviewer subagents list `PowerShell`;
`.claude/loop.md` carries an explicit "intentionally Korean" note; polyglot's `aggregate-validate.ps1`
documents the leaf-exit-code trust; the "implementer ×4" in the Codex trace was four dispatch invocations
from the resource bounce (fixed earlier), not reworks. (5) The two python worked examples
(`window_counter_bounds_001` Claude host, `window_counter_rate_001` Codex host) stay as E2E references and
become archive candidates only once ten newer features exist. Gates re-verified: self-tests green,
drift python/nodejs/polyglot OK=67 / unity OK=40, preflight READY ×5, pipelines `overall_pass=true` ×3.
**Open items:** **F9 — config-shape pass DONE** (Unity now carries the full `config/pipeline.config.json`
shape — `project_root`/`logs_dir`/`paths`/`runners`/`forbidden_files`; `configure-pipeline.ps1` +
`_pipeline-config.ps1` vendored copy-verbatim and de-excepted; `run-unity-*.ps1`/`clean-unity-logs.ps1`
+ `preflight.ps1` rewired to read config; schema generalized). **Residual F9 — per-stage-summary runner
design (shared/native):** the generic
`run-validation`/`run-tests` write per-stage `ai_loop_summary_<suite>.json` and the combined
`ai_loop_summary.json` is produced **only** by the full `summarize-loop.py` call (never by a single
runner), with `clean-logs.ps1` owning deletion of both — re-vendored to all three derivatives. This kills
the template's old single-file-overwrite hazard (a one-suite snapshot masquerading as the full verdict);
`summarize-loop.py` itself needed no change (`--out` already existed). Trade-off: the runners' former
defensive delete of the combined file is gone, so the no-stale-pass guarantee rests on `clean-logs.ps1`
running FIRST. **Still permanent (declined):** byte-identical generic wrappers (Unity ships engine-specific
NUnit/`--project` runner FILES), `summarize-loop.py` CLI unification, and the
SCHEMA-SLOTS config-drive promotion. (The S2 `run-impl-agent` unification was previously declined but
**reversed & DONE 2026-06-29** — Unity now uses the generic MCP driver; see the freeze-status note above.) Manifest F9 + SCHEMA-SLOTS stay `permanent`; `structure.md` §3.1
records the rationale. **Optional (owner decision 2026-06-17) — env-gated, not a
tracked open item:** the one-time **runtime smoke-test on a `UNITY_PATH` machine** (verifies the engine
realization, not convergence) is explicitly OPTIONAL. The freeze is functionally complete without it; run
it only if/when a `UNITY_PATH` machine is available. Note the engine realization therefore stays *not
E2E-verified* (an accepted, documented gap — `auto-unity-dev/README.md`), distinct from the verdict engine
which IS exercisable without Unity.

## Routing rule (read this first)

When you work on files inside a subproject, **that subproject's `CLAUDE.md`, `AGENTS.md`, and
`docs/ai-dev/conventions.md` are authoritative — read them before doing anything.** They own the gates,
file-scope rules, verdict mechanics, security policy, and rework templates in full. This root file
only maps the workspace and the shared model; it does not restate those rules.

Edits to a **shared-skeleton** file (Tier 0/1 in the manifest) should be made in `auto-dev-template`
first, then vendored to the derivatives — not edited directly in a derivative (that re-introduces
drift). Engine-specific files (Tier 2) are edited in the derivative.

**Real-project adoption** (new project / existing repo graft / re-sync, incl. the canonical
enrich-sync prompt v2.1 and the adopter-side `UPSTREAM.md` ledger) is owned by each repo's
`docs/ai-dev/ADOPTION.md` — read it before transplanting the pipeline anywhere. **Adoption sources
are always the derivatives** — `auto-dev-template` is the base/mold only, never applied to a
product directly (owner doctrine, 2026-07-02); a stack with no derivative gets one minted first, or
`auto-python-dev` is adopted with rewired runners. **A re-sync is executed from inside the adopter's
own repo** — a session opened there (its CWD, its `CLAUDE.md`/permissions, its `UPSTREAM.md` ledger)
runs the Appendix prompt; a session in this workspace never applies a sync to an adopter
cross-directory. What this workspace may do is *prepare the guidance*: the source derivative + anchor
commit, that adopter's known traps, and the prompt with `source:` filled in, ready to paste into the
adopter session (owner doctrine, 2026-10-16).

Note: all five repos mandate **Korean chat responses** (technical tokens stay verbatim) but keep
**repository documents in English**. These are per-subproject rules in each `CLAUDE.md` — honor them.

## The shared pipeline (all repos)

Every repo runs the identical agentic loop; only the execution layer differs.

- **5 phases / 6 internal stages**: `plan → spec → tasks → resource → implement(unity) → verify`.
- **Conductor**: the built-in `/loop`, driven by `/loop /auto-dev <feature_id>`. Stage-transition
  logic lives in `.claude/commands/auto-dev.md`; scaffold a feature with `/new-feature`.
- **Claude Code is the architect / verifier / loop controller — not the coder.** It runs as 4
  subagents (`planner`, `architect`, `implementer`, `reviewer`); an implementation agent (Codex /
  any MCP-wired coding agent, driven via `tools/run-impl-agent.ps1` → `mcp_impl_driver.py`) writes the
  feature code, tests, and generator scripts.
- **The pass verdict is deterministic**: it is `overall_pass` in the loop-summary JSON produced by
  `tools/summarize-loop.py` — **never an exit code**. A missing/`ran=false` artifact is not a pass.
- **Asset/derived artifacts are *generated*, never hand-edited**: produce them by running a
  checked-in generator (Unity Editor Script / generic generator), with the generator + a report
  note as the evidence the reviewer requires.
- **Upstream changes flow in order** `PLAN → SPEC → TASKS`; direction changes go through a human
  gate. Policy violations (forbidden-file edits, verdict forging, scope escape) are **non-retryable**.
- **Local auto-commit per stage is ON** (owner consent) in the derivatives; `git push`/deploy stays
  manual. The `.claude/settings.json` `deny` list is intentionally **lean / security-focused** — it
  denies secrets (`.env`, `*.key`/`*.keystore`/`*.p12`/`*.pem`), `git push` (both `Bash(...)` **and**
  `PowerShell(...)` forms), `.github/workflows/**`, and engine-integrity files (Unity
  `ProjectSettings/**` · `Packages/manifest.json` · `*.meta`). Dependency/build manifests are **not**
  denied: that human-gate lives in the pipeline (`config.forbidden_files` + the `reviewer`), so keeping
  it out of `settings.json` avoids impeding agentic edits. Caveat: the `git push` deny is a prefix
  pattern and cannot catch `git -C <path> push` / `git --git-dir=… push` (a PreToolUse hook is the
  robust fix); no repo currently has a git remote, so push is moot in practice.
- **`defaultMode: bypassPermissions`** is set uniformly in every repo's **gitignored**
  `.claude/settings.local.json` (per-environment, never version-controlled) so unattended `/auto-dev`
  loops don't stall on prompts. The `deny` rules above **still apply** in this mode — they block
  without a prompt; `bypassPermissions` only skips prompts for everything else.

Full rules for any of the above are in the relevant repo's `docs/ai-dev/conventions.md` (constitution)
and `docs/ai-dev/process.md` (canonical 5-phase/6-stage spec).

## How the derivatives differ (the slot fills)

The template ships the **default** column; each derivative fills the slots:

| | template default | `auto-python-dev` | `auto-nodejs-dev` | `auto-unity-dev` | `auto-polyglot-dev` |
|---|---|---|---|---|---|
| Execution layer (S1) | configured `runners` | Python (validate.py) | Node.js (`validate.mjs`, `node:test`) | Unity engine (batchmode / MCP) | composite — `aggregate-*.ps1` fan out over `projects[]` |
| Impl agent (S2) | `run-impl-agent.ps1` → `mcp_impl_driver.py` (`config.impl_agent.cmd`, MCP) | (same) | (same) | Codex via the same generic `run-impl-agent.ps1` (`config.impl_agent.cmd` = `codex mcp-server`) | (same) |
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
