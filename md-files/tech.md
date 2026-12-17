# ImGui Coordinator — Technical Notes

Durable technical guidance for the C++ / Dear ImGui Coordinator.

Read `../active.md` first for current focus; this file is background architecture and style.

## UI Structure

The UI is split into four panes:

1. Units panel, left
   - Inventory/navigation pane.
   - Groups graph nodes by `NodeKind`.
   - Clicking an entry selects that node.

2. Graph panel, center
   - Flow visualization canvas.
   - Nodes are rendered as icons + title/subtitle.
   - Links are rendered as curves/arrows.
   - Supports pan/zoom/grid.
   - Selection is shared with side panels.

3. Inspector panel, right
   - Shows selected node metadata.
   - Shows incoming/outgoing links.
   - Shows key/value facts for selected nodes.
   - `GraphNode::kv` is currently the property payload surface.
   - Some kv values are navigable when they resolve to graph nodes.
   - kv rows include copy buttons for evidence extraction.

4. Logs panel, bottom
   - Shows runtime logs.
   - Supports filtering, level toggles, copy, autoscroll.
   - Used heavily during event stream development.

## Main Architecture Rule

Do not mutate the graph directly from packet handlers except through the existing projection flow.

Preferred flow:

1. Parse incoming HTTP request into `SdkPacket`.
2. Dispatch by `SdkPacket::reqNameId`.
3. Reducers update `LiveState`.
4. At the end of the ingestion batch, if anything changed, call the projector once.
5. Projector rebuilds `GraphModel` from `LiveState`.

This avoids dangling links, flicker, and partial graph states.

## Important Node Kinds

Relevant `NodeKind` values include:

- `HydraSample`
- `User`
- `SCSession`
- `Party`
- `MMSession`
- `StandaloneServer`
- `HeatedDSServer`
- older/demo kinds such as `DSSession`, `MMFlowSample`

Current graph story:

```text
HeatedDSServer / StandaloneServer → SCSession → HydraSample → User → Party → MMSession
```

SCSession is the SessionControl/game-session layer between Servers and Hydra.

## Key Files

- `start_server_controller.h`
  - Declares the controller interface and reducer/controller methods.

- `coordinator_http_server.h/.cpp`
  - Define `SdkPacket` and `CoordinatorHttpServer`, including packet queueing and HTTP capture.

- `live_state.h/.cpp`
  - Define `LiveState` and reducer-owned state structs for users, Parties, MMSessions, servers, and SCSession state.

- `packets_ingestion.cpp`
  - Ingestion drain/dispatch anchor.

- `packet_json_helpers.h/.cpp`
  - Shared JSON extraction helpers such as `NodeAt`, `StrAt`, `BoolAt`, identity/session extraction, and path helpers.

- `users_ingestion.cpp`
  - Sign-in/sign-out and user facts.

- `presence_ingestion.cpp`
  - Party and MMSession reducers, including disband/leave requests.

- `servers_ingestion.cpp`
  - Dedicated-server, SessionControl, and standalone-server reducers/correlation.
  - Handles Dedicated Server state and SessionControl flows; links Server → SCSession only when activation flow proves the SC id.

- `projector.cpp` and `projector_*`
  - Convert `LiveState` into `GraphModel`.
  - Place Server/SCSession/Hydra/User/Party/MM nodes.
  - Project links when reducer state proves relationships.
  - Apply Party → MM link reduction.

- `graph_types.h/.cpp`
  - Define `GraphModel`, `GraphNode`, `GraphLink`, `NodeKind`, ports, link style, and graph lookup helpers.

- `inspector_panel.cpp/.h`
  - Renders selected node details.
  - Displays `GraphNode::kv`.
  - Handles kv navigation and copy buttons.

## Packet Dispatch

Incoming HTTP packets include a request name. The project maps request names into generated enum IDs (`ReqNameID`) and dispatches on `SdkPacket::reqNameId`.

Use the enum, not string-prefix checks.

Example style:

```cpp
switch (u.reqNameId) {
   case HYDRA_API_PUSH_PRESENCE_PRESENCESESSIONUPDATE:
      return HandleMMSessionUpdate(u);

   case HYDRA_API_PUSH_PRESENCE_PRESENCEPARTYUPDATE:
      return HandlePartyUpdate(u);

   case PROS_API_FACTS_WRITEBINARYPACKUSERREQUEST:
      return HandleFactsWriteBinaryPackUser(u);
}
```

Unknown request names should be surfaced so they can be added to `ReqNames.txt`, then regenerated into the enum/header pipeline.

## Facts And Identity

`Pros.Api.Facts.WriteBinaryPackUserRequest` carries useful `propertyName` / `propertyValue` pairs. These are stored in state and projected into `GraphNode::kv`.

SDK identity naming is inconsistent. Important values include:

- `context.data.userIdentity`
- `member.userId`
- Facts `USER_ID`
- Facts `RUNTIME_SEANCE_ID`
- user/client `kernelSessionId`
- title ID from `SignInHydraResponse` / user context, used for title-scoped diagnostics URLs

Do not assume identity-like values are the same without evidence.

### Facts runtime-seance trust

`RUNTIME_SEANCE_ID` is strong Hydra identity evidence because projector identity
prefers it over `hydraKernelSessionId` and user-id fallback.

For Facts ingestion, compare the Facts header `KERNEL_SESSION_ID` with the
packet user-context kernel session id:

- if both are present and equal, the packet's `RUNTIME_SEANCE_ID` may update
  `UserState::runtimeSeanceId`;
- if both are present and differ, keep the raw Facts rows as debug/Inspector
  evidence but do not let that packet update `runtimeSeanceId`;
- if either kernel id is absent, absence is not contradiction: retain the
  current acceptance behavior.

A kernel mismatch should emit a small warning log so stale identity evidence is
visible during trace review. This guard applies to every code path in Facts
ingestion that could promote `RUNTIME_SEANCE_ID` into reducer identity state.

Local vs remote:
- The Coordinator observes HTTP traffic from local instances of apps and
  servers.
- That traffic may mention other apps, servers, users, or sessions; those
  mentioned entities are remote unless reducer evidence proves they are local.
- Remote entities usually do not send packets into this Coordinator directly.
  Packet presence/absence is therefore only strong evidence for locally
  observed users/apps/servers/Hydra instances, not for every entity mentioned
  in the stream.
- `UserState::isLocal` defaults to false and is promoted from concrete
  reducer evidence: `ApplyAllReducers()` extracts the packet's outer caller
  identity and marks that directly observed user local before domain dispatch.
  Passive Party/MM member mentions do not promote a user to local.

## SessionControl / SCSession

`NodeKind::SCSession` represents the SessionControl game-session layer.

Reliable linking rules:

- Dedicated-server handshake/session info creates the Server node, but `serverId` is not an SC session id.
- `GetServerSessionInfoRequest` stores the pending Dedicated Server id.
- `GetServerSessionInfoResponse` with `sessionInfo` marks that server as pending SC activation.
- `PrepareActivateSessionResponse` contains the real SC id in `serverContext.data.kernelSessionId`.
- Server → SCSession is linked only when activation flow proves `ServerState::scSessionId`.
- `CreateSessionRequest` stores pending user-side context.
- `CreateSessionResponse` uses `gameSessionId` as the SC session id.
- `GetServerInfoRequest` can directly confirm `gameSessionId` + user-side context.
- `GetSessionEventsRequest/Response` can attach member user contexts to the remembered SC session.

Never use Dedicated Server `serverId` as an SC session id.

## Hydra Identity

HydraSample nodes represent the Hydra/client runtime entry for a user.

Hydra identity priority:

1. `UserState::runtimeSeanceId` from Facts `RUNTIME_SEANCE_ID`.
2. user/client `hydraKernelSessionId`.
3. user id fallback.

Use shared projector helpers for Hydra node ids/entity keys so links and nodes stay aligned.

## Party / MM

Party handling is based on `Hydra.Api.Push.Presence.PresencePartyUpdate`.

Party reducer should:
- identify `partyId` from packet data when available;
- apply member deltas;
- track members by user ID;
- track leader/owner;
- track join code/settings when available;
- treat confirmed ADD/UPDATE membership in one Party as direct evidence that
  the user should be removed from other Parties;
- remove empty old Parties through shared cleanup so `partyOrder` stays aligned;
- hide empty parties but keep the Party column sticky once shown.

MM handling is based mainly on `Hydra.Api.Push.Presence.PresenceSessionUpdate`.

MM reducer should:
- track session ID;
- track members;
- track owner;
- track state such as QUEUE/GAME;
- parse scalar member-level `memberData.data` fields into member state;
- parse the nested session-level `gameData.data.data` envelope into
  `SessionDataState`: sorted scalar `publicFields` plus structured RTT items;
- treat valid empty `public: {}` / `rtt.items: []` as authoritative clears,
  while absent or malformed sections retain previously known valid state;
- hide empty sessions but keep MM column sticky once shown.

Observed design invariants worth preserving:
- A user can be in one Party at a time.
- A user can be in one MMSession at a time.
- If a user is in a Party but also appears in another unrelated MMSession,
  treat that as suspicious evidence and avoid building extra assumptions on top.
- Party ownership and the actor who creates/controls the corresponding MM
  session are aligned by design.

Observed MM teardown behavior:
- `Hydra.Api.Presence.MatchmakeSessionRemoveMembersRequest` uses
  `context.data.userIdentity` as the actor performing the operation.
- Its `userId[]` array contains the members to remove, not the actor.
- The reducer accepts this operation only when that actor is already owner in
  live Party/MM membership state; otherwise it logs an error and leaves MM
  membership unchanged. Do not gate this on `UserState::isOwnerAny`, because
  that flag is projection/display-derived.
- When MM membership removal empties a session, remove the session from
  `LiveState` and tombstone its `mmsession:<id>` entity key.

Tombstone/re-entry rules:
- Removed `SCSession`, `HeatedDSServer`/`StandaloneServer`, and empty
  `MMSession` entities are tombstoned in `LiveState` so late packets do not
  recreate them in the same run.
- `CreateSessionResponse` clears `scsession:<id>` tombstones for real SC
  recreation.
- `PresenceSessionUpdate` clears `mmsession:<id>` tombstones only on a credible
  MM lifecycle start, currently a JOIN reason or member ADD.
- Dedicated-server handshake clears `server:<id>` tombstones for real server
  recreation.
- `PresenceSessionUpdate` is currently the admissible MM re-entry signal; it
  clears `mmsession:<id>` tombstones before `TouchSession()` only when the
  lifecycle-start gate above passes.

Party → MM link reduction:
- prefer explicit Party attr `MatchmakingSessionID_s` when it names the
  MMSession;
- otherwise, if Party member set matches MMSession member set and MM leader
  belongs to that Party, use that heuristic;
- replace direct User → MMSession links with Party → MMSession link.

## Layout Rules

Server/SCSession/Hydra/User/Party/MM nodes are placed in columns.

SCSession is placed between Server and Hydra.

Users have stable Y positions based on first-seen order.

Party and MM session Y positions are derived from the average Y position of their member users.

Overlap is resolved by nudging later items down.

Use the shared layout helpers such as:

- `LiveState::CalcYForNode(SessionState&)`
- `LiveState::CalcYForNode(PartyState&)`
- the private shared centroid helper `YforGroupAsCentroid(...)`

Do not replace this with ad hoc positioning unless asked.

## Inspector Behavior

`GraphNode::kv` rows should stay factual and named.

Do not dump huge endpoint/config arrays into kv.

Do not store or display tokens/secrets.

Clickable kv values resolve through graph node echoes:
- exact `entityKey`;
- bare suffix after `:`;
- unique title;
- User nodes may be preferred while Hydra runtime identity is pending.

Copy button behavior:
- numeric and boolean-like values copy as `key=value`;
- other values copy as plain value;
- binary-like helpers may remain parked for future formatting.

MMSession Inspector presentation:
- projected `DATA_PUBLIC_<field>` rows are grouped under `GAME DATA -> public`;
- projected `DATA_JOIN_CODE` and `DATA_PACK4_<field>` rows (decoded from the
  multiplexed `gameData.data.data` JSON envelope) are grouped under `GAME DATA`
  (`joinCode` + `pack4` subtree) on `NodeKind::MMSession` only (not mirrored
  onto `User` or `Party`);
- complete `RTT_<index>_DATACENTER_ID` + `RTT_<index>_MS` pairs are grouped
  under `GAME DATA -> RTT[size=N]` and displayed as `datacenter -> N ms`;
- incomplete RTT pairs remain visible as ordinary flat evidence rows;
- member rows remain grouped under `MEMBERS[size=N]`, including scalar fields
  decoded from member-level `memberData.data`.

Do not introduce `GraphPropertySection` until `GraphNode::kv` is clearly insufficient.

## Logging And Review

Logs are part of the development workflow.

## WSL Setup Health

Start with the direct WSL repo path and ordinary shell/git/tool commands before
trying workarounds.

Current bridge/setup surface:
- `bridges/bridge.ps1` is the supported Windows/PowerShell bridge entry point.
- `bridges/linbridge` is the supported WSL/Bash bridge entry point.
- `bridges/README.md` documents both directions and path configuration.

## Texture LODs

Graph node icons use `TextureManager::IconForKind(NodeKind, desiredPx)`.

Some `NodeKind` values are pure visual LOD keys rather than graph entities. This
covers UI and status/control families such as connector caps/crosses,
local/offline/online status markers, and party leader markers. These keys may be
used with `IconForKind` / `LodInfoForKind(NodeKind, desiredPx)`, but should not
be projected as graph nodes unless a product task explicitly asks for that.

User badges:
- `GraphNode::badges` stores visual marker keys drawn as overlays on the primary
  icon.
- User badges currently cover online/offline, owner/leader role, and local-user
  state.
- Badges are visual annotations, not graph entities or links.
- Keep all badges the same on-screen size at a given zoom level.

## Bridge Workflow

The full production project lives on Win11 and includes Visual Studio project files and additional source files.

This WSL repository is a small Codex-focused subset used for focused editing, review, and Git history.

Archy bridges code between the WSL subset and the full Win11 project with scripts in `bridges/`.

Current bridge convention:

- Core reducer/projector/UI files mirror flat at repo root.
- Visual/texture files mirror flat under `Lumen/`.
- Windows/PowerShell entry point is `bridges/bridge.ps1`:
  - `.\bridge.ps1 -Direction ToCodex`
  - `.\bridge.ps1 -Direction ToWin`
- WSL/Bash entry point is `bridges/linbridge`:
  - `./linbridge ToCodex`
  - `./linbridge ToWin`
- Bridge scripts should keep matching root and `Lumen/` file arrays.
- WSL commits here are review artifacts and collaboration checkpoints; company commits live in the Win11 repo (`md-files/company_repo.txt`) and are never pushed automatically.

Do not worry about `.vcxproj` updates unless explicitly asked; Archy often handles them in the Win11 project.

## Style Preferences

- Prefer small, focused changes.
- Preserve existing architecture unless there is a strong reason to refactor.
- Keep reducers pure-ish: update state, do not directly draw.
- Keep projection deterministic.
- Prefer readable C++ over clever abstractions.
- Avoid broad rewrites.
- Use existing helper style (`NodeAt`, `StrAt`, `BoolAt`, etc.) if present.
- If unsure about SDK semantics, add a small defensive helper or log line rather than guessing.
