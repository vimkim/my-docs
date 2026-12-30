<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="my-docs: 개인 기술 문서와 오프라인 HTML 가이드">
  </picture>
</p>

<p align="center"><a href="./README.md">English</a> · <strong>한국어</strong></p>

개발하면서 이해한 개념과 반복해서 참고할 작업 흐름을 정리한 개인 기술 문서 모음입니다. 한국어 또는 영어 설명, 다이어그램, 실행 위치를 표시한 명령 예제로 기록합니다.

## 동작 방식

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="my-docs 저장소 구조와 열람 방식 다이어그램">
  </picture>
</p>

별도 빌드 단계나 사이트 생성기가 없습니다. Markdown 문서는 GitHub이나 로컬 편집기에서 바로 읽을 수 있고, 날짜가 붙은 JSON 파일은 조사표의 원본 API 스냅숏을 보관합니다. `git-submodule/index.html`은 GitHub에서 소스가 그대로 보이므로 파일을 내려받아 브라우저에서 열어야 합니다.

## 빠른 시작

저장소를 복제한 뒤 원하는 문서를 열거나 오프라인 HTML 가이드를 브라우저로 엽니다.

```sh
git clone https://github.com/vimkim/my-docs.git
cd my-docs
```

Markdown 문서는 GitHub에서 바로 볼 수 있고, `git-submodule/index.html`은 로컬 브라우저에서 열면 다이어그램과 단계별 커밋 포인터 실험을 사용할 수 있습니다.

## 문서 목록

| 주제 | 내용 |
| --- | --- |
| [Git submodule](git-submodule/) | 저장소 구조, 커밋 포인터, clone·update·수정·공유 workflow (단독 HTML 가이드) |
| [Daily workflow projects](workflow-tools/2026-10-27-project-shortlist.md) | 개발·조사·자동화 도구 11개 비교, 스타 수와 최근 푸시 날짜, 평가 순서. 2026-10-27 기준, 영어 문서 |
| [Official CLIs and MCP servers](workflow-tools/2026-10-28-official-cli-mcp-comparison.md) | 공식 CLI·MCP 14개 비교, 오픈 소스 여부, 생성·업데이트 날짜, 스타 수, 권한과 제약, CUBRID 업무 활용도. 2026-10-28 기준, 영어 문서 |
| [Herdr 에이전트 자동화](workflow-tools/2026-11-05-herdr-agent-workflows.md) | skill 활용, Git worktree workspace 그룹, pane·agent 식별자, 다른 workspace로 결과 전달, 상태·복원·SSH machine·사용자 단축키. Herdr TUI 0.9.3 기준 |
| [코드 이해·중복 탐지·리팩터링 도구](workflow-tools/2026-11-13-code-intelligence-refactoring-tools.md) | Serena·clangd 코드 인텔리전스, jscpd·PMD CPD 클론 탐지, ast-grep·Coccinelle 일괄 수정, clang-tidy·CodeQL 검증, rr·ccache 빌드 루프와 도입 우선순위. 2026-11-13 기준 |
| [에이전트 메모리 도구와 work-tracker](workflow-tools/2026-12-01-agent-memory-landscape.md) | claude-mem·agentmemory·TencentDB·tigerless·Hermes 코드 분석, beads·mem0 등 후보 분류, 벤치마크 현실 점검, 놓치고 있는 것 판정, work-tracker 개선 우선순위. 2026-12-01 기준 |
| [정적 분석·중복 탐지 도구 실사용 평가](workflow-tools/2026-11-13-static-analysis-tool-trial.md) | CUBRID `src`에 CodeQL·cppcheck·lizard·jscpd·PMD CPD를 실행한 시간·메모리·결과, 직접 확인한 실제 결함과 오탐, 도입 방식. 2026-11-13 기준 |
| [Cloudflare 정적 호스팅과 Wrangler](workflow-tools/2026-12-08-cloudflare-static-hosting-wrangler.md) | `cubrid-dev2-sos`의 `wrangler pages deploy` Direct Upload 흐름과 Cloudflare 권장 방식(Workers Static Assets·Git 연동·Cloudflare Tunnel) 비교. 2026-12-08 기준 |
| [AI 코딩 에이전트 하네스 비교](workflow-tools/2026-12-09-ai-coding-agent-landscape.md) | Pi(`earendil-works/pi`)·OMP(`can1357/oh-my-pi`)와 현재 CUBRID 스택(Claude Code·agy·Herdr) 비교, C++ LSP(`clangd`)·DAP(`gdb -i dap`)·Advisor·인증 제약, FOMO 판정과 도입 우선순위. 2026-12-09 기준 |
| [에이전트의 원격 머신 제어와 remote-box](workflow-tools/2026-12-10-remote-machine-control.md) | 직접 SSH·Herdr 옆 탭/`--machine`·Headless CLI·SSH MCP·A2A/ACP 비교, Tailscale+2계층 원격 MCP(`remote-box`) 아키텍처와 CUBRID 빌드·`perf` 측정 운영 가이드. 2026-12-10 기준 |
| [AI 변경사항 리뷰 도구와 Plannotator](workflow-tools/2026-12-15-ai-diff-review-tools.md) | AI 에이전트 변경을 리뷰하는 TUI(hunk·tuicr·revdiff 등)와 브라우저 도구(Plannotator·difit·crit 등) 30여 개의 스타 수·최근 푸시 비교, Plannotator 설치·원격 SSH 설정·코드/계획 리뷰·Herdr 연동 사용법. 2026-12-15 기준 |
| [agy 컨텍스트 소모와 Usage Limit 급감 분석](workflow-tools/2026-12-16-agy-context-and-usage-limit-analysis.md) | 1,188개 transcript 시계열과 `agy usage` 역산 교정, 1.5.30 512K 표시 기준 변경 착시, 12/15 Neon 캐시 미스·단일 대형 세션·병렬 버스트 원인 분해와 절감 가이드. 2026-12-16 기준 |
| [agy KV Cache 미스 심층 포렌식과 LCP 판별법](workflow-tools/2026-12-16-agy-kv-cache-miss-forensics.md) | 서버 Replica Switching·메모리 Eviction·agy Prompt Prefix 변경 3가설 검증, steps.metadata 왕복·경계 증거, 정적 21.4K prefix 실측과 원문 LCP 판별 절차. 2026-12-16 기준 |
| [오픈소스 프로젝트·프레임워크 탐색 도구 (CLI · API · MCP)](workflow-tools/2026-12-22-oss-repo-discovery-tools.md) | `GitHits`의 역할 구분, `gh search repos`·GitLab·Codeberg API, `ecosyste.ms`·`deps.dev` 건강도 검증, `OSS Insight` 종료 반영, `Context7`·`Octocode`·`src-cli`·큐레이션 소스와 `my-repo-find` 스킬 기본 조합. 2026-12-22 기준 |
| [효율적인 학습을 돕는 오픈소스 AI 도구 비교](workflow-tools/2026-12-22-ai-learning-tools-landscape.md) | `my-repo-find`로 발굴·검증한 오픈소스 AI 학습 도구 30여 개 비교(DeepTutor·OpenMAIC·Open Notebook·SurfSense·Anki+FSRS/MCP·Socratui·DeepWiki·PaperQA), 학습 효율 4단계 루프와 상황별 추천 조합. 2026-12-22 기준 |
| [대규모 코드베이스 위키·분석서 생성 도구 비교](workflow-tools/2026-12-22-repo-wiki-tools-landscape.md) | `my-repo-find`로 검증한 CodeWiki·deepwiki-open·OpenDeepWiki·deepwiki-rs·RepoWiki·LLM Wiki/DeepWiki 스킬 비교, C/C++ 대형 저장소 제약과 하이브리드 구축 가이드. 2026-12-22 기준 |
| [150만 LOC C/C++ DBMS(CUBRID)에 CodeWiki를 도입하는 이유](workflow-tools/2026-12-22-cubrid-codewiki-value-for-senior-cpp.md) | 시니어 C/C++ 엔지니어 관점의 CodeWiki 도입 장점 6가지(거대 `.c`/C++17 계층 분해, `SERVER`/`SA`/`CS` 모드·불변식 명시, `git diff` 증분 갱신과 실측 비용, 리뷰·온보딩·에이전트 공용 컨텍스트)와 `#ifdef`·stale 가드레일. 2026-12-22 기준 |
| [Windows 커스텀 영문 자판(Colemak·Colemakp)과 한글 두벌식 서베이](workflow-tools/2026-12-29-windows-colemak-korean-ime-survey.md) | Windows에서 `Right Alt` 한영 전환과 Desync 방지 기준의 4가지 접근 방식(AHK v2·Kanata+TCP·네이티브 TSF IME·MSKLC) 비교, `spec/colemakp.json` v1.0.0 기반 Rust TSF IME `colemak-krw`의 4-변종 불변 DLL 아키텍처와 Linux/macOS 확장 전략. 2026-12-29 기준 |
| [커리어·스킬 트래커(my-career-compass) 원샷 구축 프롬프트](workflow-tools/2026-12-30-career-compass-bootstrap-prompt.md) | 공개 GitHub 진단·4문항 방향 캘리브레이션·Private 커리어/스킬 커버리지 레포(TOML + stdlib Python + `justfile`)와 `AGENTS.md` 가드레일을 한 번에 구축하는 복사용 한/영 프롬프트. 2026-12-30 기준 |
| [범용 커리어·역량 트래커 원샷 구축 프롬프트 (`pwd` 기반)](workflow-tools/2026-12-30-general-career-compass-bootstrap-prompt.md) | GitHub/CS 비활성 사용자도 `pwd`의 이력서·성과 메모·JD만으로 맞춤형 역량 커버리지·학습 리마인더 워크스페이스를 구축하는 복사용 한/영 프롬프트. 2026-12-30 기준 |
| [systemd 사용자 서비스 실습](systemd/2026-12-08-user-services-lab.md) | dev2에서 직접 따라 하는 user manager·유닛 파일·`Restart=`·enable·`PATH`·oneshot과 transient 유닛·linger·부팅 journal 실습 10개와 확인 문제 51개(정답 접힘). [dev2 사이트 자동 시작 구조](systemd/2026-12-08-dev2-sites-autostart.md) 해설. systemd 252 기준 |
| [Linux 전원 제어 명령과 상태 비교](systemd/2026-12-09-linux-power-control.md) | `poweroff`·`shutdown`·`halt`·`reboot`·`systemctl suspend/hibernate/hybrid-sleep/kexec` 비교표, ACPI S0ix·S3·S4·S5 차이, 원격 SSH·스마트 플러그 안전 운영 가이드. 2026-12-09 기준 |
| [SQLite 저널 모드와 WAL](database/2026-12-10-sqlite-journal-modes-and-wal.md) | 6가지 `journal_mode`(`DELETE`·`TRUNCATE`·`PERSIST`·`MEMORY`·`WAL`·`OFF`) 비교표, 도입 역사, Redo-only/Cache Spill 동작 원리, 체크포인트 모드와 운영 제약. 2026-12-10 기준 |
| [TLA+와 검증 도구 비교](formal-verification/2026-11-05-model-checker-landscape.md) | TLC·Apalache·Quint·P·SPIN·Alloy·FizzBee·Veil·CBMC 비교, 15개 GitHub 저장소 통계, 보장 범위·산업 사례·AI 연동. 2026-11-05 기준 |
| [Linux 성능 측정 도구](linux-performance/2026-10-28-linux-db-performance-survey.md) | USE·thread 상태 기반 진단 순서, 도구 비교, 호스트 오류·slab 확인, FlameGraph 생성과 실험 기록. 2026-10-28 기준 |
| [C++·DB 성능 조사 예제](linux-performance/2026-10-28-performance-investigation-walkthrough.md) | 설명용 scan 회귀를 이용한 가설·반증·동일 완료량 비교·변경 검증, 측정 경계와 scaling 모델, 복사용 기록 양식 |
| [Linux C++ 디버깅·성능 실험](linux-performance/2026-10-28-cpp-debug-benchmark-workflow.md) | 소스 수정·재빌드가 가능한 환경의 빌드 구성, GDB·sanitizer, 벤치마크, 코드 계측·프로파일링과 변경 전후 검증. 2026-10-28 기준 |
| [Gregg 자료와 성능 문서 비교](linux-performance/2026-10-28-gregg-performance-coverage-review.md) | 2016 발표·Systems Performance 2판과 비교한 공통 범위, 중요한 누락, 생략 가능한 항목과 최신 기술 추가분. 2026-10-28 기준, 영어 문서 |

## 저장소 구조

```text
my-docs/
├── database/               # SQLite journal modes and WAL (1 md)
├── formal-verification/    # Model checker landscape + GitHub snapshot (1 md, 1 json)
├── git-submodule/          # Standalone offline HTML manual + README (1 html, 1 md)
├── linux-performance/      # Performance surveys, walkthroughs, and workflows (4 md)
├── systemd/                # User services lab, dev2 autostart, power control (3 md)
└── workflow-tools/         # Dated tool surveys, sub-reports, and JSON catalogs (29 md, 2 json)
```

## 작성 규칙과 라이선스

새 문서는 주제별 디렉터리에 `YYYY-MM-DD-<slug>.md` 형식으로 추가하고 `README.md`와 `README.ko.md` 목록에 함께 연결합니다. 단독 HTML 문서는 외부 요청 없이 오프라인에서 열리도록 스타일과 스크립트를 파일 안에 포함합니다.

`assets/readme/source/how-it-works.json`에서 아키텍처 다이어그램을 다시 만들 때는 저장소 루트에서 Archify `finalize`와 `export-svg.mjs`를 실행합니다.

이 저장소에는 별도의 라이선스 파일이 없습니다.
