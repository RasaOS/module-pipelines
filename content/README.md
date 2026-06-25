# `rasa.module.pipelines` — content

This is what the module ships. It is the portable CI/CD pipeline
capability distilled from `rasa.domain.code`, with the one thing that
varies per project — *the actual build / test / publish / deploy commands
and the environment registry* — pulled out into a project-owned `build/`
tree and `.claude/environments.json`.

## What installs where

| Source | Installs to | Policy | Owner |
|---|---|---|---|
| `content/pipeline-rules.md` | `.claude/pipeline-rules.md` | file-replace | Element (refreshed on upgrade) |
| `content/skills/{build,setup-deploy,pipeline}/` | `.claude/skills/` | directory-mirror | Element |
| `content/README.md` | `content/README.md` | opt-in | Element (fork-time doc; not installed) |
| `seed/build/pipeline-config.toml.template` | `build/pipeline-config.toml` | skip-if-exists | **Project** |
| `seed/build/stages/*.sh.template` | `build/stages/*.sh` | skip-if-exists | **Project** (you fill them) |
| `seed/build/gates/*.sh.template` | `build/gates/*.sh` | skip-if-exists | Project |
| `seed/build/environments/{local,prod}/{env.sh,deploy.sh}.template` | `build/environments/<env>/*.sh` | skip-if-exists | **Project** (you fill them) |
| `seed/environments.json.template` | `.claude/environments.json` | skip-if-exists | Project |
| `seed/rasa.lock.json.template` | `.claude/rasa.lock.json` | init-only-with-sha | Project |

## The split that makes it portable

- **Element-owned (`content/`)** — the pipeline vocabulary (stages, gates,
  args, environments), the `build/` folder structure spec, the run order,
  the gate model, and the three skills. Identical for every engineering
  project. Upgrades flow in.
- **Project-owned (`seed/` → `build/` + `.claude/environments.json`)** —
  the actual `stages/*.sh`, `gates/*.sh`,
  `environments/<env>/{env.sh,deploy.sh}` scripts, `pipeline-config.toml`,
  and the environment registry. The project fills the stubs; never
  overwritten on upgrade.

The single varying concern — *what each stage runs and where it deploys* —
lives in the project's `build/` scripts, the pipeline analogue of the
release module's release-gate.

> **Why the seed `build/` files are registered individually.** `bin/init`
> installs seed entries file-by-file (it does not directory-mirror the
> seed section), so every concrete `build/` file that must land is its own
> `seed.files[]` entry with `skip-if-exists`. The `content/skills/`
> directory, being Element-owned, uses `directory-mirror`.

## Soft cross-references (siblings, not dependencies)

Every cross-module reference is a convention that degrades gracefully — no
hard `requires.elements[]`:

- **`rasa.module.tests`** — `build/stages/30-test.sh` runs the tests
  module's suites when it is mounted; a raw test command (or a no-op)
  otherwise.
- **`rasa.module.releases`** — `build/stages/50-deploy.sh` is the command
  the releases module's `/release` invokes as its deploy step. A project
  that mounts both points its `release-gate.md` `DEPLOY_CMD` at
  `bash build/stages/50-deploy.sh --env prod`.

When neither sibling is mounted, the pipeline is complete on its own — it
runs stages, gates, environments, and logs without them.

## Mounting into a parent

`rasa.module.pipelines` is a `module` (canon Spec §6): a focused
capability mountable into a parent `domain` or `orchestrator`. A parent
opts in via its own `rasa.json`:

```json
"requires": {
  "elements": [
    { "name": "rasa.module.pipelines", "version": ">=0.1.0" }
  ]
}
```

The kernel resolver pulls it in dependency order; `bin/init` installs its
`content/` + `seed/` per the table above.

## Skills

- **`/build --env <name>`** — run the pipeline for an environment:
  validate the env, source it, run `build/stages/*.sh` in numeric order,
  invoke gates, hard-stop on the first failure, log the run. The driver.
- **`/setup-deploy`** — scaffold + fill the `build/` tree and environments
  for a project: detect type, ask what it can't infer, write concrete
  bash. Never auto-commits.
- **`/pipeline`** — read + render the pipeline (stages configured vs.
  stub, gates, environments, last run). Read-only viewer.

## See also

- `content/pipeline-rules.md` — the pipeline spine (the contract).
- `~/rAI/rasa-os/elements/module-releases/` — the sibling module; same
  shape, release lifecycle.
- `~/rAI/rasa-os/elements/domain-code/` — the engineering domain this was
  distilled from (keeps its own inline pipeline content).
- Canon Spec §6 — the `module` kind definition.
