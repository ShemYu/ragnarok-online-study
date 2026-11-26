# Current status — milestone 1: play what exists

Updated: 2026-11-26 JST.

**The goal is split into two milestones** (user decision, 2026-11-26). This
replaces the 2026-11-05 pause.

- **Milestone 1** is playing what already exists. Ragnarok Offline v1.6.3 runs
  in Renewal mode, with the content its rAthena server implements and the
  Chinese overlays already installed. Only bugs found during play get fixed.
- **Milestone 2** fills the gaps toward the unchanged full-game goal: the
  missing story chains, the 82 resource gaps and full Traditional Chinese.
- The legacy Godot/Character Lab/character-workflow line is pruned to archive
  tags.

The [refocus plan](REFOCUS-2026-11-26.md) holds the checklist, the expected
result for each step and the progress log. [Goal](GOAL.md) records the
decision.

## Where things stand

- **The game is playable.** The installed app has verified ordinary combat,
  loot, portals, save/re-entry, full relaunch and A/B recovery in tested
  scenarios. The user's personal Assassin playtest finished on 2026-10-25, with
  every character offline and saved. That day's whole-world backup passed
  inspection. Take a fresh backup before the next session (refocus R6).
- **Chinese.** The existing overlays stay enabled. Item and skill names, the
  Carocc pilot and the Navigation/Quest UI are verified within their scope.
  Full game text and real macOS input belong to milestone 2.
- **Custom story (milestone 2).** The 0.3.2 Chapter 1 story source is
  integrated at `3931f8f` but not built. It needs a native rAthena build with a
  new builtin, and no compiler is installed yet (refocus R7). Its release gate
  (`efa9af82`) and reward/save analysis (`a75eeb2e`) are integrated as source
  only.
- **Ledgers, unchanged.** There are 41 open rows in [Tasks](TASKS.md), 4/14
  parent checkpoints, 82 open resource gaps and 89 `ready_for_user` records
  waiting for the user's decision (refocus R4). These are not percentages of
  playable content.

## Next actions

1. **The user's OK** is needed for the steps that change the public repository
   or the main checkout: R1.3, R1.4, R3.1 and R5.1.
2. **R4:** one decision on the 89 waiting results.
3. **R6:** take an app backup, play, and file each bug as an issue.
4. **R7, in parallel:** the custom server build on isolated state.

## Rules that still hold

- Keep game assets, installers, saves, credentials and raw evidence local.
  Publish source and redacted notes only. See
  [repository scope](../PUBLIC_REPOSITORY.md).
- Before changing the installed game or any save, take a named backup with the
  app's own backup feature. Git cannot restore game state.
- Keep the Mac's internet connected, as the user instructed.
- Never install the 0.3.2 story source against stock binaries, because it
  needs the native builtin. Keep the frozen 0.2.0 normal staging separate.
- Work on a task branch. Leave `origin/main` unchanged until R3.1 is decided.
  Never force-push.

## Earlier detail

The full 2026-11-05 status is preserved in
[HISTORY-2026-11-05-STATUS.md](HISTORY-2026-11-05-STATUS.md), and the
[resume checkpoint](reviews/2026-11-05-resume-checkpoint.md) has the exact
private evidence paths. That status covers the database qualification chain,
the private evidence paths and the runtime bindings. Use them when R7 needs
those details. Do not treat old process IDs or admissions as current.
