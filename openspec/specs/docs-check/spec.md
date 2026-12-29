# docs-check Specification

## Purpose

Checks documentation in its own workflow, and publishes the docs site only from a version tag or from nightly.

## Requirements

### Requirement: Docs verification is a separate workflow
Docs SHALL be checked by a workflow other than the library verify workflow and other than the registry publish workflow. Check: `.github/workflows/docs.yml` exists and library verify does not contain a docs publish step.

#### Scenario: Workflow files
- **WHEN** the workflow directory is listed
- **THEN** `docs.yml` is present and `verify.yml` does not name a docs publish

### Requirement: A pull request checks docs and does not publish them
A pull request SHALL run the docs check and SHALL NOT publish the docs site. Check: the docs guard, given a pull-request ref, prints `docs-publish: no`.

#### Scenario: Pull request
- **WHEN** the ref is a pull request
- **THEN** the docs guard prints `docs-publish: no`

### Requirement: A tag or nightly may publish docs
A version tag or a push to `nightly` SHALL be allowed to publish docs. That publish SHALL NOT publish library packages. Check: the docs guard prints `docs-publish: yes` and `packages: no` for tag `v1.2.3` and for branch `nightly`.

#### Scenario: Tag
- **WHEN** the ref is tag `v1.2.3`
- **THEN** the docs guard prints `docs-publish: yes` and `packages: no`

#### Scenario: Nightly
- **WHEN** the ref is branch `nightly`
- **THEN** the docs guard prints `docs-publish: yes` and `packages: no`
