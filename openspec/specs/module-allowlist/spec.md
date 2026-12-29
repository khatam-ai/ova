# module-allowlist Specification

## Purpose

Keeps a capability change inside the library it owns, and applies the same boundary when a rebase onto nightly conflicts.

## Requirements

### Requirement: Allowlist comes from the owning library
A capability change SHALL carry an allowlist of repo-relative prefixes. The list SHALL include the library directory from `deliberations/libraries.md`, the example and doc paths named by the current standards, and that change's own `openspec/changes/<name>/` directory. It SHALL NOT include another library directory, `deliberations/`, `agent/`, or `openspec/config.yaml`. Check: for a fixture capability owned by `ova-core`, the allowlist contains `ova-core/` and does not contain `ova-clustering/`.

#### Scenario: Core capability
- **WHEN** the change is for a capability whose library directory is `ova-core/`
- **THEN** the allowlist contains `ova-core/` and omits `ova-clustering/` and `ova-persistence/`

### Requirement: Diff outside the allowlist fails
Implement and Land SHALL reject the change when any path in the diff against the base is outside the allowlist. Check: `agent/pipeline/check-allowlist` exits non-zero on a fixture diff that touches `ova-clustering/` for an `ova-core` change, and exits zero when every path is inside the list.

#### Scenario: Foreign module in the diff
- **WHEN** the diff for an `ova-core` change contains `ova-clustering/foo.blood`
- **THEN** the allowlist check exits non-zero and names that path

#### Scenario: Diff stays inside the list
- **WHEN** every diff path is under a prefix in the allowlist
- **THEN** the allowlist check exits zero

### Requirement: Implement does not widen the allowlist
The implement stage SHALL NOT add a prefix to the allowlist. Widening SHALL stop the stage and return the change to the plan stage. Check: a task log that proposes a new prefix leaves the allowlist file byte-identical and sets the state stage back to plan review.

#### Scenario: Missing path discovered during implementation
- **WHEN** implement reports that a required write is outside the allowlist
- **THEN** the allowlist file is unchanged and the state stage is plan review

### Requirement: A conflict outside the allowlist aborts land
Land SHALL abort a rebase onto `nightly` when a conflict path is outside the allowlist, and SHALL NOT edit that path. Check: the worktree file outside the list matches `nightly`, and the state verdict is `blocked`.

#### Scenario: Shared file conflicts
- **WHEN** rebase conflicts in `openspec/config.yaml` and that path is not in the allowlist
- **THEN** land does not modify `openspec/config.yaml` and records verdict `blocked`

### Requirement: An in-list conflict spawns one fresh subagent
When every conflict path is inside the allowlist, the conductor SHALL spawn one fresh subagent that may write only those conflicted files. Check: the spawn tool list names those files and no path outside them.

#### Scenario: Conflict only in the owned module
- **WHEN** rebase conflicts only under `ova-core/` and that prefix is allowlisted
- **THEN** the conductor spawns one fresh conflict subagent limited to those files

### Requirement: Land reruns the allowlist check after conflict resolution
After the conflict subagent reports, Land SHALL run the same allowlist check before merge. Check: a path outside the list still makes the check exit non-zero, and land does not merge.

#### Scenario: Resolution touches a foreign path
- **WHEN** the conflict subagent's resulting diff contains a path outside the allowlist
- **THEN** the allowlist check exits non-zero and land does not merge

### Requirement: An unsure conflict does not guess
If both sides changed behavior and the subagent cannot keep both, Land SHALL record verdict `blocked` and SHALL NOT merge. Check: the state file says `blocked` and `nightly` does not contain the merge.

#### Scenario: Both sides changed behavior
- **WHEN** the conflict subagent reports that both sides changed behavior and it cannot keep both
- **THEN** land records verdict `blocked` and does not merge to `nightly`
