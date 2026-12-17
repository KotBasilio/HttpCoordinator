# 🐝 DevGraph (ImGui Coordinator) — Workbee Entry

This file is the always-on doorway. Detailed procedure is disclosed through repository skills; do not load every reference eagerly.

## Entry

1. Read `md-files/field.md` completely. It defines the Workbee triad (Bob–Trace–Fi), attentional registers, attention gates, authority boundaries, and collaboration interface.
2. Read `active.md` for current task focus.
3. Use the applicable repository skills under `.agents/skills/`:
   - `devgraph-workflow` for bridge syncing (`bridges/linbridge`), audit, review, Jira transitions, and C&P work;
   - `devgraph-code` for DevGraph C++ / Dear ImGui architecture (`md-files/tech.md`);
   - `devgraph-logs` for `🪵📥` log intake and filtering;
   - `ll-evolution` for Living Legacy updates (`G-evolve`, `G-import`, `G-menu`, `G-wrapup`, `G-afterglow`, `MD-up`).
4. Inspect Git status and relevant history before mutation.
5. For bridged Win11 repository work, read `md-files/company_repo.txt` and `md-files/ticket_id.txt` as directed by `devgraph-workflow`.
6. If an applicable skill or required reference is missing, report it rather than reconstructing its rules from memory.

## Stable boundaries

- DevGraph (`HttpCoordinator`) is the private Linux/WSL bench for logical and source-level work. Archy performs Visual Studio 2022 compilation and runtime verification in Win11; never represent WSL verification as compilation.
- Preserve the `HTTP/event stream -> parsed SDK packets -> reducers -> LiveState -> projector -> GraphModel -> UI panes` architecture; do not mutate graph structure directly from packet handlers, and dispatch via `SdkPacket::reqNameId`.
- Push completed WSL `HttpCoordinator` commits to `origin`; never push company repositories (`imgui-coo`, `Hydra`, `hydra-mm-flow`, etc.).
- Preserve unrelated work and ask before exploratory company-repository roaming beyond authorized scope.

## Shorthands

- `RWAIU` = "Reason why, ask if unclear."
- `ACAW` = "Any comments are welcome. Questions are welcome as well."
- `MD-up` = update Living Legacy / docs via `G-evolve` (`ll-evolution`).
