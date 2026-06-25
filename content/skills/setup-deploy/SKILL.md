---
name: setup-deploy
description: Walk a project through configuring its CI/CD pipeline — fill the seeded build/ stages, gates, and per-environment deploy scripts with real commands, populate pipeline-config.toml and .claude/environments.json. Generates concrete bash so future deploys are dumb shell calls (/build --env <name>). Detects project type, asks only what it can't infer, never auto-commits. Triggered when the user wants to set up deploys — e.g. "/setup-deploy", "configure deployment", "wire up the pipeline", "set up CI/CD for this project".
---

# /setup-deploy — Configure the pipeline

Interactive setup that fills the module-shipped `build/` scaffolding with
project-specific commands. Reads what's already there, detects project
type, asks only what it can't infer, and writes concrete bash scripts that
subsequent runs can just invoke.

After this skill runs, `/build --env <env>` (or `./build/deploy --env
<env>`) should work end-to-end. Agents don't reason about *how* to deploy
at run time — the scripts are the contract. This skill is where the
project's deploy knowledge gets encoded **once**, into the project-owned
`build/` tree.

Pairs with `.claude/pipeline-rules.md` (the vocabulary: stages, gates,
args, environments) and — if `rasa.module.tests` is mounted — its suite
model for the test stage.

## What this skill owns vs. what it fills

The module ships the `build/` **structure** (the ordered stage stubs, the
gate stubs, the `local` + `prod` environment stubs, `pipeline-config.toml`,
`.claude/environments.json`). This skill **fills the stubs** with the
project's real commands. It does not change the structure — it makes the
structure executable for *this* project.

## Behavior contract

### Discover, don't assume

Read in this order to understand what's already configured:

1. `build/pipeline-config.toml` — project type, env list, suite names.
   The single source of truth for project-level config.
2. `.claude/environments.json` — which environments are declared.
3. `CLAUDE.md` — "Deploy" / "Tech stack" sections; existing context.
4. `build/stages/*.sh` — check whether each stage is still the seeded
   TODO stub or has been filled in.
5. `build/environments/*/` — list which environments exist. The module
   ships `local` + `prod`; more are project-created.
6. Project-root indicators for **type detection** (when not declared in
   `pipeline-config.toml`):
   - `Dockerfile` (root or `docker/`) → container
   - `*.xcodeproj` / `Package.swift` → ios
   - `package.json` → web (default) or library (if `"main"` + `"version"`
     and no app entry)
   - `pyproject.toml` / `setup.py` / `requirements.txt` → python
     (web / library / service — confirm)
   - `go.mod` → go service
   - `index.html` at root, no build tools → static-web
   - **Mixed indicators** → ask explicitly. Don't guess.

Surface what was detected before asking. "I see `Dockerfile` +
`package.json` — looks like a containerized Node service. Confirm?
[yes/no/other]"

### Ask one question at a time

The setup is a conversation, not a form. Walk through:

1. **Project identity** (only if `pipeline-config.toml` has placeholders)
   - Project name (default: directory name).
   - Project type (detected, with confirm).

2. **Environments** (only if the defaults need changing, or user adds one)
   - "What environments do you deploy to? (the module seeds `local` +
     `prod`; add `staging` or your own names?)"
   - For each: "Does `<env>` require approval before deploy? [yes/no]"
   - For each new env: add a key to `.claude/environments.json`, copy
     `build/environments/prod/` to `build/environments/<env>/`, and add
     the name to `pipeline-config.toml`'s `[environments] list`.

3. **Build command** (`build/stages/20-build.sh`, if still the stub)
   - "How do you build this project?" Suggest by type:
     - container: `docker build -t "$IMAGE_NAME:$DEPLOY_TAG" .`
     - web: `npm ci && npm run build`
     - ios: `xcodebuild archive -scheme <scheme> -archivePath build/<scheme>.xcarchive`
     - python lib: `python -m build`
     - go: `go build -o build/<name> ./cmd/<name>`
     - no build step (interpreted) → `exit 0`, and say so.
   - Confirm or override.

4. **Test stage** (`build/stages/30-test.sh`, if still the stub)
   - **If `rasa.module.tests` is mounted:** point the stage at a named
     suite (`tests/suites/pre-deploy.md`, `prod-gate` for prod). Confirm
     the suite names.
   - **If not mounted:** "What command runs your tests?" → drop it into
     the stage directly. If there are no tests yet, leave it `exit 0` and
     note it.

5. **Publish command** (`build/stages/40-publish.sh`, if still the stub)
   - container: "Which registry? (`myacr.azurecr.io`, `ghcr.io/myorg`)" →
     `docker push "$REGISTRY/$IMAGE_NAME:$DEPLOY_TAG"`.
   - ios / web: usually no-op (export / deploy does both) — confirm.
   - library: "npm publish / pip upload, or skip?"

6. **Per-environment deploy** (one pass per env in the list)
   - "How does `<env>` deploy?" Suggest by detected target:
     - Firebase Hosting: project ID → `firebase deploy --only hosting --project …`
     - AKS / kubectl: cluster, resource group, namespace → kubectl/helm.
     - TestFlight: `xcrun altool --upload-app …`.
     - S3 / CloudFront: bucket, distribution ID.
     - Custom: free-form command.
   - Write `build/environments/<env>/env.sh` (vars) and `deploy.sh` (the
     command). Keep secrets OUT of `env.sh` — reference by env-var name,
     wire the source (CI variable group / 1Password / secret manager).

7. **Gates** (which gates does preflight run?)
   - Always `git-clean.sh`. Add `tag-matches.sh` for tag-released
     projects. For prod, wire `approval.sh` into `10-preflight.sh`'s prod
     case (the module ships the prod approval case commented in the stub).

8. **Hooks** (optional)
   - "Any post-deploy notifications? (Slack webhook, status-page)" → wire
     into `pipeline-config.toml` `[hooks]`.

### Write incrementally, never auto-commit

After each confirmation:

1. Write the relevant file(s). Stage with `git add` so the diff is
   reviewable.
2. Tell the user what was written and where.
3. Continue to the next question.

**Never run `git commit`.** Leave changes staged for the human to review
and commit — the workspace convention for every skill that mutates files.

### Verify at the end

Once all questions are answered:

1. Run `/build --env <first-env> --dry-run` (or `./build/deploy --env
   <first-env> --dry-run`) to validate the wiring — stages discover, env
   folder exists, no syntax errors.
2. Surface the dry-run output.
3. If anything errors, flag the specific file + line. Don't fix silently.

### Resume gracefully

If invoked when partial setup exists (`pipeline-config.toml` filled but no
real envs), skip answered questions and pick up at the next gap. Show a
summary of what's already done before asking the next question.

### Surface unknowns, don't fabricate

If the user doesn't know an answer ("what's our registry hostname?"),
don't make one up. Leave a `{{PLACEHOLDER}}` with a clear comment, suggest
where to find it ("check Azure portal → Container Registries"), or note it
as TODO in `pipeline-config.toml`.

## Output structure

When the skill finishes, render a summary like:

```markdown
## ✓ Pipeline configured

**Project type:** container (Node + Docker)
**Environments:** local, staging, prod
**Requires approval:** prod

### Generated / filled files

- `build/pipeline-config.toml` — project metadata
- `.claude/environments.json` — added `staging`
- `build/stages/20-build.sh` — `docker build -t "$IMAGE_NAME:$DEPLOY_TAG" .`
- `build/stages/30-test.sh` — runs `tests/suites/pre-deploy.md` (tests module)
- `build/stages/40-publish.sh` — `docker push "$REGISTRY/$IMAGE_NAME:$DEPLOY_TAG"`
- `build/environments/staging/{env.sh,deploy.sh}` — AKS staging namespace
- `build/environments/prod/{env.sh,deploy.sh}` — AKS prod + approval gate

### Dry-run result

`/build --env local --dry-run` → ✓ all stages discovered

### Next steps

1. Review the diff: `git diff --staged`
2. Run a real local deploy: `/build --env local`
3. Commit when satisfied
```

## What this skill does NOT do

- **Doesn't run actual deploys.** Run them after setup with `/build --env
  <env>`.
- **Doesn't decide approval policy.** Asks per-env; respects the answer.
- **Doesn't auto-commit.** Stages changes; the human commits.
- **Doesn't fetch secrets.** References them by env-var name; the user
  wires the source.
- **Doesn't change the `build/` structure.** It fills the seeded stubs;
  the ordered-stage / gate / environment shape is Element-owned.

## When to invoke

- New project, just mounted this module, ready to wire up deploys.
- Adding a new environment (`staging` just got provisioned).
- Migrating an old pipeline (Azure DevOps YAML, GitHub Actions) onto this
  structure.
- Auditing current state — running with no changes is a fine way to see
  what's wired.

## When NOT to use this skill

- **Running a configured pipeline** → `/build --env <env>`.
- **Viewing pipeline state** → `/pipeline`.
- **Tagging a release around a deploy** → the releases module's `/release`.

---

**See also:** `.claude/pipeline-rules.md` (the vocabulary), `/build` (the
runner), `/pipeline` (the viewer), and — when mounted — `rasa.module.tests`
(suites the test stage runs).
