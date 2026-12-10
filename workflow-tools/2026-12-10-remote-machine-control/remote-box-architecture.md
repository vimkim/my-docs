# `remote-box` (`rbox`) 아키텍처와 동작 원리

상위 문서: [에이전트의 원격 머신 제어와 remote-box](../2026-12-10-remote-machine-control.md)

이 문서는 `remote-box` (`rbox`)가 원격 리눅스 데스크탑 위에서 **어떻게 동시성을 제어하고, 프로세스 그룹을 격리하며, MCP와 REST를 하나의 데몬으로 제공하는지** 코드 구조 기준으로 설명한다.

## 1. 전체 구조: 단일 데몬, 이중 인터페이스, 2계층 실행

원격 데스크탑에는 `systemd --user` 서비스(`rboxd.service`)가 단 하나의 프로세스(`rbox serve`)로 상주한다. 이 서버는 **같은 코어 도메인 핸들러** 위에 두 개의 진입점을 동시에 얹는다.

- **에이전트용 MCP 엔드포인트 (`/mcp`)**: `FastMCP` 기반 Streamable HTTP. `agy`, `claude`, `codex`가 직접 툴을 호출한다.
- **사람·스크립트용 REST 엔드포인트 (`/api/v1/*`)**: `rbox` CLI와 자동화 스크립트가 호출한다.

```mermaid
flowchart TB
    subgraph Client["로컬 워크스테이션"]
        Agent["AI 에이전트 (agy / claude / codex)"]
        CLI["rbox CLI / 자동화 스크립트"]
    end

    subgraph Server["원격 리눅스 데스크탑 (rboxd.service)"]
        Auth["BearerAuthMiddleware (0600 token, /healthz 제외)"]
        MCP["FastMCP (/mcp, stateless_http=True)"]
        REST["Starlette Routes (/api/v1/*)"]
        Host["host.py (health · governor · perf · cub_*)"]
        Jobs["jobs.py (LockManager · JobManager · PGID)"]
        Agents["agents.py (claude / agy / codex wrapper)"]
        Sync["sync.py (git / patch)"]
        State["~/.local/state/rbox/ (jobs · artifacts · audit.jsonl)"]
    end

    Agent -->|"Streamable HTTP + Bearer"| Auth
    CLI -->|"HTTP JSON + Bearer"| Auth
    Auth --> MCP
    Auth --> REST
    MCP --> Host
    MCP --> Jobs
    MCP --> Agents
    MCP --> Sync
    REST --> Host
    REST --> Jobs
    REST --> Agents
    REST --> Sync
    Jobs --> State
```

핵심 설계 원칙은 **도메인 모듈의 순수성**이다. `host.py`, `jobs.py`, `agents.py`, `sync.py`는 절대 `stdout`/`stderr`에 출력하거나 프로세스를 종료하지 않고 구조화된 딕셔너리를 반환하거나 `RboxError`를 던진다. 모든 직렬화와 종료 코드는 `server.py`(HTTP)와 `cli.py`(터미널) 경계에서만 처리한다.

## 2. Starlette + FastMCP 통합 시 해결한 기술 세부사항

하나의 포트에서 REST API와 Streamable HTTP MCP를 같이 서비스할 때 세 가지 함정이 있으며, `server.py`와 `mcp_tools.py`에서 다음처럼 해결했다.

1. **`lifespan`에서 `mcp.session_manager.run()` 실행**: `FastMCP.streamable_http_app()`을 하위 앱으로 마운트할 때 부모 Starlette 앱의 `lifespan`이 `mcp.session_manager.run()` 컨텍스트 매니저를 열지 않으면 첫 `/mcp` 요청에서 `Task group is not initialized` 오류가 난다.
2. **Starlette `Mount("/mcp", ...)`의 `307` 리다이렉트 우회**: Starlette에서 `Mount("/mcp", ...)`을 쓰면 `POST /mcp`(끝 슬래시 없음)에 `307 Temporary Redirect`(`/mcp/`)를 응답해 일부 HTTP MCP 클라이언트가 깨진다. 이를 막기 위해 `FastMCP(..., streamable_http_path="/mcp")`로 설정하고, REST 라우트 뒤에 `Mount("/", app=mcp_app)`을 배치해 `POST /mcp`가 리다이렉트 없이 즉시 `200 OK`를 반환하게 했다.
3. **`stateless_http=True` + DNS Rebinding 보호 해제 + 스레드 오프로드**:
   - `stateless_http=True`로 설정해 데몬 재시작이나 세션 만료 뒤에도 단일 요청 기반 MCP 클라이언트가 404 세션 오류 없이 바로 호출할 수 있다.
   - Tailscale 사설 IP(`100.x.y.z:8780`)나 커스텀 `Host` 헤더 요청이 차단되지 않도록 `TransportSecuritySettings(enable_dns_rebinding_protection=False)`를 적용하고, 실제 접근 통제는 `BearerAuthMiddleware`(`hmac.compare_digest`)와 Tailscale 네트워크 격리로 담당한다.
   - `--wait` / `wait_sec`를 받는 블로킹 대기는 `anyio.to_thread.run_sync(...)`로 워커 스레드에 넘겨 이벤트 루프가 막히지 않도록 했다. 덕분에 장시간 job을 기다리는 중에도 `health`나 `job_cancel` 요청이 즉시 처리된다.

## 3. 동시성 제어 (`LockManager`)와 프로세스 생명주기 (`JobManager`)

### 3.1 2단계 락 모델 (`LockManager`)

CUBRID 벤치마크는 조용한 머신을 전제하고, 같은 worktree에서는 동시 빌드가 충돌한다. 이를 위해 `LockManager`는 두 가지 모드를 강제한다.

- **배타 락 (`exclusive=True`)**: 현재 실행 중인 job이 단 하나라도 있으면 `409 LOCK_BUSY`로 거부한다. 반대로 배타 락이 잡혀 있는 동안에는 다른 일반 job이나 에이전트 호출도 모두 `LOCK_BUSY`로 막힌다.
- **키 기반 락 (`exclusive=False`)**: `lock_key`의 기본값은 정규화된 `cwd` 경로다. 따라서 같은 worktree(`~/gh/cb/CBRD-1234`)에 두 빌드를 동시에 거는 것은 막되, 다른 디렉터리 작업이나 읽기 전용 `agent_run`(`lock_key=""`)은 병렬 실행을 허용한다.

### 3.2 PGID 격리, 상태 영속화, 고아 프로세스 방지

모든 명령과 에이전트 호출은 `~/.local/state/rbox/jobs/<YYYYMMDD-HHMMSS>-<6hex>/` 디렉터리에 상태를 남긴다.

```text
~/.local/state/rbox/jobs/20261210-114208-9596af/
├── meta.json        # 명령, cwd, pid/pgid, status, exit_code, session_id (atomic os.replace)
├── stdout.log       # 표준 출력 원본
├── stderr.log       # 표준 에러 원본 (perf stat 출력 등)
├── result.json      # 에이전트(claude/agy/codex) 실행 시 정규화된 JSON 결과
└── artifacts/       # RBOX_ARTIFACTS_DIR로 노출되는 산출물 디렉터리
```

- **세션 리더 격리 (`start_new_session=True`)**: `subprocess.Popen`으로 새 프로세스 그룹(`PGID == PID`)을 만든다. 타임아웃이나 `job_cancel` 시 `os.killpg(pgid, SIGTERM)`을 보내고 5초 유예 후 `SIGKILL`을 전송해, 백그라운드 테스트 스크립트가 띄운 `cub_server`·`cub_broker`까지 남김없이 정리한다. (필요 시 `stop_cubrid=True`로 `cubrid service stop`도 병행한다.)
- **비정상 종료 복구**: 데몬이 재시작될 때 `meta.json`이 `running`인 항목의 PID 생존 여부를 `os.kill(pid, 0)`으로 확인하고, 이미 죽어 있으면 `interrupted` 상태로 정리한다.
- **컨텍스트 보호형 페이징**: `job_status`는 마지막 30줄(`stdout_tail`/`stderr_tail`)만 반환하고, 전체 로그는 `job_logs(offset, limit)`(기본 16 KiB, 상한 64 KiB)로 페이지 단위 조회한다. 아티팩트 읽기는 `Path.resolve().is_relative_to(artifacts_dir)` 검사로 경로 탈출(`../`)을 차단한다.

## 4. Layer 2: 원격 에이전트 위임 (`agents.py`)

무거운 코드 분석이나 다단계 디버깅은 원격의 `claude`, `agy`, `codex`를 비동기 Job 위에서 비대화형 JSON 모드로 실행한다.

```mermaid
sequenceDiagram
    participant L as 로컬 에이전트 (dev2)
    participant D as 원격 rboxd (/mcp)
    participant J as JobManager
    participant R as 원격 agy/claude

    L->>D: agent_run(agent="agy", prompt="...", cwd="~/gh/cb/dev", wait_sec=60)
    D->>J: start_job(argv, on_complete=parse_agent_output)
    J->>R: agy -p "..." --output-format json --dangerously-skip-permissions
    R-->>J: stdout JSON (conversation_id, status, response, usage)
    J->>J: result.json 저장 및 session_id 추출
    J-->>D: status="done", session_id, result
    D-->>L: 구조화된 결과 반환 (로컬 컨텍스트 절약)
    L->>D: agent_run(..., resume=session_id, prompt="후속 지시")
```

각 에이전트 CLI의 실제 비대화형 플래그와 출력 스키마 차이는 `agents.py`가 흡수해 단일 스키마(`{agent, session_id, response, is_error, num_turns, duration_ms, usage, cost_usd}`)로 정규화한다.

| 에이전트 | 실행 커맨드 패턴 | 세션 ID 키 | 응답 본문 키 |
| --- | --- | --- | --- |
| **`claude`** | `claude -p <prompt> --output-format json --dangerously-skip-permissions [--resume <id>]` | `session_id` | `result` |
| **`agy`** | `agy -p <prompt> --output-format json --dangerously-skip-permissions [--resume <id>] [--effort <e>]` | `conversation_id` | `response` |
| **`codex`** | `codex exec --json --dangerously-bypass-approvals-and-sandbox <prompt>` (재개 시 `exec resume <id>`) | `thread_id` | NDJSON `item.completed` (`agent_message`) |

## 5. 코드 동기화 (`sync.py`), 보안, CLI 계약

- **코드 동기화 3모드**:
  1. `git`: 원격 worktree에서 `fetch` + `checkout`/`pull --ff-only` (dirty 상태면 기본 거부, `--clean` 시 reset).
  2. `patch`: 로컬 `git diff HEAD` 패치를 추출해 API로 전송하고 원격 worktree에 `git apply --3way` 적용. 커밋 전 WIP 실험에 가장 빠르다.
  3. `rsync`: `ssh -x` + `ControlMaster`로 `.git`, `build*`, `.venv`, `.cache`를 제외하고 증분 전송한다.
- **보안 가드레일**:
  - `~/.config/rbox/token` (`0600`) 기반 Bearer 인증 (`--url`이나 CLI 플래그로 토큰을 넘기지 않음).
  - `allowed_roots`(기본 `~/gh`, `~/my-cubrid`, `/tmp`) 밖의 `cwd`는 `403 PATH_FORBIDDEN`으로 차단.
  - 파괴적 명령 패턴(`rm -rf /`, `shutdown`, `reboot`, `mkfs` 등)은 `403 COMMAND_BLOCKED`로 차단하며 모든 실행 이력을 `audit.jsonl`에 남긴다.
  - `fcntl.flock` 기반 `server.lock`으로 동일 상태 디렉터리에 중복 데몬 기동을 거부한다.
- **CLI 계약 (`cli.py`)**: `stdout`은 데이터(`--json` 시 `{"ok": true, "data": ...}`, `--plain` 시 탭 구분 행)만 쓰고, 에러는 `stderr`(`--json` 시 `{"ok": false, "error": {...}}`)로 분리한다. 종료 코드는 `0`(성공), `1`(도메인/원격 실패), `2`(잘못된 인자), `75`(요청 전송 전 연결 실패·재시도 가능), `78`(설정/토큰 누락), `130`(SIGINT)을 사용한다.

## 6. 모듈 구성 요약

| 파일 (저장소 내부) | 책임 |
| --- | --- |
| `src/remote_box/config.py` | 설정 우선순위(`env > .rbox.toml > ~/.config/rbox/config.toml > defaults`), `0600` 토큰 생성/로드 |
| `src/remote_box/host.py` | OS/CPU/`loadavg`/governor/`perf` 권한/`cub_*` 프로세스 수집 및 `benchmark_ready` 판정 |
| `src/remote_box/jobs.py` | `LockManager`, `JobManager`, 원자적 `meta.json`, PGID 종료, 로그/아티팩트 페이징 |
| `src/remote_box/agents.py` | `claude`/`agy`/`codex` 커맨드 조립 및 JSON/NDJSON 결과 정규화 |
| `src/remote_box/sync.py` | 원격 `git`/`patch` 적용과 로컬 `diff`/`rsync` 헬퍼 |
| `src/remote_box/mcp_tools.py` | FastMCP 10개 툴 정의 (코어 핸들러 위임) |
| `src/remote_box/server.py` | Starlette ASGI 앱, Bearer 인증, `/api/v1/*` + `/mcp`, `server.lock` |
| `src/remote_box/client.py` | `httpx` 기반 REST 클라이언트 및 재시도 안전(`exit 75`) 에러 매핑 |
| `src/remote_box/cli.py` | `rbox` CLI 파서, TTY/색상 감지, 출력 포매터, `doctor` 체크 |

다음 편: [원격 데스크탑 운영 및 CUBRID 워크플로우 가이드](./operations-and-cubrid-guide.md)에서 실제 배포·튜닝·트러블슈팅 절차를 다룬다.
