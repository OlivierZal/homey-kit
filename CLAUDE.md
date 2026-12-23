# CLAUDE.md

Shared Homey runtime for the OlivierZal apps (`com.melcloud`,
`com.heatzy`, `com.melcloud.extension`), published to GitHub Packages
and pinned EXACTLY by every consumer — adoption is a reviewed PR per
release, never a range. ESM only, Node >= 22.20 — the measured device
floor `engines` declares; what SHIPS is bounded further by where each
module runs (see the floors below). `.nvmrc` names a DIFFERENT number
on purpose: 22.23.0, the family's install floor — the lowest Node the
tooling `@olivierzal/configs` pulls into every tree installs on,
derived in configs (from `eslint-plugin-es-x`'s
`^22.23.0 || ^24.18.0 || >=26.4.0`, 2026-09-28, configs 7.0.0) and
re-derived there when the tree moves, never nudged by hand here. A
fresh clone needs the install floor; the device needs the device floor;
neither line is the other.

The README speaks to the package's USER: what it gives, how to install
it and how to use it, with examples that compile. It never explains
how the package is built or why (owner's rule, 2026-11-22): the
architecture and the full surface are the generated reference's, the
doctrine and its reasons are this file's, the workflow is
CONTRIBUTING.md's. Doctrine evolves HERE first — a behaviour or a
consumer constraint stated in both files must say the same thing.
Nothing compiles the README's examples (no test reads the file, and
the lint has no Markdown code-block processor): a change of surface
re-reads each of them against the barrels.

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

## What enters the kit — two bars

**Our own code** enters when it is identical in at least two apps,
stable for a full cycle, and free of hidden Homey-SDK version coupling.
Two consumers are the evidence: one app's helper is one app's opinion,
and hoisting it early freezes a shape nothing has tested against a
second set of needs.

**Homey's platform surface** enters at one consumer: the SDK transports
(`./settings`, `./widget`), the `homey-form-*` markup (`./dom`), the
boot cycle, the manifest readers. Its generality comes from the
platform, not from our usage — a second app would rediscover the same
API because the platform hands it the same API, and waiting for that
rediscovery only buys a divergent second implementation (the three
spellings of the same element accessor were exactly that).

"It looks generic" is not the test — it is available as an argument for
anything. The test is where the shape comes from: the platform, or a
single app's taste. App-specific ledgers, overrides and manifests stay
in their app; no native-Homey behavior overrides. `./dom` draws the
same line: anything tied to one app's domain stays in that app — zone
pickers, log rows, comboboxes.

**Layered exports are deliberate, not ghosts**: `ensureFreshWebview`
under `watchWebviewFreshness`, itself under `watchSettingsFreshness`
(the settings page's fixed routes) and `watchWidgetFreshness` (the same
routes over the widget transport), `withInitTimeout` under
`runWebview`, `getPageIdentity` beside both, `configureNumericInput`
under `createInput`, `stampHtml`/`stampReferences` under
`stampPackagedPages`, `selectChangelogEntries` under
`announceChangelog`. The orchestrator is the documented path; the
primitive stays public for a consumer that owns the orchestration. Do
not remove a primitive because only the orchestrator calls it today.
The same test kept `createInput`'s `min`/`max` (verified 2026-10-14):
they are the platform's own number-input attributes, and they entered
with a live consumer (com.melcloud's temperature input, until its
widget turned the setpoint into a generated select two days later) —
an idle convenience over a platform shape is not speculative
generality, and dropping it would be a major on `./dom` for two
optional properties.

The 5.2.0 root helpers entered on the first bar — `announceChangelog`
and `logSettingsRoute` were verbatim in three apps, `createSettingManager`
and `settleAll` in two — and `watchWidgetFreshness` on the second (one
consumer; the shape is the SDK transport's, and it is line for line the
settings orchestrator with the other transport). `findLocaleDrift`
(9.2.0) entered on the second too, from the extension's suite: the two
directories and the merge between them are the Homey CLI's.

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

**SDK types 1.8.3 (9.0.0, 2026-11-04).** The 1.x types are generated
from the SDK itself, and two things follow for the kit. `homey` now
exports `Homey` as the SDK class by name, and the one augmentation seam
is `HomeyTypes` (`app` only): the 0.3.x `declare module 'homey' {
interface Homey extends HomeyLib { … } }` block names the class as its
own base (TS2310) and collides on every member it re-types (TS2717) —
errors that a `.d.ts` under `skipLibCheck`, which is every app's override
file, never reports, so the block dies in silence and narrows nothing
(measured 2026-11-04 against 1.8.3, both ways). Module augmentation
cannot ship in a package, so each app keeps its own override file,
seven lines (`homey-override.d.ts`). Managers are narrowed
app-side (README, "Type the Homey instance"); carrying
`drivers`/`settings` through `HomeyTypes` is asked of Athom (point 7 of
the 1.7.0 verdict, still open). And `./manifest`'s inputs accept the
SDK's `DriverManifest` structurally: `tests/types/manifest-inputs.ts`
pins it both ways (the SDK type fits, the kit type stays the wider one),
so a kit field typed narrower than the schema fails typecheck HERE,
never at an app's adoption. The lock carries `homey-lib` (2.53.0 at
adoption) as the types' transitive, not as anything the kit imports.

The app-side narrowing PICKS the members (the README's recipe:
`readonly getDrivers: TypedManagerDrivers<MyDriver>['getDrivers']`) and
never extends the generic:
`interface ManagerDrivers extends TypedManagerDrivers<MyDriver> {}` is a
trap, measured on two apps. Without the SDK class as its base the
interface loses `getDriver`, `log`, `error` and the rest. With both
parents, each declares `getDrivers`: in a file the compiler checks that
is TS2320, the two not being identical (re-measured 2026-11-22, native
7.0.2, SDK types 1.8.3, a driver class with a member of its own), and
the member then reads as the first parent's, the SDK's wide type when
its manager comes first. Where nothing reports it (measured the same
day: a declaration file under `skipLibCheck`), the interface compiles
and `getDrivers()` hands back `Driver`s where the app expects
`MyDriver`s. Picking the members keeps one declaration site per member,
so a divergence cannot hide.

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

## Runtime floors

- **Webview floor (es2023 APIs, `u` regexes)** on every module a
  webview bundle can reach: `src/webview`, `src/settings`, `src/dom`,
  `src/widget`, and every flat root module — the root barrel is
  cross-surface by contract, and the apps do bundle from it
  (`getErrorMessage` sits in com.melcloud's shipped settings bundle,
  measured 2026-08 by metafile after it had escaped the narrower
  perimeter). A module that needs node-only freedom belongs under a
  node-only subpath, never the root barrel. The suite holds the
  perimeter (`tests/unit/webview-floor.test.ts`), on what the lint
  itself says it floors: every published entry is on the floor or
  named there as node-only (`./manifest`, `./node`, `./testing`,
  `./types`), and no floor file takes a VALUE from a module of this
  repository off the floor, by an import, a re-export or a dynamic
  import. An `import type` or `export type` declaration erases and is
  free; an inline `type` specifier is not, its statement stays. A
  package is not followed, being its own repository's to floor. The
  test loads the lint's config, so it needs the install floor like
  the lint does. esbuild lowers syntax only, and the worst engine is
  not hypothetical: the Homey mobile app's iOS 16.4 App Store minimum
  (read 2026-08-11) is what derives the es2023 ceiling.
  Composed from the configs preset's `webviewFloorBlock` — never
  re-derive it by hand: the hand copy this repo once carried had
  drifted in BOTH directions (missed `matchAll`, false-positived
  `Object.entries().map()`).
- **The Homey process workflows live HERE (6.1.0)**:
  `reusable-homey-validate.yml`, `reusable-homey-publish.yml` and
  `ios-floor-watch.yml` (and `reusable-homey-build-link.yml` since
  9.1.0, below), moved from configs before its 6.0.0 release on
  the cohesion argument — the floor watch guards the App Store minimum
  the doctrine above derives from, so its issue lands where the doctrine
  is; and a change to the apps' process now costs the three apps an
  adoption, not the seven consumers a configs release forces. What
  stays in configs is lint policy (`webviewFloorBlock`, the `homey-app`
  preset), by nature. Consequence: this package is a TWO-CHANNEL package
  from 6.1.0 — an app pins the workflows by SHA with the release tag as
  the version comment, and that tag must equal the npm pin; configs'
  `check-pins.sh` (6.0.0) polices the pair for `OlivierZal/homey-kit`
  as it does for configs, so every kit release the apps adopt moves the
  `uses:` refs in the same commit as the npm pin. Validate proves itself
  on every app pull request (its required check reads
  `validate / Validate app`); publish is release-only and proven by each
  app's next store release; the watch opens ONE issue here on any move
  of the recorded 16.4 (below 17 the derivation only needs restating, at
  17 the `v` ban stops being derivable, at 17.4 the whole es2023 floor
  does), and fails the run on an empty or unreadable answer. The shapes
  are pinned in `tests/unit/homey-workflows.test.ts`.
- **The store path judges its commit (10.0.0)**.
  `reusable-homey-publish.yml` installed, handed the tree to Athom's
  action and checked the bundles afterwards: nothing looked at the
  commit, as nothing did in the libraries' publish job until configs
  9.0.0. It now starts on the same guard, `check-release.sh`, read out
  of the `@olivierzal/configs` each app installs: the latest run of the
  app's `ci.yml`, of the default branch itself, for the commit of the
  release or of the dispatched run, must have succeeded, and a run still
  going or not listed yet is waited for, eight minutes at the most
  (configs' CLAUDE.md holds the rule and what was measured). Measured
  before it went in, 2026-11-23: the three apps have only ever published
  from a `v*` tag (73, 22 and 36 runs) or from a run dispatched on
  `main` (6, 1 and 1), so the guard refuses no path they use. It asks
  for no grant (the runs of a public repository are read without
  `actions: read`), and it is a major all the same: an app that calls it
  must install configs 9.0.0 or later, or the step dies on a script that
  is not there, before anything is uploaded. The step is release-only
  like the rest of the job: its shape is pinned in
  `tests/unit/homey-workflows.test.ts`, which also holds the script's
  path to the package this repository installs, and the script itself is
  proven in configs (its suite, its rehearsal, and each library's docs
  dry run, whose token holds what this job's holds: `contents: read` and
  `packages: read`).
- **The build's page is read off the publish log (9.1.0)**. A store
  release is published from its BUILD's page, and Athom's publish
  action outputs the app's page alone; the Homey CLI it runs names the
  build in its closing line
  (`Visit …/apps/app/<id>/build/<n> to publish your app.`, read off
  homey 4.6.3). `reusable-homey-build-link.yml`, called by a second job
  (`needs: publish`, `actions: read`), asks the API for the log of the
  job the publish workflow names (`Publish app on Homey`, the two tied
  by a test), reads the line, prints the page in the run's summary and
  answers it as `url`. A log it cannot read, or one that names no
  build, is a warning and an empty answer: an upload that went through
  is never failed behind, the script failing on nothing and each of
  its two requests bounded inside the job's timeout. The publish path
  itself is untouched, which
  is the point: a caller without the second job publishes as before.
  What a static read cannot prove, the log of a finished job asked for
  while its run is still in progress, `homey-build-link.yml` runs for
  real on every pull request that touches the reusable, behind a
  stand-in for the publish job; the suite runs the script too, against
  a stand-in for `curl`.
  WEIGHED AND LEFT, 2026-11-22: running the CLI in the job itself, in
  place of Athom's action, which gives the line without the API.
  Three facts, each measured that day. (1) The CLI's manifest asks
  for Node 24 or newer since 4.4.1 (its own entry guard still takes
  22), and under an older one npm settles without a word for the last
  CLI whose manifest accepts it: `npx homey` resolved 4.4.0 under Node
  22 while the latest was 4.6.3, so such a
  job has to leave the apps' Node 22 for the LTS, as the action's
  container (`node:lts-alpine`) does out of sight. (2) The CLI is no
  dependency of the apps and the action fetches the latest at each
  release, its packages' install scripts run, the store token in the
  environment: done in a job of ours, Sonar reports the `npx` (S6505),
  then the install outside a lockfile (S8543), which zizmor reports
  too (`adhoc-packages`). (3) Locked here, the CLI's tree of some 380
  packages brings its own advisories with it, 15 that day, three of
  them high and most with no fix short of a major of the CLI's own
  dependencies. So the choice was two recorded exemptions or fifteen
  dismissals for a link, and neither was taken. What the action does
  with that CLI is unchanged, and is Athom's.
- **Device node runtime — measured, no API floor**: the fleet
  measurement (2026-08) put every up-to-date device at Node 22.20
  (Pro Early 2019) or 22.23 (Pro 2023), which is what `engines.node`
  declares — a floor stated from where this code RUNS, never from what
  a dependency happens to require. No API ban-list exists: the 100 %
  coverage bar makes every shipped line execute under that Node in CI,
  which is the enforcement. The 2016-2019 crash
  was a firmware gap and is closed; what it surfaced is not. REGEXES IN
  THE FLOOR PERIMETER STAY `u` — the modules above ship into phone
  WebKits as old as iOS 16.4's (the Homey app's App Store minimum,
  read 2026-08-11), which predate the es2024 `v` flag; under the apps'
  sub-es2024 esbuild target an escapee ships as a `new RegExp` call
  and throws at runtime inside the feature that runs it, and no Homey
  update rejuvenates those engines — the App Store minimum reaching
  17.4 is what re-opens es2024. Node-side modules take the family
  default (`v`); the step-down is `webviewFloorBlock`'s job alone,
  never a second overlay.
- `src/testing` is dev-only (runs on the developer's Node) and exempt
  from both floors — which is why its extractors may build `v`-flag
  regexes.

## Freshness doctrine — measured, not assumed

The self-heal guarantee lives in the BOOT check: a new document checks
itself. Surfaces that remount their page are fresh for free — the Homey
web app tears the settings page down during an app restart ("app
unavailable", then remount), and the mobile dashboard remounts its
widgets. The ONE surface with no remount is a mobile settings webview
left open across an app restart: no new document, no boot check —
that is what the foreground (visibilitychange) trigger exists for.

The app's `webview_hashes_changed` poke guaranteed nothing on its own:
it was emitted at the end of the app's `onInit`, i.e. at the instant
the restart had just disconnected every open page, so its audience was
absent by construction — measured on-device, an open page produced no
hash call and no breadcrumb. 5.x kept it because it cost nothing where
it arrived; 6.0.0 removed the channel (the `subscribe` option, the
`WidgetFreshnessHost` type, the `homey.on` lines in both wrappers) and
the three apps stopped emitting it. NEVER re-add a poke as a substitute
for the foreground trigger.

Every call leaving `webview-freshness.ts` and `boot.ts` is fenced call
by call — caller sinks (`report`, `runWebview`'s `onError`, `height`),
page APIs, storage — so each degradation is reachable by a test; no
catch-all wrappers (an unreachable filet is untestable dead code, and
the 100 % bar rejects it rightly). One refetch per identity, through a
never-cached address; denied storage skips the refetch rather than risk
a boot-navigation livelock. A throwing `report` sink once cost the
navigation itself (the breadcrumb fired before the refetch): sinks are
fenced FIRST for that reason.

## Contracts worth restating

- The dirty-gate contract is exclusive-arming (baseline XOR predicate);
  `serialize` stays a PURE snapshot in baseline mode.
- The boot cycle's deadline REJECTS rather than resolves — a hung fetch
  must surface as an error, not resolve silently into a half-built
  page — and the work is not cancelled, so a late success repaints over
  the degraded state. Its timeout message is a parameter, not policy
  (`timeoutMessage`): the default names neither a settings page nor a
  widget, one that names itself passes its own wording (com.heatzy's
  settings page does), and neither should have to accept the other's
  wording to share the cycle.
- `getWebviewHashes` REQUIRES the manifest URL: an inferred default
  once resolved inside `node_modules`, failed open and silently
  disabled the handshake. A module built to defeat stale caches holds
  no cache of its own (nothing is memoised).
- The test kernels are analysis SEAMS (`findContractBreach`,
  `analyzeRouteGuards`, `findLocaleDrift`); each app declares its own
  `describe`/`it` over them — suite factories that declared the tests
  package-side made every consumer test file read as empty (Sonar S2187)
  and were removed. A kernel change here reaches the apps only through a
  release + adoption train. The compile-time half of the contract stays
  app-side too: asserting `expectTypeOf<Handler>().toBeFunction()` over
  the surface's handler union typechecks only when every handler is
  callable. The webview-floor closure is NOT a kit kernel any more:
  since 6.0.0 each app asks its bundler — esbuild's metafile over the
  real entry points — which files its webview bundles emit, and holds
  every input of its own against the floor globs it declares once in
  `scripts/webview-perimeter.mts` (shared by the bundler, the lint and
  the suite). The bundler's own answer replaced the text walk the kit
  used to ship. What a bundle takes from THIS package an app can hold
  to nothing, the floor list being this repository's
  (`WEBVIEW_FLOOR_FILES` in `eslint.config.ts`): each app names the kit
  modules its bundles emit instead (2026-12-23), so one that joins a
  page fails that app's suite and is read against that list by whoever
  adds it there. This repository holds the other half (Runtime
  floors): each published entry is on the floor or named node-only,
  and a floor file takes a value from floor files alone, so what a
  floored entry reaches is floored too. An entry renamed node-only
  here while a page still holds it is seen by no suite, the apps'
  lists naming modules and not floors: that name changes with them in
  mind.
- `findLocaleDrift` holds an app's generated `locales/*.json` to
  `.homeycompose/locales/*.json`, texts and wordings. The reason is the
  CLI's `_composeLocales` (read in homey 4.6.3, 2026-11-23): it loads
  the generated file FIRST and deep-merges each source into it, so a
  build adds and overwrites and never removes, and it writes a generated
  file only for a language a source names. A text written in the
  generated file alone therefore survives every build until the file is
  generated afresh, a text the source dropped keeps shipping, and a
  language whose source is deleted keeps its file. The kernel compares
  whole-language files: the CLI's namespaced sources
  (`en.<section>.json`, placed under that property) and its `$`-prefixed
  sections (`$app`, `$capabilities`, `$drivers`, `$flow`, `$widgets`:
  moved into the manifest and deleted from the locale) are NOT composed,
  no app uses either, and both read as drift — extend the kernel before
  an app adopts one. It throws on a directory without a locale source,
  where a comparison of nothing would pass. Left app-side on purpose:
  "every language has English's texts" is an app's policy, not the
  platform's (com.melcloud types its locales after the English source,
  so a missing text fails to compile, and six of its languages rightly
  carry plural categories English lacks: `few`, `many`, `two`), and so
  is the list of texts an app's own sources push.
- `NotFoundError`: the extension keeps a LOCAL variant that forces
  `super('notFound')` because its settings UI matches on that message —
  never "deduplicate" it blindly.
- `createSettingManager` has NO identity default for its mapper: a
  `string`-keyed store would be the escape hatch `TypedManagerSettings`
  refuses, and no consumer reaches such a default — each app keeps its
  `prefixKey`/`settingKey` narrowing, with its boundary comment, beside
  its own settings type. A default nothing reaches is the kind of branch
  the 100 % bar rejects (`parseFormValue`, below, carried the one such
  branch the contract kept, until 6.0.0 removed it).
- `./manifest` reads the platform's shapes, stated structurally and only
  as far as it reads them (9.0.0): a group is what holds `children` —
  required by Homey's schema, so the type-less, children-less group the
  8.x type admitted is gone (every group across the apps' compose
  sources carries `type: "group"` and children, 53 counted 2026-11-04);
  groups nest and a control carries the innermost one; a control may sit
  outside any group (8.x read only groups' children and would have
  dropped one silently — neither app declares one: their top-level
  entries are `$extends` of group templates); a setting `id` may be a
  number, served as a string; `name`/`label`/`units` are plain or keyed
  by language; a login step's `options` are `unknown` values, of which
  only the `*Label`/`*Placeholder` entries holding a string, plain or
  keyed, are the form's — `logo`, a file path, sits beside them in both
  apps' real manifests, and selecting by value type alone would fold it
  onto the username title whenever it is listed after the label.
  `localize` THROWS on a keyed string without `en`: the schema requires
  it (`i18nObject`), so a validated manifest always carries it and a
  miss is a contract break that stays loud, never a silent `''` (owner's
  decision, 2026-11-04).
- `announceChangelog` takes the Homey instance as its scheduler (its
  `setTimeout` is `this`-bound and disposed at uninit — never hand it a
  bare `setTimeout`), owns the `notifiedVersion` key and the ten-second
  delay, and swallows a failed post so the version stays unrecorded for
  the next boot. The host halves are structural: the apps' augmented
  `homey.settings` fits without a `(key: string)` widening
  (`tests/types/structural-hosts.ts` pins that, together with the real
  `Homey`/`HomeyWidget` types against the scheduler and the widget host).
- `parseFormValue` LOST its `parseNumber` strategy parameter in 6.0.0
  — the 2026-09 verdict on the "reached by no consumer" finding,
  executed at the major it was scheduled for. The draft verdict had the
  second reader (com.heatzy) adopt the reader WITH its bounded-number
  strategy, and it could not: every device-setting control that page
  builds is a `<select>`, and the branch opened only for a
  `type="number"` input carrying both bounds. com.melcloud's call sites
  are single-argument, and its one page with bounded number inputs
  (the protection min/max pairs) applies its throwing, localized
  strategy to the input directly and clamps the pair on the write. So
  the branch had NO consumer in the family: the reader met the
  two-apps bar, the strategy never did. A consumer that needs a bounds
  strategy re-enters it with that consumer, as a new argument.
- `parseFormValue` reads numbers by VALUE, not by control: a `<select>`
  whose option ids are numeric strings reads as numbers (com.melcloud's
  temperature-grid select relies on it — never gate the coercion on
  `type === 'number'`), so a page whose dropdown ids are words on the
  wire keeps them words: a numeric-looking id would be written as a
  number the driver never declared and read as divergent from its
  stored value forever. Neither app is hit (com.heatzy's ids are
  `cft`/`eco`/`previous`, which its 5.2.0 adoption pins in
  `tests/unit/device-settings-contract.test.ts`; com.melcloud's composed
  manifest carries no numeric dropdown id, counted 2026-09-07). The
  constraint lives on the consumer's manifest; the kit states it beside
  the reader and the README carries the pointer.

**Shipped in 8.0.0 (2026-10-14)** — four narrowings, each
behaviour-neutral for every installed app and each a major by the
contract rule above:

- `ContractSurface` lost its `THandler` parameter: only ever
  instantiated as `unknown` once 6.0.0 deleted the suite factory that
  bound it.
- `surfaceError` lost its `message` parameter: every caller ran the
  default; a non-Error still wraps as `Error(UNHANDLED_MESSAGE, { cause })`.
- `trySetDocumentLanguage` lost its `onError` sink: every caller omitted
  it, so the catch is silent by design; the fence stays for the sinks
  that remain.
- `ChangelogSelection.omitted` went: `announceChangelog` never read it
  and `entries` is bit-identical (`slice(-5)` for `slice(max(n - 5, 0))`).

**Shipped in 9.0.0 (2026-11-04)** — SDK types 1.8.3 on both entries
(alias and bare name), and `./manifest` inputs that accept the SDK's
shapes, which is what lets the apps drop their hand-written manifest
types. Breaking by the contract rule, behaviour-neutral for every
installed app:

- `ManifestDriverSetting` is a union of `ManifestDriverSettingData` and
  `ManifestDriverSettingGroup`; a consumer narrowing on `.children`
  discriminates first (`'children' in setting`) — com.heatzy's
  device-settings-contract test is the one measured break, two lines.
  A group's `children` is required and the type-less group form is gone.
- `LoginSetting.options` values widen to `unknown`; the kit selects the
  form's entries by key and value.
- `LocalizedStrings` index values narrow from `string | undefined` to
  `string`, as the schema states them; a consumer's `?? strings.en`
  fallback over an index read becomes dead code (com.melcloud's
  `localizeWithAffix` drops one).
- `localize` takes `ManifestString` and throws on a keyed string without
  `en`.
- `ManifestDriverSettingData.id` admits a number (served as a string);
  `units` is plain or keyed and is localized; `name`, `label` and
  `values[].label` take `ManifestString`.

## Governance files

`SECURITY.md` and `CONTRIBUTING.md` exist here because this package is a
public npm artifact whose code runs on end-user hardware — the reporting
path and the local workflow have to be written down, not inferred from a
sibling repo. The security policy states the distinction triage needs:
unlike the tooling repos, a vulnerability here reaches devices.

There is deliberately **no `CHANGELOG.md`**: the changelog channel is the
GitHub release notes, written around what a consuming app must do to
adopt the release. That is a verdict, not an omission — a second
file-based history would duplicate the content and let the two drift. The
obligation it carries is that the notes stay substantial; a channel
nobody keeps is not a channel.

`.github/dependabot.yml` carries `cooldown: default-days: 7` on both
update entries, as the seven sibling repos do — all eight carry it,
counted 2026-08-30; the figure read six until `api-core` joined the
family. Without it an automatic bump
can catch a compromised package inside the window between publication and
withdrawal (`zizmor/dependabot-cooldown`). This repo simply never received
it at creation — the same omission as the two governance files.

## Process

Family process applies: Conventional Commits PR titles (squash, the
title IS the commit), CI green + Copilot threads resolved before merge,
Sonar zero on BOTH windows verified BEFORE merge (issues and
duplication, new and overall alike), publish via GitHub Release →
`publish.yml`, a stub over the family's `reusable-publish.yml` since the
configs 5.0.0 adoption (GitHub Packages, provenance-attested; the `npm`
environment and the `id-token: write` grant travel with the called
job), registry proven by `npm view` before any "published" claim. One
version covers both configs channels — the npm pin and every
`uses: OlivierZal/configs/...@<sha> # vX.Y.Z` ref, the two release
stubs included — and `check-pins.sh` fails a mismatch. Version by the
CONTRACT, not by observed consumers: a signature change is a major even
when every known caller already complies.

Auto-merge is never armed on an authored PR (verdict 2026-09-07:
api-core#12 had it armed and merged 13 s before Copilot's review landed,
leaving two threads on a merged PR, one of them real). A PR is merged by
hand, on its FINAL head, once three things hold at once: every check is
SUCCESS or SKIPPED, the Sonar PR window is at zero open issues with the
gate OK, and every review thread is settled. The Dependabot lane
(`.github/workflows/dependabot.yml` arming `gh pr merge --auto` once CI
passes) is the one deliberate exception and stays as documented.

Dependabot's commit prefixes are pinned to `build(deps)` /
`build(deps-dev)` — including the `github-actions` entry, which said
`ci` until 2026-08 purely because this repo was created without the
family template. The **subject** casing cannot be pinned:
`commit-message` accepts only `prefix`, `prefix-development` and
`include`, so Dependabot keeps matching each repo's own history. Left
alone by decision — a Dependabot commit subject is not a contract, the
PR title is, and the `PR title` check already holds that one.
