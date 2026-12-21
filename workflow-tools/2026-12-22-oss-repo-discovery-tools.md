# 오픈소스 프로젝트·프레임워크 탐색 도구 (CLI · API · MCP)

조회일: **2026-12-22** (KST)

특정 주제의 오픈소스 프로젝트, 라이브러리, 프레임워크를 GitHub·GitLab·Codeberg 등에서 찾고 건강도·라이선스까지 검증할 때 쓰는 CLI, 공개 API, MCP 도구를 정리했습니다.
`GitHits`가 이 파이프라인에서 어디에 위치하는지 구분하고, 별도 유료 API 키 없이 조합해 쓰는 `my-repo-find` 스킬의 기반 구성을 함께 기록합니다.

## 요약

- **`GitHits`는 멀티 포지 탐색기가 아니라 2단계 심층 조사·컨텍스트 도구**입니다. 이미 후보로 잡았거나 사용 중인 패키지의 버전별 소스, 문서, 이슈/PR 예제, 취약점, 라이선스를 클론 없이 조회하는 데 강합니다.
- **1단계 후보 발굴**은 `gh search repos`, GitLab 공개 API, Codeberg API와 웹 검색(`awesome-*`, LibHunt, OpenAlternative)을 조합하는 것이 가장 정확하고 빠릅니다.
- **2단계 건강도·라이선스 교차 검증**은 인증 없이 호출할 수 있는 `repos.ecosyste.ms`와 `api.deps.dev`(OpenSSF Scorecard)가 실용적입니다.
- **`OSS Insight`(`ossinsight.io`) 공개 API는 2026-12-04부로 종료**되었습니다. 활성 도구 조합에서 제외합니다.

```mermaid
flowchart LR
    Q["1. 쿼리 확장 (동의어, awesome-*)"] --> D["2. 다중 수집 (gh, GitLab, Codeberg, 웹)"]
    D --> H["3. 건강도 검증 (ecosyste.ms, deps.dev)"]
    H --> I["4. 심층 조사 및 비교 (README, GitHits, Context7)"]
```

## 조사 방법

- 도구 저장소의 별 수, 최근 push 날짜, 언어, 라이선스는 `gh api repos/<owner>/<repo>` 및 `gh repo list githits-com`으로 2026-12-22에 직접 조회했습니다.
- 공개 API 동작(`gh search repos`, GitLab, Codeberg, `repos.ecosyste.ms`, `api.deps.dev`)은 `dev2`에서 직접 호출해 응답 필드와 제약(예: Codeberg `429`, GitLab `archived: null`)을 확인했습니다.
- 외부 링크는 HTTPS 공식 주소만 사용했습니다.

## GitHits의 위치와 역할

| 저장소 / 사이트 | 별 | 최근 업데이트 | 언어 | 라이선스 | 설명 |
| --- | ---: | --- | --- | --- | --- |
| [githits-com/githits-cli](https://github.com/githits-com/githits-cli) | 158 | 2026-12-21 | TypeScript | 미기재 | AI 코딩 에이전트용 GitHits CLI 및 MCP 서버. `npx githits@latest init`으로 설정 |
| [githits-com/githits-scan](https://github.com/githits-com/githits-scan) | 7 | 2026-12-21 | Rust | 미기재 | 저장소 패키지 파일 기반 SBOM 생성, 의존성 감사, 라이선스 점검 |

- 공식 사이트: [githits.com](https://githits.com)
- **잘하는 일**: 버전 인식(version-aware) OSS 인덱싱, 클론 없는 외부 라이브러리 소스 탐색, 실제 오픈소스 코드 예제·이슈·PR·디스커션 검색, 변경 이력(changelog)·취약점·라이선스 확인.
- **한계**: "특정 주제로 GitHub·GitLab 전반에 어떤 프로젝트·프레임워크가 있는지 넓게 모아 비교표를 만드는" 용도보다는 **후보 선정 뒤 내부 구현과 실제 사용 사례를 검증하는 2단계 도구**로 쓰는 편이 맞습니다.

## 1단계: 플랫폼 직접 검색 CLI / API (후보 발굴)

| 도구 / API | 별 | 최근 업데이트 | 언어 | 라이선스 | 인증 · 주의사항 |
| --- | ---: | --- | --- | --- | --- |
| [cli/cli](https://github.com/cli/cli) (`gh search repos`) | 47,686 | 2026-12-21 | Go | MIT | 기존 `gh` 인증 재사용. `--topic`, `--language`, `--stars`, `--updated`, `--json` 지원. 진행 메시지(`Working...`)가 `stderr`로 출력되므로 JSON 파싱 시 `stdout`만 사용 |
| [GitLab Public API](https://gitlab.com/api/v4/projects) / [glab](https://gitlab.com/gitlab-org/cli) | - | - | - | - | 인증 없이 공개 프로젝트 검색 가능. 단, 비인증 응답은 `archived: null`이 오고 라이선스 필드가 빠질 수 있어 `ecosyste.ms` 등으로 보완 필요 |
| [Codeberg API](https://codeberg.org/api/v1/repos/search) | - | - | - | - | Forgejo/Gitea 호환 REST API. 비인증 호출에서 HTTP `429` 속도 제한이 자주 걸리므로 실패 시 경고 후 건너뛰고, 필요하면 `CODEBERG_TOKEN`을 설정 |

실제 확인한 호출 예시입니다.

```bash
# GitHub: 구조화 JSON 메타데이터 조회
gh search repos "sqlite" --limit 5 --sort stars \
  --json fullName,url,description,language,stargazersCount,pushedAt,updatedAt,license,isArchived

# GitLab: 공개 프로젝트 스타순 검색 (비인증)
curl -fsS "https://gitlab.com/api/v4/projects?search=sqlite&visibility=public&order_by=star_count&sort=desc&per_page=5"

# Codeberg: 공개 저장소 검색 (토큰이 없으면 429 발생 가능)
curl -fsS -H "User-Agent: my-repo-find/1.0" \
  "https://codeberg.org/api/v1/repos/search?q=sqlite&sort=stars&order=desc&limit=5"
```

## 2단계: 멀티 생태계 메타데이터·건강도 통합 API (교차 검증)

| 서비스 / 저장소 | 별 | 최근 업데이트 | 언어 | 라이선스 | 역할 · 엔드포인트 |
| --- | ---: | --- | --- | --- | --- |
| [ecosyste-ms/repos](https://github.com/ecosyste-ms/repos) (`repos.ecosyste.ms`) | 79 | 2026-12-21 | Ruby | AGPL-3.0 | GitHub·GitLab 등 2,000+ 호스트의 저장소 메타데이터(별 수, 언어, 라이선스, `archived`, `pushed_at`, `latest_release_tag`, 토픽) 통합 조회. 인증 불필요(`User-Agent` 헤더 권장) |
| `packages.ecosyste.ms` | - | - | - | - | 130+ 패키지 레지스트리 버전·의존성 조회 (`/api/v1/packages/lookup?name=<pkg>`) |
| [google/deps.dev](https://github.com/google/deps.dev) (`api.deps.dev`) | 470 | 2026-12-15 | Go | Apache-2.0 | REST/gRPC 무료 API. 의존성 그래프, OSV 취약점, OpenSSF Scorecard(`overallScore`, `date`), 열린 이슈 수, 라이선스 조회 |
| [Libraries.io](https://libraries.io/) | - | - | - | - | 다중 패키지 레지스트리 집계 원조 API. 최근 유지보수·범위 면에서는 `ecosyste.ms`가 더 현대적인 대안 |
| `OSS Insight` (`ossinsight.io`) | - | **2026-12-04 종료** | - | - | 공개 API 운영 종료(2026-11-30까지 스냅샷만 Hugging Face 아카이브로 제공). 실시간 탐색 파이프라인에서 제외 |

실제 확인한 호출 예시입니다.

```bash
# Ecosyste.ms: URL 기준 통합 조회 (GitLab 등 비-GitHub 저장소의 라이선스 보완에 유용)
curl -fsS -H "User-Agent: my-repo-find/1.0" \
  "https://repos.ecosyste.ms/api/v1/repositories/lookup?url=https://gitlab.com/cznic/sqlite"

# deps.dev: OpenSSF Scorecard 및 이슈 수 조회 (슬래시를 %2F로 인코딩)
curl -fsS "https://api.deps.dev/v3/projects/github.com%2Fcli%2Fcli"
```

## 심층 코드·문서 리서치 CLI / MCP (`GitHits` 유사군)

후보를 2~3개로 좁힌 뒤 실제 코드 패턴, 버전별 API, 아키텍처를 확인할 때 쓰는 도구입니다.

| 도구 / 저장소 | 별 | 최근 업데이트 | 언어 | 라이선스 | 특징 |
| --- | ---: | --- | --- | --- | --- |
| [upstash/context7](https://github.com/upstash/context7) | 66,782 | 2026-12-21 | TypeScript | MIT | 프레임워크·라이브러리의 최신 버전 문서를 에이전트 컨텍스트에 주입 |
| [bgauryy/octocode](https://github.com/bgauryy/octocode) | 987 | 2026-12-21 | Rust | MIT | GitHub·npm 생태계 대상 코드 리서치 엔진 및 MCP |
| [sourcegraph/src-cli](https://github.com/sourcegraph/src-cli) | 366 | 2026-12-18 | Go | Apache-2.0 | Sourcegraph 다중 저장소 대규모 코드 검색 CLI (`src search`) |
| [githits-com/githits-cli](https://github.com/githits-com/githits-cli) | 158 | 2026-12-21 | TypeScript | 미기재 | 버전 인식 외부 OSS 코드·이슈·패키지 건강도 CLI/MCP |
| `grep.app` / `grep-mcp` | - | - | - | - | 공개 GitHub 저장소에서 실제 코드 패턴을 빠르게 검색 |
| DeepWiki | - | - | - | - | 특정 저장소의 구조와 동작을 요약해 파악할 때 활용 |

## 시맨틱·큐레이션 기반 발굴 (키워드 누락 보완)

이름이나 설명에 주제어가 직접 들어가지 않은 대표 프레임워크(예: Caddy, Polars, Typst)는 플랫폼 키워드 검색만으로 놓치기 쉽습니다. 아래 소스를 함께 확인합니다.

- **[Exa API](https://exa.ai/)**: 에이전트용 시맨틱 웹 검색 API. 개념 기반 탐색에 강하지만 API 키가 필요합니다.
- **Awesome Lists (`awesome-<topic>`)**: 도메인별 큐레이션 목록으로 대표 후보군을 빠르게 훑을 때 유용합니다.
- **[LibHunt](https://www.libhunt.com/)**: 브라우저 주소의 `github.com/<owner>/<repo>`를 `libhunt.com/<owner>/<repo>`로 바꾸면 유사 대안과 비교 페이지를 바로 볼 수 있습니다.
- **[OpenAlternative](https://openalternative.co/)**: 상용 SaaS의 오픈소스 대안을 모은 디렉터리입니다.

## `my-repo-find` 스킬 기본 조합

유료 API 키나 외부 SaaS 가입 없이 바로 동작하도록 아래 조합을 기본 스택으로 채택했습니다. 스킬 소스는 [vimkim/my-skills](https://github.com/vimkim/my-skills)의 `skills/my-repo-find/`에 둡니다.

| 단계 | 기본 도구 | 비고 |
| --- | --- | --- |
| 1. 쿼리 확장 | 에이전트 자체 확장 | 영문 표준 용어·동의어·`awesome-<topic>` 3~5개 생성 |
| 2. 멀티 포지 수집 | `gh search repos` + GitLab API + Codeberg API | Codeberg `429`는 경고 후 계속 진행 |
| 3. 큐레이션 보완 | 웹 검색 (`awesome-*`, LibHunt, OpenAlternative) | 이름에 키워드가 없는 대표 프로젝트 누락 방지 |
| 4. 건강도·라이선스 검증 | `repos.ecosyste.ms` + `api.deps.dev` | `archived`, 최근 push, 라이선스, OpenSSF Scorecard 교차 확인 |
| 5. 심층 비교 (선택) | `gh api` (README/릴리스), 환경에 있으면 `githits` · `context7` | 상위 2~3개 후보에 한해 실행 |
