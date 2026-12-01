# tencentdb-agent-memory vs work-tracker

Repo: TencentCloud/tencentdb-agent-memory, default branch `feat/server_team`, shallow clone at HEAD 3eb5b04 (2026-11-24). Paths below are relative to the repo root. Code was read only, nothing was built or run.

## 1. What it is
A team-level "memory hub" for coding agents: a TypeScript stack of four services (MemoryCore, MemoryProxy, MemoryPanel, MemoryKnowledge) that records conversations, distils them with LLMs into layered memory (L0 raw, L1 atoms, L2 scenes, L3 persona), plus Skills, Wiki and CodeGraph. Category: **memory OS / semantic recall**, with an ACL layer on top. It is about 270k LOC of TS/Vue across the four services plus SDKs, against about 4.8k for work-tracker.

## 2. Capture
- Claude Code needs no hook or plugin. The user points `ANTHROPIC_BASE_URL` at the MemoryProxy (`agents/claude-code/README.md`). A grep for SessionStart, PreCompact and UserPromptSubmit finds nothing in the repo. Capture is a man-in-the-middle on the API traffic.
- L0 (chat memory) stores only the latest user query, stripped of harness noise, plus the assistant's final text (`MemoryProxy/src/tdai/recorder.ts:21-39`, `common/user-query-extractor.ts`). It skips tool calls.
- The skill pipeline stores whole rounds, including `tool_call` and `tool_result`. This fires only when the assistant gives a final answer without tool use (`MemoryProxy/src/skill/handler-glue.ts:106,118,129`).
- Everything else is LLM extraction: L1 extracts persona, episodic and instruction facts (`MemoryCore/src/core/prompts/l1-extraction.ts`). Nothing is explicit, and the agent does not decide what to remember.
- The only user-driven capture is in-band `mem:` commands that the proxy intercepts (`MemoryProxy/src/mem-command/parser.ts:35-53`: sync, create-skill, create-task, update-task, session-reset, config-lock). The proxy can also have an LLM draft a Task (`task-draft-generator.ts`).
- Old transcripts are bulk-imported by `agents/asset-import.ts` (per-agent session JSONL).

## 3. Storage
- Default is local: SQLite through `node:sqlite` in WAL mode with sqlite-vec (`MemoryCore/src/core/store/sqlite/memory-store.ts:315-327`). Tables are `l0_conversations`, `l1_records` (:485), vec0 tables, FTS5 tables and `entity_{teams,users,agents,tasks,knowledge}` (:748-820).
- L2 scenes are Markdown files with a META header and a "heat" hit counter. L3 is `persona.md`. Data dir is `~/.memory-tencentdb/memory-tdai` (`MemoryCore/tdai-gateway.standalone.yaml:16`).
- Optional backends: Tencent Cloud VectorDB (`core/store/tcvdb/`, about 3.6k LOC), MongoDB (labelled experimental), Tencent COS object storage, and Redis for multi-instance state.
- MemoryPanel and MemoryKnowledge keep their own SQLite databases.

## 4. Processing
- L1 runs every 5 rounds, with warm-up 1, 2, 4, 5, or after an idle timeout (`MemoryCore/src/config.ts:131-135`). L1 dedup is an LLM call that picks store, update, merge or skip per memory (`core/prompts/l1-dedup.ts:36-52`). Update and merge **delete** the old rows (`core/record/l1-writer.ts:10,359-367`).
- L2 is a multi-step tool-calling agent that rewrites scene files, with an 8-minute timeout. L3 persona regenerates every 50 new memories (`config.ts:75,699`). The optional "jev" gate calls a Tencent-hosted decision API.
- No cost figure is published. A comment in `config.ts:80-93` says the L2 consolidation was seen producing 3.2MB scene files, 459K-char prompts and over 100 LLM calls before the 256KB cap (`maxSceneBytes`) was added. CHANGELOG 2.0.4 lists fixes for older facts overwriting newer ones and for backlogged consolidation.
- Embeddings default to `"none"` (`tdai-gateway.standalone.yaml:128`).

## 5. Retrieval
- Hybrid: FTS5 keyword plus vector, merged by RRF with k=60 (`core/hooks/auto-recall.ts:745-780`). It falls back to keyword-only when no embedding provider is set (:477-487). Defaults are top 5, score threshold 0.3 and a 5s timeout.
- Chinese is segmented with jieba (`core/store/tokenize.ts:1-60`). Anything else gets a Unicode-regex split, with no Korean handling.
- Scope is team, user, agent, session and task (`core/store/isolation.ts:1-50`). **There is no cwd or project scope.**

## 6. Injection
The proxy rewrites the system prompt. The stages are auth, then session-init, then injection (`MemoryProxy/config.example.yaml:639-640`).
- Session-init shows a form (team, then agent, then task) via the `AskUserQuestion` tool block.
- L3 persona is injected whole, cut at 6000 chars (`injection/injectors/tdai-profile-memory-injector.ts:107`).
- L2 is injected as a path-plus-200-char index only.
- Cache strategy is `session_init` (:32), to keep the prompt cache stable.
- L0 and L1 are not auto-recalled. The prompt teaches the model to run `curl` through Bash against `/memory-bridge/v3/*`, at most 3 searches per turn (:164-211).
- `TdaiL1RecallInjector` has no instantiation in `MemoryProxy/src` outside its own file, so it is dead code.

## 7. Determinism and auditability
- A human can edit through the Panel and CRUD APIs (`MemoryCore/v3-api-memorycore-doc.md:186,242,278,312`). Extraction prompts are user-editable and versioned (`core/memory-prompt/types.ts`).
- `memory-generation-log` records input refs, output refs, model and prompt SHA-256 per L1/L2/L3 run (`types.ts:16-40`).
- Persona backups keep 3 copies, scene backups 10.
- Content itself is probabilistic. L1 `version` is only a counter and old text is deleted, so there is no immutable history of what a memory used to say.

## 8. Multi-agent, concurrency, multi-host
- The model is multi-user and multi-agent by design: Team, Agent, Task entities, plus private, team, restricted and agent visibility with ACLs.
- Cluster mode uses Redis Streams consumer groups, per-session and per-instance distributed locks, lock renewal and a dead-letter queue (`MemoryCore/src/services/pipeline-worker.ts:1-16`). Standalone mode uses a local state backend. L0 capture uses a file-locked checkpoint to avoid duplicate rows (`auto-capture.ts:99-129`).

## 9. Operational cost and Tencent dependency
- Quickstart is three Docker containers (memory-core, memory-hub, proxy), four ports (8420, 8125, 8424, 8096) and images from Docker Hub `agentmemory/*` (`deploy/global-images/.env.example:23-25`). Runtime is Node >= 22.16.
- **You must supply an OpenAI-compatible LLM key twice**: one for memory and one for the proxy upstream (`.env.example:36-58`). Any provider works. A proxy upstream key means Claude Code runs through an API key, not subscription OAuth.
- Runs locally with no Tencent service: SQLite, sqlite-vec, FTS5, jieba, the BM25 encoder from the npm package `@tencentdb-agent-memory/tcvdb-text` (local WASM), and a local state backend. Telemetry defaults to noop (`core/report/factory.ts:52`).
- Tencent-specific but optional:
  - TCVDB and COS storage
  - the "jev"/System One decision gate (tokenhub.tencentmaas.com)
  - sample LLM endpoints (`tdai-gateway.yaml:38`, lkeap.cloud.tencent.com)
  - mirrors.tencent.com image mirrors
  - the hosted "Tencent Cloud Agent Memory" product
- The public tree is a stripped mirror of an internal repo. The "internal" observability module (Kafka, ClickHouse, Langfuse) is absent (`factory.ts:30-37`), the `postinstall` target script is missing, and tests are gone.

## 10. Privacy and security
- Every prompt and code snippet passes through the proxy and is stored. The Docker `-p` mappings publish to all interfaces (`start-memory-core.sh:247`, `start-proxy.sh:157`).
- **No secret redaction on capture.** I found none; `api-sanitize.ts` covers trace logs only.
- A prompt-injection filter exists (`utils/sanitize.ts:217`) but its only call site is commented out (`sanitize.ts:152`).
- Recalled text goes into XML-ish tags with "reference only" wording and no escaping (`auto-recall.ts:281`).
- Good parts:
  - The bridge allowlists read-only subpaths and overwrites team, user, agent and session ids from the session, so the model cannot forge identity (`MemoryProxy/src/memory/memory-bridge.ts:13,47-55`).
  - Passwords are hashed with scrypt plus a pepper (`MemoryCore/src/metadata/utils/crypto.ts:6`).
  - Private memories are owner-only.

## 11. Maturity
- 31,289 stars, 3,070 forks, created 2026-04-07, last push 2026-12-01, release v2.0.4 on 2026-11-19. 327 open issues and 537 open PRs. License text is MIT; GitHub reports NOASSERTION because of the header.
- **No test files in the tree** (only vitest configs and one fixtures helper). CI runs install, pack, manifest and size checks, not tests (`.github/workflows/pr-ci.yml`). History is release-squash style ("feat: release v2.0.4").
- Claims: only PersonaMem 48% to 76% (+59%), in the README. The repo has no eval harness or dataset, and no LongMemEval or LoCoMo. **The claim is unverifiable from this code.** README says "MIT" and "no plugin/hook needed", both consistent with the code.

## 12. Strengths and weaknesses
- Strengths: team and ACL model, provenance logs, editable Panel, local-first defaults, prompt-cache-aware injection, read-only bridge, bulk import, many agent adapters.
- Weaknesses: heavy (3 containers, Redis or Mongo at scale), LLM cost on every layer, destructive merges, no secret scrubbing, disabled injection filter, no tests, Chinese-first prompts, no cwd scope, and a man-in-the-middle proxy as a large trust surface.

## 13. Borrowable ideas for work-tracker
1. **Bind the Actor to the session id automatically.**
   - (a) Take Claude Code's session id from the hook JSON and record it on each history entry, so entries link back to a transcript. The proxy keys everything on `x-claude-code-session-id`.
   - (b) `MemoryProxy/src/session/session-key.ts` and `memory-bridge.ts:13`. I found no session column in work-tracker's `src/db.rs` or `src/cli.rs`, only `actor`.
   - (c) Keeps. (d) S. (e) Medium to high: with many parallel agents it answers "which session wrote this note" and allows transcript lookup.
2. **Optimistic concurrency on updates.**
   - (a) Add a per-item version and an `--expect-version` check on update, so two agents do not silently overwrite each other.
   - (b) The L1 `version` field and its monotonic bump (`core/record/l1-writer.ts:76,265`), plus the CHANGELOG 2.0.4 "older fact must not overwrite newer" fix.
   - (c) Keeps, since SQLite transactions already give atomicity. (d) S. (e) Medium. I did not find a version check in `db.rs`, so verify first.
3. **Progressive-disclosure index in the brief.**
   - (a) Inject a one-line-per-item index (id, status, title) for other-directory or blocked items, and let the agent call `show` for detail.
   - (b) `tdai-profile-memory-injector.ts:107-121` (L2 as path plus summary only).
   - (c) Keeps. (d) S. (e) Low to medium: the brief already enforces 9,000 chars.
4. **Read-only mode for sub-agents.**
   - (a) An env flag or `--readonly` that rejects mutating subcommands, for reviewer or explorer agents.
   - (b) The `ALLOWED_SUBPATHS` allowlist (`memory-bridge.ts:47-55`).
   - (c) Keeps. (d) S. (e) Medium: it limits damage when a spawned agent misbehaves.
5. **Hit counters for stale-item detection.**
   - (a) Count how often an item appeared in a brief or was opened.
   - (b) Scene `heat` (`core/scene/scene-index.ts:12`).
   - (c) Bends: a read path would write. (d) M. (e) Low to medium; a derived "active but untouched N days" query over existing history gives most of the value without writes.
6. **Transcript backfill.**
   - (a) A deterministic importer listing past sessions by cwd and time range, to attach to items.
   - (b) `agents/asset-import.ts` `extractSessionMeta`.
   - (c) Bends if it needs an LLM; keeps if it only indexes. (d) M. (e) Low.

## 14. What work-tracker already does better
- Deterministic, transactional task state with a DAG, auto-unblock, soft delete and backup/doctor. TDAI's `entity_tasks` has only status and risk fields, no dependencies and no history (`memory-store.ts:788-805`).
- Immutable history entries. TDAI rewrites and deletes memories.
- Explicit capture, so zero extraction cost, no hallucinated memory and no secrets swept into a store.
- cwd-scoped injection, with a hard char budget and "recorded data, not instructions" framing. TDAI has no cwd scope.
- One binary, one SQLite file, no daemon, no ports, no LLM key, tests and CI.
- Korean-safe LIKE search, where TDAI only has jieba plus a regex fallback.
