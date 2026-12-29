# Proposal

## Why

Capability work has no runner. The board has 117 Todo items and no set Priority, the harness text still says the library language is unchosen, and a long agent thread would mix planning, code, and the next ticket in one context. The pipeline has to take one leaf at a time, keep each stage fresh, and leave code organization editable without rewriting capability changes.

## What Changes

- Add a serial capability pipeline: one eligible leaf at a time, a thin conductor, and one fresh subagent per stage with its own effort.
- Record the decision already in `deliberations/README.md`: Ova is an opinionated actor toolkit for the Blood language, modeled on Akka. Correct the stale "language not chosen" lines in the harness. This change does not remake that decision and does not invent Blood's runtime.
- Split a living harness track (`agent/pipeline.md`, `agent/standards/`) from capability changes. Capability specs say what the library does. They do not paste layout, doc generation, or the GitHub land steps.
- Bind each capability change to a write allowlist. A mechanical diff check rejects paths outside it. A conflict subagent at land may edit only conflicted files inside that list.

## Capabilities

### New Capabilities

- `capability-pipeline`: Select the next leaf, run the stages in order with fresh context and per-stage effort, and stop for the human only at the understanding gate.
- `module-allowlist`: Reject writes outside the capability's allowlist, and resolve a nightly rebase conflict only inside that list.

### Modified Capabilities

None. `openspec/specs/` is empty.

## Impact

- Harness files: `AGENTS.md`, `README.md`, `openspec/config.yaml`, `agent/roles/`, new `agent/pipeline.md` and `agent/standards/`.
- A small allowlist check the Implement and Land stages run. No library module code.
- GitHub project `khatam-ai` number 1 is the queue. Land targets a `nightly` branch, which does not exist yet.
- Agents read `deliberations/` for library ownership. They do not edit it in a capability change.

## Out of scope

- Implementing any library capability, including `actor-ref`.
- Choosing whether Blood or Ova owns the scheduler, the mailbox, or async completion.
- Inventing a Blood language specification, package names, or directory layout. Those stay in `agent/standards/` for the human to edit.
- The mark that means "queued for implementation". The pipeline reads a predicate the human names later. Until that predicate exists, selection waits.
- Publishing docs, artifact upload, and GitHub Actions. The living track may point at them. This change does not build them.
- Parallel capability implementation, Herdr, `poteto-agent`, swarm, or arena as the runner.
- A standing conflict-resolution session. The conductor spawns that subagent only when a rebase conflicts inside the allowlist.
