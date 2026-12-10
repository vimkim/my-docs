# 원격 제어 대안 상세 비교

상위 문서: [에이전트의 원격 머신 제어와 remote-box](../2026-12-10-remote-machine-control.md)

이 문서는 에이전트가 원격 리눅스 머신을 제어할 때 등장하는 선택지들을 **전송 계층(Transport)**과 **제어 계층(Control Plane)**으로 나누어 분석하고, 특히 `herdr` 기반 접근법과 프로토콜 표준(MCP, A2A, ACP)이 어떤 상황에서 적합하고 어디서 한계가 드러나는지 정리한다.

## 1. 전송 계층과 제어 계층 분리해서 보기

"SSH가 답인가?"라는 질문은 전송 계층과 제어 계층을 구분하면 바로 풀린다.

| 계층 | 담당 역할 | 대표 기술 | 핵심 특징 |
| --- | --- | --- | --- |
| **네트워크 / 전송** | 암호화 터널, 방화벽 우회, 연결 다중화 | **Tailscale**, OpenSSH (`ControlMaster`), `tailscale serve` | 인증과 암호화를 OS/네트워크 수준에서 해결한다. |
| **제어 계층** | 명령 전달, 상태 감지, 결과 구조화, 락 | Raw SSH 셸, PTY 스크래핑(`herdr`/`tmux`), Headless JSON CLI, **MCP**, A2A, ACP | 컨텍스트 효율과 실패 복구 신뢰성을 결정한다. |

전송 계층으로는 **Tailscale + SSH(`ControlMaster`)** 또는 **Tailscale + 사설망 HTTP(S)**가 사실상 정답이다. 문제는 그 위에서 에이전트가 **원격 터미널 문자열을 긁어 추측할 것인지**, 아니면 **구조화된 JSON 도구 계약을 사용할 것인지**다.

```mermaid
flowchart TB
    subgraph Transport["전송 계층 (Tailscale 사설망)"]
        SSH["OpenSSH (ControlMaster / -x)"]
        HTTP["사설망 HTTP(S) (Tailscale IP / Serve)"]
    end
    subgraph Control["제어 계층 선택지"]
        Raw["직접 SSH 셸 실행"]
        PTY["PTY 제어 (옆 탭 ssh / herdr --machine)"]
        Headless["Headless JSON CLI (claude -p / agy -p)"]
        MCP["MCP 서버 (로컬 SSH MCP / 원격 MCP 게이트웨이)"]
    end
    SSH --> Raw
    SSH --> PTY
    SSH --> Headless
    HTTP --> MCP
```

## 2. 방식별 상세 분석

### 2.1 에이전트에게 직접 `ssh` 명령을 실행하게 하기

로컬 에이전트가 `ssh host "cd ~/repo && ..."` 형태로 원격 명령을 직접 실행하는 가장 원시적인 패턴이다.

- **장점**: 원격 머신에 아무런 데몬이나 에이전트를 설치할 필요가 없다. 1회성 상태 점검(`nvidia-smi`, `df -h`, 로그 몇 줄 조회)에는 즉시 쓸 수 있다.
- **한계**:
  - **Stateless**: 매 호출마다 작업 디렉터리(`cd`), 환경변수, 백그라운드 프로세스가 초기화된다. 상태를 유지하려면 결국 원격 `tmux`를 감싸는 복잡한 래핑을 직접 짜야 한다.
  - **셸 이스케이프 취약성**: C++ 컴파일러 플래그, JSON 인자, 따옴표가 중첩되면 SSH 인용(quoting) 버그가 잦다.
  - **컨텍스트 낭비**: 원격의 수만 줄짜리 CMake/Ninja 빌드 로그나 에러 스택이 로컬 에이전트의 stdout으로 그대로 쏟아져 토큰을 소모한다.
- **보완 팁**: 이 방식을 보조로 쓸 때는 `~/.ssh/config`에 `ControlMaster auto`와 `ControlPersist 10m`을 설정해 매 호출마다 TCP/SSH 핸드셰이크를 반복하지 않게 한다.

### 2.2 Herdr 옆 탭 수동 `ssh` vs `herdr --machine`

`herdr`를 이미 쓰고 있을 때 가장 먼저 떠오르는 아이디어 두 가지는 성격이 완전히 다르다.

#### A. 로컬 Herdr 옆 탭에 `ssh`로 접속해 원격 에이전트를 띄워두기

로컬 Herdr의 옆 탭에서 `ssh`를 열고 그 안에서 원격 에이전트를 실행한 뒤, 로컬 에이전트가 `herdr` CLI로 옆 탭을 읽고 쓰는 방식이다.

- **왜 취약한가**: 로컬 Herdr 서버 입장에서 그 탭은 원격 에이전트가 아니라 **로컬 PTY에서 실행 중인 단일 `ssh` 프로세스**다.
- **구체적 실패 지점**:
  1. 원격 에이전트의 `idle` / `working` / `blocked` / `done` 상태 인식이 로컬 화면 패턴 추정에 묶여 오판하기 쉽다.
  2. `tmux` 없이 SSH 연결이 끊기면 원격 PTY와 그 안의 에이전트가 `SIGHUP`으로 함께 종료된다.
  3. alternate-screen을 쓰는 TUI 출력이나 긴 빌드 로그는 호스트 스크롤백에서 잘려 누락되기 쉽다.

#### B. `herdr --machine <label>` (네이티브 SSH API 포워딩)

옆 탭 수동 `ssh` 대신 `herdr`가 공식 지원하는 **Saved SSH Machine** 기능이다 ([Herdr 에이전트 자동화](../2026-11-05-herdr-agent-workflows.md#6-함께-활용할-기능)). 원격 머신에서 `herdr server`를 상주시키고, 로컬에서 `herdr machine add <ssh-target> --label <name>`으로 등록한 뒤 모든 명령 앞에 `--machine <name>`을 붙인다.

```bash
herdr --machine build-box agent list
herdr --machine build-box agent prompt worker "빌드 실패 원인만 요약해줘" --wait --timeout 120000
herdr --machine build-box agent read worker --source recent-unwrapped --lines 120
```

- **강점**:
  - 로컬 TUI가 닫히거나 SSH가 잠깐 끊겨도 **원격 `herdr server`와 그 안의 에이전트는 계속 살아 있다**.
  - 사람이 언제든 같은 원격 세션을 열어 **실시간 TUI 진행 상황을 눈으로 보고 키보드로 직접 개입**할 수 있다.
- **남는 한계 (자동화·성능 측정 관점)**:
  - 여전히 **PTY 기반**이다. `agent prompt --wait`는 완료 텍스트를 돌려주지 않고 상태 전이(`idle`/`done`/`blocked`)만 알려주므로, 이후 `agent read`로 화면 버퍼를 다시 읽어야 한다. 대용량 출력은 임시 Markdown 파일 fallback이 필요하다.
  - 머신 단위 **배타적 벤치마크 락(`exclusive`)**, `perf`/`scaling_governor` 사전 점검, `PGID` 단위 고아 `cub_*` 정리, 바이트 오프셋 로그 페이징 같은 시스템 제어 기능이 없다.
  - `herdr machine add` 과정에서 원격 세션 확인·재인증 등 대화형 터미널 개입이 필요할 수 있다.

### 2.3 SSH + 원격 Headless CLI 직접 호출 (`claude -p`, `agy -p`, `codex exec`)

원격에 에이전트 CLI만 설치되어 있을 때, 데몬 없이 로컬에서 `ssh <host> "cd ... && claude -p ... --output-format json"`처럼 비대화형 모드로 1회성 호출을 날리는 방식이다.

- **장점**: 추가 서버 설치가 전혀 필요 없고, 원격 에이전트가 원격 파일·빌드를 로컬 속도로 처리한 뒤 구조화된 JSON 결과(`session_id`, 최종 응답)만 돌려준다.
- **한계**:
  - 장시간 작업(10분 이상의 빌드·테스트) 동안 SSH TCP 연결을 계속 물고 있어야 하므로 네트워크 단절에 취약하다.
  - 백그라운드 Job ID 추적, 로그 중간 조회, 동시 실행 배타 락, 안전한 취소(`PGID` kill)를 스스로 갖춰야 한다.

### 2.4 로컬 SSH MCP 서버 (`ssh-mcp`) vs 원격 전용 MCP 게이트웨이

| 구분 | 로컬 SSH MCP (`ssh-mcp` 등) | 원격 전용 MCP 게이트웨이 (`remote-box`) |
| --- | --- | --- |
| **MCP 서버 위치** | 로컬 워크스테이션 (`stdio`) | 원격 리눅스 데스크탑 (`systemd --user`, HTTP) |
| **실행 방식** | 매 툴 호출마다 SSH/SFTP 실행 | 원격 로컬 프로세스 직접 `Popen` |
| **보안/정책 강점** | 호스트별 읽기 전용 화이트리스트, 파괴 명령 차단 | `allowed_roots`, `blocked_patterns`, Bearer 토큰, `audit.jsonl` |
| **비동기/락/위임** | 대개 동기 실행, 락 없음 | 비동기 Job + `exclusive` 락 + 원격 에이전트 위임 |
| **적합한 대상** | 에이전트·데몬을 설치할 수 없는 공용/운영 서버 | 자유롭게 설치 가능한 전용 빌드·벤치마크 머신 |

### 2.5 표준 프로토콜: MCP, A2A, ACP의 위치

최근 에이전트 생태계의 세 가지 표준 프로토콜은 경쟁 관계가 아니라 연결 대상이 다르다.

| 프로토콜 | 연결 대상 | 비유 | 원격 데스크탑 제어 적합성 |
| --- | --- | --- | --- |
| **MCP (Model Context Protocol)** | 에이전트 ↔ 도구·리소스 서버 | 에이전트의 USB-C 포트 | **최적**: 셸·락·로그·에이전트 위임을 툴로 직접 노출 |
| **A2A (Agent2Agent)** | 자율 에이전트 ↔ 원격 자율 에이전트 | 서비스 간 HTTP/SSE RPC | 1~2대 개인 머신 제어에는 Agent Card·태스크 오케스트레이션이 과함 |
| **ACP (Agent Client Protocol)** | 코드 에디터(Zed, JetBrains) ↔ 코딩 에이전트 | 에이전트용 LSP | IDE UI 통합에는 좋지만, CLI·벤치마크 데몬 제어용이 아님 |

참고로 `agy` 자체도 `agy acp` 서브커맨드를 제공하지만, 이는 에디터가 `agy`를 붙이기 위한 용도다. 로컬 에이전트와 스크립트가 원격 데스크탑의 빌드·벤치·에이전트를 동시에 다루려면 **MCP + REST** 조합이 훨씬 단순하고 실용적이다.

## 3. CUBRID 빌드·성능 측정 기준 종합 비교

| 평가 항목 | 직접 SSH | `herdr --machine` | SSH+Headless | 로컬 SSH MCP | **`remote-box`** |
| --- | --- | --- | --- | --- | --- |
| 작업 영속성 (SSH 단절 내성) | 낮음 | 높음 | 낮음 | 중간 | **높음** |
| 출력 구조화 & 컨텍스트 절약 | 낮음 | 중간 | 높음 | 중간 | **높음** |
| 벤치마크 배타 락 & 환경 점검 | 없음 | 없음 | 없음 | 없음 | **내장** |
| `cub_*` 고아 프로세스 정리 | 수동 | 수동 | 수동 | 수동 | **자동 (`PGID`)** |
| 클라이언트 중립성 (`agy`/`claude`/`codex`/CLI) | 높음 | `herdr` 종속 | 높음 | MCP 공통 | **MCP + CLI 공통** |
| 사람 실시간 TUI 관전·개입 | 낮음 | **최상** | 없음 | 없음 | 별도 SSH/Herdr 병행 |

관련 상세: 다음 편 [`remote-box` 아키텍처와 동작 원리](./remote-box-architecture.md)에서 위 요구사항을 코드 수준에서 어떻게 구현했는지 설명한다.
