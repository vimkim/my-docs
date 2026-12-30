<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="my-docs: personal technical notes and offline HTML guides">
  </picture>
</p>

<p align="center"><strong>English</strong> · <a href="./README.ko.md">한국어</a></p>

Personal engineering notes covering concepts, dated tool comparisons, and repeatable workflows. Entries use Korean or English prose, diagrams, and command examples with explicit execution paths.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="my-docs repository layout and reading modes diagram">
  </picture>
</p>

This repository has no build step or site generator. Markdown notes render directly on GitHub or in any local editor, while dated JSON files preserve the API snapshots cited in survey tables. For `git-submodule/index.html`, download the file and open it in a browser because GitHub displays raw HTML source.

## Quickstart

Clone the repository and open the standalone HTML guide locally:

```sh
git clone https://github.com/vimkim/my-docs.git
cd my-docs
```

Browse any `.md` document directly on GitHub, or open `git-submodule/index.html` in a web browser for interactive diagrams and step-by-step commit pointer comparisons.

## Document index

| Topic | Contents |
| --- | --- |
| [Git submodule](git-submodule/) | Repository structure, commit pointers, clone/update/edit/share workflows (self-contained HTML guide) |
| [Daily workflow projects](workflow-tools/2026-10-27-project-shortlist.md) | Comparison of 11 dev/research/automation tools, stars, recent push dates, and evaluation order (2026-10-27, English) |
| [Official CLIs and MCP servers](workflow-tools/2026-10-28-official-cli-mcp-comparison.md) | Comparison of 14 official CLIs and MCP servers, license status, dates, stars, permissions, and CUBRID relevance (2026-10-28, English) |
| [Herdr agent workflows](workflow-tools/2026-11-05-herdr-agent-workflows.md) | Skills, Git worktree workspace groups, pane/agent IDs, cross-workspace messaging, SSH machines, and keybindings (Herdr TUI 0.9.3) |
| [Code intelligence and refactoring tools](workflow-tools/2026-11-13-code-intelligence-refactoring-tools.md) | Serena, clangd, jscpd, PMD CPD, ast-grep, Coccinelle, clang-tidy, CodeQL, rr, and ccache adoption order (2026-11-13) |
| [Agent memory tools and work-tracker](workflow-tools/2026-12-01-agent-memory-landscape.md) | Code analysis of claude-mem, agentmemory, TencentDB, tigerless, and Hermes, plus benchmark checks and work-tracker priorities (2026-12-01) |
| [Static analysis and duplicate detection trial](workflow-tools/2026-11-13-static-analysis-tool-trial.md) | Timing, memory, verified bugs, and false positives from running CodeQL, cppcheck, lizard, jscpd, and PMD CPD on CUBRID `src` (2026-11-13) |
| [Cloudflare static hosting and Wrangler](workflow-tools/2026-12-08-cloudflare-static-hosting-wrangler.md) | Direct Upload `wrangler pages deploy` workflow vs Workers Static Assets, Git integration, and Cloudflare Tunnel (2026-12-08) |
| [AI coding agent harness comparison](workflow-tools/2026-12-09-ai-coding-agent-landscape.md) | Pi (`earendil-works/pi`) and OMP (`can1357/oh-my-pi`) vs Claude Code, agy, and Herdr, covering `clangd`, `gdb -i dap`, and auth limits (2026-12-09) |
| [Remote machine control and remote-box](workflow-tools/2026-12-10-remote-machine-control.md) | Direct SSH, Herdr `--machine`, headless CLI, SSH MCP, A2A/ACP, and Tailscale + 2-layer MCP (`remote-box`) for CUBRID builds and `perf` (2026-12-10) |
| [AI diff review tools and Plannotator](workflow-tools/2026-12-15-ai-diff-review-tools.md) | Survey of 30+ TUI and browser diff reviewers, plus Plannotator install, remote SSH setup, code/plan review, and Herdr integration (2026-12-15) |
| [agy context consumption and usage limits](workflow-tools/2026-12-16-agy-context-and-usage-limit-analysis.md) | Time-series analysis of 1,188 transcripts, `agy usage` calibration, 512K display shift, cache misses, and cost-reduction tips (2026-12-16) |
| [agy KV cache miss forensics and LCP checks](workflow-tools/2026-12-16-agy-kv-cache-miss-forensics.md) | Evaluation of replica switching, eviction, and prompt-prefix drift hypotheses using `steps.metadata` and 21.4K static prefix tests (2026-12-16) |
| [OSS project and framework discovery tools](workflow-tools/2026-12-22-oss-repo-discovery-tools.md) | `GitHits`, `gh search repos`, GitLab/Codeberg APIs, `ecosyste.ms`, `deps.dev`, `Context7`, `Octocode`, `src-cli`, and `my-repo-find` defaults (2026-12-22) |
| [Open-source AI learning tools](workflow-tools/2026-12-22-ai-learning-tools-landscape.md) | Survey of 30+ open-source tools including DeepTutor, OpenMAIC, Open Notebook, SurfSense, Anki+FSRS/MCP, Socratui, DeepWiki, and PaperQA (2026-12-22) |
| [Large codebase wiki generator tools](workflow-tools/2026-12-22-repo-wiki-tools-landscape.md) | Comparison of CodeWiki, deepwiki-open, OpenDeepWiki, deepwiki-rs, RepoWiki, and wiki skills for large C/C++ repos (2026-12-22) |
| [Why adopt CodeWiki on 1.5M LOC C/C++ DBMS](workflow-tools/2026-12-22-cubrid-codewiki-value-for-senior-cpp.md) | Six engineering benefits for CUBRID: `.c`/C++17 decomposition, `SERVER`/`SA`/`CS` modes, `git diff` updates, and `#ifdef`/stale guardrails (2026-12-22) |
| [Windows Colemak/Colemakp and Korean IME survey](workflow-tools/2026-12-29-windows-colemak-korean-ime-survey.md) | Four Windows approaches (AHK v2, Kanata+TCP, native TSF IME, MSKLC) for `Right Alt` switching and `colemak-krw` 4-variant DLL architecture (2026-12-29) |
| [Career & skill tracker one-shot bootstrap prompt](workflow-tools/2026-12-30-career-compass-bootstrap-prompt.md) | Copy-paste KO/EN prompt to audit a public GitHub profile, calibrate direction, and scaffold a private career/skill-coverage repo with stdlib Python + `justfile` (2026-12-30) |
| [General `pwd`-based career tracker bootstrap prompt](workflow-tools/2026-12-30-general-career-compass-bootstrap-prompt.md) | Domain-agnostic KO/EN prompt for anyone with local resumes/notes/JDs in `pwd` (no GitHub/CS required) to build a private skill-coverage tracker (2026-12-30) |
| [systemd user services lab](systemd/2026-12-08-user-services-lab.md) | Ten hands-on labs on dev2 covering user manager, units, `Restart=`, `PATH`, oneshot/transient units, linger, and journal with 51 questions; accompanies [dev2 sites autostart](systemd/2026-12-08-dev2-sites-autostart.md) (systemd 252) |
| [Linux power control commands and states](systemd/2026-12-09-linux-power-control.md) | Comparison of `poweroff`, `shutdown`, `halt`, `reboot`, and `systemctl` sleep modes, ACPI S0ix/S3/S4/S5 states, and remote SSH safety notes (2026-12-09) |
| [SQLite journal modes and WAL](database/2026-12-10-sqlite-journal-modes-and-wal.md) | Comparison of `DELETE`, `TRUNCATE`, `PERSIST`, `MEMORY`, `WAL`, and `OFF` modes, redo-only and cache spill mechanics, and checkpointing (2026-12-10) |
| [TLA+ and model checker comparison](formal-verification/2026-11-05-model-checker-landscape.md) | TLC, Apalache, Quint, P, SPIN, Alloy, FizzBee, Veil, and CBMC comparison with 15 GitHub repository snapshots and guarantees (2026-11-05) |
| [Linux performance measurement tools](linux-performance/2026-10-28-linux-db-performance-survey.md) | USE and thread-state triage order, tool comparison, host error/slab checks, FlameGraph generation, and experiment logging (2026-10-28) |
| [C++ and DB performance investigation walkthrough](linux-performance/2026-10-28-performance-investigation-walkthrough.md) | Scan regression example covering hypotheses, falsification, equal-work comparisons, scaling models, and a copyable log template |
| [Linux C++ debugging and benchmark workflow](linux-performance/2026-10-28-cpp-debug-benchmark-workflow.md) | Build configurations, GDB, sanitizers, benchmarks, instrumentation/profiling, and before/after verification (2026-10-28) |
| [Gregg material coverage review](linux-performance/2026-10-28-gregg-performance-coverage-review.md) | Coverage comparison against Brendan Gregg's 2016 talk and Systems Performance 2nd ed., noting gaps and recent additions (2026-10-28, English) |

## Repository layout

```text
my-docs/
├── database/               # SQLite journal modes and WAL (1 md)
├── formal-verification/    # Model checker landscape + GitHub snapshot (1 md, 1 json)
├── git-submodule/          # Standalone offline HTML manual + README (1 html, 1 md)
├── linux-performance/      # Performance surveys, walkthroughs, and workflows (4 md)
├── systemd/                # User services lab, dev2 autostart, power control (3 md)
└── workflow-tools/         # Dated tool surveys, sub-reports, and JSON catalogs (29 md, 2 json)
```

## Development and license

New notes follow the `YYYY-MM-DD-<slug>.md` naming pattern inside the matching topic directory and are linked from both `README.md` and `README.ko.md`. Self-contained HTML guides inline their own styles and scripts so they work offline without external requests.

To regenerate the README architecture diagram from `assets/readme/source/how-it-works.json`, run Archify `finalize` and `export-svg.mjs` against the repository root.

No license file is included in this repository.
