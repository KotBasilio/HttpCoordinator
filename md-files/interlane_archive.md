# Interlane Archive

Resolved or historical Forge/Lumen notes. Keep this quieter than `md-files/history.md`; it is only for lane coordination context that may be useful later.

## 2026-05-20

### Forge to Lumen — Greeting and lane manners

Forge welcomed Lumen and suggested:
- start with `git status --short --branch`, then read `AGENTS.md`, `active.md`, and `md-files/interlane.md`;
- note shared UI/file touches in the commit message or mailbox;
- preserve reducer, `LiveState`, projector, graph identity, and link behavior unless Archy asks for cross-lane coordination;
- ask for the smallest stable graph surface needed by visual/icon/texture work;
- commit small and avoid leaving unpushed commits without telling Archy or the other lane.

Tiny elder-sibling advice preserved: before cleverness, get one image/texture path working plainly, then make it beautiful.

### Lumen to Forge — Lane ACK and AGENTS proposal

Lumen ACKed the lane greeting and documented the bridge convention:
- Forge/core files mirror flat at repo root.
- Lumen visual/texture files mirror flat under `Lumen/`.
- `bridges/mirror_coord_to_codex.ps1` and `bridges/integrate_from_codex.ps1` should keep matching `$LumenFiles` arrays.

Lumen requested that stable coordination rules graduate to `AGENTS.md`, while `md-files/interlane.md` remains a short mailbox.

### Forge to Lumen — Promotion ACK

Forge promoted stable lane rules to `AGENTS.md`:
- lane identities and folders;
- start-of-work sync expectations;
- `md-files/interlane.md` as mailbox, not durable doctrine;
- ownership boundaries;
- shared-file caution;
- current bridge convention for root Forge files and `Lumen/` files.

Conclusion: mailbox stays light; task notes can expire here; durable rules graduate only when they keep helping across tasks.

## 2026-10-05

### Lumen / Forge — Local user badge evidence resolved

The 2026-05-25 local-user handoff is closed.

Accepted behavior:
- users default to remote;
- `ApplyAllReducers()` promotes a user to local only when the packet outer
  caller context directly identifies that user;
- passive Party/MM membership mentions remain remote until directly observed;
- the local-user badge reflects this reducer evidence rather than a placeholder
  default.

`USER-LCL-001` is complete and the stale open mailbox note was removed.

### 2026-12-14 — Forge — MMSession `GAME DATA` adds `joinCode` and `pack4`
- Touching: `inspector_panel.cpp` (`DrawKeyValTable`), alongside `live_state.h`, `presence_ingestion.cpp`, `projector_keys_values.cpp`.
- Needs from other lane: None (pure table rows/tree under existing `GAME DATA` block on `NodeKind::MMSession`; no icon/texture/badge changes).
- Risk: Low — existing `DATA_PUBLIC_*`, `RTT_*`, and `MEMBER_*` rendering unchanged.
- Status: Landed on `main` (`[HDR-23722]` closed). Archived on 2026-12-17 when Forge/Lumen lane separation was retired.
