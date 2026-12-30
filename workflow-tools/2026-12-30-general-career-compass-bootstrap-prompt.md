# 범용 커리어·역량 커버리지 트래커 원샷 구축 프롬프트 (`pwd` 로컬 자료 기반)

활성화된 공개 GitHub이나 개발/CS 직군이 아니어도 쓸 수 있는 범용 버전입니다. **현재 작업 폴더(`pwd`)에 이력서·포트폴리오·성과 메모·관심 채용공고(JD)를 모아둔 상태**에서 AI 에이전트에게 그대로 붙여넣으면, 로컬 자료를 분석해 **맞춤형 커리어 방향·역량 커버리지 매트릭스·학습 리마인더 시스템**을 한 번에 구축해 줍니다.

PM, 디자이너, 마케터, 데이터/분석, 재무, 운영, 연구자, 취업 준비생, 그리고 사내(Private) 레포 위주로 일해 공개 GitHub가 비어 있는 개발자까지 모두 사용할 수 있습니다.

## 사전 준비물 & `pwd`에 넣어두면 좋은 자료

- **필수**:
  - 로컬 파일을 읽고 쓸 수 있는 AI 에이전트 (Claude Code, Codex, agy 등)
  - `python` **3.11+** (표준 라이브러리 `tomllib` 사용, 외부 패키지 불필요)
- **선택**:
  - `git`, `gh` CLI (Private GitHub 백업을 원할 때만)
  - `just` (없어도 `python utils/compass.py ...`로 동일하게 실행 가능)
- **`pwd`에 모아두면 진단 품질이 확 올라가는 자료**:
  - 최신 이력서 / 경력기술서 (`.md`, `.txt`, `.pdf`, `.docx`)
  - 최근 1~2년 프로젝트·성과·회고 메모
  - 포트폴리오 / 발표자료 / 대표 결과물 목록 (`.pptx`, 링크 메모 등)
  - 관심 있는 채용공고(JD) 2~3개 (역량 갭 분석 정확도가 크게 높아짐)
  - 수강 이력·자격증·공부 중인 주제 메모

---

## 복사용 범용 통합 프롬프트 (한국어)

커리어 자료를 모아둔 폴더에서 에이전트를 열고, `[입력값]`만 채워 그대로 붙여넣으면 됩니다.

````markdown
현재 작업 폴더(`pwd`)에 모아둔 내 커리어 자료를 읽고 객관적으로 진단한 뒤, 커리어 방향·경험 정리·직무 역량 커버리지·학습 리마인더를 관리하는 로컬 워크스페이스(원하면 Private GitHub 백업 포함)를 한 번에 구축해줘.

[입력값]
- 목표 직군/역할: <target-role> (예: 프로덕트 매니저, 데이터 분석가, UX 디자이너, 마케터, 백엔드/인프라 엔지니어 등)
- 현재 연차/상황: <current-stage> (예: 2년차 현업 / 취업 준비생 / 직무 전환 준비)
- 생성할 트래커 폴더명: <tracker-dir> (예: career-compass — 기존 원본 자료와 섞이지 않게 하위 폴더로 생성)
- Git / Private GitHub 백업 여부: <yes-private / local-only>
- 도움받아 해봤거나 아직 배우는 중이라 과장하면 안 되는 영역: <learning-or-assisted-areas>

[진행 순서]

### Phase 0. `pwd` 로컬 커리어 자료 전수 조사 & 객관 진단 (파일 생성 전 먼저 보고)
`pwd` 안의 읽기 가능한 파일(`.md`, `.txt`, `.pdf`, `.docx`, `.pptx`, `.csv`, `.xlsx` 등)을 살펴보고(**원본 파일 수정·이동·삭제 절대 금지**), 채용 담당자/면접관 관점에서 아래 4가지를 먼저 보고해줘.
1. **확인된 강점과 정량 성과**: 실제로 숫자·결과·산출물로 뒷받침되는 경험
2. **증거 부족·모호한 서술**: "기여했다", "참여했다"처럼 근거가 약하거나 보강이 필요한 부분
3. **목표 직군(및 `pwd` 내 JD) 대비 역량 갭**: 우선순위가 높은 빈틈 3~5개
4. **민감 정보·NDA 주의**: 연락처, 회사 기밀, 고객 데이터, 연봉/내부 지표 등 외부에 공유되면 안 되는 파일이나 문구 경고

읽을 수 없는 바이너리·이미지 파일이 있으면 추측하지 말고 목록만 알려줘.

### Phase 1. 짧은 캘리브레이션 인터뷰 (4문항 객관식)
폴더와 파일을 만들기 전에 아래 4가지를 짧게 물어보고, 내 답을 `direction/heading.md`와 `direction/targets.md`에 반영해줘.
1. 목표 타임라인 (예: 당장 지원 / 6~12개월 / 1~2년 준비 모드 / 대학원·장기 전환)
2. 커리어 트랙/직무 비중 (`pwd` 자료를 바탕으로 현실적인 후보 2~3개와 비중 제안)
3. 열어 둘 근무 형태·지역·조직 유형 (국내 / 해외 리모트 / 이주 / 대학원 등)
4. 절대 양보하기 어려운 핵심 조건

### Phase 2. 과설계 금지 · 로컬 완결형 아키텍처
웹 앱·데몬·DB·외부 Python 패키지를 쓰지 마. 원본 자료는 그대로 두고 `<tracker-dir>/` 아래에 **Markdown + TOML + stdlib 전용 Python 3.11+(`tomllib`)**로만 아래 구조를 만들어줘 (`just`가 설치되어 있으면 얇은 zero-arg `justfile`도 추가).

```text
<tracker-dir>/
├── AGENTS.md                     # 코치·리마인더·가드레일 규칙
├── README.md                     # 사용법, 명령어 표, 현재 상태 요약
├── justfile                      # (선택) just가 있을 때만: next, status, skills, study, audit, check, new-review
├── direction/
│   ├── heading.md                # 확인된 강점, 트랙 비중, 1~2년 분기별 페이싱, 캘리브레이션
│   ├── positioning.md            # 이력서/포트폴리오/LinkedIn/자기소개 메시지 정렬 기준
│   └── targets.md                # 관심 기업·팀·프로그램 & 우선순위 역량 갭 맵 (Private 전용)
├── roadmap/
│   ├── phases.toml               # Phase 1~3 실행 SSOT (current_phase, wip_limit=3, status, DoD)
│   ├── next.md                   # 현재 WIP(최대 3개)와 다음 1스텝
│   └── backlog.md                # 충동 강의/자격증/사이드 프로젝트 격리 보관함 (승격 3조건 게이트)
├── skills/
│   ├── matrix.toml               # 목표 직군에 맞춘 4~6개 도메인 · 15~25개 역량 (current/target 0-5, P0/P1/P2, last_reviewed, evidence, next_study)
│   └── rubric.md                 # 0-5 평가 기준표, 증거 기반 상향 규칙, P0 핵심 학습 레퍼런스 맵
├── playbooks/
│   ├── resume-portfolio-hygiene.md # 이력서·포트폴리오·LinkedIn 정리 체크리스트
│   ├── jd-gap-analysis.md          # `pwd` 내 JD(또는 관심 공고) 요구사항 대비 현재 증거 매핑
│   ├── experience-stories.md       # 대표 경험 STAR/의사결정 스토리 (성과·대안·근거·내 역할)
│   └── learning-plan.md            # 분기별 핵심 학습 순서 & 실습/산출물 마일스톤
├── metrics/
│   ├── audit_career.py           # 외부 API 없이 로컬 지표 스냅샷 저장 & 직전 대비 diff (스킬 커버리지, P0 미점검 수, 스토리 완성도, Phase 진척, `pwd` 문서 최신성)
│   └── snapshots/                # YYYY-MM-DD.json 스냅샷 누적
├── reviews/
│   ├── YYYY-MM-baseline.md       # 오늘 진단 결과 요약
│   └── template-monthly.md       # 월간 회고 템플릿 (지표 변화 + 스킬 체크 포함)
└── utils/
    └── compass.py                # next, status, skills, study, audit, check, new-review 백엔드 CLI (UTF-8 안전)
```

### Phase 3. `AGENTS.md`에 반드시 넣을 가드레일 5가지
1. **Privacy & Source Preservation**: 상위 `pwd`의 원본 커리어 자료는 절대 수정·이동·삭제하지 마. 회사 기밀·NDA·개인정보가 포함된 내용을 외부 공개 문서나 public 레포로 옮기지 마.
2. **WIP 상한제(≤ 3) & Fail-Closed Scope Guard**: 새 강의·자격증·사이드 프로젝트·툴 아이디어를 꺼내면 바로 시작하지 말고 *"현재 Phase와 목표 직군 갭을 실제로 줄이는가?"*를 먼저 물어보고 `roadmap/backlog.md` 적재를 제안해줘.
3. **Honesty Guardrail**: `[입력값]`에 적은 도움받아 해본 일이나 학습 중인 영역은 핵심 전문성으로 과장하지 마. 면접에서 혼자 방어 가능한 경험만 전면에 배치해줘.
4. **User-Authored Voice Rule**: 이력서·자기소개서·포트폴리오 본문·외부 글은 내가 직접 쓴다. 에이전트는 근거 추출·구조화·비판적 리뷰·질문만 돕고 대필하지 마.
5. **Skill Evaluation & Reminder Protocol**: *"공부 뭐 하지?"*, *"내 역량 평가해줘"*, *"진도 체크"* 요청 시 `skills`와 `study`를 실행해 답해줘. 점수 상향 전에는 **3~5문항 소크라테스 구술 진단(정답 선공개 금지)** 또는 실제 산출물/업무 증거를 요구하고, `P0` 역량이 `UNREVIEWED`이거나 `30일` 이상 미점검이면 항상 리마인드해줘.

### Phase 4. 검증 & 마무리
1. `python utils/compass.py audit`으로 오늘 날짜 베이스라인 스냅샷을 저장해줘.
2. `check`, `skills`, `study`, `next`, `status` 명령이 모두 오류 없이 통과하는지 확인해줘 (`just`가 있으면 `just --list`도 확인).
3. `[입력값]`이 `yes-private`인 경우에만 `<tracker-dir>` 안에 `git init -b main` + `.gitignore`(민감 원본/임시파일 제외) → 첫 커밋 → `gh repo create <repo> --private` 생성·푸시 후 `isPrivate: true`를 검증해줘. `local-only`면 GitHub을 건드리지 마.
4. 완료 후 **현재 역량 커버리지 초기값, `P0` 핵심 갭 Top 3, 바로 실행할 다음 액션 1개**만 간결하게 안내해줘.
````

---

## Copy-Paste General One-Shot Prompt (English)

````markdown
Analyze the career materials inside my current working directory (`pwd`) and build a local-first career direction, experience tracking, and skill-coverage workspace (with optional private GitHub backup).

[Inputs]
- Target role / function: <target-role> (e.g., Product Manager, Data Analyst, UX Designer, Marketer, Backend/Systems Engineer, etc.)
- Current stage / years: <current-stage>
- Tracker subfolder name: <tracker-dir> (e.g., career-compass — keep separate from original source files)
- Git / private GitHub backup: <yes-private / local-only>
- Areas used with help/AI or still learning (do NOT overclaim): <learning-or-assisted-areas>

[Execution Steps]

### Phase 0. Local `pwd` Audit (report before creating files)
Inspect readable files in `pwd` (`.md`, `.txt`, `.pdf`, `.docx`, `.pptx`, `.csv`, `.xlsx`, etc.) without modifying, moving, or deleting any original file. Report from a hiring-manager / interviewer perspective: (1) verified strengths & quantified outcomes, (2) vague or under-evidenced claims, (3) top 3-5 capability gaps vs the target role (and any JDs in `pwd`), and (4) privacy/NDA risks to keep private. List unreadable binaries instead of guessing.

### Phase 1. Short 4-Question Calibration
Before scaffolding, ask 4 concise multiple-choice questions: (1) target timeline, (2) track/role weights (propose 2-3 realistic options grounded in `pwd`), (3) work mode / location / org preferences, and (4) non-negotiable job criteria. Record answers in `direction/heading.md` and `direction/targets.md`.

### Phase 2. Anti-Yak-Shaving Local-First Architecture
No web app, daemon, database, or third-party Python packages. Inside `<tracker-dir>/`, build **Markdown + TOML + stdlib-only Python 3.11+ (`tomllib`)** (plus a thin zero-arg `justfile` only if `just` is installed):
- `AGENTS.md`, `README.md`, optional `justfile`
- `direction/` (`heading.md`, `positioning.md`, `targets.md`)
- `roadmap/` (`phases.toml` with `wip_limit = 3`, `next.md`, `backlog.md`)
- `skills/` (`matrix.toml` — 4-6 domains and 15-25 role-matched skills with 0-5 `current`/`target`, `P0/P1/P2`, `last_reviewed`, `evidence`, `next_study`; `rubric.md`)
- `playbooks/` (`resume-portfolio-hygiene.md`, `jd-gap-analysis.md`, `experience-stories.md`, `learning-plan.md`)
- `metrics/` (`audit_career.py` — local-only snapshot & diff covering skill coverage, P0 reminders, completed stories, roadmap progress, and source-doc freshness; `snapshots/`)
- `reviews/` (`YYYY-MM-baseline.md`, `template-monthly.md`)
- `utils/compass.py` (`next`, `status`, `skills`, `study`, `audit`, `check`, `new-review`, UTF-8 safe)

### Phase 3. Five Mandatory Guardrails in `AGENTS.md`
1. **Privacy & Source Preservation**: Never edit/move/delete original files in `pwd`; never expose confidential, NDA, or personal data publicly.
2. **WIP Cap (<= 3) & Fail-Closed Scope Guard**: Before starting any impulsive course, certification, or side project, challenge whether it actually closes a priority gap; park distractions in `roadmap/backlog.md`.
3. **Honesty Guardrail**: Never frame assisted or actively learning topics as solo headline specialties; highlight only work defensible cold in an interview.
4. **User-Authored Voice Rule**: Resumes, cover letters, portfolio prose, and public posts are authored by the user; agents only extract evidence, structure outlines, and give candid critique.
5. **Skill Evaluation & Reminder Protocol**: On study/evaluation requests, run `skills` and `study`. Require shipped/real-world proof or passing a 3-5 question Socratic oral quiz (no answer leaking) before bumping any score. Remind whenever `P0` skills are `UNREVIEWED` or stale (>30d).

### Phase 4. Verify & Finish
1. Run `python utils/compass.py audit` to save the baseline snapshot.
2. Confirm `check`, `skills`, `study`, `next`, and `status` pass cleanly (and `just --list` if `just` exists).
3. Only if `yes-private`, initialize Git inside `<tracker-dir>`, add a careful `.gitignore`, create a **private** GitHub repo via `gh repo create --private`, push, and verify `isPrivate: true`.
4. Summarize initial skill coverage, top 3 `P0` gaps, and the single next action to start with.
````

---

## 생성 후 실제 운영 루틴

명령어를 직접 쳐도 되고, `<tracker-dir>`에서 에이전트에게 말로 바로 물어도 됩니다.

| 상황 | CLI 명령어 (`just` 또는 `python`) | 에이전트 자연어 요청 예시 |
| --- | --- | --- |
| 오늘 뭐 하지? | `python utils/compass.py next` | *"다음에 뭐 해야 해?"* |
| 내 역량 빈틈은? | `python utils/compass.py skills` | *"내 역량 커버리지 보여줘"* |
| 공부 뭐부터 하지? | `python utils/compass.py study` | *"지금 공부 우선순위 알려줘"* |
| 실력 검증하기 | — | *"P0 1순위 역량 4문항 구술 진단해줘"* |
| 월간 점검 | `python utils/compass.py audit && python utils/compass.py new-review` | *"이번 달 변화 스냅샷 찍고 회고 파일 만들어줘"* |

## 실전 사용 팁

1. **`pwd`에 관심 채용공고(JD) 2~3개를 먼저 넣어두세요**: 추상적인 "일반 직무 역량"보다 실제 목표 공고의 요구사항을 기준으로 삼아야 `skills/matrix.toml`이 날카롭게 만들어집니다.
2. **원본 폴더와 트래커 폴더를 분리하세요**: `<tracker-dir>/`를 하위 폴더로 두면 원본 이력서/포트폴리오가 섞이거나 실수로 덮어씌워지는 일을 막을 수 있습니다.
3. **AI가 과장한 키워드는 즉시 걷어내세요**: 면접에서 3분 안에 사례와 트레이드오프를 설명할 수 없는 역량은 `current`를 낮게 두고 학습 목표로 옮기는 편이 훨씬 안전합니다.
4. **트래킹 도구 자체를 키우지 마세요**: 노션/대시보드/DB를 붙이고 싶어질 때가 정작 커리어 산출물(경험 정리·포트폴리오·학습)이 멈추는 순간입니다.
