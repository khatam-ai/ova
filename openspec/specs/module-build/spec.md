# module-build Specification

## Purpose

Builds each library module as its own package, and each example as its own program, through one pinned toolchain image.

## Requirements

### Requirement: Missing toolchain pin fails the build
The build SHALL fail when the toolchain image digest is empty or the toolchain command is empty. It SHALL NOT invent a compiler command. Check: `agent/build/verify --print-plan` exits non-zero and names the empty field when the pin file has an empty digest.

#### Scenario: Empty digest
- **WHEN** the pin file has an empty image digest
- **THEN** verify exits non-zero and the output names `image`

#### Scenario: Empty command
- **WHEN** the pin file has a digest and an empty command
- **THEN** verify exits non-zero and the output names `command`

### Requirement: The compiler cache survives the run
A verify run SHALL pass the configured cache directory into the toolchain and SHALL NOT delete that directory. Check: a plan for two successive runs names the same cache path and contains no delete of that path.

#### Scenario: Two runs
- **WHEN** verify prints a plan twice with the same pin file
- **THEN** both plans name the same cache directory and neither plan deletes it

### Requirement: One package per library module
The build SHALL emit one package per library directory named in `deliberations/libraries.md` and present in the tree, excluding `ova-docs/`. It SHALL NOT emit a package that depends on every module. Check: the plan lists `ova-core` and does not list an aggregate package.

#### Scenario: Core is its own package
- **WHEN** the plan is printed for the current tree
- **THEN** the plan contains a package for `ova-core` and no package whose dependency list is every library module

### Requirement: Each example program builds alone
The build SHALL emit one program per example directory and SHALL build that program without compiling neighboring examples. Check: a plan for `ova-core-examples` lists each example as its own program.

#### Scenario: Two examples
- **WHEN** `ova-core-examples` contains two example directories
- **THEN** the plan lists two programs and neither program's inputs include the other example

### Requirement: Coverage gate is the minimum, at 80 percent
The build SHALL fail when any library module's line coverage is under 80 percent. The compared value SHALL be the minimum across modules, not the average. Examples and generated files SHALL NOT count. Check: a fixture with modules at 90 and 79 fails, and a fixture at 80 and 80 passes.

#### Scenario: One module under the floor
- **WHEN** coverage input lists `ova-core` at 90 and `ova-clustering` at 79
- **THEN** the coverage gate exits non-zero and names `ova-clustering`

#### Scenario: Every module meets the floor
- **WHEN** every counted module is at 80 percent or higher
- **THEN** the coverage gate exits zero

### Requirement: A missing coverage report does not fail the build
The build SHALL NOT fail the coverage gate when the compiler emits no coverage report. When a report is present, the 80 percent minimum still applies. Check: `agent/build/coverage-gate` exits zero on empty input, and exits non-zero on a line `ova-core 79`.

#### Scenario: No report
- **WHEN** the coverage gate receives no module lines
- **THEN** it exits zero

#### Scenario: Report under the floor
- **WHEN** the coverage gate receives `ova-core 79`
- **THEN** it exits non-zero and names `ova-core`
