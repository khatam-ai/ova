# Spec Delta

## ADDED Requirements

### Requirement: A missing coverage report does not fail the build
The build SHALL NOT fail the coverage gate when the compiler emits no coverage report. When a report is present, the 80 percent minimum still applies. Check: `agent/build/coverage-gate` exits zero on empty input, and exits non-zero on a line `ova-core 79`.

#### Scenario: No report
- **WHEN** the coverage gate receives no module lines
- **THEN** it exits zero

#### Scenario: Report under the floor
- **WHEN** the coverage gate receives `ova-core 79`
- **THEN** it exits non-zero and names `ova-core`
