# AI 개발 방법론

---

## 1. 핵심 원칙

1. **기획 우선, 코드 후순위** — Plan Mode 없이 바로 구현 금지
2. **작은 단위 루프** — 한 번에 1기능, 1시스템만
3. **검증 가능한 산출물** — 매 단계 빌드/실행 가능 상태 유지
4. **문서 = 컨텍스트** — 설계 문서가 곧 다음 세션의 프롬프트 재료
5. **커밋 자동화 허용** — auto commit 사용 가능. 단 **깨진 상태가 굳지 않도록** 커밋 게이트를 둔다 — **`verify`의 결정론적 `overall_pass` 판정**이 그 게이트다(§3.5). worktree는 미사용. **`git push`/배포는 항상 수동**
6. **세션은 짧게, 자주 리셋** — 컨텍스트가 길어지면 품질이 떨어진다. 기능 1개 = 세션 1개
7. **민감정보·금지 파일 보호** — `.env`·`*.key`·`*.pem` 등 시크릿은 읽기·출력·커밋 금지. 의존성·lock·CI 설정 변경은 사람 승인 후 진행

---

## 2. 개발 사이클

```
기획 → 설계 → 구현 → 검증 → 커밋 → 회고
  ↑________________________________|
```

### Phase 1. 기획 (Design Doc)

- 게임: `docs/ai-dev/project/GDD.md` 1개 파일로 관리
- 앱/서비스: `docs/ai-dev/project/PRD.md` 1개 파일로 관리
- 목표, 핵심 흐름(Core Loop / 주요 사용자 시나리오), 성공·완료 조건만 우선 정의
- 미정 영역(비주얼·세부 UI 등)은 placeholder로 명시

### Phase 2. 설계 (Architecture)

- Claude Code **Plan Mode**로 시스템 분해
- 출력물: `docs/ai-dev/project/ARCHITECTURE.md` (모듈, 데이터 흐름, 의존성)
- 신규 기능 추가 시 이 문서 먼저 갱신 → 이후 구현 요청

### Phase 3. 구현

- 1세션 = 1기능 (예: "로그인", "검색 모듈")
- 큰 기능은 작은 PR 단위로 쪼개서 순차 요청
- 매 구현 후 빌드/실행 확인 요청 (실패 시 같은 세션에서 해결)
- **실패 분류 → 대응:** 실패는 세 종류로 나눠 다르게 처리한다
  - **정책 위반**(시크릿 커밋·금지 파일/의존성 무단 변경 등): 재시도 금지(non-retryable) — 즉시 중단하고 사람에게 보고
  - **버그**(접근은 맞으나 구현 오류): 같은 세션에서 반복 수정
  - **잘못된 접근**(같은 접근 2회 이상 실패): 코드 수정을 멈추고 접근 변경 또는 Plan Mode 회귀로 재설계 (무한 루프 방지)

### Phase 4. 검증

- 자동 테스트 가능한 로직은 단위 테스트 동반 요청
  - 핵심 도메인 로직(계산·규칙 처리 등)뿐 아니라 **상태 전이, 영속성(세이브/로드·DB 입출력)** 등 회귀 버그가 잦은 영역도 테스트 대상에 포함
- UI/UX·체감 품질은 직접 사용 테스트 → 피드백을 다음 프롬프트에 반영
- **커버리지 최소 기준:** 모든 성공·완료 조건마다 테스트 1개 이상을 매핑한다. 자동화가 어려운 항목은 "수동 테스트 완료" 노트를 명시적으로 남겨 빈칸을 없앤다

### Phase 5. 커밋

- 커밋 메시지: `feat: 기능명`, `fix: 버그명`, `refactor: 대상` 형식
- **auto commit 허용** — 단, 깨진 상태가 굳지 않도록 게이트로 막는다(규율이 아닌 자동 게이트). **`verify`의 결정론적 `overall_pass` 판정**이 그 게이트다 — 스테이지 체크포인트는 격리 지점이고 green 보장은 verify다(§3.5)
- **롤백 기준:** 구현이 망가지면 "마지막 정상 커밋"으로 되돌린다(파이프라인에선 그 지점이 `verify` 통과 체크포인트). 따라서 커밋 시점은 항상 빌드/실행이 되는 상태여야 한다
- worktree는 사용하지 않음. **`git push`/배포는 항상 수동**

### Phase 6. 회고

- 주 1회 `docs/ai-dev/devlog.md`에 진행 상황/막힌 지점 기록
- 막힌 지점은 다음 세션 프롬프트에 컨텍스트로 포함

---

## 3. 파이프라인 — 방법론의 자동화된 실행

위 1~2장 사이클을 손으로 돌리는 대신, 동일한 루프를 에이전트로 기계화한 것이
**auto-dev 파이프라인**이다. `auto-dev-template`(원본) + 4개 파생 리포
(`auto-python-dev` / `auto-nodejs-dev` / `auto-unity-dev` / `auto-polyglot-dev`)가 같은 엔진을 공유하며,
실행 계층(언어·엔진)만 다르다. **이 장은 파이프라인 규칙의 정본 요약이다 — 아래 내용이 곧
규칙이다.** 운영 세칙(스테이지 게이트 상세·7분류 demotion 표·DoD 체크리스트·정지 조건 등)은
`auto-dev-template/docs/ai-dev/process.md`가 영어 상세 규격으로 보충한다.

> **동기화 유지(maintenance).** 이 장은 엔진 내부 규격
> `auto-dev-template/docs/ai-dev/process.md`와 **규범적으로 모순 없이 유지**해야 한다 — 이 장 =
> 한국어 요약 정본, process.md = 영어 상세 규격이므로 문장 단위 동일이 아니라 **규칙 단위
> 정합**이 기준이다. 어느 한쪽의 규칙을 바꾸면 다른 쪽도 함께 갱신한다. 이 문서는 워크스페이스 루트(= 템플릿 리포와 별개의 자체 git 리포)에 있어 템플릿의
> drift-check 거버넌스 **밖**이므로, 둘의 정합은 자동 검사 없이 **수동으로** 지킨다.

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
- 상위 변경은 **`PLAN → SPEC → DESIGN → TASKS` 순방향으로만** 흐른다. 하위가 상위를 거스르는
  변경은 **사람 게이트**를 거친다.
- 루프 구동은 `/loop /auto-dev <feature_id>` — 내장 `/loop`가 컨덕터로서 스테이지 전이를
  구동한다. 새 기능 스캐폴딩은 `/new-feature`.
- `implement` 스테이지명은 실행 계층에 따라 달라진다(Unity 파생은 `unity`).

### 3.2 역할 분리

- Claude Code는 **아키텍트 / 검증자 / 루프 컨트롤러**이며 **기본적으로 직접 기능 코드를 쓰지
  않는다**(역할 분리 — 단 `impl_backend=claude`에선 `implementer`가 구현 코드를 직접 작성). 4개
  서브에이전트로 동작한다: `planner` · `architect` · `implementer` · `reviewer`.
- 실제 기능 코드·테스트는 기본적으로 **외부 구현 에이전트(impl-agent)**가 작성한다
  (`impl_backend=codex`, 기본값) — Codex 등 코드생성 에이전트를 **MCP 서버**로 구동한다
  (`config.impl_agent.cmd`=예: `codex mcp-server`; `tools/run-impl-agent.ps1` →
  `tools/mcp_impl_driver.py`가 stdio JSON-RPC로 `cwd`=리포에서 워킹트리를 직접 편집). 에이전트가
  미배선이면(`impl_agent.cmd`가 비어 dry-run) 구현 단계는 **BLOCK**된다 — CC로의 silent fallback
  없음. 비기본 옵션 **`impl_backend=claude`**에선 `implementer` 서브에이전트가 구현 단계 코드를
  직접 작성한다(명시적 opt-in). **리소스 생성은 `impl_backend`와 무관하게 항상 외부 에이전트**가,
  **검증은 항상 독립 `reviewer`**가 담당한다. 판정은 §3.3대로 *산출물 기반*(reviewer가 워킹트리
  diff + `overall_pass`를 읽음)이라 transport와 무관하다. (구버전 CLI stdin/stdout transport +
  `IMPL_AGENT_CMD`는 제거됨; 결정론을 위해 MCP 서버는 모델 매개 tool-use가 아니라 스크립트
  드라이버로 구동.)
- **자산·파생 산출물은 손으로 편집하지 않는다.** 체크인된 생성기를 실행해 생성하며,
  *생성기 실행 + 리포트 노트*가 reviewer가 요구하는 증거다.

### 3.3 결정론적 판정 — 종료 코드가 아니다

- 통과 여부는 loop-summary JSON에 기록되는 **`overall_pass`** 하나로 결정된다.
  **종료 코드(exit code)가 아니다.**
- 산출물 누락 또는 `ran=false`는 **통과가 아니다** — "돌지 않았다"는 "통과"와 다르다.
- verify 스테이지는 판정을 읽기 **전에** tamper gate를 통과시킨다 — `tools/preflight.ps1`이 판정
  엔진 진리표 셀프테스트(`test-summarize-loop.py`)·MCP 드라이버 셀프테스트·frozen-set
  drift-check·인코딩 가드를 재실행해, 변조된 러너/서머라이저가 만든 판정을 같은 사이클에서
  기계적으로 차단한다(preflight FAIL → `blocked`, 판정을 읽지 않음).
- **회귀 판정은 기계적**이다 — 전체 스위트의 `overall_pass`로 정해지며 주관 점수가 아니다.
  단 *이 task의 AC 충족 여부*는 reviewer가 AC↔테스트 매핑으로 내리는 **판단**이고, 문서 전용
  기능(`doc_type`)은 `overall_pass`가 없어 AC↔문서 매핑으로 판정한다(회귀=결정론, per-task AC=판단).

### 3.4 비가역 실패 = 재시도 불가

2장 Phase 3의 실패 분류가 파이프라인에서 그대로 강제된다:

- **정책 위반** — 금지/참조전용(reference-only) 파일 편집, 테스트 삭제·무력화, 판정
  위조(verdict forging), 파생 산출물 수동 편집, 도메인 불변식 우회, Task Contract 스코프 이탈,
  시크릿 접근·커밋, 미승인 의존성 추가 (전체 트리거: 템플릿 `docs/ai-dev/security.md` §3).
  **재시도 불가(non-retryable)** — 즉시 중단하고 사람에게 보고.
- **버그** — 같은 세션에서 반복 수정.
- **잘못된 접근**(같은 접근 2회 이상 실패) — 코드 수정을 멈추고 접근 변경 또는 상위
  스테이지로 회귀.

### 3.5 커밋 정책

- **스테이지별 로컬 auto-commit은 ON**(소유자 동의) — 각 스테이지 전이 후 체크포인트로 로컬
  커밋해 단계별 롤백 지점을 남긴다. 체크포인트는 *격리·롤백 지점*이며 모두가 green은 아니다
  (`implement` 체크포인트는 `verify` 전에 커밋됨). **"정상(green)" 보장은 per-commit이 아니라
  `verify`의 `overall_pass` 게이트**이고, 롤백의 "마지막 정상 커밋"은 그 verify 통과 체크포인트다.
- 시크릿·금지·정책위반 diff는 체크포인트에서 제외된다.
- `git push` / 배포는 **항상 수동**이며 파이프라인에서 차단된다(`settings.json` deny).

### 3.6 수동 사이클 ↔ 파이프라인 단계 매핑

| 수동 사이클 (2장)   | 파이프라인 스테이지                        | 산출물                                              |
| ------------------- | ------------------------------------------ | --------------------------------------------------- |
| 기획 (GDD/PRD)      | `plan`                                     | `PLAN.md` (방향·범위·성공조건; 상위 `PROJECT.md`에서 파생) |
| 설계 (Architecture) | `spec` → `tasks`                           | `SPEC.md`(what) + `DESIGN.md`·`TASKS.md`(how, 프로젝트 `ARCHITECTURE.md`와 정합) |
| 구현                | `resource`(Impl #1) → `implement`(Impl #2) | 생성 자산+`RESOURCES.md`, 기능 코드·테스트 (impl-agent 작성) |
| 검증                | `verify`                                   | `overall_pass` 판정 (reviewer)                      |
| 커밋                | 스테이지별 auto-commit                     | 체크포인트 커밋 (green 보장은 `verify` 게이트)      |
| 회고                | devlog                                     | `devlog.md`                                         |

---

## 4. 세션 운용 패턴

| 상황              | 패턴                                                           |
| ----------------- | -------------------------------------------------------------- |
| 새 기능 시작      | Plan Mode → 설계안 검토 → 승인 후 구현                         |
| 버그 수정         | 재현 조건 명시 → 원인 분석 요청 → 최소 수정                    |
| 리팩토링          | 범위 명확히 한정 (전체 X, 모듈 단위 O)                         |
| 막혔을 때         | 현재 코드 + 에러 + 시도한 것 함께 제공                         |
| 2회 이상 실패     | 접근 변경 또는 Plan Mode 회귀 (같은 시도 반복 금지)            |
| 정책 위반 발생    | 즉시 중단(재시도 금지) → 사람에게 보고                          |
| 컨텍스트가 길어짐 | 현재 기능 마무리 후 세션 종료 → 새 세션에서 문서 참조로 재시작 |

---

## 5. 컨텍스트 관리

- 프로젝트 루트에 `CLAUDE.md` 작성: 코딩 컨벤션, 디렉토리 구조, 자주 쓰는 명령어
- **환경 고정:** 런타임·언어 버전·패키지 lock 정보를 `CLAUDE.md`에 명시 → 세션 간 환경 불일치 방지
- 세션 시작 시 `ARCHITECTURE.md`, `GDD.md` 혹은 `PRD.md` 참조 유도
- 장기 프로젝트는 1~2주마다 `CLAUDE.md` 최신화

---

## 6. 체크리스트 (기능 1개 완료 기준)

- [ ] 빌드/실행 성공
- [ ] 핵심 동작 수동 테스트 완료
- [ ] 회귀 잦은 영역(상태 전이·영속성 등) 테스트 확인
- [ ] 모든 성공·완료 조건에 테스트 1개 또는 수동테스트 노트 확보
- [ ] 시크릿/금지 파일 미포함 확인 (`.env`·키·인증서 미커밋, 의존성·lock 변경 시 승인)
- [ ] `ARCHITECTURE.md` 갱신 (구조 변경 시)
- [ ] 정상 동작 상태에서 커밋 완료 (`verify`의 `overall_pass` 게이트 통과)
- [ ] `git push`/배포는 수동으로 별도 수행
- [ ] devlog 1줄 기록
