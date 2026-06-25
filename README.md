# RasaOS Module · Pipelines

**Canonical name:** `rasa.module.pipelines`
**Repo / folder:** `module-pipelines`
**Kind:** `module` (canon Spec §6 — *a focused capability that extends a domain or orchestrator, mountable into one or more parents*)
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0
**Status:** Live. Engineering-scoped CI/CD pipeline module; companion to `rasa.module.releases`.

## What this is

A portable CI/CD pipeline-management capability that mounts into **any**
domain or orchestrator. It is the pipeline system distilled out of
`rasa.domain.code` — the stages/gates/args/environments vocabulary, the
`build/` folder structure, the run order, and the gate model — with the
one genuinely per-project concern pulled out into a project-owned `build/`
tree.

```
/build --env <name>  →  preflight → build → test → publish → deploy  →  deploy-log.md
        validate env → source env.sh → stages in order → 50-deploy execs environments/<env>/deploy.sh
```

## Engineering-scoped, with a seam

This module is **frankly engineering-shaped** — it speaks stages, gates,
CI/CD, deploy, and environments, because pipeline management *is* that.
What it refuses to hardcode is the slice that genuinely varies between
engineering projects: **the actual build / test / publish / deploy
commands and the environment registry.**

- **Element-owned** — the vocabulary, the `build/` structure, the run
  order, the gate model, and the three skills. Identical everywhere;
  upgrades flow in.
- **Project-owned** — the `build/stages/*.sh`, `build/gates/*.sh`,
  `build/environments/<env>/{env.sh,deploy.sh}` scripts,
  `pipeline-config.toml`, and `.claude/environments.json`. Seeded
  `skip-if-exists`; the project fills the stubs.

The Element owns the **structure and vocabulary**; the project owns the
**actual scripts** — exactly how domain-code already frames it ("the kit
provides structure and vocabulary; projects fill in the actual deploy
scripts").

## The build/ tree — how it adapts per project

`bin/init` seeds a working two-environment skeleton:

```
build/
├── pipeline-config.toml
├── stages/{10-preflight,20-build,30-test,40-publish,50-deploy}.sh
├── gates/{git-clean,tag-matches}.sh
└── environments/{local,prod}/{env.sh,deploy.sh}
```

`/setup-deploy` fills the stubs with the project's real commands; after
that, `/build --env prod` is a dumb shell call. `20-build.sh` and the
`deploy.sh` stubs exit non-zero until filled, so `/build` hard-stops
instead of shipping nothing.

## Plays well with its siblings (soft references)

- **`rasa.module.tests`** — `stages/30-test.sh` runs the tests module's
  suites when mounted; a raw test command otherwise.
- **`rasa.module.releases`** — `stages/50-deploy.sh` is the deploy command
  the releases module's `/release` invokes at ship time.

Every cross-reference is a convention that degrades gracefully — no hard
dependency. When neither is mounted, the pipeline runs fine on its own.

## Install / mount

A parent domain or orchestrator opts in via its own `rasa.json`:

```json
"requires": {
  "elements": [
    { "name": "rasa.module.pipelines", "version": ">=0.1.0" }
  ]
}
```

The kernel resolver pulls it in dependency order; the declarative install
applies `element.files[]` + `seed.files[]`. For local install testing,
`bin/init <target-dir>` copies the content per the manifest. See
[`content/README.md`](content/README.md) for the full file-by-file map.

## Layout

- `content/pipeline-rules.md` — the pipeline spine (Element-owned).
- `content/skills/` — `/build`, `/setup-deploy`, `/pipeline`.
- `seed/build/` — the project-owned `build/` tree (stages, gates,
  environments, config) seeded `skip-if-exists`.
- `seed/environments.json.template` — the environment registry (project-owned).
- `bin/init`, `bin/check-manifest` — the canonical installer + manifest checker.

## See also

- `~/rAI/rasa-os/elements/domain-code/` — the engineering domain this was distilled from (keeps its own inline pipeline content).
- `~/rAI/rasa-os/elements/module-releases/` — the sibling module; the shape this follows.
- Canon Spec §6 — the `module` kind.
- `~/rAI/rasa-os/elements/REGISTRY.md` — live Element registry.
