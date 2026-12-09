# AI 코딩 에이전트 하네스 비교: Pi·OMP와 현재 CUBRID 스택

작성 기준일은 **2026-12-09**이다. 현재 사용 중인 스택(**Claude Code Opus 5.5 + agy Orchestrator Neon + Herdr**)과 **CUBRID DBMS(대형 C/C++ 엔진)** 업무를 기준으로 [Pi](https://github.com/earendil-works/pi)와 [OMP(`oh-my-pi`)](https://github.com/can1357/oh-my-pi), 그리고 주변 보완 도구를 평가한다. 목적은 세 가지다.

1. `Pi`와 `OMP`가 실제로 무엇인지 코드·공식 문서 기준으로 파악한다.
2. 현재 스택과 겹치는 영역과 빈틈(FOMO)을 분리한다.
3. CUBRID C/C++ 개발·디버깅에 바로 적용할 우선순위와 보류 목록을 정한다.

`gh api`로 `earendil-works/pi`와 `can1357/oh-my-pi`의 최신 README·문서·LSP/DAP 기본 설정 원문을 확인했고, 개발 서버(`dev2`)의 기설치 도구 버전과 유무를 점검했다. 아직 `omp`나 `pi`를 설치해 CUBRID worktree에서 직접 실행하지는 않았다.

## 1. 결론

| 대상 | 판정 | 핵심 이유 |
| --- | --- | --- |
| **Claude Code (Opus 5.5) + agy (Neon) + Herdr** | **메인 유지** | 범용 코딩·복잡한 개선·4계층 멀티 에이전트 오케스트레이션 조합이 이미 상위권이다 |
| **Pi (`earendil-works/pi`)** | **메인 전환 불필요 (SDK 부품 후보)** | 최소 코어 + 직접 확장 철학이라, 기존 Herdr/스킬 체계를 다시 구현해야 한다. TypeScript 에이전트 데몬/봇 제작 시 부품으로만 적합하다 |
| **OMP (`can1357/oh-my-pi`)** | **특수 워커로 시범 도입 권장** | `gdb -i dap`/`lldb-dap` 네이티브 디버깅, `clangd` 내장 LSP, Hashline/AST 편집, Advisor 감시가 C/C++ 빈틈을 정확히 채운다 |
| **Anthropic 구독 OAuth + OMP** | **사용 금지** | 2026년 기준 서드파티 하네스 OAuth는 extra-usage API 과금·차단·계정 제재 리스크가 크다. Opus 5.5는 공식 Claude Code 전용으로 유지한다 |

- **메인 스택을 교체할 필요는 없다.** 일상 코딩은 Claude Code, 복잡한 개선과 워크플로우 툴링은 agy, 다중 워커 조율은 Herdr가 이미 역할 분담을 깔끔히 끝낸 상태다.
- **Pi는 "내가 하네스를 바닥부터 짤 때 쓰는 재료"다.** 코어가 가볍고 세션 트리·RPC·SDK가 잘 나뉘어 있지만, 완성형 워크플로우를 대체하진 않는다.
- **OMP는 CUBRID C/C++ 디버깅에서 차별점이 분명하다.** 특히 에이전트가 `printf` 재빌드 대신 `gdb -i dap`으로 브레이크포인트·워치포인트·메모리·스레드를 직접 다루는 점이 강하다.
- **OMP를 쓰더라도 인증은 분리한다.** Claude 구독 OAuth를 물리지 말고, Antigravity와 별도 서드파티 할당량을 쓰는 **Google AI Ultra 플랜 OAuth** 또는 **OpenAI Codex OAuth / 전용 API 키**로 운용한다.

## 2. 현재 스택 기준선 (Baseline)

| 계층 | 현재 사용 / 기설치 도구 | 담당 역할과 상태 | 관련 문서 |
| --- | --- | --- | --- |
| 일상 코딩 에이전트 | **Claude Code (Opus 5.5)** | 일반 기능 구현, PR 수정, 안정적 일상 작업 | - |
| 고난도·툴링 에이전트 | **agy (Orchestrator Neon)** | 복잡한 아키텍처 개선, 워크플로우 툴링, 스킬 실행 | - |
| 멀티 에이전트 오케스트레이션 | **Herdr (`herdr`, `hcmd`)** | Commander / Space Lead / Tab Lead / Pane Worker 4계층 조율 | [Herdr 에이전트 자동화](./2026-11-05-herdr-agent-workflows.md) |
| 작업 상태·메모리 | **work-tracker** | pwd 단위 결정적 작업 장부 및 SessionStart 주입 | [에이전트 메모리 도구와 work-tracker](./2026-12-01-agent-memory-landscape.md) |
| 기설치 보완 CLI (`dev2`) | **`codex` (0.172.0), `opencode` (v2.3.0)** | 교차 벤더 CLI, 멀티 프로바이더 대안 | [Official CLIs and MCP servers](./2026-10-28-official-cli-mcp-comparison.md) |
| 기설치 C/C++ 툴체인 (`dev2`) | **`clangd` (23.1.5), `gdb` (14.2), `lldb-dap`, `ast-grep` (`sg`)** | 심볼 인덱스·DAP 디버깅·구조 검색 기반 (`omp`, `pi`, `codelldb` 미설치) | [코드 이해·중복 탐지·리팩터링 도구](./2026-11-13-code-intelligence-refactoring-tools.md) |

정적 분석(`CodeQL`, `cppcheck`, `lizard`, `jscpd`, `PMD CPD`)의 CUBRID 실측 결과는 [정적 분석·중복 탐지 도구 실사용 평가](./2026-11-13-static-analysis-tool-trial.md)에 별도로 정리되어 있다. 이 문서는 "에이전트 하네스와 실행 루프"에 초점을 맞춘다.

## 3. 분류 지도

```mermaid
flowchart LR
    H["Herdr / hcmd (오케스트레이션)"] --> CC["Claude Code (Opus 5.5 · 일상 코딩)"]
    H --> AGY["agy (Neon · 복잡/툴링)"]
    H --> OMP["OMP (C++ DAP/LSP/Advisor 워커)"]
    H --> CDX["Codex CLI (교차 리뷰/Landlock)"]
    CC --> MCP["프로토콜 레이어 (clangd/Serena MCP · GDB MCP · ast-grep)"]
    AGY --> MCP
    PI["Pi (SDK/RPC · 커스텀 봇/데몬 부품)"] -. 별도 자체 도구 제작 시 .-> H
```

| 범주 | 대표 도구 | 핵심 철학 | 현재 스택과의 관계 |
| --- | --- | --- | --- |
| **공식 단일 벤더 하네스** | Claude Code, agy, Codex CLI | 모델·구독·툴링의 수직 통합과 안정성 | 현재 메인 스택. 이종 벤더 교차 검증에는 `codex` 활용 가능 |
| **미니멀 확장형 하네스** | Pi (`earendil-works/pi`) | 최소 코어(4도구) + TypeScript Extension/SDK 조립 | 메인 대체용 아님. 커스텀 CLI/데몬 개발 시 SDK 부품으로 검토 |
| **IDE 내장형 하네스** | OMP (`can1357/oh-my-pi`) | Rust 네이티브 코어 + LSP/DAP/AST/Advisor 내장 | Herdr 아래 C++ 디버깅·리팩터링 특수 워커 후보 |
| **프로토콜·보조 레이어** | Serena/`clangd` MCP, GDB MCP, `ast-grep` | 기존 에이전트에 심볼·디버거·AST 정밀도 추가 | 새 에이전트를 늘리지 않고 Claude Code·agy를 강화 |

## 4. Pi와 OMP 상세 분석

GitHub 스냅샷은 **2026-12-09 `gh api` 조회 기준**이다.

| 항목 | Pi (`earendil-works/pi`, 구 `badlogic/pi-mono`) | OMP (`can1357/oh-my-pi`) |
| --- | --- | --- |
| 성격 | 미니멀·확장 중심 코딩 에이전트 + AI 툴킷 모노레포 | Pi에서 포크한 IDE 통합형(batteries-included) 코딩 에이전트 |
| 최신 커밋 / 릴리스 | `main` `cc2c711` (2026-12-09) / `v1.8.0` (2026-12-03) | `main` `9ef6e82` (2026-12-09) / `v19.4.9` (2026-12-08) |
| GitHub 스타 | 126,322 | 40,791 |
| 구현 / 런타임 | TypeScript 모노레포 (Node.js >= 22.19) | TypeScript + ~80k줄 Rust 네이티브 코어 + Bun (>= 1.4.4) |
| 핵심 내장 도구 | 최소 도구(`read`, `write`, `edit`, `bash`) | 31개 내장 도구, 14개 LSP 연산, 28개 DAP 연산, Python/Bun eval |
| 서브에이전트 / 플랜 | 의도적으로 제외 (패키지/Extension으로 직접 구성) | `task` 워크트리 팬아웃, `Alt+A` Agent Hub, Advisor/TTSR 내장 |

### 4.1 Pi (`earendil-works/pi`)

- **코어 설계**: `read`, `write`, `edit`, `bash` 중심의 가벼운 루프를 두고, 대화·도구 호출·컴팩션 이력을 **트리 구조 JSONL**로 저장해 `/tree` 분기와 되돌리기를 지원한다.
- **모노레포 패키지 구성**: `pi-ai`(다중 LLM 통합 API), `pi-agent-core`(에이전트 루프), `pi-durable`(영속 대화·태스크 런타임), `pi-tui`(차분 렌더링 TUI), `pi-coding-agent`(CLI/SDK/RPC), `chord`(프로세스 간 객체 런타임).
- **보안·권한 경계**: 내장 권한 팝업이나 샌드박스가 없고 실행 프로세스 권한 그대로 동작한다. 격리가 필요하면 Gondolin micro-VM, Docker, OpenShell 같은 외부 컨테이너 패턴을 권장한다.
- **적합성**: 이미 `Herdr` + `Claude Code` + `agy` + 자체 스킬/워크트리 자동화가 갖춰진 환경에서는 기능이 겹치거나 오히려 부족하다. 반면 사내·개인용 AI 워커나 봇을 TypeScript로 직접 짤 때 `@earendil-works/pi-agent-core`와 RPC 모드는 깔끔한 기반이 된다.

### 4.2 OMP (`can1357/oh-my-pi`)

- **Rust 네이티브 코어**: `ripgrep`, `glob`, `find`, Tree-sitter AST, 인프로세스 Bash 5.3 엔진(58개 내장 유틸리티 포함)을 프로세스 안에 링크해 fork-exec 비용을 줄인다.
- **기존 설정 파일 호환**: 저장소의 `AGENTS.md`, `CLAUDE.md`, `.claude/` 스킬·커맨드·MCP 서버, `.codex/config.toml`, `opencode.json`, `.agents/`를 그대로 읽는다. (다른 툴의 `~/` 홈 설정은 무단 참조하지 않고 필요 시 복사/심볼릭 링크를 묻는다.)
- **9개 모델 역할 라우팅**: `default`, `smol`(경량 팬아웃), `slow`(깊은 추론), `plan`, `commit`, `vision`, `task`, `advisor`, `tiny` 역할별로 다른 모델과 fallback 체인을 지정할 수 있다.
- **URIs & 메모리**: `pr://`, `issue://`, `agent://`, `conflict://` 같은 가상 스킴을 `read`/`grep`/`write` 도구에 통합했고, 로컬/Hindsight/Mnemopi 메모리 백엔드를 선택할 수 있다.

### 4.3 CUBRID C/C++ 관점 5대 축 비교

| 비교 축 | Claude Code / agy | Pi | OMP (`oh-my-pi`) | CUBRID 엔진 작업 의미 |
| --- | --- | --- | --- | --- |
| **네이티브 LSP** | 기본 미내장 (MCP 연동 필요) | 미내장 (bash로 직접 호출) | **`clangd` 기본 내장** (14개 연산) | `compile_commands.json` / `CMakeLists.txt` 감지 시 `clangd --background-index --clang-tidy`로 심볼·참조·리네임·진단 자동 질의 |
| **네이티브 DAP** | 기본 미내장 (bash로 `gdb` 실행) | 미내장 (bash로 `gdb` 실행) | **`gdb -i dap` / `lldb-dap` 기본 내장** (28개 연산) | 브레이크포인트, **데이터 브레이크포인트(워치포인트)**, 스레드/프레임/변수/메모리 읽기, 디스어셈블을 구조화된 도구로 수행 |
| **대용량 C/C++ 편집** | 블록 문자열 치환 | 기본 텍스트 치환 | **Hashline + Tree-sitter `ast_edit`** | 수천 줄짜리 C/C++ 파일에서 공백·줄번호 어긋남으로 인한 편집 실패·토큰 낭비를 줄이고 staged preview 후 원자 적용 |
| **실시간 가드레일** | 턴 단위 hook / 서브에이전트 리뷰 | Extension으로 직접 구현 | **Advisor (`WATCHDOG.yml`) + TTSR** | Advisor 모델이 매 턴을 감시해 누락·오류를 인라인 경고하고, TTSR은 금지 패턴 생성 순간 스트림을 중단해 규칙 주입 후 재시도 |
| **Herdr 공존성** | Herdr Pane/Tab 안에서 자연스럽게 동작 | 단순 CLI라 충돌 없음 | `task`/Agent Hub가 Herdr와 역할 중첩 | OMP 자체 팬아웃 대신 **Herdr 탭 안의 단일 C++ 워커**로 띄우는 편이 중복 조율을 피할 수 있음 |

참고로 OMP의 `dap/defaults.json`은 `gdb -i dap`과 `lldb-dap`을 기본 어댑터로 등록해 두며, 현재 `dev2` 서버에는 `GNU gdb 14.2`와 `/usr/bin/lldb-dap`이 모두 설치되어 있다.

### 4.4 인증·구독 정책 제약

- **Anthropic 구독 OAuth 주의**: OMP 코드상 `anthropic` OAuth 지원이 남아 있으나, 2026년 기준 Anthropic은 Pro/Max/Team 구독 OAuth를 공식 클라이언트 외 서드파티 하네스에서 쓰는 것을 약관·클라이언트 핑거프린트 탐지로 제한하고 있다. 우회 시 `extra usage`(API 종량 과금) 소진 또는 계정 경고·정지 위험이 있으므로 **Opus 5.5는 공식 Claude Code에서만 사용**하는 것이 안전하다.
- **OMP에서 안전한 인증 경로**:
  - **Google AI Ultra 플랜 OAuth** (`/login` -> Google AI Ultra): `docs/providers.md` 기준으로 Gemini 4 Neon, Hydrogen, Carbon, 3.5 Flash-Lite를 서드파티 앱용 별도 월간 할당량으로 제공하며 Antigravity 할당량과 분리된다.
  - **OpenAI Codex OAuth / ChatGPT 플랜**, **전용 API 키**(Anthropic/OpenAI/Gemini), **로컬 서버**(Ollama, vLLM, `llama.cpp`).

## 5. FOMO 판정

| 후보 기능 | 판정 | 근거 |
| --- | --- | --- |
| **라이브 DAP 디버깅 (`gdb -i dap` / `lldb-dap`)** | **놓치고 있음** | 현재 스택은 `printf` 추가 또는 bash `gdb -batch` 파싱에 가깝다. 워치포인트·스레드별 스택·메모리 직접 조회는 DB 엔진 크래시/데드락 추적 속도를 바꾼다 |
| **실시간 2nd-model Advisor / 교차 검증** | **일부 놓침** | 사후 PR 리뷰는 있지만, 구현 중 매 턴 이종 모델이 누락 조건을 짚어 주는 루프는 없다. 기설치 `codex` CLI나 OMP Advisor로 보완 가능하다 |
| **Hashline / AST 기반 대형 파일 편집** | **일부 놓침** | CUBRID의 수천 줄 C 파일에서 string-replace 재시도를 줄이는 데 효과적이다. `ast-grep`과 OMP Hashline이 이 영역을 다룬다 |
| **멀티 에이전트 팬아웃·Agent Hub** | **놓치는 것 아님** | 이미 Herdr(`hcmd`) 4계층 + git worktree 워크플로우가 더 세밀하게 동작한다 |
| **자동 메모리·세션 요약 백엔드** | **놓치는 것 아님** | `work-tracker` + 명시적 `CLAUDE.md`/`AGENTS.md` 규칙이 더 결정적이라는 점은 [에이전트 메모리 문서](./2026-12-01-agent-memory-landscape.md)에서 이미 결론냈다 |
| **코드 탐색·정적 분석 도구 후보 파악** | **놓치는 것 아님** | Serena, `clangd`, `ast-grep`, `rr` 도입 판단은 [코드 이해·중복 탐지·리팩터링 도구](./2026-11-13-code-intelligence-refactoring-tools.md)에 이미 정리되어 있다 |

## 6. 도입 우선순위와 보류 목록

### 1순위: OMP 단기 실사용 검증 (C++ DAP/LSP 중심)

- **검증 대상**: CUBRID worktree 1곳(`compile_commands.json` 포함)에서 `omp`를 설치해 **실제 크래시 또는 실패 TC 1건**을 `clangd` + `gdb -i dap`으로 추적해 본다.
- **운용 원칙**: Herdr를 대체하지 않고 Herdr 탭 안에서 단일 워커로만 실행한다. 인증은 Google AI Ultra OAuth 또는 Codex OAuth로 분리한다.

### 2순위: 기존 Claude Code / agy 스택 보강

- **LSP/심볼 탐색 보강**: 새 에이전트로 갈아타기 전에 Claude Code·agy에 `clangd` 기반 MCP(예: [oraios/serena](https://github.com/oraios/serena))나 `ast-grep`(`sg`) 활용 규칙을 붙여 대형 C/C++ 탐색 정확도를 올린다.
- **디버거 MCP 검토**: `gdb -i dap` 또는 GDB/LLDB MCP를 Claude Code·agy에 붙이면 OMP 없이도 구조화된 디버거 제어가 어느 정도 가능한지 비교할 수 있다.
- **교차 벤더 2차 리뷰**: 이미 설치된 `codex` CLI(0.172.0)를 동시성·리커버리 패치의 이종 모델 2차 검증이나 Landlock 샌드박스 실행 워커로 활용한다.

### 보류하거나 하지 않을 것

- **Pi로 메인 코딩 에이전트 전환**: 기존 워크플로우를 재구축할 실익이 없다.
- **OMP에 Anthropic 구독 OAuth 연결**: 정책 리스크와 과금 혼선 때문에 하지 않는다.
- **Herdr를 OMP Agent Hub로 교체**: 4계층 Space/Tab/Pane 체계와 `hcmd` 자동화가 이미 상위 호환이다.
- **범용 CLI 에이전트 무분별 추가**: 이미 `claude`, `agy`, `codex`, `opencode`가 있다. 새 도구는 "DAP·LSP 같은 명확한 결핍"이 입증될 때만 남긴다.

## 7. 다음 단계

1. OMP를 시험하려면 별도 trial에서 `omp`를 설치하고 CUBRID worktree 1곳에서 `clangd` + `gdb -i dap` 동작과 토큰·속도를 실측해 결과를 기록한다.
2. 기존 스택 우선 고도화를 택한다면 Claude Code / agy용 `clangd`(Serena)·GDB MCP 구성 가능성을 점검하고, [코드 이해·중복 탐지·리팩터링 도구](./2026-11-13-code-intelligence-refactoring-tools.md)의 도입 상태와 합쳐 정리한다.

## 출처

- [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) (`main` `9ef6e82`, `v19.4.9`): [LSP config](https://github.com/can1357/oh-my-pi/blob/main/docs/lsp-config.md), [debug tool (DAP)](https://github.com/can1357/oh-my-pi/blob/main/docs/tools/debug.md), [advisor & WATCHDOG](https://github.com/can1357/oh-my-pi/blob/main/docs/advisor-watchdog.md), [providers](https://github.com/can1357/oh-my-pi/blob/main/docs/providers.md), [provider quirks](https://github.com/can1357/oh-my-pi/blob/main/docs/provider-quirks.md), [LSP defaults](https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/src/lsp/defaults.json), [DAP defaults](https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/src/dap/defaults.json)
- [earendil-works/pi](https://github.com/earendil-works/pi) (`main` `cc2c711`, `v1.8.0`): [how-pi-works](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/how-pi-works.md), [subscriptions](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/subscriptions.md)
- [oraios/serena](https://github.com/oraios/serena)
