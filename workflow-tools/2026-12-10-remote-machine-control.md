# 에이전트의 원격 머신 제어와 remote-box

작성 기준일은 **2026-12-10**이다. 개발 서버(`dev2`)에서 작업하는 AI 코딩 에이전트(`agy`, `claude`, `codex`)와 사람이 Tailscale 사설망 너머의 **전용 리눅스 데스크탑(`<remote-desktop>`)**을 제어해 **CUBRID C/C++ 빌드, `perf` 프로파일링, 테스트, 원격 에이전트 위임**을 안정적으로 수행하기 위해 선택 가능한 아키텍처들을 비교하고, 최종 채택한 **`remote-box` (`rbox`)** 구조와 운영 원리를 정리한다.

## 1. 해결하려는 문제와 결론

공용 개발 서버는 여러 작업과 백그라운드 서비스가 동시에 돌아 CPU 캐시, 메모리 대역폭, 스케줄러 경합이 잦다. CUBRID 엔진 변경 후 **깨끗한 환경에서 재현 가능한 성능 측정(`perf stat`/`perf record`)과 빌드·테스트**를 돌리려면 전용 리눅스 데스크탑으로 실행을 오프로드해야 한다.

이때 에이전트가 원격 머신을 제어하는 전송 계층은 **Tailscale + OpenSSH / HTTP**가 표준이지만, 그 위에 어떤 **제어 계층(Control Plane)**을 올리느냐에 따라 신뢰성, 컨텍스트 소비량, 동시성 안전성이 크게 달라진다.

결론부터 말하면, 원격 머신에 소프트웨어를 설치할 수 있는 환경에서는 **Tailscale 위에서 동작하는 2계층 원격 MCP + REST 게이트웨이(`remote-box`)**가 가장 균형이 좋다.

```mermaid
flowchart LR
    LocalAgent["로컬 에이전트 (agy / claude / codex)"] -->|Streamable HTTP MCP| Daemon["원격 rboxd 데몬 (systemd --user)"]
    LocalCLI["로컬 CLI (rbox / 스크립트)"] -->|JSON REST API| Daemon
    LocalSync["코드 동기화 (git / patch / rsync)"] -->|Tailscale SSH| Worktree["원격 git worktree"]
    Daemon -->|"Layer 1: 직접 제어"| Tools["host_health · LockManager · JobManager (PGID) · paged logs/artifacts"]
    Daemon -->|"Layer 2: 에이전트 위임"| RemoteAgents["원격 headless 에이전트 (claude -p / agy -p / codex exec)"]
    Tools --> Worktree
    RemoteAgents --> Worktree
```

- **전송과 제어를 분리한다**: 네트워크 암호화와 접근 제어는 **Tailscale**에 맡기고, 명령 실행·락·로그 페이징·원격 에이전트 호출은 **`rboxd` 데몬의 구조화된 JSON 계약**으로 처리한다.
- **2계층 하이브리드 실행**: 단순 조회·빌드·`perf` 실행은 **Layer 1**이 결정적 도구로 즉시 처리하고, 로그 분석·핫스팟 진단·다단계 수정은 **Layer 2**로 원격 머신의 에이전트에게 통째로 위임해 로컬 컨텍스트 윈도우를 보호한다.
- **TUI 직접 관전이 필요할 때만 `herdr --machine`을 쓴다**: 사람이 실시간 터미널 화면을 보며 키보드로 직접 개입해야 하는 워크플로우에서는 [Herdr 에이전트 자동화](./2026-11-05-herdr-agent-workflows.md)의 `--machine` 포워딩이 여전히 유효하다.

## 2. 대안 한눈에 비교하기

| 방식 | 제어 계층 | 세션 영속성 | 컨텍스트 효율 | 배타 락·고아 정리 | 사람 TUI 관전 | 판정 |
| --- | --- | --- | --- | --- | --- | --- |
| **직접 SSH (`ssh host "..."`)** | 비대화형 셸 | 낮음 (`tmux` 필요) | 낮음 (로그 폭주) | 없음 (직접 구현) | 불가 | 임시 조회용 |
| **Herdr 옆 탭 수동 `ssh`** | 로컬 PTY 화면 긁기 | 낮음 (SSH 단절 시 종료) | 낮음 | 없음 | 가능 | 비권장 |
| **`herdr --machine <label>`** | 원격 Herdr Socket API + PTY | 높음 (원격 `herdr server`) | 중간 (`agent read` 제한) | 없음 | **최상** | 실시간 TUI 개입용 |
| **SSH + Headless CLI (`claude -p`)** | SSH 1회성 JSON 호출 | 중간 (`--resume`) | 높음 | 없음 | 불가 | 최소 구성 대안 |
| **로컬 SSH MCP (`ssh-mcp`)** | 로컬 MCP -> SSH/SFTP | 중간 | 중간~높음 | 없음 | 불가 | 무설치/운영 서버용 |
| **Tailscale + 원격 MCP (`remote-box`)** | **REST + `/mcp` 2계층 게이트웨이** | **높음 (`systemd --user`)** | **최상 (페이징 + 위임)** | **내장 (`exclusive` + PGID)** | 별도 SSH/Herdr 병행 | **주력 채택** |
| **A2A / ACP** | 표준 분산/IDE 프로토콜 | 구현 의존 | 높음 | 별도 구현 | IDE 내장(ACP) | 다중 머신·IDE 확장용 |

## 3. 왜 `remote-box` (`rbox`)를 골랐는가

CUBRID 빌드·성능 측정이라는 구체적 목적에서는 일반 원격 제어 도구에서 빠지기 쉬운 세 가지 조건이 결정적이었다.

1. **벤치마크 오염 차단 (`host_health` + `exclusive` 락)**: 빌드나 다른 에이전트가 동시에 돌면 캐시·CPU 경합으로 측정치가 흔들린다. 실행 전 `scaling_governor`, `perf_event_paranoid`, 잔여 `cub_*` 프로세스를 점검하고 `exclusive=true`로 머신 전체를 잠가야 한다.
2. **장시간 비동기 실행 + 프로세스 그룹(`PGID`) 정리**: CMake/Ninja 빌드나 `perf record`는 수 분 이상 걸리며, 중단 시 자식 프로세스(`cub_server`, `cub_broker`)가 포트를 물고 남기 쉽다. `start_new_session=True`로 격리한 뒤 `PGID` 단위로 종료해야 안전하다.
3. **로컬 컨텍스트 보호와 에이전트 중립성**: PTY 화면을 긁어오는 방식은 TUI 변경이나 스크롤백 한계에 취약하다. `/mcp`로 `claude`, `agy`, `codex` 어느 쪽에서나 동일하게 붙고, 대용량 빌드 로그는 바이트 오프셋으로 필요한 부분만 읽어야 한다.

## 4. 언제 무엇을 고를까

- **원격 리눅스에 설치 가능 + 빌드·성능 측정·자동화 위주**: **`remote-box` (`rbox`)**
- **원격 에이전트가 일하는 TUI 화면을 사람이 지켜보다가 직접 타이핑해 개입**: **`herdr --machine <label>`** (또는 `herdr --remote`)
- **아무것도 설치할 수 없는 운영/공용 서버에서 안전한 명령 제한이 필요**: **로컬 SSH MCP** (정책 게이트 적용)
- **Zed/JetBrains 등 IDE 내부에서 원격 코딩 에이전트를 LSP처럼 연결**: **ACP (Agent Client Protocol)**

## 5. 상세 문서 목차

이 시리즈는 원칙, 설계, 운영 실무가 섞여 길어지는 것을 피하기 위해 허브 1편과 주제별 상세 3편으로 나누어 구성했다.

| 문서 | 다루는 내용 |
| --- | --- |
| [원격 제어 대안 상세 비교](./2026-12-10-remote-machine-control/alternatives-comparison.md) | 전송 계층 vs 제어 계층 분리, 직접 SSH·Herdr 옆 탭/`--machine`·Headless CLI·SSH MCP·A2A/ACP의 구조적 한계와 CUBRID 기준 평가 |
| [`remote-box` 아키텍처와 동작 원리](./2026-12-10-remote-machine-control/remote-box-architecture.md) | 2계층 하이브리드 모델, Starlette+FastMCP 통합 서버, `LockManager`/`JobManager`/PGID 정리, 에이전트 JSON 정규화, 보안과 CLI 계약 |
| [원격 데스크탑 운영 및 CUBRID 워크플로우 가이드](./2026-12-10-remote-machine-control/operations-and-cubrid-guide.md) | `systemd --user` PATH 함정·`perf`·governor·linger 설정, `agy`/`claude` MCP 등록, CUBRID 빌드·벤치마크 실전 루프와 트러블슈팅 |

관련 기존 문서: [Herdr 에이전트 자동화](./2026-11-05-herdr-agent-workflows.md), [AI 코딩 에이전트 하네스 비교](./2026-12-09-ai-coding-agent-landscape.md), [systemd 사용자 서비스 실습](../systemd/2026-12-08-user-services-lab.md).

구현 저장소: [vimkim/remote-box](https://github.com/vimkim/remote-box).
