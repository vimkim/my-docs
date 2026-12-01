# hermes-agent (NousResearch/hermes-agent) vs work-tracker

Repo URL in the task was correct. Read-only shallow clone (depth 200), HEAD 58fc2922 (2026-12-01). Paths below are relative to the repo root. Nothing was built or run.

## 1. What it is
A full agent framework (CLI, messaging gateway, desktop, kanban, cron, plugins) whose memory is four layers: bounded curated files (MEMORY.md/USER.md), FTS5 search over all past sessions, agent-authored skills as procedural memory, and one optional external memory provider. Category: agent framework with a built-in memory system. Its Kanban (`hermes_cli/kanban_db.py:778-958`: tasks, task_links, task_comments, task_events, task_runs) is the closest analog to work-tracker, but it is a worker dispatcher, not part of the memory path.

## 2. Capture
- Agent calls the `memory` tool (add/patch/remove batches; `tools/memory_tool.py:373-396`).
- Automatic LLM review fork after a turn. Memory trigger: every `memory.nudge_interval`=10 user turns (`agent/turn_context.py:818-826`, `hermes_cli/config_defaults.py:1270`). Skill trigger: 10 tool-calling iterations (`agent/review_signals.py:33-40`, `agent/turn_iteration_prep.py:165-167`). Counters reset when the agent already used the tool itself (`agent/tool_executor.py:753-756`).
- The "nudge" is no longer an in-prompt reminder. It forks a second agent after the reply is delivered (`agent/turn_finalizer.py:623-648`). Skipped for interrupted turns, cron and delegated children.
- Every turn is stored in state.db by the runtime, with no LLM involved.
- External providers get `sync_turn` and `on_session_end` (`agent/memory_provider.py:157,197`).

## 3. Storage
- `~/.hermes/memories/MEMORY.md` and `USER.md`: plain text, entries separated by `\n§\n` (`tools/memory_tool_store.py:26`). Profile-scoped, not per project.
- `~/.hermes/state.db`: SQLite schema v33 (`persistence/sqlite/_schema_ddl.py:74`). `sessions` stores cwd, git_branch and git_repo_root (`:126+`). FTS5 `messages_fts` (`:654`) plus `messages_fts_trigram` (`:774`).
- Skills: `skills/<cat>/<name>/SKILL.md` plus references/templates/scripts. Sidecars `.usage.json`, `.curator_ledger.jsonl`, `.archive/`. Staged writes in `pending/{memory,skills}/<id>.json` (`tools/write_approval.py:1-12`).
- All local. Cloud only through an external provider.

## 4. Processing
- No deterministic consolidation of memory. When a write exceeds 2,200/1,375 chars it is rejected with `current_entries`. The model must resend ONE atomic batch that removes or patches entries and adds the new one (`memory_tool_store.py:332-340,568-653`). Failed attempts are capped at 3 per turn (`:186,215`). Exact-duplicate entries are dropped (`:249,412`).
- Review fork: runs on the main model with the full transcript replayed as warm cache reads. Max 16 iterations. Input cap is 75% of the context window, at most 600k (`agent/background_review.py:249-258`). A different routed model gets a 24-message digest (`:408-438`). A code comment budgets about 30K tokens per fork (`turn_finalizer.py:636`).
- Compression is an LLM summary at a 0.50 context threshold (`config_defaults.py:564-576`).
- Curator (`agent/curator.py:1-8,44-46`): runs only when idle, weekly. The deterministic part marks skills stale at 14 days and archives at 30 days. The LLM consolidation pass is OFF by default (`config_defaults.py:1445-1470`). Skills are never deleted, only archived.
- Session auto-prune is OFF by default; retention 90 days (`config_defaults.py:2213-2226`).

## 5. Retrieval
- Built-in memory: no retrieval, both files are always in the prompt.
- `session_search`: no LLM, no embeddings (`tools/session_search_tool.py:1-10`). BM25 FTS5, `newest`/`oldest` sort, time bounds, dedupe by compression lineage, cron sessions demoted. Five shapes: discover, scroll, search-in-session, read, browse.
- CJK queries use the trigram index, then a LIKE fallback. A zero-hit Latin query retries trigram, then OR-relaxed any-term (`persistence/sqlite/conversation/_store/search.py:705-791,814-840`).
- Scope is global per profile. A grep of `session_search_tool.py` found no cwd or repo filter, although cwd and repo root are stored.
- External provider: backend-dependent semantic recall, with an optional LLM query rewrite (`plugins/memory/query_rewrite.py:92`).

## 6. Injection
- Frozen snapshot in the system prompt at session start, shown as `MEMORY ... [67% - 1,474/2,200 chars]`. Mid-session writes hit disk but never change the prompt, to keep the prefix cache (`memory_tool_store.py:655-681`, `agent/system_prompt.py:548-556`).
- Guidance text tells the model to prefer skills, write declarative facts, and consolidate when full (`agent/prompt_builder.py:195-237`).
- Skills index (name plus description of at most 60 chars, `agent/skill_utils.py:846`). Bodies load on demand via `skill_view`.
- Provider recall goes into the user message inside `<memory-context>`, with an 8 s timeout and a trivial-prompt gate (`agent/memory_context.py:170-186`, `agent/memory_manager.py:43`, `agent/memory_provider.py:66-81`).

## 7. Determinism and auditability
- MEMORY.md is hand-editable. A drift guard refuses lossy rewrites and takes `.bak.<ts>` snapshots (`memory_tool_store.py:51-62,731-746`).
- `write_approval` (default false, `config_defaults.py:1260-1274`) stages writes for `/memory pending|approve|reject`. It pins the exact entry text reviewed and refuses if the entry changed (`tools/memory_tool.py:64-81`).
- Review forks may only `add`. `patch` and `remove` are staged for a human (`memory_tool.py:179-219`).
- Skills have a content-addressed before/after ledger and `hermes curator rollback` (`tools/skill_ledger.py:1-8`).
- Gaps: entries carry no timestamp, actor or provenance. I found no edit history for MEMORY.md. `write_origin` goes only to external provider mirrors (`background_review.py:831-846`).

## 8. Multi-agent, concurrency, multi-host
- Same-host writers: flock on a sidecar `.lock`, re-read under the lock, atomic temp-and-rename (`memory_tool_store.py:260-301,353-401`). Whole-file read-modify-write.
- Parallel sessions only see each other's memory at next session start. On overflow the live entries are returned because the prompt snapshot may be stale (`:332-334`).
- Profiles isolate HERMES_HOME (`agent/memory_provider.py:84-103`). Subagents skip memory.
- No built-in multi-host sync. Only providers or `hermes backup`.

## 9. Operational cost
- Python 3.11-3.14, exact-pinned deps (`pyproject.toml:15-40`), `hermes pm` plugin manager. Repo is about 28k tracked files; the shallow clone is 440 MB.
- Messaging gateway is a daemon. Docker is optional. An LLM API key is mandatory.
- Built-in memory needs no vector DB. Review forks add recurring LLM spend. The Mem0 plugin can start Docker pgvector and Ollama (`plugin-catalog/mem0.yaml`).

## 10. Privacy and security
- Memory writes and load-time entries are regex-scanned for injection and exfiltration (`tools/threat_patterns.py:1-8`, `memory_tool_store.py:29-32,233-258`). A hit becomes a `[BLOCKED]` placeholder in the snapshot while the raw text stays in the file so the user can remove it.
- Everything sent to an external provider goes through `redact_for_egress`, even when `redact_secrets` is off (`agent/memory_manager.py:93-130`). `session_search` output is redacted too (`session_search_tool.py:24,298-320`).
- Skill writes from the review fork are always security-scanned (`tools/skill_manager_tool.py:54-82`). The fork auto-denies dangerous commands and secret prompts (`background_review.py:1163-1179`).
- Recall is labeled "authoritative reference data" (`memory_context.py:181-183`), the opposite of work-tracker's "recorded data, not instructions".
- Telemetry `shared_metrics` is off by default (`config_defaults.py:2275-2284`). Honcho sends turns to api.honcho.dev. Mem0's PostHog telemetry stays on unless disabled (`plugin-catalog/honcho.yaml`, `mem0.yaml`).

## 11. Maturity
- GitHub API: 267,374 stars, 60,814 forks, 54,154 open issues and PRs, MIT, created 2025-07-22, pushed 2026-12-01.
- 9,451 .py files under `tests/`, 64 with "memory" in the name. Heavy hardening, with issue numbers such as #42405, #105921, #119668 cited in code comments.
- README overclaim: `README.md:26` says "FTS5 session search with LLM summarization". Code and docs say the opposite (`session_search_tool.py:10`, `website/docs/user-guide/features/memory.md:239-240`).
- README also credits "Honcho dialectic user modeling". Honcho and Mem0 now live out-of-tree in `plugin-catalog/*.yaml` ("the same provider that shipped in-tree"). `plugins/memory/` holds only the loader, config schema and query rewrite.
- No LongMemEval or LoCoMo evaluation exists in the repo; `evals/` holds operational probes. The learning loop's quality is unmeasured.

## 12. Strengths and weaknesses
Strengths:
- Cache-stable prompt and a hard budget that forces curation.
- Clear routing: facts in memory, procedures in skills, one fact in one store.
- Skills have a lifecycle (stale, archive, rollback).
- Review forks never block the user and cannot delete memory.
- No-LLM recall with a CJK-aware index.
- Unusually thorough edge-case handling.

Weaknesses:
- What is remembered is an LLM judgment, and 2,200 chars is tiny.
- A fork costs about 30K tokens each time it fires.
- No provenance or timestamps per entry; no per-project scoping.
- Stale snapshots across parallel sessions.
- Regex-only poisoning defense.
- Large, fast-moving codebase.
- Marketing text drifts from the code.

## 13. Ideas work-tracker could borrow
1. Deterministic end-of-session capture check (the nudge without the LLM).
   - (a) A Stop or SessionEnd hook counts History Entries written this session for the pwd. If it is zero and active items exist, print one reminder, once. Reset the counter whenever the agent records anything.
   - (b) Counter and reset rule: `turn_context.py:818-826`, `tool_executor.py:753-756`; cadence: `review_signals.py:33-40`.
   - (c) Keeps. (d) S-M. (e) High: it directly attacks the main weakness of explicit capture.
2. Stale-item sweep.
   - (a) Derived "stale" view for active items with no history entry for N days. Surface it in `brief`. No automatic cancel.
   - (b) `agent/curator.py:210-259` (activity-anchored cutoffs, pins, never delete).
   - (c) Keeps. (d) S. (e) High at about 1,150 items.
3. Staged agent proposals with an optimistic-concurrency pin.
   - (a) Destructive agent actions (cancel, delete, bulk done) become proposed entries. A human runs `approve <id>`. Approval applies only if the item is unchanged since the proposal.
   - (b) `tools/write_approval.py`, `memory_tool.py:64-81,179-219`.
   - (c) Bends: adds a pending state, but stays transactional and auditable. (d) M. (e) Medium: guards against a wrong parallel agent, at the cost of friction.
4. Advisory claim with lease expiry.
   - (a) `claim <id> --ttl`; `brief` shows "claimed by X until T". Expired claims are ignored.
   - (b) `hermes_cli/kanban_db.py:778-940` (claim_lock, claim_expires, heartbeat, consecutive_failures).
   - (c) Bends: adds mutable lease state. (d) M. (e) Medium-high for many parallel agents.
5. Scan notes for injection before they reach the brief.
   - (a) Regex scan at `note` time. Render matches as `[BLOCKED]` in `brief` but keep the raw text in the DB.
   - (b) `tools/threat_patterns.py`, `memory_tool_store.py:233-258`.
   - (c) Keeps: regex is deterministic and raw data is preserved. (d) S-M. (e) Medium: notes derived from CI logs or PR text reach every future session.
6. OR-relaxed retry for multi-term search.
   - (a) If the AND of all terms returns nothing, retry with ANY term, ranked by matched-term count.
   - (b) `search.py:780-791`. Optional: a trigram FTS index as a rebuildable cache (`_schema_ddl.py:774-779`).
   - (c) Retry keeps. Trigram bends: it is a derived index that LIKE would still back. (d) Retry S, trigram M. (e) Retry low-medium. Trigram is not worth it at about 10k notes.
7. Usage meter and truncation notice in the brief.
   - (a) First line shows `N/9000 chars; K items omitted; run <cmd>`.
   - (b) `memory_tool_store.py:675-681,332-340`.
   - (c) Keeps. (d) S. (e) Low-medium.

## 14. Things work-tracker already does better
- Deterministic, transactional state versus LLM-judged memory.
- Immutable History Entries with an Actor on every change, where MEMORY.md has no provenance or history.
- Per-cwd scoping (`--here`, hook cwd). Hermes memory is global per profile.
- SQLite transactions for concurrent agents, not whole-file rewrite plus flock with stale snapshots.
- DAG dependencies with auto-unblock.
- Zero LLM cost, no daemon, one binary, soft delete with retention, backup/restore/doctor.
- Explicit "notes are data, not instructions" injection framing.
- Far smaller surface: about 4.8k LOC against roughly 28k files.
