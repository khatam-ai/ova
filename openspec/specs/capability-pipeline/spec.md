# capability-pipeline Specification

## Purpose

Selects one library capability at a time and runs it through isolated stages so later work does not inherit the earlier stage's context.

## Requirements

### Requirement: Selection waits when no leaf is eligible
The conductor SHALL start no stage when the project has no eligible leaf. A leaf is eligible only when its Priority is set, the queue predicate in `agent/pipeline.md` matches, and every capability named in its Uses field is Done. Check: a dry run against a fixture with no eligible leaf writes `stage: waiting` and creates no change directory.

#### Scenario: Empty queue
- **WHEN** the conductor asks for the next capability and the fixture has no eligible leaf
- **THEN** the state file records `stage: waiting` and no directory is created under `openspec/changes/`

#### Scenario: Missing priority
- **WHEN** a leaf matches the queue predicate and its Uses are Done, but Priority is unset
- **THEN** the conductor does not select that leaf

### Requirement: Selection skips non-leaves
The conductor SHALL NOT open a change for a library header, an unresolved record, an exclusion, or an item labeled `wontfix`. Check: a fixture containing only those items yields `stage: waiting`.

#### Scenario: Header and exclusion only
- **WHEN** the fixture contains `ova-core`, `unresolved`, and a `wontfix` item, and no eligible leaf
- **THEN** the conductor selects nothing

### Requirement: One capability at a time
The conductor SHALL NOT start a second capability while the state file names an unfinished change. Check: with `change` set and `stage` not `waiting` or `done`, a second select leaves that `change` value unchanged.

#### Scenario: Change already open
- **WHEN** the state file names an unfinished change and another leaf is eligible
- **THEN** the conductor does not create a second change

### Requirement: Human accepts understanding before a change exists
The conductor SHALL NOT create an OpenSpec change for a leaf until the human accepts the analysis. A rejection SHALL return the item to Todo and SHALL NOT leave a change directory. Check: the change path is absent until an acceptance record exists in the state file.

#### Scenario: Analysis waiting on the human
- **WHEN** analysis for a leaf is written and the human has not accepted it
- **THEN** `openspec/changes/` has no directory for that leaf

#### Scenario: Human rejects the analysis
- **WHEN** the human rejects the analysis
- **THEN** the state file records the rejection, the item is Todo, and no change directory exists

### Requirement: Each stage starts fresh at a named effort
The conductor SHALL start each stage as a new subagent whose input is the task alone, not a fork of the conductor transcript, and SHALL set that stage's thinking level from `agent/pipeline.md`. Check: the spawn record for a stage has `context` fresh and the thinking value from the pipeline table.

#### Scenario: Implement does not see explore
- **WHEN** the conductor starts the implement stage
- **THEN** the spawn record is fresh, names the implement thinking level, and does not include the explore transcript

### Requirement: The conductor keeps only the state file
After a stage reports, the conductor SHALL record ticket, change name, stage, and verdict in the state file and SHALL use that file, not the stage transcript, as the input to the next select. Check: the state file contains those four fields and the next stage task quotes the file path rather than the previous report body.

#### Scenario: Next stage reads the file
- **WHEN** a stage finishes with a verdict
- **THEN** the state file stores ticket, change, stage, and verdict, and the following task points at that file

### Requirement: Capability work reads standards and does not copy them
A capability change SHALL NOT contain the code layout, doc-generation steps, or GitHub land procedure. The implement stage SHALL read the standards file named by the current task at the start of that task. Check: a capability change's `design.md` does not include a directory tree, and the implement task names a path under `agent/standards/`.

#### Scenario: Layout stays in the living track
- **WHEN** a capability change is proposed
- **THEN** its design does not state a directory layout, and the implement task points at `agent/standards/`
