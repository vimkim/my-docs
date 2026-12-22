# 150만 LOC C/C++ DBMS(CUBRID)에 CodeWiki를 도입하는 이유

작성일: **2026-12-22** (KST)
대상 독자: 대형 C/C++ 엔진 개발·리뷰를 맡는 시니어 엔지니어
기준 코드베이스: [`CUBRID/cubrid`](https://github.com/CUBRID/cubrid) `develop` (`src/` 1,364파일, 약 155만 LOC, 기준 커밋 `ee957d8b63`)

관련 문서: [대규모 코드베이스 위키·분석서 생성 도구 비교](2026-12-22-repo-wiki-tools-landscape.md) · [코드 이해·중복 탐지·리팩터링 도구](2026-11-13-code-intelligence-refactoring-tools.md)

---

## 1. 한 줄 요약 및 기존 도구와의 역할 분담

> **`clangd`/`ctags`가 "심볼 → 정의·참조"라는 점(point) 단위 탐색 도구라면, CodeWiki 기반 엔진 위키는 수만 줄짜리 레거시 C 파일과 신규 C++17 모듈을 가로지르는 아키텍처·불변식(invariant)·컴파일 모드 경계를 커밋 단위로 동기화해 두는 "엔진 지도"이자, 사람과 코딩 에이전트가 함께 쓰는 공용 컨텍스트 계층입니다.**

대형 C/C++ 코드베이스에서는 IDE나 정적 인덱스 도구가 이미 존재합니다. CodeWiki 기반 위키는 이 도구들을 대체하는 것이 아니라, 기존 도구가 답하지 못하는 **모듈 경계와 횡단 프로토콜** 계층을 메웁니다.

| 구분 | 탐색 단위 | 대형 단일 `.c` 내부 구조 분해 | 횡단 불변식·빌드 모드 경계 | 최신성 유지 | AI 에이전트 연동 |
| --- | --- | --- | --- | --- | --- |
| `clangd` / `ctags` / `rg` | 심볼·텍스트 점 단위 | 불가 (호출 추적에 의존) | 미제공 (`#ifdef` 별도 해석 필요) | 실시간 (빌드 기반) | MCP/CLI 보조 탐색용 |
| Doxygen | 파일·함수 시그니처 나열 | 약함 (주석 품질에 종속) | 미제공 | 빌드 시 재생성 | 컨텍스트 효율 낮음 |
| 수기 사내 위키 | 문서 작성자 기억 범위 | 작성 시점에만 유효 | 우수하나 작성자 의존 | 빠르게 stale화 | 검색·구조화 일관성 부족 |
| **CodeWiki 기반 엔진 위키** | **서브시스템·컴포넌트 계층** | **AST 의존성 그래프 기반 분해** | **선언적 지침으로 명시화** | **`git diff` 기준 증분 갱신** | **스킬·HTTP API·`llms.txt`** |

---

## 2. 동작 구조 한눈에 보기

엔진 소스 저장소를 직접 오염시키지 않고, 별도 위키 저장소에서 선언적 모듈 정의(`wiki-modules.toml`)와 [FSoft-AI4Code/CodeWiki](https://github.com/FSoft-AI4Code/CodeWiki) v2.0의 계층 분석·증분 갱신 파이프라인을 결합해 운영합니다.

```mermaid
flowchart LR
    SRC["CUBRID/cubrid (develop)"] --> TOML["모듈 선언 및 도메인 지침 (wiki-modules.toml)"]
    TOML --> CW["CodeWiki v2.0 (AST 의존성 그래프 · 계층 클러스터링 · --update)"]
    CW --> VERIFY["자동 검증 및 서빙 (git diff stale 판별 · Mermaid 검증 · HTTP/API 서버)"]
    VERIFY --> ENG["시니어 엔지니어 · 리뷰어 · 온보딩"]
    VERIFY --> AGENT["코딩 에이전트 (스킬 · /api/* · /llms.txt)"]
```

---

## 3. 시니어 C/C++ 엔지니어 관점의 6가지 실전 장점

### 1) 수만 줄 레거시 `.c`와 C++17 모듈의 계층적 구조 분해

CUBRID는 수천~수만 줄짜리 레거시 C 파일(`page_buffer.c`, `log_manager.c`, `lock_manager.c`, `vacuum.c`)과 신규 C++17 모듈(`double_write_buffer.cpp`, `oos_file.cpp`, `heap_oos*.cpp`)이 한 엔진 안에 공존합니다.

- `clangd`는 함수 정의와 호출자 점프에는 빠르지만, **"이 파일이 내부적으로 어떤 책임 단위로 쪼개지고 어떤 상태 전이를 따르는지"**를 한눈에 보여주지 못합니다.
- CodeWiki v2.0은 C/C++ AST 기반 의존성 그래프를 추출해 계층적으로 클러스터링(`module_tree.json`)한 뒤 leaf → parent → overview 순서로 문서를 합성합니다.
- 예를 들어 현재 인덱싱된 `page-buffer` 모듈은 **668개 컴포넌트(leaf 272개)**를 **Buffer Pool API / Core(3존 LRU, 2Q Aout, BCB 플래그, CAS 기반 `PGBUF_ATOMIC_LATCH`, `PGBUF_WATCHER` ordered fix, Direct Victim Assignment) / Double-Write Buffer / File I/O / TDE** 계층으로 분해해 정리합니다.

### 2) 컴파일 모드 경계(`SERVER_MODE` / `SA_MODE` / `CS_MODE`)와 횡단 불변식의 명시화

CUBRID 엔진 개발과 PR 리뷰에서 치명적인 결함은 대부분 **전처리기 빌드 모드 경계 착각**과 **여러 파일에 걸친 프로토콜 순서 위반**에서 발생합니다.

`wiki-modules.toml`에 서브시스템별 핵심 검증 관점을 선언적으로 고정해 문서를 생성하므로, 단순 코드 요약이 아니라 실무 불변식이 문서 상단과 시퀀스 다이어그램에 구조화됩니다.

- **빌드 모드 경계**: `page_buffer.c`·`double_write_buffer.cpp`는 `SERVER_MODE`·`SA_MODE` 전용이고 `file_io.c`·`tde.c`는 `CS_MODE`를 포함하는 등, 같은 `src/storage/` 디렉터리 안에서도 타깃별 컴파일 경계를 구분합니다.
- **쓰기 안전성 파이프라인 불변식**:
  - **WAL-before-flush**: 페이지 LSA가 `nxio_lsa`보다 클 경우 `logpb_need_wal()` 확인 및 로그 버퍼 `fsync` 선행 후 데이터 페이지 쓰기
  - **DWB-before-Data**: `dwb_flush_block()`을 통해 DWB 파일 `fsync` 완료 후 데이터 볼륨에 반영
  - **TDE 평문 경계**: BCB의 `iopage_buffer`는 항상 평문을 유지하고, 플러시 직전 임시 버퍼에서만 `tde_encrypt_data_page()` 적용
- **OOS · Vacuum 연동 경계**: `RVOOS_*` 복구 및 sysop postpone 회수 경로(`vacuum_oos.cpp`)와 함께, `oos_log.hpp`가 WAL이 아닌 진단 로깅이라는 점처럼 이름만 보고 오해하기 쉬운 지점을 명시합니다.
- **언어 혼합 최적화**: C/C++ 함수·구조체·매크로 심볼명과 파일 경로는 원문을 그대로 유지하고 개념·인과관계 설명만 한국어로 정리해 실제 코드와 1:1로 매칭됩니다.

### 3) 모듈 단위 분할 + `git diff` 기반 자동 증분 갱신 (Stale과 비용 동시 통제)

대형 C++ 프로젝트의 사내 위키가 실패하는 가장 흔한 이유는 **작성 직후부터 코드와 괴리(stale)되고 유지보수 비용이 감당되지 않기 때문**입니다.

- **모듈 분할**: 155만 LOC를 한 번에 생성하지 않고 `wiki-modules.toml`로 관심 서브시스템을 분리해 선언합니다.
- **커밋 추적 및 자동 증분 갱신**: 각 모듈의 `metadata.json`에 생성 기준 `develop` 커밋 SHA를 기록합니다. 주간 `systemd` 타이머와 업데이터(`update-wiki.py`, `flock` 중복 실행 잠금)가 `git diff`로 **변경된 파일이 속한 `stale` 모듈만** 골라 `codewiki generate --update`로 재생성합니다.
- **렌더링·이력 검증**: 갱신 후 `docserve-check mermaid`로 다이어그램 파싱·렌더링을 검증하고 결과를 `log.md`에 자동 누적합니다.
- **비용 예측 가능성**: 초기 구축 비용도 모듈당 수 달러 수준으로 통제되었으며(아래 5절 실측치 참고), 이후에는 `stale` 모듈의 변경분만 증분 갱신됩니다.

### 4) 비담당 영역 진입 시간·PR 리뷰·장애 분석 속도 단축

155만 LOC 규모에서는 시니어라도 본인 주력 영역을 벗어나 인접 서브시스템(예: Storage ↔ Transaction/WAL ↔ Vacuum/OOS ↔ Lock)을 건드리는 PR을 리뷰하거나, 데드락·크래시·복구 장애를 추적할 때 호출 체인과 상태 기계를 머릿속에 다시 올리는 데 큰 시간이 듭니다.

- 서브시스템 개요 → 횡단 불변식 → 시퀀스·플로우 다이어그램 → 핵심 함수 레퍼런스 순으로 훑고 들어가면, **"어느 파일·어느 함수부터 `rg`나 GDB 브레이크포인트를 걸어야 하는지"** 탐색 진입 시간을 반나절에서 수 분 단위로 줄일 수 있습니다.
- 신규 입사자 온보딩이나 타 팀 협업 시에도 구두 전수에 의존하던 엔진 내부 규칙을 웹 URL로 바로 공유할 수 있습니다.

### 5) 사람과 코딩 에이전트의 공용 엔진 지식 베이스

AI 코딩 에이전트에게 155만 줄 C/C++ 소스를 매 세션마다 `rg`와 파일 읽기로 맨땅 탐색시키면 컨텍스트 윈도우가 빠르게 소모되고, 현재 파일 바깥에 있는 전역 불변식(래치 순서, 모드 제약)을 놓쳐 잘못된 패치를 만들기 쉽습니다.

- 위키 시스템은 사람용 웹 뷰어와 함께 전용 스킬(`cubrid-wiki`) 및 `/api/tree`, `/api/search`, `/api/page`, `/api/status`, `/llms.txt` 인터페이스를 제공합니다.
- 에이전트가 거대한 `.c`/`.cpp` 파일을 열기 전에 로컬 체크아웃(또는 HTTP API 폴백)에서 먼저 서브시스템 경계와 호출 흐름을 저비용으로 파악한 뒤, 필요한 실제 소스 라인만 표적으로 확인하도록 앞단에 붙일 수 있습니다.

### 6) 엔진 저장소 무오염 및 경량 운영

- `CUBRID/cubrid` 소스 트리에 문서나 메타데이터를 전혀 섞지 않고 별도 위키 저장소로 완전히 분리했습니다.
- 위키 HTTP 서버는 Python 표준 라이브러리만으로 동작하며 요청 시 디스크에서 Markdown과 `metadata.json`을 직접 읽어 서비스 재시작 없이 갱신이 반영됩니다.

---

## 4. 시니어 엔지니어가 먼저 물을 4가지 의문과 가드레일

도구의 장점만 강조하면 C/C++ 시니어 엔지니어는 실전에서 반드시 부딪히는 네 가지 질문을 던집니다. 현재 설계에는 이에 대한 가드레일이 함께 들어가 있습니다.

| 시니어의 예상 질문 | 현실적 한계 | 적용 중인 가드레일 |
| --- | --- | --- |
| "`#ifdef` 분기나 미사용 코드까지 문서에 섞이지 않나?" | CodeWiki AST 파서는 컴파일러 전처리기 플래그 없이 소스를 읽으므로 `ENABLE_UNUSED_FUNCTION` 등으로 제외된 파일(예: `wait_for_graph.c`)이 트리에 포함될 수 있음 | `CMakeLists.txt`, `compile_commands.json`, `src/*/AGENTS.md`와 교차 검증해 활성 빌드 포함 여부를 확인하는 규칙 적용 |
| "위키가 최신 커밋과 어긋나면 오히려 오판하지 않나?" | 커밋 직후 다음 주간 갱신 전까지 `stale` 구간이 존재할 수 있고, LLM 요약은 세부 시그니처 오차가 생길 수 있음 | `metadata.json`의 기준 커밋 SHA와 `current`/`stale` 상태를 노출하고, **"위키는 내비게이션 지도이며 코드 수정·라인 인용의 Source of Truth는 항상 라이브 `HEAD`"** 원칙을 강제 |
| "155만 LOC 전체를 돌리면 토큰 비용과 시간이 감당되나?" | 전체 코드베이스 일괄 생성은 비용 편차와 환각 위험이 큼 | Wave 1~4 단계적 분할 + `--include` 모듈 단위 생성 + 변경된 모듈만 `--update` 증분 갱신으로 비용 통제 |
| "엔진 코드가 바뀔 때마다 위키를 누가 관리하나?" | 수동 동기화는 대형 저장소에서 거의 항상 실패함 | 주간 `systemd` 타이머 + `git diff` 자동 판별 + `flock` 잠금 + Mermaid 자동 검증으로 운영 개입 최소화 |

---

## 5. 현재 구축 현황과 Wave 1~4 확장 로드맵

현재 코어 스토리지·트랜잭션 영역을 중심으로 파일럿 및 1차 모듈 구축이 완료되어 동작 검증 중입니다(기준 커밋 `ee957d8b63`).

### 현재 인덱싱된 모듈 실측 현황

| 모듈 ID | 대상 영역 | 페이지 수 | 분석 규모 (파일 / 컴포넌트) | 초기 생성 비용 (Claude Sonnet 4.6) | 비고 |
| --- | --- | ---: | --- | ---: | --- |
| `transaction` | WAL, MVCC, Locking, Recovery (`src/transaction/`) | 34 | 91파일 / 146,246 LOC | — | Phase 1 파일럿 PoC (`pending` 상태, 정식 구조 편입 예정) |
| `page-buffer` | Page Buffer, DWB, File I/O, TDE | 9 | 668 컴포넌트 (leaf 272) | USD 6.88 | `current` (`ee957d8b63`) |
| `oos` | Out-of-row Overflow Storage (`FILE_OOS`, chunk, `RVOOS_*`) | 12 | 298 컴포넌트 (leaf 228) | USD 5.98 | `current` (`ee957d8b63`) |
| `vacuum` | MVCC Vacuum, OOS 회수 연동, Overflow 임계치 모니터링 | 4 | 211 컴포넌트 (leaf 181) | USD 3.31 | `current` (`ee957d8b63`) |

### 단계별 확장 로드맵 (Wave 1~4)

- **`00-overview/`**: 프로세스 구성(`cub_master`, `cub_server`, `cub_broker`, `csql`), `SERVER_MODE` / `SA_MODE` / `CS_MODE` 분리, 탑레벨 `CMakeLists.txt` 구조
- **Wave 1 (기초·통신)**: `base`, `thread`, `communication`, `connection`
- **Wave 2 (스토리지·트랜잭션 코어)**: `transaction`, `storage`, `query/vacuum*` (`page-buffer`·`oos`·`vacuum` 선행 구축)
- **Wave 3 (SQL·질의 처리)**: `parser`, `optimizer`, `xasl`, `query`, `object`, `compat`
- **Wave 4 (주변부·유틸리티)**: `broker`, `executables`, `loaddb`, `sp` / `pl_engine`, `monitor`
- **`02-flows/` · `03-notes/`**: SQL 실행(Parse → Optimize → XASL → Query Execution), Page Buffer & Latch, WAL/Redo/Undo Recovery, MVCC & Vacuum/OOS 등 횡단 플로우와 이슈·장애 분석에서 도출한 엔진 불변식 축적
