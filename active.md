# DevGraph (ImGui Coordinator) — Active Task Context

Last updated: 2026-12-17

This file is the short-lived cockpit for current work.
`AGENTS.md` is the durable repo doorway; deeper authoritative docs live under `md-files/` and are routed through `.agents/skills/`.

## Current Focus

Continue DevGraph (`HttpCoordinator` / `imgui-coo`) graph evolution around real Hydra / SDK event streams.

Current graph story:

```text
Server → SCSession → HydraSample → User → Party → MMSession
```

The tool visualizes runtime multiplayer/session behavior by turning noisy request/push streams into a factual, navigable visual graph.

## Current Priorities

- Keep selected-node Inspector properties factual and named (including `MMSession -> GAME DATA` `public`, `RTT`, `joinCode`, and `pack4`).
- Preserve `reducer -> LiveState -> projector -> GraphModel` separation and `ReqNameID` packet dispatch.
- Keep teardown truthful: finished SC/server and empty MM entities disappear from the graph and resist stale-packet rehydration unless a valid new lifecycle start is observed.
- Keep visual/texture/LOD plumbing under `Lumen/` aligned with `bridges/linbridge` and `bridges/bridge.ps1`; keep User badges (`online/offline`, `owner/leader`, `local`) as overlays rather than graph nodes, and keep `UserState::isLocal` evidence-backed.
- Promote deferred ideas from `md-files/tickets.md` only when a task or new evidence calls for them.
- Active ticket sentinel lives in `md-files/ticket_id.txt` (currently `🧬` — LL/field architecture evolution).
