# dev2에서 따라 하는 systemd 사용자 서비스 실습

이 실습을 마치면 [dev2 사이트 자동 시작 문서](2026-12-08-dev2-sites-autostart.md)의 모든 줄을 **왜 그렇게 썼는지** 설명할 수 있게 됩니다.

- 대상 서버: dev2 (systemd 252, Rocky Linux 9)
- 계정: `vimkim` (sudo 필요 없음)
- 예상 시간: 2시간 ~ 2시간 30분 (실습 1개당 5~15분, 문제 풀이 포함)
- 방식: 실제 서비스는 **읽기만** 합니다. 실험은 장난감 서비스 `learn-hello`로만 합니다.
- 공개 저장소이므로 dev2의 내부 IP는 `<dev2-ip>`로 표기합니다.
- 문제: 각 실습 끝에 확인 문제가 있고, 맨 끝에 종합 문제가 있습니다. 정답은 접혀 있으니 먼저 답을 말해 본 뒤 펼치세요. 서버에서 직접 확인할 수 있는 문제는 확인한 뒤 펼치면 더 좋습니다.

> [!WARNING]
> 아래 명령은 실습 중 절대 실행하지 마세요. dev2 사이트 전체가 내려갈 수 있습니다.
>
> - `loginctl disable-linger vimkim`
> - `systemctl --user stop/disable` 를 실제 서비스(`dev2-site`, `my-cubrid-prs` 등)에 실행
> - `systemctl --user isolate ...`

## 0. 큰 그림 먼저

부팅부터 사이트 실행까지 관여하는 주체는 넷입니다.

```mermaid
flowchart TD
    Boot["커널 부팅"] --> PID1["systemd PID 1, 시스템 매니저 (root)"]
    PID1 --> Logind["systemd-logind, 로그인 관리"]
    Linger["/var/lib/systemd/linger/vimkim"] -.->|"부팅 시 읽음"| Logind
    Logind -->|"user@1000 시작 요청"| PID1
    PID1 --> UserMgr["user@1000.service, systemd --user (vimkim)"]
    UserMgr --> DT["default.target"]
    DT --> S1["dev2-site.service"]
    DT --> S2["my-cubrid-prs.service"]
    DT --> S3["... enable된 서비스들"]
```

| 주체 | 정체 | 관련 명령 |
| --- | --- | --- |
| 시스템 매니저 | PID 1. root 소유. 시스템 서비스(sshd 등)를 관리 | `systemctl` (sudo) |
| logind | 누가 로그인했는지(세션) 관리. linger 사용자의 user manager를 띄움 | `loginctl` |
| user manager | 사용자마다 하나씩 뜨는 **또 하나의 systemd**. 그 사용자 소유 | `systemctl --user` |
| 유닛 | user manager가 관리하는 서비스, 타이머, 타깃 | `~/.config/systemd/user/` |

핵심 문장 하나만 기억하고 시작하세요.

> **user manager도 결국 PID 1이 관리하는 시스템 서비스 하나(`user@1000.service`)다.**
> linger는 "로그인 없이도 이 서비스를 띄워라"라는 표시다.

### 사전 문제

실습 전에 지금 알고 있는 것으로 답해 보세요. 실습을 마친 뒤 다시 풀어 보면 차이가 보입니다.

**Q0-1.** 문서의 세 요소(서비스 파일, enable, linger) 중 하나씩만 빠졌을 때, 재부팅 후 각각 어떤 일이 생길까요?

<details>
<summary>정답 보기</summary>

| 빠진 것 | 재부팅 후 결과 |
| --- | --- |
| 서비스 파일 | 그 사이트를 띄울 정의 자체가 없음. enable도 할 수 없음 |
| enable | user manager는 뜨지만 그 사이트만 안 뜸. 다른 사이트는 정상 |
| linger | user manager가 안 뜸. **모든** 사용자 서비스가 누군가 로그인할 때까지 안 뜸 |

</details>

**Q0-2.** `Restart=on-failure`만 있고 enable이 없으면 재부팅 후 뜰까요?

<details>
<summary>정답 보기</summary>

안 뜹니다. `Restart=`는 **이미 실행 중이던** 프로세스가 죽었을 때만 동작합니다. 부팅 시 시작은 enable(`WantedBy=`)이 담당합니다. 실습 4와 5에서 확인합니다.

</details>

---

## 실습 1. 지금 무엇이 돌고 있나

**목표:** systemd가 두 겹(시스템, 사용자)이라는 것을 눈으로 확인합니다.

```bash
ps -o pid,user,cmd -p 1
ps -o pid,user,cmd -C systemd
```

예상 결과:

```text
    PID USER     CMD
      1 root     /usr/lib/systemd/systemd rhgb --switched-root --system ...
   3016 vimkim   /usr/lib/systemd/systemd --user
```

`systemd` 프로세스가 두 개입니다. PID 1은 root의 `--system`, PID 3016은 vimkim의 `--user`입니다.

이제 user manager를 **시스템 쪽에서** 봅니다. `--user`가 없다는 점에 주의하세요.

```bash
systemctl status user@1000.service --no-pager | head -8
```

```text
● user@1000.service - User Manager for UID 1000
     Loaded: loaded (/usr/lib/systemd/system/user@.service; static)
     Active: active (running) since Mon 2026-12-07 23:00:43 KST; ...
   Main PID: 3016 (systemd)
```

`user@.service`는 **템플릿**입니다. `@` 뒤에 UID를 붙이면 그 사용자의 user manager 인스턴스가 됩니다.

같은 이름을 양쪽에서 조회해 봅니다.

```bash
systemctl status dev2-site --no-pager          # 시스템 매니저에게 물음
systemctl --user status dev2-site --no-pager   # user manager에게 물음
```

첫 번째는 `Unit dev2-site.service could not be found.`가 나옵니다. 문서의 "`--user`를 빼면 dev2 사이트가 보이지 않습니다"가 이 뜻입니다.

### 확인 문제

**Q1-1.** `sudo systemctl --user status dev2-site`는 왜 실패할까요?

<details>
<summary>정답 보기</summary>

`sudo`는 명령을 root로 실행합니다. `--user`는 "**실행한 사용자**의 user manager에 접속"이라는 뜻이므로 root의 user manager를 찾게 됩니다. vimkim의 서비스는 거기 없고, 대개 버스 연결 단계에서 실패합니다. 사용자 서비스는 그 사용자로, sudo 없이 다룹니다.

</details>

**Q1-2.** UID가 30033인 `dev` 계정의 user manager는 시스템 쪽에서 어떤 유닛 이름으로 보일까요?

<details>
<summary>정답 보기</summary>

`user@30033.service`입니다. 템플릿 `user@.service`에 UID를 붙인 인스턴스입니다. 실습 8에서 이 이름이 journal에 실제로 나옵니다.

</details>

**Q1-3.** 포트 9999에서 도는 dev2 포털 프로세스의 부모를 따라 올라가면 어디에 도착할까요? 아래 명령으로 확인해 보세요.

```bash
P=$(systemctl --user show -p MainPID --value dev2-site)
ps -o pid,ppid,cmd -p "$P"
ps -o pid,ppid,cmd --ppid "$P"
```

<details>
<summary>정답 보기</summary>

```text
uv run ... dev2-site   (자식)
  → just serve-dev2    (MainPID, 부모 PID 3016)
    → systemd --user   (PID 3016)
      → systemd        (PID 1)
```

user manager가 `just`를 직접 실행하고, `just`가 `uv`를 실행합니다. systemd가 추적하는 MainPID는 `ExecStart`로 띄운 `just`입니다.

</details>

**Q1-4.** `systemctl --user status`(유닛 이름 없이)를 실행하면 맨 위에 무엇이 나올까요? 실행해서 확인하세요.

<details>
<summary>정답 보기</summary>

user manager 전체의 상태와 cgroup 트리가 나옵니다. 트리 맨 위는 `user@1000.service`이고, 그 아래 `app.slice`에 서비스들이 매달려 있습니다. user manager 자신과 그 밑의 모든 서비스가 하나의 시스템 서비스 안에 들어 있다는 것이 보입니다.

</details>

---

## 실습 2. 실제 유닛 파일 읽기

**목표:** 유닛 파일의 세 섹션과, systemd가 파일을 찾는 위치를 압니다.

```bash
systemctl --user cat dev2-site
```

`cat`은 파일 경로를 맨 위에 주석으로 보여 주고, drop-in 덮어쓰기까지 합쳐서 보여 줍니다. `cat ~/.config/...`보다 이 명령을 쓰는 습관을 들이세요.

| 섹션 | 질문 | 대표 키 |
| --- | --- | --- |
| `[Unit]` | 이것은 무엇이고, 무엇보다 뒤에 떠야 하나 | `Description`, `After`, `Requires` |
| `[Service]` | 어떻게 실행하나 | `ExecStart`, `Type`, `Restart`, `Environment`, `WorkingDirectory` |
| `[Install]` | `enable`하면 어디에 매달리나 | `WantedBy` |

`[Install]`은 **실행 중에는 아무 의미가 없습니다.** `enable` 명령이 읽어서 심볼릭 링크를 만들 때만 쓰입니다. 실습 5에서 확인합니다.

user manager가 유닛 파일을 찾는 경로를 봅니다.

```bash
systemd-analyze --user unit-paths
```

목록 중 눈여겨볼 곳은 셋입니다.

| 경로 | 용도 |
| --- | --- |
| `~/.config/systemd/user` | 직접 작성한 유닛. dev2 사이트가 여기 있음 |
| `/run/user/1000/systemd/transient` | `systemd-run`이 만든 임시 유닛. 실습 7 |
| `/etc/systemd/user`, `/usr/lib/systemd/user` | 배포판, 관리자가 모든 사용자에게 주는 유닛 |

유닛 하나의 현재 상태를 기계가 읽기 좋은 형태로 보려면 `show`를 씁니다.

```bash
systemctl --user show dev2-site -p FragmentPath -p ActiveState -p NRestarts -p ExecMainStartTimestamp
```

### 확인 문제

**Q2-1.** 실행 중인 `dev2-site.service` 파일에서 `[Install]` 섹션을 지우고 `daemon-reload`하면, 지금 돌고 있는 포털은 어떻게 될까요? 재부팅 후에는요?

<details>
<summary>정답 보기</summary>

- 지금: 아무 영향 없습니다. `[Install]`은 실행에 쓰이지 않습니다.
- 재부팅 후: 이미 만들어진 `default.target.wants/` 링크가 남아 있으므로 **여전히 뜹니다**. 링크는 `enable` 시점에 만들어진 결과물이기 때문입니다.
- 다만 이후 `enable`을 하려 하면 "no installation config" 경고가 나고 링크를 만들지 못합니다.

</details>

**Q2-2.** 같은 이름의 `foo.service`가 `/etc/systemd/user/`와 `~/.config/systemd/user/` 양쪽에 있으면 어느 것이 쓰일까요?

<details>
<summary>정답 보기</summary>

`~/.config/systemd/user/` 쪽입니다. `unit-paths` 목록에서 앞에 있는 경로가 우선합니다. 관리자가 준 유닛을 내 계정에서만 바꾸고 싶을 때 이 규칙을 씁니다. `systemctl --user cat foo`의 첫 줄 주석으로 실제로 쓰인 파일을 확인할 수 있습니다.

</details>

**Q2-3.** `systemctl --user status`와 `systemctl --user show`는 각각 언제 쓸까요?

<details>
<summary>정답 보기</summary>

| 명령 | 출력 | 쓰는 때 |
| --- | --- | --- |
| `status` | 사람이 읽는 요약, cgroup 트리, 최근 로그 몇 줄 | 눈으로 상태 파악 |
| `show -p X` | `키=값` 형태의 속성 | 스크립트, 정확한 값 확인 (`MainPID`, `NRestarts`, `Result` 등) |

`show -p X --value`는 값만 출력하므로 `$(...)` 안에서 쓰기 좋습니다.

</details>

**Q2-4.** 문서의 `dev2-site.service` 예시에 `After=` 줄이 없습니다. 그래도 괜찮은 이유는 무엇일까요?

<details>
<summary>정답 보기</summary>

이 서비스는 다른 사용자 서비스에 의존하지 않고, 서버 하나를 띄울 뿐입니다. 순서가 필요 없으면 `After=`를 쓰지 않는 편이 낫습니다. systemd가 서비스들을 **병렬로** 시작할 수 있기 때문입니다. 실습 9의 부팅 기록에서 여러 서비스가 같은 시각에 시작되는 것이 그 결과입니다.

</details>

---

## 실습 3. 장난감 서비스 만들기

**목표:** 작성 → `daemon-reload` → `start` → 로그 확인의 기본 순환을 직접 돌립니다.

2초마다 숫자를 찍는 서비스를 만듭니다.

```bash
cat > ~/.config/systemd/user/learn-hello.service <<'EOF'
[Unit]
Description=learn: tick every 2 seconds

[Service]
Type=exec
ExecStart=/bin/bash -c 'i=0; while true; do i=$((i+1)); echo "tick $i"; sleep 2; done'
Restart=on-failure
RestartSec=3s

[Install]
WantedBy=default.target
EOF
```

파일을 만들었다고 systemd가 바로 아는 것은 아닙니다.

```bash
systemctl --user status learn-hello --no-pager    # 아직 모를 수도 있음
systemctl --user daemon-reload                    # 유닛 파일을 다시 읽게 함
systemctl --user start learn-hello
systemctl --user status learn-hello --no-pager
```

`status`에서 다음을 찾아보세요.

```text
● learn-hello.service - learn: tick every 2 seconds
     Loaded: loaded (.../learn-hello.service; disabled; preset: disabled)
     Active: active (running) since ...
   Main PID: 2953651 (bash)
     CGroup: /user.slice/user-1000.slice/user@1000.service/app.slice/learn-hello.service
             ├─2953651 /bin/bash -c ...
             └─2954883 sleep 2
```

- `disabled`: 지금 실행 중이지만 **부팅 시 자동 시작은 꺼져 있음**. 문서의 "enable하지 않은 서비스는 지금 실행 중이어도 재부팅 후에는 뜨지 않습니다"가 바로 이 상태입니다.
- `CGroup`: 이 서비스에 속한 모든 프로세스. 경로에 `user@1000.service`가 들어 있어, user manager 밑에 있다는 것이 보입니다.

로그를 실시간으로 봅니다. 끝낼 때는 `Ctrl-C`.

```bash
journalctl --user -u learn-hello -f
```

`echo`로 stdout에 쓴 내용이 그대로 journal에 들어갑니다. 서비스가 따로 로그 파일을 열 필요가 없습니다.

### 확인 문제

**Q3-1.** 서비스 파일의 `sleep 2`를 `sleep 1`로 고치고 `restart`만 하면 반영될까요? 직접 해 보세요.

<details>
<summary>정답 보기</summary>

반영되지 않습니다. systemd는 메모리에 올려 둔 옛 정의로 재시작합니다. `status`에 다음 경고가 뜹니다.

```text
Warning: The unit file, source configuration file or drop-ins of learn-hello.service changed on disk. Run 'systemctl --user daemon-reload' to reload units.
```

`daemon-reload` 후 `restart`해야 합니다. 문서 표의 "서비스 파일 수정 후 반영" 행이 이 두 명령을 묶은 것입니다.

</details>

**Q3-2.** CGroup 목록의 `sleep 2` 프로세스는 MainPID가 아닙니다. `systemctl --user stop learn-hello`를 하면 이 `sleep`은 어떻게 될까요?

<details>
<summary>정답 보기</summary>

함께 종료됩니다. systemd는 기본값(`KillMode=control-group`)으로 서비스의 cgroup 안에 있는 **모든 프로세스**를 정리합니다. 서버가 띄운 자식 프로세스가 고아로 남지 않는 것이 nohup이나 `&`로 띄울 때와의 큰 차이입니다.

</details>

**Q3-3.** `learn-hello` 로그 중 **최근 1분** 것만 보려면? **이번 부팅** 것만 보려면?

<details>
<summary>정답 보기</summary>

```bash
journalctl --user -u learn-hello --since "1 min ago"
journalctl --user -u learn-hello -b
```

`-n 50`(마지막 50줄), `-f`(따라가기), `-o cat`(타임스탬프 없이 메시지만)도 자주 씁니다.

</details>

**Q3-4.** 서비스가 stdout으로 출력한 내용을 journal 대신 파일에 남기고 싶다면 어떻게 할까요?

<details>
<summary>정답 보기</summary>

`[Service]`에 다음을 넣습니다.

```ini
StandardOutput=append:%h/learn-hello.log
StandardError=inherit
```

`%h`는 홈 디렉터리 경로로 바뀌는 지정자(specifier)입니다. 다만 journal이 시각, 부팅 구분, 검색을 모두 해 주므로 dev2 사이트처럼 journal에 두는 편이 대개 낫습니다.

</details>

---

## 실습 4. 죽여 보기: `Restart=on-failure`

**목표:** 무엇이 "실패"로 취급되어 재시작되는지 실험으로 확인합니다.

### 4-1. `kill -9`: 재시작된다

```bash
PID=$(systemctl --user show -p MainPID --value learn-hello); echo "$PID"
kill -9 "$PID"
systemctl --user status learn-hello --no-pager | head -4
```

1초 안에 보면 이런 상태입니다.

```text
     Active: activating (auto-restart) (Result: signal) since ...
    Process: 2953651 ExecStart=... (code=killed, signal=KILL)
```

3초(`RestartSec`) 후 다시 확인합니다.

```bash
systemctl --user show learn-hello -p ActiveState -p MainPID -p NRestarts
journalctl --user -u learn-hello -n 8 --no-pager -o cat
```

```text
learn-hello.service: Main process exited, code=killed, status=9/KILL
learn-hello.service: Failed with result 'signal'.
learn-hello.service: Scheduled restart job, restart counter is at 1.
Started learn: tick every 2 seconds.
tick 1
```

`MainPID`가 바뀌었고 `NRestarts=1`입니다. `tick`도 1부터 다시 셉니다. 새 프로세스이기 때문입니다.

### 4-2. `kill -TERM`: 재시작되지 않는다

```bash
PID=$(systemctl --user show -p MainPID --value learn-hello)
kill -TERM "$PID"
sleep 5
systemctl --user show learn-hello -p ActiveState -p Result
```

```text
ActiveState=inactive
Result=success
```

`on-failure`는 SIGTERM, SIGINT, SIGHUP, SIGPIPE로 인한 종료와 exit code 0을 **정상 종료**로 봅니다. 누군가 정중하게 끄라고 했다는 뜻이기 때문입니다.

| 종료 원인 | `on-failure` | `always` |
| --- | --- | --- |
| exit 0 | 재시작 안 함 | 재시작 |
| exit 1 등 0이 아닌 코드 | 재시작 | 재시작 |
| SIGKILL, SIGSEGV(크래시), OOM | 재시작 | 재시작 |
| SIGTERM | 재시작 안 함 | 재시작 |
| `systemctl stop` | 재시작 안 함 | 재시작 안 함 |

> [!NOTE]
> 재시작이 너무 잦으면 systemd가 포기합니다. 기본값은 10초 안에 5번 시작입니다. 넘으면 journal에 `Start request repeated too quickly.`가 찍히고 `failed` 상태로 멈춥니다. 이때는 `systemctl --user reset-failed learn-hello` 후 다시 `start`합니다.

다음 실습을 위해 다시 켭니다.

```bash
systemctl --user start learn-hello
```

### 확인 문제

**Q4-1.** 문서는 "`Restart=on-failure`는 재부팅이 아니라 **실행 중 장애**에 대응한다"고 합니다. 재부팅 후 다시 뜨게 하는 것은 무엇인가요?

<details>
<summary>정답 보기</summary>

enable(`default.target.wants/` 링크)과 linger(user manager 자동 시작)의 조합입니다.

</details>

**Q4-2.** `systemctl --user restart learn-hello`를 손으로 실행하면 `NRestarts`가 올라갈까요?

<details>
<summary>정답 보기</summary>

올라가지 않습니다. `NRestarts`는 `Restart=` 정책에 따른 **자동** 재시작만 셉니다. 그래서 `NRestarts`가 0이 아니면 "실행 중에 죽은 적이 있다"는 신호입니다. 수동 재시작 시각은 `ExecMainStartTimestamp`로 봅니다.

</details>

**Q4-3.** `ExecStart=/bin/false`, `Restart=on-failure`, `RestartSec=100ms`인 서비스를 시작하면 어떻게 될까요?

<details>
<summary>정답 보기</summary>

`/bin/false`는 바로 exit 1로 끝나므로 계속 재시작됩니다. 0.1초 간격이라 10초 안에 5번 제한에 걸립니다. 결과는 다음과 같습니다.

```text
NRestarts=5
ActiveState=failed
journal: Start request repeated too quickly.
```

이 서버에서 직접 확인한 결과입니다. 시작하자마자 죽는 서비스는 무한 재시작이 아니라 `failed`로 끝난다는 점을 기억하세요. 원인을 고친 뒤 `reset-failed`가 필요합니다.

</details>

**Q4-4.** Python 웹 서버가 `KeyboardInterrupt`(SIGINT)를 받고 종료했습니다. `Restart=on-failure`면 재시작될까요?

<details>
<summary>정답 보기</summary>

재시작되지 않습니다. SIGINT는 SIGTERM과 같이 정상 종료 신호로 취급됩니다. 어떤 경우에도 다시 띄워야 하는 서비스라면 `Restart=always`를 고려합니다. 대신 `always`는 일부러 exit 0으로 끝내도 다시 뜨므로, 끄려면 반드시 `systemctl --user stop`을 써야 합니다.

</details>

**Q4-5.** 포털을 잠깐 끄려고 `kill -9 <포털 PID>`를 했더니 5초 뒤 다시 떴습니다. 정말로 끄려면?

<details>
<summary>정답 보기</summary>

`systemctl --user stop dev2-site`입니다. `stop`은 systemd가 직접 끄는 것이라 재시작 정책이 적용되지 않습니다. 재부팅 후에도 안 뜨게 하려면 `disable`까지 합니다. 실제 서비스에서는 실습하지 마세요.

</details>

---

## 실습 5. `enable`과 `start`는 다르다

**목표:** `enable`의 실체가 심볼릭 링크 하나라는 것을 확인합니다.

```bash
ls ~/.config/systemd/user/default.target.wants/ | grep learn || echo "아직 없음"
systemctl --user enable learn-hello
ls -l ~/.config/systemd/user/default.target.wants/learn-hello.service
systemctl --user is-enabled learn-hello
systemctl --user is-active learn-hello
```

```text
Created symlink .../default.target.wants/learn-hello.service → .../learn-hello.service.
enabled
active
```

`enable`은 `[Install]`의 `WantedBy=default.target`을 읽고, `default.target.wants/` 디렉터리에 링크를 만들었을 뿐입니다. 프로세스는 건드리지 않습니다.

user manager가 부팅 때 `default.target`을 시작하면 무엇이 딸려 오는지 봅니다.

```bash
systemctl --user list-dependencies default.target --no-pager | head -20
```

`learn-hello.service`가 dev2 사이트들과 나란히 보입니다.

두 축은 독립입니다.

| | `start`함 (지금 실행 중) | `start` 안 함 |
| --- | --- | --- |
| `enable`함 | 지금도 돌고, 재부팅 후에도 뜸 | 지금은 꺼져 있지만 재부팅 후 뜸 |
| `enable` 안 함 | 지금은 돌지만 **재부팅 후 사라짐** | 아무 일 없음 |

`enable --now`는 두 가지를 한 번에, `disable --now`는 둘 다 끕니다.

이제 링크를 지웁니다. 프로세스는 계속 도는 것을 확인하세요.

```bash
systemctl --user disable learn-hello
systemctl --user is-enabled learn-hello   # disabled
systemctl --user is-active learn-hello    # active
```

### 확인 문제

**Q5-1.** 누군가 `default.target.wants/` 아래 링크를 `rm`으로 직접 지웠습니다. `disable`과 결과가 같을까요?

<details>
<summary>정답 보기</summary>

이 경우에는 같습니다. `enable`과 `disable`은 링크를 만들고 지우는 편의 명령입니다. 다만 `[Install]`에 `WantedBy=`, `Alias=` 등이 여러 개 있으면 `disable`이 전부 정리해 주므로 명령을 쓰는 편이 안전합니다.

</details>

**Q5-2.** 꺼져 있는 서비스에 `systemctl --user enable X`만 실행했습니다. 직후 `is-active X`의 결과는?

<details>
<summary>정답 보기</summary>

`inactive`입니다. `enable`은 링크만 만들고 시작하지 않습니다. 지금 바로 켜려면 `start`를 따로 하거나 `enable --now`를 씁니다. 이 차이 때문에 문서의 절차 3번이 `enable --now`입니다.

</details>

**Q5-3.** 인터넷 예제를 보고 사용자 서비스에 `WantedBy=multi-user.target`을 썼습니다. `enable`은 성공했는데 재부팅 후 안 뜹니다. 왜일까요?

<details>
<summary>정답 보기</summary>

`multi-user.target`은 **시스템** 매니저의 타깃입니다. user manager에는 그런 타깃이 없습니다. 확인해 보세요.

```bash
systemctl --user list-unit-files 'multi-user*'   # 0 unit files listed.
systemctl --user list-units --type=target --all
```

`enable`은 `multi-user.target.wants/`에 링크를 만들지만, 그 타깃을 시작하는 주체가 없으므로 아무것도 끌려오지 않습니다. 사용자 서비스는 `WantedBy=default.target`을 씁니다. 인터넷 예제 대부분이 시스템 서비스용이라 자주 하는 실수입니다.

</details>

**Q5-4.** `systemctl --user list-unit-files --state=enabled`와 `ls ~/.config/systemd/user/default.target.wants/`의 결과가 다를 수 있을까요?

<details>
<summary>정답 보기</summary>

다를 수 있습니다. 앞의 명령은 `timers.target.wants/` 등 **다른 타깃에 매달린** 유닛(예: 타이머)까지 모두 보여 줍니다. 뒤의 명령은 `default.target`에 매달린 것만 보여 줍니다. dev2에서는 타이머들이 앞의 목록에만 나옵니다.

</details>

---

## 실습 6. 셸 밖의 세계: `PATH`

**목표:** 문서가 `ExecStart`에 절대 경로를 쓰고 `Environment=PATH=...`를 따로 넣는 이유를 실패로 확인합니다.

user manager의 환경은 내 로그인 셸과 다릅니다.

```bash
systemctl --user show-environment | grep '^PATH'
echo "$PATH" | tr ':' '\n' | head -5
```

```text
PATH=/usr/local/bin:/usr/local/sbin:/usr/bin:/usr/sbin
```

`~/.local/bin`도 linuxbrew도 없습니다. systemd는 `.bashrc`를 읽지 않기 때문입니다.

### 6-1. 서비스 안에서 `just`와 `uv`가 보이는가

```bash
cat > ~/.config/systemd/user/learn-env.service <<'EOF'
[Service]
Type=oneshot
ExecStart=/bin/bash -c 'echo "PATH=$PATH"; command -v just || echo "just: not found"; command -v uv || echo "uv: not found"'
EOF
systemctl --user daemon-reload
systemctl --user start learn-env
journalctl --user -u learn-env -n 4 --no-pager -o cat
```

```text
PATH=/usr/local/bin:/usr/local/sbin:/usr/bin:/usr/sbin
just: not found
uv: not found
```

셸에서는 `command -v just`가 `/home/linuxbrew/.linuxbrew/bin/just`를 찾습니다. 서비스 안에서는 못 찾습니다.

### 6-2. `ExecStart`에 상대 이름을 쓰면

```bash
cat > ~/.config/systemd/user/learn-path.service <<'EOF'
[Service]
Type=oneshot
Environment=PATH=/home/linuxbrew/.linuxbrew/bin:/usr/bin:/bin
ExecStart=just --version
EOF
systemctl --user daemon-reload
systemctl --user start learn-path
systemctl --user status learn-path --no-pager | head -5
```

```text
× learn-path.service
     Active: failed (Result: exit-code) ...
    Process: ... ExecStart=just --version (code=exited, status=203/EXEC)
```

`Environment=PATH`를 넣었는데도 실패합니다. 이 실습에서 가장 중요한 함정입니다.

- `ExecStart`의 첫 단어는 systemd가 **자체 고정 경로**에서 찾습니다. `Environment=PATH`의 영향을 받지 않습니다.
- `Environment=PATH`는 **실행된 프로세스와 그 자식**이 보는 환경입니다. `just` 레시피 안에서 `uv`를 부를 때 필요합니다.
- `203/EXEC`는 "실행 파일을 찾지 못했거나 실행할 수 없음"을 뜻합니다. 서비스 실패 중 가장 흔한 코드입니다.

그래서 문서의 서비스 파일은 두 줄이 각자 역할을 나눠 맡습니다.

```ini
Environment=PATH=/home/vimkim/.local/bin:/home/linuxbrew/.linuxbrew/bin:...   # just가 부르는 uv 등을 위해
ExecStart=/home/linuxbrew/.linuxbrew/bin/just serve-dev2                      # just 자체는 절대 경로로
```

### 확인 문제

**Q6-1.** `dev2-site.service`에서 `ExecStart`는 절대 경로로 두고 `Environment=PATH` 줄만 지우면, 어디서 실패할까요?

<details>
<summary>정답 보기</summary>

`just` 자체는 뜹니다. 그다음 `serve-dev2` 레시피가 `uv run ...`을 실행하는 지점에서 `uv: command not found`로 실패합니다. 실제 journal에도 `exec uv run --locked dev2-site ...` 줄이 있어 레시피가 `uv`를 부른다는 것을 확인할 수 있습니다.

</details>

**Q6-2.** `ExecStart=/bin/ls ~/gh`처럼 `~`를 쓰면 홈 디렉터리로 바뀔까요? 바꾸려면?

<details>
<summary>정답 보기</summary>

바뀌지 않습니다. `ExecStart`는 셸을 거치지 않으므로 `~`, `*`, `$(...)`, `|`를 셸처럼 해석하지 않습니다. 이 서버에서 `ExecStart=/bin/echo ~ %h`를 실행하면 `~ /home/vimkim`이 출력됩니다. systemd 지정자 `%h`를 쓰거나, 셸 기능이 꼭 필요하면 `/bin/bash -c '...'`로 감쌉니다.

</details>

**Q6-3.** `WorkingDirectory=`를 쓰지 않은 사용자 서비스는 어느 디렉터리에서 실행될까요?

<details>
<summary>정답 보기</summary>

그 사용자의 홈 디렉터리입니다. 이 서버에서 `ExecStart=/bin/pwd`로 확인하면 `/home/vimkim`이 나옵니다. 시스템 서비스는 `/`에서 실행됩니다. `just`는 현재 디렉터리에서 `justfile`을 찾으므로, 문서의 서비스들은 `WorkingDirectory=`로 프로젝트 디렉터리를 지정합니다.

</details>

**Q6-4.** 모든 사용자 서비스에 같은 `PATH`를 주고 싶습니다. 서비스 파일마다 `Environment=PATH`를 쓰지 않는 방법은?

<details>
<summary>정답 보기</summary>

`~/.config/environment.d/*.conf` 파일에 `PATH=...`를 적습니다. user manager가 시작할 때 이 파일을 읽어 모든 서비스의 기본 환경으로 씁니다. 반영하려면 user manager를 다시 시작해야 하므로(재부팅 등) 즉시 반영되지는 않습니다.

`systemctl --user set-environment PATH=...`도 있지만 user manager가 다시 시작되면 사라집니다. 문서처럼 서비스마다 적는 방식은 반복적이지만, 파일 하나만 보고 실행 환경을 전부 알 수 있다는 장점이 있습니다.

</details>

**Q6-5.** `203/EXEC` 말고 `200/CHDIR`이 나왔다면 무엇을 의심해야 할까요?

<details>
<summary>정답 보기</summary>

`WorkingDirectory=`의 경로가 없거나 들어갈 권한이 없는 경우입니다. 프로젝트 디렉터리를 옮기거나 이름을 바꾸면 이 오류가 납니다. `2xx` 코드는 프로그램이 실행되기 **전에** systemd가 준비 단계에서 실패했다는 뜻입니다.

</details>

---

## 실습 7. `oneshot`과 임시(transient) 유닛

**목표:** PR calendar가 왜 별도의 boot oneshot 서비스를 두는지 이해합니다.

### 7-1. `Type=`의 차이

| Type | systemd가 "시작 완료"로 보는 시점 | 용도 |
| --- | --- | --- |
| `exec` | 실행 파일이 성공적으로 exec된 직후 | 계속 떠 있는 서버 (dev2 사이트들) |
| `simple` | fork 직후. exec 실패도 늦게 알게 됨 | `exec`의 옛 버전 |
| `oneshot` | 프로세스가 **끝난 뒤** | 한 번 실행하고 끝나는 작업 |

실습 6의 `learn-env`가 oneshot이었습니다. 상태를 보면 실행 후 `inactive (dead)`입니다. 정상입니다.

### 7-2. `systemd-run`으로 임시 유닛 만들기

```bash
systemd-run --user --unit=learn-transient -p Restart=on-failure /bin/sleep 300
ls /run/user/1000/systemd/transient/ | grep learn
systemctl --user cat learn-transient
```

```text
Running as unit: learn-transient.service
# /run/user/1000/systemd/transient/learn-transient.service
# This is a transient unit file, created programmatically via the systemd API. Do not edit.
[Service]
Restart=on-failure
ExecStart="/bin/sleep" "300"
```

파일이 `~/.config`가 아니라 `/run` 아래에 있습니다. `/run`은 메모리(tmpfs)라서 재부팅하면 비워집니다. `[Install]`도 없으므로 `enable`할 수도 없습니다.

멈추면 재부팅을 기다릴 필요도 없이 사라집니다.

```bash
systemctl --user stop learn-transient
ls /run/user/1000/systemd/transient/ | grep learn || echo "사라짐"
```

### 7-3. 실제 PR calendar 구조와 비교

```bash
systemctl --user cat my-cubrid-pr-review-dev2-boot.service
systemctl --user cat my-cubrid-pr-review-dev2.service | head -3
```

두 번째 유닛의 경로가 `/run/user/1000/systemd/transient/`인 것을 확인하세요. 그래서 다음 사슬이 필요합니다.

```mermaid
flowchart LR
    DT["default.target"] --> Boot["...-dev2-boot.service, oneshot, enable됨"]
    Boot -->|"just up-dev2"| Run["systemd-run --user"]
    Run --> Trans["...-dev2.service, transient, Restart=on-failure"]
    Trans -->|"just serve-dev2"| Server["PR calendar :8770"]
```

### 확인 문제

**Q7-1.** `list-dependencies default.target`에서 boot 서비스 앞에만 `○`(비활성)가 붙는 이유는 무엇일까요?

<details>
<summary>정답 보기</summary>

oneshot이라 `just up-dev2`를 실행하고 끝났기 때문입니다. 끝난 oneshot은 `inactive (dead)`가 정상입니다. 실제 서버는 그것이 만든 transient 유닛이 맡고 있습니다.

</details>

**Q7-2.** 계속 떠 있는 웹 서버를 실수로 `Type=oneshot`으로 등록하면 어떻게 될까요?

<details>
<summary>정답 보기</summary>

oneshot은 프로세스가 **끝나야** 시작 완료로 봅니다. 서버는 끝나지 않으므로 유닛이 계속 `activating (start)` 상태에 머물고, `systemctl --user start`도 돌아오지 않습니다. oneshot은 기본적으로 시작 타임아웃도 꺼져 있어서 스스로 풀리지 않습니다. 서버는 `Type=exec`를 씁니다.

</details>

**Q7-3.** `Type=oneshot`에 `RemainAfterExit=yes`를 더하면 무엇이 달라질까요?

<details>
<summary>정답 보기</summary>

프로세스가 끝난 뒤에도 유닛이 `active (exited)`로 남습니다. "무언가를 설정해 두는" 작업(마운트, 방화벽 규칙 등)에 씁니다. 이미 active이므로 `start`를 다시 해도 재실행되지 않습니다. `stop`하면 `ExecStop=`이 있을 경우 그것이 실행됩니다.

boot oneshot에는 없습니다. 그래서 `start`할 때마다 `just up-dev2`가 다시 실행됩니다.

</details>

**Q7-4.** `systemd-run --user`로 띄운 서버가 크래시로 죽고 `Restart=on-failure`로 다시 떴습니다. transient 유닛 파일은 이때 사라질까요?

<details>
<summary>정답 보기</summary>

사라지지 않습니다. 자동 재시작 중에도 유닛은 살아 있습니다. transient 유닛이 사라지는 때는 `stop`되어 완전히 비활성이 되었을 때와, `/run`이 비워지는 재부팅 때입니다.

</details>

**Q7-5.** PR calendar 본체를 처음부터 `~/.config/systemd/user/`의 일반 서비스 파일로 만들었다면 boot oneshot이 필요했을까요?

<details>
<summary>정답 보기</summary>

필요 없습니다. 일반 서비스 파일에 `WantedBy=default.target`을 넣고 enable하면 다른 사이트들처럼 부팅 시 뜹니다. 지금 구조는 `just up-dev2`라는 기존 실행 방식을 그대로 두고 부팅 경로만 덧붙인 형태입니다. 이렇게 하면 사람이 손으로 띄울 때와 부팅 때가 같은 명령을 씁니다. 대신 유닛이 둘이 되어 추적이 한 단계 늘어납니다. 새 사이트라면 일반 서비스 파일 방식이 더 단순합니다.

</details>

---

## 실습 8. linger: 로그인하지 않아도 user manager 띄우기

**목표:** linger가 켜진 사용자와 꺼진 사용자의 차이를 **지난 기록**으로 확인합니다. linger 설정은 바꾸지 않습니다.

### 8-1. 현재 설정 보기

```bash
loginctl show-user vimkim -p Linger -p State
ls /var/lib/systemd/linger/
loginctl list-sessions
```

```text
State=active
Linger=yes
vimkim
```

linger의 실체는 `/var/lib/systemd/linger/vimkim`라는 **빈 파일 하나**입니다. `enable`이 심볼릭 링크 하나였던 것과 비슷합니다. logind가 부팅 시 이 디렉터리를 읽어, 여기 있는 사용자의 `user@UID.service`를 시작합니다.

### 8-2. 자연 실험: linger가 없는 사용자는 어떻게 되나

dev2에는 linger가 꺼진 계정 `dev`(UID 30033)가 있습니다. 이번 부팅의 기록을 비교합니다.

```bash
journalctl -b --no-pager -o short | grep -E 'User Manager for UID|user-runtime-dir@'
journalctl -b -u systemd-logind --no-pager | grep -E 'session'
```

```text
Dec 07 23:00:42 dev2 systemd[1]: Starting User Manager for UID 1000...
Dec 07 23:00:43 dev2 systemd[1]: Started User Manager for UID 1000.
Dec 08 07:40:00 dev2 systemd[1]: Starting User Manager for UID 30033...
Dec 08 07:40:00 dev2 systemd[1]: Started User Manager for UID 30033.
Dec 08 07:43:13 dev2 systemd[1]: Stopping User Manager for UID 30033...
Dec 08 07:43:13 dev2 systemd[1]: Stopped User Manager for UID 30033.

Dec 08 07:40:00 dev2 systemd-logind[2308]: New session 2 of user dev.
Dec 08 07:43:03 dev2 systemd-logind[2308]: Session 2 logged out. Waiting for processes to exit.
```

| | vimkim (linger=yes) | dev (linger=no) |
| --- | --- | --- |
| user manager 시작 | 부팅 직후 23:00:42. 로그인 없이 | 로그인한 순간 07:40:00 |
| user manager 종료 | 계속 실행 중 | 로그아웃 10초 후 07:43:13 |
| 그 사용자의 서비스 | 항상 떠 있음 | 로그인해 있는 동안만 |

`dev`가 `enable`해 둔 서비스가 있었다면 07:40~07:43 사이에만 돌았을 것입니다. 문서의 "이 설정이 빠지면 1, 2번을 해 두어도 재부팅 후 아무것도 뜨지 않습니다"가 이 뜻입니다.

### 8-3. 세션과 user manager의 관계

```bash
systemctl list-dependencies --reverse user@1000.service --no-pager
```

지금은 SSH 세션(`session-NN.scope`)도 user manager를 붙잡고 있습니다. linger가 없으면 이것이 **유일한** 붙잡는 손입니다. 마지막 세션이 끝나면 logind는 user manager를 내립니다.

> [!NOTE]
> 다른 계정에 linger를 켜려면 `sudo loginctl enable-linger <user>`가 필요합니다. 내 계정에 대해서는 정책에 따라 sudo 없이 될 수도 있습니다. 이미 `Linger=yes`이므로 dev2에서는 다시 할 일이 없습니다.

### 확인 문제

**Q8-1.** `dev`의 user manager는 로그아웃(07:43:03) 후 정확히 10초 뒤(07:43:13)에 내려갔습니다. 왜 바로가 아니라 10초 뒤일까요?

<details>
<summary>정답 보기</summary>

logind 설정 `UserStopDelaySec=`의 기본값이 10초이기 때문입니다(`/etc/systemd/logind.conf`에 주석으로 기본값이 적혀 있음). 짧은 시간 안에 다시 로그인하면 user manager를 새로 띄우는 비용을 아끼려는 장치입니다.

</details>

**Q8-2.** linger가 켜져 있으면 `tmux` 안에서 띄운 서버도 로그아웃 후 살아남을까요? 그래도 서비스로 만드는 편이 나은 이유는?

<details>
<summary>정답 보기</summary>

대체로 살아남습니다. 다만 이유는 linger가 아니라 `/etc/systemd/logind.conf`의 `KillUserProcesses=no`(dev2 기본값)입니다. 세션 안의 프로세스는 linger와 별개로 다뤄집니다.

그래도 서비스가 낫습니다. 재부팅 후 자동 시작, 크래시 후 재시작, journal 로그, `status` 한 번으로 보는 상태를 tmux는 주지 않습니다.

</details>

**Q8-3.** linger 파일은 `/var/lib/systemd/linger/`에 있습니다. 내가 `touch`로 다른 사용자의 linger 파일을 만들 수 있을까요?

<details>
<summary>정답 보기</summary>

만들 수 없습니다. 이 디렉터리는 root 소유입니다(`ls -ld /var/lib/systemd/linger`로 확인). linger는 부팅 때 그 사용자의 프로세스를 띄우는 권한이므로, 다른 사용자에 대해서는 관리자 권한이 필요합니다. 정상 경로는 `loginctl enable-linger`이고, logind가 권한을 확인한 뒤 파일을 만듭니다.

</details>

**Q8-4.** linger가 꺼진 계정에서 `loginctl enable-linger`를 실행하면, 재부팅을 기다려야 서비스가 뜰까요?

<details>
<summary>정답 보기</summary>

기다리지 않아도 됩니다. logind는 linger를 켜는 즉시 그 사용자의 user manager를 시작합니다. user manager가 뜨면 `default.target`과 enable된 서비스도 함께 뜹니다. 그 후로는 로그아웃해도 내려가지 않습니다.

</details>

**Q8-5.** `user@1000.service` 자체가 `failed` 상태가 되면 dev2 사이트들은 어떻게 될까요?

<details>
<summary>정답 보기</summary>

모두 내려갑니다. 모든 사용자 서비스는 `user@1000.service`의 cgroup 안에 있기 때문입니다(Q1-4). 사용자 서비스가 한꺼번에 사라졌다면 개별 서비스보다 먼저 `systemctl status user@1000.service`와 `journalctl -u user@1000.service`(둘 다 `--user` 없이)를 봅니다.

</details>

---

## 실습 9. 지난 부팅을 처음부터 되짚기

**목표:** 문서의 "한 줄 요약" 흐름을 실제 타임스탬프로 확인합니다. 재부팅하지 않습니다. 기록이 증거입니다.

```bash
journalctl --list-boots --no-pager | tail -3
```

dev2의 journal은 디스크에 저장되므로(`/var/log/journal`) 이전 부팅 기록도 남아 있습니다. `0`이 현재 부팅, `-1`이 그 전입니다.

아래 명령으로 각 단계를 찾아 표를 직접 채워 보세요.

```bash
journalctl -b -o short-precise --no-pager | head -3                                  # 부팅 시작
journalctl -b -o short-precise --no-pager | grep 'User Slice of UID 1000'
journalctl -b -u user@1000.service -o short-precise --no-pager | head -3
journalctl --user -b -o short-precise --no-pager | grep -E 'dev2-site|Main User Target'
```

이번 부팅(2026-12-07)의 실제 값입니다.

| 시각 | 사건 | 문서의 단계 |
| --- | --- | --- |
| 23:00:31 | 커널 부팅 | 서버 부팅 |
| 23:00:36 | logind 시작, `User Slice of UID 1000` 생성 | systemd(PID 1), linger 확인 |
| 23:00:42 | `Starting User Manager for UID 1000` | `user@1000.service` |
| 23:00:44 | `dev2-site: serving 7 sites on http://<dev2-ip>:9999/` | enable된 서비스 시작 |
| 23:00:46 | `Reached target Main User Target` | `default.target` 도달 |

로그인 세션은 하나도 없던 시각입니다. 이것이 linger + enable + 서비스 파일 세 가지가 함께 동작한 증거입니다.

이전 부팅에서도 같은 흐름이었는지 `-b -1`로 확인해 보세요.

### 확인 문제

**Q9-1.** `Starting User Manager for UID 1000`은 `journalctl --user`가 아니라 `--user` 없는 journal에서 찾았습니다. 왜일까요?

<details>
<summary>정답 보기</summary>

user manager를 시작하는 주체가 PID 1(시스템 매니저)이기 때문입니다. 줄 앞의 `systemd[1]`이 그 표시입니다. 반대로 dev2-site 시작은 `systemd[3016]`(user manager)이 기록하므로 `--user` journal에 있습니다. 로그의 `[PID]`를 보면 누가 한 일인지 알 수 있습니다.

</details>

**Q9-2.** dev2-site는 23:00:44에 떴는데 `Reached target Main User Target`은 23:00:46입니다. 순서가 뒤바뀐 것일까요?

<details>
<summary>정답 보기</summary>

정상 순서입니다. 타깃에 "도달"했다는 것은 그 타깃이 끌어온 유닛들의 시작 작업이 **끝났다**는 뜻입니다. 서비스들이 먼저 병렬로 시작하고, 마지막 서비스까지 시작된 뒤 타깃 도달이 기록됩니다.

</details>

**Q9-3.** `/var/log/journal` 디렉터리가 없는 서버라면 이 실습에서 무엇을 할 수 없을까요?

<details>
<summary>정답 보기</summary>

이전 부팅 기록을 볼 수 없습니다. journal이 메모리(`/run/log/journal`)에만 저장되어 재부팅하면 사라지기 때문입니다. `-b -1`이 실패하고, "재부팅 후 왜 안 떴는지"를 사후에 조사할 수 없습니다. dev2는 디스크에 저장하므로 가능합니다.

</details>

**Q9-4.** 재부팅 후 `my-cubrid-prs`만 안 떴습니다. 원인을 찾기 위해 어떤 명령을 어떤 순서로 실행할까요?

<details>
<summary>정답 보기</summary>

```bash
systemctl --user is-enabled my-cubrid-prs          # 1. 부팅 시 시작 대상인가
systemctl --user status my-cubrid-prs --no-pager   # 2. 지금 상태와 마지막 종료 원인
journalctl --user -b -u my-cubrid-prs --no-pager   # 3. 이번 부팅에서 시작을 시도했나, 왜 실패했나
```

1이 `disabled`면 enable 문제입니다. 3에서 시작 시도는 있는데 실패했다면 `203/EXEC`, `200/CHDIR`, `command not found` 같은 실행 환경 문제를 의심합니다. 다른 사이트는 다 떴으므로 linger는 원인이 아닙니다.

</details>

---

## 실습 10. 정리

장난감 유닛을 모두 지웁니다.

```bash
systemctl --user disable --now learn-hello
systemctl --user stop learn-env learn-path 2>/dev/null
rm -f ~/.config/systemd/user/learn-hello.service ~/.config/systemd/user/learn-env.service ~/.config/systemd/user/learn-path.service
systemctl --user daemon-reload
systemctl --user reset-failed learn-path 2>/dev/null
systemctl --user list-units --all --no-pager | grep learn || echo "깨끗함"
```

### 확인 문제

**Q10-1.** 정리 순서에서 `rm` 전에 `disable --now`를 하는 이유는 무엇일까요? 순서를 바꾸면?

<details>
<summary>정답 보기</summary>

`disable`은 유닛 파일의 `[Install]`을 읽어 지울 링크를 찾습니다. 파일을 먼저 지우면 `default.target.wants/`에 **끊어진 링크**가 남을 수 있고, 메모리에 올라간 실행 중 프로세스도 정리되지 않은 채 남습니다. 끄고 → 링크를 지우고 → 파일을 지우고 → `daemon-reload` 순서가 안전합니다.

</details>

---

## 보너스: 타이머

dev2에는 서비스 말고 타이머도 많습니다. cron의 systemd 판입니다.

```bash
systemctl --user list-timers --no-pager
systemctl --user cat workflow-watchdog.timer
```

`X.timer`가 정해진 시각에 같은 이름의 `X.service`(보통 oneshot)를 시작합니다. 타이머 역시 `WantedBy=timers.target`으로 enable되어야 재부팅 후 다시 동작합니다. 실습 9의 journal에서 `Started Run cubrid-review-flow tick every 15 minutes.` 같은 줄이 타이머들이 켜진 기록입니다.

### 확인 문제

**QB-1.** 타이머로 도는 작업에서 enable해야 하는 것은 `.timer`일까요, `.service`일까요?

<details>
<summary>정답 보기</summary>

`.timer`만 enable합니다. `.service`는 타이머가 때마다 시작해 주므로 `[Install]`이 없어도 됩니다. `.service`까지 enable하면 부팅할 때 한 번 더 실행됩니다.

</details>

**QB-2.** 매일 03:00에 도는 타이머가 있는데 서버가 02:00~04:00에 꺼져 있었습니다. 그날 작업은 건너뛰어질까요?

<details>
<summary>정답 보기</summary>

기본값으로는 건너뜁니다. 타이머에 `Persistent=true`가 있으면, 켜진 뒤 놓친 실행을 한 번 수행합니다. cron에는 없는 기능입니다. `systemctl --user cat <이름>.timer`로 dev2 타이머들이 이 옵션을 쓰는지 확인해 보세요.

</details>

---

## 종합 문제

여러 실습의 내용을 묶어야 풀 수 있는 상황 문제입니다.

**S-1.** 새 사이트 `foo`를 만들고 `enable --now`까지 했습니다. 지금은 잘 뜹니다. `Linger=yes`이고 `is-enabled foo`도 `enabled`입니다. 그런데 재부팅 후 `foo`만 안 떴습니다. 원인 후보 두 가지는?

<details>
<summary>정답 보기</summary>

1. `WantedBy=`가 `default.target`이 아님. 예를 들어 `multi-user.target`이면 enable은 되지만 끌려오지 않습니다(Q5-3).
2. 부팅 때 시작은 했지만 실패함. 셸에서 손으로 `start`할 때는 우연히 맞던 환경이 부팅 때는 다른 경우입니다. 예를 들어 다른 서비스가 먼저 떠 있어야 하는데 `After=`가 없거나, 네트워크 마운트가 아직 준비되지 않은 경우입니다. `journalctl --user -b -u foo`로 확인합니다(Q9-4).

</details>

**S-2.** 포털이 하루에 몇 번 죽는 것 같다는 제보가 왔습니다. 지금 `status`는 `active (running)`입니다. 정말 죽었는지 어떻게 확인할까요?

<details>
<summary>정답 보기</summary>

```bash
systemctl --user show dev2-site -p NRestarts -p ExecMainStartTimestamp
journalctl --user -u dev2-site --since today --no-pager | grep -E 'Main process exited|Scheduled restart'
```

`NRestarts`가 0보다 크면 자동 재시작이 있었습니다(Q4-2). journal의 `Main process exited, code=...` 줄이 매번의 종료 원인(시그널, exit code)을 알려 줍니다. `Restart=on-failure`가 장애를 가려 주기 때문에, `status`만 보면 놓치기 쉽습니다.

</details>

**S-3.** 동료가 "dev2 포털 재시작하려고 `sudo systemctl restart dev2-site` 했는데 유닛이 없대요"라고 합니다. 무엇이라고 답할까요?

<details>
<summary>정답 보기</summary>

dev2 사이트는 시스템 서비스가 아니라 `vimkim` 계정의 **사용자 서비스**입니다. `vimkim`으로, sudo 없이 `systemctl --user restart dev2-site`를 실행해야 합니다. sudo를 붙이면 root의 user manager를 찾으므로 그래도 안 됩니다(Q1-1).

</details>

**S-4.** 서비스 파일의 포트를 9999에서 9998로 바꾸고 `restart`했는데 여전히 9999에서 뜹니다. 무엇을 빠뜨렸을까요?

<details>
<summary>정답 보기</summary>

`daemon-reload`입니다(Q3-1). 단, dev2-site는 포트를 서비스 파일이 아니라 `justfile`의 `serve-dev2` 레시피에서 정합니다. 그 경우에는 `justfile`만 고치고 `restart`하면 반영됩니다. 서비스 파일이 바뀌었을 때만 `daemon-reload`가 필요합니다. 어디서 값을 정하는지 먼저 `systemctl --user cat`으로 확인하세요.

</details>

**S-5.** 아래 서비스 파일에는 문제가 네 개 있습니다. 찾아보세요.

```ini
[Service]
Type=oneshot
WorkingDirectory=~/gh/my-new-site
ExecStart=just serve-dev2
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

<details>
<summary>정답 보기</summary>

1. `Type=oneshot`: 계속 떠 있는 서버이므로 `Type=exec`여야 합니다. oneshot이면 시작이 끝나지 않습니다(Q7-2).
2. `ExecStart=just ...`: 상대 이름이라 `203/EXEC`로 실패합니다. `/home/linuxbrew/.linuxbrew/bin/just`처럼 절대 경로를 쓰고, `just`가 부르는 도구를 위해 `Environment=PATH=...`도 넣어야 합니다(실습 6).
3. `WantedBy=multi-user.target`: 사용자 서비스에는 없는 타깃입니다. `default.target`이어야 합니다(Q5-3).
4. `WorkingDirectory=~/gh/...`: `~` 단독은 홈으로 해석하지만 `~/경로`는 허용되지 않습니다. 이 서버에서 확인하면 유닛이 아예 로드되지 않습니다.

   ```text
   WorkingDirectory= path is not absolute: ~/gh
   Loaded: bad-setting (Reason: Unit ... has a bad unit file setting.)
   ```

   `%h/gh/my-new-site`나 절대 경로를 씁니다(Q6-2).

</details>

**S-6.** 문서의 "한 줄 요약" 다섯 단계 각각에 대해, 그 단계가 끊겼을 때 확인할 명령을 하나씩 대 보세요.

<details>
<summary>정답 보기</summary>

| 단계 | 끊겼을 때 확인할 명령 |
| --- | --- |
| systemd(PID 1) | `journalctl --list-boots`. 부팅 자체가 됐는가 |
| linger → `user@1000.service` | `loginctl show-user vimkim -p Linger`, `systemctl status user@1000.service` |
| `default.target` | `systemctl --user list-dependencies default.target` |
| enable된 서비스 시작 | `systemctl --user is-enabled X`, `journalctl --user -b -u X` |
| `Restart=on-failure` | `systemctl --user show X -p NRestarts -p Result` |

</details>

---

## 증상별 원인 찾기

| 증상 | 먼저 볼 것 | 흔한 원인 |
| --- | --- | --- |
| `Unit ... could not be found` | `--user`를 붙였나 | 시스템 매니저에게 물음 |
| 파일을 고쳤는데 반영 안 됨 | `status`의 `Warning: ... changed on disk` | `daemon-reload` 안 함 |
| `status=203/EXEC` | `ExecStart` 첫 단어 | 상대 경로, 실행 권한 없음 |
| `status=200/CHDIR` | `WorkingDirectory=` | 경로 없음, 디렉터리 이동 |
| 서비스는 뜨는데 내부에서 `command not found` | `journalctl --user -u X` | `Environment=PATH` 누락 |
| 재부팅 후 이 서비스만 안 뜸 | `is-enabled X`, `WantedBy=` | enable 안 함, `multi-user.target` |
| 재부팅 후 모든 사용자 서비스가 안 뜸 | `loginctl show-user $USER -p Linger` | linger 꺼짐 |
| 죽었는데 다시 안 뜸 | `show -p Result -p NRestarts`, journal | SIGTERM, exit 0, `Start request repeated too quickly` |
| `start`가 돌아오지 않음 | `Type=` | 서버에 `oneshot`을 씀 |
| `systemd-run`으로 띄운 것이 재부팅 후 없음 | 유닛 경로가 `/run/...` | transient 유닛. boot oneshot 필요 |

## 다음에 읽을 것

실습을 마친 뒤 원문을 읽으면 훨씬 빨리 읽힙니다. 각 man 페이지는 dev2에서 `man`으로도 볼 수 있습니다.

| 주제 | 문서 |
| --- | --- |
| `[Unit]`, `[Install]`, 경로 | [systemd.unit(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) |
| `Type`, `Restart`, `ExecStart` | [systemd.service(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) |
| `Environment`, `WorkingDirectory`, `StandardOutput` | [systemd.exec(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) |
| `default.target` 등 특수 유닛 | [systemd.special(7)](https://www.freedesktop.org/software/systemd/man/latest/systemd.special.html) |
| user manager | [user@.service(5)](https://www.freedesktop.org/software/systemd/man/latest/user@.service.html) |
| linger, 세션 | [loginctl(1)](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html), [logind.conf(5)](https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html) |
| 사용자 환경 변수 | [environment.d(5)](https://www.freedesktop.org/software/systemd/man/latest/environment.d.html) |
| 임시 유닛 | [systemd-run(1)](https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html) |
| 타이머 | [systemd.timer(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) |
| 사용자 서비스 전반 | [ArchWiki: systemd/User](https://wiki.archlinux.org/title/Systemd/User) |
