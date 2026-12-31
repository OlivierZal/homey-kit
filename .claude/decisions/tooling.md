# Dependencies and tooling: the record

The dated record behind `.claude/rules/tooling.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

## The package and its two Node floors

Shared Homey runtime for the OlivierZal apps (`com.melcloud`,
`com.heatzy`, `com.melcloud.extension`), published to GitHub Packages
and pinned EXACTLY by every consumer — adoption is a reviewed PR per
release, never a range. ESM only, Node >= 22.20 — the measured device
floor `engines` declares; what SHIPS is bounded further by where each
module runs (`runtime-floors.md`). `.nvmrc` names a DIFFERENT number
on purpose: 22.23.0, the family's install floor — the lowest Node the
tooling `@olivierzal/configs` pulls into every tree installs on,
derived in configs (from `eslint-plugin-es-x`'s
`^22.23.0 || ^24.18.0 || >=26.4.0`, 2026-09-28, configs 7.0.0) and
re-derived there when the tree moves, never nudged by hand here. A
fresh clone needs the install floor; the device needs the device floor;
neither line is the other.

`.nvmrc` stopped naming a floor on 2026-12-31: it is the Node to develop
on, 26, decided in configs, whose record on dependencies has the reasons
and the measures. `engines` did not move, and `dist` comes out the same to
the byte on 22.24.0 and on 26.15.1.

## Commands

Run the FULL suite before any push; check real exit codes:

- `npm run build` — purges `dist` before emitting, because `tsc` overwrites
  but never deletes: a module renamed or removed in `src` would otherwise
  survive in `dist`, and `files` ships that directory, so `prepare` would
  pack the fossil. The purge is inline rather than a `prebuild` hook so it
  cannot be skipped with `--ignore-scripts`. `tsconfig.build.json`
  extends the plain `@olivierzal/configs/tsconfig/library` base beside
  its own path options (`outDir`, `rootDir`, `include` — paths in an
  extended tsconfig resolve relative to the base, so the base carries
  none): the `-build` alias configs 5.0.0 retired was a content-free
  shell of that base, and this repo was its one consumer.
- `npm run format` / `npm run format:fix` — prettier (preset from
  `@olivierzal/configs/prettier`, wired through the package.json
  `prettier` key like the rest of the family).
- `npm run lint` / `npm run lint:fix` — ESLint over the
  `@olivierzal/configs` library preset plus this repo's overlays: the
  webview floor composed from the preset's `webviewFloorBlock`, and the
  dev-import allowance for `src/settings` and `src/testing` (they
  import what consumers hold as devDependencies).
- `npm run typecheck` — the native TypeScript 7 compiler, reached by its
  explicit path (`node ./node_modules/@typescript/native/bin/tsc`).
  Never shorten it. Not because a bare `tsc` runs the wrong compiler
  today: re-measured 2026-11-22, in this tree and in fresh installs
  under npm 10.9.8 and 11.20.0, `.bin/tsc` is the native 7.x compiler
  and `tsc6` the only shim of the TypeScript 6 compat package (it was
  the other way round when the layout was adopted, in August 2026). Two
  installed packages declare a `tsc` bin, `@typescript/native` and
  `@typescript/old` (the TypeScript 6 the compat package depends on),
  and npm gives the shim to one of them: the explicit path names the
  package the script means, so a layout change fails loudly instead of
  swapping the compiler behind the shim.
- `npm test` / `npm run test:coverage` — vitest; thresholds are 100 %
  on all four axes (the family's `coverageDefaults` fragment from
  `@olivierzal/configs/vitest-coverage`, which also fixes the
  reporters; only the `include` glob is this repo's), over the whole of
  `src/` with no exception. A
  fallback TypeScript demands on a read no input reaches is closed by
  restructuring, never by a coverage directive (the kit carries none):
  a guaranteed regex group reads through `namedGroup`, which throws
  where the fallback would have handed a sweep an empty path to count
  as read.
- `npm run docs` — typedoc; the Pages site deploys on release through
  the family's `reusable-docs.yml` — `docs.yml` is a stub over it since
  the configs 5.0.0 adoption, granting what the called jobs claim
  (contents and packages read, pages and id-token write) and nothing
  more. The composite action `.github/actions/setup-node-and-install`
  stays in THIS repo because its own two Homey reusables reach it
  through `$/` (GitHub's self-repository syntax, since 6.2.0: resolved
  in the repository that defines the workflow, at the running commit —
  the three apps carry no copy once they adopt); configs' reusables
  reach configs' copy the same way since configs 6.1.0. The stub's `workflow_dispatch` takes `dry-run: true`, which
  builds and packs the site without deploying: dispatch it once after
  every re-pin of the release path and watch the build half succeed
  before a release reaches the deploy half (environment `github-pages`
  allows `v*` tags — a branch-only policy once broke four consecutive
  deploys silently). `typedoc` and the two plugins the preset names
  (`typedoc-plugin-coverage`, `typedoc-plugin-mdn-links`) are pinned as
  devDependencies HERE, and that is the whole contract: since 5.0.0
  configs declares none of the three in any field the installer reads —
  an optional peer is not optional through GitHub Packages, which strips
  `peerDependenciesMeta` from the packument, so the 4.x `typedoc` peer
  had been reaching the apps' production-facing locks as a mandatory
  one. The majors proven by configs' own typedoc run are 0.28 / 4 / 5;
  Dependabot moves the pins here.
- `npm run lint:package` — build + `publint --strict`.

## No dependencies, and no peers either

The package declares nothing, deliberately. The apps install it as a
PRODUCTION dependency (the `./node` subpath runs on the device), so
anything it names ships to the device: a `vitest` peer — optional or
not — once put 39 packages and 39 MB of test framework and bundlers
onto a Homey, vulnerabilities included. Optional peers do not save you:
the consumer's lockfile records the link, and `npm ci --omit=dev`
installs it. The two subpaths that need an outside package import what
every consumer already holds as a devDependency (`./testing` →
`vitest`, `./settings` → the `homey` types via the apps' `@types/homey`
alias), and a missing one fails loudly at its own call site, in a dev
context, which is the right place to learn it.

The one twin this rule costs is `src/fire-and-forget.ts`: api-core
carries the same twelve lines (and this `Logger` seam) because the kit
declares no dependency and the SDK core will not depend on a Homey kit.
Deliberate, verified 2026-10-15; the two files change together.

The bare `homey-apps-sdk-v3-types` devDependency beside the
`@types/homey` alias is NOT a leftover of the dropped peer, and the two
lines move together on every SDK-types bump. The alias is what lets
`homey/lib/…` resolve for TypeScript; the bare name is what satisfies
`import-x/no-extraneous-dependencies`, which checks the RESOLVED
package's real `name` against the manifest and never maps `homey` to
`@types/homey` — and the library preset runs it with `includeTypes:
true`, so the two settings tests' `import type … from
'homey/lib/HomeySettings.js'` need the bare name declared (measured
2026-09-06: removing it fails lint on exactly those two files, and
nothing else — typecheck, tests and build all still pass, which is why
it reads as dead to a grep).

## `./testing` on the device

`./testing` therefore rides to the device unused, and that is ACCEPTED —
re-measured 2026-09-06, after #72 hoisted the helpers and the floor
kernel into it: `dist/testing` is 48 KB apparent (104 KB in 4 KB
blocks) against a production tree of roughly 10 MB (measured 2026-08),
so about 1 % at worst. Splitting it into a second package is the only way to
shed it, and the cure is worse: the kernels pin the runtime they
exercise, so two packages could drift into testing a version that is
not the one shipping. `src` ships for the same accepted-cost reason —
every `.d.ts.map`/`.js.map` pair (one per `src` module, so the count
moves with each hoist) resolves into it, which is what makes
go-to-definition land on real source.

## Dependabot

`.github/dependabot.yml` carries `cooldown: default-days: 7` on both
update entries, as the seven sibling repos do — all eight carry it,
counted 2026-08-30; the figure read six until `api-core` joined the
family. Without it an automatic bump
can catch a compromised package inside the window between publication and
withdrawal (`zizmor/dependabot-cooldown`). This repo simply never received
it at creation — the same omission as the two governance files.

Dependabot's commit prefixes are pinned to `build(deps)` /
`build(deps-dev)` — including the `github-actions` entry, which said
`ci` until 2026-08 purely because this repo was created without the
family template. The **subject** casing cannot be pinned:
`commit-message` accepts only `prefix`, `prefix-development` and
`include`, so Dependabot keeps matching each repo's own history. Left
alone by decision — a Dependabot commit subject is not a contract, the
PR title is, and the `PR title` check already holds that one.
