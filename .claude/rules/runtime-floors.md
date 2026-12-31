---
paths:
  - 'src/**/*.ts'
  - '/eslint.config.ts'
  - 'tests/unit/webview-floor.test.ts'
  - '.github/workflows/ios-floor-watch.yml'
---

# Runtime floors

The record is `.claude/decisions/runtime-floors.md`.

## Web pages

- es2023 APIs at most, and regexes on the `u` flag, in `src/dom`,
  `src/settings`, `src/webview`, `src/widget` and every flat module of
  `src/`. The apps bundle them into pages that the WebKit of iOS 16.4
  runs, the oldest one the Homey app accepts. esbuild lowers syntax, never
  an API, and turns a `v` literal into a `new RegExp` call that throws
  once the feature runs.
- A module that needs Node goes under a node-only subpath, never into the
  root barrel: the apps bundle from that barrel too.
- The floor comes from `webviewFloorBlock` of configs. Never re-derive it
  by hand.
- `tests/unit/webview-floor.test.ts` holds the perimeter. A published
  entry is on the floor or named there as node-only, and a floor file
  takes a value from floor files alone. `import type` and `export type`
  are free. An inline `type` specifier is not: its statement stays.
- No suite sees an entry turn node-only while a page still holds it: the
  apps' suites name the kit modules their bundles emit, not their floor.
  Check them before such a change.

## The Homey

- `engines` states the Node measured on the devices, never what a
  dependency asks for. No list of banned APIs goes with it: the coverage
  bar runs every line under that Node in the CI.
- A node-only module takes the `v` flag, the family's default.
- `src/testing` never reaches a device. It still runs in the CI of the apps,
  on 22.20 too: nothing newer than that Node, though one develops on 26.
