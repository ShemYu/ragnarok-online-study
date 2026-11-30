# Ragnarok Online Study — Renewal solo play

The goal is the **Modern / Renewal RO game** for personal play on this Mac. The
user decided on 2026-11-26 to reach it in two milestones:

1. **Play what exists.** Ragnarok Offline v1.6.3 in Renewal mode, with the
   content its rAthena server already implements and the installed Chinese
   overlays. Fix what breaks during play.
2. **Fill the gaps.** Add the missing story chains, resolve the 82 open
   resource gaps and finish Traditional Chinese throughout, toward the full
   game in [Goal](docs/project/GOAL.md).

Party-only activities are a later phase. The legacy Godot and Character Lab
lines are pruned to archive tags.

**Start at [current status](docs/project/STATUS.md)** and the
[refocus plan](docs/project/REFOCUS-2026-11-26.md), which lists each step with
its expected result. Agents should read [AGENTS.md](AGENTS.md) first.

| Planning document | Purpose |
| --- | --- |
| [Current status](docs/project/STATUS.md) | Active milestone state, next actions and rules |
| [Refocus plan](docs/project/REFOCUS-2026-11-26.md) | Current order of work, expected results and progress log |
| [Goal and feasibility](docs/project/GOAL.md) | Decisions, known facts, uncertainties, candidate sources and initial estimates |
| [GitHub Issues](https://github.com/ShemYu/ragnarok-online-study/issues) | Milestone 1 play bugs (`play-bug`) and milestone 2 tasks (`milestone-2`) |
| [Completed work and history](docs/project/HISTORY.md) | Recorded decisions, verification evidence and archived pre-refocus boards |
| [Workflow and Git control](docs/project/WORKFLOW.md) | Stateless handoff, second opinions for risky changes, branches and rollback |
| [Roadmap](ROADMAP.md) | Active direction and deferred historical work |

## Repository scope

The active tree contains Renewal integration tools, authored tests and project
records. Game assets, the local app, saves, credentials and raw runtime evidence
stay outside Git. A fresh source checkout can run the checks below; it does not
install or launch the game. See [publication scope](docs/PUBLIC_REPOSITORY.md)
and [Renewal tools](tools/renewal/README.md).

## Source-only checks

With Node.js 22+ and Python 3.9+:

```sh
python3 tools/check_public_tree.py
python3 tools/check_source.py
uvx --from ruff==0.16.9 ruff check --config ruff.toml --no-cache tools tests
node --test tests/renewal/quest_text_projection.test.mjs tests/renewal/quest_registration_tail.test.mjs
python3 -I -B tools/renewal/test_chapter1_entry.py
python3 -I -B -W error tools/renewal/release_compatibility/test_release_gate.py
```

The lint command uses `uvx` to run the pinned tool in isolation; an existing
Ruff 0.16.9 installation can run the same arguments directly. CI installs that
version with pip. Lint checks Python errors and unused code; it does not format
files. One documented F401 exception preserves the exact bytes of a materializer
pinned by local replay tooling. Syntax checks parse every tracked Python and
JavaScript file without executing its source. Stage new source files to include
them in this inventory.

CI runs these checks using authored source/model fixtures. Do not replace the
explicit test list with broad discovery: some other suites automatically read
private `.tools` inputs when present. Native tests, browser/gameplay checks
and visual measurements remain separate; a green CI result does not establish
runtime or full-content acceptance. See the [test classification](docs/project/TEST_CLASSIFICATION.md)
for every tracked test entry point. Mutation suites run only through
`tools/renewal/run_isolated_suite.mjs`, which needs an explicit private `--corpus`.

## Retired and pruned prototypes

The user retired the Godot prototype and browser Character Lab on 2026-10-25,
and pruned the style-consistent character workflow on 2026-11-26. Their code,
launchers, tests and reports are not in the active branch. They are preserved
under Git tags
[`archive/legacy-prototypes-2026-10-25`](https://github.com/ShemYu/ragnarok-online-study/tree/archive/legacy-prototypes-2026-10-25)
and `archive/character-workflow-2026-10-04`. The
[archive record](docs/project/reviews/2026-10-25-T00.003.md) gives the exact
boundary of the first tag, and the [roadmap](ROADMAP.md#retired-and-pruned-work)
describes both. Existing ignored assets are not deleted.

To inspect the old source without changing this checkout:

```sh
git fetch origin tag archive/legacy-prototypes-2026-10-25
git show archive/legacy-prototypes-2026-10-25:README.md
```

The tags contain source only, with no private assets or saves.
