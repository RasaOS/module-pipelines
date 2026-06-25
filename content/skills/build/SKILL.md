---
name: build
description: Run the CI/CD pipeline for an environment — source the env, run the build/ stages in numeric order (preflight → build → test → publish → deploy), invoke gates, hard-stop on the first failure. Reads the project's build/ scripts and .claude/environments.json to discover what each stage actually runs; it does not hardcode build or deploy commands. **--env is required — there is no default environment.** Triggered when the user wants to run the pipeline — e.g. "/build --env prod", "deploy to staging", "run the pipeline for local", "build and ship to prod".
---

# /build — Run the pipeline for an environment

Drive the project's CI/CD pipeline end-to-end for one environment.
Discover what each stage runs from the project-owned `build/` scripts
rather than hardcoding, then run the canonical sequence: **validate env →
source env → stages in order (preflight → build → test → publish →
deploy) → log**.

This skill executes the contract in `.claude/pipeline-rules.md`; it does
not redefine it. If the two disagree, `pipeline-rules.md` wins.

The pipeline's *structure* is Element-owned; the *commands* are
project-owned. This skill orchestrates the structure and runs whatever the
project put in `build/stages/*.sh`, `build/gates/*.sh`, and
`build/environments/<env>/`. It **never invents** a build, test, or deploy
command — if a stage is still the seeded TODO stub, it hard-stops and
points the user at `/setup-deploy`.

## The build/ tree (the load-bearing adapter)

Everything that varies per project lives under `build/`:

- **`stages/*.sh`** — what each ordered phase runs. The skill runs them in
  numeric order, passing the env name as `$1`.
- **`gates/*.sh`** — the objectively-checkable blockers (clean tree, tag
  match, approval). Stages invoke them; a non-zero gate aborts the run.
- **`environments/<env>/{env.sh,deploy.sh}`** — the per-environment vars
  and the actual deploy command. `50-deploy.sh` execs `deploy.sh`.
- **`.claude/environments.json`** — the registry of valid environment
  names. `--env` must be a key in it (and have a matching
  `build/environments/<env>/` folder).

Read the relevant scripts before running. Never guess a deploy command —
if the env's `deploy.sh` is still the seeded stub, hard-stop.

## Behavior contract

- **`--env` is required; there is no default.** No `--env` → list the
  available environments (folders under `build/environments/`) and stop.
  Do not pick one. Do not fall back to the registry `default` silently —
  the run is explicit by design.
- **Validate before running.** The env must be a key in
  `.claude/environments.json` AND have a `build/environments/<env>/`
  folder. Either missing → hard-stop with the available list.
- **Stages run in numeric order; the first failure aborts.** A non-zero
  exit from any stage (or any gate a stage invokes) stops the run
  immediately. Report the exact stage, the command, and the error. No
  retry without explicit re-invocation.
- **Never invent a command.** If `20-build.sh`, `30-test.sh`, or the
  env's `deploy.sh` is still the seeded TODO stub (exits non-zero with a
  "configure me" message), hard-stop and tell the user to run
  `/setup-deploy` or fill the stub. Guessing a prod command is the one
  inference this skill refuses to make.
- **Pass through the args.** `--tag=<version>`, `--skip-tests`,
  `--skip-gates`, `--dry-run` route to the pipeline. `--skip-tests` and
  `--skip-gates` are never used for prod — warn loudly if combined with a
  prod env.
- **Honest reporting.** A clean run reports a clean status box. A partial
  run (stage 3 of 5 failed) reports a WARNING block with the exact failure
  point — never a clean box, which would imply a clean deploy that didn't
  happen.
- **Log every run.** Append to `build/deploy-log.md` (timestamp, env,
  user, tag, result, duration) — pass or fail.

## The flow

### Step 0 — Resolve the environment

Read `--env`. If absent, render the available environments (folders under
`build/environments/`, cross-checked against `.claude/environments.json`
keys) and **stop** — "`--env` is required; pick one."

Validate the chosen env: it must be a registry key AND have a folder. A
mismatch (folder without a registry entry, or vice versa) is drift —
surface it and stop.

### Step 1 — Source the environment

Source `build/environments/<env>/env.sh`. Export the pipeline-wide vars:
`ENVIRONMENT`, `DEPLOY_TAG` (explicit `--tag` wins; else the project's
version-string builder if present; else `git describe --tags --always`),
`DEPLOY_USER`, `DEPLOY_TIMESTAMP`, and `PUBLISH_TO` / `DEPLOY_TO` from the
registry's `publish_to` / `deploy_to` for this env (empty when unset).

Render the run banner: env, tag, publish/deploy targets (if set), user,
time, and any active flags (DRY RUN / tests skipped / gates skipped).

### Step 2 — Pre-stub check

Before running, scan the stages this env will execute. If a required stage
(`20-build.sh`, or `environments/<env>/deploy.sh`) is still the seeded
TODO stub, **hard-stop**: "`build/stages/20-build.sh` is unconfigured —
run `/setup-deploy` or fill it before deploying to `<env>`." This catches
the most common failure before it half-runs.

### Step 3 — Run the stages

Collect `build/stages/*.sh`, sort by name (numeric prefix → numeric
order), and run each in the foreground, passing the env name as `$1`:

- **`--skip-tests`** skips any stage whose name contains `test`. Warn if
  the env is prod.
- **`--dry-run`** prints each stage it *would* run without executing —
  validates wiring (stages discover, env folder exists, no syntax errors).
- A stage exiting non-zero → **hard-stop**. Capture its full output. Mark
  `RESULT=failed`, record `ERROR_STAGE`, break the loop.

Stream each stage's output. Stages invoke their own gates
(`10-preflight.sh` calls `git-clean.sh`, `approval.sh` for prod); a failed
gate surfaces as that stage failing.

### Step 4 — Log

Append a row to `build/deploy-log.md`: `| <timestamp> | <env> | <user> |
<tag> | ✓/✗ | <duration>s | <notes> |`. Notes record `failed at
<stage>` and/or `dry-run` when applicable. Always log — the log is the
deploy history.

### Step 5 — Closing report

Render the pipeline report: a status box (one line per stage, ● passed / ✗
failed / – skipped), then env, tag, targets, user, start/complete times,
and the deploy-log row that was written.

On a clean run, the bottom line states the deploy is live and (if the
releases module is mounted) suggests `/release` to tag it. On a failed
run, use a **WARNING block** naming the exact stage, the command it ran,
and the verbatim error — then the suggested next step. A partial pipeline
is the worst state to leave undocumented.

## What you must NOT do

- **Don't run without `--env`.** No default. List and stop.
- **Don't invent a build / test / deploy command.** If the stub is
  unconfigured, hard-stop and point at `/setup-deploy`.
- **Don't retry a failed stage.** Hard-stop, report, let the user
  re-invoke. A half-run pipeline needs investigation, not a blind retry.
- **Don't skip tests or gates for prod.** Warn loudly and refuse the
  combination unless the user re-invokes with an explicit override intent.
- **Don't claim a clean deploy on a partial run.** Use the WARNING block.

## Edge cases

- **No `build/` tree** (module mounted but never set up) → point at
  `/setup-deploy`; don't scaffold inline (that's setup's job).
- **Env folder without a registry entry** (or vice versa) → drift;
  surface both and stop.
- **A stage is intentionally a no-op** (e.g. a Python project with no
  build step, `20-build.sh` set to `exit 0`) → that's valid; run it and
  move on. Only the *seeded TODO stub* (which exits non-zero) hard-stops.

## When NOT to use this skill

- **Configuring the pipeline / wiring stages** → `/setup-deploy`.
- **Viewing pipeline state (stages, gates, envs, last run)** → `/pipeline`.
- **Cutting a tagged release around the deploy** → the releases module's
  `/release` (which calls this pipeline's deploy stage).

## What "done" looks like for a /build session

One pipeline report. For a deploy run: every stage ran in order, the
deploy stage execed the env's `deploy.sh`, the run logged to
`deploy-log.md`, and the report names the env, tag, and result. If any
stage failed, the report says exactly which one and why — and the deploy
did NOT complete. Partial state is named, never hidden behind a clean box.
