# ova

Opinionated actor toolkit for the Blood language, modeled on Akka. See `deliberations/README.md`. Do not invent Blood's runtime, package names, or layout.

The agent setup lives in this repo so a clone is enough. Pi Roam reads it. The pi CLI extensions (caveman toggle, herdr, `pi install`) are not part of the setup: they do not run in Pi Roam and they do not travel with the clone.

## On a new machine

1. From this folder, run `./setup`. It checks the harness, installs OpenSpec 2.4.2 if `openspec` is missing, and builds the local Blood image if that tag is missing. `./setup --check` does not install or build.
2. Open this folder as a Pi Roam project.
3. Start one session and tell it to read `agent/pipeline.md` and `agent/pipeline/state.yaml`, then run select. Stage text is `agent/roles/`.
4. Reply only to accept or reject the analysis.

Sessions themselves are Pi state, not git. The files they must follow are git.

## What is in the tree

- `AGENTS.md` is loaded for every agent working here.
- `openspec/` is the spec contract. Skills are in `.agents/skills/openspec*`.
- `.agents/skills/caveman/` is the compression levels. Default chat level is lite, set in `AGENTS.md`.
- pstack principles and playbooks are the other skills in `.agents/skills/`, pinned in `agent/packs/pstack/PIN.md`. Markdown only. No Herdr runner.
