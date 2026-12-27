# Test kernels: the record

The dated record behind `.claude/rules/test-kernels.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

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
  adds it there. This repository holds the other half
  (`runtime-floors.md`): each published entry is on the floor or named node-only,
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
