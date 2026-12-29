# ova

Programming library. Language and purpose are not chosen yet.

The agent setup lives in this repo so a clone is enough. Pi Roam reads it. The pi CLI extensions (caveman toggle, herdr, `pi install`) are not part of the setup: they do not run in Pi Roam and they do not travel with the clone.

## On a new machine

1. From this folder, run `./setup`. It checks the harness and installs OpenSpec 2.4.2 if `openspec` is missing. `./setup --check` does not install.
2. Open this folder as a Pi Roam project.
3. Start three sessions and send `/spec`, `/implement`, and `/review`. The templates are in `.pi/prompts/`. Roles are in `agent/roles/`.
4. Talk only to Spec.

Sessions themselves are Pi state, not git. The files they must follow are git.

## What is in the tree

- `AGENTS.md` is loaded for every agent working here.
- `openspec/` is the spec contract. Skills are in `.agents/skills/openspec*`.
- `.agents/skills/caveman/` is the compression levels. Default chat level is lite, set in `AGENTS.md`.
- pstack principles and playbooks are the other skills in `.agents/skills/`, pinned in `agent/packs/pstack/PIN.md`. Markdown only. No Herdr runner.
