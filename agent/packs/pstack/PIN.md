# pstack pin

- Package: `@thelya/pi-pstack@0.15.53`
- What was copied: each skill's `SKILL.md`, playbooks, and small `.md` / `.json` / `.tsv` references, into `.agents/skills/`.
- What was not copied: `scripts/`, generated `.out` fixtures, Statechart toolchains (`.tla`, `.lean`, `.java`), TypeScript helpers, images.
- Licenses: `LICENSE`, `LICENSE.cursor-team-kit` in this folder. Role briefs kept as reference only: `agents/`.

Pi Roam loads the copied skills because they sit in `.agents/skills/`. It does not load a pi extension from this pack. The upstream package registers none.

Do not follow vendored instructions that spawn `poteto-agent`, `comment-sicko`, or Herdr, or that run `watch-pr`, TLC, or Lean. Those runners are not in this repo. Map the work onto the roles in `agent/roles/` and this session's own subagents.
