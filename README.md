# open-factory

A [Hermes Agent](https://github.com/NousResearch/hermes-agent) plugin that validates and runs
software factories written to the [Open Factory Spec](https://github.com/warpdotdev/open-factory-spec)
v0.1. A factory is a folder of YAML and Markdown: workers, a blueprint of stages, automations and
scorers. This plugin turns it into Hermes worker profiles and a Kanban board, then drives runs
through the blueprint.

Version 0.5.1, built for Hermes Agent v1.0.3.

## Where it is developed

This repository is the plugin alone. It is developed, tested and run inside
[hermes-rig](https://github.com/smadam813/hermes-rig), which includes it as a git submodule at
`plugin/open-factory`. The **developer guide** (architecture, conventions and how to change the
plugin) is `CLAUDE.md` here. Everything around the plugin lives in hermes-rig:

- the **user guide** for every `hermes factory` command (hermes-rig's `README.md`);
- the **designs** the code refers to (`docs/superpowers/specs/`), and what Hermes v1.0.3 was
  actually seen to do (`docs/rig-findings.md`);
- the example factories, the base template for generated factories, the end-to-end scripts, and
  the Docker Compose stack that runs it all on a local model.

A change here is merged first, then hermes-rig moves its submodule to the new commit.

## What it does

A factory goes through three steps, each building on the one before.

1. **Validate** (`hermes factory validate <dir>`): reads the tree without following symlinks,
   checks every file against the spec's JSON Schemas, applies the spec's cross-file rules, parses
   the blueprint, works out inheritance, and reports each feature as honoured, accepted but not
   enforced, or refused.
2. **Apply** (`hermes factory apply <dir>`): one Hermes profile per worker
   (`of-<factory>-<worker>`), one board (`of-<factory>`), a compiled copy of the factory, a clone
   of each GitHub repository named in settings (a scratch git repository for any other), and one
   Hermes cron job per schedule automation.
3. **Run** (`hermes factory run <factory> "<request>"`): the Kanban board schedules the work, and
   the plugin's SQLite store records where each run is. Workers move a run with five tools
   (`factory_status`, `factory_advance`, `factory_gate`, `factory_spawn`, plus `factory_ping`).
   When a run finishes, its branch is pushed and a pull request opened on each GitHub repository.

Other commands: `list`, `status`, `answer` (a run's open gate), `resume`, `cancel`, `publish`
(retry a run's pull requests), `scores`, `score`, `remove` and `version`. `hermes factory --help`
lists them all.

## Requirements

- Hermes Agent v1.0.3, with this folder installed as the plugin `open-factory` (hermes-rig mounts
  it read-only at `/opt/data/plugins/open-factory`).
- The Python that runs Hermes (3.14 in the v1.0.3 image), with `jsonschema`, `referencing` and
  `ruamel.yaml`. All three are already in the Hermes image; the plugin needs nothing else.
- `git`, and `gh` logged in for repositories marked `github: true` in settings.

## Settings and data

| | Default | Override |
|---|---|---|
| Plugin home: settings, run store, compiled factories, log | `/opt/data/open-factory` | `OPEN_FACTORY_HOME` |
| Settings file | `<home>/settings.yaml` | |
| Run store | `<home>/runs.db` | |
| Hermes root | the plugin home's parent | `OPEN_FACTORY_HERMES_ROOT` |

The settings name the repositories factories work on (`github: true` for real GitHub ones) and
map model names in factories to the models Hermes actually serves (`model_map`). hermes-rig's
`rig/config/open-factory.yaml` is a working example.

## Layout

Flat modules, with the tests beside them.

| Module | Role |
|---|---|
| `__init__.py` | Hermes entry point: registers the CLI, the `/factory` chat command, the tools and the hooks |
| `cli.py` | `hermes factory …`: argument parsing and dispatch |
| `loader.py`, `schema.py`, `invariants.py`, `blueprint.py`, `resolve.py`, `support.py`, `validate.py` | Validate |
| `findings.py` | The `Finding` every check returns |
| `compile.py`, `automations.py` | Apply |
| `runtime.py`, `engine.py`, `store.py`, `hooks.py`, `tools.py`, `prompts.py` | Run |
| `publish.py` | Push a finished run's branch and open its pull request |
| `scorers.py`, `judge.py` | Score finished work in a background pass |
| `board.py`, `repos.py`, `github.py` | The only modules that run `hermes`, `git` and `gh` |
| `paths.py` | Where everything lives |
| `schemas/` | The spec's JSON Schemas, copied unmodified (source in `schemas/SOURCE.md`) |
| `tests/` | Unit tests |

## Tests

The unit tests need neither Hermes nor a model: outside commands are replaced by fakes, and no
test reaches the network. Some tests read hermes-rig's example factories and base template, so
they run from hermes-rig:

```bash
docker compose --profile tests run --rm tests                      # all of them
docker compose --profile tests run --rm tests -p 'test_engine.py'  # one file
```

Inside the hermes-rig container, where `/factories` is mounted, they also run from this folder:

```bash
/opt/hermes/.venv/bin/python -m unittest discover -s tests -t .
```

## Conventions

The full list is in `CLAUDE.md`. The ones a change most often trips over:

- Every module imports both ways (`from .x import y`, and plain `from x import y` for the tests).
- Only `board.py` runs `hermes`, only `repos.py` runs `git`, only `github.py` runs `gh`.
- Store first, board second: commit to the run store, then tell the board, and keep that order safe
  to repeat.
- The version lives in `cli.py`, `plugin.yaml`, the top of this file and hermes-rig's
  `rig/checks/05-cron-script.sh`; change them together.

## Licence

MIT; see `LICENSE`. The JSON Schemas in `schemas/` keep their own MIT licence, from the Open
Factory Spec repository (`schemas/SOURCE.md`).
