# artifact-publish Specification

## Purpose

Publishes registry artifacts only from a version tag or from the nightly branch, and refuses a second publish of the same tag.

## Requirements

### Requirement: Pull requests do not publish
A pull request SHALL NOT publish to the registry. It MAY upload a CI artifact. Check: the publish guard, given a pull-request ref, prints `publish: no`.

#### Scenario: Pull request
- **WHEN** the ref is a pull request
- **THEN** the publish guard prints `publish: no`

### Requirement: Other branches do not publish
A branch other than `nightly` SHALL NOT publish to the registry. Check: the publish guard, given branch `main`, prints `publish: no`.

#### Scenario: Main branch
- **WHEN** the ref is branch `main`
- **THEN** the publish guard prints `publish: no`

### Requirement: A version tag publishes once
A tag matching `vX.Y.Z` SHALL publish immutable artifacts for every library package and the BOM at that version. A second publish of the same tag SHALL fail and SHALL NOT overwrite the registry. Check: the guard prints `publish: yes` and `version: v1.2.3` for a new tag, and exits non-zero for a tag already in the published set.

#### Scenario: First tag
- **WHEN** the ref is tag `v1.2.3` and that tag is not in the published set
- **THEN** the publish guard prints `publish: yes` and `version: v1.2.3`

#### Scenario: Tag already published
- **WHEN** the ref is tag `v1.2.3` and that tag is in the published set
- **THEN** the publish guard exits non-zero and does not print `publish: yes`

### Requirement: Nightly publishes the current sha
A push to `nightly` SHALL publish version `0.0.0-nightly.<sha>`. Publishing that sha again SHALL succeed. Check: two calls with the same sha both print `publish: yes` and the same version.

#### Scenario: Nightly push
- **WHEN** the ref is branch `nightly` at sha `abc123`
- **THEN** the publish guard prints `publish: yes` and `version: 0.0.0-nightly.abc123`

### Requirement: The BOM depends on nothing
The published BOM SHALL pin one version for the module set and SHALL have an empty dependency list. Check: the BOM plan lists the library packages and `depends: none`.

#### Scenario: BOM plan
- **WHEN** the publish plan is printed for version `v1.2.3`
- **THEN** the plan contains `ova-core` and `depends: none`
