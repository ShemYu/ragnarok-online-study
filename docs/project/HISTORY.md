# Completed work and historical records

Archived: 2026-10-25 JST, from coordination checkpoint `348ea6c`.
The user requested a clean unfinished-work view before commit/push. No game
state, source implementation, task acceptance or scope changes in this cleanup.

## Completed task records

The old board contains 157 rows. The active board retains 37 unfinished rows
(23 `in_progress`, 14 `planned`). The other 120 records leave the active queue:

| Original disposition | Records | Meaning retained |
| --- | ---: | --- |
| `accepted` | 1 | T00 documentation baseline explicitly accepted |
| `ready_for_user` | 89 | Scoped verification complete at 2026-10-25; closed as superseded on 2026-11-30 under refocus R4.1 |
| `self_verified` | 30 | Root verified the stated source/research/tool scope; later integration may remain open |

The parent ledger remains 4/14 qualified checkpoints: T00 accepted and
T01–T03 ready for user review. T04–T07 and T10 remain unfinished; T08/T09/T11–T13
are planned, with T11 deferred to the later phase. These counts do not measure
full-game content, translation or engineering effort.

## Latest completed maintenance

T00.001 documentation cleanup is `self_verified` for the source/documentation
scope: independent Claude/Grok reviews and Root's conservation, snapshot and
link checks. [Review, corrections and publication checks](reviews/2026-10-25-T00.001.md)
and [frozen brief](tasks/T00.001.md) record the process. This is an additional
maintenance record; the157/37/120counts above refer to the original ledger.
No game task or pending user acceptance is closed by this cleanup.

T00.002 conservative source lint/CI maintenance is `self_verified` within its
documented source/model scope. Root preserves the byte-pinned materializer,
removes two unused test imports and expands safe checks. See its
[review and model-comparison limits](reviews/2026-10-25-T00.002.md) and
[frozen brief](tasks/T00.002.md). The user subsequently authorizes archiving
the legacy projects; that removal is a separate T00.003 checkpoint.

T00.003 is `self_verified` for source/tooling. It retires 108 legacy Godot/Character Lab source/report files from the
active tree under the user's explicit instruction, preserving their complete
snapshot at tag `archive/legacy-prototypes-2026-10-25`. See
[archive verification, limitations and recovery](reviews/2026-10-25-T00.003.md)
and [frozen removal brief](tasks/T00.003.md). Renewal source and unfinished
game gates are preserved; no game task is accepted by this maintenance.

T00.004 records the user's 2026-10-28 feature commit/push and local-main merge
authorization. The source is fast-forwarded without conflicts; `origin/main`
stays unchanged. [Verification and rollback](reviews/2026-10-28-T00.004.md)
preserve the branch boundary and paused game scope.

T00.005 is `self_verified` for expert inspection/design and its scoped fresh
checks. The [audit findings and actual provider comparison](reviews/2026-10-29-T00.005.md)
lead to [seven planned next tasks](HISTORY-2026-11-30-NEXT_ACTIONS.md), a new total of 44 open
rows, safe documentation commands and an explicit 0.2.0-only runbook banner.
All original 37 unfinished IDs/statuses/dependencies survive. No game gate is
closed and no installed files, saves or gameplay change in this inspection.

T06.005.001 is `self_verified` for provisional metadata/tooling on 2026-11-04.
Root verifies both final candidates, reconciles all 82 descriptor tuples,
selects Claude's generator and checks the integrated result. See
[selection, checks, limits and rollback](reviews/2026-11-04-T06.005.001-root.md).
The active board now has 43 unfinished rows. This completes one of the seven
audit tasks; T06/T07, all 82 functional gaps and the 4/14 parent ledger stay
open/unchanged. Both settled coverage terminals are released with output archived.

T00.006 is `self_verified` for safe runner/classification scope on 2026-11-04.
Root verifies both candidates, selects Claude's repaired lifecycle and checks
the integrated runner. Authored mutation, external runner signals, real-suite
signals and evidence faults pass with preservation. The complete private suite
still exits 1 (48/56, eight historical admission failures); no pin is weakened.
See [selection, exact checks and limits](reviews/2026-11-04-T00.006-root.md).
The active board now has 42 unfinished rows; two of seven audit tasks are
self-verified. Both settled T00 terminals are released. Full game gates remain.

T10.010.003 is `self_verified` for reproducible source preparation and executable
recipe implementation on 2026-11-04. Root selects repaired Claude over Grok's
non-executable planner; fresh reconstruction, all nine pins, 20 preparation/
45 recipe tests, 133 host cases and nine fault mutants pass. See
[selection, controls, integration and remaining real-runtime gates](reviews/2026-11-04-T10.010.003-root.md).
The active board has 41 unfinished rows; three of seven audit tasks are
self-verified. All six initial supplier terminals are released. The real
Linux build, item regressions and release/game acceptance remain open.

## 2026-11-30 refocus decisions: R4.1 queue closure and R5.2 board archival

- **R4.1 decision (2026-11-30 JST, owner-approved Option 2):** All 89
  historical `ready_for_user` records in
  [HISTORY-2026-10-25-TASKS.md](HISTORY-2026-10-25-TASKS.md) (reconciled by
  area in [R4.1-READY-FOR-USER-DIGEST.md](R4.1-READY-FOR-USER-DIGEST.md):
  T01: 1, T02: 1, T03: 1, T04: 2, T05: 12, T06: 20, T07: 50, T10: 2; 0 named
  exceptions) are **closed as superseded by the
  [2026-11-26 refocus plan](REFOCUS-2026-11-26.md)**. Zero unreviewed
  `ready_for_user` rows remain. This is administrative closure of the
  pre-refocus review queue; all existing evidence, dated reviews and immutable
  history snapshots remain untouched, and no full-game coverage or open runtime
  gate is claimed passed.
- **R5.2 board archival (2026-11-30 JST):** The four pre-refocus planning
  boards (`TASKS.md`, `PROJECT_MAP.md`, `NEXT_ACTIONS.md`, `PHASES.md`) are
  archived into dated `HISTORY-2026-11-30-*.md` snapshots below. Active
  planning documents are now `AGENTS.md`, `README.md`, `ROADMAP.md`,
  `GOAL.md`, `STATUS.md`, `WORKFLOW.md` and `REFOCUS-2026-11-26.md`, with task
  tracking moved to
  [GitHub Issues](https://github.com/ShemYu/ragnarok-online-study/issues)
  (milestone 2 issues
  [#1](https://github.com/ShemYu/ragnarok-online-study/issues/1),
  [#2](https://github.com/ShemYu/ragnarok-online-study/issues/2) and
  [#3](https://github.com/ShemYu/ragnarok-online-study/issues/3) published on
  2026-11-30 under [R5.1](R5.1-ISSUE-DRAFTS.md)).

## Preserved snapshots

- [Original task ledger and acceptance contracts (2026-10-25)](HISTORY-2026-10-25-TASKS.md):
  all 157 original task rows and evidence links, including finished source tasks.
- [Detailed verification/progress history (2026-10-25)](HISTORY-2026-10-25-STATUS.md):
  previous runtime checks, failures, repairs, backups and dated decisions.
- [Earlier ASCII supervision maps and model results (2026-10-25)](HISTORY-2026-10-25-PROJECT_MAP.md).
- [Status snapshot before noarch repair (2026-11-04)](HISTORY-2026-11-04-STATUS.md).
- [Status snapshot before the 2026-11-26 refocus (2026-11-05)](HISTORY-2026-11-05-STATUS.md):
  verbatim pause checkpoint from `da6dae2`.
- [Retired unfinished task board (2026-11-30)](HISTORY-2026-11-30-TASKS.md):
  41 open pre-refocus rows and parent acceptance contracts archived under R5.2.
- [Retired ASCII project map (2026-11-30)](HISTORY-2026-11-30-PROJECT_MAP.md):
  milestone 2 dependency flow archived under R5.2.
- [Retired expert re-audit next actions (2026-11-30)](HISTORY-2026-11-30-NEXT_ACTIONS.md):
  seven-task audit contracts archived under R5.2.
- [Retired supervisory phases (2026-11-30)](HISTORY-2026-11-30-PHASES.md):
  P0–P4 gate table archived under R5.2.

Each snapshot records its source commit and (where archived for board cleanup)
original full-file hash/size. Relative links within the newly archived
`HISTORY-2026-11-30-*.md` boards remain valid in the same directory; older
immutable snapshots (`HISTORY-2026-10-25-*.md`, `HISTORY-2026-11-04-STATUS.md`
and `HISTORY-2026-11-05-STATUS.md`) are preserved verbatim and still reference
the pre-refocus board names now archived as `HISTORY-2026-11-30-*.md`.
Historical instructions and worker states are snapshots, not current actions.
Dated reviews, frozen briefs/profiles and all source commits are preserved.

Use [Status](STATUS.md), the [refocus plan](REFOCUS-2026-11-26.md) and
[GitHub Issues](https://github.com/ShemYu/ragnarok-online-study/issues) for
current work. Preserve current saves and local app backups; public source
publication does not include them.
