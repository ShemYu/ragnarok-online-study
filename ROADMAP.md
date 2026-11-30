# Roadmap

The user decided on 2026-11-26 to split the goal into two milestones and prune
the legacy prototypes. The [refocus plan](docs/project/REFOCUS-2026-11-26.md)
holds the checklist, with an expected result for each step. [Current
status](docs/project/STATUS.md) gives the next action.

## Milestone 1: play what exists

Play Ragnarok Offline v1.6.3 locally in Renewal mode, with the content its
rAthena server already implements and the installed Chinese overlays.

- Take an app backup before each session.
- Play, and file each bug as a GitHub issue with the expected behaviour.
- Fix progress blockers first.

**Done when:** the user plays, relaunches, finds the same character, items and
quests, and explicitly accepts the milestone.

## Milestone 2: fill the gaps

This keeps the full-game goal in [Goal](docs/project/GOAL.md): maps, monsters,
story and quests, Traditional Chinese throughout, and persistent progress.

1. Verify/build the custom rAthena map server for the Chapter 1 story slice
   (0.3.2), qualify isolated DB backup/restore and check ordinary items on
   isolated state, then install the slice with a backup.
2. Reconcile world content and the 82 open resource gaps, then estimate the
   remaining story work from that list.
3. Finish the remaining Chinese text and real macOS input.
4. Qualify coverage, recovery and performance, and hand over with a play
   guide.

Active milestone 2 tasks move to
[GitHub Issues](https://github.com/ShemYu/ragnarok-online-study/issues). The
earlier contracts in
[archived Next actions](docs/project/HISTORY-2026-11-30-NEXT_ACTIONS.md),
[archived Tasks](docs/project/HISTORY-2026-11-30-TASKS.md) and
[archived Phases](docs/project/HISTORY-2026-11-30-PHASES.md) still define this
work in detail. Since 2026-11-26 they use the lighter process in
[AGENTS](AGENTS.md).

## Later phase

- Party-only activities and any solo adaptations (T11). These don't block
  either milestone.

## Retired and pruned work

These lines are outside the active project. Each one is kept whole in a Git
tag; restore one only when the user brings it back.

| Work | Tag | Contents |
| --- | --- | --- |
| Godot prototype and browser Character Lab, retired 2026-10-25 | [`archive/legacy-prototypes-2026-10-25`](https://github.com/ShemYu/ragnarok-online-study/tree/archive/legacy-prototypes-2026-10-25) | Full source and reports; see [the archive record](docs/project/reviews/2026-10-25-T00.003.md) |
| Style-consistent character workflow, pruned 2026-11-26 | `archive/character-workflow-2026-10-04` | `fix/style-consistent-import` plus the 2026-10-04 artwork-pipeline snapshot (`2aa11e65`, also on branch `handoff/cloud-2026-10-03`) |

To inspect one without changing your checkout:

```sh
git show archive/character-workflow-2026-10-04:docs/character-lab/WORKFLOW.md
git worktree add ../legacy-character-workflow archive/character-workflow-2026-10-04
```

This is an offline game-development study. A public server, online service and
exact battle-formula parity are outside both milestones.
