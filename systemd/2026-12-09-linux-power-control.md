# Linux 전원 제어 명령과 상태 비교 (`poweroff` · `shutdown` · `halt` · `systemctl`)

현대 systemd 기반 Linux 배포판(Fedora, Ubuntu, Debian, Arch 등)에서는 전통적인 전원 제어 명령어들이 대부분 `/usr/bin/systemctl`에 대한 심볼릭 링크입니다. 겉보기에 비슷해 보여도 **즉시 실행 여부, 예약·취소 가능 여부, ACPI 전원 차단 여부, 메모리·디스크 상태 보존 방식**이 달라서 원격 SSH 환경이나 스마트 플러그 환경에서는 차이를 정확히 알고 써야 합니다.

## 1. 개요: `systemd` 환경에서의 실제 구조

Fedora 같은 systemd 배포판에서 `/usr/sbin/{poweroff,shutdown,halt,reboot}`를 확인하면 모두 `systemctl`을 가리킵니다.

```bash
# 대상 호스트에서 심볼릭 링크 확인
ls -l /usr/sbin/{poweroff,shutdown,halt,reboot}
# lrwxrwxrwx. 1 root root 16 ... /usr/sbin/halt -> ../bin/systemctl
# lrwxrwxrwx. 1 root root 16 ... /usr/sbin/poweroff -> ../bin/systemctl
# lrwxrwxrwx. 1 root root 16 ... /usr/sbin/reboot -> ../bin/systemctl
# lrwxrwxrwx. 1 root root 16 ... /usr/sbin/shutdown -> ../bin/systemctl
```

`systemctl`은 실행될 때 자기 자신의 호출 이름(`argv[0]`)을 보고 동작을 바꿉니다.

- `poweroff` → `systemctl poweroff` (서비스 정상 종료 후 ACPI 전원 차단)
- `halt` → `systemctl halt` (서비스 정상 종료 후 CPU 정지, **전원 차단은 보장하지 않음**)
- `reboot` → `systemctl reboot` (서비스 정상 종료 후 재부팅)
- `shutdown` → 시간 예약·`wall` 공지·취소(`-c`)가 가능한 래퍼 (기본 동작은 **1분 뒤 `poweroff`**)

---

## 2. 전원 제어 명령어 한눈에 비교표

| 명령어 | 동작 / systemd 타깃 | ACPI 상태 | 작업 상태 보존 | 장점 | 단점·주의점 | 추천 상황 |
| --- | --- | --- | --- | --- | --- | --- |
| `sudo poweroff` (`systemctl poweroff`) | 서비스 정상 종료 + sync + 전원 차단 (`poweroff.target`) | S5 (Soft Off) | 보존 안 됨 (종료) | 즉시 깔끔하게 종료되고 전원까지 확실히 꺼짐 | 예약 대기·취소(`-c`) 없음 | 원격 SSH나 스마트 플러그 환경에서 즉시 완전 종료할 때 |
| `sudo shutdown` (`-h`/`-P`/`-r`/`-c`, `+분`, `now`) | 예약/공지 후 종료·재부팅 (`shutdown.target` 경유) | S5 또는 재부팅 (`-r`) | 보존 안 됨 | 로그인 사용자에게 `wall` 공지, `+분` 예약 및 `shutdown -c` 취소 가능 | **인자 없이 치면 즉시 꺼지지 않고 1분 대기**(`+1`) | 여러 사용자가 접속한 서버, 유예 시간이 필요한 작업 |
| `sudo halt` (`systemctl halt`) | 서비스 정상 종료 + CPU 정지 (`halt.target`) | OS 정지 (전원 유지 가능) | 보존 안 됨 | 하드웨어 전원은 켠 채 커널만 멈춰야 하는 특수 디버깅 용도 | **팬·보드가 켜진 채 멈출 수 있음** (`halt -p`만 전원 차단) | 일반 사용에서는 비추천 (원격지에서 치면 재부팅도 안 됨) |
| `sudo reboot` (`systemctl reboot`) | 서비스 정상 종료 + 재부팅 (`reboot.target`) | 리셋 후 재부팅 | 보존 안 됨 | 커널 업데이트 적용, `--firmware-setup`으로 BIOS 직행 가능 | SSH 세션 끊김 (재연결 대기 필요) | 커널·드라이버 갱신 후 재시작, 원격에서 BIOS 진입 준비 |
| `sudo systemctl suspend` | 실행 상태를 RAM에 유지하고 저전력 대기 (`suspend.target`) | S0ix (`s2idle`) 또는 S3 (`deep`) | RAM에 유지 | 복귀가 매우 빠름 (1~5초), 열려 있던 앱·터미널 그대로 유지 | **정전·스마트 플러그 차단 시 작업 유실**, 절전 중 네트워크·Tailscale 중단 | 잠깐 자리 비우거나 WoL/물리 버튼으로 깨울 때 |
| `sudo systemctl hibernate` | RAM 내용을 디스크 swap에 저장 후 전원 차단 (`hibernate.target`) | S4 (Hibernate) | 디스크에 유지 | 전력 소비 0, 정전·플러그 차단에도 안전, 작업 상태 복구 | 복귀가 S3보다 느림, **RAM 이상 크기의 디스크 swap 필수** (zram 불가) | 장시간 완전 무소음/무전력 유지 + 작업 상태 보존 |
| `sudo systemctl hybrid-sleep` | RAM 유지(S3) + 디스크 swap 저장(S4) 동시 수행 (`hybrid-sleep.target`) | S3 + S4 백업 | RAM + 디스크 | 평소엔 S3처럼 즉시 복귀, 배터리가 닳거나 전원이 끊겨도 S4로 복구 | 진입 시 디스크 쓰기 시간 소요, 물리 디스크 swap 필수 | 정전 위험이 있는 환경에서 빠른 복귀를 원할 때 |
| `sudo systemctl suspend-then-hibernate` | 먼저 S3 절전 진입, 설정 시간 경과 후 자동 S4 전환 | S3 → S4 | RAM → 디스크 | 단기 부재는 빠른 복귀, 장기 부재는 무전력 절약 | `sleep.conf`의 `HibernateDelaySec=` 설정 및 디스크 swap 필요 | 노트북이나 장단기 부재가 섞이는 데스크톱 |
| `sudo systemctl kexec` | BIOS/UEFI POST를 건너뛰고 새 커널을 메모리에서 바로 실행 (`kexec.target`) | 하드웨어 리셋 생략 | 보존 안 됨 | POST가 긴 서버에서 재부팅 시간 대폭 단축 | 사전에 `kexec -l`로 커널 적재 필요, 펌웨어 초기화 안 됨 | 커널 테스트, POST가 수 분 걸리는 서버 |
| 강제 종료 (`poweroff -f` / `-ff`, SysRq `o`) | 서비스 정리 생략(`-f`) 또는 커널 `reboot()` 즉시 호출(`-ff`) | S5 | 보존 안 됨 | 시스템이 완전히 멈췄을 때 최후 탈출구 | **`-ff`는 `sync`도 생략해 파일시스템 손상 위험** | 정상 종료가 영구 멈춤에 걸렸을 때만 최후 수단으로 사용 |

---

## 3. `poweroff` vs `shutdown` vs `halt` 핵심 차이

가장 자주 헷갈리는 세 명령어의 차이를 핵심만 추리면 다음과 같습니다.

| 비교 항목 | `sudo poweroff` | `sudo shutdown` | `sudo halt` |
| --- | --- | --- | --- |
| 기본 동작 (인자 없음) | **즉시** 종료 + 전원 차단 | **1분 뒤(`+1`)** 전원 차단 예약 | **즉시** OS/CPU 정지 (**전원 유지 가능**) |
| 예약 시간 지정 | 불가 (`systemctl poweroff --when=` 사용) | 가능 (`+10`, `23:30`, `now`) | 불가 (`systemctl halt --when=` 사용) |
| 예약 취소 | 불가 | 가능 (`sudo shutdown -c`) | 불가 |
| `wall` 경고 방송 | 없음 | 예약 시 접속 터미널 전체에 공지 | 없음 |
| 재부팅 전환 | 불가 (`reboot` 사용) | `-r` 옵션으로 가능 (`shutdown -r now`) | 불가 |
| 전원 완전 차단 보장 | 보장 (ACPI Power Off) | 기본 보장 (`-P` 기본값, `-H` 주면 halt) | **보장 안 됨** (`-p` 붙여야 poweroff) |

### 꼭 알아둘 실무 포인트

1. **`shutdown`은 인자 없이 치면 바로 안 꺼진다**
   `sudo shutdown`만 실행하면 기본값이 `+1`분 예약입니다. 즉시 끄려면 `sudo shutdown -h now` 또는 `sudo shutdown -P now`를 주거나, 애초에 `sudo poweroff`를 쓰는 편이 명확합니다. 예약된 종료를 취소할 때는 `sudo shutdown -c`를 실행합니다.
2. **`halt`는 원격 호스트의 함정**
   `sudo halt`는 커널과 CPU를 정지(`System halted`)시키지만, 메인보드 PSU 전원을 끄지 않고 멈춰 둘 수 있습니다. 원격 SSH에서 `sudo halt`를 실행하면 SSH도 끊기고 전원도 안 꺼져 있고 재부팅도 되지 않아 물리적으로 전원 버튼을 누르러 가야 하는 상황이 생깁니다. 전원을 끄려면 `poweroff` 또는 `halt -p`를 사용하세요.
3. **`systemctl` 네이티브 옵션 (systemd 254+)**
   최신 systemd(`systemd 254` 이상, 예: Fedora 44의 `systemd 259`)에서는 전통적인 `shutdown` 대신 `systemctl` 자체 옵션이 더 직관적입니다.
   - `sudo systemctl poweroff --when="+10min"`: 10분 뒤 전원 차단 예약 (`--when=cancel`로 취소)
   - `sudo systemctl reboot --firmware-setup`: 다음 부팅 시 키보드 `Del`/`F2` 연타 없이 **바로 BIOS/UEFI 설정 화면으로 진입** (원격 작업 전 BIOS 설정 변경 시 유용)
   - `sudo systemctl poweroff -i` (`--ignore-inhibitors`): 다른 세션이나 업데이트 락(`systemd-inhibit`)이 막고 있어도 무시하고 종료

---

## 4. 절전·종료 상태(ACPI S0ix / S3 / S4 / S5) 비교 및 선택 흐름

### ACPI 전원 상태 비교표

| 항목 | `s2idle` (S0ix / Modern Standby) | `deep` (S3 / Suspend to RAM) | `hibernate` (S4 / Suspend to Disk) | `poweroff` (S5 / Soft Off) |
| --- | --- | --- | --- | --- |
| 전력 소비 | 높음 (수 W ~ 십수 W, 백그라운드 동작 가능) | 낮음 (RAM·Wake 회로 유지, 약 1~3 W) | **0 W 수준** (대기 전력만) | **0 W 수준** (대기 전력만) |
| 팬·LED | 팬 정지 가능, 전원 LED 점멸/점등 | 팬 정지, 전원 LED 점멸이 일반적 | **완전 정지 · LED 꺼짐** | **완전 정지 · LED 꺼짐** |
| 복귀 속도 | 즉시 (~1초) | 매우 빠름 (2~5초) | 느림 (10~30초, RAM 복원) | 부팅 시간 (20~40초) |
| RAM 상태 유지 | 유지 | 유지 | 디스크에 저장 후 전원 차단 | 유지 안 됨 |
| 정전 / 스마트 플러그 차단 안전성 | **위험 (작업 유실)** | **위험 (작업 유실)** | **안전** (디스크에 저장됨) | **안전** |
| 물리 디스크 swap 필요 여부 | 불필요 | 불필요 | **필수** (RAM 이상 크기, zram 불가) | 불필요 |
| WoL / 원격 깨우기 | NIC 유지 시 가능 (불안정할 수 있음) | BIOS `ErP=Disabled` + WoL 시 가능 | BIOS + NIC 지원 시 가능 | BIOS + NIC 지원 또는 스마트 플러그 AC 복구 |

### 상황별 선택 흐름도

```mermaid
flowchart TD
    Start["원격/로컬 PC 전원 제어 선택"] --> Q1{"작업 상태(열린 앱·메모리)를<br/>그대로 유지해야 하나?"}
    Q1 -->|아니오| Q2{"커널 업데이트 등으로<br/>재시작만 필요한가?"}
    Q2 -->|예| Reboot["sudo reboot<br/>(BIOS 진입은 --firmware-setup)"]
    Q2 -->|아니오| Q3{"예약·취소 또는<br/>다른 접속자에게 공지가 필요한가?"}
    Q3 -->|예| Shutdown["sudo shutdown -P +분 '메시지'<br/>(취소: sudo shutdown -c)"]
    Q3 -->|아니오| Poweroff["sudo poweroff<br/>(즉시 S5 완전 종료 · 스마트 플러그 안전)"]

    Q1 -->|예| Q4{"정전이나 스마트 플러그 OFF로<br/>전원이 완전히 끊길 수 있나?"}
    Q4 -->|아니오 · 빠른 복귀 우선| Suspend["sudo systemctl suspend<br/>(S0ix / S3 RAM 절전)"]
    Q4 -->|예 · 물리 디스크 swap 있음| HybridOrHib{"빠른 복귀도 필요하면 hybrid-sleep<br/>완전 무전력이면 hibernate"}
    HybridOrHib -->|빠른 복귀 + 백업| Hybrid["sudo systemctl hybrid-sleep"]
    HybridOrHib -->|완전 무전력 S4| Hibernate["sudo systemctl hibernate"]
    Q4 -->|예 · zram만 있음| PoweroffFallback["작업 저장·tmux 정리 후<br/>sudo poweroff 권장"]
```

---

## 5. 원격 SSH · 스마트 플러그 · 자동화 실전 패턴

### 패턴 1: 스마트 플러그 + BIOS `Restore after AC Power Loss = Power On`

유선 LAN(WoL)을 쓰기 어렵거나 본체의 팬·LED·대기 상태를 완전히 없애야 할 때 쓰는 조합입니다.

- **왜 `poweroff`(S5)만 써야 하나:** `systemctl suspend`(S3) 상태에서 스마트 플러그를 끄면 RAM 전원이 끊겨 강제 전원 차단과 동일해집니다. 파일시스템 저널 복구만 일어나고 저장하지 않은 작업은 모두 날아갑니다.
- **안전한 원격 종료 → 전원 차단 순서:**
  1. SSH 접속 상태에서 `sudo poweroff` 실행 (SSH 연결이 끊기는 것은 정상)
  2. 본체 팬·LED가 완전히 꺼지고 디스크 쓰기가 끝나도록 **15~20초 대기** (전력 측정 플러그라면 소비전력 0~2 W 확인)
  3. 스마트 플러그 `OFF` (또는 전력 임계값 기반 자동화 규칙으로 자동 `OFF`)
  4. 다시 쓸 때 스마트 플러그 `ON` → BIOS `AC Power Loss: Power On`으로 자동 부팅 → Wi-Fi/Tailscale 자동 연결 후 SSH 접속

### 패턴 2: 작업 중 실수로 꺼지지 않게 보호 (`systemd-inhibit`)

장시간 빌드, 테스트, 대용량 파일 전송 중에는 다른 세션이나 자동 절전 타이머가 시스템을 재우지 못하게 막을 수 있습니다.

```bash
# 현재 어떤 프로세스가 절전/종료를 막고 있는지 확인
systemd-inhibit --list

# 작업이 끝날 동안만 sleep과 shutdown을 막고 명령 실행
systemd-inhibit --what=sleep:shutdown --who="build" --why="long compile" make -j16
```

반대로, 정말 꺼야 하는데 누군가의 inhibit 락 때문에 막힌다면 `--ignore-inhibitors`(`-i`)를 붙입니다.

```bash
sudo systemctl poweroff -i
```

### 패턴 3: 시간 예약 종료와 취소

```bash
# 30분 뒤 전원 차단 + 접속된 터미널에 공지
sudo shutdown -P +30 "30분 후 유지보수로 종료합니다"

# 방금 건 예약 취소
sudo shutdown -c

# 최신 systemd(254+) 방식: 절대 시각 또는 상대 시간 지정
sudo systemctl poweroff --when="23:30"
sudo systemctl poweroff --when=cancel
```

### 패턴 4: 대상 호스트의 지원 상태 사전 진단 명령

새 리눅스 호스트에 원격 전원 루틴을 붙이기 전에 아래 4가지를 먼저 확인합니다.

```bash
# 1. 커널이 지원하는 절전 상태 확인 (freeze=s2idle, mem=S3, disk=S4)
cat /sys/power/state

# 2. suspend 시 실제로 선택되는 모드 확인 ([대괄호]가 현재 기본값)
cat /sys/power/mem_sleep

# 3. swap 구성 확인 (/dev/zram0만 있으면 hibernate 불가)
swapon --show

# 4. 전원 제어 명령이 systemd 심볼릭 링크인지 확인
ls -l /usr/sbin/{poweroff,shutdown,halt,reboot}
```

---

## 6. 자주 겪는 실수와 주의사항

- **`sudo shutdown`만 입력하고 왜 안 꺼지나 기다리는 실수**
  인자를 생략하면 기본 예약 시간이 `+1`분입니다. 바로 끄려면 `sudo poweroff` 또는 `sudo shutdown -P now`를 쓰세요.
- **`sudo halt`로 끄고 플러그를 바로 내리는 실수**
  `halt`는 전원을 끄지 않고 커널만 정지시킬 수 있습니다. 이 상태에서 플러그를 내리면 전원 차단 충격과 다르지 않을 수 있으니 반드시 `poweroff`를 사용하세요.
- **Fedora 기본 환경에서 `systemctl hibernate` 실패**
  Fedora는 기본 swap으로 디스크 파티션 대신 압축 메모리 기반 `/dev/zram0`를 사용합니다. zram은 전원이 꺼지면 사라지므로 `hibernate`와 `hybrid-sleep`이 동작하지 않거나 설정이 거부됩니다. S4가 꼭 필요하다면 RAM 크기 이상의 디스크 swap 파일/파티션과 `resume=` 커널 파라미터를 별도로 구성해야 합니다.
- **`-f`와 `-ff`의 치명적 차이**
  - `sudo poweroff -f`: systemd 서비스 종료 단계를 건너뛰고 즉시 파일시스템 마운트 해제·종료합니다. 응답 없는 서비스가 종료를 수 분째 막고 있을 때 사용합니다.
  - `sudo poweroff -ff`: `sync`조차 수행하지 않고 커널 `reboot(LINUX_REBOOT_CMD_POWER_OFF)` 시스템 콜을 즉시 호출합니다. **디스크 캐시가 기록되지 않아 데이터 손상 위험이 큽니다.**
- **원격 SSH에서 `sudo poweroff` 실행 시 터미널이 몇 초 멈춘 것처럼 보이는 현상**
  정상 동작입니다. `poweroff`가 네트워크 인터페이스와 `sshd`/`tailscaled`를 내리면서 TCP FIN 패킷을 보내기 전에 네트워크가 먼저 끊기기 때문에, 클라이언트 쪽 SSH가 응답 타임아웃을 잠시 기다리다가 끊어집니다.
