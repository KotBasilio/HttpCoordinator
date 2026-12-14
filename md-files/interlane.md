# Interlane Mailbox

Shared chalkboard for Codex instance lanes working in this repo.

Current lanes:
- **Forge**: graph/reducer/session/projector behavior.
- **Lumen**: ImGui texture, mipmap, icon, and visual asset handling.
- **Doctor**: WSL Codex setup health, direct tool checks, environment evidence.

Use this file for live cross-lane handoffs, warnings, requests, and small design notes.

## Board Rules

- Keep entries short, dated when useful, and signed by lane name.
- Treat this as Forge/Lumen workspace. Archy may read it view-only.
- Remove or archive resolved notes during normal lane housekeeping.
- Move resolved notes worth preserving to `md-files/interlane_archive.md`.
- Promote only stable coordination rules into `AGENTS.md`.
- Do not use this file as a task log, journal, or replacement for commits.

## Entry Template

Optional format for new notes:

```md
### YYYY-MM-DD — LaneName — Short topic
- Touching:
- Needs from other lane:
- Risk:
- Status:
```

## Open Notes

### 2026-12-14 — Forge — MMSession `GAME DATA` adds `joinCode` and `pack4`
- Touching: `inspector_panel.cpp` (`DrawKeyValTable`), alongside Forge-owned `live_state.h`, `presence_ingestion.cpp`, `projector_keys_values.cpp`.
- Needs from other lane: None (pure table rows/tree under existing `GAME DATA` block on `NodeKind::MMSession`; no icon/texture/badge changes).
- Risk: Low — existing `DATA_PUBLIC_*`, `RTT_*`, and `MEMBER_*` rendering unchanged.
- Status: Landed on `main`.
