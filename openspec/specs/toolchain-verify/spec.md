# toolchain-verify Specification

## Purpose

Runs the pinned Blood image so a developer can check, lint, test, and build before any library feature exists.

## Requirements

### Requirement: Verify runs the pinned image
When the pin names an image and a command, verify SHALL run that command in that image. It SHALL NOT only print a plan. Check: `agent/build/verify` with the smoke pin exits zero and its output contains `blood 0.0.28`.

#### Scenario: Pinned image runs
- **WHEN** verify is run with a pin whose image is `localhost/ova-blood:0.0.28` and whose command is `blood --version`
- **THEN** the command exits zero and the output contains `blood 0.0.28`

### Requirement: The cache mount is not deleted
A verify run SHALL mount the cache directory from the pin into the container and SHALL NOT delete that directory. Check: two runs leave the cache directory in place.

#### Scenario: Cache survives
- **WHEN** verify runs twice with the same pin
- **THEN** the cache directory named in the pin still exists after the second run

### Requirement: CI builds the image before verify
The verify workflow SHALL build the image from `build/images/blood/` before it runs verify. It SHALL NOT pull `localhost/ova-blood`. Check: `.github/workflows/verify.yml` contains `build/images/blood` and does not contain `docker pull localhost/ova-blood`.

#### Scenario: Workflow builds locally
- **WHEN** the verify workflow file is read
- **THEN** it names `build/images/blood` and does not pull `localhost/ova-blood`

### Requirement: The smoke package is not a library module
The smoke package SHALL live under `build/smoke/` and SHALL NOT add a source file under `ova-core/`. Check: `git status --short -- ova-core` is empty after the smoke package exists, and `blood test` in `build/smoke` exits zero inside the image.

#### Scenario: Core stays empty
- **WHEN** the smoke package has been created
- **THEN** `ova-core/` has no source file and `build/smoke/` contains a Blood test that passes in the image
