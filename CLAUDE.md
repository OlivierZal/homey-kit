# CLAUDE.md

Shared Homey runtime of the OlivierZal apps `com.melcloud`, `com.heatzy`
and `com.melcloud.extension`, on two channels under one `vX.Y.Z` tag: the
npm package `@olivierzal/homey-kit`, published to GitHub Packages, and
the reusable Homey workflows, which an app pins by commit SHA with the
release tag as the version comment.

ESM only. The code runs in two places: on the Homey, Node 22.20 or later
(`engines`), and in the web pages of the phone app. `.nvmrc` names a newer
Node, the one the tooling needs.

## Commands

Run the full suite before any push. Read the exit codes: never judge a
check through `tail` or `grep`.

- `npm run typecheck`
- `npm run lint`, `npm run lint:fix`
- `npm run format`, `npm run format:fix`: Prettier, which ESLint does not
  cover.
- `npm run test:coverage`: 100 % on the four axes, with no exception and
  no coverage directive.
- `npm run lint:package`: a build, then `publint --strict`.
- `npm run docs`: typedoc.
- One suite: `npx vitest run tests/unit/boot.test.ts`.

The scripts name the compiler by its path,
`node ./node_modules/@typescript/native/bin/tsc`. Never shorten it to
`tsc`: two installed packages declare that bin, and the path says which
one is meant.

## What enters the kit

There are two bars. The one that applies depends on where the shape of
the code comes from.

- **Our own code** enters once two apps at least carry it identically, it
  has been stable for a full cycle, and it hides no coupling to a version
  of the Homey SDK.
- **Homey's platform surface** enters with its first consumer: the
  settings and widget transports, the `homey-form-*` markup, the boot
  cycle, the manifest readers. A second app would be handed the same
  shape by the platform.

"It looks generic" is not a test. What belongs to one app's domain stays
in that app: zone pickers, log rows, its ledgers, overrides and
manifests. The kit overrides no native Homey behavior.

A primitive stays exported under its orchestrator (`stampHtml` under
`stampPackagedPages`, `withInitTimeout` under `runWebview`), for the app
that orchestrates by itself. Do not remove one because only the
orchestrator calls it today.

## Always

- The package declares no dependency and no peer, an optional one
  included. The apps install it in production, so whatever it names ships
  to the Homey.
- Version by the contract, not by who uses it: a changed signature is a
  major even when every caller already complies.
- `src/fire-and-forget.ts` and its `Logger` exist word for word in
  `api-core`. Change both together.
- README.md speaks to the package's user: what it gives, how to install
  it, how to use it, with examples that compile. How it is built, and
  why, goes under `.claude/`; the workflow, in CONTRIBUTING.md. Nothing
  compiles those examples: when the surface changes, read each of them
  again against the barrels.
- There is no `CHANGELOG.md`, on purpose: the GitHub release notes are
  the channel, written around what an app has to do.

## Process

- `main` takes pull requests only, squashed. The title is the commit that
  lands, so it follows Conventional Commits.
- A change updates its companion docs in the same pull request: README.md,
  CONTRIBUTING.md, SECURITY.md and the doctrine files below.
- After a push, follow the pipelines to their end and act on the result:
  rerun an infrastructure failure, fix a real one.
- Every review thread, Copilot's or a person's, ends resolved: a code
  change when the point holds, a reasoned reply when it does not. Check a
  claim against its source before acting on it either way.
- Merge by hand, on the final head, once every check is green, Sonar
  shows no open issue and no duplicated line, on the new code and on the
  whole project alike, and every thread is settled. Never arm auto-merge
  on an authored pull request: only the Dependabot lane does.
- A rule about lint, tsconfig or the shared workflows changes in
  `@olivierzal/configs` and arrives here as a reviewed pin bump.

## Where the rest lives

`.claude/rules/` holds the rules of one area each. A file there loads by
itself when a file its `paths` name is read. Read it yourself before
planning or reviewing a change in its area.

- `runtime-floors.md`: what a web page and a Homey can run.
- `webview.md`: freshness, the boot cycle, the dirty gate, form values.
- `app-helpers.md`: the changelog, the setting manager, the manifest
  readers, the SDK types.
- `test-kernels.md`: what `./testing` gives the apps' suites.
- `workflows.md`: the Homey reusables and the release guard.
- `tooling.md`: dependencies, Node floors, typedoc.

`.claude/decisions/` is the dated record behind them, under the same
names, with `surface.md` for what entered the kit and what each major
changed, and `process.md` for this file. Nothing loads it: read the entry
before questioning or changing the rule it stands behind.

`.claude/skills/release` is the release and its adoption in the apps.
Only a person starts it, with `/release`.

A change to a rule edits its line in `.claude/rules/` and adds its dated
entry to the record, in the same pull request. This file keeps what every
session needs, under 200 lines.
