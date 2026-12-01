# work-tracker real usage (ledger snapshot 2026-12-01)
- Period 2026-08-11 .. 2026-12-01 (~16 weeks). 1,154 items, 10,568 history entries.
- History kinds: noted 5,963; status_changed 2,983; created 1,154; updated 443; dependency_added 10; unblocked 8; dependency_removed 7.
- Avg 9.2 entries/item; max 1,327 (one long-running verification item, pending), then 278, 193.
- Notes avg 427 chars, max 2,469 -> notes are the real memory payload.
- 1,150 distinct actor strings (per-session names such as an agent name plus a task or date suffix) -> actor works as session id, not identity.
- 218 distinct workdirs; 297 items have NULL workdir (pre-ADR 0004 legacy).
- Done: 1,014; 625 of them closed < 1 hour after creation (avg 35.5 h).
- Planning fields rarely used: due_date 41, planned_date 25. Dependencies: 9 live.
- Stale actionable (>3 days untouched): pending 65, waiting 11, blocked 1.
- Search is LIKE-based (FTS5 rejected for Korean particles). Brief: latest note only, 400 chars, <= 9,000 chars.
- Designs: design/worker-participation is in progress (ADR: worker presence separate from Status, per-session
  Worker ID, staleness). origin/feature/github-ledger is NOT in flight: it was reverted on 2026-09-30 (`96d8ab1`)
  and split into a separate project; only issue #1 remains open. (Corrected after the critic review; the first
  version of this note called it in flight.)
