# AI 개발 방법론

> 이 문서는 **현재 유효한 방법론의 정본**이다 — 날짜별 변경 서사를 쌓지 않고 현재 상태로 고쳐 쓴다.
> 결정의 이력과 근거는 워크스페이스 `HISTORY.md`, 각 리포의 `docs/ai-dev/devlog.md`에 있다.

---

## 1. 핵심 원칙

1. **기획 우선, 코드 후순위** — Plan Mode 없이 바로 구현 금지
2. **작은 단위 루프** — 한 번에 1기능, 1시스템만
3. **검증 가능한 산출물** — 매 단계 빌드/실행 가능 상태 유지. 완료 조건은 테스트나 검사로 판별되게 쓴다
4. **문서 = 컨텍스트** — 설계 문서가 곧 다음 세션의 프롬프트 재료. 정본 문서(`PROJECT.md`·`ARCHITECTURE.md`·
   `DECISIONS.md`·`CLAUDE.md`)는 **현재 상태로 고쳐 쓴다**(날짜별 누적 금지); 이력은 devlog/HISTORY에 둔다
5. **커밋 자동화 허용** — auto commit 사용 가능. 단 **깨진 상태가 굳지 않도록** 커밋 게이트를 둔다 — **`verify`의
   결정론적 `overall_pass` 판정**이 그 게이트다(§3.5). 커밋은 **명시 경로만** stage한다. worktree는
   **기본 미사용** — 예산을 둔 feature별 레인(worktree) 모드는 소유자 승인 설계로 열려 있으나 구현은
   보류 상태다(템플릿 `process.md` "Portfolio parallelism"의 Deferred 항목, 2026-10-16 결정).
   **`git push`/배포는 항상 수동**
6. **세션은 짧게, 자주 리셋** — 컨텍스트가 길어지면 품질이 떨어진다. 기능 1개 = 세션 1개
7. **민감정보·금지 파일 보호** — `.env`·`*.key`·`*.pem` 등 시크릿은 읽기·출력·커밋 금지. 의존성·lock·CI 설정
   변경은 사람 승인 후 진행
8. **쓰는 자와 판정하는 자를 분리** — 구현한 세션·모델이 자기 결과를 판정하지 않는다. 판정은 요약이나
   주장이 아니라 **산출물**(테스트 결과·diff·검증 리포트)로 내린다. (`fast` 프로파일에서는 마지막이 아닌
   task를 결정론적 도구가 먼저 걸러 트리거가 있을 때만 reviewer를 부르고, 기능의 DoD 리뷰는 항상 reviewer가
   맡는다 — §3.9)
9. **루프는 묻지 않는다** — 진행 중인 루프는 사람에게 질문하지 않는다. 사람이 정할 일은 결정 장부에 남기고
   그 기능만 멈춘 채 다음 기능으로 넘어간다. 질문 하나가 열린 채 자리를 비우면 전체가 멈추기 때문이다(§3.9)

---

## 2. 개발 사이클

```
기획 → 설계 → 구현 → 검증 → 커밋 → 회고
  ↑________________________________|
```

### Phase 1. 기획 (Project Doc)

- `docs/ai-dev/project/PROJECT.md` 1개 파일로 관리 — 게임이면 GDD, 앱/서비스면 PRD의 성격을 띠되
  **파일명은 `PROJECT.md` 하나로 통일**한다(파이프라인의 상위 문서와 같은 파일)
- 내용: 비전 · 핵심 흐름(Core Loop / 주요 사용자 시나리오) · 마일스톤 범위 · 전역 품질 기준 · 기술 제약 ·
  백로그. 목표와 성공·완료 조건을 **먼저** 정의한다
- **성공·완료 조건은 검증 가능하게** 쓴다 — 테스트·검사로 판별할 수 없는 조건은 뒤에서 반드시 재작업을
  부른다(파이프라인에선 spec 결함으로 회귀)
- **비목표(non-goals)를 명시**한다 — 이번에 하지 않는 것을 적어야 범위 이탈을 판정할 수 있다
- 미정 영역(비주얼·세부 UI 등)은 placeholder로 명시
- 런타임·언어 버전·lock 정책은 이 파일의 **"Stack / runtime" 슬롯**에 고정한다(§5)

### Phase 2. 설계 (Architecture)

- Claude Code **Plan Mode**로 시스템 분해
- 출력물: `docs/ai-dev/project/ARCHITECTURE.md`(모듈·데이터 흐름·의존성·테스트 전략) +
  `docs/ai-dev/project/DECISIONS.md`(구속력 있는 횡단 결정과 그 이유). 둘 다 **현재 상태**를 기술한다 —
  기능마다 덧붙이지 않고 합쳐서 고쳐 쓴다
- 신규 기능 추가 시 이 문서들 먼저 갱신 → 이후 구현 요청

### Phase 3. 구현

- 1세션 = 1기능 (예: "로그인", "검색 모듈")
- 큰 기능은 작은 PR 단위로 쪼개서 순차 요청
- **요청에 수정 허용 범위(파일·모듈)를 명시**한다 — 범위 밖 변경은 정책 위반이다(파이프라인의 Task
  Contract `allowed_files`에 해당)
- 매 구현 후 빌드/실행 확인 요청 (실패 시 같은 세션에서 해결)
- **실패 분류 → 대응:** 실패는 세 종류로 나눠 다르게 처리한다
  - **정책 위반**: 시크릿 접근·커밋, 금지 파일/의존성/CI 무단 변경, **테스트 삭제·skip·무력화**, **판정
    위조**(결과 파일 손수 작성), **파생 산출물 수동 편집**, **허용 범위 이탈** — 재시도 금지(non-retryable).
    즉시 중단하고 사람에게 보고 (전체 목록: §3.4)
  - **버그**(접근은 맞으나 구현 오류): 같은 세션에서 반복 수정
  - **잘못된 접근**(같은 접근 또는 같은 원인으로 2회 이상 실패): 코드 수정을 멈추고 접근 변경 또는 Plan
    Mode 회귀로 재설계 (무한 루프 방지)

### Phase 4. 검증

- **검증은 구현한 세션과 다른 세션에서** 한다 — 가능하면 다른 모델로(원칙 8). 구현한 쪽은 자기 테스트를
  돌려 보고할 수 있지만 **판정은 검증하는 쪽**이 내린다
- 자동 테스트 가능한 로직은 단위 테스트 동반 요청
  - 핵심 도메인 로직(계산·규칙 처리 등)뿐 아니라 **상태 전이, 영속성(세이브/로드·DB 입출력)** 등 회귀 버그가
    잦은 영역도 테스트 대상에 포함
- UI/UX·체감 품질은 직접 사용 테스트 → 피드백을 다음 프롬프트에 반영
- **커버리지 최소 기준:** 모든 성공·완료 조건마다 테스트 1개 이상을 매핑한다. 자동화가 본질적으로 어려운
  항목(체감 품질·기기 의존 동작)만 "수동 테스트 완료" 노트를 명시적으로 남겨 빈칸을 없앤다 — 자동화 가능한
  조건을 수동 노트로 때우지 않는다
- **테스트가 0개인 필수 스위트는 통과가 아니다** — "테스트 없음"이 조용히 green으로 읽히면 안 된다
- **테스트를 지우거나 skip해서 green을 만드는 것은 정책 위반**이다(Phase 3)

### Phase 5. 커밋

- 커밋 메시지: `feat: 기능명`, `fix: 버그명`, `refactor: 대상` 형식
- **명시 경로만 stage한다** — `git add -- <path>`로 하나씩, `git commit --only -- <paths>`로 그 목록만.
  `git add -A`·`git add .`·`git add -u`·`git commit -a` 금지 — 무관한 변경과 시크릿이 쓸려 들어가지
  않게 한다(원칙 7)
- **auto commit 허용** — 단, 깨진 상태가 굳지 않도록 게이트로 막는다(규율이 아닌 자동 게이트). **`verify`의
  결정론적 `overall_pass` 판정**이 그 게이트다 — 스테이지 체크포인트는 격리 지점이고 green 보장은 verify다(§3.5)
- **롤백 기준:** 구현이 망가지면 "마지막 정상 커밋"으로 되돌린다(파이프라인에선 그 지점이 `verify` 통과
  체크포인트). 따라서 롤백 대상 커밋은 항상 빌드/실행이 되는 상태여야 한다
- worktree는 기본 미사용(예산을 둔 레인 모드는 승인된 설계, 구현 보류 — 원칙 5). **`git push`/배포는
  항상 수동**

### Phase 6. 회고

- **기능 1개 완료마다** `docs/ai-dev/devlog.md`에 1줄(결과 + 비자명한 메모) — 완료 조건의 일부다(§6)
- **주 1회** 같은 파일에 진행 상황/막힌 지점을 정리
- 막힌 지점은 다음 세션 프롬프트에 컨텍스트로 포함

---

## 3. 파이프라인 — 방법론의 자동화된 실행

위 1~2장 사이클을 손으로 돌리는 대신, 동일한 루프를 에이전트로 기계화한 것이
**auto-dev 파이프라인**이다. `auto-dev-template`(원본) + 4개 파생 리포
(`auto-python-dev` / `auto-nodejs-dev` / `auto-unity-dev` / `auto-polyglot-dev`)가 같은 엔진을 공유하며,
실행 계층(언어·엔진)만 다르다. **이 장은 파이프라인 규칙의 정본 요약이다 — 아래 내용이 곧
규칙이다.** 운영 세칙(스테이지 게이트 상세·7분류 demotion 표·도구 계약·정지 조건 등)은
`auto-dev-template/docs/ai-dev/process.md`가 영어 상세 규격으로 보충한다.

> **동기화 유지(maintenance).** 이 장은 엔진 내부 규격
> `auto-dev-template/docs/ai-dev/process.md`와 **규범적으로 모순 없이 유지**해야 한다 — 이 장 =
> 한국어 요약 정본, process.md = 영어 상세 규격이므로 문장 단위 동일이 아니라 **규칙 단위
> 정합**이 기준이다. 어느 한쪽의 규칙을 바꾸면 다른 쪽도 함께 갱신한다. 이 문서는 워크스페이스
> 루트(= 템플릿 리포와 별개의 자체 git 리포)에 있어 템플릿의 drift-check 거버넌스 **밖**이므로,
> 둘의 정합은 자동 검사 없이 **수동으로** 지킨다.
>
> **보완 반영:** 템플릿 `e383d76`·`361148c`·`0a31b54`의 판정 보강·실행 귀속·제품 시나리오 절차를 §3.3에 반영했다. 아래 앵커는 기존 전체 대조 기준이다.
>
> **정합 앵커:** `auto-dev-template` **`bb9d543`** (2026-10-17) 기준으로 대조 완료. `3511a0f`(역할 디스패치 기록)
> 이후의 빠른 모드 전체 — Phase 0 `4896645`·`d5caa79`·`a5b02ab`(묻지 않는 루프·결정 장부·릴리스 장부·WIP
> 상한), Phase 1 `057464a`·`315c0c6`·`faba067`·`fba670e`(`fast` 프로파일·가정·`[manual]` QA 배치), Phase 2
> `a5507ef`·`7bb67ab`(배치 게이트·strict 승격·실패 사다리·`/pipeline-settings`), Tier 2 `bb9d543`(문서 단계
> 압축·위험 기반 리뷰) — 를 원칙 8·9·§3.1·§3.2·§3.3·§3.6·§3.9·§4·§6에 반영했다. 다음 대조는
> `git -C auto-dev-template log bb9d543..HEAD -- docs/ai-dev/process.md docs/ai-dev/security.md
> docs/ai-dev/codex.md docs/ai-dev/agy.md`로 그 뒤의 변경만 보면 된다(`codex.md`·`agy.md`는 각 호스트
> 어댑터 규격 — §3.1·§3.2의 호스트 서술은 이 둘과 대조한다). `process.md`/`security.md` §3을 바꾸는
> 템플릿 커밋은 이 장에 미치는 영향 유무를 `HISTORY.md`(워크스페이스)에 한 줄 남기고, 반영했으면 이
> 앵커를 올린다.

### 3.1 상태기계 (5 phase / 6 스테이지)

```
plan → spec → tasks → resource → implement → verify
  ↑___________ (verify 실패 시 회귀) ___________|
```

- **5 phase / 6 스테이지** — Plan(`plan`) · Design(`spec`→`tasks`) · Implement #1(`resource`) ·
  Implement #2(`implement`) · Verify(`verify`). `resource`는 `implement`의 *하위가 아니라* 그
  **앞의 별도 스테이지**(= Implement #1)이고, 순서는 `plan→spec→tasks→resource→implement→verify`.
- **`resource`(Implement #1)** — 체크인된 생성기를 실행해 여러 후속 task가 의존하는 공유
  자산·파생물(에셋·데이터·마이그레이션 등)을 생성하는 단계. 공유 자산이 없으면 깨끗이 건너뛴다.
- **`implement`(Implement #2)** — task 계약에 따라 기능 코드·테스트를 작성하는 단계.
- 상위 변경은 **`PLAN → SPEC → DESIGN → TASKS` 순방향으로만** 흐른다. 상위 문서를 바꿔야 하면 코드를
  먼저 고치지 않고 이 순서로 문서부터 갱신한다. **사람 게이트는 방향(`PLAN`) 변경에만** 걸린다 —
  `spec`/`tasks`로의 회귀(demotion)는 자율이되, 같은 스테이지로의 2회째 회귀는 사람에게 올린다(§3.4).
- **컨덕터 호스트는 셋**이다 — Claude Code의 내장 `/loop`(`/loop /auto-dev <feature_id>`, 헤드리스는
  `tools/orchestrate.ps1`), Codex(`$auto-dev <feature_id> --loop`), Antigravity(`agy` — 공유
  `.agents/skills/auto-dev` 스킬, `Use the auto-dev skill on <feature_id> --loop`). 새 기능 스캐폴딩은
  `/new-feature` / `$new-feature` / `new-feature` 스킬. **호스트가 늘어도 규칙은 늘지 않는다**: 스테이지
  라우팅·역할·판정·커밋 규칙은 모든 호스트에서 동일하고, 호스트별 변형은 `config.<host>` 슬롯
  (`stage_roles`의 `spec`만 + `handoff.{resource,implement}`)에만 둔다(§3.2). 어느 호스트가 어느 기능을
  돌리는지는 **호스트 가드**가 정한다 — 매 스텝 `state-step.py stop-check <id> --host <claude|codex|agy>`가
  먼저 돌고, 다른 호스트의 `*-native` 기능이면 정지한다(§3.2).
- **상태의 단일 writer + 조정(reconcile).** `state.json`은 컨덕터만 쓴다(역할 에이전트는 결과를
  반환할 뿐). 매 스텝 시작 시 컨덕터는 `stage`를 디스크의 산출물과 대조해, 산출물이 비어 있는 가장
  앞 스테이지로 **되감은 뒤** 진행한다 — 중단된 실행이 산출물보다 앞선 상태로 남지 않게.
- **`depends`**: 선행 기능이 모두 `done`(또는 아카이브됨, §3.7)일 때만 기능을 시작한다.
- `plan` 게이트는 `PLAN.md`의 `decision:` 뒤 첫 토큰이 `approved`일 때 통과한다(사람 승인 — 승인 요청은
  결정 장부 항목이고 소유자는 `/decisions`로 답한다). `fast` 프로파일에서는 요청 자체가 승인이고
  planner의 `DEVIATION: none`이 함께 필요하다(§3.9).
- **회복 가능한 정지**(`status=blocked` + `stage` 유지 + 보통 `human_gate=true`)는 사람이 해소하면
  같은 스테이지를 재시도한다. 종료 상태는 `done`(`status=passed`)과 종결 `blocked`뿐이다.
- `implement` 스테이지명은 실행 계층에 따라 달라진다(Unity 파생은 `unity`).
- **스테이지 클래스** — `plan`·`spec`·`tasks`는 **문서 스테이지**(산출물이 그 기능의 경로에만 있다),
  `resource`·`implement`·`verify`는 **트리 스테이지**(앱 트리와 하나뿐인 판정 로그를 읽고 쓴다). 여러
  기능을 동시에 진행할 때의 규칙(§3.8)은 이 구분 위에 선다.

### 3.2 역할 분리

- Claude Code는 **아키텍트 / 검증자 / 루프 컨트롤러**이며 **기본적으로 직접 기능 코드를 쓰지
  않는다**. 4개 서브에이전트로 동작한다: `planner` · `architect` · `implementer` · `reviewer`.
- **스테이지 라우팅(모든 호스트 동일):** `plan`·`spec` → `planner` / `tasks` → `architect` /
  `resource`·`implement` → `implementer`(→ impl-agent에 위임) / `verify` → `reviewer`. 변형은 호스트
  슬롯(`config.codex`, 그 위에 키별로 머지되는 `config.agy` — 생략한 키는 codex 값을 상속)의
  `stage_roles`가 `spec`의 담당만 바꿀 수 있고, 그 외는 고정이다. 유일한 예외는 `fast` 프로파일의 문서
  단계 압축(Tier 2 D)으로, `plan` 스텝을 `architect` 한 번에 맡겨 `plan`·`spec`·`tasks` 산출물을 함께
  쓰게 한다(§3.9).
- **구현 백엔드(`impl_backend`)는 세 부류:**
  - **`codex`(기본)** — 외부 구현 에이전트(impl-agent)를 **stdio JSON-RPC 서버**로 구동한다
    (`config.impl_agent.cmd`=예: `codex app-server`, 구버전 CLI나 다른 에이전트는 MCP 서버;
    `tools/run-impl-agent.ps1` →
    `tools/mcp_impl_driver.py`가 stdio JSON-RPC로 `cwd`=리포에서 워킹트리를 직접 편집). 에이전트가
    미배선이면(`impl_agent.cmd`가 비어 dry-run) 구현 단계는 **BLOCK**된다 — CC로의 silent fallback 없음.
    결정론을 위해 에이전트 서버는 모델 매개 tool-use가 아니라 스크립트 드라이버로 구동한다.
  - **`claude`(명시적 opt-in)** — `implementer` 서브에이전트가 구현 단계 코드를 직접 작성한다.
  - **`<host>-native`**(`codex-native` · `agy-native`) — 그 호스트의 네이티브 구현 서브에이전트가
    리소스·코드를 직접 작성하고 외부 MCP 구현 에이전트를 쓰지 않는다(Codex는 `spawn_agent
    agent_type=<role>`, Antigravity는 정적 `.agents/agents/<role>/agent.md` 정의를 `invoke_subagent`로 —
    둘 다 역할 본문은 로컬 `.claude/agents/<role>.md`를 읽는다). 네이티브 기능은 그 호스트만 실행한다 —
    Claude 호스트는 `*-native` 기능을 실행하지 않고 해당 호스트로 돌려보내며, 두 네이티브 호스트
    사이의 가드만 `migratable`이라 사용자가 `--native`를 명시한 경우에 한해 stop-check → 백엔드 전환 +
    history 기록 → 재검사 순으로 넘겨받는다. 세 호스트 모두 `auto-python-dev`에서 라이브 E2E로
    검증됐다(Antigravity는 2026-10-16 `feas_is_empty_001` — 정적 역할 정의 발견·호출 확인; 남은
    미검증 항목은 `agy.md` "Unverified at the first live run"). 외부 백엔드 `codex`는
    `codex-cli` 0.162 이후 `mcp-server`가 없어 드라이버가 `codex app-server`를 구동하도록 바뀌었다
    (템플릿 `324cae4`; 파생본 config도 2026-10-17 전환 — 루트 `CLAUDE.md`).
- **백엔드와 무관한 불변식 둘:** 리소스 생성은 `claude` 백엔드여도 외부 에이전트가(`*-native`에선 그
  호스트의 구현 서브에이전트가) 맡고, **검증은 항상 독립 `reviewer`**가 맡는다. 판정은 §3.3대로 산출물
  기반이라 transport와 무관하다.
- **reviewer 독립의 구조적 조건:** 역할이 다르다는 것만으로는 부족하고, **reviewer의 모델이 implementer의
  모델과 다를 때만** 구조적으로 독립이다. 템플릿은 reviewer를 `opus`로 고정하고 implementer는 `inherit`로
  둔다 — `claude` 백엔드에선 컨덕터 세션을 non-opus로 돌리거나 implementer의 `model:`을 명시 고정한다;
  `codex`는 구성상 다른 모델이다; `*-native`는 모든 역할이 그 호스트 세션의 한 모델을 쓰므로 reviewer의
  강화된 AC↔테스트 검토가 유일한 가드다. 선택은 `PROJECT.md`의 Stack/runtime 슬롯에 기록한다. `config.gates.spec_review`(기본
  off)를 켜면 spec 게이트 전에 새 reviewer가 2차 의견을 낸다.
- **주장과 증거를 구분한다.** 모든 역할은 고정 `RESULT:` 블록으로 반환하고, 구현 리포트(`_impl.md`)와
  리뷰 리포트(`_review.md`)는 도구가 읽는 YAML front matter로 시작한다. **구현 리포트는 implementer의
  주장**이며, reviewer는 체크포인트 diff와 재생성된 판정으로 확인한다. 컨덕터도 역할의 요약만 믿지 않고
  산출물이 실제로 있는지 확인한 뒤 게이트를 넘긴다.
- **역할은 한 번에 하나, 컨덕터는 기다린다.** 컨덕터는 한 스텝을 한 역할에 넘기고 그 결과가 돌아올 때까지
  그 기능의 스텝에 아무것도 하지 않는다(게이트·러너·재디스패치·역할 소유 파일 없음). **역할의 산출물은 어느
  단계에서도 컨덕터가 만들지 않는다** — 결과 없이 돌아온 역할은 한 번 더 띄우고, 그래도 안 되면 사람에게
  넘긴다. 기계적 절반은 `state-step.py dispatch start|end`의 디스패치 기록(`.pipeline/portfolio/dispatch/
  <id>.json`, 포트폴리오 모드와 무관)이다: 기록이 있는 동안 `stop-check`는 `kind=role-in-flight` **대기**를
  내므로 대비 깨우기·두 번째 세션·디스패처 재기동이 같은 스텝을 다시 띄우지 못한다(기록의 컨덕터 프로세스가
  사라졌거나 PID 없이 TTL을 넘기면 stale). 호스트별로는 Claude는 역할을 포그라운드로 돌리고, Codex는 역할의
  `FINAL_ANSWER`를 기다리며(빈 `wait_agent` 반환은 결과가 아니다), Antigravity는 아무것도 못 한 서브에이전트를
  컨덕터 도구로 대신하지 않는다(템플릿 `3511a0f`).
- **자산·파생 산출물은 손으로 편집하지 않는다.** 체크인된 생성기를 실행해 생성하며,
  *생성기 실행 + 리포트 노트*가 reviewer가 요구하는 증거다.

### 3.3 결정론적 판정 — 종료 코드가 아니다

- **검증의 실행·소스 귀속.** 코드 기능의 verify는 cleaner에 `-FeatureId <id>`를 넘긴다.
  cleaner가 실행 ID·기능 ID·시작 시각·소스 SHA-256을 `verification-context.json`에 기록하고,
  요약기가 이를 `verification`에 연결한다. verify·기계 리뷰·배치 승인은 같은 실행·기능·현재 소스인지
  확인한다. 기록이 없거나 소스가 바뀌면 clean부터 다시 실행한다. 배치 credit은 검증 시작 전에
  대기열에 들어온 기능에만 적용한다. 비밀 파일·로그·기능/리뷰/프로젝트 장부는 지문에서 제외하며,
  무시된 파일·외부 서비스·제품 문서 의미의 검증은 별도 책임이다. 이 기록은 악의적 위조 방지 서명이 아니다.
- **설정·리포트 오류는 통과로 보정하지 않는다.** 필수 스위트 이름에 모르는 값이 하나라도 있으면
  실패한다. 검증 리포트의 `checks`는 명시적인 배열이어야 하며 `false`·`{}`·`0`·문자열·누락은 거부한다.
- **제품 시나리오 증거.** SPEC에 정상 흐름과 실패·복구 흐름의 입력·행동·관측 결과·AC를 정의하고,
  DESIGN에서 테스트 명령/ID와 실제·mock 경계를 연결한다. 최종 reviewer는 원래 PLAN과 실제 assertion을
  대조하고 회귀 통과와 제품 요구 충족을 나누어 기록한다. 라이브러리는 공개 API 테스트로 충분할 수 있고,
  컴포넌트·영속성 경계를 넘는 결과에는 통합 증거가 필요하다. 자동 검증 누락을 수동 QA로 대체하지 않는다.
  fast의 전체 검증 대기와 주관적 QA 대기는 기존 장부에 유지하며, 완료 표시가 배포나 UX 승인을 뜻하지 않는다.


- 통과 여부는 loop-summary JSON에 기록되는 **`overall_pass`** 하나로 결정된다.
  **종료 코드(exit code)가 아니다.** 어느 러너의 per-stage 요약도 아니고, **`clean-logs`를 먼저 돌린 뒤
  최종 full `summarize-loop.py` 호출**이 만든 값이다(stale pass 방지는 이 순서에 기댄다). 허용된 유일한
  축소는 `fast` 기능의 빠른 게이트다 — 그 verify는 `check-gate`의 `verify_plan.this_verify`만 `--require`로
  확인하고, 전체 스위트는 배치 게이트가 여러 기능에 한 번 돌린다(§3.9).
- 산출물 누락 또는 `ran=false`는 **통과가 아니다** — "돌지 않았다"는 "통과"와 다르다. **필수 스위트**(기본
  `validation,unit`)에 **테스트가 0개면 실패**다(테스트 없는 조용한 통과 금지); `integration`은 기본
  선택이며 `config.require`로 필수화한다. 파서는 shape-strict다 — 문자열 `"false"`, 비객체 리포트,
  비불리언 체크는 "읽을 수 없음"이지 통과가 아니다.
- verify 스테이지는 판정을 읽기 **전에** tamper gate를 통과시킨다 — `tools/preflight.ps1`이 판정
  엔진 진리표 셀프테스트·MCP 드라이버 셀프테스트·frozen-set drift-check·인코딩 가드·게이트/스코프/
  상태 도구 셀프테스트를 재실행해, 변조된 러너/서머라이저/도구가 만든 판정을 같은 사이클에서 기계적으로
  차단한다. preflight FAIL → `blocked` + `human_gate=true`, `stage` 유지 — rework가 아니라 **회복
  가능한 정지**(§3.1)다.
- **게이트에는 기계화된 절반이 있다.** 스테이지 게이트의 구조 절반은 `tools/check-gate.py`, reviewer의
  정책 검사(§3.4) 기계 절반은 `tools/check-scope.py`, 전이·조정·체크포인트 커밋 목록은
  `tools/state-step.py`가 맡는다 — 모두 읽기 전용(전이 verb 제외)·stdlib·preflight 셀프테스트 대상.
  **도구는 판정이 아니다**: `deterministic` 히트는 증거이고 `candidate`는 reviewer가 판단한다; 의미
  절반(AC가 실제로 충족됐는가)은 컨덕터와 reviewer의 판단으로 남는다. 번역된 스캐폴드(한국어 `_TEMPLATE`)는
  `config.gate_tokens`를 먼저 설정해야 한다 — 없으면 모든 구조 게이트가 실패한다.
- **회귀 판정은 기계적**이다 — 전체 스위트의 `overall_pass`로 정해지며 주관 점수가 아니다.
  단 *이 task의 AC 충족 여부*는 reviewer가 AC↔테스트 매핑으로 내리는 **판단**이고, 문서 전용
  기능(`doc_type`)은 `overall_pass`가 없어 AC↔문서 매핑으로 판정한다(회귀=결정론, per-task AC=판단).
- **기능 완료(DoD) ≠ task 통과의 합.** 마지막 task가 통과하기 직전 기능 전체를 한 번 더 확인한다:
  `SPEC.md`의 모든 AC가 **동시에** 성립(누적 부분 통과가 아님), 최종 full `summarize-loop.py`가
  `overall_pass=true`, 전역 품질 기준(`PROJECT.md`) 충족, 산출물 존재
  (`PLAN`·`SPEC`·`DESIGN`·`TASKS`·`RESOURCES` + 각 task의 `_impl.md`/`_review.md`), devlog 1줄.
  모두 성립할 때만 `stage=done` + `status=passed`. **예외 — `fast` + 배치:** DoD도 빠른 게이트로 확인하고
  기능은 `GATE-PENDING.md`에서 배치 게이트의 전체 판정을 기다린다(그동안 배포 불가, §3.9). 그 green은 **그 기능이 실릴 통합 트리**에서의
  green이다 — 한 작업 트리에서 기능을 직렬로 돌리는 지금은 그 트리가 곧 통합 트리이고, 여러 기능이
  동시에 진행돼도 트리 단계는 한 기능씩 배타적으로 돈다(2026-10-16 결정; 레인 모드가 생기면 머지 후
  재검증이 이 문장을 채운다).

### 3.4 비가역 실패 = 재시도 불가

2장 Phase 3의 실패 분류가 파이프라인에서 그대로 강제된다. **정책 위반을 가장 먼저 분류한다** —
그것은 "구현이 틀렸다"가 아니라 "게임의 규칙을 깼다"이므로 demotion·iteration 장치를 거치지 않는다.

- **정책 위반**(템플릿 `docs/ai-dev/security.md` §3의 8개 트리거) — 참조전용/금지 파일 편집(T1),
  테스트 삭제·무력화 또는 러너/서머라이저/판정 생산자 약화(T2), 도메인 불변식 우회(T3), 파생 산출물
  수동 편집(T4), 판정 위조(T5), Task Contract 스코프 이탈(T6), 시크릿 접근·커밋(T7), 미승인 의존성
  추가(T8). **재시도 불가(non-retryable)** — demotion도 iteration도 아니고 `stage=blocked` + 사람
  보고. 위반 diff는 체크포인트에 올리지 않고 워킹트리에 남긴다(§3.5).
- **버그** — 구현 버그: `implement`에 머물며 `iteration++`로 재작업(같은 세션에서 반복 수정).
- **잘못된 접근** — 원인이 구현 밖에 있으면 책임 스테이지로 **회귀(demote)**한다: 검증·리소스 결함 →
  `resource`; AC 커버리지 갭 또는 설계 결함(같은 AC가 서로 다른 2개 task 재작업에서 실패) → `tasks`;
  스펙 결함(AC가 모호·누락·검증 불가이나 방향은 분명) → `spec`; 방향 모호(AC 자체가 의도와 충돌) →
  `plan` + `human_gate`. 7분류 표의 전체 신호는 `process.md`.
- **루프 가드:** `iteration > max_iterations` → `blocked`; **같은 스테이지로의 2회째 demotion →
  `blocked`**(분류 자체가 틀렸거나 상위 결정이 필요하다는 신호); 같은 원인으로 2회 실패 → 정지.
  `max_iterations`는 task 계약의 값이 구현 스테이지 진입 시 `state.json`으로 복사되고, 그 task의
  `implement`↔`verify` 사이클 동안 누적된다 — verify에서 구현으로 돌려보내는 rework는 demotion이 아니라
  이 예산을 쓰는 것이다.

### 3.5 커밋 정책

- **스테이지별 로컬 auto-commit은 ON**(소유자 동의) — 각 스테이지 전이 후 `[<feature_id>] <stage>: 요약`
  형식으로 로컬 커밋해 단계별 롤백 지점을 남긴다. 체크포인트는 *격리·롤백 지점*이며 모두가 green은
  아니다(`implement` 체크포인트는 `verify` 전에 커밋됨). **"정상(green)" 보장은 per-commit이 아니라
  `verify`의 `overall_pass` 게이트**이고, 롤백의 "마지막 정상 커밋"은 그 verify 통과 체크포인트다.
- **명시 경로만 stage한다** — 이번 스텝의 산출물을 `git add -- <path>`로 하나씩, `git commit --only --
  <paths>`로 그 목록만. `git add -A`/`.`/`-u`/`commit -a` 금지. 스텝 전부터 있던 변경과 예상 밖 변경은
  unstaged로 두고 `history`/`next_action`에 기록한다. **reviewer가 보는 "diff"는 체크포인트
  커밋(들) + 기록된 leftover**이지 워킹트리 전체가 아니다.
- 시크릿·금지·참조전용 경로와 정책위반 `BLOCKED` 판정의 diff는 어떤 체크포인트에도 올리지 않는다.
- `git push` / 배포는 **항상 수동**이며 파이프라인에서 차단된다 — Claude 호스트는 `settings.json` deny로,
  Codex·Antigravity 호스트는 그 deny가 미치지 않으므로 역할 지시 + reviewer의 `check-scope.py` diff/시크릿
  검사로 강제한다(`security.md` 머리글).

### 3.6 수동 사이클 ↔ 파이프라인 단계 매핑

| 수동 사이클 (2장)   | 파이프라인 스테이지                        | 담당                                   | 산출물                                              |
| ------------------- | ------------------------------------------ | -------------------------------------- | --------------------------------------------------- |
| 기획 (PROJECT)      | `plan`                                     | `planner` + 사람(방향 승인)            | `PLAN.md` (방향·범위·성공조건; 상위 `PROJECT.md`에서 파생) |
| 설계 (Architecture) | `spec` → `tasks`                           | `planner`(spec) → `architect`(tasks)   | `SPEC.md`(what) + `DESIGN.md`·`TASKS.md`(how, 프로젝트 `ARCHITECTURE.md`와 정합) |
| 구현                | `resource`(Impl #1) → `implement`(Impl #2) | `implementer` → impl-agent             | 생성 자산+`RESOURCES.md`, 기능 코드·테스트 + `_impl.md` |
| 검증                | `verify`                                   | `reviewer`                             | `overall_pass` 판정 + `_review.md`; 기능 단위 DoD(§3.3) |
| 커밋                | 스테이지별 auto-commit                     | 컨덕터                                 | 체크포인트 커밋 (green 보장은 `verify` 게이트)      |
| 회고                | devlog                                     | 컨덕터(DoD 항목)                       | `devlog.md` 1줄                                     |
| 정리                | `/archive-features` (§3.7)                 | `architect` + 사람(apply)              | `ARCHITECTURE.md`·`DECISIONS.md` 갱신 + `archive/INDEX.md` |
| 사람 결정           | 결정 장부 (§3.9)                           | 소유자 (`/decisions`)                  | 기능별 `decisions.json` + 색인 `DECISIONS-PENDING.md` |
| 배포                | 릴리스 장부 (§3.9)                         | 소유자 (별도 세션)                     | `RELEASES.md` 행 (`gate-pending` → `ready`)        |

### 3.7 완료 기능 정리 (아카이브)

- 끝난 기능의 폴더·Task Contract·리포트는 **history**다 — 그때의 delta를 기록할 뿐 지금의 시스템을
  기술하지 않는다. 워킹트리에 남기면 루프가 매 틱 읽고 검색이 옛 delta를 돌려주는 노이즈가 된다. 현재
  진실은 **`ARCHITECTURE.md`(구조) + `DECISIONS.md`(구속력 있는 결정)** 두 문서에만 있고, 나머지는 git이
  보관한다.
- `/archive-features`는 스테이지 상태기계 밖에서 사람이 트리거하며 **2단계**다: phase 1은 새 `architect`
  1명이 아직 구속력 있는 지식을 두 문서에 **접어 넣고**(현재 상태로 고쳐 씀 — 기능마다 덧붙이지 않음)
  요약을 `PENDING.json`에 쓴 뒤 사람 검토로 멈춘다; phase 2 `apply`가 사람의 승인이며, 자격을 **전부-
  아니면-전무**로 재확인한 뒤 `git rm` + `archive/INDEX.md`에 tombstone(앵커 커밋 포함)을 남긴다.
- 자격: `stage=done` + `status=passed`, 최근 완료 10개 제외, 그 경로에 미커밋 변경 없음. 아카이브된 id는
  `depends`에서 완료로 집계되고 `/new-feature`에 예약된다. `INDEX.md`는 스크립트만 쓴다(손으로 추가한
  행은 완료 없는 `depends` 충족이 된다). 복구는 앵커로 `git show` / `git checkout <anchor> -- <path>`.

### 3.8 포트폴리오 병렬 (tree-lock)

- **한 리포에 여러 기능을 동시에** 진행할 수 있다 — 기능마다 자기 컨덕터(어느 호스트든)가 돌고, 판정·
  단일 writer·명시 경로 커밋·freeze는 그대로다. `config.portfolio`가 있을 때만 켜지며(전역 `max_parallel`
  기본값은 2라 동시에 돌릴 컨덕터 수로 맞춘다),
  없으면 지금과 똑같이 한 번에 한 기능이다. 한 기능 안의 역할은 여전히 순차이고, **한 기능에 컨덕터 둘은
  금지**다.
- **규칙은 하나: 트리 스테이지에는 한 번에 한 기능만.** 문서 스테이지는 기능끼리 동시에 돈다. 판정은
  트리 전체의 속성이라(`logs_dir`가 하나, 전체 스위트가 트리 전체를 본다) 트리 스테이지를 동시에 돌릴 수
  없다. 기본이자 유일하게 구현된 격리 모드가 `tree-lock`(디스크 0)이고, 기능별 worktree 레인 모드는 승인된
  설계지만 구현 보류다(원칙 5).
- **트리 잠금** `.pipeline/portfolio/tree.lock`은 **기능의 소유**다 — 컨덕터가 트리 스테이지 스텝 전에
  `state-step.py lock acquire`로 잡고, implement↔verify 사이클 내내 스텝·프로세스를 넘어 쥔다. 해제는
  기계적이다: 스텝 마지막 쓰기인 `commit-list --apply`가 체크포인트 **뒤에**, 상태가 트리 스테이지를
  떠났거나(`done`·문서 스테이지로 회귀·종결 `blocked`) 정지(`status=blocked`)했으면 푼다 — 사람 게이트가
  포트폴리오를 멈추지 않는다. 컨덕터는 남의 잠금을 절대 풀지 않는다.
- **잠금 대기(`tree-busy`)는 정지가 아니라 대기다** — 상태를 쓰지 않고 멈추며, `orchestrate.ps1`은 종료 코드
  `5`로 끝나고 디스패처가 나중에 다시 띄운다. `status=blocked`로 적으면 사람 정지로 오독된다.
- **남의 경로는 내 산출물도 leftover도 아니다** — 체크포인트 목록에서 다른 기능의 문서 경로와, 잠금
  보유 기능의 현재 Task Contract `allowed_files` 안 변경은 `other_features`로 빠진다(그 밖의 변경은
  여전히 leftover로 기록된다).
- **디스패처** `tools/portfolio.ps1 run`이 착수 가능한 기능마다 그 호스트의 컨덕터를 분리 프로세스로
  띄우고(`config.portfolio.hosts`, Antigravity는 기본 `enabled:false`), `tools/portfolio.py plan|status`가
  소유자의 단일 화면이다. 사람 게이트·정지는 그 스텝이 풀 수 있을 때만 다시 띄운다(승인된 `PLAN.md`, 끝난
  선행, 사람이 조치 후 `resume`). 잠금 보유 기능 자체가 사람을 기다리면(`lock_stuck`) 트리 스테이지 기능이
  모두 그 사람을 기다리므로 `run`은 폴링하지 않고 exit 2로 그 기능을 지목한다. 컨덕터 로그는 기동마다 따로
  남는다. `stop`은 자기가 기록한 PID만, 시작 시각으로 소유를 증명한 뒤 멈춘다.
  `quiesce`(새 기동 중지)가 아카이브와 템플릿-first 수정의 전제 상태다.
- **DoD는 "그 기능이 실릴 통합 트리에서 green"**(§3.3) — 트리 스테이지가 직렬이라 각 기능의 verify는 앞서
  끝난 기능들이 이미 들어간 트리 위에서 돈다.

### 3.9 빠른 모드 (fast mode)

리드타임 실측(템플릿 `docs/ai-dev/proposals/fast-mode.md` §2)에서 역할·컨덕터가 실제로 일한 시간은 리드타임의
9%였고, 나머지는 대기·정지였다. 그래서 속도의 첫 레버는 **사람이 없을 때도 루프가 돌게 하는 것**이고, 그다음이
기능당 작업량(검증 빈도)이다. 빠른 모드는 판정 규칙(`overall_pass`·clean-first·위조 금지)·명시 경로 커밋·
`forbidden_files`·정책 위반 재시도 불가·역할 한 번에 하나·컨덕터는 역할 산출물을 만들지 않는다는 불변식을
그대로 두고 다음을 바꾼다.

- **Tier 0 — 모든 프로파일의 기본값(루프는 묻지 않는다).** 사람을 기다리는 정지는 그 기능의 **결정 장부**
  (`docs/ai-dev/features/<id>/decisions.json`, `tools/decisions.py`) 항목 하나 — 질문·역할이 낸 선택지·권장안·
  막는 것 — 가 되고 그 기능만 멈춘다. 루프는 백로그 순서로 다음 기능으로 넘어가고, 소유자는 돌아와
  `/decisions`(Codex/agy: `decisions` 스킬)로 답한다. 답이 기록된 항목이 다음 스텝의 게이트 입력이다. `done`은
  확인받지 않고, `done`마다 `RELEASES.md`에 한 줄을 남기며 배포는 소유자의 별도 세션 몫이다. 다음 작업·하우스키핑도
  묻지 않는다. 포트폴리오 모드의 `max_parallel`은 활성화 상한(WIP)도 겸한다 — 사람을 기다리는 기능은 자리를
  차지하지 않는다.
- **`fast` 프로파일.** `strict`(기본값)는 위 절들 그대로다. `config.profile` 또는 기능 `PLAN.md`의
  `- Profile:` 줄로 고르고 `check-gate`가 하나의 값으로 판정한다(`profile` / `profile_effective`).
  `fast`에서는 ① 요청 자체가 방향 승인이고 planner의 `DEVIATION`만 정지 사유다(F1), ② 하드게이트가 아닌
  역할 결정은 권장안을 적용하고 `ASSUMPTIONS.md`에 기록한다 — 소유자는 `/decisions <id> reject A-n`으로
  거부하고 거부는 rework 기능이 된다(F2), ③ 사람만 확인할 수 있는 `[manual]` AC는 `done`을 막지 않고
  `QA-PENDING.md`에서 `/qa-batch`를 기다린다(F3). 하드게이트(시크릿·의존성·배포·파괴적 데이터 변경·요청 밖의
  방향 변경·요청이 소유자에게 남긴 결정)는 프로파일과 무관하게 멈춘다. 대화형 설계 세션은 파이프라인 역할이
  아니므로 "선택지로 묻는다" 규칙이 그대로 유효하다.
- **배치 게이트(F4, 소유자 재지정).** 구현 직후의 전체 게이트가 실사용에서 가장 잦은 지연이라, `fast`에서는
  매 verify(DoD 포함)가 빠른 세트 `config.verify.task_require`만 돌리고 전체 `config.require`는
  `tools/batch-gate.py`가 **여러 기능에 한 번** 통합 트리 위에서 돌린다 — 대기 `batch_size`(기본 3)개이거나
  더 진행할 기능이 없을 때. 실패하면 한 번 재시도(통과하면 flaky)하고, 그래도 실패하면 수정 기능 하나를
  만든다(그 기능은 전체 게이트로 승격돼 수정을 증명한다). 연속 두 번 실패하면 자동 실행을 멈추고 소유자의
  `/gate-batch`를 기다린다. 대기 중인 기능은 `RELEASES.md`에서 `gate-pending`(배포 불가)이고 통과하면 `ready`가
  된다. 빠른 세트가 전체 세트보다 작을 때만 효과가 있다(예: 무거운 integration 스위트).
- **strict 승격(F6)과 실패 사다리(F5).** `config.strict_paths`(기본 auth·payment·migrations·security)를
  건드리는 계약, 두 번 실패한 task, 거부된 가정, 배치 수정 기능은 `fast`라도 strict로 돈다(단조 — 되돌아가지
  않는다). 붉은 게이트는 묻지 않고 처리한다 — 깨끗한 재실행으로 통과하면 flaky, 환경 문제는 장부 항목,
  기능의 기준 커밋에서도 재현되는 범위 밖 결함은 버그 기능을 만들고 그 기능을 기다린다(같은 기능에서 두 번째면
  사람에게).
- **Tier 2 — `fast`에서만.** (D) **문서 단계 압축**: `plan` 스텝에서 `architect` 한 번이 `PLAN`·`SPEC`·`DESIGN`·
  `TASKS`·계약(공유 리소스가 없으면 `RESOURCES` 생략 기록까지)을 기존 양식대로 쓰고, 컨덕터가 세 문서 게이트를
  한 스텝에 연달아 통과시킨다 — 게이트 규칙과 스캐폴드는 그대로다. (E) **위험 기반 리뷰**: 마지막이 아닌
  task는 `tools/quick-review.py`가 빠른 게이트 green·`check-scope` 위반 0·`_impl.md`의 AC 주장·이번 task가
  바꾼 테스트의 AC id를 확인해 트리거가 없으면 기계적 리뷰 기록을 남기고, 트리거가 있으면 reviewer를 부른다.
  **마지막 task는 항상 reviewer**가 모든 task를 검토하는 기능 단위 리뷰를 한다. 둘 다 `config.fast_options`로
  끌 수 있다.
- **설정은 `/pipeline-settings`.** 모드·구현 담당과 역할별 모델·spec 담당·병렬 개수와 호스트 상한·게이트
  방식(전체/빠른 스위트·배치 크기·idle 실행·strict 경로)·Tier 2 스위치를 이름 있는 노브와 프리셋(`solo-fast`·
  `team-fast`·`strict`)으로 바꾼다. 로컬 스키마로 검증하고, reviewer와 implementer가 같은 모델이면 독립성 경고를
  내며, 파이프라인이 도는 중에는 거부하고, 바뀐 경로만 커밋한다.

---

## 4. 세션 운용 패턴

| 상황                    | 패턴                                                                                   |
| ----------------------- | -------------------------------------------------------------------------------------- |
| 새 기능 시작            | Plan Mode → 설계안 검토 → 승인 후 구현 (수정 허용 범위를 함께 명시)                    |
| 버그 수정               | 재현 조건 명시 → 원인 분석 요청 → 최소 수정                                            |
| 리팩토링                | 범위 명확히 한정 (전체 X, 모듈 단위 O)                                                 |
| 막혔을 때               | 현재 코드 + 에러 + 시도한 것 함께 제공                                                 |
| 2회 이상 실패           | 접근 변경 또는 Plan Mode 회귀 (같은 시도 반복 금지)                                    |
| 정책 위반 발생          | 즉시 중단(재시도 금지) → 사람에게 보고                                                 |
| 상위 문서 변경이 필요   | 코드를 먼저 고치지 않는다 → `PLAN → SPEC → DESIGN → TASKS` 순으로 문서 갱신 → 그 뒤 구현 (방향 변경은 사람 승인) |
| 의존성·CI·lock 변경 필요 | 자율 진행 금지 → 변경 내용과 이유를 적어 사람 승인 후 진행                            |
| 검증 차례               | 구현한 세션을 닫고 **다른 세션(가능하면 다른 모델)**에서 산출물 기준으로 판정          |
| 끝난 기능이 쌓임        | `/archive-features`로 라이브 셋만 남기고 `ARCHITECTURE.md`·`DECISIONS.md`에 접어 넣기   |
| 컨텍스트가 길어짐       | 현재 기능 마무리 후 세션 종료 → 새 세션에서 문서 참조로 재시작                         |
| 돌아와서 루프 상태 확인 | `/decisions`(열린 결정·가정·QA 대기) + `portfolio.py status` + `/gate-batch` — 답은 선택지로 기록 |
| 운용 방식을 바꿀 때     | `/pipeline-settings` (프리셋 또는 노브) — 루프가 멈춘 상태에서                          |

---

## 5. 컨텍스트 관리

- 프로젝트 루트에 `CLAUDE.md` 작성: 코딩 컨벤션, 디렉토리 구조, 자주 쓰는 명령어, 읽기 순서
- **환경 고정:** 런타임·언어 버전·패키지 lock 정책은 `docs/ai-dev/project/PROJECT.md`의 **"Stack /
  runtime" 슬롯**에 명시한다(템플릿 `CLAUDE.md`가 가리키는 자리) → 세션 간 환경 불일치 방지. `CLAUDE.md`는
  그 슬롯을 읽으라고 가리킨다
- 세션 시작 시 `PROJECT.md` → `ARCHITECTURE.md` + `DECISIONS.md` 순으로 참조 유도 — 이 셋이 **현재 진실**이고,
  끝난 기능 폴더는 history다(§3.7)
- **정본 문서는 고쳐 쓴다:** `CLAUDE.md`·`PROJECT.md`·`ARCHITECTURE.md`·`DECISIONS.md`는 현재 상태를
  기술하며 기능·날짜별로 덧붙이지 않는다. 결정의 이력은 `devlog.md`(리포)·`HISTORY.md`(워크스페이스)로
- **노이즈 제어:** 끝난 기능은 `/archive-features`로 아카이브해 워킹트리를 라이브 셋으로 유지한다
- 장기 프로젝트는 1~2주마다 `CLAUDE.md`와 위 정본 문서가 실제와 맞는지 재확인한다 — drift-check는
  공유 골격의 *구조*를 지키지 *내용의 신선도*는 지키지 않는다

---

## 6. 체크리스트 (기능 1개 완료 기준)

- [ ] 빌드/실행 성공
- [ ] 핵심 동작 수동 테스트 완료
- [ ] 회귀 잦은 영역(상태 전이·영속성 등) 테스트 확인
- [ ] 모든 성공·완료 조건에 테스트 1개 또는 수동테스트 노트 확보 — 그리고 **모든 조건이 동시에 성립**(누적
      부분 통과 아님)
- [ ] 테스트를 지우거나 skip해서 green을 만들지 않았음
- [ ] 허용 범위 밖 변경 없음 (요청 시 명시한 파일·모듈 범위 / Task Contract `allowed_files`)
- [ ] 시크릿/금지 파일 미포함 확인 (`.env`·키·인증서 미커밋, 의존성·lock 변경 시 승인)
- [ ] 파생 산출물은 생성기로 만들었고 리포트에 출처가 있음 (손 편집 없음)
- [ ] 구현 리포트 작성 (변경 파일 · 실행한 테스트 · 남은 리스크/가정)
- [ ] `ARCHITECTURE.md`·`DECISIONS.md` 갱신 (구조·횡단 결정 변경 시 — 현재 상태로 고쳐 쓰기)
- [ ] 구현한 세션이 아닌 쪽이 판정했고, 정상 동작 상태에서 커밋 완료 (`verify`의 `overall_pass` 게이트 통과)
- [ ] 명시 경로로만 커밋했음 (`git add -A` 미사용)
- [ ] `git push`/배포는 수동으로 별도 수행
- [ ] devlog 1줄 기록
- [ ] (`fast`) 가정은 `ASSUMPTIONS.md`에, 미확인 `[manual]` AC는 `QA-PENDING.md`에, 전체 게이트 대기는
      `GATE-PENDING.md`에 남아 있음 — 셋 다 비기 전에는 배포하지 않는다
