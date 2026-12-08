# dev2 사이트는 서버 재시작 후 어떻게 다시 뜨나

dev2(`<dev2-ip>`)의 사이트들은 **systemd 사용자 서비스(user service)** 로 실행됩니다.
root 권한이나 `/etc/systemd/system` 없이, 계정 하나(`vimkim`)의 systemd가 서비스를 관리합니다.

## 한 줄 요약

```
서버 부팅
  → systemd(PID 1)
  → linger가 켜진 사용자의 user manager 시작 (로그인 없이)   ← user@1000.service
  → default.target
  → enable된 서비스들 시작  (dev2-site, PR calendar, tc-health, ...)
  → 프로세스가 죽으면 Restart=on-failure로 5초 뒤 재시작
```

## 핵심 요소 세 가지

### 1. 서비스 파일: `~/.config/systemd/user/*.service`

사이트마다 "무엇을, 어디서, 어떻게 실행할지"를 적은 파일이 하나 있습니다. 예를 들어 dev2 포털(`:9999`)은 다음과 같습니다.

```ini
# ~/.config/systemd/user/dev2-site.service
[Unit]
Description=dev2 portal: links to dev2 sites on port 9999

[Service]
Type=exec
WorkingDirectory=/home/vimkim/gh/cubrid-dev2-site
Environment=PATH=/home/vimkim/.local/bin:/home/linuxbrew/.linuxbrew/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/home/linuxbrew/.linuxbrew/bin/just serve-dev2
Restart=on-failure        # 비정상 종료 시 재시작
RestartSec=5s

[Install]
WantedBy=default.target   # enable하면 부팅 시 시작
```

- `ExecStart`: 실제 서버 실행 명령입니다. 대부분 프로젝트의 `just serve-dev2`를 그대로 호출합니다.
- `Environment=PATH=...`: systemd는 셸 설정(`.bashrc`)을 읽지 않으므로 `just`, `uv` 등의 경로를 직접 적어 줍니다.
- `Restart=on-failure`: 프로세스가 죽으면 systemd가 다시 띄웁니다. 이 설정은 재부팅이 아니라 **실행 중 장애**에 대응합니다.

### 2. enable: `WantedBy=default.target`

```bash
systemctl --user enable dev2-site.service
```

이 명령은 `~/.config/systemd/user/default.target.wants/` 아래에 심볼릭 링크를 만듭니다.
user manager가 시작되어 `default.target`에 도달하면 이 디렉터리의 서비스들이 함께 시작됩니다.

```bash
ls -l ~/.config/systemd/user/default.target.wants/
# dev2-site.service -> /home/vimkim/.config/systemd/user/dev2-site.service
# my-cubrid-prs.service -> /home/vimkim/.config/systemd/user/my-cubrid-prs.service
# cubrid-tc-health.service -> /home/vimkim/.config/systemd/user/cubrid-tc-health.service
```

`enable`하지 않은 서비스는 지금 실행 중이어도 재부팅 후에는 뜨지 않습니다.

### 3. linger: 로그인하지 않아도 user manager 시작

사용자 서비스는 원래 **사용자가 로그인해야** 시작되고, 로그아웃하면 종료됩니다.
서버에는 아무도 로그인하지 않으므로 linger를 켜 둡니다.

```bash
sudo loginctl enable-linger vimkim     # 한 번만 설정 (/var/lib/systemd/linger/vimkim 생성)
loginctl show-user vimkim -p Linger    # Linger=yes 확인
```

linger가 켜져 있으면 부팅 시 `user@1000.service`(그 사용자의 systemd)가 자동으로 시작되고, 위 2번의 enable된 서비스들이 이어서 시작됩니다. 이 설정이 빠지면 1, 2번을 해 두어도 재부팅 후 아무것도 뜨지 않습니다.

## 변형: PR calendar(`:8770`)의 boot oneshot

PR calendar 본체는 `just up-dev2`가 `systemd-run --user`로 만드는 **임시(transient) 유닛** `my-cubrid-pr-review-dev2.service`입니다.
임시 유닛은 파일이 `/run/user/1000/systemd/transient/`에만 있어서 재부팅하면 사라집니다.

그래서 부팅 시 `just up-dev2`를 한 번 실행하는 oneshot 서비스를 따로 enable해 두었습니다.

```ini
# ~/.config/systemd/user/my-cubrid-pr-review-dev2-boot.service
[Service]
Type=oneshot
WorkingDirectory=/home/vimkim/gh/cubrid-dev2-pr-calendar
ExecStart=/home/linuxbrew/.linuxbrew/bin/just up-dev2

[Install]
WantedBy=default.target
```

흐름은 `boot oneshot → just up-dev2 → systemd-run(Restart=on-failure) → just serve-dev2`입니다.
공개 API(`my-cubrid-pr-review-public-api`)와 Dev Tunnel(`my-cubrid-pr-review-devtunnel`)은 일반 서비스 파일 방식입니다.

## 자주 쓰는 명령

| 하고 싶은 일 | 명령 |
| --- | --- |
| 실행 중인 사이트 목록 | `systemctl --user list-units --type=service` |
| 부팅 시 자동 시작 목록 | `systemctl --user list-unit-files --state=enabled` |
| 상태 확인 | `systemctl --user status dev2-site` |
| 로그 보기 | `journalctl --user -u dev2-site -n 50` |
| 재시작 | `systemctl --user restart dev2-site` |
| 서비스 파일 수정 후 반영 | `systemctl --user daemon-reload && systemctl --user restart dev2-site` |
| 부팅 시 자동 시작 켜기/끄기 | `systemctl --user enable --now X` / `systemctl --user disable --now X` |

`--user`를 빼면 시스템 서비스를 조회하므로 dev2 사이트가 보이지 않습니다.
`sudo` 없이 해당 계정(`vimkim`)으로 실행하세요.

## 새 사이트를 재부팅에 살아남게 하려면

1. `~/.config/systemd/user/<이름>.service`를 위 예시처럼 작성합니다. `Restart=on-failure`와 `WantedBy=default.target`을 넣습니다.
2. `systemctl --user daemon-reload`
3. `systemctl --user enable --now <이름>.service`
4. `loginctl show-user $USER -p Linger`가 `yes`인지 확인합니다. 계정당 한 번만 설정하면 됩니다.
