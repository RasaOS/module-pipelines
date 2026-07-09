# CHANGELOG — `rasa.module.pipelines`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.3 — 2026-07-09

### Element identity layer (canon SA-025)

- Added `rasa.identity` ("the RasaOS module for pipelines"); `bin/init` generates `.claude/rasa-identity.md` from it every install + stamps project-owned `.claude/rasa-deployment.md`; ships `/whoami`; CLAUDE.md "Who you are" header.

## 0.1.2 — 2026-07-09

### Added generic `/sync` + `/promote` + `/kit`-aware `bin/init` (canon SA-024)

- `bin/init` now clones the Element source into `<project>/kit/<element>/`; `/sync` smart-pulls upstream, `/promote` smart-pushes local edits back upstream (both directory-mirror → installed into consumers).

## 0.1.1 — 2026-07-09

### `parent_kind` → `[domain, tenant]` (canon SA-023)

- The `orchestrator` kind was folded into `tenant`; this module now mounts into a tenant or a domain (`requires.parent_kind: ["domain", "tenant"]`, was `["domain", "orchestrator"]`).

## 0.1.0 — 2026-06-24 — INITIAL

**Engineering-scoped CI/CD pipeline module — one of four (releases,
pipelines, tests, jobs) distilled together from `rasa.domain.code`.** A
portable pipeline-management capability reshaped to mount into any parent
domain or orchestrator. Sibling to `rasa.module.releases`.

### What it is

- **Kind:** `module` (canon Spec §6) — opt-in, mountable into a parent
  `domain` or `orchestrator` via the parent's `requires.elements[]`.
  `requires.parent_kind: [domain, orchestrator]`.
- **Contract:** Element Contract v1.3.0. `bin/check-manifest` GREEN;
  conforms to `RasaOS/schema` v0.1.0.

### Distilled from `rasa.domain.code`

The portable pipeline core that travels:

- **Vocabulary** — stages / gates / args / environments (borrowed from
  Azure DevOps, platform-agnostic). `--env` always required, no default.
- **`build/` folder structure** — ordered `stages/` (10-preflight,
  20-build, 30-test, 40-publish, 50-deploy), reusable `gates/`,
  per-environment `environments/<env>/{env.sh,deploy.sh}`,
  `pipeline-config.toml`, `deploy-log.md`.
- **Run order** — validate env → source env → stages in numeric order
  (passing the env name as `$1`) → `50-deploy` execs the env's `deploy.sh`
  → log the run. Any non-zero exit aborts.
- **Gate model** — objectively-checkable blockers (`git-clean`,
  `tag-matches`, approval); a non-zero gate aborts the stage.
- **Environment registry** — `.claude/environments.json` as the single
  source of truth for what environments exist; every environment name used
  anywhere must be a key in it.
- **Skills** — `/build` (run the pipeline for an `--env`, the driver),
  `/setup-deploy` (scaffold + fill the `build/` tree), `/pipeline`
  (read+render stages/gates/environments/last-run — net-new viewer
  paralleling the releases module's `/releases`).

### The adapter seam (Element-owned structure / project-owned scripts)

Per the user's "engineering-scoped + seams" decision, the module keeps
engineering vocabulary but delegates the one genuinely per-project concern
to a project-owned `build/` tree:

- **Element-owned (`content/`):** the vocabulary, the `build/` structure
  spec, the run order, the gate model, the three skills. Refreshed on
  upgrade.
- **Project-owned (`seed/` → `build/` + `.claude/environments.json`):**
  the actual `stages/*.sh`, `gates/*.sh`,
  `environments/<env>/{env.sh,deploy.sh}` scripts, `pipeline-config.toml`,
  and the environment registry. Seeded `skip-if-exists`; the project fills
  the stubs; never overwritten. The stage / deploy stubs echo "configure
  me" — `20-build.sh` and the `deploy.sh` stubs exit non-zero so `/build`
  hard-stops instead of shipping nothing; `30-test.sh` / `40-publish.sh`
  exit 0 so a fresh project can run the pipeline immediately. This is the
  pipeline analogue of the releases module's release-gate.

### Soft cross-references (siblings, not dependencies)

- `module.tests` → `build/stages/30-test.sh` runs its suites when mounted;
  raw command (or no-op) otherwise.
- `module.releases` → `build/stages/50-deploy.sh` is the deploy command
  `/release` invokes; a project that mounts both points its
  `release-gate.md` `DEPLOY_CMD` at `bash build/stages/50-deploy.sh --env
  prod`.

All present-if-mounted, graceful-if-absent. No hard `requires.elements[]`.

### Install shape

- **Element-owned (`element.files[]`, refreshed on upgrade):**
  `pipeline-rules.md`, `skills/{build,setup-deploy,pipeline}/`.
- **Project-owned (`seed.files[]`, `skip-if-exists`):** the 11-file
  `build/` tree (config + 5 stages + 2 gates + 2 environments × 2 files),
  `.claude/environments.json`, and the stamped `rasa.lock.json`. Seed
  entries are registered file-by-file because `bin/init` installs the seed
  section per-file (it does not directory-mirror seeds).

### Provenance / decisions

- Source: `rasa.domain.code` v0.42.0 `content/pipeline-rules.md`,
  `content/environment-rules.md`, `content/env-rules.md`, the
  `content/build/` scaffold, and the `build` / `setup-deploy` skills.
  `domain-code` keeps its engineering-specific pipeline content inline; it
  may later consume this module.
- **Boundary decision:** the version-string builder + the cloud-stamp /
  env-var registry systems from domain-code's `environment-rules.md` /
  `env-rules.md` are NOT pulled into this module — they're a heavier
  environment subsystem. This module ships the minimal environment
  registry (`environments.json`) the pipeline needs to route on, and
  references the richer version-string convention without owning it. A
  future `rasa.module.environments` could absorb that.
- **Adapter decision:** unlike domain-code (which seeds an `example/`
  environment), this module seeds concrete `local` + `prod` environments
  so a project has a working two-env skeleton out of the box.
