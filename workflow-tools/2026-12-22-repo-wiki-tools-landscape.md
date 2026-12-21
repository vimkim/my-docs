# 대규모 코드베이스 위키·분석서 생성 도구 비교 (my-repo-find)

조회일: **2026-12-22** (KST)

대형 저장소(특히 100만 줄 이상 C/C++ DBMS 코드베이스)를 대상으로 아키텍처 분석서와 학습·레퍼런스용 위키를 자동 생성·유지보수할 때 선택할 수 있는 오픈소스 도구, SaaS, 에이전트 스킬을 `my-repo-find` 4단계 파이프라인으로 발굴·검증해 비교했습니다.
사전 탐색 방법론은 [오픈소스 프로젝트·프레임워크 탐색 도구](2026-12-22-oss-repo-discovery-tools.md), 학습 루프 관점은 [효율적인 학습을 돕는 오픈소스 AI 도구 비교](2026-12-22-ai-learning-tools-landscape.md), C/C++ 심볼 탐색 기반 도구는 [코드 이해·중복 탐지·리팩터링 도구](2026-11-13-code-intelligence-refactoring-tools.md)를 함께 참고합니다.

## 핵심 요약

- **범용 DeepWiki 클론(`deepwiki-open`)이나 `deepwiki-rs`는 대형 C/C++ 코드베이스의 1순위 선택지가 아닙니다.** 실제 소스 트리를 확인한 결과 `sopaco/deepwiki-rs`에는 C/C++ 언어 파서가 없고, `he-yufeng/RepoWiki`의 정적 호출(`callers`)·데이터플로우·심볼 스켈레톤 분석은 Python 전용이었습니다.
- **전용 오픈소스 위키 엔진 1순위는 [FSoft-AI4Code/CodeWiki](https://github.com/FSoft-AI4Code/CodeWiki) (v2.0)입니다.** `analyzers/c.py`·`analyzers/cpp.py`를 통해 free function과 스코프 기반 C/C++ 호출 해석을 지원하며(Electron C++ 벤치마크에서 DeepWiki `43.92` 대비 `71.59`), 100만+ LOC 계층 분해, `--include`/`--focus` 범위 제한, `--update` 증분 갱신, `--language ko`, Claude Code/Codex 구독 모드와 MCP 서버를 제공합니다.
- **실전 권장 구성은 2트랙 하이브리드입니다.** `CodeWiki`로 의존성 그래프와 모듈별 초안을 만들고, [luomsis/repowiki](https://github.com/luomsis/repowiki)식 결정적 검증(`git diff` 기반 stale 탐지, 인용 검증, `llms.txt`)과 [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki)식 누적 지식베이스(`index.md`, `log.md`, `ingest`) 패턴을 결합해 기존 `AGENTS.md`·`compile_commands.json` 자산과 합치는 편이 가장 견고합니다.

```mermaid
flowchart LR
    A["1. 코드 그래프·AST 분석<br/>(CodeWiki / Tree-sitter / clangd)"] --> B["2. 계층적 모듈 분해<br/>(의존성 클러스터링 / TOC)"]
    B --> C["3. 에이전트 문서 생성·검증<br/>(인용·Mermaid·모드 경계 체크)"]
    C --> D["4. 증분 갱신·학습 루프<br/>(git diff stale / ingest / learn-codebase)"]
    D -. "커밋·설계 문서 환류" .-> B
```

## 조사 방법 및 소스 제약

`my-repo-find` 4단계 파이프라인(`query` 확장 → 다중 포지 수집 → `ecosyste.ms`/`deps.dev` 검증 → README·소스 트리 심층 확인)을 적용했으며, 표의 별 수·최근 푸시·라이선스·아카이브 여부는 **2026-12-22 실시간 `gh api`** 기준으로 통일했습니다.

- **Codeberg HTTP `429`**: 비인증 검색 속도 제한이 반복되어 이번 조회에서는 GitHub/GitLab 중심으로 수집했습니다.
- **`api.deps.dev` OpenSSF Scorecard**: 패키지 레지스트리와 연결되지 않은 CLI·스킬 저장소 다수가 HTTP `404`를 반환해 Scorecard 열을 `-`로 표기했습니다.
- **`OSS Insight` 제외**: 공개 API가 2026-12-04부로 종료되어 파이프라인에서 제외했습니다.
- **호스팅 `deepwiki.com` 직접 조회**: HTTP `429` Vercel 챌린지를 반환해 자동 스크래핑 대상에서 제외했습니다.

## 카테고리별 비교표

아래 표의 모든 GitHub 저장소는 `archived: false` 상태입니다(2026-12-22 기준).

### 1. 전용 코드베이스 위키 엔진 (오픈소스 / SaaS)

| 저장소 / 서비스 | 포지 | 언어 | 별 | 최근 푸시 | 라이선스 | Scorecard | C/C++ 대응(실제 확인) 및 강점·주의사항 |
| --- | --- | --- | ---: | --- | --- | ---: | --- |
| [FSoft-AI4Code/CodeWiki](https://github.com/FSoft-AI4Code/CodeWiki) | GitHub | Python | 1,932 | 2026-12-15 | MIT | - | **대형 C/C++ 1순위.** ACL 2026. `analyzers/c.py`·`cpp.py`로 free function·스코프 호출 해석. 100만+ LOC 계층 분해, `--focus` 부분 생성, `--update` 증분 갱신, `--language ko`, Claude Code/Codex 구독 모드 및 MCP 지원. 주의: 설치 시 Node/npm 필요(`mermaid-parser-py`), `#ifdef` 빌드 모드 해석은 `clangd`보다 약함 |
| [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open) | GitHub | Python | 18,635 | 2026-12-18 | MIT | - | 가장 대중적인 오픈소스 DeepWiki 웹앱(Grok-Wiki 2.0). 빠른 UI·Q&A·멀티 모델 지원이 강점이나 평면 RAG·텍스트 청킹 중심이라 100만+ LOC C/C++ 호출 그래프와 매크로 경계 파악에는 한계 |
| [AIDotNet/OpenDeepWiki](https://github.com/AIDotNet/OpenDeepWiki) | GitHub | C# | 3,706 | 2026-12-21 | MIT | - | .NET + TypeScript 기반 팀 지식 관리·협업 플랫폼. 워크스페이스 트리 분석·백그라운드 워커 지원. 주의: 개인 CLI/에이전트 워크플로우 대비 배포·운영 스택이 무거움 |
| [sopaco/deepwiki-rs](https://github.com/sopaco/deepwiki-rs) | GitHub | Rust | 3,186 | 2026-12-04 | MIT | - | Rust 고속 실행·C4 다이어그램 강점(후속작 [sopaco/terrain](https://github.com/sopaco/terrain) ★292로 진화 중). **주의: `language_processors/` 확인 결과 C/C++ 파서가 미지원** |
| [he-yufeng/RepoWiki](https://github.com/he-yufeng/RepoWiki) | GitHub | Python | 325 | 2026-12-21 | MIT | - | `pip install repowiki`, PageRank 기반 읽기 순서·hotspots(`churn × blast radius`) 설계가 우수함. **주의: C/C++은 파일 언어 감지만 지원하며 `callers`·`dataflow`·`dead-code`·스켈레톤은 Python AST 전용** |
| [regenrek/deepwiki-mcp](https://github.com/regenrek/deepwiki-mcp) (`deepwiki.com` / `codewiki.google`) | GitHub / SaaS | TypeScript | 1,398 | 2026-11-22 | MIT | - | 공개 GitHub 저장소를 제로 셋업으로 빠르게 훑는 보조 참고용. 주의: 로컬 워크트리·미커밋 브랜치·사내/개인 지식(`AGENTS.md`, `compile_commands.json`) 통합 및 직접 수정·축적 불가 |

### 2. 에이전트 네이티브 위키 · 지식 축적 · 학습 스킬

| 저장소 | 포지 | 언어 | 별 | 최근 푸시 | 라이선스 | Scorecard | 패러다임 및 강점·주의사항 |
| --- | --- | --- | ---: | --- | --- | ---: | --- |
| [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) | GitHub | Python | 2,962 | 2026-07-23 | MIT | - | Karpathy의 LLM Wiki 모델(`raw/` → `wiki/`, Ingest/Query/Lint) 구현. 위키를 1회성 생성물이 아니라 **시간이 지날수록 복리로 쌓이는 지식베이스**로 관리하는 패턴이 강점. 코드 AST 파서는 없음 |
| [sdyckjq-lab/llm-wiki-skill](https://github.com/sdyckjq-lab/llm-wiki-skill) | GitHub | TypeScript | 2,629 | 2026-11-20 | 미기재 | - | Karpathy LLM Wiki 방법론 기반 멀티 플랫폼 개인 지식베이스 스킬. 주의: 저장소에 라이선스 파일 미기재 |
| [nvk/llm-wiki](https://github.com/nvk/llm-wiki) | GitHub | Python | 1,629 | 2026-10-25 | MIT | - | Claude Code·Codex·DeepSeek Harness·OpenCode 등 멀티 런타임 패키징을 갖춘 LLM Wiki 스킬 |
| [natsu1211/deepwiki-skill](https://github.com/natsu1211/deepwiki-skill) | GitHub | Python | 48 | 2026-06-24 | MIT | - | `toc.yaml` 기반 위키 생성, 병렬 서브에이전트, 파일:줄 인용, Mermaid 검증, `--update` 증분 동기화 지원. 주의: `apm`·`mermaid-cli` 별도 설치 전제 |
| [mambo-wang/CodeWiki-Plus](https://github.com/mambo-wang/CodeWiki-Plus) | GitHub | Python | 38 | 2026-12-21 | MIT | - | 별도 API 키 대신 AI IDE 자체 모델 + MCP로 구동하는 저장소 지식 엔진 |
| [luomsis/repowiki](https://github.com/luomsis/repowiki) | GitHub | Python | 25 | 2026-09-21 | MIT | - | **"에이전트는 똑똑함을, 도구는 신뢰성을"**: Zero LLM 결정적 오케스트레이터(`plan`/`claim`/`stale`/`coverage`/앵커·줄번호 자동 복구/`llms.txt`) + 에이전트 작성 구조. 대규모 위키 품질 게이트 참고 모델 |
| [ktaletsk/learn-codebase](https://github.com/ktaletsk/learn-codebase) | GitHub | - | 128 | 2026-10-18 | MIT | - | 위키 생성기가 아니라 **생성된 위키와 코드를 읽은 뒤 소크라테스식 예측 검증으로 이해를 다지는 학습 스킬** |

## 대형 C/C++ DBMS 코드베이스 적용 시 특수 제약

CUBRID(`src/` 기준 약 1,364파일, 약 155만 LOC)처럼 오래된 대형 C/C++ 엔진은 일반 웹/Python 앱과 다른 병목이 생깁니다.

1. **`.c` 확장자의 C++17 컴파일과 free-function 중심 구조**: 클래스 계층 중심 AST 파서는 전역 함수·구조체·매크로 위주 코드를 빈 모듈로 누락하기 쉽습니다. `CodeWiki` v2.0이 `c.py`/`cpp.py`에 free-function·스코프 호출 해석을 넣은 이유입니다.
2. **전처리기 빌드 모드 경계(`SERVER_MODE` / `SA_MODE` / `CS_MODE`)**: 같은 헤더와 `.c` 파일이 타깃(`libcubrid`, `libcubridsa`, `libcubridcs`)에 따라 다르게 컴파일됩니다. Tree-sitter 기반 위키 생성기만으로는 매크로 분기를 완전히 풀기 어려우므로, `compile_commands.json` + `clangd`/Serena MCP와 기존 서브시스템 `AGENTS.md`·설계 문서를 검증 기준으로 함께 읽혀야 합니다.
3. **토큰 비용과 품질 편차 제어**: 155만 줄을 한 번에 전체 생성하기보다 **단일 서브시스템 파일럿(`--include` / `--focus`) → 검증·지침 튜닝 → 계층별 웨이브 구축 → `git diff` 기반 증분 갱신** 순서로 쪼개야 비용과 환각을 동시에 통제할 수 있습니다.

## 상황별 선택 가이드

- **대형 C/C++ 저장소에서 의존성 그래프 기반 한국어 위키 초안을 바로 뽑으려면** → [FSoft-AI4Code/CodeWiki](https://github.com/FSoft-AI4Code/CodeWiki) (`--provider claude-code` 또는 `codex`, `--language ko`, `--include`/`--focus`)를 선택하세요.
- **이미 구축된 `AGENTS.md`, 이슈 분석 문서, `compile_commands.json`을 통합해 평생 누적되는 개인 위키를 운영하려면** → `CodeWiki`로 의존성 뼈대·초안을 생성한 뒤, [luomsis/repowiki](https://github.com/luomsis/repowiki)식 결정적 검증(`stale`, 인용·Mermaid 체크)과 [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki)식 `index.md`/`log.md`/`ingest` 루프를 결합하세요.
- **웹 UI에서 팀원들과 Q&A 채팅까지 빠르게 띄우려면** → [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open)(Python/JS 생태계 중심) 또는 [AIDotNet/OpenDeepWiki](https://github.com/AIDotNet/OpenDeepWiki)를 검토하세요.
- **위키를 읽는 데 그치지 않고 실제 코드 이해력을 검증하려면** → 위키 학습 후 [ktaletsk/learn-codebase](https://github.com/ktaletsk/learn-codebase)로 예측·반문 루프를 돌리세요.
