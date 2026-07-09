# CLAUDE.md — `rasa.module.pipelines`

> **Who you are (SA-025).** `rasa.module.pipelines` — the RasaOS module for pipelines. Substrate: **RasaOS**; role: **module**. On install `bin/init` renders this into `.claude/rasa-identity.md`; `/whoami` composes the full identity with the project's deployment layer.


Per-repo working contract for Claude sessions opened inside this folder.
Extends `~/.claude/CLAUDE.md` and the workspace `~/rAI/rasa-os/CLAUDE.md`
(the `rasa.tenant.rasaos` tenant's contract); does not override them.

## What you are when you're in this folder

You are working on **`rasa.module.pipelines`** — an engineering-scoped
`module`-kind Element: the CI/CD pipeline system distilled out of
`rasa.domain.code` and reshaped so it mounts into any parent domain or
orchestrator. It is one of four engineering modules distilled together
(releases, pipelines, tests, jobs), siblings to `rasa.module.releases`.

A `module` (canon Spec §6) is "a focused capability that extends a domain
or orchestrator, mountable into one or more parents." Parents pull it in
via their own `requires.elements[]`.

## The load-bearing idea: structure Element-owned, scripts project-owned

This module is deliberately **engineering-shaped** — stages, gates, CI/CD,
deploy, environments are all fair game (pipeline management *is* that). The
discipline is to not hardcode the slice that varies **between engineering
projects**: **the actual build / test / publish / deploy commands and the
environment registry.**

- **Element-owned (`content/`):** the vocabulary, the `build/` folder
  structure, the run order, the gate model, the three skills.
- **Project-owned (`seed/` → `build/` + `.claude/environments.json`):**
  the actual `stages/*.sh`, `gates/*.sh`,
  `environments/<env>/{env.sh,deploy.sh}` scripts, `pipeline-config.toml`,
  and the environment registry. Seeded `skip-if-exists`; the project fills
  the stubs.

If you find yourself about to bake `npm run build` / `docker push` /
`firebase deploy` / `kubectl …` / a specific registry hostname / a
specific environment's real command into `content/`, **stop** — that
belongs in the project-owned `build/` scripts, which `/setup-deploy`
fills.

## Soft cross-references — keep them soft

This module names its siblings (`module.tests` for the test stage,
`module.releases` for the deploy command `/release` invokes). Every such
reference is a **convention that degrades gracefully** — present-if-
mounted, freeform-if-absent. Do **not** turn a soft reference into a hard
`requires.elements[]` dependency: a pipeline module that can't run a deploy
without the releases or tests module mounted has failed its one job.

## Source of truth

- **`~/rAI/rasa-os/canon/`** — authoritative. Spec §6 defines the
  `module` kind; ELEMENT_CONTRACT.md §7 defines the install policies; the
  schema enforces that only `module` may declare `requires.parent_kind`.
- **`content/pipeline-rules.md`** — the pipeline spine. The contract for
  every pipeline in any consuming project.
- **`content/README.md`** — what installs where, Element- vs project-
  owned.
- **`rasa.json`** — the formal declaration + install manifest.

## Don'ts

- **Don't re-couple the spine to one project's commands.** No
  `npm`/`docker`/`firebase`/`kubectl`/specific-registry assumptions in
  `content/`. They go in the project-owned `build/` scripts.
- **Don't harden a soft reference into a hard dependency.** Siblings are
  conveniences, not requirements. The pipeline runs without the tests or
  releases module mounted.
- **Don't absorb the heavy environment subsystem.** This module ships the
  minimal environment registry (`environments.json`) the pipeline needs to
  route on. The version-string builder + cloud-stamp / env-var registry
  systems from domain-code's `environment-rules.md` / `env-rules.md` stay
  out — a future `rasa.module.environments` could own them.
- **Don't claim paths a parent owns.** A module mounts under a parent that
  already has its own `CLAUDE.md`, output styles, etc. This Element seeds
  only what is pipeline-specific (the `build/` tree, `environments.json`).
- **Don't `bin/init` this Element into itself.** `content/` is the
  source; copying it into this repo's `.claude/` would duplicate it.
- **Don't push from the Cowork sandbox.** Local commit + tag only; the
  user pushes from their machine (workspace rule).

## How a version bump works

- **Patch (0.1.0 → 0.1.1)** — wording fix, stub clarification, `bin/*` bug
  fix. No structural change.
- **Minor (0.1.x → 0.2.0)** — new skill, new seed file, a new gate, a new
  capability. Parents may adopt; not breaking.
- **Major (0.x.x → 1.0.0)** — first stable lock-down, or a breaking change
  to the `build/` structure / run order / install shape after 1.0. Parents
  REQUIRED to migrate.

Each bump: edit `VERSION` + `rasa.json#version`, write a CHANGELOG entry,
run `bin/check-manifest`, commit + tag. Add a row to
`~/rAI/rasa-os/elements/CHANGELOG.md` (track #2) and update
`~/rAI/rasa-os/elements/REGISTRY.md`.

## What success looks like

- An engineering project can mount this module, run `/setup-deploy` once to
  fill the `build/` stubs, and then run the full pipeline — `/build --env
  prod` — with no edits to `content/`.
- A project that also mounts `module.releases` and `module.tests` wires
  them in through the soft seams (deploy stage ← `/release`; test stage →
  the tests suites) without any of the three taking a hard dependency on
  the others.
- `rasa.domain.code` could, in time, consume this module + the releases/
  tests modules instead of carrying the whole CI/CD system inline — the
  distillation proving itself in reverse.
