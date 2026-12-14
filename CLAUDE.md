# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`open-factory`, a Hermes Agent v1.0.3 plugin that validates and runs software factories written to the
Open Factory Spec v0.1. This repository (`smadam813/hermes-open-factory`) is the plugin alone. It is
developed, tested and run inside `smadam813/hermes-rig`, which checks it out as a git submodule at
`plugin/open-factory`.

This file is the plugin's developer guide. In a rig checkout the rig's own `CLAUDE.md` (two folders
up) is loaded as well; it covers the stack, the end-to-end scripts, the rig's config and the standing
constraints (local inference only, secrets, the pinned image). These also live in the rig, not here:

- `README.md`: the user guide for every `hermes factory` command. A change a user can see needs a
  change there too, as a second pull request after the plugin's.
- `docs/superpowers/specs/2026-12-13-open-factory-hermes-plugin-design.md`: the design. "rule N" in a
  comment is an execution rule in its section 8.
- `docs/rig-findings.md`: how Hermes v1.0.3 was actually seen to behave. "finding N" in a comment is
  a numbered section. Check it before assuming how Hermes behaves.
- `factories/`: the example factories and the base template the unit tests read.

"SPEC §N" in a comment is the Open Factory Spec itself.

## Commands

There is no host Python environment, linter or build step. Python runs inside the Hermes image
(3.14). Compose finds the rig's `compose.yaml` from this folder, so these work here as well as from
the rig's root:

```bash
docker compose --profile tests run --rm tests                       # all unit tests (no network, no stack)
docker compose --profile tests run --rm tests -p 'test_engine.py'   # one test file
docker compose --profile tests run --rm tests -k test_store         # tests whose name matches

docker compose exec -u hermes hermes hermes factory validate /factories/examples-0.1/blueprint-linear
docker compose restart hermes                                       # before judging hooks, tools or the dispatch tick
```

- The `tests` service's entrypoint is already `unittest discover`, so anything after `tests` is a
  `unittest` option. It mounts the checkout it is run from.
- A new `hermes factory …` process sees an edit at once (the folder is mounted read-only into the
  container). The gateway and the worker profiles are long-running, hence the restart. Every checkout
  of the rig shares one set of containers, so check which one the stack mounts before trusting it:
  `docker inspect factory-hermes-1 --format '{{range .Mounts}}{{.Source}} {{end}}'`.
- Outside the rig, the tests run with any Python that has `jsonschema`, `referencing` and
  `ruamel.yaml` (`python -m unittest discover -s tests -t .`), but the tests that read the rig's
  factories fail: `FACTORY_EXAMPLES` and `FACTORY_EXAMPLES_V1ALPHA1` must point at the rig's
  `factories/examples-0.1` and `factories/examples`, and `test_template.py` reads
  `factories/templates/base` beside them.
- The rig's `rig/checks/03-hooks.sh` and `09-tool-context.sh` edit `__init__.py` here and restore it
  with `git checkout`, which throws away uncommitted changes to that file.

### Committing

A submodule checkout starts on a detached HEAD: `git switch -c <branch>` before committing, and open
the pull request on `hermes-open-factory`. After it merges, the rig moves its submodule to the new
commit in a commit of its own.

## Architecture

A factory goes through three steps, each building on the one before.

**Validate** (`validate.validate_path` runs them in order): `loader` reads the tree and never follows
symlinks; `schema` checks each file against the vendored JSON Schemas; `invariants` applies the
spec's cross-file rules; `blueprint` parses the stage graph; `resolve` works out inheritance (the
effective settings of each worker, automation and scorer); `support` sorts everything into what this
runtime honours, accepts without enforcing, or refuses.
Every check returns `Finding`s (`findings.py`), and the severity is the report group: `error` =
Refused, `warning` = Not enforced, `info` = Honoured. These modules report malformed input as
findings and do not raise; the one exception is `loader.NotAFactory`.

**Apply** (`compile.py`): one Hermes profile per worker (`of-<factory>-<worker>`), one board
(`of-<factory>`), a compiled copy of the factory under the plugin home, a clone of each repository
marked `github: true` in settings (`github.py` asks GitHub about it) and a scratch git repository for
every other, and one Hermes cron job per schedule trigger (`automations.py`). Runs read the compiled
copy, never the source folder.

**Run** (`runtime.py`, class `Runtime`): the Hermes Kanban board is the scheduler, and the plugin's
SQLite store (`store.py`, `runs.db` in the plugin home) is the truth about where a run is.

- `engine.py` is the blueprint state machine and is pure: no I/O, store or board. A run's position
  is a stack of `Frame`s, one per nested scope, saved as JSON in `runs.frames`. `initial`, `choose`
  and `finish_work` each return a `Step` saying who acts next.
- The store's rows: a `run` has `assignments` (one per board task: kind `work`, `route`, `single` or
  `spawn`), `visits` (one per time a stage is entered), `gates`, `events`, and after the work
  `scores` and `publishes`.
- An assignment becomes a board task in `Runtime.materialize`, once the task it waits for is done.
  The task's idempotency key is `of:<run>:<assignment>`.
- Workers move a run with four tools (`tools.py`: `factory_status`, `factory_advance`,
  `factory_gate`, `factory_spawn`), thin handlers over `Runtime`. The handler learns who is calling
  from `HERMES_KANBAN_TASK` and `HERMES_PROFILE` in the environment. Every tool goes through
  `Runtime._tool`, which runs the shared checks (`_check`) and the tool's own work in one
  transaction and returns what the board must still be told. `prompts.py` holds every piece of text
  a worker reads, tool rejections included.
- **Store first, board second.** A change is committed to the store, then the board is told. A crash
  between the two is repaired by `Runtime.reconcile`. Code that touches both must keep that order
  and be safe to repeat.
- Board hooks (`hooks.py`: task completed, task blocked, dispatch tick) fire in whichever process
  commits the board change: the root gateway, a worker profile's gateway, or the plugin's own
  `hermes kanban` subprocess. So the store is one file written by several processes: every write
  goes through `store.tx()` (`BEGIN IMMEDIATE`), reads that must not wait use `store.read()`, and no
  `hermes`, `git` or `gh` call happens inside a transaction.
- The dispatch tick starts two background threads, each guarded across processes by a lock file in
  the plugin home: `reconcile` (at most once a minute) and a scoring pass when a score is due.
- Hook callbacks and tool handlers never raise; failures go to `plugin.log` in the plugin home
  (`runtime.log_exception`), and a tool answers `{"result": "rejected", …}` instead.
- When a run finishes, `publish.py` pushes its branch and opens one pull request per GitHub
  repository, tracked in `publishes`; `scorers.py` and `judge.py` score the work afterwards.
  Neither holds up a run, and `reconcile` retries a publish that a crash left pending.

`__init__.py` is the Hermes entry point: it registers the CLI (`cli.py`), the `/factory` chat
command, the tools, the hooks and a system-prompt section shown only to a task that belongs to a run.

## Conventions the code depends on

- **Two import forms in every module.** Hermes imports the plugin as a package; the tests import the
  modules flat (`tests/__init__.py` puts this folder on `sys.path`). Each module therefore has
  `try: from .x import y` / `except ImportError: from x import y`. A new import goes in both
  branches. `compile.py` shadows a builtin, so it is imported as `compiler`.
- **One module per outside command.** `board.py` is the only module that runs `hermes` (kanban,
  profile, cron), `repos.py` the only one that runs `git`, `github.py` the only one that runs `gh`.
  `judge.py` makes the one HTTP call, to the model.
- **Tests never run the real commands or reach the network.** `tests/helpers.py` has the fakes
  (`FakeBoard`, `FakeGitHub`) and the fixtures: `make_tree` writes a small factory, `apply_tree`
  applies one into temporary folders, `run_cli` drives `hermes factory …` without Hermes. `cli.py`
  exposes `BOARD_FACTORY`, `GITHUB_FACTORY` and `JUDGE` for tests to replace, and `Runtime` takes its
  clock (`now`) and has a replaceable `rng`. Git is the exception: tests use real local repositories.
- **Dependencies:** the standard library, `jsonschema`, `referencing` and `ruamel.yaml` only (all
  already in the Hermes image). No `import yaml`, no Hermes private modules, no reading Hermes's own
  database or files.
- **Paths** come from `paths.py`, which honours `OPEN_FACTORY_HOME` and `OPEN_FACTORY_HERMES_ROOT`;
  tests point these at temporary folders with `helpers.plugin_env`. Do not hardcode `/opt/data`.
- **Store schema changes** are a new `(version, statements)` entry appended to `SCHEMAS` in
  `store.py`; an existing `runs.db` is upgraded in place on open.
- **The version** lives in `cli.py` (`VERSION`), `plugin.yaml`, this repository's `README.md` and the
  rig's `rig/checks/05-cron-script.sh`. Change them together.
- **The GitHub token** is found through `github.token()`, never by reading `GH_TOKEN` directly, and
  `github.redact` strips it from any text that is logged or shown.
- `schemas/` is copied unmodified from the spec (`schemas/SOURCE.md` names the commit). Do not edit it.
- No hardcoded repository, organisation, worker or stage names in plugin code.
