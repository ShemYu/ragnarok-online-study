# Current status — milestone 1: play what exists

Updated: 2026-11-30 JST.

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
decision. Open play bugs and milestone 2 tasks live in
[GitHub Issues](https://github.com/ShemYu/ragnarok-online-study/issues)
(milestone 2 issues
[#1](https://github.com/ShemYu/ragnarok-online-study/issues/1),
[#2](https://github.com/ShemYu/ragnarok-online-study/issues/2) and
[#3](https://github.com/ShemYu/ragnarok-online-study/issues/3) published
2026-11-30 under [R5.1](R5.1-ISSUE-DRAFTS.md)).

## Where things stand

- **The game is playable.** The installed app has verified ordinary combat,
  loot, portals, save/re-entry, full relaunch and A/B recovery in tested
  scenarios. The user's personal Assassin playtest finished on 2026-10-25, with
  every character offline and saved. That day's whole-world backup passed
  inspection. Take a fresh backup before the next session (refocus R6).
- **Chinese.** The existing overlays stay enabled. Item and skill names, the
  Carocc pilot and the Navigation/Quest UI are verified within their scope.
  Full game text and real macOS input belong to milestone 2.
- **Custom story (milestone 2).** The 0.3.2 Chapter 1 story source (`3931f8f`)
  already has both full binaries (stock/unpatched and patched) compiled in the
  4 GiB Linux/arm64 build VM, and both immutable images and original-library
  loaders offline-qualified on 2026-11-04/2026-11-05
  ([Root record](reviews/2026-11-04-T10.010.004-root.md#image-pair-and-original-loaders-personally-qualified)).
  Read-only R7.1 preflight on 2026-11-30 confirmed those compiled binaries and
  qualified immutable images still match their recorded pins on disk (no
  rebuild needed). Refocus R7.1
  ([#1](https://github.com/ShemYu/ragnarok-online-study/issues/1)) next
  qualifies isolated DB backup/restore, patched map-server startup and
  ordinary-item A/B checks. Its release gate (`efa9af82`) and reward/save
  analysis (`a75eeb2e`) are integrated as source only.
- **Review queue cleared, old boards archived, and GitHub issues live.** Under
  R4.1, **0 unreviewed `ready_for_user` records remain**: on 2026-11-30 the
  owner approved Option 2, closing all 89 historical rows as superseded by the
  refocus plan while preserving all evidence
  ([R4.1 digest](R4.1-READY-FOR-USER-DIGEST.md), [History](HISTORY.md)). Under
  R5.1/R5.2, labels `play-bug` and `milestone-2` and issues
  [#1](https://github.com/ShemYu/ragnarok-online-study/issues/1) (Chapter 1
  story slice / custom map-server),
  [#2](https://github.com/ShemYu/ragnarok-online-study/issues/2) (world content
  and 82 resource gaps) and
  [#3](https://github.com/ShemYu/ragnarok-online-study/issues/3) (remaining
  Traditional Chinese and macOS input) are published on
  [GitHub Issues](https://github.com/ShemYu/ragnarok-online-study/issues), and
  the four pre-refocus planning boards (`TASKS.md`, `PROJECT_MAP.md`,
  `NEXT_ACTIONS.md`, `PHASES.md`) are archived into dated 2026-11-30 snapshots
  ([History](HISTORY.md#preserved-snapshots)). R1.3, R1.4 and R3.1 are also
  complete (`origin/main` updated; legacy tag published and legacy branches
  removed). The historical 4/14 parent checkpoints and 82 open resource gaps
  remain unchanged and are not percentages of playable content.

## Next actions

1. **R6 (milestone 1):** take an app backup, play, and file each bug on
   [GitHub Issues](https://github.com/ShemYu/ragnarok-online-study/issues)
   using the `play-bug` template.
2. **R7 (milestone 2, in parallel, [#1](https://github.com/ShemYu/ragnarok-online-study/issues/1)):**
   qualify isolated DB backup/restore, patched map-server startup and
   ordinary-item A/B checks using the verified local 0.3.2 binaries and images.
3. **Milestone 2 tracking:** work through
   [#2](https://github.com/ShemYu/ragnarok-online-study/issues/2) (world
   content / 82 resource gaps) and
   [#3](https://github.com/ShemYu/ragnarok-online-study/issues/3) (Traditional
   Chinese / macOS input); prune settled branches/worktrees under R8 once
   approved.

## Rules that still hold

- Keep game assets, installers, saves, credentials and raw evidence local.
  Publish source and redacted notes only. See
  [repository scope](../PUBLIC_REPOSITORY.md).
- Before changing the installed game or any save, take a named backup with the
  app's own backup feature. Git cannot restore game state.
- Keep the Mac's internet connected, as the user instructed.
- Never install the 0.3.2 story source against stock binaries, because it
  needs the native builtin. Keep the frozen 0.2.0 normal staging separate.
- Work on a task branch, fast-forward `main`/`origin/main` only on verified
  checkpoints, and never force-push.

## Earlier detail

The full 2026-11-05 status is preserved in
[HISTORY-2026-11-05-STATUS.md](HISTORY-2026-11-05-STATUS.md), and the
[resume checkpoint](reviews/2026-11-05-resume-checkpoint.md) has the exact
private evidence paths. That status covers the database qualification chain,
the private evidence paths and the runtime bindings. Use them when R7 needs
those details. Do not treat old process IDs or admissions as current.
