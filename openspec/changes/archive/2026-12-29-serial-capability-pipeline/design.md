# Design

## Context

See proposal.md for why. `deliberations/libraries.md` already maps each capability to one library directory. `deliberations/README.md` already states that Ova is an opinionated actor toolkit for the Blood language, modeled on Akka, and that no public Blood specification was found. `AGENTS.md`, `README.md`, and `openspec/config.yaml` still say the language is unchosen. The board is GitHub project `khatam-ai` number 1. `nightly` does not exist. Pi can spawn a subagent with `context: "fresh"` and a `thinking` level. Only the session's main agent can spawn. A subagent cannot spawn the next stage.

## Goals / Non-Goals

**Goals:**

- Name the state file, the allowlist, and the stage table before any command that reads them.
- Make the allowlist check a command, not a sentence in a prompt.
- Keep standards and the pipeline table editable without a capability change.

**Non-Goals:**

- A Blood package layout. `agent/standards/` ships as stubs the human edits.
- A queue-predicate value. The file has a slot. An empty slot means wait.
- A second long-lived session per stage.

## Decisions

### State file

Path: `agent/pipeline/state.yaml`.

Fields, in this order:

- `ticket`: integer or null
- `change`: string or null
- `stage`: `waiting`, `analysis`, `accepted`, `explore`, `propose`, `plan-review`, `implement`, `code-review`, `archive`, `land`, `blocked`, or `done`
- `verdict`: string or null

The conductor is the only writer. A stage subagent returns a verdict. It does not write this file. The next stage's task contains the path, not the previous report body.

Alternative: keep the verdict only in the conductor transcript. Rejected. That transcript is the context growth this change exists to avoid.

### Allowlist file

Path: `openspec/changes/<name>/allow.txt`.

One repo-relative prefix per line, no globs. Built from the capability's library `Directory` in `deliberations/libraries.md`, plus the example path and the single doc path named in `agent/standards/examples.md` and `agent/standards/docs.md`, plus `openspec/changes/<name>/`.

The whole `ova-docs/` tree is not a legal prefix. A standard that requires editing a shared index is a standards bug, not a reason to widen the list during implement.

Alternative: infer the list from the diff after the fact. Rejected. The check would then ratify whatever implement already wrote.

### Stage table

Path: `agent/pipeline.md`. The table is data the conductor reads. Columns: stage, thinking, tools, reads.

Default effort, editable without a capability change:

- select: `minimal`. Tools: read, bash. Reads the project query and the Uses tickets for one candidate.
- analyze: `medium`. Tools: read, bash. Reads that ticket and its Uses tickets.
- explore: `high`. Tools: read, bash. Reads the capability section and the Akka page named on the ticket.
- propose: `high`. Tools: read, bash. Reads `openspec-propose` and the accepted analysis.
- plan-review: `medium`. Tools: read. Reads the four change artifacts.
- implement: `high`. Tools: read, edit, bash. Reads `openspec-apply-change`, the current task, `allow.txt`, and the one standards file that task names.
- code-review: `medium`. Tools: read, bash. Reads the specs, the diff, and the check log.
- archive: `low`. Tools: bash. Reads the review verdict.
- land: `low` when the rebase is clean. Tools: bash.

The conflict subagent is not a row. The conductor spawns it only from land, `thinking: medium`, tools limited to the conflicted files, `context: fresh`.

Alternative: five standing sessions. Rejected. Each would keep its own transcript, and a stage session still could not spawn the conflict subagent.

### Allowlist command

Path: `agent/pipeline/check-allowlist`.

Arguments: change name, and a diff base. It reads `allow.txt` and `git diff --name-only <base>`. Exit 0 only when every path is under a prefix. On failure it prints the offending paths. A fixture mode runs without a GitHub round-trip so the task check does not need an eligible ticket.

The script is shell, not Blood. This change does not assume a Blood toolchain.

### Harness text

`AGENTS.md`, `README.md`, and `openspec/config.yaml` cite `deliberations/README.md` for the language and the product. They say Blood is the library language. They say agents must not invent Blood's runtime, package names, or layout. `openspec/config.yaml` rules stop telling a change not to pick the language. They still forbid inventing runtime ownership.

`agent/roles/` become the task texts the conductor passes to `spawn`. They are not separate sessions the human must start. The human starts the conductor. The human's only required reply is accept or reject on the analysis.

`agent/standards/code.md`, `examples.md`, and `docs.md` each state that the human owns the file and that an empty rule means the implement stage must not invent one. They do not contain a layout.

### Land

Create `nightly` from current `main` once. Land rebases the capability branch onto `nightly` and merges only after the allowlist check and the change's own checks pass. A conflict path outside `allow.txt` sets `verdict: blocked` and does not edit that path. A conflict inside the list uses the conflict subagent, then the same check. An unsure subagent sets `verdict: blocked` and does not merge.

## Risks / Trade-offs

- [A stage raises its own thinking after spawn] → The stage text forbids it. Pi does not lock the level. A raised level costs more and does not widen the allowlist.
- [The conductor still quotes full reports] → State file is the handoff. When the conductor's own chat is long, start a new conductor session that reads `state.yaml` and does not replay the old transcript.
- [Every capability edits one shared doc index] → Standards must add a new file per capability. The allowlist names that file. A shared-index edit fails the check.
- [Serial work is slow] → Accepted. Parallel leaves would fight on `nightly` and on shared harness files.
- [`nightly` and `main` diverge] → This change does not define a promotion from `nightly` to `main`. That is a later pipeline edit.

## Migration Plan

1. Add the pipeline files and the stale-text correction. No library code moves.
2. Create `nightly` from `main`.
3. Rollback is deleting `agent/pipeline/`, `agent/pipeline.md`, `agent/standards/`, and this change, and restoring the three harness sentences. Leave `nightly` in place if other work has landed. Do not delete it as part of rollback.

## Open Questions

None that change the specs or the task split. The queue predicate string is deliberately unset until the human writes it into `agent/pipeline.md`.
