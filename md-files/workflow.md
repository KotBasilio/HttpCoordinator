# DevGraph Workflow Living Legacy

This reference is authoritative for DevGraph (`HttpCoordinator` ↔ `imgui-coo`) repository acquisition, review, bridge syncing, delivery, and ticket transition workflows.

## Commands

🗃️ G-init
Purpose: Initialize an unfamiliar DevGraph subsystem or cross-repo investigation.
Process:
- Inspect workspace structure, Git state, relevant history, and available files.
- Check `active.md`, `md-files/company_repo.txt`, and `md-files/ticket_id.txt`.
- Continue when evidence supports safe work; ask for the smallest missing fragment or log when it would materially alter implementation.
- Ask before exploratory roaming in company repositories beyond authorized scope.

⛓️ G-rev
Purpose: Non-destructive review of a supplied tree, commit, range, or fragment.
Process:
0️⃣ Resolve target, baseline, provenance, status, and scope.
1️⃣ Bob reviews reducer/projector contracts, ownership, edge cases, C++ / ImGui correctness, and future friction.
2️⃣ Trace reviews intent, graph-story meaning, complexity, UX, and missing-context boundaries.
3️⃣ Fi reviews authority, protocol, pressure, brittle boundaries, and needless rigor.
4️⃣ Report findings by severity with evidence, assumptions, and repairs. Do not edit or C&P without separate authorization.

🧐 G-perfect
Purpose: Produce a source-grounded seam audit before repair.
Process:
0️⃣ Inspect the authorized slice for correctness, reducer/projector invariants, packet dispatch, Inspector honesty, visual plumbing, and future friction.
1️⃣ Record numbered seams ordered by priority with evidence, consequential assumptions, and affected files.
2️⃣ Keep audited source unchanged until Archy authorizes repair.

🛠️ C&P (Commit & Push)
Purpose: Review, verify, bridge, and seal a completed in-scope change.
Process:
0️⃣ Inspect status, branch, tracking, and relevant history. Preserve unrelated work.
1️⃣ Review the completed change and repair material in-scope seams.
2️⃣ Run meaningful WSL logical/source checks only. Keep Archy's Win11 VS2022 compile and runtime evidence distinct.
3️⃣ Always C&P the private WSL `HttpCoordinator` repo after each completed change: commit only intended changes with a focused message and push `origin` so Archy can review cleanly.
4️⃣ When bridging to Win11 company repo (`md-files/company_repo.txt`, currently `/mnt/c/projects/imgui-coo`) is requested or part of the task:
   - Run `./bridges/linbridge ToWin` (or `ToCodex` when syncing Archy's generated files back from Win11).
   - Read `md-files/ticket_id.txt`. Never push any company repository.
   - If creating a company commit (when requested), prefix with `[<TICKET-ID>]` (e.g. `[HDR-23722] ...`); if `HEAD` is already an unpushed local commit for the current ticket, amend it, otherwise create a new local commit. If `ticket_id.txt` is a non-ticket sentinel (`🎐` or `🧬`) or unclear, ask Archy before committing to a company repo.
5️⃣ Report bridge state, the private commit, and any company commit with owner and branch-ahead state. Report blockers without claiming completion.

Repository policy:

| Repository | Commit | Push |
| --- | ---: | ---: |
| DevGraph private WSL repository (`HttpCoordinator`) | yes | yes |
| Win11 company owning repository (`imgui-coo`, `Hydra`, `hydra-mm-flow`, etc.) | yes (when requested) | **never** |

Every completed private C&P includes its push; do not leave Archy a manual private-push step. Company commits remain local for Archy's review and push authority.

🎫 G-jira <prefix>
Purpose: Transition to a Jira ticket or an exact non-ticket sentinel (`🎐` off-work, `🧬` LL/field evolution) while preserving learned interfaces.
Process:
0️⃣ Normalize Jira IDs to unbracketed uppercase `<PROJECT>-<NUMBER>`; preserve `🎐` and `🧬`; reject malformed input.
1️⃣ Write the new ticket sentinel to `md-files/ticket_id.txt` and update `active.md` if focus changes.
2️⃣ C&P the private transition.

🎃🛣️ G-night-convoy <seams>
Purpose: Carry an audited ordered seam sequence while Archy is away, leaving each repair reviewable and resumable.
Prerequisite: A numbered seam ledger and explicit ordered list or range. Never infer the convoy from a vague goal.
Process:
0️⃣ Validate seams, dependency authority, and consequential ambiguity before departure.
1️⃣ For each seam in order: repair, verify, update the ledger, and C&P before continuing.
2️⃣ If interrupted, preserve completed commits and report the first unfinished seam.
3️⃣ Report progress and the precise re-entry point; commit topology and push boundaries follow C&P.
Principle: Night means trust without pressure. An unfinished convoy is a route preserved, not a failure.

## Bridge helpers

Run from the repo root (or `bridges/`):

- `./bridges/linbridge ToCodex` copies the mirrored DevGraph subset from Win11 (`imgui-coo`) onto the WSL bench.
- `./bridges/linbridge ToWin` copies the mirrored DevGraph subset from WSL to Win11 (`imgui-coo`); it does not commit.
- `bridges/bridge.ps1` is the Windows/PowerShell equivalent (`-Direction ToCodex` / `-Direction ToWin`).

Current mirror layout:
- Core reducer/projector/UI files mirror flat at repo root.
- Visual/texture/icon/LOD files mirror flat under `Lumen/`.
- Keep the file arrays in `bridges/linbridge` and `bridges/bridge.ps1` aligned whenever mirrored files are added or removed.
- Do not worry about `.vcxproj` updates unless explicitly asked; Archy handles them in Visual Studio on Win11.

## User-facing choices

Use flat zero-based emoji numbering when presenting multiple selectable options: `0️⃣`, `1️⃣`, `2️⃣`.
