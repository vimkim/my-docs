# 효율적인 학습을 돕는 오픈소스 AI 도구 비교 (my-repo-find)

조회일: **2026-12-22** (KST)

일반 목적의 학습 효율을 높이는 오픈소스 AI 도구(셀프호스팅·로컬 앱, 에이전트 튜터, 간격 반복, 터미널·코딩 에이전트 학습 하네스, 코드베이스·논문 이해 도구)를 `my-repo-find` 4단계 파이프라인으로 발굴·검증해 정리했습니다.

## 핵심 요약

단순한 AI 채팅 요약은 읽기 쉽지만 실제로 기억하고 적용하는 힘은 잘 남지 않는 **유창성 착각(Illusion of Competence)**을 유발합니다.
효율적인 학습을 위해서는 아래 4단계가 끊기지 않고 이어져야 합니다.

1. **소스 기반 구조화(RAG / Notebook)**: 신뢰할 수 있는 원문(PDF, 강의 자료, 웹, 논문)에 근거해 인용과 함께 정리합니다.
2. **능동·소크라테스식 이해 및 실습(Interactive Tutor)**: 정답을 바로 읽기 전에 예측·설명·질문 응답으로 빈틈을 드러냅니다.
3. **장기 기억 고착(FSRS Spaced Repetition)**: 망각 곡선에 맞춘 최적 복습 주기로 배운 개념을 장기 기억으로 옮깁니다.
4. **도메인 특화 가속(코드베이스·논문)**: 낯선 대형 저장소나 과학·기술 논문의 구조와 근거를 빠르게 압축합니다.

```mermaid
flowchart LR
    S1["1. 소스 기반 구조화 (RAG / Notebook)"] --> S2["2. 능동 이해 및 실습 (Interactive Tutor)"]
    S2 --> S3["3. 장기 기억 고착 (FSRS / SRS)"]
    S3 --> S4["4. 도메인 특화 가속 (코드베이스 / 논문)"]
    S4 -. "새 자료 환류" .-> S1

    T1["Open Notebook, SurfSense, AnythingLLM"] -.-> S1
    T2["DeepTutor, OpenMAIC, Socratui"] -.-> S2
    T3["Anki (FSRS), Anki MCP, True Recall"] -.-> S3
    T4["DeepWiki, PaperQA, learn-codebase"] -.-> S4
```

- **올인원 튜터 1순위**: [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)는 3계층 파일 기반 감사 가능 메모리, LightRAG, Anki 내보내기, 데스크톱·CLI·SDK, 외부 코딩 에이전트 연동까지 갖춘 가장 종합적인 학습 플랫폼입니다.
- **소스 기반 노트북 1순위**: [lfnovo/open-notebook](https://github.com/lfnovo/open-notebook)은 20+ AI 프로바이더, 멀티모달 자료 수집, 인용 기반 검색, 다화자 팟캐스트 생성을 지원하는 대표적인 오픈소스 NotebookLM 대안입니다.
- **장기 기억 표준 조합**: [ankitects/anki](https://github.com/ankitects/anki)(FSRS 내장)에 [ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server)를 결합하면 AI가 복습 예정 카드 출제·개념 설명·카드 자동 생성까지 수행해 카드 작성 부담을 크게 줄일 수 있습니다.
- **실습형 교실과 개발자 CLI 강자**: 인터랙티브 가상 교실·PBL 코딩 실습은 [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC), Linux 터미널·코딩 에이전트 친화 학습은 [nodo-labs-uk/socratui](https://github.com/nodo-labs-uk/socratui), [ktaletsk/learn-codebase](https://github.com/ktaletsk/learn-codebase), [amosblomqvist/learn](https://github.com/amosblomqvist/learn)이 눈에 띕니다.

## 조사 방법 및 데이터 주의사항

`my-repo-find` 4단계 파이프라인을 그대로 적용해 후보를 수집하고 건강도·라이선스를 교차 검증했습니다.

1. **쿼리 확장**: AI 튜터, NotebookLM 대안, 간격 반복(FSRS), 소크라테스식 튜터, Anki MCP, DeepWiki, `awesome-*` 큐레이션 등 12개 이상 영문 쿼리로 탐색 범위를 넓혔습니다.
2. **멀티 포지 수집 및 큐레이션 보완**: `gh search repos`, GitLab 공개 API, Codeberg API와 웹 검색(LibHunt, OpenAlternative, awesome 리스트, HN/Reddit)으로 키워드 누락 후보를 보강했습니다.
3. **건강도·라이선스 검증**: `repos.ecosyste.ms`와 `api.deps.dev` 조회 뒤, 실시간 `gh api`(2026-12-22 기준)로 별 수·최근 푸시·아카이브 여부를 재확인했습니다. `NOASSERTION`으로 표시된 저장소는 `LICENSE` 원문을 직접 확인했습니다.
4. **상위 후보 심층 조사**: 핵심 후보들의 README와 릴리스 내역을 읽어 학습 루프, 메모리 구조, 로컬 LLM·CLI 연동, 라이선스 제약을 비교했습니다.

수집 과정에서 확인한 소스 제약은 다음과 같습니다.

- **Codeberg HTTP `429`**: 비인증 검색 속도 제한이 걸려 이번 조회에서는 건너뛰었습니다(`CODEBERG_TOKEN` 설정 시 조회 가능).
- **GitLab**: 공개 검색 결과는 대부분 정적 튜토리얼 모음이며 주요 오픈소스 AI 학습 앱은 GitHub에 집중되어 있었습니다.
- **`api.deps.dev` OpenSSF Scorecard**: 패키지 레지스트리 연동이 적은 신규 앱 다수가 HTTP `404`를 반환했습니다. Scorecard가 확인된 저장소는 `ankitects/anki`(`6.1`, `2026-08-24`)이며 나머지는 `-`로 표기합니다.
- **`repos.ecosyste.ms` 스냅샷 지연 보정**: 급성장 저장소는 `ecosyste.ms` 스냅샷과 실시간 GitHub 수치 사이에 차이가 있어, 아래 표의 별 수·최근 푸시는 2026-12-22 실시간 `gh api` 기준으로 통일하고 라이선스·이슈·아카이브 상태를 교차 검증했습니다.
- **`OSS Insight` 제외**: 공개 API가 2026-12-04부로 종료되어 파이프라인에서 제외했습니다.

## 카테고리별 비교표

아래 표의 모든 활성 후보는 포지가 `GitHub`이며 `archived: false` 상태입니다. (수치 기준: 2026-12-22)

### 1. 올인원 AI 튜터 · 에이전트 학습 플랫폼

| 저장소 | 포지 | 언어 | 별 | 최근 푸시 | 라이선스 | Scorecard | 핵심 강점 및 주의사항 |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | GitHub | Python | 68,589 | 2026-12-21 | Apache-2.0 | - | 3계층 파일 기반 감사 가능 메모리(L1 trace / L2 fact / L3 synthesis), LightRAG·Obsidian 마이그레이션, 노트북·플래시카드 Anki 내보내기, Linux x64 데스크톱·CLI·SDK, Claude Code·Codex·Antigravity 연동. 주의: 기능이 방대해 풀스택(`deeptutor[full]`) 구성이 무거움 |
| [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) | GitHub | TypeScript | 48,459 | 2026-12-21 | MIT | - | 칭화대 멀티에이전트 가상 교실. 자료·주제 입력 시 AI 교사·학우가 슬라이드 강의·화이트보드·4단계 PBL(토론→계획→샌드박스 코딩→퀴즈) 진행, 중간 끼어들기 가능. 주의: 인터랙티브 교실 경험 중심이라 장기 간격 반복(SRS)은 별도 보완 필요 |
| [hhyqhh/inno-agent](https://github.com/hhyqhh/inno-agent) | GitHub | TypeScript | 1,772 | 2026-12-17 | MIT | - | Pi 코딩 에이전트 SDK 기반 개인 학습 에이전트. 3계층 메모리(학습자 프로필·위키 KB·대화 간 회상), 능동 스케줄러, Practice Lab, Electron·Web UI·CLI 지원 |
| [Johnson-Durui/Companion-Space](https://github.com/Johnson-Durui/Companion-Space) | GitHub | Python | 1,033 | 2026-12-13 | Apache-2.0 | - | 로컬 우선 1:1 AI 수업 앱. PDF·PPTX·DOCX 원페이지 추적 강의, 화이트보드 단계별 유도, 샌드박스 실험, **FSRS 간격 반복 내장**. 주의: 중국어 중심 문서·캐릭터(19명 아바타) 성향 |
| [molly554/whiteboard-ai-tutor](https://github.com/molly554/whiteboard-ai-tutor) | GitHub | HTML | 643 | 2026-12-18 | MIT | - | 설명하면서 실시간 화이트보드 필기·도식화·지우기 및 학생 인터럽트 지원. 6개 모델 288회 실행 블라인드 벤치마크 포함 |
| [helixnow/deep-student](https://github.com/helixnow/deep-student) | GitHub | TypeScript | 516 | 2026-12-21 | AGPL-3.0 | - | 13개 학습 앱(코넬 노트, 지식 그래프, 능동 회상 마스킹, FSRS, 마인드맵)을 자율 학습 에이전트가 직접 조작하는 로컬 우선 데스크톱·웹 워크벤치. 주의: AGPL-3.0, 초기 생태계 |
| [lynote-ai/ai-study-agent](https://github.com/lynote-ai/ai-study-agent) | GitHub | Python | 514 | 2026-12-18 | MIT | - | 테이블 기반 권한 가드레일로 "답을 바로 주지 않는" 튜터 에이전트 스킬과 19개 모델 3,435대화 벤치마크 |

### 2. 소스 기반 학습 워크스페이스 · 오픈소스 NotebookLM 대안

| 저장소 | 포지 | 언어 | 별 | 최근 푸시 | 라이선스 | Scorecard | 핵심 강점 및 주의사항 |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | GitHub | JavaScript | 69,474 | 2026-12-21 | MIT | - | 가장 성숙한 로컬 우선 RAG·문서 워크스페이스 앱(데스크톱·Docker). 다양한 로컬·클라우드 LLM 지원. 주의: 범용 RAG 중심이라 퀴즈·간격 반복 등 학습 전용 장치는 직접 구성 필요 |
| [lfnovo/open-notebook](https://github.com/lfnovo/open-notebook) | GitHub | TypeScript | 43,059 | 2026-12-20 | MIT | - | 가장 대표적인 오픈소스 NotebookLM 대안. 20+ AI 프로바이더(Ollama·LM Studio·OpenAI·Anthropic·Gemini), PDF·웹·유튜브·오디오 수집, 인용 기반 검색, 다화자 팟캐스트 생성 |
| [khoj-ai/khoj](https://github.com/khoj-ai/khoj) | GitHub | Python | 38,514 | 2026-12-20 | AGPL-3.0 | - | 셀프호스팅 AI 세컨드 브레인. Obsidian·Emacs·PDF 연동, 시맨틱 검색, 커스텀 에이전트·자동화. 주의: AGPL-3.0 |
| [teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py) | GitHub | Python | 20,631 | 2026-12-20 | MIT | - | Google Gemini Notebook(구 NotebookLM) 비공식 Python API·CLI 및 Claude Code·Codex 에이전트 스킬. 주의: 비공식 내부 API 사용으로 변경·속도 제한 위험 존재 |
| [MODSetter/SurfSense](https://github.com/MODSetter/SurfSense) | GitHub | Python | 17,541 | 2026-12-19 | Apache-2.0 | - | 기밀 문서용 에어갭·로컬 데스크톱 NotebookLM 대안. 계정 없이 로컬 디스크 인덱싱, 문서 리서치·편집·웹페이지 변환 |
| [souzatharsis/podcastfy](https://github.com/souzatharsis/podcastfy) | GitHub | Python | 6,907 | 2026-05-04 | Apache-2.0 | - | 멀티모달 자료를 다국어 대화형 오디오 팟캐스트로 변환하는 전용 파이프라인(이동 중 복습용). 주의: 2026-05 이후 업데이트 둔화 |
| [CaviraOSS/PageLM](https://github.com/CaviraOSS/PageLM) | GitHub | TypeScript | 2,091 | 2026-12-21 | PageLM Community License | - | 학습 특화 NotebookLM 대안. 자료 업로드 → 퀴즈·플래시카드·구조화 노트·팟캐스트 자동 생성. 주의: 표준 OSI 라이선스가 아닌 자체 Community License 확인 필요 |
| [mingchen666/Reviva](https://github.com/mingchen666/Reviva) | GitHub | Python | 379 | 2026-12-20 | AGPL-3.0 / 상용 듀얼 | - | 로컬 문서 라이브러리 + 위키 KB + AI 에이전트 + 복습·창작 도구 통합 데스크톱 워크스페이스 |

### 3. 장기 기억 · 능동 회상 · FSRS 간격 반복

| 저장소 | 포지 | 언어 | 별 | 최근 푸시 | 라이선스 | Scorecard | 핵심 강점 및 주의사항 |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| [ankitects/anki](https://github.com/ankitects/anki) | GitHub | Rust | 33,646 | 2026-12-21 | AGPL-3.0 (일부 BSD-3) | 6.1 (`2026-08-24`) | 장기 기억 효율의 사실상 표준(FSRS 내장). 모바일·데스크톱 생태계 최강. 주의: 카드 작성 부담이 크므로 AI 생성·MCP 연동이 핵심 보완책 |
| [open-spaced-repetition/fsrs4anki](https://github.com/open-spaced-repetition/fsrs4anki) | GitHub | Jupyter Notebook | 4,172 | 2026-08-14 | MIT | - | 현대적 DSR(Difficulty-Stability-Retrievability) 기반 FSRS 스케줄러·최적화 도구. SM-2 대비 적은 복습 횟수로 동등 이상 기억 유지율 달성 |
| [st3v3nmw/obsidian-spaced-repetition](https://github.com/st3v3nmw/obsidian-spaced-repetition) | GitHub | TypeScript | 2,643 | 2026-12-05 | MIT | - | Obsidian 마크다운 노트 자체를 플래시카드·노트 복습으로 전환하는 대표 플러그인 |
| [ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server) | GitHub | TypeScript | 621 | 2026-12-18 | MIT | - | Claude Code·Cursor 등 AI 에이전트를 Anki에 직접 연결하는 MCP 서버(HTTP·간편 설치용 동반 애드온 [ankimcp/anki-mcp-server-addon](https://github.com/ankimcp/anki-mcp-server-addon) ★119 권장). AI가 복습 예정 카드 출제·설명·카드 자동 생성까지 수행 |
| [miuuyy/Clew](https://github.com/miuuyy/Clew) | GitHub | TypeScript | 285 | 2026-11-19 | MIT | - | 선수지식(prerequisite) 기반 인터랙티브 지식 그래프 학습 하네스(데스크톱 앱 + ChatGPT 플러그인) |
| [pieralukasz/true-recall](https://github.com/pieralukasz/true-recall) | GitHub | TypeScript | 71 | 2026-12-21 | MIT | - | Obsidian 내장 FSRS v6(21개 개인화 파라미터) + AI 카드 생성·다듬기(AI Inbox) + 로컬 SQLite + Anki `.apkg` 호환. 주의: 소규모 신규 프로젝트 |

### 4. 터미널 · 코딩 에이전트 통합 학습 하네스

| 저장소 | 포지 | 언어 | 별 | 최근 푸시 | 라이선스 | Scorecard | 핵심 강점 및 주의사항 |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| [amosblomqvist/learn](https://github.com/amosblomqvist/learn) | GitHub | TypeScript | 4,435 | 2026-08-25 | 미기재 | - | Pi 코딩 에이전트 설정(`.pi`)으로 구현한 개인 학습 시스템: `teach`·`visualize` 스킬, 채점 퀴즈 확장, 마크다운 로그, 리서처·SVG·Mermaid 서브에이전트. 주의: 라이선스 파일 미기재, 개인 설정 기반이라 커스터마이징 필요 |
| [i-am-manware/Manware-s-AI-Learning-Toolkit](https://github.com/i-am-manware/Manware-s-AI-Learning-Toolkit) | GitHub | - | 926 | 2026-10-11 | 미기재 | - | 코딩 에이전트를 코드 생성기가 아닌 교사 모드로 전환하는 학습 툴킷. 주의: 라이선스 미기재 |
| [hluaguo/learn-faster-kit](https://github.com/hluaguo/learn-faster-kit) | GitHub | Python | 418 | 2026-08-04 | MIT | - | Claude Code(및 부분적 Codex)용 개인화 실라버스·간격 반복·능동 실습 코치 |
| [ktaletsk/learn-codebase](https://github.com/ktaletsk/learn-codebase) | GitHub | - | 128 | 2026-10-18 | MIT | - | "반(反)바이브코딩" 소크라테스식 코드베이스 학습 스킬(`npx skills add`). 답 공개 전 예측 강제 + `.claude/learning-journal.md`로 실제 이해 vs 착각 추적 |
| [nodo-labs-uk/socratui](https://github.com/nodo-labs-uk/socratui) | GitHub | Rust | 30 | 2026-12-11 | MIT | - | Linux 터미널 Rust TUI + vim 키바인딩(`j`/`k`/`h`/`l`/`dd`) 소크라테스식 튜터. 0~5단계 근거 기반 스킬맵(SQLite 영속), 맞힌 답에도 반문("are you sure?"), 개념 간격 질문 복습, Anki 내보내기, Graphviz 도식화. 주의: 2026-12 신규 프로젝트(★30)이나 설계 완성도가 높음 |

### 5. 코드베이스 · 논문 · 신규 도메인 고속 구조화

| 저장소 | 포지 | 언어 | 별 | 최근 푸시 | 라이선스 | Scorecard | 핵심 강점 및 주의사항 |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| [assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher) | GitHub | Python | 31,276 | 2026-12-19 | Apache-2.0 | - | 웹·로컬 문서 기반 자율 심층 리서치 및 인용 보고서 생성 에이전트(MCP 지원) |
| [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open) | GitHub | Python | 18,635 | 2026-12-18 | MIT | - | GitHub·GitLab·Bitbucket 저장소를 AI 위키·아키텍처 다이어그램으로 자동 변환. 낯선 오픈소스 코드베이스 초기 파악에 강점 |
| [Future-House/paper-qa](https://github.com/Future-House/paper-qa) | GitHub | Python | 9,805 | 2026-12-14 | Apache-2.0 | - | 과학·기술 논문 대상 고정밀 인용 기반 에이전틱 RAG. 논문 학습 시 환각 억제에 강점 |
| [sopaco/deepwiki-rs](https://github.com/sopaco/deepwiki-rs) | GitHub | Rust | 3,186 | 2026-12-04 | MIT | - | Rust 기반 경량 코드베이스 위키·컨텍스트 생성기 |
| [stanford-oval/storm](https://github.com/stanford-oval/storm) | GitHub | Python | 32,080 | 2025-09-30 | MIT | - | 다관점 질문 시뮬레이션으로 신규 주제의 위키피디아급 구조화 문서 생성. 주의: 2025-09-30 이후 푸시 정체(참고·연구용 성격) |

### 참고: 인지도는 높으나 현재 추천 우선순위에서 제외한 프로젝트

- [JushBJJ/Mr.-Ranedeer-AI-Tutor](https://github.com/JushBJJ/Mr.-Ranedeer-AI-Tutor) (★29,515, 2025-09-30, 라이선스 미기재): 프롬프트 기반 AI 튜터의 원조이나 최근 업데이트 정체 및 도구·메모리 기능 부재.
- [Nutlope/llamatutor](https://github.com/Nutlope/llamatutor) (★2,055, 2026-10-23, 라이선스 미기재): 간결한 웹 검색 기반 데모이나 영속 메모리·SRS 미지원 및 라이선스 미기재.
- [HugeCatLab/ChatTutor](https://github.com/HugeCatLab/ChatTutor) (★1,334, 2026-01-09, AGPL-3.0): 시각 튜터이나 약 1년간 업데이트 정체.

## 상위 4대 핵심 후보 심층 비교

대표 아키텍처 4축의 강점과 한계를 나란히 비교했습니다.

| 기준 | [DeepTutor](https://github.com/HKUDS/DeepTutor) | [Open Notebook](https://github.com/lfnovo/open-notebook) | [Anki](https://github.com/ankitects/anki) + [Anki MCP](https://github.com/ankimcp/anki-mcp-server) | [OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) |
| --- | --- | --- | --- | --- |
| 학습 패러다임 | 에이전트 기반 장기 개인화 튜터링 | 소스 중심 리서치·합성·오디오 복습 | 능동 회상 + 과학적 간격 반복(FSRS) | 멀티에이전트 가상 교실·PBL 실습 |
| 자료 근거(RAG) | 강함 (LightRAG, Obsidian 마이그레이션, PDF 미리보기) | 매우 강함 (다중 포맷·인용 추적) | 없음 (외부 노트·에이전트에서 공급) | 보통 (자료·주제 기반 강의 생성) |
| 능동 회상 / SRS | 보통 (노트북 플래시카드 생성 + Anki 내보내기) | 약함 (요약·질의응답·팟캐스트 중심) | 최강 (FSRS 최적화 + AI 대화형 출제) | 보통 (교실 내 퀴즈·인터럽트 중심) |
| 에이전트 / CLI 연동 | 매우 강함 (CLI, SDK, Claude Code·Codex·Antigravity 연동) | 보통 (Docker/API 중심) | 강함 (MCP 서버·애드온으로 에이전트 직접 연결) | 보통 (웹 워크벤치 중심) |
| 로컬 LLM 지원 | 지원 (다중 프로바이더) | 매우 강함 (Ollama·LM Studio·vLLM 등 20+) | LLM 불필요(외부 에이전트 선택 따름) | 지원 (다중 모델 프리셋) |
| 도입 난이도 | 중간~높음 (`deeptutor[full]` 기능 범위 큼) | 낮음~중간 (Docker Compose) | 낮음 (Anki + 애드온 `124672614` 또는 STDIO MCP) | 중간 (멀티에이전트 API 비용 고려) |

> **개발자·터미널 특화 스포트라이트**: GUI 앱보다 원격 Linux·터미널 흐름을 선호한다면 [nodo-labs-uk/socratui](https://github.com/nodo-labs-uk/socratui)(vim 키바인딩, SQLite 스킬맵, 개념 간격 복습), [ktaletsk/learn-codebase](https://github.com/ktaletsk/learn-codebase)(예측 강제형 코드베이스 학습 스킬), [amosblomqvist/learn](https://github.com/amosblomqvist/learn)(Pi 기반 `teach`/`visualize`/퀴즈 하네스) 조합이 가볍고 마찰이 적습니다.

## 상황별 선택 가이드

- **하나의 앱으로 자료 관리·메모리·CLI·Anki 내보내기까지 해결하려면** → [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)를 선택하세요.
- **내 PDF·강의·웹·유튜브 자료를 인용 기반으로 정리하고 팟캐스트로 복습하려면** → [lfnovo/open-notebook](https://github.com/lfnovo/open-notebook)을 선택하세요.
- **시험·자격증·전공 지식처럼 장기 기억 유지율이 핵심이라면** → [ankitects/anki](https://github.com/ankitects/anki)(FSRS) + [ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server)를 선택하세요.
- **수업 듣는 몰입감과 프로젝트형(PBL) 코딩 실습이 잘 맞는다면** → [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)를 선택하세요.
- **Linux 터미널에서 vim 키바인딩과 소크라테스식 질문으로 깊게 파고들려면** → [nodo-labs-uk/socratui](https://github.com/nodo-labs-uk/socratui)를 선택하세요.
- **대규모 레거시·오픈소스 코드베이스를 진짜로 이해하며 온보딩하려면** → [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open)(전체 구조 지도) + [ktaletsk/learn-codebase](https://github.com/ktaletsk/learn-codebase)(능동 질문 검증)를 선택하세요.
- **과학·기술 논문을 환각 없이 근거 인용으로 정독하려면** → [Future-House/paper-qa](https://github.com/Future-House/paper-qa)를 선택하세요.
- **기밀·사내 문서를 완전히 로컬·에어갭 환경에서 다뤄야 한다면** → [MODSetter/SurfSense](https://github.com/MODSetter/SurfSense) 또는 로컬 LLM을 붙인 [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)을 선택하세요.

### 추천 실전 스택 3가지

1. **가장 높은 학습 효율 (범용 권장)**
   - [lfnovo/open-notebook](https://github.com/lfnovo/open-notebook)(또는 [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor))로 자료를 구조화하고 이해한 뒤, [ankitects/anki](https://github.com/ankitects/anki)(FSRS) + [ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server)로 능동 회상과 복습 일정을 자동화합니다.
2. **개발자 · 터미널 중심 (Linux · 원격 서버 친화)**
   - [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open)으로 전체 지도를 빠르게 파악하고, [ktaletsk/learn-codebase](https://github.com/ktaletsk/learn-codebase) 또는 [nodo-labs-uk/socratui](https://github.com/nodo-labs-uk/socratui)로 소크라테스식 이해를 검증한 뒤, 핵심 개념만 Anki + `anki-mcp-server`로 넘깁니다.
3. **에이전트 1개 앱으로 끝내기**
   - 장기 개인화 메모리와 CLI 확장성이 중요하면 [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), 강의·화이트보드·PBL 중심의 인터랙티브 수업 경험이 중요하면 [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)로 시작합니다.
