# AI 변경사항 리뷰 도구와 Plannotator 사용법

조회일: **2026-12-15** (KST)

AI 코딩 에이전트가 만든 변경을 사람이 리뷰하고, 리뷰 코멘트를 다시 에이전트에게 돌려주는 도구를 조사했습니다.
터미널(TUI)과 로컬 브라우저(웹 서버) 도구로 나누어 비교하고, 그중 가장 많이 쓰이는 Plannotator의 설치와 원격 서버 사용법을 정리합니다.

## 요약

- 별 1,000개를 넘는 전용 도구는 7개입니다. Plannotator(브라우저), hunk(TUI), tuicr(TUI), difit(브라우저), crit(브라우저), critique(TUI와 웹), revdiff(TUI).
- 2026년에 비슷한 도구가 많이 나왔습니다. 별이 10개 미만인 도구는 대부분 개인 실험 수준입니다.
- 원격 Linux 서버에서는 TUI 도구를 바로 쓸 수 있습니다. 브라우저 도구는 브라우저 자동 실행을 끄고 SSH 포트 포워딩으로 접속합니다.

| 원하는 것 | 권장 |
| --- | --- |
| 터미널 안에서 리뷰 | hunk(기능과 사용자가 가장 많음), tuicr(vim 키, Rust 단일 바이너리), revdiff(Claude Code 연동이 간단함) |
| GitHub PR 화면 같은 브라우저 리뷰 | difit, crit |
| 계획(plan) 리뷰와 코드 리뷰를 한 도구로 | Plannotator |

## 조사 방법

- 후보는 GitHits(`githits example`)와 웹 검색으로 모았습니다.
- 별 수와 최근 업데이트는 `gh api repos/<owner>/<repo>`로 직접 조회했습니다.
- 최근 업데이트는 `pushed_at`을 KST로 바꾼 날짜입니다. 어떤 브랜치에 push해도 바뀌므로 최신 릴리스 날짜와 다를 수 있습니다.
- 비교 글 일부는 도구 제작사가 썼습니다. 예를 들어 modem.dev 가이드는 hunk 팀이 썼습니다.

## 터미널(TUI) 도구

| 도구 | 별 | 최근 업데이트 | 언어 | 특징 |
| --- | ---: | --- | --- | --- |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) | 10,037 | 2026-12-15 | TypeScript | 에이전트가 쓴 코드 리뷰를 우선하는 diff 뷰어. `hunk diff --watch`로 작업 트리가 바뀔 때마다 다시 그림. 에이전트가 변경한 줄 옆에 메모를 남길 수 있음. 브라우저 모드, git과 Jujutsu 지원. [Thoughtworks Radar](https://www.thoughtworks.com/radar/tools/hunk) 등재 |
| [agavra/tuicr](https://github.com/agavra/tuicr) | 3,791 | 2026-12-15 | Rust | GitHub PR처럼 리뷰하는 TUI, vim 키. 줄·파일·리뷰 단위 코멘트를 에이전트용 Markdown으로 내보냄. 리뷰 진행 상태를 저장함. Claude Code에서 tmux 분할창으로 여는 skill 제공 |
| [jnsahaj/lumen](https://github.com/jnsahaj/lumen) | 2,945 | 2026-09-17 | Rust | diff 뷰어에 AI 요약과 커밋 메시지 생성을 붙임. AI 변경 리뷰 전용은 아님 |
| [remorses/critique](https://github.com/remorses/critique) | 1,293 | 2026-11-03 | TypeScript | git 변경을 TUI와 웹 양쪽에서 리뷰 |
| [umputun/revdiff](https://github.com/umputun/revdiff) | 1,008 | 2026-12-15 | Go | 인라인 주석 TUI. Claude Code 플러그인의 `/revdiff`로 열고, 주석이 에이전트에게 바로 전달됨 |
| [amalucelli/dffy](https://github.com/amalucelli/dffy) | 61 | 2026-12-15 | Rust | 줄 코멘트를 쓰고 있는 에이전트 세션에 보냄 |
| [jxdones/marten](https://github.com/jxdones/marten) | 24 | 2026-11-27 | Rust | 커밋이나 PR 전에 변경을 리뷰 |
| [rodeyseijkens/codey](https://github.com/rodeyseijkens/codey) | 1 | 2026-10-02 | TypeScript | staged/unstaged 변경 리뷰와 코멘트 |
| [winoooops/herdr-hunks](https://github.com/winoooops/herdr-hunks) | 1 | 2026-10-08 | Rust | Herdr용 hunk 뷰어 |

## 브라우저(로컬 웹 서버) 도구

| 도구 | 별 | 최근 업데이트 | 언어 | 특징 |
| --- | ---: | --- | --- | --- |
| [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | 17,406 | 2026-12-15 | TypeScript | 계획·문서·HTML 주석과 코드 리뷰를 함께 하는 작업 공간. 지원 범위가 가장 넓음. [사용법](#plannotator-사용법) |
| [yoshiko-pg/difit](https://github.com/yoshiko-pg/difit) | 3,397 | 2026-08-29 | TypeScript | GitHub의 "Files changed" 화면을 로컬에 띄움. 코멘트를 AI 프롬프트로 복사. `npx skills add yoshiko-pg/difit` |
| [tomasz-tomczyk/crit](https://github.com/tomasz-tomczyk/crit) | 1,414 | 2026-12-13 | Go | 계획, diff, 실행 중인 앱까지 리뷰. 리뷰를 여러 번 반복해도 코멘트가 줄에 붙어 있고, 회차 사이의 diff를 보여줌 |
| [nilbuild/diffity](https://github.com/nilbuild/diffity) | 944 | 2026-12-12 | TypeScript | GitHub 스타일 diff 뷰어로 소개됐으나 현재 저장소 설명은 Mac 앱. Linux 브라우저 사용 가능 여부는 확인하지 않음 |
| [wong2/diffx](https://github.com/wong2/diffx) | 224 | 2026-06-23 | TypeScript | 에이전트 작업 흐름용 로컬 코드 리뷰 |
| [DiffoHQ/diffo](https://github.com/DiffoHQ/diffo) | 57 | 2026-12-14 | TypeScript | 실시간 diff. 코멘트를 Claude Code, Codex, Cursor로 전달 |
| [gilles-g/localpr](https://github.com/gilles-g/localpr) | 10 | 2026-11-02 | Python | Claude Code 플러그인. PR처럼 생긴 페이지에서 리뷰 |
| [bowlesb/claude-reviewer](https://github.com/bowlesb/claude-reviewer) | 8 | 2026-02-25 | TypeScript | `localhost:3456`에서 approve 또는 request-changes |
| [muhammadZihad/prless](https://github.com/muhammadZihad/prless) | 4 | 2026-07-03 | TypeScript | 코멘트를 에이전트용 프롬프트로 내보냄 |
| [BSH2409/hunkyard](https://github.com/BSH2409/hunkyard) | 3 | 2026-12-15 | Go | Claude CLI와 Codex CLI 세션으로 피드백을 보냄 |
| [vrppaul/claude-review](https://github.com/vrppaul/claude-review) | 3 | 2026-12-07 | TypeScript | Claude Code에서 `/review-ui`로 실행 |
| [glebmish/limn](https://github.com/glebmish/limn) | 3 | 2026-10-15 | TypeScript | Claude나 Codex가 리뷰 순서를 안내 |
| [J3MPA/yart](https://github.com/J3MPA/yart) | 2 | 2026-11-06 | TypeScript | MCP로 코멘트를 주고받음. 에이전트가 답글을 달고 resolve함 |
| [careyi3/claude-review](https://github.com/careyi3/claude-review), [wmbest2/local-review](https://github.com/wmbest2/local-review), [rubymatrix/claude-diff-review](https://github.com/rubymatrix/claude-diff-review) | 0 | 2026-10~11 | - | 개인 프로젝트 수준 |

## 참고: 범위가 다른 도구

- [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban)(별 29,001, 2026-12-05): 여러 에이전트를 관리하는 칸반 도구. diff 리뷰는 기능의 일부입니다.
- [dlvhdr/diffnav](https://github.com/dlvhdr/diffnav)(별 1,658)와 lazygit: AI 전용이 아닌 일반 diff/git 도구입니다.
- 원격 Linux에서 쓰기 어려운 도구: [Darna-Digital/reviewer](https://github.com/Darna-Digital/reviewer)(별 38, macOS 앱), [flucas96/local-review](https://github.com/flucas96/local-review)(VS Code 확장), [shaharz/local-review](https://github.com/shaharz/local-review)(Claude Code mod).
- `joshfinnie/diffai`는 [블로그 글](https://www.joshfinnie.com/blog/introducing-diffai/)에만 나오고, GitHub 저장소는 조회 시 404였습니다.

## Plannotator 사용법

기준: [README](https://github.com/backnotprop/plannotator) 커밋 `f24f6197`(2026-12-11), 최신 릴리스 `v0.29.33`(2026-12-15).

Plannotator는 에이전트에 플러그인, hook, 명령으로 연결되는 로컬 브라우저 리뷰 도구입니다.
에이전트가 계획을 끝내거나 리뷰 명령을 실행하면 브라우저에 리뷰 화면이 열립니다.
사람이 남긴 코멘트는 에이전트의 다음 입력으로 전달됩니다.
지원 에이전트는 Claude Code, Codex, Copilot CLI, Gemini CLI, OpenCode, Kiro, Droid, Amp, Pi 등입니다.

```mermaid
sequenceDiagram
    participant A as 에이전트
    participant P as Plannotator 서버
    participant U as 브라우저(사람)
    A->>P: /plannotator-review 또는 ExitPlanMode hook
    P->>U: 리뷰 화면 URL
    U->>P: 코멘트, 수정 제안, Send
    P->>A: 피드백을 다음 메시지로 전달
    A->>A: 피드백 반영
```

### 설치

```bash
# 전체 설치: 바이너리를 깔고, 설치된 에이전트를 찾아 hook, skill, slash command를 자동 설정
curl -fsSL https://plannotator.ai/install.sh | bash

# 바이너리만 설치 (~/.local/bin, 에이전트 설정은 바꾸지 않음)
curl -fsSL https://plannotator.ai/install.sh | bash -s -- --minimal
```

Claude Code는 설치 후 Claude Code 안에서 플러그인을 추가하고 재시작합니다.

```text
/plugin marketplace add backnotprop/plannotator
/plugin install plannotator@plannotator
```

- 전체 설치는 `~/.claude` 아래 설정을 바꿉니다. hook을 직접 관리하려면 `--minimal`로 설치하고 필요한 것만 연결합니다.
- 업데이트는 설치 스크립트를 다시 실행합니다.
- 제거는 `plannotator uninstall`입니다. 로컬 데이터까지 지우려면 `--purge`를 붙입니다.

### 원격 서버(SSH)에서 쓰기

SSH 세션을 감지하면 자동으로 원격 모드가 되고 포트 `19432`를 씁니다.

```bash
export PLANNOTATOR_BROWSER=none   # 브라우저 자동 실행 끄기. 세션 URL은 항상 출력됨
export PLANNOTATOR_PORT=19432     # 다른 포트가 필요할 때만 변경
export PLANNOTATOR_SHARE=disabled # 공유 링크 기능 끄기 (회사 코드 권장)
```

노트북의 `~/.ssh/config`에 포트 포워딩을 추가하고, 로컬 브라우저에서 `http://localhost:19432`를 엽니다.

```text
Host your-server
    LocalForward 19432 localhost:19432
```

> [!WARNING]
> 원격 모드의 서버는 로그인 없이 `0.0.0.0`에서 대기합니다. 이 포트에 접근할 수 있는 사람은 누구나 리뷰 화면을 쓸 수 있습니다. 방화벽으로 신뢰할 수 없는 네트워크를 막아 두세요.

| 환경 변수 | 의미 |
| --- | --- |
| `PLANNOTATOR_REMOTE` | `1`이면 원격 모드, `0`이면 로컬 모드, 설정하지 않으면 SSH 자동 감지. Docker와 devcontainer는 감지하지 않으므로 직접 설정 |
| `PLANNOTATOR_PORT` | 고정 포트. 기본값은 로컬에서 임의 포트, 원격에서 `19432` |
| `PLANNOTATOR_BROWSER` | 열 브라우저. `none`이면 브라우저를 열지 않음 |
| `PLANNOTATOR_SHARE` | `disabled`이면 공유 링크 기능을 끔 |
| `PLANNOTATOR_CLAUDE_MOD` | `0`이면 리뷰가 끝날 때까지 Claude가 기다리는 예전 방식으로 동작 |

### 코드 리뷰

Claude Code 안에서 실행합니다. Codex에서는 `!plannotator review` 또는 `$plannotator-review` skill을 씁니다.

```text
/plannotator-review                    # 커밋하지 않은 변경을 PR처럼 리뷰
/plannotator-review <github-pr-url>    # GitHub PR 리뷰
/plannotator-review <gitlab-mr-url>    # GitLab MR 리뷰
```

```bash
plannotator review --gitbutler                # GitButler 작업 공간 리뷰
plannotator review --patch-file reading.diff  # 주어진 unified diff 리뷰
```

- diff에 코멘트를 남기거나 코드 수정을 제안하고 Send를 누르면 에이전트에게 전달됩니다.
- 변경이 크면 **Guide** 버튼(`Ctrl+Shift+G`)을 누릅니다. 에이전트가 diff를 핵심 변경, 영향, 연결 코드 순서의 챕터로 나누고, 챕터마다 요약과 실제 diff를 나란히 보여줍니다.
- Git, GitButler, Jujutsu(`jj`), Perforce(`p4`), GitHub, GitLab을 지원합니다.
- 리뷰 화면에서 AI에게 질문하거나, AI 리뷰를 실행해 diff에 코멘트를 달게 할 수 있습니다.

### 계획(plan) 리뷰

명령이 필요 없습니다. 에이전트가 plan mode를 끝내면(`ExitPlanMode`) `PermissionRequest` hook이 Markdown 리뷰 화면을 엽니다.
Claude Code 2.1.287 이상에서는 리뷰하는 동안 Claude가 기다리지 않습니다. Claude는 턴을 끝내고, 리뷰 결과는 다음 메시지로 도착합니다.

플러그인 없이 hook만 직접 설정하려면 `~/.claude/settings.json`에 다음을 추가합니다.

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "matcher": "ExitPlanMode",
        "hooks": [{ "type": "command", "command": "plannotator", "timeout": 345600 }]
      }
    ]
  }
}
```

### 문서, HTML, 실행 중인 앱에 주석 달기

```text
/plannotator-annotate README.md                  # Markdown 파일
/plannotator-annotate src/                       # 폴더를 탐색하며 주석
/plannotator-annotate https://docs.rs/...        # URL을 가져와 주석
/plannotator-annotate report.html --render-html  # HTML을 변환 없이 렌더링
/plannotator-annotate http://localhost:5173      # 실행 중인 앱 (로컬 프록시, hot reload 유지)
/plannotator-last                                # 에이전트의 마지막 응답에 주석
```

### CLI와 Inbox

```bash
plannotator sessions           # 진행 중인 세션 목록
plannotator sessions --open 1  # 세션을 브라우저에서 다시 열기
plannotator archive            # 저장된 계획 결정 보기 (읽기 전용)
plannotator inbox              # 여러 에이전트의 질문, 파일, 리뷰를 한 창에서 처리
plannotator inbox mcp          # 플러그인이 없는 에이전트를 MCP로 연결
```

Inbox에서는 에이전트가 작업을 계속하는 동안 질문과 리뷰 요청이 쌓입니다. 답장은 질문한 세션의 다음 턴으로 전달됩니다.

### Herdr에서 쓰기

[plannotator/herdr-annotate](https://github.com/plannotator/herdr-annotate)(별 841)는 Herdr 안에서 터미널 텍스트, Markdown 문서, 에이전트 응답에 주석을 달고 에이전트에게 보냅니다.

```bash
herdr plugin install plannotator/herdr-annotate
```

Herdr 없이 쓰려면 [plannotator/plannotator-tui](https://github.com/plannotator/plannotator-tui)(별 328)를 씁니다.
두 도구는 문서와 응답 주석용입니다. 코드 diff 리뷰는 웹 화면에서 합니다.

### 주의

- 공유 기능은 기본으로 켜져 있습니다. 작은 공유는 링크 자체에 담기고, 큰 공유는 암호화해서 업로드한 뒤 7일 뒤 만료됩니다. 전체 링크를 가진 사람은 내용을 읽을 수 있습니다.
- 설치 스크립트는 GitHub와 npm에 접속합니다. 네트워크 범위는 [개인정보 처리방침](https://plannotator.ai/privacy)에 있습니다.
- 릴리스 바이너리마다 SHA256 파일과 SLSA provenance(v0.17.2부터)가 있습니다.

## 출처

- [GitHub: backnotprop/plannotator README](https://github.com/backnotprop/plannotator)
- [Plannotator Code Review](https://plannotator.ai/code-review)
- [Thoughtworks Radar: hunk](https://www.thoughtworks.com/radar/tools/hunk)
- [Hunk vs Plannotator](https://www.hunk.dev/compare/hunk-vs-plannotator/)
- [Best terminal diff viewers for AI agent code (modem.dev)](https://modem.dev/guides/best-terminal-diff-viewers-for-reviewing-ai-agent-code)
- [How to review Claude Code and Codex changes in 2026](https://enjoy.dev/blog/claude-code-codex-review-changes/)
- [revdiff](https://revdiff.com/), [Show HN: Revdiff](https://news.ycombinator.com/item?id=47742437)
- [Crit](https://crit.md/)
- [tuicr README (docs.rs)](https://docs.rs/crate/tuicr/0.13.0/source/README.md)
- [difit review agent comment](https://azukiazusa.dev/en/blog/difit-review-agent-comment)
