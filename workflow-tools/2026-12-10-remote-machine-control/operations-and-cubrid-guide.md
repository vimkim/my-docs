# 원격 데스크탑 운영 및 CUBRID 워크플로우 가이드

상위 문서: [에이전트의 원격 머신 제어와 remote-box](../2026-12-10-remote-machine-control.md)

이 문서는 원격 리눅스 데스크탑에 `remote-box` (`rboxd`)를 설치·운영하고, 로컬(`dev2`) 클라이언트와 AI 에이전트(`agy`, `claude`)를 연결해 CUBRID 빌드·`perf` 측정 루프를 돌리는 실전 절차를 정리한다.

## 1. 원격 리눅스 데스크탑 초기 세팅

원격 머신에는 `uv`, `just`, `git`, `tailscale`이 설치되어 있어야 하며, SSH 로그아웃 후에도 `systemd --user` 서비스가 유지되도록 linger가 켜져 있어야 한다.

```sh
loginctl enable-linger "$USER"
cd ~/gh/remote-box
just install
just setup
just doctor
just up
just enable-autostart
just status
```

- `just install`: `uv tool install --reinstall --force .`로 `~/.local/bin/rbox` 설치
- `just setup`: `rbox init-token`으로 `0600` 토큰(`~/.config/rbox/token`)을 만들고, Tailscale IPv4를 감지해 `~/.config/rbox/config.toml`과 `~/.config/systemd/user/rboxd.service`를 생성 (서비스를 바로 시작하지는 않음)
- `just up` / `just enable-autostart`: `rboxd.service` 기동 및 부팅 자동 시작 등록

## 2. 구축 과정에서 밟고 지나간 운영 함정 4가지

1. **`systemd --user`의 최소 `PATH` 문제**: Fedora 계열에서 `systemd --user` 유닛은 로그인 셸의 `PATH`를 물려받지 않는다. `uv`, `agy`, `codex`는 `~/.local/bin`에, `claude`, `just`, `ccache`는 `/home/linuxbrew/.linuxbrew/bin`에, `cmake`는 `~/.local/share/mise/shims`에 흩어져 있어 유닛 파일의 `Environment="PATH=..."`에 이 경로들을 명시하지 않으면 원격 실행이 전부 `command not found`로 실패한다. (`setup-systemd.sh`가 이를 자동 반영한다.)
2. **최신 Python(3.14/3.15) 휠 호환성**: 원격 호스트의 시스템 Python이 너무 최신 버전이면 일부 의존성 패키지가 소스 빌드를 시도한다. `.python-version`을 `3.13`으로 고정해 `uv`가 양쪽 머신 모두에서 동일한 관리 Python과 프리빌드 휠을 쓰게 했다.
3. **Tailscale 바인딩과 HTTPS 선택지**: `tailscale serve`는 Tailscale operator 권한이 없으면 `sudo`가 필요하다. 기본 구성은 별도 권한 없이도 즉시 동작하도록 Tailscale 인터페이스 IP(`100.x.y.z:8780`)에 직접 바인딩하며, 사내/개인 tailnet HTTPS가 필요할 때만 보조 스크립트(`utils/tailscale-serve.sh`)를 사용한다. (이미 `firewalld`의 `FedoraWorkstation` 존이 상위 포트를 허용하지만, `100.x.y.z` 바인딩으로 외부 공용 인터페이스에는 열리지 않는다.)
4. **비대화형 SSH의 X11 경고**: 원격 SSH 호출에 `ssh -x`를 붙이지 않으면 X11 forwarding 실패 경고가 stderr에 섞여 자동화 출력을 오염시킨다. `rsync`/배포 스크립트는 항상 `-x`를 포함한다.

## 3. 벤치마크 호스트 OS 튜닝 체크리스트

`rbox health` (및 MCP `host_health`)는 아래 네 가지가 모두 만족될 때만 `benchmark_ready: true`를 반환한다.

| 점검 항목 | 권장 설정 (원격 데스크탑에서 1회 적용) | `rbox health` 경고 코드 |
| --- | --- | --- |
| 절전 비활성화 | `sudo systemctl mask sleep.target suspend.target hibernate.target` | *(원격 접속 끊김 방지)* |
| CPU governor 고정 | `sudo cpupower frequency-set -g performance` | `GOVERNOR_NOT_PERFORMANCE` |
| `perf` 바이너리 설치 | `sudo dnf install -y perf` | `PERF_MISSING` |
| 비루트 `perf` 허용 | `sudo sysctl -w kernel.perf_event_paranoid=-1` (영구 적용: `/etc/sysctl.d/99-perf.conf`) | `PERF_PARANOID_RESTRICTED` |
| 유휴 CUBRID 프로세스 없음 | `cubrid service stop` 또는 `rbox job cancel --stop-cubrid` | `CUBRID_PROCS_ACTIVE` |

## 4. 로컬 클라이언트(`dev2`)와 에이전트 MCP 등록

### 4.1 `rbox` CLI 설정

원격의 `~/.config/rbox/token` (`0600`)을 로컬 `~/.config/rbox/token`으로 복사하고(절대 로그나 채팅에 출력하지 않는다), `~/.config/rbox/config.toml`에 타깃을 등록한다.

```toml
[client]
default_target = "remote-desktop"

[targets.remote-desktop]
url = "http://100.x.y.z:8780"
ssh_host = "100.x.y.z"
default_cwd = "~/gh/cb/develop"
```

### 4.2 `agy`, `claude`, `codex`에 MCP 등록

- **`agy` (Antigravity CLI)**: `agy mcp add`는 **플래그를 반드시 `<name>` 앞에 두어야** 하며, 로컬 제어 머신(`dev2`)에서 실행해야 한다.
  ```sh
  agy mcp add --type http --header "Authorization: Bearer $(cat ~/.config/rbox/token)" remote-box http://100.x.y.z:8780/mcp
  chmod 600 ~/.gemini/config/mcp_config.json
  agy mcp list
  ```
- **`claude` (Claude Code)**:
  ```sh
  claude mcp add --transport http remote-box http://100.x.y.z:8780/mcp \
    --header "Authorization: Bearer $(cat ~/.config/rbox/token)"
  ```
- **`codex`**: `~/.codex/config.toml`에 동일한 HTTP MCP 엔드포인트(`http://100.x.y.z:8780/mcp`)와 Bearer 헤더를 등록한다.

## 5. 실전 CUBRID 빌드·성능 측정·위임 루프

```sh
# 1. 로컬 미커밋 변경분(WIP)을 원격 동일 worktree에 패치 적용
rbox sync ~/gh/cb/CBRD-12345 --mode patch

# 2. 원격에서 ccache 기반 빌드 및 설치 (worktree lock_key 자동 적용)
rbox run --cwd ~/gh/cb/CBRD-12345 --wait 180 -- just build-and-install

# 3. 벤치마크 직전 머신 상태와 락 확인
rbox health --json

# 4. 머신 전체 배타 락(--exclusive)으로 성능 측정 + perf stat 실행
rbox run --cwd ~/gh/cb/CBRD-12345 --exclusive --wait 300 -- \
  perf stat -o "$RBOX_ARTIFACTS_DIR/perf.txt" -- ./run-bench.sh

# 5. 긴 로그나 perf 아티팩트는 필요한 구간만 페이징 조회
rbox artifact list <job_id>
rbox artifact get <job_id> perf.txt

# 6. 핫스팟 분석이나 반복 디버깅은 원격 에이전트에게 위임 후 session_id로 후속 질문
rbox ask --agent claude --cwd ~/gh/cb/CBRD-12345 --wait 180 \
  "perf 결과를 보고 핫스팟 함수 상위 5개와 원인을 요약해줘"
rbox ask --agent claude --cwd ~/gh/cb/CBRD-12345 --resume <session_id> --wait 180 \
  "1번 함수의 락 경합을 줄이는 패치를 제안해줘"
```

## 6. 자주 만나는 오류와 해결

| 증상 / 코드 | 원인 | 해결 방법 |
| --- | --- | --- |
| `409 LOCK_BUSY` | 다른 `exclusive` 작업 또는 동일 `cwd` 빌드가 실행 중 | `rbox job list --running` 확인 후 완료 대기 또는 `rbox job cancel <id>` |
| `401 UNAUTHORIZED` | 로컬과 원격 `~/.config/rbox/token` 불일치 | 원격의 `0600` 토큰을 로컬로 다시 복사 후 `rboxd` 재시작 불필요(로컬만 갱신) |
| `AGENT_FAILED` (OAuth expired) | 원격 호스트의 `claude` 등 OAuth 세션 만료 | `ssh -t <host> 'claude auth login'`으로 원격에서 1회 재로그인 |
| `benchmark_ready: false` | `powersave` governor, `perf` 미설치, `paranoid > 0`, 잔여 `cub_*` | `rbox health`의 `warnings[].fix` 명령 실행 |
| `exit 75 REMOTE_UNREACHABLE` | Tailscale 끊김 또는 원격 `rboxd.service` 중지 상태 | `tailscale status` 확인 및 원격에서 `just status` / `just up` 실행 |
