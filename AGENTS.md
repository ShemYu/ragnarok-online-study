# Project handoff

## Read first

1. [Current status](docs/project/STATUS.md): active milestone, evidence, blockers and next action.
   Use the [refocus plan](docs/project/REFOCUS-2026-11-26.md) for the order of work, [GitHub Issues](https://github.com/ShemYu/ragnarok-online-study/issues) for open tasks, and [History](docs/project/HISTORY.md) for completed records and archived pre-refocus boards. Status is authoritative for execution state and the next action.
2. [Goal and feasibility](docs/project/GOAL.md): current user decisions and unresolved scope.
3. Your assigned [GitHub issue](https://github.com/ShemYu/ragnarok-online-study/issues) (or refocus checklist item in [REFOCUS-2026-11-26.md](docs/project/REFOCUS-2026-11-26.md)) and [Workflow](docs/project/WORKFLOW.md). Historical milestone 2 task/phase contracts live in [History](docs/project/HISTORY.md#preserved-snapshots).
4. Confirm `git status --short`, branch and HEAD before working. Stop and report an unexpected branch or another worker's edits; do not overwrite them.

## Current scope

- **Two milestones** (user decision 2026-11-26; see the [refocus plan](docs/project/REFOCUS-2026-11-26.md)). Milestone 1 plays what exists: Ragnarok Offline v1.6.3 in Renewal mode with the content its rAthena server implements and the installed Chinese overlays, fixing what breaks in play. Milestone 2 is the unchanged full Modern/Renewal game: maps, monsters, story, Traditional Chinese game UI/text and persistent personal play (not a single-map game, per the 2026-10-19 clarification). Party-only activities and their solo adaptations belong to a later phase.
- T06/T07 must identify actual version/content coverage and gaps without reducing that full-game intent. Inventory party-only entries explicitly as later-phase work; do not require T11 for first-milestone acceptance or infer approval for companions/rule changes.
- **Current priority: functionality first** (user clarification2026-10-19). Verify maps, monsters, combat, jobs, items, quests and persistence before remaining localization/input work. Keep existing Chinese overlays enabled. T05 remains open with deferred checks; it does not block functional inventory/repairs. Reuse existing text/resources before bulk translation; full Traditional Chinese remains in the final goal.
- The exact episode and completeness are **not verified**. Ragnarok Offline v1.6.3 is the chosen foundation for milestone 1; whether it can carry the full milestone 2 goal is not verified.
- The 2026-10-25 and 2026-11-05 pauses and the 2026-11-04 seven-task goal are historical; the refocus plan sets the order of work. Before changing installed state or any save, take a named backup with the app's own backup feature. For milestone 2 runtime work, refresh ownership and resource bindings first; old process IDs and admissions are not authority. Do not run broad discovery or mutation suites against canonical source.
- The 2026-10-28 publication/local-main authorization remains scoped: use the feature/task branches for new work, preserve fast-forward-only local-main handling, and leave `origin/main` unchanged. The current execution goal does not itself request another main merge.
- The user retired Godot and Character Lab from the active tree on 2026-10-25. Their complete source/report snapshot is preserved at Git tag `archive/legacy-prototypes-2026-10-25` (`62dde90`). The style-consistent character workflow was pruned on 2026-11-26 to tag `archive/character-workflow-2026-10-04` (`2aa11e65`). Do not restore these projects into the active tree unless the user asks. Preserve ignored local assets and all Renewal/project evidence; see the archive record linked in Status.

## Coordination and evidence

- Use Orca for agent work. Follow the version-matched orchestration guide and dispatched lifecycle instructions.
- Do not run bundled docker-slim subcommand `--help` probes. This client's advertised help is unreliable: `volume create --help` created a volume named `--help`. Root removed only that new unused volume and verified absence/original-container preservation. Use pinned Engine/client source and fixed read-only API discovery instead; see the [capability/cleanup record](docs/project/reviews/2026-10-23-T10.007.md#bundled-cli-help-is-unreliable-unexpected-volume-cleaned-up).
- **One agent per task** (since 2026-11-26). Use a second, independent model only for risky changes: anything that writes saves or the database, installs into the personal world, or cannot be undone with Git. Give both the same frozen inputs and acceptance criteria. Earlier paired records keep their original scope.
- The Kimi and Muse pilots are closed (2026-11-26). Their records stay in T07.007.012.010, T07.007.012.011 and the [Muse record](docs/project/reviews/2026-10-25-Muse.md).
- Workers own only their dispatched scope. Implementation attempts need separate branches/worktrees; two worktrees do not isolate an app's external database.
- The coordinator must personally perform the applicable verification before `ready_for_user`. A worker's PASS is a candidate result, not coordinator verification or user acceptance.
- Update the task row, status, evidence and next action at every meaningful checkpoint. A stateless worker must not need a chat transcript to resume. Keep records short: a few lines with a link to the evidence. Routine steps do not need a new review file.
- Keep STATUS and open issues focused on unfinished work. Move finished records and retired planning boards into dated history with their original scoped status and evidence; retain frozen briefs/profiles. Follow [documentation maintenance](docs/project/WORKFLOW.md#active-documentation-and-completed-history).
- Before advancing from a completed or coordinator-verified step, commit its owned changes and redacted verification record on its task/coordination branch. Include no-change findings as Markdown evidence; never rely on an uncommitted report or chat alone.
- Never promote a sample playthrough into proof that all maps, monsters or quests work. Track coverage and remaining gaps explicitly.
- Notify the user promptly when evidence shows a critical issue may require changing the agreed goal. Explain the evidence, options and scope impact; wait for the user's decision before changing the goal. Continue independent work that preserves it.

## Git and local data

- Work on the assigned task branch, never directly on `main`. Start paired implementations from the same recorded commit.
- Make local checkpoint commits after coordinator verification. The 2026-10-28 request authorizes feature-branch publication and a fast-forward merge into local `main`. Return this workspace to its feature branch afterward. Pushing `origin/main`, force-push and shared-history rewrites remain separate actions.
- Revert verified checkpoint commits to roll source changes back. Git does not restore app databases, saves, installed files or untracked assets; use tested external-state backups.
- Keep game assets, installers, screenshots, logs, credentials and database dumps local. Commit redacted Markdown evidence and source only; follow [repository scope](docs/PUBLIC_REPOSITORY.md).
- Do not store private hardware identifiers, credentials or machine-wide environment dumps in documentation.

## Completion handoff

Return task ID, base/candidate commit, files changed, checks and actual results, limitations, evidence path, and the next owner/action. Use `accepted` only after the user's explicit evaluation. See the exact [status definitions](docs/project/WORKFLOW.md#task-status).
