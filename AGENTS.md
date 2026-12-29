# ova agent setup

This folder is the portable harness. Pi Roam reads this file, `.agents/skills/`, and `.pi/prompts/` from the working folder. Do not depend on `~/.pi/agent`, `pi install`, or pi-coding-agent extensions. Those do not run in Pi Roam and do not travel with the repo.

At the start of work on a new machine, run `./setup` from the repo root. It installs OpenSpec 2.4.2 if `openspec` is missing and checks this folder. It does not create Pi Roam sessions. Work from this repo root.

## Output

Chat: caveman lite. No filler, no hedging, no pleasantries. Keep articles and full sentences. Technical terms exact. Code blocks unchanged.

Specs, OpenSpec artifacts, code, commits, and PR text: normal English. Not caveman.

"stop caveman" or "normal mode" reverts chat. "caveman full" or "caveman ultra" switches level: read `.agents/skills/caveman/SKILL.md` and apply it. Drop caveman for security warnings, irreversible confirmations, and any sequence where dropped words would make the order ambiguous. Resume after.

## Contract

OpenSpec is the unit of work. One change at a time. Do not write library code unless an active change has a task that says to. Do not archive a change unless Review passed.

Before any OpenSpec step, read the matching skill under `.agents/skills/` (`openspec`, `openspec-propose`, `openspec-apply-change`, `openspec-archive-change`, and the others). The CLI is the source of status, not memory.

Library language and purpose are not chosen yet. Do not invent them.

## Roles

Three sessions, this same folder. They are not in git. On a new machine, start each with `/spec`, `/implement`, or `/review` (`.pi/prompts/`). Role text is `agent/roles/`.

- Spec talks to the human. Writes proposal, specs, design, tasks. No library code.
- Implement takes one change, does its tasks, runs the checks. Fixes failures. After 3 failed attempts, or a contradiction with the spec, stop and report. No drive-by refactors.
- Review reads the diff against the spec. Pass, or a gap list. Does not fix forward.

Subagents are helpers inside one session, not roles. Do not spawn `poteto-agent`, Herdr agents, or pi CLI subagents. Those tools are not on this host. Fan out only with this session's own subagents, and only for a bounded read.

## pstack

Principles and playbooks from `@thelya/pi-pstack@0.15.53` are vendored as skills in `.agents/skills/`. Most are mention-only: read the `SKILL.md` when one applies. Name a principle only if you read its file this session.

Ignore any instruction in those skills that calls Herdr, `poteto-agent`, a pi slash command, `watch-pr`, TLC, or Lean. Those files were not vendored. See `agent/packs/pstack/PIN.md`.
