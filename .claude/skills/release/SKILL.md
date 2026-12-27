---
name: release
description: Release @olivierzal/homey-kit, then adopt the release in the three Homey apps.
disable-model-invocation: true
---

# Release, then adopt

A release costs three adoptions, and is done when the last app has it.

## Release

1. Version by the contract. A changed signature is a major even when every
   caller already complies, and so is asking more of the runtime.
2. Bump `version` in a pull request
   (`npm version X.Y.Z --no-git-tag-version`).
3. Once it is merged, publish the GitHub release `vX.Y.Z` on that commit
   of `main`. Its notes are the only changelog: what an app has to do to
   adopt it, and what was measured.
4. Follow `publish.yml` and `docs.yml` to their end.
5. Prove it through the registry,
   `npm view @olivierzal/homey-kit@X.Y.Z version`, before saying it is
   published.

## Adopt, one pull request per app

1. In one commit, move the exact npm pin and every
   `uses: OlivierZal/homey-kit/…@<sha> # vX.Y.Z`: `check-pins.sh` refuses
   a pair that disagrees.
2. When a kit module joins or leaves an app's pages, that app's
   `tests/unit/webview-floor.test.ts` fails. Read the newcomer against
   `WEBVIEW_FLOOR_FILES` in `eslint.config.ts` here before naming it there.
3. When the SDK types move, move both of the app's lines, the alias and
   the bare name.
