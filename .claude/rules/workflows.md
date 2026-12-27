---
paths:
  - '.github/**'
  - 'tests/unit/homey-workflows.test.ts'
---

# Workflows

The record is `.claude/decisions/workflows.md`.

## The Homey reusables

- The apps' store process lives here, so that a change to it costs three
  adoptions and not the whole family's. Lint policy stays in configs.
- An app pins them by SHA, with the release tag as the comment, and that
  tag equals its npm pin: `check-pins.sh` of configs refuses a pair that
  disagrees.
- `reusable-homey-publish.yml` runs on a release alone: no run here proves
  it. `tests/unit/homey-workflows.test.ts` pins its shape, and each app's
  next store release is the proof. `reusable-homey-validate.yml` proves
  itself on every pull request of an app.
- The publish job starts on `check-release.sh`, read from the
  `@olivierzal/configs` the app installs: an app needs configs 9.0.0 or
  later, or the step dies before anything is uploaded.
- `reusable-homey-build-link.yml` finds the build's page in the log of the
  job named `Publish app on Homey`; a test ties the two names. A log it
  cannot read is a warning and an empty answer: never fail a run behind an
  upload that went through.
- Athom's action uploads the app. Running the Homey CLI in a job of ours
  was weighed and refused: it needs a newer Node, and an install outside a
  lock file or some 380 packages with their advisories.
- `ios-floor-watch.yml` opens one issue here when the App Store minimum
  leaves the recorded 16.4, and fails on an answer it cannot read.

## This repository's own

- The two Homey reusables reach `.github/actions/setup-node-and-install`
  through `$/`, so that action stays here.
- `homey-build-link.yml` runs the build-link reusable for real, behind a
  stand-in for the publish job, on every pull request that touches either
  of the two. A static read cannot prove a log read while its own run is
  still going.
- Those five apart (the three reusables, that rehearsal and the floor
  watch), every workflow is a stub over configs' reusables, pinned at the
  version of the npm pin. After a move of `docs.yml` or `publish.yml`,
  dispatch `docs.yml` with `dry-run: true` and watch the build half before
  the next release.
