# DevGraph Logs Living Legacy

This reference is authoritative for `🪵📥` log intake and task-area log-filtering helpers.

Raw DevGraph HTTP/event stream captures (`task_ctx/*.txt`) and Unreal Engine / Hydra / DevDsm logs carry high-volume preambles, repeated heartbeats/polls, and high-entropy blobs that waste context tokens and obscure state transitions. Filter or slice logs before reading large raw files into context.

## Commands

🪵📥 <log_path> [flags]
Purpose: Strip, filter, or slice a supplied log file through the matching helper and work from the reduced output.
Process:
0️⃣ Do not read a large raw log file directly into context first.
1️⃣ Identify the log type and select the matching helper:
   - **Unreal Engine (Hydra client/server) or DevDsm logs** (e.g. during cross-repo investigations): run `/home/miron/proj/Hydra/Scripts/strip-log.py <log_path> --stats` (or a local `Scripts/` helper if ported).
   - **DevGraph HTTP/event stream captures** (`task_ctx/*.txt`): check line count and request-name distribution first (`rg` / `python3`), then slice targeted packets or timeline windows rather than ingesting the full file.
2️⃣ Leave the supplied raw log untouched unless Archy explicitly requests an in-place edit or saved stripped copy.
3️⃣ Inspect a narrow raw line range only when a concrete anomaly requires lines dropped by the filter.

## Task-area helpers

| Script | Task area | Default behavior |
| --- | --- | --- |
| `/home/miron/proj/Hydra/Scripts/strip-log.py` | Cross-repo Hydra UE client/server OSS auth, session, matchmaking, travel, and local DevDsm logs | Auto-detects UE vs DevDsm, trims preamble, drops noise, collapses poll cycles, cuts opaque tokens to `(cut)` |

## Growing `🪵📥`

When a recurring DevGraph log pattern requires dedicated filtering:

- add a focused stdlib-only Python helper under `Scripts/` with top-of-file arg documentation and no-arg usage output;
- register its task area in the table above via `🧬 G-evolve` so future Workbees route `🪵📥` cleanly without multiplying overlapping rules.
