---
name: devgraph-code
description: Implement or review DevGraph (ImGui Coordinator) C++ / Dear ImGui code, including HTTP/SDK packet ingestion, ReqNameID dispatch, reducers, LiveState, GraphModel projection, layout, Inspector panels, and Lumen visual/texture LOD and badge plumbing. Use for DevGraph C++ work, bug fixes, and architectural review; do not use for generic C++ outside DevGraph.
---

# DevGraph Code

Read `../../../md-files/tech.md` completely before changing or reviewing DevGraph C++.

Preserve the `HTTP/event stream -> parsed SDK packets -> reducers -> LiveState -> projector -> GraphModel -> UI panes` architecture, dispatch via `SdkPacket::reqNameId`, keep Inspector `GraphNode::kv` factual and named, and keep visual/texture LOD plumbing under `Lumen/` aligned with `bridges/`.

Use `devgraph-workflow` for bridge syncing, verification reporting, Jira transitions, and C&P behavior.
