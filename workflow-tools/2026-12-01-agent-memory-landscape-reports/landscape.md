# Agent-memory landscape beyond the five covered targets (as of 2026-12-01)

Method: `gh api` metadata pulled 2026-12-01; web search and official docs for the rest. Code was read only for beads (gastownhall/beads @ c9d5848, release v1.3.4) and Backlog.md (v1.57.4), read from local shallow clones; nothing was installed or run. Dropped as dead or off-topic: mem0 OpenMemory (`mem0ai/mem0/openmemory` returns 404; `mem0ai/openmemory` is now a session-porting CLI), Zep Community Edition (deprecated), claude-task-master (last push 2026-04-28, last release 2026-03-31), mcp-mem0 (2025-04), A-MEM (research code), xerj (23k stars in 5 months, a search engine rather than memory).

## 1. Table

| Name | Category | Storage + retrieval | Local? | Stars / last push | Verdict |
|---|---|---|---|---|---|
| beads | task ledger | Dolt SQL (embedded single-writer, or `dolt sql-server`); exact filters, `bd ready`, hash IDs | Y | 29.3k / 12-01 | Closest kin, ~90x the code. Borrow leases, do not adopt |
| Backlog.md | task ledger | one `.md` per task in git; fuzzy search; MCP + web board | Y | 7.5k / 11-30 | Human-readable, git-native; no event history |
| Claude Code Tasks / agent teams / agent view | task ledger (built-in) | files under `~/.claude/tasks/<team>`, file-lock claim, deps | Y | n/a | Native overlap with work-tracker; experimental, team-scoped |
| Gas Town | agent framework on beads | beads + git hooks, "mayor/polecats" | Y | 19.0k / 11-14 | Orchestrator, out of scope |
| claude-task-master | task ledger | `tasks.json` from PRD via LLM | Y | 28.6k / 04-28 | Dormant 7 months |
| Letta Code (+ letta server) | memory OS | MemFS: git-tracked markdown, background dream/reflect subagents in worktrees | Y (shared repos = cloud) | code 3.9k active; server 25.6k / 10-18 | Company pivoted to Letta Code; server in maintenance |
| mem0 | semantic recall | LLM ADD-only extraction; vector + BM25 + entity fusion | OSS Y | 69.8k / 11-27 | Most adopted; headline scores are from managed platform |
| Hindsight | semantic/episodic + synthesis | Postgres (embedded pg0 or Docker); retain/recall/reflect, "mental models"; needs LLM | Y | 64.3k / 11-30 | Strongest benchmark signal; adds LLM cost |
| supermemory | semantic recall | cloud API; self-host binary | partial | 31.9k / 12-01 | "#1 on all three" is self-reported |
| Zep / Graphiti | knowledge graph | temporal KG on Neo4j/FalkorDB/Neptune; hybrid | Graphiti Y | Graphiti 33.2k / 12-01; zep 5.0k | `getzep/zep` is now Cloud examples; Graphiti is the live OSS part |
| Cognee | KG / memory platform | graph + vector; remember/recall/improve/forget | Y, no key needed | 33.8k / 11-30 | Broad and heavy |
| MemOS | memory OS | graph "memory cubes", async MemScheduler | Y | 12.6k / 12-01 | Plugins for Hermes and others |
| OpenViking | memory OS / context DB | `viking://` virtual filesystem, L0/L1/L2 summaries, sessions as markdown | Y (AGPL-3.0) | 43.1k / 12-01, created 01-05 | Interesting design; 1,759 open issues |
| memU | semantic wiki | cloud API (key from memu.so) | mostly N | 14.6k / 12-01 | Cloud-first, license unspecified; setup tells the agent to fetch a remote SKILL.md |
| Basic Memory | semantic (markdown graph) | `.md` + SQLite FTS/vector index, MCP | Y (cloud paid) | 4.8k / 12-01 | Clean local design; AGPL-3.0 |
| LangMem | semantic library | LangGraph BaseStore | Y | 1.8k / 11-16 | Maintenance mode, no releases |
| PowerContext (OceanBase) | memory + handoff | SQLite option; hooks/MCP; reviewed "dream" revisions | Y | 2.0k / 12-01 | Handoff idea; own claim is n=24 |
| Serena memories | tool-level memory | `.md` files via write/read/list/delete/rename tools | Y | 31.9k / 11-27 | Notes only, not the product |
| Claude Code CLAUDE.md + auto memory | built-in | markdown; first 200 lines / 25KB of `MEMORY.md` loaded, topic files on demand | Y | n/a | Baseline everyone has |
| Claude API memory tool | built-in (API) | client-side `/memories` files, 6 commands | you build | n/a | Primitive |
| Codex Memories | built-in | `~/.codex/memories`, LLM extract + consolidation | Y | codex 136.9k / 12-01 | Off by default, per-machine |
| Cursor | built-in IDE | Memories reportedly removed in 2.1.x; Rules remain | Y | n/a | Unconfirmed (forum posts only) |
| Windsurf Cascade | built-in IDE | auto memories in `~/.codeium/windsurf/memories`, per workspace | Y | n/a | Local only |

## 2. Buckets

- **A, task/state ledgers (work-tracker's category):** beads, Backlog.md, Claude Code Tasks/agent teams, Gas Town (orchestration over beads), task-master (dormant). Small clones (seeds, trekker, chainlink) are under 400 stars.
- **B, semantic/episodic recall:** mem0, Hindsight, supermemory, memU, Basic Memory, LangMem, PowerContext, Serena memories, Codex/Windsurf/Claude auto memory.
- **C, frameworks/platforms:** Letta, Zep/Graphiti, Cognee, MemOS, OpenViking.

## 3. Deep dive: beads (axes 1-14)

| Axis | Finding (evidence) |
|---|---|
| 1 | "Distributed graph issue tracker for AI agents" on Dolt. Task ledger plus a small KV memory (`bd remember`). |
| 2 | Explicit CLI calls; `bd setup claude/codex/cursor` installs hooks and AGENTS.md (`cmd/bd/setup/claude.go:496-567`). No transcript capture. |
| 3 | Dolt SQL; JSONL is now an export only (`docs/core-concepts/sync-concepts.md`, "What JSONL Is For"); sync is `bd dolt push/pull` to `refs/dolt/data` on the git origin. Issue struct has dozens of fields (`internal/types/types.go:20`). |
| 4 | Compaction ("memory decay") calls claude-haiku-4-5 by default (`internal/config/config.go:442`), tier 1 after 30 closed days (`issueops/compaction.go:15`); tier 2 "not yet implemented" (`cmd/bd/compact.go:58,141`). Without an API key it falls to `--analyze` / `--apply`, where the agent writes the summary. |
| 5 | Exact filters only. `bd ready` = status filter + persisted `is_blocked` flag + deferred-parent exclusion + sort policy (`internal/storage/sqlbuild/ready.go:241-319`). Blocking edge types are only `blocks`, `waits-for`, `conditional-blocks` (`issueops/dependency_queries.go:992`); `parent-child`, `related`, `discovered-from`, `supersedes`, etc. do not gate readiness (`types.go:1473-1503`). |
| 6 | `bd prime` on SessionStart (also fires after compact) injects workflow instructions (~1-2k tokens, ~50 in MCP mode) plus `bd remember` memories. It does not inject item state; the text tells the agent to run `bd ready` (`cmd/bd/prime.go:875-1138`). Memory caps `--max-memories/--max-memory-chars` print an elision banner (`prime.go:133-140`). |
| 7 | Dolt commit per write, cell-level diff/merge, `bd history`, audit log `interactions.jsonl` (records LLM calls). |
| 8 | Strongest axis. Atomic CAS claim (`issueops/claim.go:36`), idempotent re-claim, claim pools, 5-minute lease with heartbeat and `bd reclaim --dry-run` (`lease.go:28`), a random `row_lock` cell to force Dolt merge conflicts (`lease.go:45-90`), `ready --claim`, hash IDs `bd-a1b2` with adaptive length (`engdocs/COLLISION_MATH.md`). Caveat: embedded mode is single-writer by file lock; concurrent agents need a `dolt sql-server` daemon (`docs/architecture/dolt.md:306,924`). |
| 9 | One Go binary, but Dolt 2.6.0 pin, server mode, 144 schema migration files. |
| 10 | `.beads/.env` may not set command or credential targets; endpoint-trust check on `ai.base_url` (`internal/compact/haiku.go`). I found no "notes are data, not instructions" guard in `prime.go`. |
| 11 | 29.3k stars, 1,830 open issues, pushed daily. ~430k non-test Go LOC plus 871k test LOC. README says compaction "memory decay"; `compact.go:48` says "original content is discarded", but `compactor.go:136` snapshots the original first and `bd restore` exists. Docs and code disagree. |
| 12 | Strengths: leases, CAS, typed graph, `bd prime` as single source for CLI docs (`plugins/beads/skills/beads/adr/0001`). Weaknesses: size, denormalized `is_blocked` needing repair machinery (`blocked_consistency.go`, ~1,900 lines; stale-flag query in the ready path `ready_work.go:68`), Dolt operations burden. |
| 14 | work-tracker wins on: no daemon with many concurrent writers (SQLite WAL), 4.8k vs ~430k LOC, per-cwd state injection at session start, immutable history with Actor, injection-safety wording, Korean-safe search. |

### Next most work-tracker-like: Backlog.md

Markdown task per file, YAML frontmatter, git is the history. Readiness is derived at read time and **fails closed**: an unresolved dependency ID counts as blocking (`src/utils/readiness.ts:71-100`). Concurrency is a lockfile per task, with the create-lock placed in the git common dir so worktrees share it (`src/file-system/operations.ts:717-728,767`). Updates take an `expectedRevision` (sha256 of file content) and throw `TaskChangedError` on mismatch (`src/utils/task-revision.ts:17`). Cross-branch resolution of latest task state reads other branches (`src/core/cross-branch-tasks.ts:29`). `onStatusChange` shell callback (`src/core/backlog.ts:3371`). Onboarding by MCP resource `backlog://workflow/overview` marked CRITICAL (`src/guidelines/mcp/agent-nudge.md`). Weak spots: no history entries or actors, no LLM, filesystem-scale only.

### Borrowable ideas (axis 13)

| # | What | Where | Fit | Cost | Value for one heavy multi-agent user |
|---|---|---|---|---|---|
| 1 | Claim lease + heartbeat + `reclaim`: a stale `active` item whose agent died reverts to pending | `lease.go:28`, `claim.go:36` | keeps (timestamps only) | M | High. Directly fixes zombie `active` items |
| 2 | Atomic `ready --claim` (one transaction, idempotent for same actor) | `claim.go:36`, `hook_ready_claimer` | keeps | S | Med-high. Stops two agents taking the same item |
| 3 | `discovered-from` / `supersedes` link types that do not gate readiness | `types.go:1473-1503` | keeps | S | Medium. Provenance for agent-spawned follow-ups |
| 4 | Structured await on gate items: `await_type` (gh:run, gh:pr, timer, human) + `await_id`, as metadata first, auto-resolver later | `types.go` gate fields | keeps as metadata, bends if it polls GitHub | S / L | High for CI waits |
| 5 | Elision banner when the brief truncates ("N more; run list --here"), plus `--no-memories`-style switches | `prime.go:133-140` | keeps | S | Medium |
| 6 | `prime`-style generated CLI reference so the track-work skill cannot drift | ADR-0001 | keeps | S | Medium |
| 7 | `expectedRevision` compare-and-swap on field updates | `task-revision.ts:17`; beads `types.go:109` | keeps | S | Low-med (notes are already append-only) |
| 8 | Fail-closed readiness for dangling blocker IDs | `readiness.ts:71-100` | keeps | S | Check-only; may already hold |
| 9 | `onStatusChange` hook (notify, cleanup) | `backlog.ts:3371` | keeps | S | Medium |
| 10 | Opt-in agent-written digest of closed items, original snapshotted, `restore` | `compactor.go:88-136`, `compact.go` analyze/apply | bends (LLM prose) but reversible | M | Low until DB size or brief noise hurts |
| 11 | Pinned per-workdir "fact" note with exact key (`bd remember`) | `memoryops/memories.go` | keeps | S | Low; Claude auto memory already covers it |

## 4. Benchmark reality check

- **What they measure.** LoCoMo (2024): ~9k tokens, ~300 turns, up to 35 sessions per conversation, which fits a modern context window. LongMemEval (ICLR 2025): 500 questions, S ~115k tokens, M ~500 sessions, five abilities (extraction, multi-session, temporal, knowledge update, abstention). BEAM (ICLR 2026): up to 10M tokens, 2,000 probes ([mem0 summary](https://mem0.ai/library/agent-memory/ai-memory-benchmarks-in-2026)).
- **Who reports what.** mem0: LoCoMo 92.5, LongMemEval 94.4, BEAM 64.1 (1M) / 48.6 (10M); its own README says these are the managed platform with "proprietary optimizations not available in the open-source SDK". A competitor's blog measured mem0 OSS at ~32-49% R@5 on LongMemEval ([dev.to](https://dev.to/everest_an/-i-benchmarked-ai-agent-memory-in-2026-and-the-numbers-tell-a-different-story-than-the-marketing-2ae4)). Zep claims 94.7 on LoCoMo; ByteRover measured 75.1. Hindsight reports 89.6 LoCoMo, 91.4 LongMemEval and says Virginia Tech and the Washington Post reproduced them; Thoughtworks (Radar, Nov 2026, Assess) still calls the scores vendor-reported ([link](https://www.thoughtworks.com/radar/languages-and-frameworks/hindsight)). supermemory claims #1 on all three. Letta reports 74.0 on LoCoMo with a plain filesystem.
- **Reliability.** Penfield Labs (a memory vendor, self-published) found 99 of 1,540 LoCoMo answers wrong (6.4%, ceiling ~93.6%) and a gpt-4o-mini judge accepting up to 63% of deliberately wrong answers ([audit](https://penfieldlabs.substack.com/p/we-audited-locomo-64-of-the-answer)). Treat gaps under a few points as noise.
- **Relevance to parallel coding agents: almost none.** All three are chat-history question answering about a person's facts. None test task state, concurrent writers, tool trajectories or "what is active right now".
- **Closer evidence (small, recent, abstract-level reading only).** MemDev-Bench ([2610.27524](https://arxiv.org/abs/2610.27524)): memory helps localization and editing but causes failures on tasks the agent could already solve, worse with unrelated history; raw trajectories cut steps more than memory systems. MERIT ([2609.05441](https://arxiv.org/abs/2609.05441)): with no memory, dependent tasks score 0.00; embedding retrieval of updated facts scored 0.30-0.95, agents acted on the right value only 55% of the time; structured update-on-write stores scored 0.70-1.00. "Delivery, Not Storage" ([2607.20972](https://arxiv.org/abs/2607.20972)): voluntary memory calls were 0 in 114 turns; harness-injected facts survived 138 compact-resumes, conversation-only facts vanished in 106 of 108 compactions. PowerContext claims 32.6% fewer tokens on 24 SWE-bench Pro tasks (vendor, n=24). Net: this supports deterministic, harness-delivered, structured state, which is work-tracker's design.

## 5. What is new in 2026 that a work-tracker user may be missing

1. **Claude Code agent teams**: shared task list with dependencies, file-locked claiming, `TaskCreated`/`TaskCompleted`/`TeammateIdle` hooks, lists in `~/.claude/tasks/` ([docs](https://code.claude.com/docs/en/agent-teams.md), experimental). Decide who owns task state to avoid two ledgers.
2. **Agent view and `claude --bg`**, with `claude agents --json` machine-readable session state ([docs](https://code.claude.com/docs/en/agent-view.md), research preview). Candidate liveness source for item 1 in the ideas table.
3. **Cross-session messaging** with `notify_when_idle` over a per-session Unix socket, v2.1.224+ ([docs](https://code.claude.com/docs/en/cross-session-messaging.md)). Covers part of "waiting on another agent".
4. **Claude Code auto memory** (four typed notes, 200-line / 25KB index, shared across worktrees, subagent-scoped variant) and **Codex Memories** (extract and consolidation models, rate-limit gating) ([Claude](https://code.claude.com/docs/en/memory.md), [Codex](https://learn.chatgpt.com/docs/customization/memories)). Overlaps `bd remember`-style facts; does not replace task state.
5. **beads moved to Dolt** and added leases, heartbeat, `ready --claim`, and a 1.4 roadmap for versioned beads with `expectedRevision` ([ROADMAP](https://github.com/gastownhall/beads/blob/main/ROADMAP.md)).
6. **Letta MemFS**: agent memory as a git repo, with memory subagents writing through git worktrees to avoid blocking ([docs](https://docs.letta.com/letta-code/memfs), [blog](https://www.letta.com/blog/context-repositories)).
7. **Cue-anchored deterministic injection** (memories with file/symbol triggers, injected by the harness) from the paper above; implementable with a PreToolUse hook over work-tracker items matched by workdir or path.
8. **Consolidation as a product**: mem0 v3 ADD-only extraction (Apr 2026), Hindsight "mental models" and models release (Nov 2026), Zep CE retired in favor of Graphiti ([mem0](https://github.com/mem0ai/mem0), [Hindsight](https://github.com/vectorize-io/hindsight), [Zep notice](https://help.getzep.com/ce-deprecation-notice)). All add LLM cost and non-determinism; Thoughtworks notes Claude Code already retains cross-session memory.
9. **Security smell to avoid**: memU's quick start has the agent fetch a remote `SKILL.md` and follow it ([README](https://github.com/NevaMind-AI/memU)).

Caveats: arXiv items read at abstract level via fetch summaries; Cursor memory removal rests on forum posts; vendor star counts and scores are as reported on 2026-12-01.
