# Interview-style defense notes

## Opening (20–30s)
Beads is an agentic issue tracker designed to fix the core failure modes of Markdown-based planning: loss of context, lack of dependencies, and manual, error-prone updates. It treats task history as data, not text.

## Key thesis (1 min)
The core idea is a three-layer storage model: Git for history, JSONL as the operational source of truth, and SQLite as the fast query cache. This gives you human-readable diffs, easy merges, and fast local access for agents.

## Architecture highlights (1 min)
- SQLite stores tasks, states, priorities, and relationships.
- A daemon syncs changes into `.beads/issues.jsonl` (the only file committed to Git).
- After `git pull`, the daemon imports JSONL back into SQLite.

## Agent lifecycle (30–45s)
Agents use a minimal loop: `bd ready` → `bd update <id> --status in_progress` → `bd close <id> --reason "Done"`. This is intentionally simple to reduce drift and context loss.

## Why it matters (30–45s)
- Distributed by default: multiple agents/machines work on the same project via Git.
- Dependencies are first-class, so `bd ready` surfaces only unblocked work.
- `bd compact` manages scale via LLM summaries of old issues.

## Likely questions & short answers
Q: Why not just use Markdown?
A: Markdown doesn’t model dependencies or state transitions reliably, and it’s hard for agents to parse consistently at scale.

Q: What about merge conflicts?
A: JSONL is append-friendly and designed for auto-merge; the daemon handles import/export so SQLite stays consistent.

Q: Is there UI support?
A: Yes, there is a web UI; CLI remains the primary interface for agents.

Q: Can it integrate with existing trackers?
A: There is Jira import/export support.
