# Pipeline Rules

The portable CI/CD pipeline spine that `rasa.module.pipelines` installs at
`.claude/pipeline-rules.md`. It defines the pipeline **vocabulary**
(stages, gates, args, environments), the **`build/` folder structure**,
how a pipeline run works, and the gate model. Platform-agnostic — the same
structure works for Firebase Hosting, TestFlight, Azure Kubernetes, a bare
VPS, or anywhere else you ship code. **Read this file when running a
pipeline, wiring up a deploy, or auditing the build tree.**

This file is **Element-owned** — it refreshes on upgrade. It deliberately
does **not** decide the one thing that varies per project: **the actual
build / test / publish / deploy commands and the environment registry.**
Those are **project-owned** — they live in the seeded `build/` tree (the
`stages/*.sh`, `gates/*.sh`, `environments/<env>/*.sh` scripts) and in
`.claude/environments.json`. This Element ships the *structure and
vocabulary*; the project fills in the *actual scripts*. After setup,
deploys are dumb shell calls — no agent reasoning required at run time.

## The split that makes it portable

- **Element-owned (`content/`)** — the pipeline vocabulary, the `build/`
  folder structure, the run order, the gate model, and the three skills.
  Identical for every engineering project. Upgrades flow in.
- **Project-owned (`build/` + `.claude/environments.json`)** — the actual
  `stages/*.sh`, `gates/*.sh`, `environments/<env>/{env.sh,deploy.sh}`
  scripts and the environment registry. Seeded `skip-if-exists`; the
  project fills them; never overwritten on upgrade.

The single varying concern — *what each stage actually runs and where it
deploys* — lives in the project's `build/` scripts, the pipeline analogue
of the release module's release-gate.

## Soft cross-references (degrade gracefully)

This module stands alone, but plays well with its siblings when they are
mounted. Every cross-reference below is **soft** — a convention, not a
hard dependency. Do not turn one into a `requires.elements[]`:

- **`rasa.module.tests`** — `stages/30-test.sh` runs the tests module's
  suites when it is mounted (e.g. `tests/suites/pre-deploy.md`). When the
  tests module is absent, the stage runs a raw test command, or is a
  no-op. Nothing breaks.
- **`rasa.module.releases`** — `stages/50-deploy.sh` is the deploy command
  the releases module's `/release` invokes at ship time. A project that
  mounts both points its `release-gate.md` `DEPLOY_CMD` at
  `build/stages/50-deploy.sh --env prod`. When the releases module is
  absent, you run `/build --env prod` directly; the pipeline is complete
  on its own.
- **Audit ledger** — pipeline runs append to `build/deploy-log.md` always;
  if the project has a chronological audit ledger (`tasks/AUDIT.md` from
  the tasks module, or its own `AUDIT.md`), a deploy may also record
  there. Otherwise `deploy-log.md` is the sole record.

## Vocabulary

Borrowed from Azure DevOps but platform-agnostic. These four words are the
contract; the project's scripts fill them in.

- **Stages** — ordered phases of the pipeline (preflight, build, test,
  publish, deploy). Each stage is a script under `build/stages/`. Stages
  run in numeric order; any non-zero exit aborts the run.
- **Gates** — reusable check scripts under `build/gates/` (clean tree, tag
  matches version, user approval). Stages and environment deploys invoke
  gates as needed. A gate exits 0 to pass, non-zero to block.
- **Args** — parameters passed at trigger time. `--env` is **always
  required** — there is no default environment. Others: `--tag=<version>`,
  `--skip-tests`, `--skip-gates`, `--dry-run`.
- **Environment** — a named deploy target with its own config and deploy
  command, living in `build/environments/<name>/`. The name **must** be a
  key in `.claude/environments.json` (the environment registry — see
  below). Always required.

## Folder structure — `build/`

Every project that mounts this module gets the `build/` tree (seeded
once; project-owned thereafter):

```
build/
├── pipeline-config.toml          # project config (name, env list, project type)
├── stages/                       # ordered scripts; run in numeric order
│   ├── 10-preflight.sh           # invoke gates before doing anything
│   ├── 20-build.sh               # produce the deployable artifact
│   ├── 30-test.sh                # run the test suite (soft: tests module)
│   ├── 40-publish.sh             # push the artifact to its target
│   └── 50-deploy.sh              # delegates to environments/<env>/deploy.sh
├── gates/                        # reusable check scripts (project picks which)
│   ├── git-clean.sh              # refuse if working tree is dirty
│   └── tag-matches.sh            # refuse if HEAD is not on a matching tag
├── environments/                 # one folder per environment (names = environments.json)
│   ├── local/
│   │   ├── env.sh                # exports env vars for this environment
│   │   └── deploy.sh             # the actual deploy command
│   └── prod/
│       ├── env.sh
│       └── deploy.sh
└── deploy-log.md                 # appended every run (timestamp, env, who, result)
```

The seeded `stages/*.sh` and the `local` / `prod` environments are
**stubs** — each echoes "fill me in" and (where safe) exits 0. The project
replaces the bodies with real commands; the orchestration around them
(run order, arg parsing, gate invocation, logging) is what this module
guarantees.

> The stubs ship as `local` + `prod` examples. Copy `environments/prod/`
> to add `staging` or any other environment, and add the name to both
> `.claude/environments.json` and `pipeline-config.toml`.

## How a pipeline run works

The driving skill is **`/build --env <name>`** (this module's pipeline
driver). The run order is fixed; only the script bodies vary:

1. **Validate `--env=<name>`** and that `build/environments/<name>/`
   exists. Missing or absent → list available environments, exit non-zero.
   There is no default environment.
2. **Source `build/environments/<name>/env.sh`** — exports this
   environment's vars (target host, registry, behavior flags). Committed;
   keep secrets out (inject at runtime from a secret manager / CI).
3. **Run `build/stages/*.sh` in numeric order**, passing the env name as
   `$1`. Pipeline-wide vars (`ENVIRONMENT`, `DEPLOY_TAG`, `DEPLOY_USER`,
   `DEPLOY_TIMESTAMP`, and — if the environment registry declares them —
   `PUBLISH_TO` / `DEPLOY_TO`) are exported for every stage.
4. **The final `stages/50-deploy.sh` execs
   `environments/<env>/deploy.sh`** — the per-env deploy command.
5. **Append a row to `build/deploy-log.md`** (timestamp, env, user, tag,
   result, duration).

**Any non-zero exit aborts the pipeline.** Failure is honest — the run
stops at the failing stage and reports exactly which one and why.

### The stages

Each stage receives the environment name as `$1` and either does its job
and exits 0, does nothing and exits 0, or fails and exits non-zero.

- **`10-preflight.sh`** — checks before doing anything. Invokes gates
  (always `git-clean.sh`; `tag-matches.sh` for tag-released projects;
  `approval.sh` for prod). The stub wires the clean-tree gate and a prod
  approval case.
- **`20-build.sh`** — produce the artifact. Project-specific (e.g.
  `npm ci && npm run build`, `xcodebuild archive …`,
  `docker build -t "$IMAGE_NAME:$DEPLOY_TAG" .`, `python -m build`). The
  stub is a TODO that exits non-zero until filled (no build step? replace
  with `exit 0`).
- **`30-test.sh`** — run the test suite for this environment. **Soft
  reference to `rasa.module.tests`**: when that module is mounted, this
  stage runs a named suite (e.g. `tests/suites/pre-deploy.md`, `prod-gate`
  for prod); when it is absent, run a raw test command, or leave it a
  no-op (`exit 0`). `--skip-tests` skips it (never for prod). Failures
  abort.
- **`40-publish.sh`** — push the artifact to its registry / store.
  Project-specific (`docker push …`, `npm publish`, export `.ipa`). Often
  a no-op when deploy does both publish + deploy in one shot. Routes on
  `$PUBLISH_TO` when the registry declares one.
- **`50-deploy.sh`** — generic by design: `exec`s into
  `environments/<env>/deploy.sh`. Keep per-env logic in that file, not
  here. **Soft reference to `rasa.module.releases`**: this is the command
  `/release` invokes as its deploy step.

### The gates

Reusable check scripts under `build/gates/`. The module ships two stubs; a
project adds more as needed:

- **`git-clean.sh`** — exits 0 if the working tree is clean, non-zero
  otherwise (with the dirty-file list). Bypass `FORCE_DIRTY=1` (never for
  prod).
- **`tag-matches.sh`** — exits 0 if HEAD is on an annotated tag matching
  the project's version convention (default `v<MAJOR>.<MINOR>.<PATCH>`,
  optionally with a `-<shortsha>-<env>` build-stamp suffix). Override
  `TAG_REGEX` for other conventions.

Other gates a project might add: `approval.sh` (prompt for explicit
`yes` before prod), `db-backed-up.sh`, `tests-passing.sh`,
`staging-healthy.sh`, `change-window-open.sh`. Gates are the objectively-
checkable contract — a command that exits zero, never a feeling.

## The environment registry — `.claude/environments.json`

The single source of truth for **what environments exist**. Every
environment name used anywhere in the project — a `build/environments/`
folder, a `pipeline-config.toml` `[environments] list` entry, a version
string's `<env>` token — must be a key in it. Seeded `skip-if-exists`
(the project owns it after install), shipped with `local` + `prod`.

```json
{
  "default": "local",
  "environments": {
    "local": {
      "description": "Local development / emulator",
      "env_file": ".env",
      "publish_to": null,
      "deploy_to": null
    },
    "prod": {
      "description": "Production",
      "env_file": ".env.production",
      "publish_to": null,
      "deploy_to": null
    }
  }
}
```

Top-level fields:

| Field | Type | Description |
|---|---|---|
| `default` | string | Environment used when no `--env` and no current-env pointer is set. Must be a key in `environments`. |
| `environments` | object | Map of environment name → config. The keys are the canonical environment names. |

Each environment:

| Field | Type | Description |
|---|---|---|
| `description` | string | One line — what this environment is. |
| `env_file` | string | The dotenv profile this environment loads (`.env`, `.env.staging`, `.env.production`). |
| `publish_to` | string \| null | Name of the registry the build artifacts publish to (a cloud-stamp name), or `null`. |
| `deploy_to` | string \| null | Name of the compute target the deploy ships to (a cloud-stamp name), or `null`. |

The deploy driver reads `publish_to` / `deploy_to` and exports them as
`PUBLISH_TO` / `DEPLOY_TO`, so stage scripts route on the registry's
declared target instead of hard-coding it. An environment name appearing
anywhere that is *not* a registry key is **drift** — the project should
cross-check before a release (a future `environment validate` helper, or
a manual pass).

> **`.claude/environments.json` is project-owned.** If
> `rasa.module.releases` is mounted, the version-string `<env>` token and
> the deploy tag's `-<env>` suffix draw their environment names from this
> registry — keeping versioning and deploying on one set of names.

## `pipeline-config.toml`

Project-level configuration, seeded as a template under `build/`. Read by
the setup skill and (optionally) by stages that want declarative config
rather than env vars.

```toml
[project]
name = "myproject"
type = "web"                       # web / ios / container / library / mixed

[environments]
list = ["local", "prod"]           # must match .claude/environments.json keys
requires_approval = ["prod"]

[tests]
default_suite = "pre-deploy"       # soft: read by the tests module if mounted
prod_suite = "prod-gate"

[hooks]
post_deploy = ""                   # optional: e.g. scripts/notify-slack.sh
```

Not all fields are required. `/setup-deploy` walks through filling it in.

## Logging

Every run appends to `build/deploy-log.md` — the version-controlled record
of what shipped, where, and when:

```markdown
| Timestamp | Env | User | Tag | Result | Duration | Notes |
|---|---|---|---|---|---|---|
| 2026-06-24 14:32 UTC | local | chazz | v1.2.0-9f3a1c7-local | ✓ | 47s | |
| 2026-06-24 18:00 UTC | prod  | chazz | v1.2.0-9f3a1c7-prod  | ✓ | 1m12s | Approved by chazz |
```

The log is the pipeline's *chronological* record;
`build/environments/<env>/deploy.sh` is the *how*. Complementary, not
redundant.

---

**See also:** `content/README.md` (the install map), the `/build`,
`/setup-deploy`, and `/pipeline` skills, and — when mounted —
`rasa.module.tests` (suites the test stage runs) and
`rasa.module.releases` (the release that wraps the deploy).
