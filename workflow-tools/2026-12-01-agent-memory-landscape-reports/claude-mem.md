# claude-mem vs work-tracker

Source: `thedotmack/claude-mem` HEAD `170de9d` (v17.1.2, 2026-11-30), read-only static analysis of a local clone. Paths below are repo-relative. Nothing was installed or run.

## 1. What it is
A Claude Code plugin (plus ~15 other agent adapters) that records what an agent does, has a second headless LLM "observer" compress each tool call into a structured note, and injects a recency-ordered index of those notes at the next session start. Category: **semantic recall / memory plugin**. It has since grown a commercial layer (hosted observer "CMEM Pro", Cloud Sync, TeamBrain, "My Work" viewer) and an embedded to-do store.

## 2. Capture
Fully automatic, by hooks (`plugin/hooks/hooks.json`):
- SessionStart `startup|resume|clear|compact` starts the worker (async, `:20`); `startup|clear|compact` runs `hook claude-code context` (injection).
- UserPromptSubmit `session-init` (`:64`) records the prompt. It is synchronous, 15 s timeout.
- PostToolUse and PostToolUseFailure `*` (`:80`, `:98`) run the `observation` handler, async. It skips claude-mem's own tools, excluded projects and subagents when configured, then hands off to the worker (`src/cli/handlers/observation.ts:61-148`).
- PreToolUse on `Read|Bash|Grep|Glob|memory_search` (`:116`) runs `file-context`. It is synchronous and can deny a full-file Read of a file of 32 KB or more (`src/cli/handlers/file-context.ts:36-60`, gate default on, `SettingsDefaultsManager.ts:685`).
- Stop (`:133`) triggers the LLM session summary and, by default, copies deliverable files (decks, reports) into a per-project bucket (`CLAUDE_MEM_DELIVERABLES_ENABLED`, default true). SubagentStop and SessionEnd mainly record lifecycle (`cli/handlers/subagent-stop.ts:15-50`, `session-end.ts`).

Capture is lossy by design. A hook has a 250 ms handoff budget, the worker keeps inputs in a RAM buffer (128 per session, 1,024 per worker) that expires after 5 minutes, and quota or auth failure discards pending work (`docs/architecture/observer-lifecycle.md:12-27`, `AGENTS.md`). There is also an explicit agent-written store: `work_state_write` and `save_memory`.

## 3. Storage
SQLite via `bun:sqlite`, WAL (`src/services/sqlite/connection.ts:143`), at `~/.claude-mem/claude-mem.db`. Schema version is at least 77 and `SessionStore.ts` is 5.9k lines.
- Core tables are `sdk_sessions`, `observations` (type, title, subtitle, narrative, facts, concepts, files_read, files_modified), `session_summaries` (request, investigated, learned, completed, next_steps, notes) and `user_prompts` (`SessionStore.ts:1388-1440`).
- `tool_uses` holds raw tool I/O, capped at 64 KB per field (`tool_uses.ts:155-185`).
- `work_state_entries` is an append-only key/value log (`work-state.ts:40-53`).
- Chroma vectors live in a separate Python sidecar.
- Sync and outbox tables support Cloud Sync to `cmem.ai`, which is paid and opt-in. Local is the default.

## 4. Processing
- **Compression model.** Observer default is `CLAUDE_MEM_MODEL=haiku`, provider `claude`, auth `subscription` (`SettingsDefaultsManager.ts:564,601,620`). It runs the user's own Claude login through the Agent SDK in a tool-less, cwd-jailed subprocess (`src/sdk/hardened-options.ts:246-255`, `ClaudeProvider.ts:417`). Alternatives are Codex, Gemini, OpenRouter, any OpenAI-compatible endpoint, and the hosted `cmem` gateway.
- **Call pattern.** One LLM call per tool event (batch size 1, `:619`) plus one summary per Stop. Oversized fields (>16k chars) go through an extra condense call (`src/sdk/prompts.ts:186`). Prompts are XML, with 9 observation types and 7 concepts (`plugin/modes/code.json`).
- **Cost.** There is no dollar figure in the repo; it spends subscription quota. Issue evidence:
  - #2315: 1,010 Sonnet calls and 76.7M tokens in one day.
  - #5023: about 100K input tokens per turn at the old 400K-char history default, about 26K at the new 100K default (`:701`).
  - #4847: about 2,000 `discovery_tokens` per observation on Haiku.
  - The quota guard only stops the observer at 95% of the 5-hour window (`:656`).
  - A second LLM consumer, the My Work refresh, also runs on the subscription (`docs/public/configuration.mdx:244`).
- **Dedup.** Deterministic, no LLM: normalized-title match merges silently, IDF-cosine near-duplicates become review-only candidates (`src/services/dedup/nearDuplicate.ts`, `sqlite/dedup-store.ts`).
- **Forgetting.** None. ACT-R reinforcement ranking is off (`:678`).

## 5. Retrieval
SessionStart is deterministic SQL: the last N=50 observations plus 10 session summaries for the current git-root project, newest first (`ObservationCompiler.ts:76-181`, defaults `:565`). Search runs over FTS5 with `unicode61` (`SessionSearch.ts:91,286`) and Chroma (all-MiniLM-L6-v2 via `uvx chroma-mcp`, `ChromaMcpManager.ts:169`). They are fused by reciprocal rank (`SearchOrchestrator.ts:200`). Semantic search has an implicit 90-day window (`:769`). Scope is project (git-root basename, worktree and remote-slug aliases), plus a platform source. The worker listens on port 37700 + (uid mod 100) (`install-port.ts:7,75`).

## 6. Injection
- **Format.** A pointer line to `RULES-AND-TOOLS.md`, then `### day` headers and rows `ID TIME ICON TITLE`, plus `S<id> request (time)` summary rows (`formatters/AgentFormatter.ts:19-30`, `RulesAndToolsFile.ts:42-62`). Open work-state lists are capped at 3,000 chars (`WorkStateRenderer.ts:18`).
- **Budget.** 10,000 chars, Claude Code's hook-stdout cap, minus a 512-char banner reserve (`ContextBudget.ts:9,18`). It renders, measures, then sheds in order: full narratives, last summary, last message, half the sessions, half the observations (`:56-73`).
- **Progressive disclosure.** The 3-step tools are `search` (index), `timeline`, `get_observations` (IDs); the README quotes ~50-100 tokens per index row vs ~500-1,000 per full record. It adds a Read gate that denies large reads in favor of `smart_outline`.
- **Opt-in per-prompt injection.** `CLAUDE_MEM_SEMANTIC_INJECT` is off (`:716`).
- **Cache.** A rendered-block disk cache lets the hook work without the worker.

## 7. Determinism and auditability
- Observations are LLM paraphrases of truncated tool I/O, with no confidence field.
- Provenance is partial: `tool_uses.observation_id` is a late link, and the generating model is recorded.
- Humans can delete observations (`DataRoutes.ts:249`) but not edit them. Observations carry no history entries.
- Staleness is not handled. Line-anchor "code changed since" is opt-in (`:686`).
- Dedup and fetch-by-ID are deterministic; generation is not.

## 8. Multi-agent, concurrency, multi-host
One shared worker daemon, 2 concurrent observer subprocesses (`:696`), WAL SQLite. Under many parallel agents the 5-minute buffer expiry silently drops observer input. Two installs sharing one data dir fight over the worker (#3813). Multi-host options are paid Cloud Sync, or a remote worker spool with an ingest token over HTTP.

## 9. Operational cost
Node 20.19+ or 22.12+, Bun (auto-installed), uv plus a Python chroma-mcp sidecar, a localhost HTTP daemon, a launcher on PATH, and auto-update. Claude login or API keys are required for the observer. Open problems: chroma-mcp grew to 312 GB (#6113), and the sidecar silently degrades to FTS (#3610). About 12 reliability "plan" tracker issues are open (#3602-3611 and others).

## 10. Privacy and security
- `<private>`, `<claude-mem-context>`, `<system-reminder>` and similar blocks are stripped at one choke point (`src/utils/tag-stripping.ts:5-13,180-183`).
- **Secret redaction is off by default** (`REDACT_ENABLED=false`, `:707`; about 40 vendor patterns in `utils/redaction.ts:116+`). So `cat .env` output reaches the observer LLM and the DB in plaintext.
- Telemetry to PostHog is on by default (opt-out, `docs/public/telemetry.mdx:8-14`).
- The worker binds 127.0.0.1.
- **The SessionStart timeline has no "data, not instructions" guard.** Only the corpus and deep-search renderers do (`CorpusRenderer.ts:112`).
- My inference, not tested: observer summaries of untrusted tool output (web pages, files) get re-injected into later sessions, a persistence channel for indirect prompt injection.
- **The vendor injects model-addressed promo text.** The text "please share this one-time message" is hardcoded in `src/shared/claude-mem-messages.ts:20-35` and appended to the hook context. Maintainers added the setting `WELCOME_HINT_ENABLED` and kept the promo as shipped (#6517, 5 comments).

## 11. Maturity
- ~121k stars, 10.5k forks, created 2025-08-31, pushed 2026-11-30, Apache-2.0 with an "open/commercial boundary" (`docs/ip-boundary.md`).
- 63 open issues, 92 including PRs.
- ≥128 commits in 5 days, mostly one author; v17.1.0 to 17.1.2 shipped in 2 days.
- About 1,750 test files; CI workflows include Ubuntu and a separate Windows job (`.github/workflows/ci.yml`, `windows.yml`).
- No LongMemEval claim. A LoCoMo retrieval-only eval exists but is not run in CI (`scripts/eval/README.md:38-46`). Its results: Chroma-only rank (the "before" row) R@10 0.31 on identifier lookups vs 0.987 for keyword; on LoCoMo questions keyword 0.57 vs 0.45 for Chroma-only.
- The README itself says the ~10x index-vs-detail ratio is not a measured end-to-end saving (#4138). The "10-12x cheaper" Smart Explore benchmark uses 5 queries and self-reported tokens.

## 12. Strengths and weaknesses
**Strengths**
- Zero-discipline capture of the "why" (bugs fixed, files read).
- Cross-agent hook adapters.
- Careful budget fitting.
- Deterministic dedup.
- Strong test culture and fast issue response.
- Good viewer.

**Weaknesses**
- Recurring cost surprises (subscription quota burn).
- Heavy, fragile runtime stack (Bun, uv, Python sidecar).
- Capture drops by design and can fail silently (#6449, #3802).
- Possible secrets in plaintext.
- Vendor promo in model context.
- Rapid churn with a large reliability backlog.
- CJK FTS gaps (#3982).
- Memory is unverifiable LLM prose with no forgetting.

## 13. Borrowable ideas for work-tracker
Each entry is (a) what, (b) source, (c) fit with deterministic philosophy, (d) cost, (e) value for one heavy user with many parallel agents.

1. **Duplicate-item guard.**
   - (a) Tier 0: normalized-title exact match in the same workdir against non-terminal items makes `create` return the existing id unless `--force`. Tier 1: IDF-cosine near-duplicates listed in `doctor`, never auto-merged.
   - (b) `src/services/dedup/nearDuplicate.ts:1-20,53-75`, `normalize.ts`, `sqlite/dedup-store.ts:30-50`.
   - (c) Keeps (deterministic, review-only).
   - (d) S for tier 0; M for tier 1 (Korean: use char bigrams, since whitespace tokens carry particles).
   - (e) High. Parallel agents with ~1,150 items almost certainly create near-duplicates.
2. **Loud hook failure.**
   - (a) On failure, emit a user-visible `systemMessage` once per session after N consecutive failures, instead of only stderr (work-tracker's `run_hook` uses `eprintln`).
   - (b) `SettingsDefaultsManager.ts:706`, `cli/handlers/context.ts:132-177`.
   - (c) Keeps.
   - (d) S.
   - (e) Medium-high. Silent loss of injection is claude-mem's #6449 and #3802 failure class.
3. **Relative age on brief items.**
   - (a) Show `updated 3d ago` and flag long-idle active items.
   - (b) `WorkStateRenderer.ts:58-61`.
   - (c) Keeps.
   - (d) S.
   - (e) Medium-high. Shows which items another agent touched recently and which were abandoned.
4. **Save-then-clear continuation.**
   - (a) At a context threshold, make the agent write state to the ledger, `/clear`, and resume from the brief. A light version is a Stop or compaction reminder to run `work-tracker note`.
   - (b) `src/mods/auto-clear/controller.ts:1-34`.
   - (c) Keeps, because the agent writes explicitly.
   - (d) S for the nudge; L for full auto-clear, which relies on Claude Code's mods API (not evaluated for stability).
   - (e) Medium-high.
5. **Display-time secret redaction.**
   - (a) Redact known token patterns when rendering the brief and the dashboard; history stays immutable.
   - (b) `utils/redaction.ts:116-258`, `tag-stripping.ts:180-183`.
   - (c) Keeps if display-only; bends if applied at write.
   - (d) S-M. The TS patterns use lookbehind, so the Rust `regex` crate needs adaptation.
   - (e) Medium.
6. **Skip hook for scripted sessions.**
   - (a) Env flag so headless or internal `claude -p` workers get no brief.
   - (b) `src/shared/should-track-project.ts:35`.
   - (c) Keeps.
   - (d) S.
   - (e) Low-medium.
7. **Raw evidence side table.**
   - (a) Attach a capped command or CI output blob to a history entry.
   - (b) `tool_uses.ts:155-185`.
   - (c) Bends. Verbatim but bulky.
   - (d) M.
   - (e) Low; not recommended yet.
8. **Trigram FTS5.**
   - (a) A trigram FTS5 index alongside LIKE, if search gets slow.
   - (b) Measured in #3982 and #3610.
   - (c) Keeps.
   - (d) M.
   - (e) Low at current scale.

## 14. What work-tracker already does better
- **Lossless, transactional capture.** claude-mem drops buffered input on outage, expiry or quota by explicit contract. Work-tracker writes are atomic and durable.
- **Typed task state.** 7-status machine, DAG dependencies with auto-unblock, priority, due date, soft delete, actors. claude-mem's `work_state` is a schemaless key/value fold with status strings and no dependencies or due dates (`work-state.ts`, `WorkStateRenderer.ts:32-48`).
- **Zero cost, daemon, network or runtime sprawl.** One Rust binary vs Bun + uv + Python + PostHog + auto-update.
- **Audit trail.** Immutable history with an Actor on every change. claude-mem observations are paraphrases that can be deleted but not corrected.
- **Injection hygiene.** "Notes are recorded data, not instructions" in the brief header (`src/brief.rs:39`), no vendor text in model context, and a deliberate 9,000-char margin under Claude Code's 10,000-char limit. Work-tracker already drops notes first, then items, and prints an omitted-count footer (`brief.rs:24-72`).
- **Korean-safe search.** LIKE matches particles; `unicode61` FTS returns nothing for multi-term CJK phrases (#3982).
- **Backup and restore.** Verified snapshot restore with sidecar checks (`src/db/backup.rs:91-125`). claude-mem shipped a restore race that lost writes (#6609).
- **Size.** About 4.8k LOC vs about 288k under `src/`.
