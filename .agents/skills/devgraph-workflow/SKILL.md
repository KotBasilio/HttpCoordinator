---
name: devgraph-workflow
description: Operate the DevGraph (HttpCoordinator) repository workflow, including bridge scripts (linbridge / bridge.ps1), seam audits, G-commands, Jira transitions, review, commits, and private pushes. Use for tasks that inspect or change the DevGraph WSL bench or its bridged Win11 company source (imgui-coo); do not use for unrelated repositories.
---

# DevGraph Workflow

Read `../../../md-files/workflow.md` completely before acting on a DevGraph repository workflow.

Then inspect:

- DevGraph Git status, branch, tracking, and relevant history;
- `../../../md-files/company_repo.txt` for the configured Win11 company root;
- `../../../md-files/ticket_id.txt` for the active Jira ticket or off-work sentinel (`🎐`).

Use `../../../bridges/linbridge` (WSL) and `../../../bridges/bridge.ps1` (Win11) as the skill's executable helpers. Do not copy or wrap them inside this skill.

For C++ / Dear ImGui implementation or review, also use the `devgraph-code` skill. For changes to docs or skill routing, use `ll-evolution`.
