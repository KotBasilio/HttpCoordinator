---
name: devgraph-logs
description: Ingest, slice, and filter DevGraph HTTP/event stream logs and cross-repo Unreal Engine / Hydra / DevDsm logs before analysis, including the 🪵📥 log-intake command and log-filtering helpers. Use when Archy supplies a log file, invokes 🪵📥, or asks to add or extend a log filter; do not use for unrelated file reads.
---

# DevGraph Logs

Read `../../../md-files/logs.md` completely before handling `🪵📥` or changing log-filtering scripts.

Use `/home/miron/proj/Hydra/Scripts/strip-log.py` directly for raw Unreal/DevDsm logs during cross-repo investigations (and any future local `Scripts/` helpers as they are added); do not copy or wrap them inside this skill.

For commits and pushes after script or doc updates, use `devgraph-workflow`. For changes to `md-files/logs.md` or skill routing, use `ll-evolution`.
