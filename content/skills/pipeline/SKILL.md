---
name: pipeline
description: Read and render the pipeline configuration — the stages, gates, environments, and last-run status from the project's build/ tree, .claude/environments.json, and build/deploy-log.md. Read-only; renders a clean view, never mutates the pipeline. Triggered when the user wants to see pipeline state — e.g. "/pipeline", "what stages run?", "show the environments", "what was the last deploy?", "is the pipeline set up?".
---

# /pipeline — view the pipeline

Read + render the project's CI/CD pipeline state. The read-side companion
to `/build` (run) and `/setup-deploy` (configure). This skill **never
mutates** anything — it parses the `build/` tree, the environment
registry, and the deploy log, and presents a clean view.

The authoritative format is in `.claude/pipeline-rules.md`. If this skill
and that file disagree about the structure, `pipeline-rules.md` wins.

## Behavior contract

- **Read-only.** Never edit a stage, gate, environment, registry, or log.
  To run, hand off to `/build`; to configure, hand off to `/setup-deploy`.
- **Read state first.** Always read the live `build/` tree,
  `.claude/environments.json`, and `build/deploy-log.md` before rendering.
  If `build/` doesn't exist, say so and point at `/setup-deploy` (which
  scaffolds it) — don't fabricate a pipeline.
- **Distinguish configured from stub.** For each stage, report whether
  it's been filled in or is still the seeded TODO stub. An unconfigured
  `20-build.sh` or `deploy.sh` is the single most useful thing to surface
  — it's what makes `/build` hard-stop.
- **Default view: the whole pipeline at a glance.** Stages (with
  configured/stub state), gates, environments (with the registry default
  marked), and the last run.

## Operations

### Operation 1 — Default render (no arg)

1. List `build/stages/*.sh` in order; for each, detect configured vs. stub
   (a stub still contains the seeded "configure me / TODO" marker or the
   non-zero placeholder exit).
2. List `build/gates/*.sh`.
3. Parse `.claude/environments.json` → environment names, the `default`,
   and each env's `deploy_to` / `publish_to` (and whether
   `build/environments/<env>/deploy.sh` is configured vs. stub).
4. Parse the last row(s) of `build/deploy-log.md`.
5. Render:

```
PIPELINE  ·  myproject  (container)

STAGES
  ● 10-preflight   git-clean, approval (prod)
  ● 20-build       docker build
  ◯ 30-test        — stub (run /setup-deploy)
  ● 40-publish     docker push
  ● 50-deploy      → environments/<env>/deploy.sh

GATES
  git-clean, tag-matches, approval

ENVIRONMENTS  (registry default: local)
  ● local   → (none)        · deploy.sh configured
  ● prod  ★ → azure-aks     · deploy.sh configured · requires approval

LAST RUN
  2026-06-24 18:00 UTC · prod · v1.2.0-9f3a1c7-prod · ✓ · 1m12s
```

Legend: `●` configured, `◯` stub, `★` registry default. Close with a
one-line summary: `2 of 2 environments deploy-ready · 1 stage stub
remaining (30-test). Last deploy: prod, v1.2.0 (✓).`

### Operation 2 — Single environment (`/pipeline prod`)

Render that one environment in full: its registry config (`description`,
`env_file`, `publish_to`, `deploy_to`), whether `env.sh` / `deploy.sh` are
configured, the approval requirement, and the last run that targeted it
(from the deploy log).

### Operation 3 — Log / history (`/pipeline --log`)

Render the `build/deploy-log.md` table, newest first (default last 10
rows; `--all` for the full log).

### Operation 4 — Drift / readiness check (`/pipeline --check`)

Light read-only sanity pass (does not fix anything — that's
`/setup-deploy`'s job):

- Every `build/environments/<env>/` folder has a matching key in
  `.claude/environments.json`, and vice versa (name drift).
- The registry `default` is a real environment key.
- Each environment's `deploy.sh` is configured (not a stub) — flag stubs.
- Each `pipeline-config.toml` `[environments] list` entry is a registry
  key.

Report anomalies as a short list. For an actual run, point at `/build`.

## When NOT to use this skill

- **Running the pipeline / deploying** → `/build --env <env>`.
- **Configuring stages / environments** → `/setup-deploy`.
- **Editing a stage or deploy script by hand** → just edit the file in
  `build/`; this skill is a viewer.

## What "done" looks like

A clean rendered view of the pipeline in chat — stages (configured vs.
stub), gates, environments (default marked), and the last run — and an
unchanged `build/` tree, registry, and deploy log on disk.
