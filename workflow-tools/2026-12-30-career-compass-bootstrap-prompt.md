# 커리어·스킬 커버리지 트래커 레포 원샷 구축 프롬프트

개발자가 코딩 에이전트(Claude Code, Codex, agy 등)에게 한 번에 맡겨 **객관적인 공개 GitHub 진단 → 방향 캘리브레이션 → Private 관리 레포 생성 → 스킬·CS 커버리지 관리 및 학습 리마인더 CLI 구축**까지 끝내는 재사용 프롬프트입니다.

웹 대시보드나 DB를 새로 만들다 본업을 놓치는 야크셰이빙(Yak-shaving)을 막기 위해, **Markdown + TOML SSOT + 표준 라이브러리 전용 Python 스크립트 2개 + 얇은 `justfile` + `AGENTS.md`** 구조로 제한합니다.

## 이 프롬프트로 한 번에 만들어지는 것

- 공개 GitHub 프로필의 강점·시그널 희석·리스크 객관 진단 리포트 및 JSON 베이스라인 스냅샷
- Private 커리어 방향·로드맵·플레이북·스킬 매트릭스 레포 (`<repo-name>`)
- `just next` / `just status` / `just skills` / `just study` / `just audit` / `just audit-dry` / `just check` / `just new-review` 진입점
- 에이전트가 "다음에 뭐 할까?", "공부 뭐 하지?"를 받을 때 동작하는 **코칭·WIP 브레이크·정직성 가드레일(`AGENTS.md`)**

## 사전 준비물

- `gh` CLI (GitHub 로그인 완료: `gh auth login`)
- `git`
- `python` **3.11+** (표준 라이브러리 `tomllib` 사용, 외부 패키지 불필요)
- `just` (선택: 없어도 `python utils/compass.py ...`로 동일하게 실행 가능)

---

## 복사용 통합 프롬프트 (한국어)

아래 코드 블록의 `[입력값]`만 채워서 코딩 에이전트 세션에 그대로 붙여넣으면 됩니다.

````markdown
아래 입력값을 기준으로 내 공개 GitHub 프로필을 객관 진단하고, 커리어 방향·GitHub 시그널 감사·CS/기술 스킬 커버리지 관리를 담당하는 **Private GitHub 레포**를 한 번에 구축해줘.

[입력값]
- GitHub 프로필: https://github.com/<github-username>
- 이력서/블로그 URL (있으면): <cv-url> / <blog-url>
- 생성할 Private 레포 이름: <repo-name> (예: my-career-compass)
- 로컬 저장 경로: <local-path>/<repo-name>
- 현재 연차/직군: <role-and-years> (예: 백엔드/시스템 엔지니어 2~3년차)
- AI 도움을 받아 쓰지만 혼자 깊이 알지는 못하는 영역 (과장 금지): <learning-or-ai-assisted-areas>

[진행 순서]

### Phase 0. 공개 GitHub 프로필 객관 진단 (파일 생성 전 먼저 보고)
`gh api` 공개 엔드포인트만 사용해 아래 지표를 수집하고, 채용 담당자/시니어 면접관 관점에서 **강점 · 약점/시그널 희석 · 채용시장 리스크 · 추천 개선 우선순위(Phase 1~3)**를 보고해줘.
- 프로필 bio, LinkedIn/블로그/CV 링크
- 전체 공개 레포 수, 오리지널/fork/archived 수
- 빈 description 수, 0스타 비율, 5스타+ 레포 수
- Pinned 레포 각각의 description / LICENSE / GitHub Actions CI(`.github`) 유무
- 대표 공개 기여 레포의 merged PR / code review 수, 최근 1년 기여 분포
- 페이지네이션은 `gh api ... --paginate --slurp`를 써서 JSON 파싱 오류를 피하고, OS 로케일 문제를 막기 위해 UTF-8로 처리해줘.

### Phase 1. 짧은 캘리브레이션 질문 (4문항 객관식)
레포를 생성하기 전에 아래 4가지를 짧게 물어보고 내 답을 `direction/heading.md`와 `direction/targets.md`에 반영해줘.
1. 목표 타임라인 (예: 당장 이직 / 6~12개월 / 1~2년 준비 모드 / 대학원)
2. 커리어 트랙 비중 (예: Core Systems·DB / Backend·Infra / AI Systems / 대학원)
3. 열어 둘 근무 지역·형태 (국내 / 해외 리모트 / 해외 이주 / 대학원)
4. 절대 양보하기 어려운 조건

### Phase 2. 과설계 금지 아키텍처로 Private 레포 스캐폴딩
웹 앱·데몬·DB·외부 Python 패키지를 쓰지 마. **Markdown + TOML + stdlib 전용 Python 3.11+(`tomllib`) + 얇은 `justfile`**로만 아래 구조를 만들어줘.

```text
<repo-name>/
├── AGENTS.md                     # 코치·리마인더·가드레일 규칙
├── README.md                     # 요약, 명령어 표, Baseline vs Target 스코어카드
├── justfile                      # zero-arg 1줄 레시피 (next, status, skills, study, audit, audit-dry, check, new-review)
├── direction/
│   ├── heading.md                # 강점, 트랙 비중, 1~2년 분기별 페이싱, 캘리브레이션
│   ├── positioning.md            # GitHub/CV/블로그/LinkedIn 메시지 정렬 & 공개 레포 기준
│   └── targets.md                # 타겟 조직 버킷 & 우선순위 역량 갭 맵 (Private 전용)
├── roadmap/
│   ├── phases.toml               # Phase 1~3 실행 SSOT (current_phase, wip_limit=3, status, DoD)
│   ├── next.md                   # 현재 WIP(최대 3개)와 다음 1스텝
│   └── backlog.md                # 충동 아이디어 격리 보관함 (승격 3조건 게이트)
├── skills/
│   ├── matrix.toml               # 도메인별 스킬 current/target(0-5), priority(P0/P1/P2), last_reviewed, evidence, next_study
│   └── rubric.md                 # 0-5 평가 기준표, 증거 기반 상향 규칙, P0 핵심 레퍼런스 맵
├── playbooks/
│   ├── github-hygiene.md         # Bio/README 리브랜딩, Pinned 6 기준, 레포 다이어트 가이드
│   ├── writing-pipeline.md       # 딥다이브 글 주제·근거·체크리스트 (직접 작성 원칙)
│   ├── oss-traction.md           # 대표 OSS 완성도 체크 & 외부 OSS PR 타겟/사전점검
│   └── interview-stories.md      # 대표 PR 의사결정·트레이드오프·검증 근거 템플릿
├── metrics/
│   ├── audit_github.py           # 공개 GitHub 시그널 감사 & 직전 스냅샷 대비 diff (stdlib + gh)
│   └── snapshots/                # YYYY-MM-DD.json 스냅샷 누적
├── reviews/
│   ├── YYYY-MM-baseline.md       # 오늘 진단 결과 요약
│   └── template-monthly.md       # 월간 회고 템플릿 (지표 변화 + 스킬 체크 포함)
└── utils/
    └── compass.py                # next, status, skills, study, check, new-review 백엔드 CLI
```

### Phase 3. `AGENTS.md`에 반드시 넣을 가드레일 4가지
1. **WIP 상한제(≤ 3) & Fail-Closed Scope Guard**: 새 사이드 레포나 툴 아이디어를 꺼내면 코드를 짜기 전에 *"목표 외부 시그널을 올리는가, 0스타 레포만 늘리는가?"*를 먼저 따져 `roadmap/backlog.md` 적재를 제안해줘.
2. **Honesty Guardrail**: `[입력값]`에 적은 AI 협업·학습 중인 영역은 핵심 전문성으로 과장하지 마. 화이트보드 면접에서 혼자 방어 가능한 역량만 전면에 배치해줘.
3. **User-Authored Writing Rule**: 블로그 글 본문은 내가 직접 쓴다. 에이전트는 PR diff·측정 수치·아웃라인 정리만 돕고 본문을 대필하거나 바로 발행하지 마.
4. **Skill Evaluation & Reminder Protocol**: *"공부 뭐 하지?"*, *"스킬 평가해줘"*, *"진도 체크"* 요청 시 `just skills`와 `just study`를 실행하고, 점수 상향 전에는 **3~5문항 소크라테스 구술 진단(정답 선공개 금지)** 또는 구현/PR 증거를 요구해줘. `P0` 스킬이 `UNREVIEWED`이거나 `30일` 이상 미점검이면 항상 리마인드해줘.

### Phase 4. 검증 & Private 레포 생성
1. `just audit`을 실행해 오늘 날짜 베이스라인 스냅샷을 저장해줘.
2. `just check`, `just skills`, `just study`, `just next`, `just status`가 모두 오류 없이 통과하는지 확인해줘 (`justfile`의 모든 공개 레시피는 `just --choose`에 뜨도록 필수 인자 없이 1줄로 작성).
3. `git init -b main` → 첫 커밋 → `gh repo create <github-username>/<repo-name> --private`로 **반드시 Private** 생성·푸시하고 `gh repo view --json isPrivate`로 `isPrivate: true`를 검증해줘.
4. 완료 후 현재 지표 스코어카드, 스킬 커버리지 초기값, 그리고 가장 먼저 실행할 Phase 1 액션 1개만 간결하게 안내해줘.
````

---

## Copy-Paste One-Shot Prompt (English)

````markdown
Using the inputs below, objectively audit my public GitHub profile and build a **private GitHub repository** that tracks my career direction, GitHub signal hygiene, and CS/engineering skill coverage end-to-end.

[Inputs]
- GitHub profile: https://github.com/<github-username>
- CV / Blog URLs (optional): <cv-url> / <blog-url>
- Private repo name: <repo-name> (e.g., my-career-compass)
- Local path: <local-path>/<repo-name>
- Current role & experience: <role-and-years>
- Areas used with AI or still learning (do NOT overclaim): <learning-or-ai-assisted-areas>

[Execution Steps]

### Phase 0. Public GitHub Audit (report before creating files)
Query only public endpoints via `gh api` (use `--paginate --slurp` and UTF-8 handling). From a hiring-manager / senior-engineer lens, report strengths, signal dilution, hiring risks, and a Phase 1-3 improvement plan covering: bio/links, total/original/fork/archived repo counts, missing descriptions, zero-star ratio, >=5-star repos, Pinned 6 health (description, LICENSE, `.github` CI), merged PRs/reviews in flagship public repos, and last-year contribution mix.

### Phase 1. Short 4-Question Calibration
Before scaffolding, ask 4 quick multiple-choice questions to capture: (1) target timeline, (2) track weights (e.g., Core Systems/DB vs Backend/Infra vs AI Systems vs Grad School), (3) location/work-mode preferences, and (4) non-negotiable job criteria. Write the answers into `direction/heading.md` and `direction/targets.md`.

### Phase 2. Anti-Yak-Shaving Architecture
No web app, daemon, database, or third-party Python packages. Use **Markdown + TOML + stdlib-only Python 3.11+ (`tomllib`) + thin zero-arg `justfile` recipes**:
- `AGENTS.md`, `README.md`, `justfile` (`next`, `status`, `skills`, `study`, `audit`, `audit-dry`, `check`, `new-review`)
- `direction/` (`heading.md`, `positioning.md`, `targets.md`)
- `roadmap/` (`phases.toml` with `wip_limit = 3`, `next.md`, `backlog.md`)
- `skills/` (`matrix.toml` with 0-5 `current`/`target`, `priority`, `last_reviewed`, `evidence`, `next_study`; `rubric.md` with strict evidence rules and curated references)
- `playbooks/` (`github-hygiene.md`, `writing-pipeline.md`, `oss-traction.md`, `interview-stories.md`)
- `metrics/` (`audit_github.py`, `snapshots/`)
- `reviews/` (`YYYY-MM-baseline.md`, `template-monthly.md`)
- `utils/compass.py`

### Phase 3. Four Mandatory Guardrails in `AGENTS.md`
1. **WIP Cap (<= 3) & Fail-Closed Scope Guard**: Before scaffolding any new side repo, challenge whether it improves target market signal or just adds another 0-star repo; park low-leverage ideas in `roadmap/backlog.md`.
2. **Honesty Guardrail**: Never frame AI-assisted or actively learning topics as solo headline specialties; lead only with work defensible cold in a whiteboard interview.
3. **User-Authored Writing Rule**: Blog prose is written directly by the user; agents only gather PR diffs, measurements, and outlines.
4. **Skill Evaluation & Reminder Protocol**: On study/skill requests, run `just skills` and `just study`. Never raise a skill score without shipped proof or passing a 3-5 question Socratic quiz (no answer leaking). Surface reminders for `UNREVIEWED` or stale (>30d) `P0` skills.

### Phase 4. Verify & Create Private Repo
1. Run `just audit` to save the baseline snapshot.
2. Verify `just check`, `just skills`, `just study`, `just next`, and `just status` pass cleanly (all public `justfile` recipes must be zero-arg and 1-3 lines so `just --choose` works).
3. Run `git init -b main`, commit, and create the repo with `gh repo create <github-username>/<repo-name> --private`, verifying `isPrivate: true`.
4. Return a concise summary with the baseline scorecard, initial skill coverage, and the single highest-leverage Phase 1 action.
````

---

## 생성 후 실제 운영 루틴

| 상황 | 실행 / 요청 | 역할 |
| --- | --- | --- |
| 오늘 뭐 하지? | `just next` | 현재 Phase 진행률, WIP(≤3), 최상단 학습 리마인더 확인 |
| 내 스킬 빈틈은? | `just skills` | 6개 도메인 커버리지(`%`), `UNREVIEWED`/`STALE` 항목 확인 |
| 공부 뭐부터 하지? | `just study` | `P0` 우선순위 + gap 기준 Top 3 학습 액션 제시 |
| 실력 검증하기 | 에이전트에게 *"이 스킬 4문항 구술 진단해줘"* | 소크라테스 질의 통과 시에만 `skills/matrix.toml` 상향 |
| 월간 점검 | `just audit && just new-review` | 공개 GitHub 스냅샷 diff 저장 + 월간 회고 생성 |

## 직접 구축하며 얻은 실전 팁

1. **AI가 치켜세운 스킬·도구는 바로 걷어내라**: 공개 프로필에 과장된 키워드가 들어가면 면접에서 바로 리스크가 된다. 혼자 화이트보드에서 설명할 수 있는 역량만 전면에 두는 편이 훨씬 강하다.
2. **공개 레포 정리 전 보호 대상을 먼저 걸러라**: `has_pages == true`(GitHub Pages), 이력서(CV) 링크, 외부 fork, 공개 PR 본문이 링크하는 문서 레포는 Private 전환 대상에서 제외한다.
3. **블로그 글은 대필 대신 아웃라인·증거 수집까지만**: AI가 쓴 매끈한 글보다 본인이 겪은 트레이드오프·한계·실패가 담긴 글이 훨씬 신뢰도가 높다.
4. **트래킹 도구 자체를 키우지 마라**: 웹 UI나 DB를 붙이고 싶어지는 순간이 바로 본업(실력 축적·PR·글쓰기)을 놓치는 신호다. Markdown + TOML + 얇은 CLI가 상한선이다.
