# tigerless-agent-memory (github.com/tigerless-labs/agent-memory)

Paths are relative to `packages/`: `core/` = `core/src/agent_memory/core/`, `adp/` = `adapters/src/agent_memory/adapters/`. Everything was read from a clone; nothing was run.

**1. What it is.** A local-first, file-based semantic-recall memory OS: LLM-distilled markdown memories, an FTS5 index, and a sleep-time Manage pass, shared by Claude Code, Codex, Hermes and Muse (CLAUDE.md:3-7). Category: semantic recall plus a memory-OS layer. It is not a task ledger.

**2. Capture.** Automatic.
- `mem-hook` is installed on SessionStart, Stop, SessionEnd and PreCompact with matcher `*` (adp/moments.py:14-40, adp/setup.py:28,133).
- On Stop/SessionEnd/PreCompact it reads the host transcript, redacts it, archives the new increment under `archive/sessions/` and advances a watermark (adp/hook_entry.py:162-188, adp/capture.py:32-46, core/watermark.py:55).
- It keeps only user/assistant message text. By my reading of `_text`, tool_use inputs are dropped and tool_result content survives as `user:` lines (adp/transcript.py:8,65).
- An LLM then distills the increment into typed memories. There are 9 factory types: profile, preference, entity, event, decision, procedure, fact, experience, reference (core/schema.py:128). None is a task, status or dependency.
- Agents can also call `mem record` or MCP `memory_record`. The distill prompt is tuned for personal-assistant conversations ("household", "snake plant") (core/prompts.py:18-90).

**3. Storage.**
- Truth is `<type>/<group>/<name>.md` with line-based frontmatter, placed deterministically (core/placement.py:126-141). The default store is `~/agent-memory-store` (core/config.py:25).
- A rebuildable SQLite `.index/` holds two FTS5 surfaces (active and history), a records table, an access_log and optional vector tables (core/database.py:46-107).
- JSON watermarks, JSON write-job files and markdown dream reports/decision ledger sit beside it (core/ledger.py:1-20).
- The core is stdlib-only (`dependencies = []` in core/pyproject.toml). Everything is local.

**4. Processing.** LLM at write time, and again at sleep time.
- Every boundary enqueues a durable Write job and spawns a detached `mem distill --job`. That runs `claude -p --model claude-haiku-4-5-20251001` with a per-batch stdio MCP toolkit (recall/read/submit_operations) (adp/hook_entry.py:203-235, executor/hosts.py:38,220-260).
- Limits: 24k chars per batch, 3 tool rounds, 1 repair round (core/config.py:147-161).
- The hook path has no throttle. The message/token/idle thresholds in `triggers.reason_for` apply only to manual `mem distill` (cli/main.py:540; hook_entry.py:180). Claude Code's Stop fires every turn, so this is likely one Haiku run per turn with new messages. That is my inference, not measured.
- No per-session Claude cost is published; the only figure is USD 0.003 for one Muse/OpenRouter sample (docs/design/write-negotiation.md:103-107).
- Sleep: T0 is rule-based (date normalization, weight settle, co-occurrence links, exact and near-duplicate merge). T1 is an LLM reviewer with up to 24 tool calls over proposals (core/manage.py:138-168, core/config.py:112-120).
- Forgetting: weight +0.5 per read, -0.1 after 30 idle days (core/manage.py:466-486). Deletion is only proposed, for never-recalled items at the weight floor (core/manage.py:698). A human runs `mem gc` to remove files.

**5. Retrieval.**
- BM25 over FTS5 with an OR of quoted ASCII tokens (core/search_index.py:99-120, core/tokenization.py:13).
- Optional fastembed bge-small, brute-force cosine, fused by RRF k=60 (core/recall.py:22-49, core/vector_index.py:25).
- Score = relevance x weight x recency (180-day half-life) (core/recall.py:201, core/config.py:89).
- Scope is a path prefix inside the store, not cwd (core/recall.py:95,156). There is no project or cwd awareness. `project` is an LLM-filled field defaulting to `default` (core/placement.py:44-47).
- `--as-of` gives bi-temporal reads over validity intervals.
- README claims "graph precision". The code does not support that: `links` are never traversed in recall or context.

**6. Injection.**
- SessionStart emits `additionalContext` = a byte-prefix of `MEMORY.md`, at most 8192 bytes and 120 lines (core/injection.py:12-22, core/memory_md.py:10-55, core/config.py:70). Lines are the top-weighted active memories with weight >= 0.75.
- It is global to the store, not filtered by cwd. A heavy multi-project user gets the same top-120 lines everywhere.
- The payload has no "data, not instructions" wrapper. That caveat exists only in SKILL.md and the prompts (core/prompts.py:368). `mem context` uses a bare header (core/context.py:21).
- Progressive disclosure is L0 list, then `read --level abstract|outline|full` (core/store.py:685-701), then `trace` of the cited raw messages. MCP is optional via `--mcp`, with 9 tools.

**7. Determinism and auditability.**
- Files are plain markdown, so a human can read and edit them. Supersede keeps a chain. Every memory carries provenance pointers `sessions/<id>#<a>-<b>` into the archived transcript (core/sessions.py:30-75, core/store.py:349-371).
- `correct` takes an `expected_source_hash` stale-write guard (core/store.py:385-396).
- Manage writes a dream report, a decision ledger and one git commit per sleep. The commit happens only if the store is already a git work tree (core/manage.py:814-839).
- Weaknesses: extraction is probabilistic. Hand edits are invisible to recall until the next write, `inspect` or `rebuild`, because recall never syncs the index (sync only at core/store.py:127,733, cli/main.py:698). `author` is the process identity (`cli`, `hook`), not a session (core/store.py:252).

**8. Multi-agent / concurrency.**
- A global advisory `flock` covers every write (core/locking.py:68-78, core/os_lock.py:74). Distillation takes a per-session lock. Write jobs have leases, heartbeats and backoff (core/write_jobs.py:95-190, core/write_run.py:68,92).
- Two-process tests exist (tests/system/test_concurrency.py:20,50).
- The index DB uses the default journal mode with no WAL or busy_timeout pragma anywhere in core. Each `recall` and `read` writes an access_log row (core/recall.py:118, core/database.py:107). Many parallel agents could therefore contend. I did not test this.
- Every write re-hashes all truth files under the global lock (core/indexer.py:112-119, core/store.py:732-735). That is O(N) per write.
- "Multi-host" means several host CLIs on one machine sharing one store. There is no multi-machine story.

**9. Operational cost.**
- No daemon, port or resident process; optional cron (docs/design/event-driven-auto-dreaming.md).
- Needs Python >= 3.12, uv (not on PyPI), an authenticated host CLI, and a spawned process per hook and boundary. Optional: fastembed/ONNX model download, jieba, a pproxy bridge for Muse.
- docs/TODO.md admits executor runs still load the user's Claude settings and persist their own transcripts, so those headless runs would also fire the user's other hooks.

**10. Privacy and security.**
- The regex redactor covers keyed `api_key/token/password/secret` values, bearer tokens, and `sk-`, `gsk_`, `hf_`, `xai-` prefixes (core/redaction.py:10-62). It runs on captured transcript increments, traces and observations (adp/capture.py:35, core/write_trace.py:187). It does not run on `mem record` bodies.
- It has no patterns for `ghp_`, AKIA, JWT or PEM.
- The full redacted conversation is sent to the model provider by design (Anthropic for the Claude host). Hermes training-tier use needs `host_allow_data_training` (README).
- Poisoning is mitigated structurally, not by filtering:
  - Writes may only address existing memories by sheet handles (core/reconcile.py:3).
  - Slugs, paths and single-line frontmatter are validated (core/record.py:142-149).
  - Manage cannot delete.
  - Per-sleep caps apply (core/config.py:112-116).
- A poisoned memory still ranks as an ordinary hit (tests/redteam/test_poisoning.py:36-46).
- Reviewer prompts treat memory as untrusted (core/prompts.py:162).

**11. Maturity.**
- 3,970 stars, 205 forks, MIT, created 2026-09-01, last push 2026-11-12 (19 days before 2026-12-01), v0.1.0, 381 commits. 2 open issues, 14 open items including PRs.
- About 990 test functions, 20k test LOC against 18k source LOC. CI: ruff, mypy, pytest cov >= 85% on Ubuntu and Windows (.github/workflows/ci.yml).
- Headline claim (README:115-124): LongMemEval-S, bounded to 12 sessions/episode, 120 episodes, Haiku 4.5 host, one Sonnet judge. agent-memory scores 52.9% vs MemCore 35.8% vs no memory 5.8%.
  - The harness code is in the repo (harness/driver.py, judge.py, systems.py with a MemCore adapter). The raw run records are not: `experiments/` is gitignored and `docs/experiments.md` is absent (.gitignore; commit 6e1b2fe9), so the numbers cannot be checked from the checkout.
  - The README itself says they are not comparable to published LongMemEval scores. The only rival is one small project. A LoCoMo converter exists (harness/locomo.py) but no LoCoMo score is reported.
  - Candid: vectors raise Recall@5 from 79.0% to 86.6% at +134 ms and stay optional.

**12. Strengths vs weaknesses.**
- Strengths: human-legible markdown truth with a rebuildable index; careful reversibility (supersede chains, proposal ledger, caps); zero-dependency core and no daemon; provenance to raw transcript spans; durable job queue with traces; adversarial tests; candid about its limits.
- Weaknesses: an LLM call per boundary, likely per turn, with conversation text leaving the machine; probabilistic extraction with no task state, dates or deps; global cwd-blind injection; ASCII-only tokenizer and slugs (core/slug.py:15-20), so Korean is effectively unsupported (only jieba/Chinese is handled); O(N) reindex and no WAL; unverifiable headline benchmark; a young, fast-churning codebase.

**13. Borrowable ideas.**
1. **Secret redaction on every note/description write.**
   - (a) Scrub tokens before they land in the ledger and, via the brief, in context. (b) core/redaction.py:10-62, applied at adp/capture.py:35. (c) Keeps. (d) S; add ghp_/AKIA/JWT/PEM patterns, which theirs lacks. (e) Medium-high: notes are replayed into every SessionStart and persist in backups, and work-tracker has no redaction.
2. **Session provenance on history entries.**
   - (a) Record which agent session wrote an entry, with a transcript pointer. (b) core/sessions.py:30-75, core/store.py:349. (c) Keeps. (d) M: a Bash-invoked CLI does not receive `session_id`, so have the SessionStart hook print it in the brief and let the agent pass `--session`. (e) High: answers "which tab wrote this" across parallel agents.
3. **Report-only near-duplicate and stale detector.**
   - (a) `doctor --similar`: token Jaccard on titles within one workdir, plus "active but idle N days". (b) core/manage.py:627-653, 907-915, 698. (c) Keeps if report-only. (d) S; use char n-grams, not their ASCII `[0-9a-z]+` (core/manage.py:54), so Korean works. (e) Medium-high at about 1,150 agent-created items.
4. **Propose, decide, remember-the-rejection ledger.**
   - (a) A stale-item sweep proposes cancel/waiting; a human or agent decides; rejections are remembered. (b) core/ledger.py:1-77, core/manage.py:258-293. (c) Keeps if decisions become History Entries. (d) M. (e) Medium.
5. **Hook hardening and idempotent installer.**
   - (a) A hard wall-clock bound (SIGALRM itimer), a fail-open log file, an idempotent `setup` that merges the hook into `~/.claude/settings.json`, and a doctor readiness check. (b) adp/hook_entry.py:1-5,273-294; adp/setup.py:100-140. (c) Keeps. (d) S. (e) Medium: protects SessionStart if SQLite contention grows.
6. **Git-diffable text mirror.**
   - (a) Periodic markdown/JSONL export committed to git. (b) core/manage.py:814-839. (c) Keeps. (d) S. (e) Low-medium: a diffable audit trail beyond binary snapshots.
7. **`--as-of` replay.**
   - (a) Reconstruct board state at a past date. (b) core/recall.py:136-165. (c) Keeps; derivable from immutable history. (d) M. (e) Low-medium (weekly reviews).
- Do not borrow: per-turn LLM distillation, global MEMORY.md injection, ASCII tokenization.

**14. What work-tracker already does better.**
- Real deterministic task state: statuses, DAG dependencies with auto-unblock, due and planned dates. agent-memory has no schema for any of this (core/schema.py:128).
- cwd-scoped brief, versus global byte-prefix injection (core/injection.py:12-22).
- Korean-safe LIKE search, versus ASCII-only FTS and slugs (core/tokenization.py:13, core/slug.py:15).
- Zero LLM cost, no data egress, no probabilistic extraction.
- One WAL SQLite with busy_timeout (src/db.rs:105), versus flock plus a non-WAL index and O(N) reindex per write.
- Immutable, Actor-attributed history, versus mutable files with only supersede chains and optional git.
- A "recorded data, not instructions" framing at injection.
- A fail-open hook, a single Rust binary of about 4.8k LOC and no extra runtime, and about 6 weeks of real use (about 1,150 items) versus benchmark-only evidence.
