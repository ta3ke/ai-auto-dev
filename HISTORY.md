# HISTORY — workspace engineering log

Chronological record of the audits, hardening passes, owner decisions and E2E runs that shaped
the shared pipeline. **This file is history, not current truth** — the canonical current state is
`CLAUDE.md` (workspace) and each repo's own `CLAUDE.md` / `docs/ai-dev/*`; each repo's
`docs/ai-dev/devlog.md` is its per-repo ledger. Entries below were moved verbatim out of the root
`CLAUDE.md` on 2026-10-16 (owner: "오래된 히스토리는 정리하자, 프로젝트 정본화"); later
workspace-level history is appended below in the same form (newest last, before "Open items") —
per-repo detail stays in each repo's devlog and git log.

Commit hashes refer to the repo named in context (`auto-dev-template` unless stated). Counts
(drift OK/EXC, test-case numbers) are as measured on the entry's date.

## Entries (oldest first)

### 2026-06-18 — Freeze status (as recorded then; later entries update the counts)

`auto-python-dev` = **fully green** (copy-verbatim identical).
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

### 2026-06-18 — workflow-logic audit + W3 behavioral guard.

A first audit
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

### 2026-07-02 — full-boilerplate audit + verify tamper gate / verdict-reader hardening.

A four-track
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

### 2026-07-02 — ADOPTION guide + canonical enrich-sync prompt (v2.1).

Real-project adoption now has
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

### 2026-07-07 — mcp-backend test-result JSON fallback (first reverse adoption: adopter → upstream).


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

### 2026-07-08 — fresh full review + 3 hardening fixes (all gates re-verified green).

A from-scratch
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

### 2026-10-15 — checkpoint commits go explicit-path only (owner decision).

The `git add -A` + `git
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

### 2026-10-15 — `.claude/settings.json` migrated to current permission-rule semantics.

Claude Code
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

### 2026-10-15 — feature archive (`/archive-features`, noise control).

Finished features' folders,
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

### 2026-10-15 — Codex host adapter realigned with the Claude procedure (EGtoR adoption feedback).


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

### 2026-10-15 — post-review hardening (EGtoR re-sync traps + reverse adoption).

A review of the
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

### 2026-10-15 — stage-procedure hardening (owner: "착수 go"; 4 template commits, vendored/mirrored ×4).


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

### 2026-10-16 — first live E2E of the hardened pipeline (auto-python-dev, `window_counter_bounds_001`).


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

### 2026-10-16 — first live E2E of the CODEX host (auto-python-dev, `window_counter_rate_001`).

Headless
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

### 2026-10-16 — post-E2E follow-ups (items 3/4/5 of the remaining-work list).

(3) `_impl.md` opens with a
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

### 2026-10-16 — stage-tool corrections from EGtoR's real data (reverse adoption; template `487a4d5`, vendored ×4).

EGtoR's second re-sync session ran the three stage tools on a scratch copy of its repository (187
features; "582 checkpoints" was that measurement run's sample — `git log` counts 2,731 stage-tagged
checkpoint commits there, so the figure is the sample, not the history) and filed seven defect groups
(its `UPSTREAM.md` ①–⑦). Fixed in one template commit: **check-gate** — `##` sections include their
`###`/`####` sub-sections; the PLAN approval is the first token after the prefix (bold + a sign-off
tail allowed; the choice list / `undecided` / glued letters fail); the kind line may be any line with
the prefix; FR requirements may be rows or bullets; AC coverage is id-exact; a blockquoted scaffold
rule never counts as a clean-skip record. **state-step** — SPEC/DESIGN count as filled only when no
scaffold placeholder remains in an AC row (RESOURCES is a clean-skip / validation-success test, not
a placeholder test); stdout forced to UTF-8 (a cp949 console crashed AFTER state.json was written);
`--outcome rework` for the implementation-bug class; `[demote→<stage>]` / `[reconcile→<stage>]`
machine tags with replaceable text; `impl_backend=claude` + no `impl_agent.cmd` → resource owner
`claude-code` (Unity excluded). **check-scope** — annotated human-gate patterns and allowed∩forbidden
paths are candidates by construction; conductor-owned paths skip the contract's forbidden list;
`--allowed` stands in for a missing contract. Re-measured on the same sample: plan false-FAILs
140→25, acceptance-id misses 112→8, deterministic scope hits 49→12. Self-tests 17 / 12 / 21. EGtoR
then adopted the tools byte-identical in its third sync (polyglot anchor `dd8a893`) and filed the
follow-up requests ⑧–⑲.

### 2026-10-16 — review of the root-doc commit `7fcd322`: 12 findings fixed (template `786b2c6`, vendored ×4).

A `/code-review` of the CLAUDE.md commit that summarized the stage-tool contracts found the summary
contradicting itself (the old "matches `decision: approved` verbatim" line survived next to the
first-token rule, and the PLAN scaffold comment / `auto-dev.md` / `new-feature.md` still said
"exactly"), over-promising the tools in six places, appending dated before→after deltas to a
state-shaped file, and quoting an unreproducible denominator. **Tool side (template-first):** a
verify PASS routing to the next task copies THAT task's contract `max_iterations` (EGtoR ⑬); the
implementation → verify pass keeps `iteration`, so the rework budget actually accumulates (EGtoR ⑧ —
the reset to 0 made `rework` unbounded in a real chain; the self-test had bypassed the path by saving
`stage=verify` directly); the budget-overflow suffix is appended only to the tool's default note and
the demotion-guard `last_failure` is `--last-failure` verbatim when given (EGtoR ⑪); conductor-owned
paths never reach the contract's forbidden list even when a config class also matches them, and a
candidate hit no longer flips the path's `class` to `forbidden`; T4 also reports a deleted generated
artifact; `tools/_pipeline-config.ps1`, `configure-pipeline.ps1` and `state-step.py` join the verdict
producers (EGtoR ⑦-3); `#` titles bound sections and `#####`/`######` headers are visible in both
section readers. Self-tests 17 / 14 / 24; drift python/nodejs/polyglot `OK=67 FAIL=0`, unity `OK=40
FAIL=0 EXC=16 WARN=11`; preflight READY ×4. **Doc side:** the root file now points at the tools'
docstrings / `process.md` / `auto-dev.md` instead of restating the contracts, the EGtoR adopter entry
was rewritten to its third-sync state, and the dated narrative moved here. Left as is from the same
review: check-gate's success-criteria / FR checks pass on one filled item while reconcile's SPEC/DESIGN
tests require no placeholder at all (EGtoR ⑩ argues against more strictness); the remaining EGtoR
requests ⑨ ⑩ ⑫ ⑭–⑲ are the template backlog.

### 2026-10-16 — `ai-dev-methodology.md` reconciled with the template (anchor `786b2c6`) and canonicalized.

A review of the Korean methodology canon against `process.md` / `security.md` / `conventions.md` found
its §3 "rule-level parity" had lapsed since `7d1c7be` (2026-07-02): thirteen `process.md` commits of
2026-10-15/16 had landed unreflected, and the "kept in sync by hand" note had no way to show whether it
was. **Rules added to §3:** stage→subagent routing (identical on every host; `spec` the only
`stage_roles` variation), explicit-path checkpoints and "the reviewer's diff = checkpoint commits +
recorded leftovers", the structural condition of reviewer independence (a different model) +
`config.gates.spec_review`, the demotion targets and the loop guard (a 2nd demotion to the same stage →
blocked; `max_iterations` copied from the contract and kept across implement↔verify), the mechanized
halves (`check-gate` / `check-scope` / `state-step`, "the tools are never the verdict",
`config.gate_tokens` for a Korean scaffold), required-suite 0 tests = fail, the feature DoD (every AC
simultaneously; `done` + `passed`), `_impl.md` as the implementer's *claim* + `RESULT:` blocks, the
second conductor host and the `*-native` backend class, single-writer + reconcile, `depends`, the feature
archive (new §3.7). **Internal inconsistencies fixed:** the upstream human gate is `PLAN` only
(spec/tasks demotions are autonomous); `GDD.md`/`PRD.md` → `PROJECT.md` (those files never existed —
the pipeline's upper doc is PROJECT.md, which §3.6 already named); environment pinning lives in
PROJECT.md's Stack/runtime slot (the template `CLAUDE.md` had said so while citing §5); devlog = one line
per feature + a weekly note; Phase 3's policy-violation list aligned with T1–T8 (test neutering, verdict
forging, derived-artifact hand-edit, scope escape). **Methodology additions:** principle 8 (the writer is
never the judge; artifacts, not claims), testable success criteria + non-goals at Phase 1, `DECISIONS.md`
and the state-shaped rewrite rule at Phase 2, an explicit file/module scope in every implementation
request, verification in a different session/model, explicit-path staging in the manual cycle, new §4
rows (upstream-doc change, dependency change, verification turn, archive), §5 noise control, §6 checklist
items. **Maintenance:** a parity-anchor line (template commit + the `git log <anchor>..HEAD` recipe)
makes the claim checkable; a template commit touching `process.md` / `security.md` §3 leaves a one-line
impact note here. Noted at reconciliation time: the **Antigravity (`agy`) host adapter is in progress** in
the template (uncommitted schema changes — `impl_backend=agy-native`, `config.agy` with the same
`stage_roles`/`handoff` shape as `config.codex`, owner enum `agy`, `docs/ai-dev/agy.md` to come); the
methodology describes hosts as a plug-in class ("more hosts, no more rules") so it does not go stale when
it lands, and the next reconciliation must cover `agy.md`. Left for a template-first follow-up:
`process.md` "Generated-artifact rule" still says upstream-document changes go "through a human gate"
while its demotion table and `CLAUDE.md` gate only `PLAN`.

### 2026-10-16 — Antigravity (`agy-native`) native host adapter implemented template-first and vendored ×4.

Following the owner's selection of **Option A** (first-class `agy-native` adapter symmetric with
`codex-native`), Antigravity (`agy`) is supported as a third conductor and implementation host across the
template and all four derivatives:
- **Schemas:** `pipeline-state.schema.json` adds `"agy-native"` to `impl_backend` and `"agy"` to `owner`;
  `pipeline-config.schema.json` adds `"agy-native"` to `impl_backend` and an optional `config.agy`
  (`stage_roles`, `handoff`) block; `task.schema.json` adds `"agy"` to `owner`/`implementer`/`validator`
  (mirrored into Unity's SCHEMA-SLOTS/F9 exception schemas as well).
- **Stage tools & self-tests:** `tools/state-step.py` adds `--host claude|codex|agy` to `stop-check`
  (enforcing mutual host guards so `codex-native` runs only on `--host codex`, `agy-native` only on
  `--host agy`, and Claude skips both in portfolio mode) and assigns `owner="agy"` across all stages when
  `impl_backend=="agy-native"`. `tools/codex-dispatch.py` extends `NATIVE_BACKENDS = ("codex-native",
  "agy-native")`, resolves `config.agy` (falling back to `config.codex`), and for `agy-native` emits
  `role_file=".claude/agents/<role>.md"`, `define_subagent` (`enable_write_tools=true`,
  `enable_mcp_tools=true`, `enable_subagent_tools=false` to enforce leaf-role non-delegation),
  `invoke_subagent` `spawn` (`Model="inherit"`, `Workspace="inherit"`), and `preflight="tools/preflight.ps1
  -ImplBackendOverride agy-native"`. Self-tests expanded and passing (`test-codex-dispatch.py` 22 cases,
  `test-state-step.py` 24 cases).
- **Docs, skills, and manifest:** `docs/ai-dev/agy.md` added as a `copy-verbatim` Tier-1 specification
  (`structure.manifest.json` + `structure.md` updated; drift counts `OK=68 FAIL=0` on python/nodejs/polyglot,
  `OK=41 FAIL=0 EXC=16 WARN=11` on unity). Shared `.agents/skills/{new-feature,auto-dev}/SKILL.md` and
  `.codex/agents/*.toml` generalized for both native hosts; `check-only` files (`tools/preflight.ps1`,
  `.claude/agents/reviewer.md`, `.claude/commands/auto-dev.md`, `.claude/loop.md`, `CLAUDE.md`, `AGENTS.md`,
  `docs/ai-dev/{conventions,process,security,ADOPTION}.md`) and `seed-only` (`README.md`, `devlog.md`)
  mirrored across all four derivatives; `preflight.ps1 -ImplBackendOverride agy-native` READY ×4.

### 2026-10-16 — Antigravity adapter review: aligned with the official subagent API (template `95935ea`, vendored ×4).

A review of `c26dc11` against the official Antigravity docs (Context7 + web) found the adapter's call
shapes diverging from the documented API and its primary route resting on a reported failure:
`invoke_subagent` takes `{Prompt, Role, TypeName, Workspace}` — the emitted `spawn` carried a
non-existent `Model` argument and lacked the required `Role`; `define_subagent` lacked its required
`description`; and the dynamic `define_subagent` → same-session `invoke_subagent` flow is reported
rejected ("not found or not allowed to be invoked", antigravity-cli #521) while the documented primary
form is a static `.agents/agents/<name>/agent.md` with frontmatter (`tools`, `subagent`, `mainAgent`,
`model: inherit|flash|pro`). **Fixed template-first:** static definitions for the four roles
(copy-verbatim thin stubs reading the LOCAL `.claude/agents/<role>.md` body + the TOML rules; `tools`
allowlists from the documented names only — a misspelled name hangs the subagent per the official known
issue — `run_command` for implementer/reviewer only, no subagent tool; manifest entries); dispatch emits
`agent_file` and the corrected `spawn` / `define_subagent` (`ROLE_DESCRIPTIONS` pinned equal to the static
frontmatter by the self-test); `config.agy` merges per key over `config.codex` (was a wholesale
replacement that silently dropped `codex.handoff`); `stop-check` host-guard results carry `migratable`
(codex↔agy only) and the shared skill / `codex.md` / `agy.md` fix the `--native` takeover order
(stop-check first, switch + history note, re-check); `codex.md` documents `--host codex` (the default
`claude` would stop the Codex conductor on its own feature) and the `agy-native` guard; `process.md`'s
first heading names both hosts (check-only, mirrored ×4; Unity's F9 schema description mirrored by hand);
`agy.md` lists the host facts unverified until the first live run (discovery of `.agents/agents/*` /
`AGENTS.md`, define→invoke in one session, `.agents/hooks.json`, `/goal`). Verified: dispatch 24 /
state-step 24; drift python/nodejs/polyglot `OK=72 FAIL=0`, unity `OK=45 FAIL=0 EXC=16 WARN=11`;
`preflight -ImplBackendOverride agy-native` READY ×3 + unity READY(mcp). Unchanged: the
heightened-scrutiny reviewer rule and the `*-native` single-model caveat; a live `agy-native` run stays
the accepted gap. Also confirmed in the review: the check-only mirrors of `c26dc11` were complete in all
four derivatives (the Unity count differences were a comment line and line wrapping), `check-gate.py`
reads `backend:` without an enum, and the Unity exception schemas carry `agy`.

### 2026-10-16 — stage tools: non-ASCII (Korean) paths and LF output (reverse adoption from MyLifeDigitalTwin; template `0a25cba`, vendored ×4).

MyLifeDigitalTwin (`C:\bck\works\MyLifeDigitalTwin` ← polyglot `dd8a893`; a third live adopter,
registered in `CLAUDE.md` today) hit three tool defects on `email_login` t05 (three Korean-named
documents) and shipped a patch + report (its scratchpad `tooldefect/README.md`). The review confirmed all
three and found the CRLF one already present here: (1) git prints a non-ASCII path as octal
(`"docs/\354\240\234…"`) unless `core.quotePath=false`, so `check-scope.py` reported an allowed Korean
path as a deterministic T6 (3 false positives) and (2) `state-step.py commit-list --apply` verified a
correct commit as `verified: false`; (3) `Path.write_text` turns `\n` into CRLF on Windows (the template
`.gitattributes` covers only `*.ps1`; `autocrlf=false` here), so `state.json` and snapshots were
committed CRLF — `auto-python-dev`'s two E2E reference features and the adopter's `email_login` had
`i/crlf` `state.json`. The three `git()` helpers already decoded UTF-8 (without it `text=True` crashes
on a cp949 console), so the option alone suffices. **Fixed template-first:** the adopter's patch verbatim
(three helpers + the two `state-step` writes), plus `summarize-loop.py`'s summary write and the removal
of the now-redundant inline option on `working_tree()`; regression tests check-scope 15 (a Korean allowed
path reads `allowed`; outside the contract its T6 is reported unquoted), state-step 25 (a Korean path is
listed, committed and `verified=true`; `state.json` and the snapshot contain no `\r`), archive 32 checks
(a feature dirty only through a Korean document is held; the document is removed on apply) — a clone of
the pre-patch HEAD fails the first two and passes the archive ones (its comparisons strip the quotes and
match on the ASCII feature-id prefix, so that helper change is preventive). Vendored ×4;
`summarize-loop.py` is check-only, so its one line was mirrored by hand — a first sed mirror broke the
line in all four derivatives and **the verdict-engine self-test in preflight caught it before any
commit** (the tamper gate doing its job; the drift-check sees that file as present-only). The python
derivative's two CRLF `state.json` were normalized to LF in the same commit (EOL-only diff). Drift
unchanged (`OK=72` / unity `OK=45`, `FAIL=0`). The adopter's report also expected uncommitted
`state-step` changes in polyglot — stale by review time (polyglot was clean). The adopter takes the fix
through its own re-sync (doctrine); its reviewer confirms Korean-path changes by hand until then.

### 2026-10-16 — `ai-dev-methodology.md` parity anchor raised `786b2c6` → `0a25cba` (Antigravity host landed).

The reconciliation recipe (`git log 786b2c6..HEAD -- process.md security.md codex.md agy.md`) returned
two commits, `c26dc11` and `95935ea` (the Antigravity adapter and its API-alignment review; `0a25cba`
touched only the stage tools). Impact on §3: the host narrative was stale — §3.1 and §3.2 still recorded
`agy` as "in progress, uncommitted" — so §3.1 now names three conductor hosts (Antigravity via the shared
`auto-dev` skill) and the per-step host guard (`stop-check --host <claude|codex|agy>`); §3.2 lists
`agy-native` beside `codex-native`, each native host's role-spawn mechanism (`spawn_agent` / static
`.agents/agents/<role>/agent.md` + `invoke_subagent`, both reading the local `.claude/agents` body), the
migratable codex↔agy takeover order (`--native`: stop-check → switch + history → re-check), the per-key
merge of `config.agy` over `config.codex`, and the "no live run yet" boundary; §3.5 states that the
`git push` deny is `settings.json` on the Claude host and instructions + the reviewer's `check-scope.py`
scan on the native hosts (`security.md` header). No rule changed — hosts remain a plug-in class — so the
KO summary and `process.md` stay at rule-level parity.

### 2026-10-16 — parallel-portfolio design proposal + feasibility run on all three hosts (`auto-python-dev`, branch `feasibility-parallel`).

The owner asked whether several features could be processed at once with several AI subagents in
parallel, and for a design before implementation. Analysis: inside a feature nothing parallelizes
(writer roles are sequential by design); across features the hosts are not the limit — the **tree**
is: one `logs_dir` and one whole-tree verdict per repo, one working tree and index, the single-writer
backlog/devlog, and the doctrines (one feature at a time, worktrees unused). The proposal
(`auto-dev-template/docs/ai-dev/proposals/parallel-portfolio.md`, template `a64440d`, declared
template-only in the manifest) introduces **stage classes** (doc stages `plan/spec/tasks` vs tree
stages `resource/implement/verify`) and two isolation modes: **`tree-lock`** (default — doc stages
concurrent, tree stages exclusive via a feature-owned lock; zero extra disk, serial implementation)
and **`worktree`** (opt-in lanes under a hard `max_lanes` / `disk_budget_mb` with immediate removal,
an integrate sub-step merge → full verify → ff-only CAS, a generated backlog block, `devlog.md`
union merge; forbidden for Unity), plus a host-agnostic **portfolio dispatcher** (`tools/portfolio.py`
+ `.ps1`, registry-recorded PIDs only, `quiesce` for template-first edits / archive). The owner's
disk concern drove the default: git worktrees share the object store (the derivatives check out at
~2 MB), the cost is build output — so copies are opt-in and budgeted, never the default. Seven owner
decisions are listed in §10. **Feasibility run (owner: "verify each AI can actually do it first"):**
three tiny `WindowCounter` features, one per host — `feas_clear_001` (Claude `claude -p` via
`orchestrate.ps1`), `feas_span_001` (Codex `exec … --loop`, `codex-native`), `feas_is_empty_001`
(Antigravity `agy -p … --loop`, `agy-native`) — scaffolded sequentially by each host's `new-feature`,
PLANs approved by owner commit, then the **doc stages run concurrently** on one working tree (3
steps each, 9–15 min; nine checkpoints, each touching only its own feature's paths; tree clean; no
`index.lock` failure; the Codex conductor recorded the others' in-flight edits as "concurrent
portfolio changes … preserved for their owning conductor" — the predicted leftover noise, now
evidence for the exclusion rule) and the **tree stages serially** (Claude 10.8 min, Codex 6.9 min,
Antigravity 12.9 min), all three `done` with `overall_pass=true`; the integrated tree then verified
green (unit 37/37, preflight READY, drift clean). Findings outside parallelism: (1) **`codex-cli
0.162.1` has no `codex mcp-server`** — the external-MCP `impl_backend=codex` paused honestly
(`blocked` + `human_gate`, options a/b/c in `next_action`, no silent fallback) and the Claude-host
feature was switched to `impl_backend=claude` by an explicit owner commit (`20acb93`), the same
choice as the `bounds_001` reference; adapting `mcp_impl_driver.py` to `codex app-server` or
pinning the CLI is an open template-first item. (2) **First live `agy-native` run:** `agy` 1.4.0 has
no `--cwd` (workspace = cwd), `--mode auto` is unavailable on this account, and headless runs
auto-deny `write_file` until allowed (`permissions.allow`) or `--dangerously-skip-permissions` is
passed (used for the run; the user's settings were not modified); the conductor's transcript shows
`invoke_subagent` ×3 with the static `TypeName`/`Role`/`Workspace=inherit` spec and no
`define_subagent` — `agy.md`'s "discovery of `.agents/agents/*`" item is confirmed (its `AGENTS.md`
/ hooks / `/goal` items remain). (3) The headless Claude conductor reported its `PowerShell` tool
calls held for approval under `bypassPermissions` and used `Bash` instead — completed, cause open.
The branch is kept as the parallel-feasibility reference (24 commits); `main` untouched.
**Owner decisions (same day, recorded in the proposal §10):** 1 `tree-lock` default · 2 `worktree`
deferred · 3 DoD = green on the integrated tree · 4 generated backlog only with Phase 2 · 5
methodology wording "default unused, lane mode an approved design with implementation deferred" ·
6 Phase 1 E2E reference = three hosts concurrently · 7 Antigravity per-run
`--dangerously-skip-permissions`, user settings untouched · 8 spike `codex app-server` then adapt the
driver · root docs committed · `feasibility-parallel` kept, checkout back to `main`.

### 2026-10-16 — EGtoR "conductor does not wait for its subagent" report: not reproduced in the logs.

The owner reported that EGtoR's conductor spawned a role subagent, did not wait for its result and redid
the same work another way (duplicate runs, wasted tokens). Read-only reconstruction over EGtoR's 20
Claude session logs (10-09 → 10-16) and 163 subagent transcripts: no conductor work on a role's stage
before its completion notification (the in-flight conductor calls were unrelated — server cleanup,
deploy reads, observation, other features' scaffolding); 0 notifications landing after a `/clear`; 0
`/loop` wakeups that fired mid-agent; every repeated (feature, task, stage) dispatch was a planned chunk,
an implement→review pair or a rework; every subagent background task was notified. The eight Codex
sessions with an EGtoR cwd (10-15 18:16–18:28) are imported Claude history (no tool calls), not Codex
conductor runs. The one duplication visible is by EGtoR's own design: a task's suites run up to three
times (implementer focused runs → conductor full gate → reviewer partial re-runs). The owner was asked
for the session / feature / time; the "wait for the RESULT block" rule and its mechanical half (a
dispatch record with `stop-check kind=role-in-flight`, shaped like `tree-busy`) wait on that answer.

### 2026-10-16 — portfolio Phase 1 (`tree-lock`) implemented template-first (`5f977f8` + `1e2bf6f`), vendored ×4.

- **Engine (`state-step.py`, copy-verbatim):** `lock acquire|release|status` over
  `.pipeline/portfolio/tree.lock` (O_EXCL, feature-owned, idempotent for the holder, never stolen,
  unreadable = fail closed); `stop-check kind=tree-busy` with `patch=null`; `commit-list` puts other
  features' paths in `other_features` (longest feature id owns a `tasks`/`reports` prefix name — this
  also fixed a latent bug: feature `feat` claimed `feat_x_*` files), retries `index.lock` collisions
  (5 attempts, deterministic test through an injected sleep), and `--apply` releases the lock after the
  checkpoint once the state left the tree stages or paused; `reconcile --apply` releases on a rewind to
  a doc stage; `.pipeline/portfolio/**` is filtered from the working-tree listing because the
  derivatives' seed-only `.gitignore` covered only `.pipeline/logs/` (Unity none). Without
  `config.portfolio` everything is a no-op (D5); `isolation=worktree` is refused as deferred.
- **Decisions taken while building (advisor-reviewed):** release at `commit-list --apply`, not in
  `transition` — a `done` step's `PROJECT.md`/devlog commit must still happen under the lock;
  `tree-busy` is a wait, never `status=blocked` (orchestrate would exit 2 instead of 5); the lock
  holder's in-scope app edits during another feature's doc step are `other_features`, not leftovers
  (found in review: the feasibility run never overlapped a doc stage with an implementation, so it
  could not have shown this); lock-sweep removes a lock only when its release was due and no live
  registered conductor exists — a holder that died mid tree stage keeps it (its half-written work is in
  the tree) and is re-dispatched first; a scaffold's `human_gate=true` would have parked every new
  feature, so the dispatcher re-dispatches a `plan` gate whose PLAN.md approval check-gate reads as
  approved, a dependency pause whose prerequisites are done, and anything the human marks `resume`.
- **Dispatcher:** `portfolio.py` (plan/status/registry/lock-sweep/quiesce/resume/reset; decisions from
  `stop-check` itself; `stalled` after three unchanged runs, a wait not counted) + `portfolio.ps1`
  (run/status/stop/quiesce; `-EncodedCommand` launches with cwd = root, `AUTODEV_CONDUCTOR_PID`; `stop`
  only for registry PIDs whose start time matches — a timezone bug in that comparison was caught by the
  smoke test refusing a genuine PID, i.e. failing safe). `orchestrate.ps1` exit 5. Smoke-tested on fake
  host commands; the real three-host E2E reference (decision 6) is still to run.
- **Freeze:** new copy-verbatim `portfolio.py`/`.ps1`/`test-portfolio.py`; check-only mirrors by hand
  (Unity: `unity` stage name, its step-5 checkpoint, F9 config schema); drift `OK=75 FAIL=0` ×3, Unity
  `OK=48 FAIL=0 EXC=16 WARN=11`; preflight READY ×4; self-tests state-step 35, portfolio 13.
- **Methodology** §3.1 (stage classes) + new §3.8; parity anchor `0a25cba` → `1e2bf6f`.
- **EGtoR trap recorded for its next sync:** its conductor rewrites the `PROJECT.md` backlog Stage
  column on every transition (the template writes it only at `done`, under the lock).

### 2026-10-17 — portfolio Phase 1 three-host E2E reference (`auto-python-dev`, branch `e2e-portfolio-phase1`).

Owner decisions taken by multiple choice: run now (the liveness gap is fixed if it shows up), Claude
commits the config, Antigravity enabled in this derivative's config only, `impl_backend` per feature in
`state.json`, the owner approves the PLANs (granted in chat; the approval lines say so), a new branch.
`"portfolio": {}` would have capped the run at two conductors (schema default `max_parallel: 2`), so
the config carries `max_parallel: 3` (`9f688b3`). Three features scaffolded by hand per `new-feature.md`
(`888117b`), all editing `app/src/window_counter.py` on purpose, tests in their own files; approved
(`307aa78`).

- **Run:** one `portfolio.ps1 run` (16:08:39–16:40:58 UTC) launched `pf_times_001` (Claude,
  `orchestrate.ps1` → `claude -p`, `impl_backend=claude`), `pf_idle_001` (Codex `exec`, `codex-native`)
  and `pf_clear_001` (`agy -p`, `agy-native`) in the same second. Doc stages ran concurrently (plan →
  tasks in 4–7 min each). The lock went (≈, watcher-polled) codex (16:13:39–16:19:30) → agy (16:20:55–16:33:36) → claude
  (16:34:12–16:40:38), released by each `done` checkpoint. Waits: agy reported "waiting on the tree lock
  (holder pf_idle_001 … conductor_pid=42936)" and exited 0 without a state write; the Claude orchestrator
  exited 5; the registry shows runs 2/1/2 and `stalled: false` (waits not counted). One feature at a
  time entered the tree after a release (agy first, claude queued).
- **The new fact:** `fee69e5` (`pf_times_001` tasks checkpoint, 4 own files) was committed while the
  holder's `app/src/window_counter.py` + `test_window_counter_idle.py` sat uncommitted in the tree — the
  holder-scope exclusion on real conductors; its `next_action` carries no leftover note (the
  feasibility run's "concurrent portfolio changes … preserved" noise is gone). All 18 checkpoints touch
  only their own feature's paths; `devlog.md` / `PROJECT.md` only in the three `done` commits.
- **Verdict:** all three `done` / `passed`; integrated tree `overall_pass=true` (unit 48/48),
  preflight READY, drift `OK=75 FAIL=0`; every launched process gone. Evidence copied out of the
  gitignored `.pipeline/portfolio/` to the session scratchpad.
- **Findings:** (1) the per-feature log is overwritten on re-launch (`Start-Process` redirect) — the
  Claude conductor's first, exit-5 trace survives only as the dispatcher's "exited 5" line; (2) the
  Claude conductor's stdout narration also lands CLIXML-wrapped in `<id>.err.log` (cosmetic); (3)
  `claude -p` printed "Ignoring 35 permissions.allow entries … this workspace has not been trusted" —
  a lead (unconfirmed) for the feasibility run's "PowerShell held for approval" item; trusting the
  workspace is the owner's call; (4) the liveness gap (holder dead mid-tree + skip → `run` polls to
  `-MaxMinutes`) was not exercised and stays open.
- **Afterwards (owner, multiple choice):** branch kept, `auto-python-dev` back on `main`; all four
  follow-ups taken template-first as `f0fb8cc` and vendored ×4 (python `897d28b`, nodejs `0a75891`,
  polyglot `b53fc2e`, unity `ca49260` — Unity's `process.md` mirrored by hand): `plan.lock_stuck` (a
  holder whose own decision is skip) ends `run` with exit 2 naming it — smoke-tested on fake hosts
  (holder on a disabled host, a tree-stage feature waiting: exit 2 at once, where it used to poll);
  one log pair per launch (`<id>.<UTC stamp>.log`); `pwsh -OutputFormat Text` (reproduced: without it
  `Write-Host` is duplicated to stderr as CLIXML under redirection); `proposals/parallel-portfolio.md`
  removed by its own trigger, `process.md` keeps a summary of the deferred lane design and points at
  `1e2bf6f` for the full text. Self-test portfolio 14; drift `OK=75` ×3 and Unity `OK=48 FAIL=0
  EXC=16 WARN=11`; preflight READY ×4. Methodology principle 5 / §3.8 and the anchor `1e2bf6f` →
  `f0fb8cc`. Still open (not chosen): a manually started conductor on a feature the dispatcher also
  plans is not detected — the registry knows only its own launches, so `run` while a `/loop` drives a
  feature by hand could start a second conductor on it (the doctrine forbids two; `quiesce` or not
  running both is the guard today).

### 2026-10-17 — `codex app-server` spike passed; the impl-agent driver speaks it (template `324cae4`, vendored ×4).

Decision 8 of 2026-10-16. **Spike** (scratch repo, codex-cli 0.162.1): `codex app-server` over stdio —
`initialize` → `initialized` → `thread/start` {cwd, `sandbox=workspace-write`, `approvalPolicy=never`,
ephemeral} → `turn/start` {text input} → `turn/completed` `completed` in 9 s; one file written, zero
server requests, exit 0. The protocol shapes were read from `codex app-server generate-json-schema`
(the installed version) and Context7 (`/openai/codex`). **Driver:** `--protocol auto|app-server|mcp`
(auto by the command); waits for the `turn/completed` of its own thread + turn (advisor-flagged: a
sub-agent's thread can complete first, and the spike's wait loop also dropped early messages — the
driver records completions in the reader thread instead); server→client requests are answered with
each method's schema deny value (`decline` / `denied` / elicitation `decline`) or a JSON-RPC error and
logged `[request] UNEXPECTED`; the `userAgent` (CLI version) is logged because upstream marks the
protocol experimental. Job Object kill path, `--timeout`, log prefixes and the MCP path unchanged.
**Tests:** fake app-server cases (completed, failed, a failed sub-agent completion first, an approval
request's reply shape); the sub-agent case was first written so that a mutant accepting any
completion still passed — strengthened until the mutant fails. **Live:** `run-impl-agent.ps1` with
`impl_agent.cmd = "codex app-server"` on a scratch clone of `auto-python-dev` ran a real implement
turn: exit 0 in 43 s, only the Task Contract's two files + `_impl.md` (front matter complete), unit
22/22, no surviving node/codex process. **Docs:** `codex app-server` as the example in schema
descriptions, tool help, AGENTS/process/README/ADOPTION, codex.md/agy.md and the native implementer
"never call" lists; `contracts/impl-agent.md` v2 → v3 (Unity v3 → v4); the example config keeps `cmd`
empty. A sweep re-run over already-synced files double-applied one schema replacement (its new text
contained the old) — caught by the per-file report and restored by re-sync before commit. Drift `OK=75`
×3, Unity `OK=48 FAIL=0 EXC=16 WARN=11`; preflight READY ×4. **Not done (owner's call):** switching the
derivatives' seed-only `impl_agent.cmd` from `codex mcp-server`, and a pipeline-level feature on
`impl_backend=codex`. Noticed, not touched: `~/.codex/config.toml` carries
`features.experimental_use_rmcp_client`, which 0.162.1 ignores (it warns on every start).
**Afterwards (owner, multiple choice):** all four derivatives' `impl_agent.cmd` switched to
`codex app-server` (python `9f693e1`, nodejs `6279144`, polyglot `940b82a`, unity `53c78cc`;
preflight READY ×4); a pipeline-level reference run on `impl_backend=codex` approved for after the
owner accepts the Claude Code trust dialog in `auto-python-dev`. Owner then asked to bring the three
host CLIs to their latest versions: codex npm 0.162.1 → 0.163.0 (no process ran from that install;
regenerated schema — `initialize`/`thread/start`/`turn/start`/`turn/completed` unchanged — and a live
driver turn passed, 7 s); Claude Code 2.1.299 → 2.1.301 and `agy update` deferred by the owner,
because six Claude Code sessions and one interactive `agy` session were running on those binaries
(replacing an in-use Windows executable risks a failed or half-applied install under them).

### 2026-10-17 — host adapters aligned with the latest Claude Code / Codex / Antigravity (template `fe7f750`, vendored ×4).

The owner clarified "갱신" as: check each host's current usage and make the project run well on it
(not CLI updates — the codex npm update above stays as the audit baseline). Three parallel read-only
audits against current docs and the installed CLIs, then template-first fixes:
- **Claude Code (two real defects, both reproduced by the audit):** (1) command arguments — `$N` is
  0-based now (`$0` = first; an unmatched `$1` stays literal), so `/new-feature <id> "<goal>"` took
  the goal as the id and `/auto-dev`'s id survived only by inference; every `$1` in
  `.claude/commands/*` → `$0` (live-checked: `claude -p '/new-feature argcheck_001 "…"'` on a scratch
  clone scaffolded the right id and title). (2) Since 2.1.257 `bypassPermissions` no longer takes
  effect from project/local settings — headless steps ran in Manual mode and denied PowerShell (the
  feasibility run's "held for approval"); owner chose "always pass the flag": `orchestrate.ps1`
  passes `--permission-mode bypassPermissions` (deny rules still apply — audited) and runs `claude`
  inside the repository root. Loop endings: `ScheduleWakeup stop:true` (otherwise a ~20-minute
  fallback wakeup); a fixed-interval loop is a scheduled task to cancel. Agent frontmatter, settings
  rule syntax and `/loop` usage confirmed valid. Watch item: `--bare` is announced as a future `-p`
  default (it would drop commands/agents/CLAUDE.md).
- **Codex 0.163.0 (nothing broken):** spawn tools are multi-agent v2, selected per model; v2
  `wait_agent` returns no content — wait for the role's `FINAL_ANSWER`; `codex exec` has no `-a`
  (`-s danger-full-access` stays the only flag); the app-server driver path re-checked. Open: whether
  `codex exec` runs turns on the shared local daemon — if so, `portfolio.ps1 stop` (registry PID)
  may not end the turn, and the shared daemon is off-limits to kill. Optional and not taken:
  `task_name` in the dispatch spawn, `allow_implicit_invocation: false` for the conductor skills.
- **Antigravity 1.4.0 (latest; nothing broken):** `multi_replace_file_content` was never a host tool
  — dropped from the four static allowlists (unknown names can hang a subagent) and the test pin;
  every stage step invokes a **new** subagent (the host's tool text nudges toward messaging an
  existing one); `Model` is an optional invoke argument (omitted = `inherit`); the `define_subagent`
  fallback grants every role a shell and lacks the retired search tools; headless soft-denies refused
  tools and still exits 0 — the dispatcher's agy command adds `--output-format json`; `--mode auto`
  is Windows-unavailable (not an account limit); hooks schema, `AGENTS.md` and `/goal` documented in
  `agy.md`. The audit agent ran `agy update` (already latest) and one `agy -p "/permissions"` (timed
  out) against instructions — no other session affected.
Drift `OK=75` ×3, Unity `OK=48 FAIL=0 EXC=16 WARN=11`; preflight READY ×4; dispatch / portfolio /
driver self-tests green. Derivatives: python `43665e3`, nodejs `36ce5b6`, polyglot `fde20d8`, unity
`07cc90c` (Unity's `auto-dev.md` / `process.md` / `ADOPTION.md` / F9 schema mirrored by hand).
Methodology anchor `324cae4` → `fe7f750` (no effect on its text).

### 2026-10-17 — `impl_backend=codex` pipeline-level reference (`auto-python-dev`, branch `e2e-impl-codex`).

Owner: "남은 일 바로 진행 GO" (recorded as the PLAN approval). `ic_extend_001` (`WindowCounter.extend`)
scaffolded by hand with no per-feature `impl_backend`, so the config default `codex` + `impl_agent.cmd
= "codex app-server"` applied; driven headless by `orchestrate.ps1` — the first run with its new
`--permission-mode bypassPermissions`. Plan → spec → tasks → resource (clean-skip) → implement →
verify → done in 6 steps, 18:43–19:01 UTC. The implementer subagent ran `run-impl-agent.ps1` through
PowerShell (no denial — the bypass fix holds); the driver logged userAgent 0.163.0 and a completed turn
in 99.7 s with no server request; the implement checkpoint `5e28a80` holds only
`window_counter.py`, the new test file, `_impl.md` (front matter complete, AC-1..8 claimed) and the
state; reviewer PASS (`0861344`), `overall_pass=true`, unit 27/27; re-checked independently (clean →
runners → summarize, preflight READY, `check-scope` 0 hits). Branch kept as the reference; checkout
back to `main`. Not seen: the "codex exec on a shared daemon" question (this path uses `app-server`
over stdio, not `exec`).

### 2026-10-17 — TODO 0 closed preventively: the role dispatch record (template `3511a0f`, vendored ×4).

Second look at the EGtoR "conductor does not wait for its subagent" report. The one EGtoR session the
first pass had not covered (`a46083a6`, 10-16 12:57–20:12Z, 11 background role dispatches over two
interleaved features) was replayed: every gate/transition of a stage ran after that role's completion
(notifications arrive as `queued_command` attachments mid-turn — the first parse missed them and
showed false positives); everything the conductor did while a role ran belonged to the other feature.
Still not reproduced, and no real Codex conductor run is on record in EGtoR. The owner asked instead
whether it *could* happen; it can, on every host: (1) Codex v2 `wait_agent` returns no content and
wakes early — EGtoR's `codex.md` (anchor `dd8a893`) predates the `FINAL_ANSWER` re-wait of `fe7f750`;
(2) a Claude background `Agent` plus a `/loop` fallback wakeup (~20 min; EGtoR roles ran 15–16 min, a
Codex turn up to 3600 s) re-enters a step whose `state.json` still reads `pending` — nothing recorded
a role in flight (interactive EGtoR dispatches were all background, headless `claude -p` ones all
foreground); (3) a second conductor on the same feature passes the feature-owned tree lock; (4) the
reviewer's undefined "stale" let it re-run the conductor's verify sequence; (5) an interactive `agy`
subagent soft-denied into doing nothing invites the conductor to do it itself — and "the conductor does
not produce the role's artifact" was written for resource/implement only. Owner decision (widget): fix
all four proposed items. Landed: `state-step.py dispatch start|end|status` (record
`.pipeline/portfolio/dispatch/<id>.json`, every mode; `stop-check kind=role-in-flight` as a wait;
second start refused unless the same `AUTODEV_CONDUCTOR_PID` or `--force`; `end` never removes another
live conductor's record; any `transition` and `reconcile --apply` clear it; stale = pid gone, or no pid
and older than `impl_agent.timeout` + 3600 s; inert without a record — advisor's point, so adopters can
take the tool before the prose); `portfolio.py` waits on it and never counts it as a stall;
`orchestrate.ps1` sets the pid, exits 5, clears its own leaked record after a step; the five conductor
documents gained dispatch-then-wait and "never a role's artifact, at any stage"; `process.md` "Role
dispatch"; `reviewer.md` reuses the conductor's summary when the run was stated and `generated_at_utc`
is not older than the newest checkpoint. Self-tests state-step 42 (+7), portfolio 15 (+1); 13 mutants
all killed; `orchestrate.ps1` exercised with a fake `claude` (own leaked record cleared each step, a
foreign live record → exit 5). Derivatives python `7ddf39e`, nodejs `530b57f`, polyglot `8b4634f`,
unity `39d16e7`; drift unchanged (75/75/75 green, unity `OK=48 EXC=16 WARN=11`), preflight READY ×3
(unity: mcp). Not exercised: a live conductor run that dispatches through the record — the next
reference run on any host is its first use. `ai-dev-methodology.md` §3.2 gained the rule; anchor
`fe7f750` → `3511a0f`.
Follow-up `7c8df14` (advisor review): a record without a pid (interactive sessions, ~2 h TTL) now names
the way out in the `role-in-flight` reason (`dispatch end <id>` when the dispatching session is gone);
`orchestrate.ps1` matches its leaked record by `AUTODEV_CONDUCTOR_PID`, not `$PID` (re-tested with a
parent-set pid). Derivatives python `1e65b7e`, nodejs `8f4a98c`, polyglot `4b178b4`, unity `98d214f`.
Observed, not changed: no repo's `.claude/settings.json` allows `python tools/state-step.py` (nor
`check-gate`/`check-scope`), so an interactive non-bypass conductor is prompted for every stage-tool call
— `dispatch` included; headless runs pass the bypass flag.

### 2026-10-17 — fast mode re-reviewed and written up as a proposal (template `docs/ai-dev/proposals/fast-mode.md`).

The owner asked for a "fast mode" — fewer strict reviews, verifications, device observations,
subagent waits and advisor calls — designed, not implemented. A first draft built on eight adopter
session logs ranked the levers wrong; the re-review measured EGtoR's 184 feature `state.json`
histories (2,156 transitions) and re-counted the sessions' `AskUserQuestion` calls per call. What the
data said: the roles' and conductor's own work is **9 %** of a feature's lead time (759 h of 8,785 h);
46 % is queueing behind other features and 36 % is pausing while the loop works elsewhere; the loop
was working 32 % of the calendar (56 % in the last six weeks) with 3–4 features open; a finished
feature costs 12 steps / 4.8 own-step hours (28 min per step; `verify` median 25 min, p90 74 min;
EGtoR `validation`+`unit` 4.5 min, `integration` the long pole and 2 h only on the WAN fallback). Of
52 h of human waits in 83 widget calls, deploy/operations questions asked in the same session were
19.3 h and "which feature next" 11.4 h — neither a pipeline stage; the "soft" design decisions were
32 calls but 4.8 h, and MyLifeDigitalTwin's `CLAUDE.md` carries the owner's 2026-10-15 instruction
to ask such decisions with options. Little's law (WIP × work ÷ utilization ≈ 4 × 4.8 h ÷ 0.56 ≈ 34 h)
matches the measured lead times and ranks the levers: utilization (run unattended) first, work per
feature second, WIP third. The proposal therefore has three tiers — Tier 0 never-block defaults
(decision ledger `DECISIONS-PENDING.md` + `/decisions`, backlog-order next-work via the existing
`portfolio.py plan`, `done` without confirmation, a release ledger outside the loop, `max_parallel`
as an activation cap, no mid-loop housekeeping questions); Tier 1 the `fast` profile
(approval-by-request with a planner `DEVIATION` field, recommended defaults on an `ASSUMPTIONS.md`
record scoped to pipeline roles, `[manual]` ACs deferred to a `/qa-batch` with `QA-PENDING.md`,
`config.verify.task_require` quick gates per task via the existing `summarize-loop.py --require` with
the full gate at the DoD, a gate-failure ladder, computed escalation to `strict` on
`config.strict_paths` / repeated failure, profile in `config.profile` + a PLAN.md `- Profile:` line
read by `check-gate`, no state-schema change); Tier 2 deferred (doc-stage compression, risk-triggered
review). Dropped: preflight caching, multi-stage headless steps, advisor limits. Six owner decisions
are listed in the proposal's §9 (Tier 0 for every profile; re-scoping the ask-with-options rule;
approval-by-request; `done` with pending QA; task gates `validation,unit`; EGtoR's portfolio
adoption in its sync guidance). Measurement scripts: `proposals/fast-mode/measure/` (read-only,
stdlib). Nothing is in force; the proposal is template-only in the manifest.

### 2026-10-17 — fast mode Phase 0 (Tier 0) implemented template-first (`4896645` + `d5caa79`), vendored ×4, E2E reference.

The owner started the implementation with the six proposal decisions left blank, defined as "take the
recommended value" — all six are yes (recorded in the proposal §9; only #1 and #6 act in Phase 0).
Scope was Phase 0 only. **Built:** the decision ledger — `tools/decisions.py` (+ test, 8 cases, run hard
by preflight) keeps one open entry per feature in `docs/ai-dev/features/<id>/decisions.json`
(`add` / `resolve` by the conductor and `/new-feature`, `answer` by the owner's new `/decisions`
command and its Codex/agy skill, `list` / `render` of the `DECISIONS-PENDING.md` index); the release
ledger `RELEASES.md` (a row at every `done`, under the lock — `state-step.py commit-list` now expects it,
state-step test 42 → 43); `max_parallel` as the WIP activation cap in `portfolio.py plan` (portfolio
test 15 → 16); "The loop never asks" on every host (`auto-dev.md`, `loop.md`, `codex.md`, `agy.md`, the
shared skill, `process.md` "Decision ledger (the loop never asks)", `conventions.md` §3) and the roles'
`OPTIONS:` / `RECOMMENDED:` return fields. Drift baseline moved to `OK=79` (python / nodejs / polyglot)
and `OK=52 EXC=16 WARN=11` (unity) — four newly compared paths, FAIL=0 throughout.

**Departures from the proposal's §5, and why** (recorded in the proposal): (1) a project-level ledger
written by every pausing conductor would be an unlocked shared file under concurrent doc stages — the
EGtoR backlog-Stage-column trap again — so entries live in each feature's folder (its checkpoint
commits them; `path_owner` keeps other features' entries out) and the project file is an index only
`/decisions` writes; (2) §5 said `state-step.py` stays unchanged, but the release row would otherwise
be a leftover at `done`; (3) D0-5 read literally (at most N past `plan`) contradicted D0-2 and the
planned E2E — a feature paused on a human would hold the only slot at `max_parallel: 1` and idle the
loop — so gated / paused / stalled / budget / host-unavailable features hold no slot and the cap is a
wait; (4) the conductor must not invent a role's options, hence the new role fields; (5) `/new-feature`
writes the `plan` entry because the dispatcher never launches an unapproved plan. Rejected on the way: a
ledger mutex with its own commits (more machinery than per-feature files); `/decisions` writing SPEC
or DESIGN rows (role work — the answer travels in the next dispatch message instead).

**Defect found while preparing the E2E** (`d5caa79`, vendored ×4): `portfolio.py`'s backlog rank
matched only a backticked id, while `/new-feature` writes the id cell bare — the dispatcher had been
ordering by id, so "next work is the backlog order" did not hold. Regression case added.

**E2E reference** — `auto-python-dev` branch `e2e-fast-phase0` (kept; `config.portfolio` tree-lock,
`max_parallel: 1`, `impl_backend=claude`), 2026-10-17 05:20–05:42 UTC: `/new-feature` ×2 (each wrote its
plan entry), `/decisions … approved` ×2; `portfolio.ps1 run` launched only `fz_reset_001`
(`fz_is_empty_001`: `activation-cap`); its planner escalated the owner-reserved `reset()` return type at
`spec` with two options and no recommendation → D2 in checkpoint `3b62782`, no question asked,
`orchestrate.ps1` HUMAN_GATE; the dispatcher then ran `fz_is_empty_001` plan → done (`ea7647a`: backlog
row, devlog, RELEASES row) and exited 2 naming D2. `/decisions fz_reset_001 1` committed only the ledger
and the index (`277c842`) and set `resume`; the second run resumed the feature, the planner recorded the
answer in SPEC (OD-1 ← D2, `a5f896e`), done at `39e2c2b`, exit 0. Re-checked by hand: `overall_pass=true`,
unit 37/37, preflight READY, drift `OK=79 FAIL=0`, no live conductor, no dispatch record. The owner's
answers were simulated by the operator session. Side observations: a headless `/new-feature` session
rewrote `PROJECT.md` from CRLF to LF (content change one row; host editing behaviour, not a pipeline
rule); the headless conductor ran the spec planner in the background and waited for it under the
dispatch record. `DECISIONS-PENDING.md` is refreshed only by `/decisions`, so between owner sessions it
can lag the per-feature files — `/decisions` and `portfolio.py status` are the live views.

**Follow-up after review** (`a5b02ab`, vendored ×4): at `max_parallel` ≥ 2 a plan step already running
did not count toward the activation cap, so it and another approved plan could both leave `plan` past
it — the E2E at `max_parallel: 1` could not show it (the global limit masked it; the E2E predates the fix
and its behaviour is unchanged by it). Regression case added (fails on the old count); `test-decisions.py`
now runs its CLI case with `sys.executable` (preflight runs it under `$PythonPath`). Re-checked after the
vendor: drift `OK=79` ×3 / unity `OK=52 EXC=16 WARN=11`, FAIL=0; preflight READY ×3 (+ python with
`-ImplBackendOverride agy-native`), unity "READY only for an 'mcp' backend run" (no `UNITY_PATH`).

### 2026-10-17 — fast mode Phase 1 (the `fast` profile: F1 · F2 · F3 + F7) implemented template-first (`057464a`), vendored ×4, E2E reference.

On the owner's "진행". **Built:** profiles — `config.profile` (schema; Unity's F9 variant by hand) and a
PLAN.md `- Profile:` line (scaffold placeholder, `/new-feature --profile`), resolved by `check-gate`
into `profile` / `profile_source` on every stage, plus `manual_ac_ids` at spec/tasks (check-gate test
17 → 18); F1 approval by request (`/new-feature --profile fast` writes the approval line, no plan
ledger entry, `human_gate=false`; the plan step's planner returns `DEVIATION`, the fast plan gate needs
`none`); F2 `_TEMPLATE/ASSUMPTIONS.md` written by planner/architect for non-hard-gate decisions, checked
by the reviewer at the DoD, rejected through `/decisions <id> reject A-n` (`decisions.py reject` → an
answered `assumption` entry + the rework feature to register); F3 `AC-n [manual]` deferrable under
`fast`, `decisions.py qa-add` at done (fast only) into the seed `QA-PENDING.md` (now in `commit-list`'s
done outputs), `/qa-batch` + skill (`qa-record`: SPEC annotation, `qa` entry, bug feature on fail),
`archive-features.py` holding features with pending QA and reading `ASSUMPTIONS.md` for promotion
(archive 32 → 34). decisions 8 → 10. Drift `OK=82` ×3 / unity `OK=55` — three newly compared paths.

**Review before vendoring caught:** the shared Codex/agy `new-feature` skill hard-coded the strict gate
(`human_gate=true`, "do not approve") — made profile-conditional; the SPEC scaffold's `[manual]` hint
sat on its own AC-2 line, so a planner keeping the hint would have deferred a test-verifiable AC —
moved to an id-free blockquote (and both readers skip blockquotes; a test pins the scaffold yields no
manual AC); `/decisions` lacked Write/Edit for registering a rework feature; `reject` now refuses while a
role is in flight and `qa-add` is a no-op under `strict`.

**E2E reference** — `auto-python-dev` branch `e2e-fast-phase1` (kept), 2026-10-17 06:30–06:58 UTC: one
fast feature `fq_describe_001` created by request (`profile_source=PLAN.md`), planner `DEVIATION: none` +
A-1 (output wording) in its plan checkpoint `b380f01`, `AC-8 [manual]`, review "deferred to the QA batch"
and A-1 checked against the goal, `done` at `3284741` with the `QA-PENDING.md` row; `/qa-batch … AC-8
pass` committed three paths (`dfe5c1f`); `/decisions … reject A-1` (`273dec7`) and the rework feature
`fq_describe_001_rework_a1` registered fast (`03c2718`) and taken to `done` by the dispatcher
(`d85478a`, the owner's sentence wording). Re-checked: `overall_pass=true`, unit 27/27, preflight READY,
drift `OK=82 FAIL=0`, no live conductor. Owner answers simulated by the operator session.

**Two defects the E2E surfaced** (fixed template-first, vendored ×4, cherry-picked onto the branch):
(1) `315c0c6` — the fast-profile table reader and `reject`'s cell rewrite split on the planner's
escaped `\|`, so `reject` overwrote "How to reverse" instead of "Status" and returned a truncated
rework goal (the registering session noticed and rewrote the goal); the damaged row was restored from
`273dec7^` in `258685b`. (2) `faba067` — the QA self-test seeded itself from the repository's live
`QA-PENDING.md`; once the rework feature left a pending row, preflight read NOT READY — which at
verify is a tamper-gate pause. Both have regression cases that fail on the old code. A wrong hash
typed into four vendor messages (`3e1f0a4` for `315c0c6`) was corrected by message-only amend before
anything else touched them (local, unpushed).

**Review after the E2E** (`fba670e`, vendored ×4): the DEVIATION branch, which the E2E never reached,
was broken — under `fast` the approval line reads approved from birth, and both `portfolio.py`'s
`plan_approved` (it overrode the human-gate skip) and the conductor's step-2 re-evaluation ("re-read
the approval line") would have taken it for the owner's answer and bypassed the pause. Now
`plan_approved` counts only under `strict` (a fast pause re-dispatches on `/decisions`' `resume`) and the
latest `plan` ledger entry is the fast plan gate's human input (open → stop, accept → pass, revise →
re-dispatch the planner, hold → stay). Regression case (fails on the old code); portfolio 16 → 17.
Unit-tested only — no live DEVIATION run.

### 2026-10-17 — fast mode Phase 2: the batch gate (F4 redirected by the owner), F5, F6, `/pipeline-settings` (template `a5507ef` + `7bb67ab`), vendored ×4, E2E reference.

On "이어서 진행". Mid-implementation the owner added three requirements — the full gate after every
implementation step is what slows real use; gather several features and run them together; a command
to set mode, subagents, parallelism and gate handling — and asked for decisions as multiple choice from
now on (memory updated). Eight multiple-choice decisions, all the recommended option (proposal §9,
Phase 2 table): batch only the post-implementation full gate; due at 3 pending or idle; one clean retry
then one fix feature, a second red batch stops; RELEASES `gate-pending` → `ready`; `strict_paths`
default auth/payment/migrations/security; a pre-existing defect becomes a bug feature the feature waits
on; the tamper gate unchanged; `/pipeline-settings`, refused while live.

**Built:** `check-gate` `profile_effective` / `escalations` (F6, monotonic) and `verify_plan` with the
`verify.gate_coverage` guard and the `pre-existing` class (20); `tools/batch-gate.py` (+ test 8, hard in
preflight) and the seed `GATE-PENDING.md`; the dispatcher runs a due batch before new tree-stage
launches and when idle, sweeps `_batch_gate` only when its process is gone, ends on `stuck` (18);
`decisions.py spawn` (mechanical registration, `--full-gate`) (11); `state-step --depends-add` with a
second-`pre-existing` loop guard and `GATE-PENDING.md` in the done outputs (44); archive holds
gate-pending features (35); `tools/pipeline-settings.py` (+ test 6, not in preflight) with
`/pipeline-settings` (multiple-choice offer without arguments) and `/gate-batch`; schema `verify.*` /
`strict_paths`. Drift `OK=90` ×3 / unity `OK=63` (eight newly compared paths).

**Review before vendoring caught** two holes on the batch gate's failure path: the fix feature, itself
`fast`, would have verified on the quick set its failure lies outside of (it now escalates through a
PLAN `- Escalate:` line written by `spawn --full-gate` and its GATE-PENDING `failed →` row, and credits
the batch at `done`); and F5(c) could spawn bug features forever (a second `pre-existing` pause is
refused → a `review` entry). It also asked to align the wording that said "omit `--require`" (reviewer,
final-verify, AGENTS, process.md), to run the batch gate in the background from `/loop` (10-minute
foreground cap), and to warn on a `mode=` change about in-flight features without a PLAN Profile line.
Kept out: a preflight cache (the owner's "gate" was the full gate; a cache in gitignored `.pipeline/`
would be forgeable) — preflight measured at ~70 s per verify, a candidate for later.

**E2E reference** — `auto-python-dev` branch `e2e-fast-phase2` (kept, 44 commits), settings applied
through `/pipeline-settings` (preset `solo-fast`, then `task-gate=validation batch=2 impl=claude`):
two fast features done on the quick gate → the batch fired at 2 → PASS `f58be91`, RELEASES `ready`;
`fb_redact_001` (`app/src/security/`) escalated and took its own full gate; an operator-injected `rate()`
defect (`ac01f9d`) let `fb_span_001` through its quick gate (its reviewer proved the defect pre-existing
but demoted the feature for a real AC-3/FR-2 contradiction first — CLASSIFY is single-valued), the
idle batch went red on both attempts → FAIL `53f123e` → `batch_fix_20261017_1` (escalated, full gate,
unit 52/52) → `done` with the credit `64118e6`. The previous session ended while the fix feature's
verify ran; the next dispatcher run re-launched the dead lock holder first, as designed. Re-checked:
`overall_pass=true` (full gate), unit 52/52, preflight READY, drift `OK=90 FAIL=0`. Found and fixed
template-first: a demotion note the conductor had already tagged was tagged twice (`7bb67ab`).
Side observation: `test-mcp-impl-driver.py` fails only when run as `python -X utf8` (tasklist's Korean
cp949 message cannot be decoded by the reader thread → `stdout=None`); preflight runs it without the
flag and passes — pre-existing, invocation-specific.

### 2026-10-17 — fast mode Tier 2 (D compressed doc stages, E risk-triggered review) under `fast` (template `bb9d543`), vendored ×4, E2E reference; methodology updated.

The owner said Phase 3 runs on their own after the EGtoR sync ("필요시 요청하겠다"), then asked for Tier 2 and
the methodology update without waiting for that measurement. Four multiple-choice decisions, all the
recommended option (proposal §9, Tier 2 table): both D and E; D keeps the existing documents (one
architect run, the doc gates chained in one step — no lite BRIEF, no new gate rules or scaffold); E calls
the reviewer only on triggers and always at the last task; `fast` only.

**Built:** `check-gate` `tier2` (effective fast only, `config.fast_options`) and `verify.review_kind` (a
mechanical review stands only for a non-last fast task) (21); `tools/quick-review.py` (+ test 4, hard in
preflight) — green summary covering `this_verify`, check-scope clean, the `_impl.md` claims, each covered
AC id in a test the task changed → a `reviewer: mechanical` PASS record, any trigger → the reviewer; it and
`batch-gate.py` added to check-scope's verdict producers; `codex-dispatch` `compressed_doc_stages` /
`quick_review` (25); schema `fast_options`; `/pipeline-settings` knobs `compress-docs` / `risk-review`.
Prose: `auto-dev.md` Tier 2 + the one-step exception, the architect's compressed run, AC-tagged tests,
the reviewer's triggered and DoD-wide review, `process.md` "Compressed doc stages" / "Risk-triggered
review", `loop.md`, `codex.md` / `agy.md` / the skill. Drift `OK=92` ×3 / unity `OK=65`.

**E2E reference** — `auto-python-dev` branch `e2e-fast-tier2` (kept): `ft_pair_001` (fast, two tasks, no
shared resource), 21:42–22:12 local: the compressed plan step (one architect run → SPEC, DESIGN, TASKS,
two contracts, RESOURCES clean-skip; three transitions in one step, checkpoint `d1abf90`, ~10 min), the
resource step with no role run (`032e85b`), t01 on the mechanical review (`187124f`, ~2 min, no reviewer),
t02 with the reviewer over both checkpoints (`28a935d`). Re-checked `overall_pass=true`, unit 28/28,
preflight READY, drift `OK=92 FAIL=0`. No defect surfaced.

**Methodology** (`ai-dev-methodology.md`, Korean): principle 9 "the loop never asks" and the fast-mode
nuance of principle 8; §3.1 plan gate (ledger / approval by request), §3.2 routing exception, §3.3 the
batch narrowing and the fast DoD exception, §3.6 rows for the decision and release ledgers, a new §3.9
"빠른 모드" (Tier 0, the fast profile, the batch gate, F5/F6, Tier 2, `/pipeline-settings`), §4 and §6
rows; alignment anchor `3511a0f` → `bb9d543`.

### 2026-10-17 — SaltParty discontinued; dropped from the live adopters.

The owner: "SaltParty는 개발중단되었다. 앞으로 신경쓰지마." Its last sync was `auto-unity-dev` `8aa78f3`
(2026-07-07, its commit `5ed5614` — the mcp test results had already gone hook-only there, which the
root `CLAUDE.md` still listed as an open decision). Removed from `CLAUDE.md` "Live adopters" (one line
records the discontinuation) and from the fast-mode proposal's adopter rollout; `auto-unity-dev` stays a
maintained derivative. Earlier entries that mention SaltParty are history and stay as written.

### 2026-10-17 — settings: backend, agent and Unity knobs; `/new-feature --backend` (template `844c7cb`), vendored ×4.

Asked whether the settings command can pick the driver / backend (codex, agy, claude): it could set the
project default (`impl=`) only. The owner took all three proposed additions: `/pipeline-settings
agent-cmd` / `agent-timeout` (`impl_agent.cmd` / `timeout` — warns on an unwired agent under `impl=codex`
/ `claude` and on the dead `codex mcp-server`) and `unity-backend` (accepted only where
`tools/run-unity-tests.ps1` exists: the template schema declares `unity_backend` for superset parity, so
schema presence cannot tell a Unity stack); `impl=` now names the unfinished features without their own
`state.impl_backend` that change host; `/new-feature --backend <impl_backend>` writes the feature's own
transport (owner by host under `fast`; the report says which host runs it and warns about a disabled
host or an empty agent command) — Unity's command already took a per-feature `cli`/`mcp` token and said
"`impl_backend` is not taken here", now replaced. The shared `new-feature` skill accepts `--backend` and
its stale `$1` became `$0`. Settings self-test 6 → 10, built so every derivative gets the same result; the live run surfaced a Phase 2 defect —
"batch has no effect under mode strict" printed on every set under the default strict mode (the default batch
size counted as set) — fixed in `793d4d6` (warns only when batch is set; the new case fails on the old code).
Drift `OK=92` ×3 / unity `OK=65`, preflight READY ×4, the settings test green ×4. Live: a headless
`/new-feature lb_probe_001 … --profile fast --backend codex-native` on a scratch clone of
`auto-python-dev` wrote `impl_backend=codex-native`, `owner=codex`, `human_gate=false` (checkpoint `e4b2a88` in the
clone), its report named the Codex host and the dispatcher, and `portfolio.py status` (after `parallel=1`) routed it
to host `codex`; the settings CLI there printed the `codex mcp-server` warning and refused `unity-backend`. The two adopter
sync prompts handed out the same day pin polyglot `c6f7ebc` and do not carry this.

### 2026-10-18 — model and effort settings for every host and role (template `ac23147`, `8575bba`, `47bb1ef`, `f456f90`), vendored ×4.

Asked whether host settings can carry model and effort, the owner took all four options offered: the
conductors per host, Claude role effort, the external impl-agent, and Codex / agy role models. The last
was built differently from the widget's wording (no manifest slot on the vendored role files): spawn-time
overrides from a new top-level `config.models`, kept out of `config.codex` / `config.agy` because agy
merges per key over codex. Four slices, each template-first, self-tested, vendored ×4 and verified live
before it was committed:

1. Claude — `effort.<role>` writes the role's `effort:` front matter line (every other key kept);
   `conductor.claude.*` → `orchestrate.ps1` passes `--model` / `--effort` as separate arguments
   (DRY-RUN checked; a live `claude -p --model sonnet --effort low` answered on claude-sonnet-5-5).
   Reviewer independence now resolves `inherit` through the conductor model (setting the conductor to the
   reviewer's model was a silent loss before); `CLAUDE_CODE_EFFORT_LEVEL` is warned about.
2. impl-agent — `agent-model` / `agent-effort` → `run-impl-agent.ps1` → `mcp_impl_driver.py --model /
   --effort`, app-server only (thread/start `model` + `config.model_reasoning_effort`, turn/start
   `effort`; the MCP path logs them as ignored, its tool's argument names unverified). A first live turn
   showed the turn-level effort is not echoed, so a no-turn probe confirmed thread/start's config is
   accepted and echoed; the second live turn (codex-cli 0.163.0, `gpt-6-astra`, low) logged
   `reasoningEffort: low` and completed.
3. Codex — `conductor.codex.*` → the dispatcher's default launch gets `-m` / `-c model_reasoning_effort`
   through a new `{model_args}` slot (shape-checked, never spliced raw; a custom host cmd without the slot
   is warned about); `role.codex.<role>.*` → codex-dispatch adds `model` / `reasoning_effort` to the spawn.
   Live: `codex exec -m gpt-6-astra -c model_reasoning_effort=low` ran at low and its `spawn_agent` with both
   overrides returned the child's answer.
4. agy — `conductor.agy.*` → `--model` / `--effort` in the dispatcher launch (live: accepted; an unknown id
   exits 1 with the model list). Per role, a live probe found `invoke_subagent` **does** take `Model`, as a
   tier enum `inherit|flash_lite|flash|pro` (a model id is rejected with a validation error, no hang;
   `Model="flash"` ran) — correcting this file's and `agy.md`'s "no Model argument". `role.agy.<role>.model`
   takes a tier; per-role effort does not exist and is refused.

Self-tests: settings 10 → 15, portfolio 18 → 19, dispatch 25 → 26, the driver test extended (fails on the old
driver). Drift `OK=92` ×3 / unity `OK=65`, preflight READY ×4 (also with `-ImplBackendOverride agy-native`).
Polyglot commits `c689621`, `6ead356`, `8d9ed70`, `9fde997`. Not live: an interactive `/loop` or a full dispatcher
run with these set (each consumer was exercised alone). The adopter sync prompts handed out on 2026-10-17 pin
polyglot `c6f7ebc` and carry none of this.

### 2026-10-18 — adopter sync prompts re-pinned to polyglot `f4fdcdf`.

Neither adopter sync had started (owner's choice in the widget), so the EGtoR and MyLifeDigitalTwin prompts
were regenerated at polyglot `f4fdcdf` (delta `dd8a893..f4fdcdf`: 28 commits, the same 78 files): section A
(anchor, delta, the optional two-pass split now ending at `f4fdcdf`) and section D gained the settings
themes (D-9 backend / agent / Unity knobs, D-10 model and effort); EGtoR's F gained the Korean
`orchestrate.ps1` / `new-feature.md` / `pipeline-settings.md` transplant items and the advice to leave
`config.models` unset at the sync; MyLifeDigitalTwin's F gained the same advice. The superseded `c6f7ebc`
pair is no longer to be run.

### 2026-10-18 — EGtoR's sync requests reviewed with the owner; ⑱–㉘ (except ㉕) fixed template-first, vendored ×4.

EGtoR synced to polyglot `c6f7ebc` (2026-10-17, `f4ee7433`) and filed requests ⑳–㉘ plus a re-measurement
(⑦-3 ⑧ ⑪ ⑬ resolved). Each item was checked against the template before anything changed: all nine were real,
and two were wider than filed — ㉑ also made the dispatcher skip a translated dependency pause as "paused"
forever once its prerequisite finished, and ㉒ concerned five self-tests that read the live `_TEMPLATE`
(four passed vacuously on a translated scaffold; `test-decisions` failed it — reproduced on an EGtoR-like
Korean scaffold: old FAIL, new PASS). ㉖ was a contradiction inside the template (owner_for and the schema vs
`auto-dev.md`, `process.md`, `implementer.md`, the preflight message and the settings warning). The owner chose
in two multiple-choice rounds: fix ㉑ ㉒+⑲ ⑳ ㉔, unify ㉖ on "the implementer runs the generators when no agent
is wired", add ⑱ and ㉗, design ㉘ (stage=done + status=closed, a closed prerequisite never releases a
dependent, owner-only `/decisions <id> close`) and ㉓ (feature-id globs); ㉕ and ⑮ wait for proposals.

Commits: template `92b41d9` (the `[depends→]` tag + `dependency_pause` / `unmet_depends`, self-tests under the
live gate_tokens, header-driven backlog row, case-insensitive strict paths, last decision line, sign-off
tokens), `63653f1` (the resource rule), `71457d5` (owner close, `dependency-closed`, archive / dispatcher
handling, schema `status=closed` + `closed_reason`, `config.portfolio.priority`, `/pipeline-settings
priority=`); vendored ×4 (polyglot `0b1239c`, `cf0c962`). Self-tests: check-gate 23, state-step 46, portfolio
22, decisions 14, archive 37, settings 16; drift `OK=92` ×3 / unity `OK=65`; preflight READY ×4. Both adopters
turned out synced at `c6f7ebc`, so their next-sync prompts were regenerated at polyglot `cf0c962`.

### 2026-10-18 — both adopters synced to polyglot `cf0c962`; EGtoR's ㉙ ㉚ ㉛ fixed (template `f2500a4`), vendored ×4.

MyLifeDigitalTwin (`0c7de7d`) and EGtoR (`1c45fe81` + `34935717`, a full re-review that moved its 45 engine
documents to the donor's language) synced to `cf0c962`. EGtoR re-measured ⑱ ⑲ ⑳ ㉑ ㉒ ㉓ ㉔ ㉖ ㉗ as resolved on its
data and reported three new defects, two of them introduced by this workspace's ⑱/㉘ round: ㉙ — "the last
decision line decides" read a `### 추가 사람 결정` sub-section's own decision bullet inside the approval section
and failed a done feature's plan gate (the ⑱ test had only covered two adjacent lines); ㉚ — `cmd_transition`
refuses every transition from stage=blocked, so the owner could not close its two terminal-blocked features;
㉛ — the history items' status enum lacked `closed`. The owner chose (multiple choice): the approval section's
own body via a new gate token `section_approval` (default "approval"), the last line there deciding, the first
decision line of the document when there is no such section; close allowed from a terminal block. Verified on a
copy of EGtoR's `account_rbac_permission_inventory` PLAN (approved, with and without the token). check-gate 24,
decisions 15, state-step 46; drift `OK=92` ×3 / unity `OK=65`; preflight READY ×4; polyglot `a2795fb`.

### 2026-10-18 — both adopters synced to polyglot `a2795fb`; EGtoR's ㉙ ㉚ ㉛ resolved on its data, new requests ㉜ ㉝.

MyLifeDigitalTwin (`94ee5b9`): 7 files from source, no conflict, default gate tokens; its plan-gate replay
(14 features × 4 stages, old vs new `check-gate.py`) was byte-identical; preflight READY, 13 self-tests, smoke
`overall_pass=true` (unit 469/469). (Its pasted prompt was cut at E.2, so the ×3-backend preflight was not run;
the delta is backend-independent.) EGtoR (`5c4928c8`): the tools byte-identical, the state schema already carried
the change, `gate_tokens.section_approval: ["방향성 승인"]` added by owner decision. Its replay over 247 features
found one unexpected change and stopped before committing: `cm_app_member_real_http_adapter` (done) kept its ⑱
re-approval in a `### 재승인 상정` sub-section, which the ㉙ rule excludes, so its plan gate went PASS→FAIL even
with the token; the owner carried the existing re-approval into the approval section's own body (one line, in
the sync commit). After that the only change was `account_rbac_permission_inventory` FAIL→PASS (㉙). ㉚ verified
on a scratch copy, then the owner closed `self_consumption_reward_exclusion` (dropped, `b42a7c25`) and
`cm_maker_article_content_type` (cancelled, `614a851f`); ㉛ checked against the closed states. The smoke verify was
skipped by the owner (free memory under its Android build bar). New requests: ㉝ (a re-approval in an
approval-section sub-section is not read — the ㉙ fix's own edge, again a real document shape the fixture missed)
and ㉜ (found earlier the same day as a local engine fix: `aggregate-tests.ps1` passed 202 Android JUnit paths on
argv, over Windows' ~32K command line, so unit read `ran=false`; EGtoR added `merge-junit.py --inputs-from` and
proposes it upstream — polyglot carries the same latent defect).

### 2026-10-18 — EGtoR's ㉜ ㉝ answered with the owner: ㉝ as a convention (template `317d845` + `ffc4bbd`, mirrored ×4), ㉜ in polyglot (`6167625` + `2f6eff6`).

The owner chose (multiple choice): ㉝ — keep the ㉙ rule and state the convention, no new heuristic (every change
to a document-reading rule so far produced the next regression: ⑱ → ㉙ → ㉝; a re-approval in a sub-section fails
closed, never a false pass; `/decisions` already records in the body). `process.md` (the gate-tokens paragraph) and
`planner.md` ("The human gate": the human's decision slot for a re-approval goes in the section's own body) in the
template, mirrored by hand into the four derivatives (Unity's long-line variant). The rejected alternative —
reading "a sub-section that holds only decision lines" — would have re-opened ㉙, whose sub-section held one.
㉜ — take EGtoR's interface as is: `merge-junit.py --inputs-from <list file>` (one path or glob per line, blanks
ignored, BOM accepted, merged after the positional inputs) and `aggregate-tests.ps1` writing the list into the logs
dir and removing it in a `finally` (EGtoR's removes it only on success). Polyglot-owned files (not in the template
manifest), so no vendoring. Reproduced first: 260 positional paths → `WinError 206`. test-merge-junit 8 cases
(+ the list file, + 260 files / >32K chars of paths); polyglot smoke `overall_pass=true`, no list file left; drift
`OK=92` ×3 / unity `OK=65`; preflight READY ×4. A review pass before any prompt went out fixed two slips:
the convention first said `/decisions` *appends* a re-approval — it overwrites the body's last decision line in
place (`ffc4bbd`); and test case 8's 80-char file names would pass MAX_PATH under a long session TEMP (a Claude
scratchpad ≈ 105 chars → ≈ 280-char paths) and block every verify's preflight — now short names and a file count
derived from the temp dir's length (`2f6eff6`; passed under the default and the scratchpad TEMP). Next adopter
anchor: polyglot `2f6eff6`. At EGtoR's sync both ㉜ files are both-changed: source's `aggregate-tests.ps1`, its
own `merge-junit.py` TRX adaptation kept.

### 2026-10-19 — both adopters synced to polyglot `2f6eff6`; EGtoR's ㉜ ㉝ resolved on its data.

The prompts opened with a truncation guard (the last line is an end marker; without it, change nothing) after
MyLifeDigitalTwin's previous paste was cut. MyLifeDigitalTwin (`dde37bc`): the 5 files from source, no conflict;
preflight READY ×3 backends — closing the gap left by the cut `a2795fb` prompt — `test-merge-junit` 8 cases, smoke
`overall_pass=true` (unit 469/469 merged through the list file, none left); it then brought its root docs current
(`bdaece3`). EGtoR (`525c8f8c`): all 5 files both-changed — the convention sentences adapted into its English docs
(「방향성 승인」 / `결정:`), source's `try/finally` block and docstring taken over its TRX adaptation, source's two
list-file cases added to its adapted test as cases 8 and 9 (9 cases; case 9 used 535 files), the ㉜ register entry
marked converged. ㉜ re-measured without the unit runner (owner: free memory 5.8 GB, under its 7 GB Android build
bar; it had first chosen to run it at 7.4 GB): a 36,552-char list of its 20 real result files, repeated, through
the aggregator's merge block → 9,223 cases as by argv, no list file left after a success or a forced failure. ㉝: the
convention present, last sync's PLAN carry consistent with it, plan gate ok. Preflight READY ×3. No sync pending.

### 2026-10-19 — EGtoR's open requests re-audited; ⑮ fixed (template `ea9964f`, vendored ×4).

Three read-only audits re-measured ⑨ ⑩ ⑫ ⑭ ⑮ ⑯ ⑰ ㉕ on template `ffc4bbd` and EGtoR's data (scratch repros under
the session scratchpad `audit_*`): all eight still reproduce, and one finding sits outside them — reconcile reads
several shapes as unfilled that check-gate passes (bold-paragraph ACs, `### AC-n` headers, `success = **true**`),
so a step can rewind, pass the gates, reach implement and rewind again with `iteration` reset and `[reconcile→]`
not counted: an unbounded rework loop (reproduced three times; EGtoR's four in-flight features hit none of the
shapes). The owner chose the order ⑮ → the rewind loop with ⑨ ⑩ ⑯ → ⑫ → ⑭ ⑰ ㉕ (one owner-approval channel) →
Phase 3. ⑮: the resource gate read the raw `ai_validation_report.json` of whatever run was last (EGtoR passed
`resource` twice on a previous verify's report; measured with the logs emptied, 38 of its resource verdicts flip)
and read only `success` (a report with `success:true` beside a failed check passed). Owner: the check-gate
freshness check, not a run stamp through the verdict engine. `resource` now reads the validate runner's stage
summary (shape-strict, stamped, deleted by the runner before it runs) and both `resource` and `verify` refuse a
summary older than the feature's last state change or — under the tree lock — the start of its tenure, which
also covers pause → another feature verifies → resume in portfolio mode; quick-review makes it a trigger; Unity's
mcp resource path now cleans and summarizes. The tests build their summaries with each repo's LOCAL engine
(Unity's NUnit flavor passed). E2E on python / polyglot clones: clean-logs → run-validation → check-gate resource
PASS, FAIL once the last change postdates the run. check-gate 25, quick-review 5; drift `OK=92` ×3 / unity
`OK=65`; preflight READY ×4. Not attributed yet: `batch-gate credit`.

### 2026-10-19 — the reconcile rewind loop closed; EGtoR's ⑨ ⑩ ⑯ fixed (template `e2711ff`, vendored ×4).

Owner choices (multiple choice): the loop guard plus ⑨ as an undecidable hold; reconcile reads what the gate reads;
the check-gate shape patches ⑩e, ⑯c, ⑩b and ⑩c with the italic-note bug; ⑩d as prose, ⑯a deferred. reconcile now holds
— a recoverable pause written once, `[reconcile-hold→<stage>]`, its `review` ledger entry by the conductor — instead
of a second rewind to the same stage or a rewind past a DESIGN.md whose headers match no trace token. Unlike the
demotion-loop guard it is not terminal: the owner fixes the artifact (or the tokens) and the next step runs on, or
chooses the rewind with `transition --outcome demote`. The readers moved into state-step.py and check-gate uses them:
one AC id (`AC-12`, prefixed `AC-A1`, sub-clauses `AC-6a` / `AC-7①` read as the parent — also in
`covers_acceptance`; the owner accepted losing sub-clause precision), one AC-row reader (bullets, table rows, bold
paragraphs, headers), the first trace section that holds rows, one placeholder test (a trailing italic note no
longer swallows a cell between two notes), one clean-skip record (+ `## <verdict_prefix> clean skip`, new token
`verdict_prefix`, default `Verdict:`; a header that merely mentions clean skip never counts — EGtoR has five such
"falsification" headers); `success = **true**` reads as recorded. check-gate's acceptance check also looks at bold and
header rows. The new tests fail on the old tools. Re-measured on EGtoR's 247 features (read-only, with
`verdict_prefix: "판정:"` assumed): every changed verdict is a recovery except one TASKS mapping on a feature that
uses only prefixed ids — invisible before, so the mapping passed vacuously; its RESULT was FAIL either way; the four
in-flight features reconcile as before. check-gate 26, state-step 48; drift `OK=92` ×3 / unity `OK=65`; preflight
READY ×4.

### 2026-10-19 — EGtoR's ⑫: no human gate left behind, and the owner's reopen (template `66cabdd`, vendored ×4).

The audit found ⑫ half-resolved — resuming and waiting for an observation were already expressible (the ledger and
`escalate --next-action`) — but a feature resumed from an escalation that then failed its gate or was demoted kept
`human_gate=true` (only `pass` and `rework` cleared it), so stop-check and the dispatcher stopped on a human with no
question. And the only way out of a terminal block was `close`: the standard options table said "the owner resets
the state by hand", and EGtoR's conductor did hand-write a `state.json` (`bf89de8a`). Owner choices: a fail inside the
budget and a demotion to any stage but `plan` clear the gate; a new owner-only `/decisions <id> reopen <stage>`
(`decisions.py reopen` → `transition --outcome reopen`, `[reopen→<stage>]`) ends a terminal block, refused anywhere
else, keeping the history so the demotion-loop guard still counts; the options table gained the reopen / close
answers and an outside-observation row. state-step 50, decisions 16; drift `OK=92` ×3 / unity `OK=65`; preflight
READY ×4.

### 2026-10-19 — EGtoR's ⑭ ⑰ ㉕: one owner-record channel, and the verdict's one owner exception (template `11fa348`, vendored ×4).

The owner chose all four recommended answers (the first widget was withdrawn for clarification and re-asked).
⑭: `commit-list` committed nothing a config pattern gated, so a build script the contract named was left
unstaged and EGtoR committed it separately — a reviewer who missed that SHA would see check-scope `clean`. Now a
path the contract names literally, whose every matching pattern is an annotated human-gate one, rides in the
checkpoint as `gated_committed` (still a T8 candidate). ⑰: a project file named in a runner command was a
deterministic T2 — now a candidate (scripts stay deterministic); and "unless a human approved" finally has a
record: `/decisions <id> approve <glob> --trigger T2|T8 --note <reason>`, honoured by check-scope as certainty
`approved` only when its commit precedes every checkpoint under review, never for T1/T5/T6/T7. ㉕ (a doctrine
change): `config.verify.known_env_failures` — owner rules with a required message regex, an answered ledger
entry and an expiry — are evaluated beside the verdict; `overall_pass` stays false, `env_accepted` lets
`check-gate verify` and the batch gate pass with RELEASES `env-accepted`, never `ready`; validation is never
coverable and each required suite must still pass tests. This replaces EGtoR's prose overrule of red verdicts
(an agent-applied exception). The Unity mirror needed its own suite name in one test (the verify plan's suite,
not `editmode`). check-gate 27, check-scope 17, state-step 51, decisions 17, batch-gate 9; drift `OK=92` ×3 /
unity `OK=65`; preflight READY ×4. With this, every EGtoR request is answered upstream except ⑯a (deferred).

### 2026-10-19 — both adopters synced to polyglot `38f81fe`; EGtoR's Docker rule in place; ㉞ fixed (template `f79bb8f`).

MyLifeDigitalTwin (`3153660`): 18 files from source, its reviewer `effort: high` kept; replay unchanged; smoke unit
469/469. EGtoR (`89ab7e3d`): 13 byte-identical, 5 engine documents by enrich, the config schema merged,
`verdict_prefix: "판정:"`; the replay over 248 features matched the forecast to the item. Then, with the owner: its
363 real integration failures were checked to carry `DockerUnavailableException` through the TRX→JUnit merge, the
acceptance answered in a ledger entry, one `known_env_failures` rule added (expires 2026-10-31), and its prose
overrule of red verdicts and its separate build-script commits removed (`03e24174`) — the first live use of the
owner-record channel. One regression surfaced: since ⑨, `test_local_scaffold_reads_as_unfilled` read a translated
`_TEMPLATE/DESIGN.md` under the English default tokens, so reconcile held instead of rewinding and the test failed
in every translated adopter (EGtoR patched it locally, request ㉞). Fixed template-first, test-only: the live
scaffold is judged under the live tokens; reproduced on a scratch copy of EGtoR's template + config (old FAIL, new
OK); vendored ×4 (polyglot `6ffce58`), drift and preflight green. Lesson, again: a reader rule must be run against a
translated scaffold, not only the English one.

#
### 2026-10-19 — Verdict hardening, attributed verification and product scenarios

Owner requested the review findings be addressed in order. Template `e383d76` fixes
case-insensitive drift/sync comparisons, mixed unknown required suites silently
narrowing the gate, and falsey malformed validation checks becoming an empty list.
`361148c` binds code-feature verify/mechanical review/batch credit to a cleaner-created
run/feature/source context; credit refuses late pending rows, changed sources and
another run's summary. `0a31b54` carries normal and failure/recovery scenarios from
SPEC through DESIGN to the final review, separating regression from product acceptance.
All four derivatives received the changes in their own histories. Methodology §3.3
was updated for these process changes; the previous full-comparison anchor is retained.
Regression tests and derivative preflights passed; Python/Node/polyglot examples
produced overall_pass=true. Unity's NUnit/tooling checks passed; Unity execution was
not run because UNITY_PATH is unset. Root pre-existing last_cc_sess was untouched.

## Open items (as recorded 2026-06-17 → 2026-10-16)

**F9 — config-shape pass DONE** (Unity now carries the full `config/pipeline.config.json`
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

## 2026-10-19 — Python starter adoption and sample E2E

Added `auto-python-starter/` as a sixth independent repository, adopted from `auto-python-dev` anchor `1206a16cf3a8638b6acadd80a43c73e82a4eff47`. Excluded the donor application and feature history; recorded adaptations in the starter UPSTREAM ledger. Bootstrap commit: `5b11c66`.

Developed `sample_task_list_001` through the native fast pipeline with isolated planner, architect, implementer and fresh reviewer roles. The in-memory task list and directly runnable demo cover normal use and invalid-input recovery. Final state: done/passed; preflight READY; validation passed; unit 10/10; authoritative overall_pass=true with matching feature and source context. Final checkpoint: `e1ccab8`. No pending QA or reduced batch gate. Root inventory and ignore rules include the starter.

## 2026-10-19 — Polyglot starter and real Python/Node acceptance

Added `auto-polyglot-starter/` as a seventh independent repository, adopted from the polyglot derivative with Python and Node.js enabled and validation/unit/integration all required. Donor examples/history were excluded; UPSTREAM records anchor `b89d1f9` and intentional project wiring. Bootstrap: `b75bc67`.

Initial real Node smoke exposed a merger bug: direct testcase children of testsuites disappeared, allowing another language's passing tests to mask Node results. Fixed the polyglot-owned merger in donor commit `b89d1f9` before adoption: direct/nested cases survive once, and missing/malformed/empty/unmatched reports contribute synthetic failures. All 13 merger regressions and the donor's existing smoke passed. The template has no merger; no shared skeleton was changed.

`sample_polyglot_sum_001` completed through isolated planner, architect, implementer and fresh reviewer roles. Final checkpoint `a8b4b9f`; state done/passed; AC-1 through AC-8 PASS. Full validation passed, native Python 32 + Node 5 exactly matched merged unit 37, integration 21 passed (20 product cases plus one environment canary). Final overall_pass=true with current feature/source context. Direct demo produced 6, invalid_request, 5; no pending QA/batch gate. No remote push/deploy.

## 2026-11-03 — Cutting repeated verification (strict_task_quick, summary reuse, cached preflight)

Owner goal: the review / verify / test steps kept rerunning the same suites — already-passed tests every
time — and ate development time, in every project. Measured here first: `preflight.ps1` took 108 s per
verify on `auto-python-dev` (state-step 38 s, mcp-driver 20 s, check-scope 20 s, quick-review 18 s, decisions 16 s,
batch-gate 14 s). Adopter projects are out of scope for this round (owner).
Landed template-first (`cd43514`) and vendored ×4 (python `c292cf3`, nodejs `0ea14e5`, unity `b6c9777`, polyglot
`6393a68`; Unity's check-only files and schema mirrored by hand):
`verify.strict_task_quick` (default off; quick set per non-last task, full at the DoD and every
`batch_size`-th task; `preset strict` resets it; the strict-mode batch warning corrected); a green verify summary bound to this feature and the unchanged source counts
as fresh (`verify_plan.reusable_summary`) — **a change to the ⑮ doctrine, owner-approved in this session**;
`verify.tree_restored` + the review's `probes` (mutation probes capped at 5, restored to the checkpoint blob,
a residue pauses for the owner); `tools/run-selftests.py` (copy-verbatim, new) runs the tool self-tests in
parallel with a HEAD-tree cache, `-NoCache` at the DoD and always in the batch gate; focused tests only for every
implementer path (Claude, Codex/agy native, the external agent's prompt and skill). Two defects caught by the new
self-tests before vendoring: a cache hit on a `None` key, and `--serial` swallowing the test list. Results:
preflight 54 s full / 5 s reused (scratch clone; a dirty tool falls back to a full run and the drift-check
flags it), drift `OK=96` ×3 and Unity `OK=69 EXC=16 WARN=11`, preflight READY ×4 (+ agy-native), full gates
`overall_pass=true` in python / nodejs / polyglot. Considered and not done: mechanical review for strict
non-last tasks and test-impact selection for the verdict (both change the verdict basis); a `focus_tests`
contract field, polyglot per-project parallel tests and stack build-cache guidance stay follow-ups.

## 2026-11-04 — Per-kind resource executors

An adopter showed `dotnet ef migrations add` being handled by the `resource` stage, i.e. by Codex. The template
defines resource generically (derived shared scaffolding: migrations, codegen, fixtures, media), so this was by
design, not a defect; the owner's intent was Codex for image / video and Claude for what Claude can do.
Decisions (owner, this session): config-driven split (option 3 of three offered: leave it, narrow the definition,
route by config); default off in the template (no behaviour change without the key); a kind not routed to the
resource stage is generated in `implement` under generator evidence (not a separate pre-task); the derivatives
ship the "Claude first, media Codex" policy; Unity keeps asset generation Codex-only by pinning asset kinds
(owner chose to mirror the rule into Unity's docs rather than drop it there).
Landed template-first (`1f9534e`) and vendored ×4 (see CHANGELOG). Drift `OK=96 FAIL=0` ×3, Unity
`OK=69 FAIL=0 EXC=16 WARN=11`; `test-check-scope` 18/18 in all five. Not run: preflight and a live feature using a
`claude`-routed kind. A first mirroring attempt appended 805 lines to the derivatives' `process.md` (section
slice ran to end of file); the drift-check WARN caught it and it was redone before any commit.

## 2026-12-04 — Verification cost (principle + round 1)

Owner report: a "full verification" in a live adopter ran over two hours and red runs were rerun whole, so fast
mode no longer bought speed. Measured on EGtoR (`cm_admin_code_label_localize`, one verify): validation 9 min, unit
18 min (25,425), integration 3 h 03 min (10,290; 18.75 h summed over ~6× parallelism; 2,261 tests over 5 s were 95 %
of it; slowest single tests 4–10 min). Causes in the template: the full set still on the critical path (strict DoD,
`--full-gate` fix / bug features, the batch gate), the batch gate holding the tree lock, whole-run retries, no
change-based selection, and no timing (EGtoR's TRX → JUnit conversion writes `time=0`). Proposal
`verification-cost.md` (C1–C6); owner decisions D1 snapshot regression, D2 owning-project fallback, D3 project-wide
strict selection, D4 C1 + C2 first. The owner also made the principle binding ("avoid test time stretching the
schedule; simplify"). Round 1: template `dc1a10a` (+ proposal `797aad2`, `69989ad`), vendored to python `019bc74`,
nodejs `94b706b`, polyglot `b44e3af` (with per-project `aggregate-tests.ps1 -Rerun`), Unity `cb23fc7` (engine merge
and timing only). Verified: self-tests (summarize-loop 23 + 6 on both engines, batch-gate 12, merge-junit 14, all 14
template suites), live failed-only reruns on python / nodejs copies and a polyglot fixture (only the failing
project reran, dotnet-style filter), drift `OK=96` ×3 / Unity `OK=69`, preflight READY ×4. Found on the way: a
`name_base` filter strips a trailing `( … )`, so node test names with parentheses use `{name_re}`; a rerun that
writes no file exits 3 so callers retry whole.

## 2026-12-04 — Verification cost round 2 (selection + snapshot regression)

Built straight after round 1 on the owner's go. Template `ec8dd41`, vendored to python `826712a`, nodejs `458e509`,
polyglot `64c907b`, Unity `2eccc43`. New copy-verbatim `tools/select-tests.py` (+ test, 9 cases): changed paths come
from the feature's `[<id>]` commits plus the uncommitted tree (all of the feature's commits, not only the task's —
simple and conservative); `docs/ai-dev/**` / `.pipeline/**` are ignored; an uncommitted `config/` selects everything
(found by the check-gate test). The digest covers modes + filters only, so review commits do not invalidate a
summary. check-gate (32): `this_verify` narrowed, `verify.selection`, `regression_pending`, `full_regression_mode`,
`budget`. batch-gate (15) refactored into test / conclude / apply; `snapshot` runs in a kept detached worktree
(build outputs reused), `DEFERRED` when a feature holds the lock. portfolio (23): a snapshot batch never preempts tree
stages. E2E on a git clone of `auto-python-dev`: a change to `window_counter.py` ran 7/21 unit tests via `-k rate`,
the summary carried the digest; the snapshot batch gate ran the full set in the worktree (59 s, mostly preflight) and
cleared the row. Polyglot fixture: per-project `none` skipped, `fail_fast` marked the next project not-run. A side
note during the build: D3's `project` default leaves EGtoR's strict features on the whole backend suite —
`selection.strict: scopes` exists for that and awaits the owner's choice. Drift `OK=98` ×3 / Unity `OK=71`, preflight
READY ×4.

## 2026-12-04 — Verification cost round 3 (budget, validation selection, role tests, inventory)

Owner: "avoid the absurd case of a 10-minute implementation followed by a 2-hour verification", and cut the test suite to
its core. Measured first on EGtoR (2026-11-04..12-04, read-only): 237 features, lead median 5.9 h; implement step
median 10.5 min; verify median 12.7 min but 83 verifies of 1–8 h (234 h, 39 of them strict DoD / full runs = 115 h);
validation rebuilt three stacks on every verify; 62 ad-hoc test-run folders under the logs dir; 111 / 414 tasks
reworked; verify pauses were mostly human waits (manual QA 4,206 h, decisions 2,395 h). Decisions D5 max(15 min, 2 ×
implement), D6 automatic + Core tag, D7 propose → approve → delete, D8 wrapper mandatory. Built: template `583360e`
(python `b971d93`, nodejs `fbfdeea`, polyglot `6bf78d1`, Unity `88a3244`). A side review caught that summing per-test
seconds overstates a parallel suite ~6× (EGtoR integration: 18.75 h summed, ~3 h wall) and would push most backend
integration out of the loop — fixed before commit: run-tests measures each suite's wall clock, the history keeps a
parallel factor, predictions divide by it, and a never-measured suite is never narrowed. Defects found on the way:
heredoc-escaped `\b` became backspace characters in select-tests' regex (rewritten through files, all repos scanned),
and a C8 edit left LF lines in polyglot's aggregate-validate.ps1 (preflight's encoding guard caught it). Verified:
select-tests 12 (budget, parallel factor, uncalibrated, history fold / merge, inventory), all 15 template suites,
focused-test live on a python clone (selection `-k rate`, 7 tests; a 0.1-min cap stopped its own process, exit 4,
no leftover), polyglot fixture validation skipping an untouched project; drift `OK=101` ×3 / Unity `OK=74`,
preflight READY ×4.

## 2026-12-04 — History hygiene (H1–H6) and the speed + resource principle

Owner: accumulated history bloats live projects, features pile up evidence; then "add disk and memory saving to the
principle". Measured read-only: EGtoR 537 features / 0 archived, `features/` 52 MB, `reports/` 110 MB (300 PNG
53 MB committed; review median 16 KB, impl max 241 KB, 28 % tables), `tasks/` 19 MB, PROJECT.md 513 KB (backlog
536 rows in 4 blank-line-separated chunks, a cell up to 7,888 chars) read by the conductor every step, devlog 493 KB,
`.pipeline/` 3.2 GB (a role-made Gradle home 1.9 GB); MyLifeDigitalTwin about half. `/archive-features` had never run
(human-triggered, heavy). Decisions H1 backlog file + cap, H2 automatic archive (keep N), H3 enforced caps +
references + binaries out of git, H4 workspace cleanup, H5 compaction, H6 one-time adopter cleanup guide. Built
template `c00d335` (python `690dae5`, nodejs `b27bab2`, polyglot `05bb272`, Unity `b2b93c6`); conventions §10 became
"speed and resource principle" (items 7 disk, 8 memory). Side review: the 12 / 8 KB caps sit below EGtoR's medians
(16 / 9 KB), so `config.evidence.mode` defaults to `warn` — enforce is the owner's later switch. Found while testing on
real data (report mode): split-backlog first stopped at the backlog's first blank line (350 of 536 rows) — fixed and
tested; vendoring seeded the template's placeholder BACKLOG.md into derivatives before their split, which would have
hidden their real backlog — removed and split properly, and the adopter guide warns against copying the seed.
Self-tests: archive 46, check-gate 33, state-step 52, decisions 18, portfolio 24, clean-workspace 3; all 16 template
suites green; drift `OK=103` ×3 / Unity `OK=76`; preflight READY ×4. Report-only on EGtoR: clean-workspace 684
candidates / 568 MB; archive due (20 per round).

## 2026-12-04 — Flow efficiency (F1–F5) and the explicit-path commit wording

Evidence (EGtoR, a month, read-only): 119 `action` entries waited 3,015 h, 53 of them (2,084 h) a missing host
capability (no Android SDK in the cloud); 523 ledger entries, `decision` / `review` / `plan` answered at once (62 %
the recommendation) but each a pause + commit + resume (324 commits); QA-PENDING 148 rows (max 47 days); the
conductor read ~290 KB per step (template 167 KB, grown by this day's own rounds); review reports overwritten per
verify, so rework causes were lost. Owner picked F1–F5 (worktree lanes deferred) and decided: F2 scope decision /
review + retry/hand-off actions, F4 a private Artifact page + import, F3 ≤ 60 KB. Built template `bc2dd0c` (python
`515fb0b`, nodejs `2f8cc47`, polyglot `0d14ac6`, Unity `680bba0`): F3 split auto-dev.md 53 → 20 KB + conductor files
(per-step 58.6 KB, a budget test; the implementation stage file is `stage-implementation.md` in every derivative so
Unity's `unity` stage maps; a section-anchored split for Unity); F2 auto-policy — a side review flagged that a
keyword-only hard-gate screen would auto-approve "add the redis package?"; fixed before commit: the role's RESULT
block carries `GATE: soft|hard`, only `--gate soft` can be auto-answered (absent = hard) and the widened keyword
screen is a second wall; also caught: the portfolio resume call named a non-existent loader (silently swallowed) —
fixed and tested; F1 capabilities with a config-keyed cache; F5 verdicts.jsonl from state-step transition; F4
qa-page.py (db capability, owner / editor writes, values as text) + qa-import (idempotent, one commit; the page is
not yet published — its first publish waits for the owner). Owner request mid-round: every `git add -A` explanation
replaced by the explicit-path rule (the .gitignore still claimed the checkpoint used a bulk add). Self-tests: 16
template suites green (decisions 21, select-tests 13, batch-gate 16, state-step 53); drift `OK=115` ×3 / Unity
`OK=88`; preflight READY ×4. Not exercised live: a full conductor run on the split instructions.

## 2026-12-04 — E2E of the day's rounds (auto-python-dev `e2e-flow-efficiency`)

One headless run from the split instructions took `e2e_flow_001` from spawn to `done` in 14 min and the snapshot batch
gate to `ready` 90 s later (details: CLAUDE.md "Verification baseline"). Process error: the operator committed a
template fix (`914979f`, the placeholder-BACKLOG guard prompted by a side review of the owner's sync prompt) while the
derivative's loop was live — exactly what the "never make a template-first edit while a derivative's loop is live"
doctrine forbids; the verify tamper gate paused the feature, as designed. Vendored to the branch, answered, resumed;
then vendored ×4 on main (python `86c8d85`, nodejs `3fbce9f`, polyglot `d151ee2`, Unity `60511b9`). Observations for
the next round: a `fast` verify ran only validation (the change-scoped unit tests waited for the batch gate); the
conductor dispatched the reviewer in the background and waited for it (the doctrine says foreground).
Follow-up the same day: `selected_in_fast` (template `abc1ad7`); the background reviewer turned out to be the documented
fallback (headless subagents run in the background; the conductor waited for the notification) — no change. Adding the
fast-verify note pushed the per-step read to 60.2 KB and the budget test failed it; the core's F2 bullet was shortened.


### 2026-12-04 — integration in `require` whenever the project has one (documentation only).

Reviewing EGtoR's divergences from its donor, its `require` = validation + unit + integration (owner 2026-07-02, after
the 2026-07-01 audit found HTTP-surface regressions masked three deep while integration sat outside `require`) turned
out to be a gap in the template, not an adopter quirk: the template checked one direction (integration required ⇒
runner wired; preflight FAIL + schema `allOf`) but called integration "optional by default" with nothing for the
other (a wired suite outside `require` runs at no gate). Changing the default was rejected — python / nodejs /
polyglot / MyLifeDigitalTwin have no integration tests, and a required suite with none can never pass. The owner
weighed a preflight WARN or FAIL with an opt-out reason and chose documentation only: `process.md` "Required-suites
policy", the config schema description (copy-verbatim ×3; Unity's own wording adjusted), `ADOPTION.md` (template,
python, nodejs, polyglot), the template's PROJECT / ARCHITECTURE seeds and python's PROJECT seed. Drift unchanged
(`OK=115` ×3, Unity `OK=88 EXC=16 WARN=11`), python preflight READY. Also asked the same session: per-feature
`require` — no; the per-feature lever is change-scoped selection (`verify_plan.this_verify`), while `require` defines
what must eventually be green (the batch gate).

### 2026-12-04 — ADOPTION.md appendix ← the owner's prompt (v3); donor-meta exclusions.

The owner asked for the sync prompt to name what never travels (the donor's devlog and other meta). Reading the source
(`auto-polyglot-dev`) showed ADOPTION.md §1 already classed most of it but missed `.pipeline/**` beyond logs, the
project ledger seeds, `.codex/config.toml`, the `.agents/agents` / `.codex/agents` / `.claude/loop.md` /
`docs/ai-dev/conductor` engine paths and the source's self-describing README sections; both live adopters were found
clean of donor devlog entries (one carried the source's "configure Unity MCP" comment in `.codex/config.toml`).
Comparing ADOPTION.md's appendix prompt (v2.1) with the owner's prompt found six conflicts. Owner decisions: one
prompt, compared item by item and merged (the owner's file is the master, every appendix a verbatim copy); true
conflicts get per-class proposals applied only after approval; the UPSTREAM ledger is state-shaped with an
append-only Sync log; `.template-sync.json` is always deleted from a product. Kept from v2.1: the pinned anchor, the
3-way rules, the plan categories with source commits, the machine gate, the commit format. The smoke verify runs the
build check only (validation / the `task_require` quick set) — owner: a sync changes how the project is developed,
not the product, and the engine is covered by preflight's self-tests and truth table. ADOPTION.md edited in all five repos (headers in step:
drift `OK=115` ×3, Unity `OK=88 EXC=16 WARN=11`); `ADOPTING.md` and the doctrine line follow. The starters
(`auto-python-starter`, `auto-polyglot-starter`) are adopters and take it at their next sync.
Same day, at the owner's suggestion: the merged prompt duplicated rules that ADOPTION.md already carries per stack,
so the rules moved into every ADOPTION.md (§1 "Donor meta — never copied", Part C "Sync procedure", steps 1–9) and
the prompt shrank to six lines that start the procedure from the source's copy at the anchor; the Appendix is that
short prompt. The two starters' ADOPTION.md (byte-identical to their donors' anchors, no adaptations) were brought
to their donors' new text; their ledgers are left for their next sync (source == target there, so no conflict).

### 2026-12-04 — push on the owner's request; the instruction budget loosened.

The owner asked for a push and the `git push` deny blocked it; ruled "a push the user asks for is processed": `git push`
moved from `deny` to `ask` in all seven repos' `.claude/settings.json` and the root local settings (ask still prompts
under bypassPermissions), and the docs that said "denied / human-only" now say "only on the owner's request,
ask-confirmed; never force; loops, roles and tools never push" (template `e3de420`, ×4, both starters, root
`cd35179`); all eight repos pushed. The root CLAUDE.md "no remote" claim was stale — every repo tracks a GitHub origin.
The same day the owner judged the F3 instruction budget too tight (EGtoR ~75 KB of pipeline instructions per fast
verify step; the template itself sat at exactly 60.0 KB; CLAUDE.md / AGENTS.md were counted though they carry product
rules): the template test now measures pipeline instructions only, ceiling 80 KB, core 35 KB, and `conventions.md`
§10 item 8 says adopters have no size target and never drop or compress a rule to save bytes.

### 2026-12-07 — fast-mode friction fixes from an adopter's measured session.

An adopter (polyglot, `fast`, synced to polyglot `1ec5419`) wrote a pipeline-improvement proposal from one session
(five features, ~4.4 h of work, an estimated 60–90 min lost). Checked against the engine here, two of its items were
template defects: check-scope T4's `implement`-routed exemption needed the generator *file* in the change set, so a
stable generator that is only re-run always fired; and the SPEC scaffold's `overall_pass` AC, which architects put in
every contract's `covers_acceptance`, sat open in every implementer report and in no test name, so quick-review sent
every non-last task to the reviewer (7 of 7 in that session). Its other findings were the adopter's own wiring (no
`select_cmd` / `rerun_cmd`, `task_require` unset) — but the `task_require` default equalling `validation,unit` was the
derivatives' default trap, already noted at the Phase 2 E2E. Owner decisions (multiple choice): the fast quick set
defaults to `validation`; a `review_paths` trigger with an empty default; pre-existing-defect bug features keep the
compressed doc stages (the proposal's "contract allows tests only" is unknowable at plan time, so the criterion is how
the feature was spawned); environment handling stays documentation only (rerun_cmd turns a transient failure into
`flaky`; a preflight speed probe would cost every verify; an automatic retry would change the "environment failures
are the owner's" rule); a small-change path as adopter-declared bounds, off by default. A side review flagged the
first T4 fix — accepting the implementer's `_impl.md` `generated:` list — as trusting the very role being checked;
the owner chose mechanical reproduction instead: check-scope marks the candidate with `regenerate_kind`, quick-review
runs the owner's `config.resource.regenerate.<kind>` command and passes only on a zero diff, restoring what the run
changed. strict's `strict_task_quick` keeps the former quick-set default so an opt-in strict run is not weakened.
Template `a1eb93a`, vendored ×4 (python `7d64b8e`, nodejs `d89d2ae`, polyglot `caa55d9`, Unity `807af49`; Unity's
schema and process.md mirrored by hand, no select_cmd WARN in its preflight); the polyglot `_selftest` sample gained a
`-Filter` and complete select / rerun wiring so the new WARN does not fire on the reference config. Gates: all template
self-tests, drift `OK=115` ×3 and Unity `OK=88 EXC=16 WARN=11`, preflight READY ×4, polyglot verify
`overall_pass=true`. The adopter itself was not touched (owner: improve the pipeline here; it takes the change at its
next sync).

### 2026-12-07 — review follow-up to the friction round.

A `/code-review` of the round found four engine issues and five doc ones. Owner decisions: the `validation` quick-set
default applies only when a batch gate runs the rest (`batch_size` > 0 and a resolvable full sequence) — with
`batch_size` 0 it had silently dropped unit from every non-last task; lottery is registered as the third live
adopter. Fixed without a decision: quick-review's regenerate run now requires a clean working tree (an uncommitted
leftover could be overwritten unseen) and undoes everything the run changed, deleted tracked files and created files
included; a gate AC is only a SPEC line whose whole criterion is the scaffold's `overall_pass=true` (a criterion that
merely mentions it stays ordinary); preflight also WARNs on a missing `rerun_cmd`; `/pipeline-settings` shows the
fast and strict quick sets separately; the docs say what `aggregate-tests` substitutes. The root "Live adopters"
section was stale (EGtoR had synced to polyglot `1ec5419` on 2026-12-05) and was rewritten from the adopters'
ledgers; the self-test counts were brought current. Template `420227b` + `757ebc9` (preflight judges a composite
config per project only — polyglot's aggregator integration runner had drawn a false WARN), vendored ×4 (python
`c664705`, nodejs `4640530`, polyglot `5311fb9`, Unity `f2062d3`); drift and preflight as before.

### 2026-12-07 — core tier measured from tags; doc value drift check.

EGtoR's 15th sync reported three improvements. Checked against its data (read-only): integration 6,870 tests, 359
summed minutes (2.7 h wall), 47 tests over 30 s holding 228 minutes, and zero `Extended` tags in the code — the core
filter removed nothing while `select-tests.py` `estimate()` assumed every test over `slow_test_seconds` was gone, so
an enabled budget would have "narrowed" to a tier that ran everything. Fixed template-first (`d131c47`): test-history
records JUnit category properties as tags (`tags_seen` per suite), the core-tier estimate counts only tagged tests (an
unmeasured suite is deferred whole, `budget.core_unmeasured`), test-inventory lists tagging candidates and
`--core-check`s the budget; `pipeline-settings.py doc-drift` flags current-state prose stating a value the config no
longer has (defaults, examples, enumerations and dated logs excluded — zero hits across the four derivatives even with
altered config; real ones: MyLifeDigitalTwin CLAUDE.md:148 `max_parallel` 3 vs config 4, EGtoR process.md:1146);
preflight WARNs both. A correction to the proposal: tagging shortens the in-loop verify only — the batch gate runs
every tier. The proposal's second item (frontend / android scopes) belongs to EGtoR's own
`tools/generators/gen-selection-scopes.py`; nothing upstream. A side check found EGtoR's TRX → JUnit conversion in its
`merge-junit.py` drops `TestCategory`, so its tags would stay invisible until that converter emits them. Vendored ×4
(python `b1f9477`, nodejs `af8cfd9`, polyglot `6a5cc59`, Unity `310e292` — Unity's process.md has no round-3 section);
drift and preflight as before.

### 2026-12-07 — impl-agent driver: the timeout path's orphan race closed.

`mcp_impl_driver.py` assigned the agent shell to its kill Job Object on the line after `Popen`; a `cmd.exe` child
created before the assignment was born outside the job and survived `TerminateJobObject`, so a timed-out turn left the
agent (and its worker) running. Fixed in a polyglot session (`1fd15e8`, pushed from elsewhere): the shell starts
`CREATE_SUSPENDED` and is resumed (`NtResumeProcess`) right after the job setup, even when the setup fails.
Upstreamed byte-identical template-first (`f62a314`) and vendored ×3 (python `c6ce9ef`, nodejs `d18d190`, Unity
`d0e704b`); drift unchanged (python / nodejs / polyglot `OK=115 FAIL=0`, Unity `OK=88 FAIL=0 EXC=16 WARN=11`).
Reproduction under load (old blob `d5016f0` vs new `3618104`, scratch copies of the self-test): alone and 8–16 instances
in parallel, both pass on Python 3.12.4 and 3.14.2 (old 35/35 on 3.12, 19/19 on 3.14), and still both under 40 CPU
burners on 20 cores (8/8 each) — raw contention does not trigger it. Alongside a real `auto-nodejs-dev`
`preflight.ps1 -NoCache` (the 2026-10-16 "flake under parallel load" condition) the old driver orphaned **5 of 8 runs
on 3.14** and 0 of 8 on 3.12; the new driver passed 16/16 under the same load (8 on each), and both preflights READY.
The residual risk "orphan-kill check can flake under parallel load" is withdrawn.

### 2026-12-11 — EGtoR's ledger reviewed; its open donor requests answered (template `e78e19a`, `8c0b489`, `62e64fc`, `cf0da3b`, ×4).

A review of EGtoR's `UPSTREAM.md` (sync 17, anchor `1fd15e8` = polyglot HEAD) found the root CLAUDE.md two syncs
behind (it said `5311fb9` / `impl_backend=claude`; EGtoR is `codex-native` since 2026-12-09 and writes TRX categories
through tag-list queries since sync 16) and five open donor requests. Answered: ㊲ the config schema's `core` block
rejected the `tag` its readers use (`e78e19a`); ㉟ the archive command and process.md contradicted the auto round
(`e78e19a`, wording only); ⑯a — deferred 2026-10-19 — another feature's cited AC satisfied this feature's coverage
(`8c0b489`: `own_ac_ids` / `known_feature_ids` in state-step.py, an AC after another known feature id in the same cell
or `;`-clause belongs to that feature; measured read-only on EGtoR's 587 features: no tasks-gate verdict changed; the
new self-test fails on the old tool); ㊳ owner "통합": EGtoR's stricter driver was merged upstream (`62e64fc` took it
wholesale — fail-closed job setup, owner-checked resume, no `taskkill` fallback; `cf0da3b` then merged the donor's
strengths back on the owner's reading of "통합" as a merge: the dropped design rationale restored, and the self-test cut
from EGtoR's 82 s to 46 s by observing the negative case's live tree for 3 s instead of the 30 s pass cap and running
the secondary hang case with a 1 s shutdown grace (`SHUTDOWN_GRACE_SECONDS`, in-process only); the orphan case keeps the
real 10 s). Live check: one real `codex app-server` turn (codex-cli 0.175.0) on a scratch clone of `auto-python-dev` —
exit 0 in 55 s, only the contract's three files, 6 tests pass, job terminated and closed, the shell gone. ㊱ (no
Korean §3 vocabulary in `decisions.py` `HARD_GATE`) held by the owner. Drift unchanged (`OK=115 FAIL=0` ×3, Unity
`OK=88 FAIL=0 EXC=16 WARN=11`); polyglot preflight READY. Owner decision for EGtoR's next sync: its `codex-native`
implementer and reviewer, now on one model, get separate models through `config.models.codex.roles` (the models are
chosen there).

### 2026-12-12 — review of the week's changes: AC ownership narrowed to adjacency (template `1053eac`, ×4).

`/code-review` of the week found `8c0b489`'s ⑯a rule too broad: any known feature id earlier in a cell claimed every
later AC, so a rework feature naming its source (`rework of fq_describe_001, covers AC-1, AC-2`), an AC after a closing
parenthesis, or a bare word naming a feature folder (`login AC-2`) failed a correct tasks gate. `own_ac_ids` now treats
an AC as another feature's only when it directly follows that feature's id (backticked, or bare with an underscore)
across closing backticks / bold and connectors, plus the ACs listed on from it by a bare separator; the regression
cases fail on the old rule; EGtoR's 587 features: no verdict differs from the pre-⑯a tool. The driver's failed-startup
cleanup now logs its own errors and re-raises the setup error, and closes a Popen handle only after a confirmed exit.
Not changed (pre-existing, needs a POSIX host to verify): on POSIX the driver kills the process group only when the
shell outlives the grace, so a worker left by a cleanly exiting shell is not reaped — Windows always terminates the
job. Drift unchanged (`OK=115 FAIL=0` ×3, Unity `OK=88 FAIL=0 EXC=16 WARN=11`); polyglot preflight READY.

### 2026-12-25 — release cadence: tests run only when needed (template `edb741c`, ×4).

Owner: regression once before a deploy, a reviewer only at a non-sensitive feature's end, sensitive work's reviews kept —
"꼭 필요한 시점에만". EGtoR's `runs.jsonl` (read only; since 2026-12-21) showed the full gate was not the main cost: 916
role runs, 20.9 h summed; 330 were pass → pass on an unchanged filter (5.3 h — the source was not recorded, so some
followed an edit), 305 ran over 200 tests (10.7 h), 54 took over 5 min (7.9 h). The reviewer part was already in force
(quick-review). Built: `config.verify.cadence: release`, `tools/focused-runs.py` (plan / record / reuse / refuse / audit)
behind `focused-test.ps1`, `verify_plan.cadence` / `full_tamper_gate` / `mutation_probes`. The source key uses Git's blob
ids: `verification-context.py`'s fingerprint took 40 s on EGtoR's tree, this one 4–10 s. Rejected: raising `batch_size`
alone (a strict feature's DoD would still run everything), and a silent default change (owner: recommend it instead).
Checked on a scratch clone of `auto-python-dev` with real `focused-test.ps1` runs (run, reuse, `-Again`, source change,
over-limit record, no match); not yet run through a whole live `/auto-dev` feature. EGtoR not touched (owner).

### 2026-12-26 — engine defects found by lottery, extended before adoption (template `ba7003a`, ×4; polyglot `128cafa`).

lottery's local fix `343eb6f` (seven items) reproduced on `edb741c` / `292a701`; its tests failed on the old tools. Adopted as
merged there with the release cadence, plus gaps its version left: a selection-narrowed suite still "proved" the gate AC and a
repository without a batch gate was told the batch gate would run it; a criterion on the note's next line; a generator's staged
file stayed in the index; a core-tier run (no tagged test in it) made its project unmeasured again, `merge` dropped known
projects, and result paths on argv overflowed at 700 files behind a silent `catch`; doc-drift stopped only at its six own keys.
Not reproduced: misread non-ASCII paths (`core.quotePath=false` was already set) — `status -z` was kept for renames.
Item B was only read, not reproduced, by the adopter: a filter that ran 0 tests was recorded `pass` and then reused. In
lottery's `runs.jsonl` all 1,055 role runs had null results, and 222 of the server's 539 overlapped the previous run on one
XML file, so overlapping runs stay uncounted (owner). Rejected: `{results}` in a project's `select_cmd` (every adopter's config
would change, and multi-file runners do not fit). Found on the way: `test-pipeline-settings.py` had failed on Unity since
`edb741c` (a hard-coded `unit` suite); preflight does not run that test. Not yet run through a live `/auto-dev` feature.

### 2026-12-26 — default backend `auto` (template `aea0dec`, ×4; polyglot `4079430`; both starters).
The owner chose `auto` as the default for running features, in the template, the four derivatives and the two starters.
Source: EGtoR's local extension `389f8573f` (2026-12-12). Gaps closed on the way: EGtoR's version left `auto` out of the
config schema, the shared Codex / Antigravity skill passed `--host` only to some `state-step.py` calls (a `transition`
would have recorded Claude Code as the owner) and never to `codex-dispatch.py` (Antigravity would have been routed as
Codex), and the implementer role did not know the value. The code fallback for a missing key stays `codex`, so an adopter
without the key is unchanged. Not yet run through a live feature on any host.

### 2026-12-26 — starters re-synced; `focused-test.ps1` quoting (template `41f72a4`, ×4; polyglot `c5e2fbd`).
Both starters were 54 engine files behind and their preflight failed on drift. At the owner's explicit request the re-sync ran
from this workspace session (an exception to "a sync runs in the adopter"); they took `verify.cadence: release`. Exercising
their new `select_cmd`s showed that `Start-Process -ArgumentList` drops double quotes: a role's filter with a space or `|` ran
no test and was recorded as a fail (never a false pass). Reproduced on `auto-python-dev`; the wrapper now uses
`ProcessStartInfo.ArgumentList`. The live adopters were not checked.

### 2026-12-26 — the week's commits reviewed; 15 findings fixed (template `32bccc1`, ×4; polyglot `511b9b5`; nodejs `5ef14b6`; both starters).
A review of the week's commits found that some of the release-cadence and per-project work could pass what had not passed. The
owner approved all 15 fixes plus one that the review had cut. The serious ones: (1) Node reports a test file that fails as a
process under the file's own name, and a rerun whose filter matches nothing in that file reports the same name as passed — the
failed-only rerun turned a red suite green; (2) a parent test failing by itself beside green subtests is absent from Node's
JUnit altogether (reproduced on Node 24.23.0) — both Node projects now use a checked-in reporter; (3) `batch-gate credit`
accepted a narrowed run; (4) quick-review's undo could delete another feature's uncommitted documents; (5) under
`impl_backend: auto` two hosts could conduct one feature, because the backend resolves for whoever asks. Every new regression
test was run against the previous code and fails there. Exercised on scratch copies of both Node projects: a file-level
failure (rerun answers 3), a parent's own failure (red), a flaky test (recovered, green). Not exercised: two live hosts on one
`auto` feature, a live `/gate-batch` under the cadence, the live adopters. Left open from the same review: a broken UTF-8 byte
in `runs.jsonl` stops focused runs, the budget adds the core tests of suites it deferred, an indented gate AC is not
recognised, and the pre-existing and minor findings.

### 2026-12-27 — second review of the same week; 15 findings + 4 older defects fixed (template `009f020`, ×4; polyglot `83426f2`; nodejs `a82acff`; both starters).
The owner ran the review again and asked for everything it listed to be fixed. Several findings were holes the first round's
fixes had left: the Node reporter kept its nesting per file (a subtest from a helper module hid its parent's failure), the
`auto` conductor record was not written when a paused feature resumed or without a portfolio, and expired under a live
conductor; the audit missed filters that ran nothing and kept a red that a reused pass had answered; quick-review skipped
generated paths under the record folders. Others: a rerun that never reran a failing test counted as an answer; two
overlapping role runs could be reused as a pass; a release regression could vouch for uncommitted source; a forced snapshot
run returned an older run's result. Older defects: `git mv` left the old path uncommitted, a Node file without any test
counted as a passed test, the example config named the lossy reporter, and a strict feature with a narrowed selection was
marked `ready`. The new engine tests fail on the previous code. Exercised on scratch copies: both Node projects (a parent failing
beside a helper's subtest is red; a flaky parent asks for a whole run, which is green) and `orchestrate.ps1` of python and
Unity from an open shell with a stand-in agent (record present during the step, gone after). Not exercised: two live hosts, a
live `/gate-batch`, a real Gradle run, the Unity engine, the live adopters. 19 minor findings of this review were not listed
to the owner and stay open.

### 2026-12-27 — third review of the week; 6 findings fixed (template `67800a2`, ×4; polyglot `ea24d84`; both starters).
Four of the six came from the second round's own fixes: with live pids no longer ageing out, `orchestrate.ps1` interrupted by
Ctrl+C from an open shell left a dispatch record nobody could clear; the uncommitted-source check ran before the tree lock
and told the owner to commit or remove another feature's work in progress; a refused `credit` still left the fix feature
`ready`; the Linux start time was the mtime of a procfs inode. The two older ones: a broken byte in `runs.jsonl` stopped every
role run, and a pass was reused after a rebuild of something Git ignores (settled by rule — `-Again` — not by hashing ignored
files). The new tests fail on the previous code; the interruption was reproduced on scratch copies (python before / after, Unity
after) with a stopped pipeline standing in for Ctrl+C. Not exercised: a Linux host (only the parser is tested), a real Ctrl+C in
a console, a live `/gate-batch`. Seen once under three parallel preflights: the impl-agent driver's self-test failed with
`Permission denied` on its own `hang_pids.json`; alone it passes. Left as it is.

### 2026-12-28 — backend picker for `/new-feature` (template `c15d045` + `9e1b277`, ×4; polyglot `5f93651` + `3918781`; both starters).
From an adopter's local extension: `config.impl_auto` runs `tools/pick-backend.py` when Claude Code registers a feature and pins
the usable backend with the fewest unfinished features. The owner then asked that `order` be decided per project at a sync:
ADOPTION.md now asks for it, and the source's order is not carried over as a decision (the starters run the source's default). Both
starters: engine files identical to their source, `overall_pass=true` (python unit 10; polyglot unit 38, integration 21),
preflight READY; the picker chose `codex` in both (Antigravity off). Not exercised: a live `/new-feature` with the picker.
The owner also considered picking by remaining usage (built next, below). What this machine showed: `codex app-server` answers
`account/rateLimits/read` (percent used, reset time; 2.3 s) and `agy usage --json` exists (weekly and 5-hour remaining, per
model group); Claude Code documents its limits only as `rate_limits` in the statusline input, with no command to query them.
The adopter list in CLAUDE.md was behind: EGtoR (sync 18) and lottery were already at polyglot `ea24d84` (2026-12-27).

### 2026-12-28 — the picker passes over a backend that is nearly out of usage (template `fdb4823`, ×4; polyglot `3deed13`; both starters).
Owner approved. A floor, not a ranking: the plans' limits differ in size, so their percentages do not compare. The tightest window
counts; Antigravity's best model group, since the model is the session's choice. Claude Code's documented source is the status
line, so the seven repositories' `statusLine` now runs `tools/statusline.py` (the same Korean time) and keeps the last
reading; usage only grows inside a window, so a reading holds until its reset and an idle session's older value never lowers
it. Checked: the status line in Git Bash, PowerShell 7 and 5.1 from outside the repository; a live pick (Codex 91 % left; a
planted 96 %-used Claude reading was passed over, then removed); `agy usage --json` read by hand only (its host is off, so the
picker does not ask it). Drift green, five verdict cycles `overall_pass=true`, six preflights READY — `auto-python-dev`'s on a
second run alone: the impl-agent driver's self-test failed with two preflights running at once and passed by itself, as
on 2026-12-27. Not exercised: a real Claude Code session writing the record, a live `/new-feature`.

### 2026-12-28 — Claude's usage asked live; parallel baseline of five; the host chosen at the start (template a6b8512, ×4; polyglot b111fb6; both starters).
The owner doubted that Claude's usage could not be queried, and was right: `claude -p "/usage"` answers locally (0 turns, no cost,
about 4 s with `--safe-mode`) with the session and weekly percentages. The documentation does not list it for `-p`, and the first
answer had rested on the documentation alone. The status-line recorder of `fdb4823` was removed and the seven `statusLine`
commands restored. The answer is text, so another wording reads as "unknown" and passes nothing over; a model's reply
(`num_turns` not 0) is never parsed. Run from Git Bash by hand, `/usage` needs `MSYS_NO_PATHCONV=1`, or it goes to the model as a path.
The owner set the parallel baseline — Claude 2, Codex 2, Antigravity 1. It went into the shipped configs and the adoption guidance, not
into the tools' defaults: all three adopters have a `portfolio` block without `hosts`, so a changed default would have
enabled Antigravity there by a sync. Live pick over three real accounts: 5.7 s. Not exercised: five conductors at once.
The picker itself did not survive the owner's questions. `codex` in its order meant "Claude conducts, Codex writes", so it spent
Claude's seat and usage; `codex-native` put in its place pinned features that the registering Claude Code session could not run
("can Claude Code then not implement it?"). Reading the dispatcher showed the other half: an unpinned `auto` feature always went to
the first enabled host, so four of the five baseline seats would mostly have stayed empty. The choice moved to the launch
(`tools/pick-host.py`, asked by `portfolio.py`), and, on the owner's word that conducting and implementing need not be
one backend, the settings were split into `host` and `implementer`. `impl_backend` stayed as the stored form: a read-only count found
about 540 adopter `state.json` files with it. `impl_auto` was removed outright, no adopter having synced it. A standing
conductor record of another host is still a wait, as before. Not exercised: a live dispatcher run over three hosts.
The owner then set default models and efforts per host and subagent: planner and implementer follow the conductor, architect
and reviewer have their own. The repository said Antigravity takes only tiers for a subagent (checked on 1.4.0); asked to check properly,
the installed 1.6.4 turned out to accept the picker's Gemini models by display name since 1.6.2 (its changelog, the tool's schema and a
validation error; the public subagent page still lists tiers only). `codex debug models` shows both Codex models on
multi-agent v2, so role overrides reach them. One Antigravity subagent ran on `Gemini Carbon (High)`; no pipeline role
has run on the new values yet.
