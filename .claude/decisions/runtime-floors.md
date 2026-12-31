# Runtime floors: the record

The dated record behind `.claude/rules/runtime-floors.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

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
  regexes. Since 2026-12-31 the developer's Node is 26, the Homey's no
  more, and the exemption no longer reaches past the CI: the apps run
  this code on 22.20, so it uses nothing newer than that Node.
