# 실제 프로젝트에 적용하기 — 사용법

> **이 문서는 의도적으로 한국어로 쓴다** (소유자 결정, 2026-11-03). 워크스페이스의 다른 저장소 문서는
> 영어 원칙을 따른다. 이 문서는 **요약 안내서**이고, 절차의 정본은 각 파생본의
> `docs/ai-dev/ADOPTION.md`다. 둘이 어긋나면 ADOPTION.md가 맞고, 이 문서를 고친다.

이 워크스페이스의 파이프라인(5단계 / 6 stage, 4개 역할 subagent, `overall_pass` 판정)을 실제로 출시할
프로젝트에 가져와 쓰는 방법을 설명한다.

## 0. 핵심 원칙

- **템플릿(`auto-dev-template`)은 직접 적용하지 않는다.** 템플릿은 공통 골격의 원본(틀)이고, 실제
  프로젝트는 항상 **파생본**에서 가져온다.
- 가져간 프로젝트("채택체")는 그 순간부터 **독립 저장소**다. 템플릿처럼 바이트 단위로 vendoring하지
  않고, 원본의 개선은 **의미 단위 재동기화**(Part C)로 받는다.
- 판정은 언제나 `.pipeline/logs/ai_loop_summary.json`의 **`overall_pass`**다. 종료 코드는 판정이 아니다.

## 1. 어느 파생본에서 가져올까

| 내 프로젝트 | 가져올 곳 | 비고 |
|---|---|---|
| Python 단일 스택 | `auto-python-dev` | pytest → JUnit XML |
| Node.js 단일 스택 | `auto-nodejs-dev` | `node:test` JUnit reporter |
| 그 밖의 단일 언어 | 새 파생본을 만들거나, `auto-python-dev`를 가져와 `config.runners.*`만 바꿔 연결 | 같은 스택이 반복될 것 같으면 파생본 신설(`auto-dev-template/README.md` "Creating a new derivative") |
| 한 저장소에 여러 언어(모노레포) | `auto-polyglot-dev` | 언어 하나 = `config.projects[]` 블록 하나 |
| Unity 게임 | `auto-unity-dev` | 이 머신에서는 Unity 실행 E2E 미검증 |

상황에 따라 Part를 고른다.

- 저장소가 아직 없음 → **Part A**(새 프로젝트)
- 실제 코드가 있는 저장소에 이식 → **Part B**(기존 프로젝트)
- 이미 이식했고 원본이 바뀜 → **Part C**(재동기화)

**참고 예시**: `auto-python-starter/`와 `auto-polyglot-starter/`는 Part A를 그대로 따라 만든 시작
프로젝트다(독립 Git 이력, `docs/ai-dev/UPSTREAM.md` 보유). 막히면 먼저 이 둘과 비교해 본다.

## 2. Part A — 새 프로젝트

1. **복사**: 고른 파생본 폴더를 새 위치에 복사한다. 보통은 `.git`을 지우고 `git init`으로 새로 시작한다.
2. **예제 제거**: 다음을 지운다.
   - `docs/ai-dev/features/*`(`_TEMPLATE/`만 남김), `reports/*`(`.gitkeep`만 남김), `archive/**`, 실제
     `tasks/*_tNN.yaml`, devlog 항목. `project/DECISIONS.md`는 seed 상태로 되돌린다.
   - 샘플 앱: python/nodejs는 `app/`을 내 앱 골격으로 교체한다(`src`/`tests`/`generated`/
     `tools/generators` 배치를 지키거나 `config.paths`를 다시 매핑). polyglot은 `projects/api`·
     `projects/android`를 지우되 **`projects/_selftest`는 남기기를 권장**한다(항상 통과하는 카나리).
   - `.template-sync.json`은 이 머신에서 템플릿 vendoring을 계속 받을 게 아니라면 지운다.
3. **스택 연결**: `config/pipeline.config.json`을 설정한다.
   - `runners.validate.cmd`: `{success: <JSON boolean>, checks[]}` 형태의 `ai_validation_report.json`을
     써야 한다. 리더가 형태를 엄격히 검사한다. 파생본의 `app/tools/validate.*`를 출발점으로 쓴다.
   - `runners.unit.cmd`(+ `integration.cmd`): **JUnit XML**을 출력해야 한다.
   - polyglot: 프로젝트마다 `{name, enabled, validate.cmd, unit.cmd, results_glob}` 블록을 둔다.
     켜져 있는데 XML이 없으면 의도적으로 FAIL이 주입된다.
   - 테스트 스위트마다 `select_cmd`(역할은 `tools/focused-test.ps1`로만 테스트를 돌리는데, 이게 없으면
     거부된다)와 `rerun_cmd`(실패한 테스트만 다시 돌려 일시적 실패를 `flaky`로 처리)를 둔다. polyglot
     프로젝트 블록의 두 명령에서 `tools/aggregate-tests.ps1`은 `{filter}`(재실행은 `{targets_file}`도)만
     치환하고 `{results}`는 치환하지 않으므로, 결과는 그 프로젝트의 `results_glob` 위치에 쓴다. 둘 중
     하나라도 없으면 preflight가 WARN을 낸다(2026-12-07).
   - `require`: 기본 `["validation","unit"]`.
   - `verify.cadence`: **`"release"`를 권장**한다(`/pipeline-settings test-cadence=release`, 2026-12-25). 꼭 필요한
     시점에만 테스트한다: 태스크마다 빠른 게이트, 전체 테스트는 배포 직전 `/gate-batch` 1회, 이미 통과한 집중
     테스트는 재실행하지 않는다. `gate-pending` 기능은 `/gate-batch`가 통과하기 전에 배포하지 않는다.
   - `impl_agent.cmd`: 예를 들면 `codex app-server`. `impl_backend=codex`에서 비워 두면 implement 단계가 BLOCK된다.
     기본 제공값 `impl_backend=auto`는 실행 중인 호스트가 직접 구현한다(Claude Code에서는 Claude subagent).
   - `host`(지휘)와 `implementer`(구현): **`host=auto implementer=self`를 권장**한다(2026-12-28). 직접 연 세션이 기능을 맡으면
     그 AI가 처리하고, 디스패처로 돌리면 시작할 때 AI를 고른다. `implementer=external`은 Claude가 지휘할 때만 구현을
     Codex에 맡긴다. 한 기능만 고정하려면 `/new-feature … --host codex`를 쓴다. 저장된 `state.json`은 바꾸지 않는다.
   - 모델과 강도: **원본의 표를 권장**한다(2026-12-28, `process.md` "Reviewer independence"). 기획은 지휘를 따르고, 설계, 구현,
     검수는 따로 정한다(구현과 검수는 다른 모델). 재동기화는 현재 값과 나란히 보여 주고 AI별로 한 번 묻는다. 이미 정한 값은 덮어쓰지 않는다. 그 PC의
     계정에 없는 모델은 실행이 실패하므로 `agy models`, `codex debug models`로 확인한 것만 쓴다.
   - `portfolio`(병렬): **5개(Claude 2 · Codex 2 · Antigravity 1)를 권장**한다(2026-12-28). 프리셋을 쓴다면 그 뒤에 적용한다.
     `/pipeline-settings parallel=5 host.claude.parallel=2 host.codex.parallel=2 host.agy.parallel=1 host.claude.enabled=true host.codex.enabled=true host.agy.enabled=true`
     소유자가 정하며, 재동기화는 현재 값과 나란히 보여 주고 한 번 묻는다. 설치·로그인되지 않은 호스트는
     `host.<호스트>.enabled=false`로 끄고 `parallel`도 그만큼 줄인다. Antigravity는 `--dangerously-skip-permissions`로
     실행되므로, 켜는 것이 그에 대한 동의다. 문서 단계만 동시에 돌고 구현·검증은 한 기능씩 진행한다.
     **`host_order`는 소유자에게 묻는다**(`/pipeline-settings host-order=claude,codex,agy`). 디스패처는 준비되지 않았거나
     사용량이 10% 미만(`host-min-left`)인 AI를 빼고, 직전에 맡은 AI, 빈자리가 많은 AI, 이 순서 순으로 고른다. 이 키가
     없으면 고정하지 않은 기능은 모두 첫 번째 호스트로 간다. 결정은 `UPSTREAM.md`에 적는다.
   - `forbidden_files`: **내 프로젝트의** 의존성 매니페스트, lockfile, CI 경로로 다시 정한다.
4. **정체성 문서 다시 쓰기**: `PROJECT.md`, `ARCHITECTURE.md`를 내 제품 기준으로 쓰고, `CLAUDE.md`,
   `AGENTS.md`, `README.md`를 맞춘다. 한국어 응답 절과 자동 커밋 절은 소유자가 선택한다(원치 않으면 삭제).
   `PROJECT.md`의 "Stack / runtime" 칸에 런타임 버전과 lockfile 정책을 적는다.
5. **`.\tools\preflight.ps1`이 READY가 될 때까지** 고친다. `[WARN] no template reachable`은 의도된 정상
   동작이다.
6. **스모크 기능 하나 돌리기**: 7절의 일상 사용 명령으로 기능 하나를 `done`까지 보낸다. 이 첫 E2E가
   실질적인 인수 시험이다.
7. **동기화 방식 정하기**: 원본 개선을 계속 받을 거라면 지금 `docs/ai-dev/UPSTREAM.md`를 만들고(6절),
   한 번만 쓰고 말 거라면 만들지 않는다.

## 3. Part B — 기존 프로젝트에 이식

1. **먼저 조사**: 소스·테스트 위치, 빌드·린트 명령, 테스트 러너가 JUnit XML을 낼 수 있는지, 이미
   깨져 있거나 불안정한 테스트를 확인한다. 기존 `CLAUDE.md`, `AGENTS.md`, `.claude/settings.json`,
   `.gitignore`도 확인한다. polyglot이라면 하위 프로젝트별로 조사한다.
2. **이식 프롬프트 실행**: 소유자 프롬프트 `프롬프트/ai-dev파이프라인채택 - 기존 프로젝트에 적용.txt`
   (파생본 `docs/ai-dev/ADOPTION.md` 맨 끝 Appendix가 그 사본)를 **대상 프로젝트에서 연 세션**에 그대로
   붙여 넣는다. `source:`는 고른 파생본 경로로 채운다. 프롬프트는 짧다 — 규칙은 전부 source의
   ADOPTION.md(§1 분류표와 「Donor meta — never copied」, Part C의 「Sync procedure」, §5 DoD)에 있고,
   세션은 앵커 시점의 source 사본을 읽어 그대로 따른다. 이식 제외(도너 devlog 항목·자기소개 절·샘플·런타임
   파일 등)를 적용한 **변경 계획**을 보여 주고, 승인하면 적용한다.
3. **러너를 실제 명령에 연결**: `config.paths`를 내 배치에 맞춰 다시 매핑하고, validate 어댑터와 테스트
   명령을 연결한다. polyglot은 `projects[]` 블록을 `enabled:false`로 만들어 두고 하나씩 켠다.
4. **처음부터 green 맞추기**: 테스트가 다 통과하면 진행한다. 깨진 테스트가 있으면 먼저 고치거나,
   러너 명령 수준에서 제외하고 그 부채와 해제 조건을 `PROJECT.md`에 기록한다.
   **`config.require`를 줄이는 방법은 쓰지 않는다**(게이트 무력화, 정책 위반).
5. **제어 파일은 덮어쓰지 말고 병합**:
   - `.claude/settings.json`: deny 목록을 합친다(비밀 파일, `Bash(...)`·`PowerShell(...)` 두 형태의
     `git push`, workflows).
   - `.gitignore`: `.pipeline/logs/`, `.claude/settings.local.json`, 비밀 파일 집합을 추가한다.
     polyglot은 `projects/**/test-results/`도 추가한다.
   - `.editorconfig`·`.gitattributes`: `*.ps1`을 UTF-8 BOM + CRLF로 두는 규칙을 추가한다.
6. **커밋 정책은 의식적으로 고른다**: 단계별 로컬 자동 커밋은 소유자 동의 사항이다. 팀 저장소라면
   `CLAUDE.md`의 해당 절을 빼도 된다. `git push`와 배포는 어떤 경우에도 자동화하지 않는다.
7. **완료 확인(5절)**을 거치고, 프롬프트가 고정한 앵커로 `UPSTREAM.md`를 만든다.

## 4. 헤드리스·무인 실행 주의

- Claude Code 2.1.257부터 `.claude/settings.local.json`의 `defaultMode: bypassPermissions`가 적용되지
  않는다. `tools/orchestrate.ps1`이 `--permission-mode bypassPermissions`를 직접 넘기고, 대화형 `/loop`
  세션도 그 플래그로 시작해야 한다. `settings.json`의 deny 규칙은 이 모드에서도 적용된다.
- 장시간 루프는 `Start-Process pwsh …`로 분리해 띄우고, 로그를 모니터로 지켜본다.
- `codex`는 npm `.cmd` shim이므로 `Start-Process codex`가 아니라 `pwsh -Command`로 띄운다.

## 5. 완료 확인(DoD)

- [ ] `.\tools\preflight.ps1` → READY
- [ ] `python tools/test-summarize-loop.py` → PASS(내 사본에서 판정 엔진 진리표 확인)
- [ ] 아래 순서로 실행해 `overall_pass=true`가 나옴

  ```powershell
  .\tools\clean-logs.ps1                                 # 반드시 먼저(이전 결과 제거)
  .\tools\run-validation.ps1
  .\tools\run-tests.ps1 -Suite unit
  .\tools\run-tests.ps1 -Suite integration               # 설정했다면
  python tools/summarize-loop.py --logs .pipeline/logs   # 정본 판정
  ```
  Unity는 `clean-unity-logs.ps1` / `run-unity-*.ps1` / `summarize-loop.py --project unity`를 쓴다.
- [ ] 기능 하나가 `/new-feature` → `/auto-dev`를 거쳐 `done`까지 감
- [ ] `git status`에 비밀 파일과 로컬 설정이 없음
- [ ] `docs/ai-dev/project/BACKLOG.md`는 원본에서 복사하지 않고 `python tools/archive-features.py split-backlog --apply`로 만듦
- [ ] 동기화 방식이 정해짐(`UPSTREAM.md` 생성, 또는 일회성 선언 후 `.template-sync.json` 잔재 없음)

## 6. Part C — 재동기화(원본 개선 받기)

- **채택체에서 연 세션이 실행한다.** 원본 파생본은 앵커 커밋으로 고정된 읽기 전용 입력이다. 이
  워크스페이스에서 다른 디렉터리의 채택체로 직접 적용하지 않는다. 여기서는 대화로만 안내하고, 동기화
  가이드 파일은 만들지 않는다(소유자 2026-12-04).
- 방법: 2절과 같은 소유자 프롬프트를 채택체 세션에서 다시 실행한다. 매번 원본 전체를 다시 비교하고,
  `<last_synced>..<이번 앵커>` 로그로 이전 결정 이후 원본이 바뀌었는지 판정한다. 이전 결정은 전제가
  바뀐 것만 개별로 다시 묻고, 나머지는 「유지 제안」 묶음으로 한 번에 확인받는다. 양쪽이 바뀐 충돌은
  분류별 기본안(엔진 = 원본 + 개작 재적용, 정체성·설정·프로젝트 문서 = 채택체 유지)을 제시하고
  승인받아 적용한다. 승인 → 적용 → preflight·진리표·스모크 verify → 원장 갱신 →
  `sync(<source>): <요약> [anchor <hash>]` 커밋 순서로 진행된다. 세부 규칙은 ADOPTION.md Part C
  「Sync procedure」 1~9단계다.
- 원장에는 앵커 · 경로 맵 · 재작성(번역 등) 파일 · **의도적 개작 목록(adaptation register)** · 스킵
  결정 · 남은 차이 표 · Sync log가 들어간다. Sync log만 한 줄씩 쌓고, 나머지는 매번 현재 상태로 고쳐
  쓴다(대체된 항목은 정리). register에 올린 개작은 다음 동기화에서 원상 복구되지 않는다. 원장 골격은
  ADOPTION.md Part C에 있다.
- 현재 운영 중인 채택체(EGtoR, MyLifeDigitalTwin)의 동기화 상태는 루트 `CLAUDE.md`
  "Live adopters"에 있다.

## 7. 일상 사용(이식 후)

Claude Code를 채택체 디렉터리에서 연다.

| 하고 싶은 일 | 명령 |
|---|---|
| 기능 등록 | `/new-feature <id> "<한 줄 목표>" [--profile fast\|strict] [--host claude\|codex\|agy] [--implementer self\|external]` |
| 방향 승인(strict) | `PLAN.md`를 검토한 뒤 `/decisions <id> approved`. 손으로 Direction approval 줄을 `decision: approved`로 고쳐도 된다. fast는 요청 자체가 승인이다 |
| 루프 실행 | `/loop /auto-dev <id>` (헤드리스: `tools/orchestrate.ps1`) |
| 여러 기능 병렬 | `config.portfolio`를 켜고(권장 기준은 2절) `tools/portfolio.ps1 run` |
| 루프가 기다리는 결정 보기·답하기 | `/decisions`, `/decisions <id> <선택>` |
| fast 가정 거부 → 재작업 기능 | `/decisions <id> reject A-n` |
| 기능 종료·재개 | `/decisions <id> close dropped\|cancelled\|superseded`, `/decisions <id> reopen <stage>` |
| 수동 인수 기준 일괄 확인 | `/qa-batch` |
| 배치 게이트 보기·실행 | `/gate-batch [run]` |
| 모드·병렬도·모델 설정 | `/pipeline-settings [preset solo-fast\|team-fast\|strict]` |
| 끝난 기능 정리 | `/archive-features` → 검토 → `/archive-features apply` |

- **strict**(기본)는 문서에 적힌 절차를 그대로 따른다. **fast**는 가정을 `ASSUMPTIONS.md`에 기록하고,
  `[manual]` 인수 기준을 `/qa-batch`로 미루며, 전체 게이트를 배치(`batch_size`, 기본 3)로 돌린다.
  `strict_paths`(인증·결제·마이그레이션·보안)에 닿는 기능은 자동으로 strict로 올라간다.
- Codex 호스트는 `$new-feature` / `$auto-dev <id> --loop`, Antigravity는 `agy`의 같은 이름 skill로
  실행한다. 세부 내용은 채택체의 `docs/ai-dev/codex.md`, `agy.md`에 있다.
- 루프는 사람에게 묻지 않는다. 사람의 결정이 필요한 지점은 결정 원장에 쌓이고 `/decisions`로 답한다.

## 8. 자주 막히는 곳

- **preflight가 "no template reachable" WARN** → 정상이다. 독립 채택체의 기본 동작이다.
- **validation이 `unreadable`** → `success`가 JSON boolean이 아니거나 `checks`가 객체 목록이 아니다.
- **켜 둔 polyglot 프로젝트가 항상 FAIL** → `results_glob`에 맞는 XML이 없다. glob이나 테스트 명령을
  고치거나, SDK가 갖춰질 때까지 `enabled:false`로 둔다.
- **`.ps1` 수정 후 preflight 인코딩 검사 실패** → UTF-8 **BOM** + CRLF로 저장한다.
- **implement 단계가 BLOCK** → `impl_agent.cmd`가 비어 있다. 에이전트를 연결하거나
  `impl_backend=auto`(또는 `claude`)로 둔다. 에이전트 인증은 저장소 설정이 아니라 에이전트 자체 설정
  (`~/.codex/` 등)에서 한다.
- **번역한 스캐폴드(예: 한국어 `_TEMPLATE`)에서 모든 게이트가 실패** → `config.gate_tokens`를 설정한다
  (예: `section_approval`, `verdict_prefix`).

## 참고 문서

- 이식 절차 정본: 파생본의 `docs/ai-dev/ADOPTION.md`(Part A/B/C, DoD, FAQ, Appendix 프롬프트 사본)
- 이식·재동기화 프롬프트 원본: `프롬프트/ai-dev파이프라인채택 - 기존 프로젝트에 적용.txt`
- 파이프라인 정본: `docs/ai-dev/process.md`, `conventions.md`, `security.md`
- 워크스페이스 지도와 운영 원칙: 루트 [`CLAUDE.md`](CLAUDE.md), 개요: [`README.md`](README.md)
